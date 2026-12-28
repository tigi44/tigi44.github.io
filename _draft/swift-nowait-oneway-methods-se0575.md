---
title: "[Swift] actor에 보낸 이벤트 순서가 바뀌는 이유와 nowait 제안 (SE-0575)"
excerpt: "값을 저장하기 전에 완료 이벤트가 먼저 처리되는 경우, Task를 어디서 만들어야 할까?"
description: "동기 콜백에서 actor를 호출할 때 독립적인 Task 두 개와 단일 Task의 차이, SE-0575가 제안하는 nowait의 순서 보장 범위를 비교함"
categories: "iOS"
tags: [iOS, Swift, Concurrency, actor, Task]
toc: true
header:
  teaser: /assets/images/teaser/swift-teaser.png
---

## 마지막 값이 누락되는 경우

- 동기 콜백에서 마지막 값 `42`를 받은 뒤 수집을 종료함
- 값을 저장하는 쪽은 actor로 분리했는데, 완료 시점에 빈 배열이 출력될 수 있음

```swift
actor Recorder {
    private var values: [Int] = []

    func append(_ value: Int) {
        values.append(value)
    }

    func finish() {
        print(values)
    }
}

func didReceiveLastValue(_ value: Int, recorder: Recorder) {
    Task { await recorder.append(value) }
    Task { await recorder.finish() }
}
```

- Swift 6, 기본 격리 설정은 `nonisolated`. 새 `Recorder`에 한 번만 전달한다고 가정함
- 두 Task를 생성한 순서와 각 Task가 actor에 도착하는 순서는 다를 수 있음

```text
append(42) → finish()  → [42]
finish()   → append(42) → []
```

actor는 두 메서드가 동시에 `values`에 접근하지 않도록 보호함. 먼저 생성한 Task가 먼저 실행되도록 정렬해 주지는 않음.

## 지금 적용할 수 있는 수정

같은 콜백에서 처리할 두 작업을 하나의 Task로 묶음.

```swift
func didReceiveLastValue(_ value: Int, recorder: Recorder) {
    Task {
        await recorder.append(value)
        await recorder.finish()
    }
}
```

- `append`가 반환된 뒤 `finish`를 호출하므로 위 조건에서 예상 출력은 `[42]`
- 두 호출 사이에 다른 Task가 actor에 접근할 수 있음. 저장과 종료를 한 번에 처리해야 한다면 중단 지점이 없는 메서드 하나로 묶음

```swift
extension Recorder {
    func finish(with value: Int) {
        append(value)
        finish()
    }
}
```

호출부에서는 `Task { await recorder.finish(with: value) }`만 실행함. 단, 값과 완료가 **서로 다른 콜백**으로 들어오면 콜백마다 Task를 만드는 문제가 다시 생김.

## 두 구현 비교

Swift 6.1.3, Linux x86_64, Swift 6 언어 모드에서 위 두 구현을 각각 실행함. 매번 새 actor를 생성하고 출력된 배열을 집계함.

```swift
// 실행 파일의 최상위 코드
for _ in 0..<10_000 {
    didReceiveLastValue(42, recorder: Recorder())
}
try await Task.sleep(for: .seconds(2))
```

| 구현 | `[42]` | `[]` |
| --- | ---: | ---: |
| 독립된 Task 두 개 | 9,875 | 125 |
| 하나의 Task에서 순차 호출 | 10,000 | 0 |

- 한 번의 실행 결과임. 빈 배열이 출력되는 횟수는 실행 환경과 스케줄링에 따라 달라짐
- 2초 대기는 예제 프로세스가 바로 종료되는 것을 막기 위한 용도임. 완료를 보장하지 않으므로 출력 합계가 10,000건인지 먼저 확인함

## 콜백이 분리돼 있다면

동일한 직렬 큐에서 값과 완료를 순서대로 전달한다고 가정함. `AsyncStream`에 값을 넣고 하나의 Task에서 소비하는 방법도 있음.

```swift
func makeInput(for recorder: Recorder) -> AsyncStream<Int>.Continuation {
    let (stream, input) = AsyncStream<Int>.makeStream()

    Task {
        for await value in stream {
            await recorder.append(value)
        }
        await recorder.finish()
    }
    return input
}

let input = makeInput(for: Recorder())
input.yield(42)   // 값 콜백
input.finish()    // 완료 콜백
```

- 기본 버퍼에 남은 값을 소비한 뒤 반복문이 끝나므로 정상 종료 시 예상 출력은 `[42]`
- `input.finish()`가 반환된 시점에는 출력까지 끝났다고 볼 수 없음
- 기본 버퍼는 크기 제한이 없음. 장시간 이벤트를 받는다면 버퍼 정책과 소비 Task의 취소 시점도 정해야 함

## SE-0575에서 제안한 nowait

**2026년 12월 28일 기준 리뷰 중인 제안**으로, 아래 코드는 제안 문법임. 리뷰 기간은 2026년 12월 22일 ~ 2027년 1월 5일.

```swift
func didReceiveLastValue(_ value: Int, recorder: Recorder) {
    nowait recorder.append(value)
    nowait recorder.finish()
}
```

- 같은 Task에서 같은 actor로 연속 호출하면 호출부에서 곧바로 작업을 순서대로 등록함
- 기본 executor에서 위 두 메서드는 중단 지점이 없으므로 제안대로라면 `[42]`가 출력됨
- 호출부에서 완료를 기다리지 않음. 작업을 예약하는 비용은 남아 있음

| 호출 조건 | 제안에서 기대할 수 있는 동작 |
| --- | --- |
| 동일 Task에서 동일 기본 actor로 연속 호출 | 등록 순서대로 실행 시작 |
| 첫 메서드 내부에서 실행 중단 | 두 번째 메서드가 먼저 끝날 수 있음 |
| 서로 다른 Task에서 전송 | 두 Task 사이의 순서 보장 없음 |
| 커스텀 executor 사용 | executor의 스케줄링 정책 확인 필요 |

## @oneway가 필요한 경우

- 일반 actor의 격리 메서드는 반환형이 `Void`이고 오류를 던지지 않으면 별도 선언 없이 `nowait` 사용 가능
- 결과를 받아야 하는 메서드나 `throws` 메서드에는 사용할 수 없음. 같은 호출에 `await`와 `nowait`를 함께 붙일 수도 없음
- `distributed` 메서드는 단방향 호출을 지원한다고 `@oneway`로 명시해야 함

```swift
// 제안서의 distributed actor 선언부 발췌
@oneway
distributed func enable()
```

원격 호출 예시는 `try nowait worker.enable()`로 작성됨. 응답을 기다리지 않아도 전송 과정에서 오류가 발생할 수 있기 때문임.

[이전 검색 요청 취소](/ios/ios-task-cancellation/)에서는 오래된 결과를 버려도 됐음. 여기서는 마지막 값까지 모두 처리해야 하므로 **누가 이벤트를 순서대로 소비할지** 먼저 정하는 게 중요함.

## 참고

- [SE-0575 — nowait and @oneway method calls](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0575-oneway-methods.md)
- [Swift Forums — SE-0575 리뷰](https://forums.swift.org/t/se-0575-nowait-and-oneway-method-calls/91919)
- [SE-0306 — Actors](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0306-actors.md)
- [SE-0314 — AsyncStream and AsyncThrowingStream](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0314-async-stream.md)
