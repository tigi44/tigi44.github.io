---
title: "[iOS, Swift] Why an XCTest Failure Can Disappear in Swift Testing"
excerpt: "Compare failure reporting when a Swift Testing test calls an XCTest helper"
description: "Reproduce XCTest interoperability modes in Swift 6.4 and migrate a shared assertion to #expect"
categories: "iOS"
tags: [iOS, Swift, XCTest, SwiftTesting, SwiftPM]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## The issue

- A test moves from `XCTestCase` to `@Test` and still calls an existing assertion helper.
- With some interoperability settings, the test can pass even when the helper receives the wrong value.
- Swift 6.4 implements [ST-0021](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0021-targeted-interoperability-swift-testing-and-xctest.md), which defines how the two frameworks report these assertions.

## Reproduce it

The following example was run with Swift 6.4.2 on macOS using SwiftPM tools version 6.4. The assertions deliberately fail. The results below come from SwiftPM. An iOS simulator run was not verified.

Create these files in an empty directory.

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

## Why the result changes

- `XCTAssertEqual` reports through XCTest.
- Before the interoperability changes, a failing XCTest assertion called from a Swift Testing test could be ignored.
- ST-0021 defines modes that control how a framework handles assertions from the other framework. The default for a Swift package depends on its `swift-tools-version`. Check the toolchain and project settings when testing an existing Xcode project.

Run the same test with each mode.

```bash
SWIFT_TESTING_XCTEST_INTEROP_MODE=none swift test --filter newTestUsingLegacyHelper
SWIFT_TESTING_XCTEST_INTEROP_MODE=limited swift test --filter newTestUsingLegacyHelper
SWIFT_TESTING_XCTEST_INTEROP_MODE=complete swift test --filter newTestUsingLegacyHelper
```

The Swift 6.4.2 run produced these results.

| Mode | Result | Exit code |
| --- | --- | --- |
| `none` | The XCTest failure is not reported and the test passes | 0 |
| `limited` | The failure and API usage are reported as warnings, and the test passes | 0 |
| `complete` | The assertion is recorded as a failure, with an API usage warning | 1 |

Without the environment override, the example also failed in the tested package. A passing exit code in `none` or `limited` mode therefore does not establish that the assertion passed. Inspect the test report as well.

## Move the helper to Swift Testing

For a helper used only by Swift Testing tests, replace the assertion with `#expect`. If both frameworks still call the helper, check those call sites as you migrate it.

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

With Swift 6.4.2, `countMatches` passed and `countDiffers` failed. The failure showed that `count` was 2. Use an intentionally failing case to confirm that your CI reports the failure, then replace the sample values with the real test cases.

## References

- [Swift 6.4 release](https://www.swift.org/blog/swift-6.4-released/)
- [ST-0021 targeted interoperability proposal](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0021-targeted-interoperability-swift-testing-and-xctest.md)
- [ST-0021 amendment announcement](https://forums.swift.org/t/amended-st-0021-targeted-interoperability-between-swift-testing-and-xctest/86479)
- [WWDC26 Migrate to Swift Testing](https://developer.apple.com/videos/play/wwdc2026/267/)
