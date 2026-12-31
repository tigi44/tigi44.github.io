---
title: "[Swift] Release에서만 TaskGroup의 ID가 0으로 바뀌는 경우"
excerpt: "완료 순서를 정렬해도 사라지는 ID를 최적화 옵션별로 비교함"
description: "Swift 6.3과 6.4에서 보고된 do/catch 튜플 반환 오류를 재현하고 try?로 우회한 결과를 확인함"
categories: "iOS"
tags: [iOS, Swift, TaskGroup, Concurrency, LLVM]
toc: true
header:
  teaser: /assets/images/teaser/swift-teaser.png
---

## 완료 순서와 값 손실 구분하기

- 이미지 두 장을 동시에 요청하고 반환된 ID로 캐시에 저장한다고 가정함
- `[29, 17]`은 먼저 끝난 요청에 따라 가능한 결과임. `[0, 0]`이면 두 이미지가 같은 키에 저장될 수 있음
- [actor 이벤트 순서 문제](/ios/swift-nowait-oneway-methods-se0575/)와 구분하기 위해 결과를 정렬한 뒤 입력한 ID와 비교함

## 재현 코드

`Probe.swift`에 저장함. 실제 네트워크 대신 중단될 수 있는 `Task.sleep`을 사용하고 두 자식 작업에 다른 대기 시간을 지정함.

```swift
func fetch(_ key: Int) async throws -> [String] {
    try await Task.sleep(for: .milliseconds(key == 17 ? 8 : 1))
    return [String(key)]
}

@main
enum Probe {
    static func main() async {
        let keys = [17, 29]
        let actual = await withTaskGroup(of: (Int, [String]?).self) { group in
            for key in keys {
                group.addTask {
                    do {
                        return (key, try await fetch(key))
                    } catch {
                        return (key, nil)
                    }
                }
            }

            var received: [Int] = []
            for await (key, _) in group {
                received.append(key)
            }
            return received.sorted()
        }

        print(actual)
        precondition(actual == keys.sorted(), "Unexpected task IDs")
    }
}
```

`assert`는 일반적인 `-O` 빌드에서 검사하지 않으므로 `precondition`을 사용함. 아래 명령은 실패한 경우 종료 상태도 표시하고 다음 설정을 계속 검사함.

```bash
swiftc --version
for flag in -Onone -O -Osize; do
    echo "$flag"
    swiftc -parse-as-library "$flag" Probe.swift -o probe || exit 1
    ./probe || echo "exit $?"
done
```

## 한 곳에서 튜플 반환하기

예제에서는 요청 실패 시 이미 `nil`을 반환하므로 `group.addTask` 부분만 아래처럼 바꿈. 오류 정보를 구분해야 한다면 `try?`를 쓰면 안 됨.

```swift
group.addTask {
    return (key, try? await fetch(key))
}
```

## 실행 결과

Linux x86_64, Swift 6.4.4에서 위 코드를 변경 전후로 각각 빌드함.

| swiftc | `do/catch` | `try?` |
| --- | --- | --- |
| `-Onone` | `[17, 29]` | `[17, 29]` |
| `-O` | `[0, 0]` | `[17, 29]` |
| `-Osize` | `[0, 0]` | `[17, 29]` |

`[0, 0]`일 때 프로세스가 종료되는 건 예제의 `precondition` 때문임. 검사하지 않으면 잘못된 값이 그대로 사용될 수 있음.

## 첫 번째 값만 사라지는 이유

[Swift 이슈 #94708](https://github.com/swiftlang/swift/issues/94708)에는 Apple Swift 6.3.3에서도 같은 현상이 보고됨. 이슈의 분석에 따르면 LLVM의 Dead Store Elimination 단계에서 코루틴 종료 경로를 고려하지 못해 튜플의 첫 필드를 기록하는 명령이 제거됨.

[LLVM 수정 사항](https://github.com/llvm/llvm-project/pull/238017)이 병합됐어도 현재 사용하는 툴체인에 포함됐는지는 따로 확인해야 함. 위 결과는 모든 튜플이나 모든 Swift 버전에 일반화할 수 없음.

## CI에서 확인할 부분

- Release 작업에서 실제 사용하는 최적화 옵션과 `swiftc --version`을 함께 기록함
- 결과 개수만 비교하면 두 경우 모두 2개라서 통과함. 정렬한 ID 목록을 비교하면 중복과 누락도 잡을 수 있음
- CI에서는 각 옵션을 별도 작업으로 실행하고 `./probe`가 실패하면 해당 작업도 실패하도록 함. 위 비교용 반복문의 `|| echo`는 제거함
- 오류를 전달해야 한다면 [Swift 이슈 #93118](https://github.com/swiftlang/swift/issues/93118)의 별도 함수로 분리하는 방법도 검토함. 수정한 코드로 동일한 회귀 테스트를 다시 실행함
