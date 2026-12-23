---
title: "[iOS, Swift] MVVM Input/Output Pattern with async/await (1편)"
excerpt: "Combine으로 작성한 목록 조회 예제를 Swift 6의 async/await로 변경"
description: "UIKit에서 Input과 Output 구조를 유지하면서 DataSource, ViewModel, View의 연결 방식 변경"
categories: "iOS"
tags: [iOS, Swift, MVVM, Combine, UIKit, Concurrency]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## MVVM + Combine

- [기존 Input/Output 예제](https://tigi44.github.io/ios/iOS-MVVM+Combine-inputoutput-Pattern/)에서 `.fetch`를 전달하면 `.loadData([Model])`로 목록을 받음
- 한 번 요청할 때 목록 하나를 반환하는 경우를 기준으로 변경함

```swift
// 기존 ViewModel.trans(_:)의 핵심 부분
input
    .flatMap { _ in
        DataSource.shared.get()
            .map { Output.loadData($0) }
    }
    .eraseToAnyPublisher()
```

| 구분 | Combine 예제 | async/await 예제 |
| --- | --- | --- |
| View → ViewModel | `input.send(.fetch)` | `viewModel.send(.fetch)` |
| 목록 조회 | `get() -> AnyPublisher<[Model], Error>` | `get() async throws -> [Model]` |
| ViewModel → View | `sink`로 구독 | `onOutput` 클로저 호출 |
| 에러 처리 | `receiveCompletion`의 `.failure` | `catch`에서 `.failed` 전달 |

## MVVM + async/await

- Swift 6 언어 모드, UIKit, iOS 16 이상 기준
- 아래 세 코드 블록을 같은 파일에 작성함

### Model & DataSource

```swift
import UIKit

struct Model: Sendable {
    let title: String
}

protocol DataSource: Sendable {
    func get() async throws -> [Model]
}

actor DemoDataSource: DataSource {
    func get() async throws -> [Model] {
        try await Task.sleep(for: .milliseconds(300))
        return ["title1", "title2"].map { Model(title: $0) }
    }
}
```

- 기존 `Just` 예제와 동일한 목록을 300ms 지연 후 반환함
- 다른 액터로 전달되는 `Model`에 `Sendable`을 적용함. 저장 프로퍼티는 `String` 타입의 상수로 구성함

### ViewModel

```swift
enum Input {
    case fetch
}

enum Output {
    case loading
    case loadData([Model])
    case failed(String)
}

@MainActor
final class ListViewModel {
    private let source: any DataSource
    var onOutput: ((Output) -> Void)?

    init(source: any DataSource) {
        self.source = source
    }

    func send(_ input: Input) {
        switch input {
        case .fetch:
            onOutput?(.loading)
            Task { [weak self, source] in
                do {
                    let models = try await source.get()
                    self?.onOutput?(.loadData(models))
                } catch {
                    self?.onOutput?(.failed(error.localizedDescription))
                }
            }
        }
    }
}
```

- 동기 메서드인 `send(_:)`에서 `Task`를 생성함. 이 Task는 ViewModel의 메인 액터 격리를 상속함
- `source.get()`은 DemoDataSource 액터에서 실행되고, 결과를 받은 뒤 메인 액터에서 Output을 전달함

### View

```swift
@MainActor
final class ListViewController: UIViewController {
    private let viewModel = ListViewModel(source: DemoDataSource())

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground

        viewModel.onOutput = { [weak self] output in
            switch output {
            case .loading:
                self?.title = "조회 중…"
            case .loadData(let models):
                self?.title = models.map(\.title).joined(separator: ", ")
            case .failed(let message):
                self?.title = message
            }
        }

        viewModel.send(.fetch)
    }
}
```

- `UINavigationController`의 루트 화면에 `ListViewController`를 설정함
- `.loading`은 `send(_:)` 호출 즉시 전달되므로 먼저 `onOutput`을 연결해야 함

### 예상 결과

```text
.fetch
  → .loading          → 조회 중…
  → .loadData         → title1, title2
```

- 한 화면에서 한 번만 조회하는 예제임. 입력이 연속으로 들어오면 이전 요청이 늦게 완료될 수 있음
- 2편에서는 검색어 변경 시 이전 Task를 취소하고 최신 결과만 반영하는 방법을 다룸

## 참고

- [Apple · MainActor](https://developer.apple.com/documentation/swift/mainactor)
- [Swift · Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
