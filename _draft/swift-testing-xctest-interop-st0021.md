---
title: "[iOS, Swift] XCTest를 Swift Testing으로 옮겼는데 실패가 사라지는 이유"
excerpt: "기존 XCTAssert 헬퍼를 @Test에서 호출할 때 실패 보고가 달라지는 조건"
description: "Swift 6.4의 ST-0021 상호 운용 모드를 SwiftPM 테스트로 비교하고 #expect로 헬퍼를 옮기는 방법을 살펴봄"
categories: "iOS"
tags: [iOS, Swift, XCTest, SwiftTesting, SwiftPM]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## 이슈

- XCTest에서 사용하던 검증 함수를 `@Test`에서도 호출함
- 검증 값이 틀렸는데 테스트가 통과한 것으로 표시될 수 있음
- Swift 6.4에서는 두 프레임워크 사이의 실패 보고 방식이 달라짐

## 재현 조건

- Swift 6.4.2, macOS, SwiftPM의 tools version 6.4에서 실행함
- 아래 예제는 일부러 실패하도록 작성함. 실제 앱의 테스트에는 실패할 값을 그대로 남기지 않음
- iOS 앱에서는 같은 헬퍼를 테스트 타깃에 두고 Xcode의 테스트 결과를 확인할 수 있음. 아래 실행 결과는 macOS SwiftPM 기준임

빈 폴더에 다음 파일을 작성함.

`Package.swift`

```swift
// swift-tools-version: 6.4
import PackageDescription

let package = Package(
    name: "InteropCheck",
    targets: [.testTarget(name: "InteropTests")]
)
```

`Tests/InteropTests/InteropTests.swift`

```swift
import Testing
import XCTest

private func checkCount(_ count: Int) {
    XCTAssertEqual(count, 3)
}

final class LegacyTests: XCTestCase {
    func testLegacyHelper() {
        checkCount(2)
    }
}

@Test func newTestUsingLegacyHelper() {
    checkCount(2)
}

@Test func newTestUsingExpectation() {
    #expect(2 == 3)
}
```

## 원인

- `XCTAssertEqual`은 XCTest의 검증 API임
- 이전에는 Swift Testing에서 호출한 XCTest 검증의 실패가 무시될 수 있었음
- [ST-0021](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0021-targeted-interoperability-swift-testing-and-xctest.md)은 Swift 6.4에 구현됨. 상호 운용 모드에 따라 다른 프레임워크의 검증을 보고하는 방식이 달라짐

## 모드별 결과 확인

```bash
SWIFT_TESTING_XCTEST_INTEROP_MODE=none swift test --filter newTestUsingLegacyHelper
SWIFT_TESTING_XCTEST_INTEROP_MODE=limited swift test --filter newTestUsingLegacyHelper
SWIFT_TESTING_XCTEST_INTEROP_MODE=complete swift test --filter newTestUsingLegacyHelper
```

Swift 6.4.2에서 확인한 결과임. 테스트 프로세스의 종료 코드도 함께 확인함.

| 모드 | 결과 | 종료 코드 |
| --- | --- | --- |
| `none` | XCTest 실패가 보고되지 않고 통과함 | 0 |
| `limited` | 실패와 API 사용 경고가 경고로 기록되고 통과함 | 0 |
| `complete` | 검증 실패가 이슈로 기록되어 실패함. API 사용 경고도 표시됨 | 1 |

- 환경 변수를 지정하지 않은 실행에서도 이 예제의 `@Test`는 실패함
- Swift 패키지의 기본 모드는 `swift-tools-version`의 영향을 받음. 기존 Xcode 프로젝트는 사용하는 도구와 설정을 함께 확인함
- `none`으로 바꾸면 실패가 다시 누락될 수 있으므로 CI에서 통과 여부만 확인하지 않음

## 헬퍼를 Swift Testing으로 옮기기

Swift Testing 전용 헬퍼는 `#expect`를 사용함. XCTest에서도 함께 쓰는 헬퍼라면 호출하는 테스트의 프레임워크를 확인하고 필요한 부분부터 옮김.

```swift
import Testing

private func expectCount(_ count: Int) {
    #expect(count == 3)
}

@Test func countMatches() {
    expectCount(3)
}

@Test func countDiffers() {
    expectCount(2)
}
```

```bash
swift test --filter countMatches
swift test --filter countDiffers
```

- Swift 6.4.2에서 첫 테스트는 통과하고 두 번째 테스트는 실패함. 두 번째 결과에는 `count == 3`이 거짓이며 `count`가 2인 값이 표시됨
- 실패하는 테스트를 실행해 CI에서도 실패가 전달되는지 확인한 뒤 실제 기대값으로 수정함
- 모드별 비교와 교체 예제는 macOS SwiftPM에서 실행해 확인함. iOS 시뮬레이터 실행은 별도로 확인하지 않음

## 참고

- [Swift 6.4 릴리스](https://www.swift.org/blog/swift-6.4-released/)
- [ST-0021 상호 운용 제안서](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0021-targeted-interoperability-swift-testing-and-xctest.md)
- [ST-0021 수정 승인 공지](https://forums.swift.org/t/amended-st-0021-targeted-interoperability-between-swift-testing-and-xctest/86479)
- [WWDC26 Migrate to Swift Testing](https://developer.apple.com/videos/play/wwdc2026/267/)
