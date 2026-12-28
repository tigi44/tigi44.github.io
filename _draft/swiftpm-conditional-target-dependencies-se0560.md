---
title: "[SwiftPM] #if DEBUG로 감쌌는데 DebugMenu가 빌드되는 이유 (SE-0560)"
excerpt: "Debug 전용 코드를 제외하는 조건과 타깃 의존성을 제외하는 조건의 차이"
description: "SwiftPM의 빌드 구성별 타깃 의존성 제안과 Debug, Release 빌드 로그를 비교하는 방법"
categories: "iOS"
tags: [iOS, Swift, SwiftPM, CocoaPods]
toc: true
header:
  teaser: /assets/images/teaser/swift-teaser.png
---

## 이슈

CocoaPods에서 Debug 구성에만 넣었던 메뉴를 SwiftPM으로 옮기는 경우.

```ruby
pod 'DebugMenu', :configurations => ['Debug']
```

SwiftPM에서는 같은 이름의 로컬 타깃을 만들고 사용하는 코드만 감쌌다고 가정함.

```swift
#if DEBUG
import DebugMenu
#endif
```

```swift
// Package.swift의 targets 일부
.target(name: "AppCore", dependencies: ["DebugMenu"]),
.target(name: "DebugMenu")
```

`DEBUG`가 정의되지 않으면 import 구문은 제외됨. 하지만 `AppCore`가 `DebugMenu`에 의존한다는 선언은 Release에서도 그대로 남아 있음.

## 타깃 의존성에 조건 추가

[SE-0560](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0560-swiftpm-build-configuration-conditional-target-dependencies.md)은 승인된 제안임. 아래는 제안서의 tools version을 사용한 예시이며 해당 API가 구현된 툴체인이 필요함. 헤더만 바꿔서 기존 SwiftPM에 기능을 추가할 수는 없음.

```swift
// swift-tools-version: 6.5
import PackageDescription

let package = Package(
    name: "Sample",
    targets: [
        .target(
            name: "AppCore",
            dependencies: [
                .target(name: "DebugMenu",
                        condition: .when(configuration: .debug)),
                .target(name: "CrashReporter",
                        condition: .when(configuration: .release))
            ]
        ),
        .target(name: "DebugMenu"),
        .target(name: "CrashReporter")
    ]
)
```

- `Sources/<타깃명>/`에 각 타깃의 Swift 파일을 하나 이상 둠
- 외부 패키지의 제품이라면 `.target` 대신 `.product(name:package:condition:)`에 같은 조건을 전달함
- 조건에서 빠진 모듈은 사용할 수 없으므로 호출부도 함께 분기함

```swift
// Sources/AppCore/AppCore.swift
#if canImport(DebugMenu)
import DebugMenu
#endif

#if canImport(CrashReporter)
import CrashReporter
#endif
```

## Release 빌드 확인

다른 타깃에서 두 모듈을 참조하지 않는 경우를 기준으로 함. 이전 빌드의 모듈이 검색 경로에 남지 않도록 경로를 분리함.

```bash
swift build --target AppCore -c debug --scratch-path .build/debug-check -v > debug.log 2>&1
swift build --target AppCore -c release --scratch-path .build/release-check -v > release.log 2>&1
grep -E -- '-module-name (DebugMenu|CrashReporter)' debug.log release.log
```

두 빌드가 성공했을 때 새 빌드 경로에서 기대하는 컴파일 대상은 다음과 같음.

| 구성 | DebugMenu | CrashReporter |
| --- | --- | --- |
| Debug | 포함 | 제외 |
| Release | 제외 | 포함 |

- `canImport`는 모듈을 가져올 수 있는지 검사함. Release 바이너리에서 제외됐다는 증거로 사용하지 않음
- 외부 패키지 버전을 결정하는 과정은 그대로 진행됨. `Package.resolved`에 남아 있어도 해당 제품이 링크됐다고 판단할 수 없음
- 앱에 다른 의존 경로가 있다면 Archive의 링크 명령과 Link Map까지 확인함

## 참고

- [SE-0273 — Package Manager Conditional Target Dependencies](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0273-swiftpm-conditional-target-dependencies.md)
- [SwiftPM 구현 PR](https://github.com/swiftlang/swift-package-manager/pull/10529)
- [Swift Build 구현 PR](https://github.com/swiftlang/swift-build/pull/1427)
