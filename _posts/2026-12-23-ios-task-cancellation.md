---
title: "[iOS, Swift] Task Cancellation — 이전 검색 결과가 다시 표시되는 이슈 (2편)"
excerpt: "검색어 변경과 화면 이탈 시 Task를 취소하고 늦게 도착한 응답을 제외하는 방법"
description: "Task.cancel()과 Task.checkCancellation()의 차이를 UIKit 검색 예제로 확인"
categories: "iOS"
tags: [iOS, Swift, Concurrency, Task, UIKit]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## 이슈

- `Swift` 검색 후 바로 `SwiftUI`로 검색어를 변경함
- 뒤늦게 도착한 `Swift` 응답으로 인해 화면에 `Swift` 검색 결과가 다시 노출됨

```text
  0ms  요청  Swift
100ms  요청  SwiftUI
200ms  응답  SwiftUI  → 화면에 SwiftUI 표시
800ms  응답  Swift    → 화면에 Swift 표시
```

## 원인

- 1편의 목록 조회를 검색어가 바뀔 때마다 호출하도록 변경함
- `@MainActor`에서도 첫 요청이 `await`로 대기하는 동안 다음 입력을 처리할 수 있음
- 아래는 ViewModel 내부의 문제 코드만 발췌함. 각 Task가 완료되는 순서대로 결과를 전달함

```swift
// 취소 처리 없이 async/await만 적용한 예시
func fetch(_ query: String) {
    Task {
        let models = try await source.get(query)
        onOutput?(.loadData(models))
    }
}
```

## 해결 방안

- `cancel()` 호출 시 Task에 취소 상태가 설정됨. 작업이 취소에 협조하지 않으면 정상적으로 값을 반환할 수도 있음
- 아래 예제에서는 새 입력이 들어오면 이전 Task를 취소하고, 응답을 반영하기 직전에 취소 여부를 확인함

### Input / Output

- Swift 6 언어 모드, UIKit, iOS 16 이상 기준
- 1편과 별도 예제임. 아래 Input / Output부터 DemoDataSource까지 같은 파일에 작성함

```swift
import UIKit

struct Model: Sendable {
    let title: String
}

enum Input {
    case fetch(String)
    case cancel
}

enum Output {
    case idle
    case loading
    case loadData([Model])
    case failed(String)
}

protocol DataSource: Sendable {
    func get(_ query: String) async throws -> [Model]
}
```

### ViewModel

- 마지막 `await` 이후 `Task.checkCancellation()` 호출 시 이미 취소된 Task라면 `CancellationError`가 발생함
- 취소 확인부터 화면에 결과를 전달할 때까지 같은 메인 액터에서 추가 중단 지점 없이 처리함

```swift
@MainActor
final class SearchViewModel {
    private let source: any DataSource
    private var searchTask: Task<Void, Never>?
    var onOutput: ((Output) -> Void)?

    init(source: any DataSource) {
        self.source = source
    }

    func send(_ input: Input) {
        searchTask?.cancel()
        searchTask = nil

        guard case .fetch(let text) = input else {
            onOutput?(.idle)
            return
        }

        let query = text.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !query.isEmpty else {
            onOutput?(.idle)
            return
        }

        searchTask = Task { [weak self, source] in
            do {
                let models = try await source.get(query)
                // 취소 후에도 값을 반환하는 API에 대응
                try Task.checkCancellation()
                self?.onOutput?(.loadData(models))
            } catch {
                // 이전 요청의 오류도 화면에서 제외
                guard !Task.isCancelled else { return }
                self?.onOutput?(.failed(error.localizedDescription))
            }
        }
        onOutput?(.loading)
    }
}
```

### View

- 화면에서 벗어나거나 검색어를 지우면 진행 중인 요청을 취소하고 결과를 비움

```swift
@MainActor
final class SearchViewController: UIViewController, UISearchResultsUpdating {
    private let search = UISearchController(searchResultsController: nil)
    private let label = UILabel()
    private let viewModel = SearchViewModel(source: DemoDataSource())

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        label.frame = view.bounds
        label.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        label.textAlignment = .center
        view.addSubview(label)

        search.obscuresBackgroundDuringPresentation = false
        search.searchResultsUpdater = self
        navigationItem.searchController = search

        viewModel.onOutput = { [weak self] output in
            switch output {
            case .idle:
                self?.label.text = nil
            case .loading:
                self?.label.text = "검색 중…"
            case .loadData(let models):
                self?.label.text = models.map(\.title).joined(separator: ", ")
            case .failed(let message):
                self?.label.text = message
            }
        }
    }

    func updateSearchResults(for searchController: UISearchController) {
        viewModel.send(.fetch(searchController.searchBar.text ?? ""))
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        viewModel.send(.cancel)
    }
}
```

## 이슈 재현용 DataSource

- `Task.sleep`은 취소 시 오류를 던지므로, 테스트용 지연은 별도 `Task.detached`에서 처리함
- 검색 Task를 취소해도 응답이 도착하는 상황을 재현하기 위함

```swift
actor DemoDataSource: DataSource {
    func get(_ query: String) async throws -> [Model] {
        let delay = query == "Swift" ? 800 : 100
        let response = Task.detached {
            try await Task.sleep(for: .milliseconds(delay))
            return [Model(title: query)]
        }
        return try await response.value
    }
}
```

- `UINavigationController`의 루트 화면으로 `SearchViewController`를 설정함
- `Swift` 입력 후 첫 응답보다 두 번째 응답이 먼저 도착하도록 700ms 이내에 `UI`를 추가함. 직접 입력 시 지연 시간을 3초로 늘려도 됨

### 예상 결과

| 조작 | 첫 요청이 돌아온 뒤 기대하는 화면 |
| --- | --- |
| Swift를 SwiftUI로 변경 | SwiftUI 결과 유지 |
| Swift를 입력하고 검색창 비우기 | 빈 화면 유지 |
| Swift를 입력하고 다른 화면으로 이동 | 사라진 화면에 결과 전달 없음 |

### 취소 확인 유무에 따른 차이

- 첫 번째 케이스에서 `Task.checkCancellation()`만 주석 처리해 비교함

```text
cancel()만 호출                 → SwiftUI 표시 → Swift로 변경됨
cancel() + checkCancellation()  → SwiftUI 표시 → SwiftUI 유지됨
```

- 이 예제에서는 이전 응답을 화면에 반영하지 않아도 별도 Task의 지연 작업은 끝까지 실행됨

## 참고

- [Apple · Task cancellation](https://developer.apple.com/documentation/swift/task/cancel())
- [Apple · MainActor](https://developer.apple.com/documentation/swift/mainactor)
- [Swift Programming Language · Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
