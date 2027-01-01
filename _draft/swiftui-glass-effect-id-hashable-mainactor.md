---
title: "[SwiftUI] Hashable인 메뉴 ID를 glassEffectID에 넘기면 왜 컴파일이 실패할까?"
excerpt: "문자열 대신 enum을 사용했을 때 발생하는 MainActor 격리 오류를 Swift 컴파일러로 재현함"
description: "Swift 6.4.4에서 Hashable과 Sendable을 요구하는 함수에 메뉴 ID를 전달하고 기본 격리 설정에 따라 결과를 비교함"
categories: "iOS"
tags: [iOS, Swift, SwiftUI, MainActor, Sendable]
toc: true
header:
  teaser: /assets/images/teaser/swiftui-teaser.png
---

## 문자열을 enum으로 변경한 경우

SwiftUI에서 두 메뉴의 유리 효과를 구분하려고 `glassEffectID`에 문자열을 전달함. 오타를 방지하기 위해 메뉴 ID를 enum으로 변경함.

```swift
// 변경 전
.glassEffectID("status", in: namespace)

// 변경 후
.glassEffectID(MenuID.status, in: namespace)
```

`MenuID`에 `Hashable`을 채택했는데 아래와 같은 오류가 발생할 수 있음.

```text
main actor-isolated conformance of 'MenuID' to 'Hashable' cannot satisfy conformance requirement for a 'Sendable' type parameter
```

[ShoutKit의 메뉴 구현](https://github.com/cascadiacollections/shoutkit/pull/193)과 [SakuraCord의 프로필 메뉴](https://github.com/Therewasnta12/SakuraCord-iOS/pull/553)에서도 같은 제약을 확인할 수 있음.

## SwiftUI를 제외하고 재현하기

`glassEffectID`가 ID에 요구하는 `Hashable & Sendable` 제약만 남김. 아래 내용을 `ID.swift`에 저장함.

```swift
enum MenuID: Hashable {
    case status, accounts
}

func accept<ID: Hashable & Sendable>(_ id: ID) {}

@MainActor
func showMenu() {
    accept(MenuID.status)
}
```

기본 격리 설정만 변경해서 타입 검사를 실행함. Swift 6.2에 도입된 `-default-isolation` 옵션을 사용함.

```bash
swiftc --version
swiftc -typecheck -swift-version 6 -default-isolation MainActor ID.swift
swiftc -typecheck -swift-version 6 -default-isolation nonisolated ID.swift
```

Linux x86_64, Swift 6.4.4에서 첫 번째 타입 검사는 `accept(MenuID.status)`에서 실패함. 두 번째 검사는 통과함.

## 호출하는 쪽도 MainActor인데?

`showMenu()`는 이미 `@MainActor`로 선언돼 있음. 오류 메시지에서 확인할 부분은 `conformance`임.

- 기본 격리가 `MainActor`이면 위 예제의 `MenuID`가 `Hashable`을 구현한 방식도 MainActor에 격리될 수 있음
- `accept`의 `ID`에는 `Sendable` 제약이 있음. 이 제약은 `SendableMetatype` 요구도 포함함
- 따라서 특정 actor에서만 사용할 수 있는 `Hashable` 준수를 이 자리에 넘길 수 없음

현재 호출이 어디서 실행되는지와 제네릭 함수가 전달받은 타입의 `Hashable` 구현을 어디서 사용할 수 있는지는 별개의 문제임.

## 메뉴 ID만 격리에서 제외하기

`MenuID`는 두 메뉴를 구분하는 값만 갖고 UI 상태를 참조하지 않음. 선언 앞에 `nonisolated`를 추가함.

```swift
nonisolated enum MenuID: Hashable {
    case status, accounts
}
```

나머지 코드는 유지하고 enum 선언만 바꿔서 다시 확인함.

| 선언 | 기본 격리 MainActor | 기본 격리 nonisolated |
| --- | --- | --- |
| `enum MenuID: Hashable` | 실패 | 통과 |
| `enum MenuID: Hashable, Sendable` | 실패 | 통과 |
| `nonisolated enum MenuID: Hashable` | 통과 | 통과 |

이 예제에서는 `Sendable`을 명시하는 것만으로는 격리된 `Hashable` 준수 문제가 해결되지 않았음.

## SwiftUI 적용 예제

iOS 26 이상에서 사용하는 예제임. 두 버튼에 같은 namespace를 전달하고 각각 다른 ID를 지정함. 위에서 수정한 `MenuID`는 뷰 밖에 선언함.

```swift
import SwiftUI

@available(iOS 26.0, *)
struct MenuButtons: View {
    @Namespace private var namespace
    @State private var selection: MenuID?

    var body: some View {
        GlassEffectContainer {
            HStack {
                Button("Status") { selection = .status }
                    .glassEffect()
                    .glassEffectID(MenuID.status, in: namespace)

                Button("Accounts") { selection = .accounts }
                    .glassEffect()
                    .glassEffectID(MenuID.accounts, in: namespace)
            }
        }
    }
}
```

- 버튼의 선택 상태는 뷰에서 계속 관리함. 앱 전체의 기본 격리 설정을 변경할 필요가 없음
- ID에 화면 객체나 가변 상태가 포함돼 있다면 `nonisolated`를 붙이기 전에 식별에 필요한 값만 분리할 수 있는지 확인함

표의 결과는 Swift 컴파일러로 제네릭 제약을 검사한 결과임. SwiftUI 화면의 빌드와 전환 효과는 iOS SDK에서 별도 확인이 필요함.

## 참고

- [SE-0466 — Control default actor isolation inference](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md)
- [SE-0470 — Global-actor isolated conformances](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0470-isolated-conformances.md)
- [Swift 6.2 Released](https://www.swift.org/blog/swift-6.2-released/)
