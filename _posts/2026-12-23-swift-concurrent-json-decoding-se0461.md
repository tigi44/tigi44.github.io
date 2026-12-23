---
title: "[iOS, Swift] async/await를 사용해도 UI가 멈추는 이유 — @concurrent"
excerpt: "MainActor에서 호출한 async 함수가 대용량 JSON을 디코딩할 때 스크롤이 끊기는 경우"
description: "Swift 6.2에서 NonisolatedNonsendingByDefault 설정에 따른 실행 위치와 @concurrent 적용 전후를 비교함"
categories: "iOS"
tags: [iOS, Swift, Concurrency, MainActor, JSONDecoder]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## 이슈

- 목록을 스크롤하는 중에 새 데이터를 요청함
- 응답을 기다리는 동안에는 스크롤이 잘 되는데, 응답을 받은 직후 잠깐 끊기는 경우가 있음
- [MVVM 예제](/ios/ios-swift6-mvvm-async-await/)의 `DemoDataSource`는 별도 actor로 구현했음. 이번에는 응답으로 받은 `Data`를 ViewModel에서 일반 함수로 전달하는 경우를 살펴봄

## 재현 조건

- Swift 6.2 컴파일러, Swift 6 언어 모드, Default Actor Isolation은 `nonisolated`로 설정함
- 디코딩 함수가 속한 타깃에서 `NonisolatedNonsendingByDefault`를 활성화함
- 네트워크 지연과 목록 갱신 비용을 제외하기 위해 미리 준비한 JSON을 전달하고 결과는 개수만 표시함

```swift
import Foundation

struct Model: Decodable, Sendable {
    let title: String
}

func decode(_ data: Data) async throws -> [Model] {
    try JSONDecoder().decode([Model].self, from: data)
}

@MainActor
final class ViewModel {
    var onCount: ((Int) -> Void)?

    func load(_ data: Data) async throws {
        let models = try await decode(data)
        onCount?(models.count)
    }
}
```

### 원인

- 위 설정에서 `decode(_:)`는 호출한 쪽의 격리를 따름. `ViewModel.load(_:)`에서 호출하면 MainActor에서 실행됨
- `await`는 실행이 중단될 수 있는 지점을 표시함. 예제의 `JSONDecoder.decode(_:from:)`는 동기 함수라 디코딩이 끝날 때까지 MainActor를 계속 사용함
- 이 구간이 길어지면 화면 갱신과 터치 이벤트 처리가 지연될 수 있음

## @concurrent 적용

- 위 예제에서 `decode(_:)`만 아래 코드로 교체함

```swift
@concurrent
func decode(_ data: Data) async throws -> [Model] {
    try JSONDecoder().decode([Model].self, from: data)
}
```

- 같은 Task에서 디코딩 구간을 generic executor로 옮김. 결과를 받은 뒤 `onCount`는 다시 MainActor에서 호출됨
- 경계를 넘어가는 `Data`와 `[Model]`은 모두 `Sendable`임

| NonisolatedNonsendingByDefault | 일반 async 함수 | @concurrent 적용 |
| --- | --- | --- |
| 비활성화 | generic executor | generic executor |
| 활성화 | MainActor | generic executor |

- 위 표는 MainActor에서 호출한 전역 함수 기준임. 설정이 꺼져 있으면 기존 코드도 이미 generic executor에서 실행되므로 목록 갱신 등 다른 구간도 확인해야 함

## Task.detached와 비교

```swift
// ViewModel.load(_:)에서 decode 호출을 아래 코드로 교체하는 경우
let models = try await Task.detached {
    try JSONDecoder().decode([Model].self, from: data)
}.value
```

- `Task.detached`는 독립적인 Task를 생성함. 호출한 Task를 취소해도 detached Task에 취소가 자동으로 전달되지 않음
- `@concurrent`는 호출한 Task의 취소 상태를 그대로 확인할 수 있음. 두 방식 모두 이미 진행 중인 동기 디코딩이 취소 즉시 멈추지는 않음
- 취소된 요청의 화면 갱신을 막으려면 [이전 검색 예제](/ios/ios-task-cancellation/)처럼 결과 반영 직전에 취소 여부를 확인함

```swift
// ViewModel.load(_:) 본문
let models = try await decode(data)
try Task.checkCancellation()
onCount?(models.count)
```

## Instruments로 확인하기

```swift
// 측정 전에 한 번 생성해 두고 동일한 Data를 사용함
func makeSampleData() -> Data {
    let item = #"{"title":"Swift"}"#
    let items = Array(repeating: item, count: 100_000)
    return Data(("[" + items.joined(separator: ",") + "]").utf8)
}
```

1. 기존 목록 화면에서 샘플 데이터를 준비하고 `onCount`로 레이블에 개수를 표시하도록 연결함
2. Instruments의 Time Profiler로 기록하면서 스크롤 도중 `load(_:)`를 호출함
3. 동일한 기기와 빌드 설정에서 `@concurrent` 적용 전후의 Main Thread 호출 스택을 비교함

### 예상 결과

- 두 경우 모두 목록 개수는 `100000`으로 표시됨
- 기능 플래그를 활성화하면 적용 전에는 Main Thread에서 디코딩 호출이 관찰되고, 적용 후에는 해당 작업이 MainActor 밖에서 실행됨
- 전체 소요 시간과 별개로 디코딩 중 메인 스레드가 화면 갱신을 처리할 수 있는지 확인함

## 참고

- [Swift Evolution SE-0461 — Run nonisolated async functions on the caller's actor by default](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md)
