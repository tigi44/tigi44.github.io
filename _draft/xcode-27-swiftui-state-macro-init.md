---
title: "[iOS, SwiftUI] Xcode 27에서 @State init 코드가 컴파일되지 않거나 값이 버려지는 이유"
excerpt: "@State 매크로 전환 후 init의 초기화 순서와 초기값을 수정하는 방법"
description: "Xcode 27의 @State 매크로에서 used before being initialized 오류, init 대입값 유실, memberwise initializer 오류를 확인함"
categories: "iOS"
tags: [iOS, Swift, SwiftUI, Xcode]
toc: true
header:
  teaser: /assets/images/teaser/swiftui-teaser.png
---

## 이슈

- Xcode 27로 빌드하면 `@State`가 property wrapper 대신 매크로를 사용함
- 기존 `init` 코드에서 빌드 오류가 발생하거나, 전달한 값 대신 선언의 초기값이 표시될 수 있음
- 아래 예제는 Xcode 27 이상에서 빌드하는 경우 기준

## 초기화 순서 오류

```swift
import SwiftUI

struct CounterView: View {
    let name: String
    @State private var count: Int

    init(name: String) {
        self.count = 42      // name 초기화 전에 @State에 대입
        self.name = name
    }

    var body: some View { Text("\(name): \(count)") }
}
```

```text
error: variable 'self.count' used before being initialized
```

- 코드에 따라 `'self' used in property access '_count' before 'super.init' call`로 표시될 수 있음
- 매크로가 만든 저장 프로퍼티 `_count`에 대입하기 전에 나머지 저장 프로퍼티를 초기화해야 함

```swift
init(name: String) {
    self.name = name     // @State가 아닌 프로퍼티를 먼저 초기화
    self.count = 42
}
```

## init에서 전달한 값이 버려지는 경우

```swift
import SwiftUI

struct StartCountView: View {
    @State private var count: Int = 0

    init(start: Int) {
        self.count = start   // 선언의 0이 우선함
    }

    var body: some View { Text("\(count)") }
}
```

- 컴파일 오류가 없어도 `StartCountView(start: 42)`에는 `0`이 표시됨
- `init`에서 값을 정하는 프로퍼티는 선언의 초기값을 제거함

```swift
import SwiftUI

struct StartCountView: View {
    @State private var count: Int   // 인라인 초기값 제거

    init(start: Int) {
        self.count = start
    }

    var body: some View { Text("\(count)") }
}
```

예상 결과

| 코드 | `StartCountView(start: 42)` |
| --- | --- |
| 수정 전 | `0` |
| 수정 후 | `42` |

- `start`는 최초 상태값임. 같은 identity의 View에 다른 `start`를 전달해도 `count`는 갱신되지 않음
- 부모 값의 변경을 계속 반영해야 한다면 `let`이나 `@Binding` 사용을 검토함

## extension의 init에서 호출이 실패하는 경우

- 모든 저장 프로퍼티가 `private`이고 직접 선언한 `init`이 없는 View를 extension에서 생성하던 코드
- `@State`가 있으면 private memberwise initializer가 합성되지 않음

```swift
import SwiftUI

struct BadgeView: View {
    @State private var count = 0
    private let limit: Int

    var body: some View { Text("\(count)/\(limit)") }
}

extension BadgeView {
    init(start: Int) {
        self.init(count: start, limit: 100)   // error: no exact matches in call to initializer
    }
}
```

필요한 initializer를 직접 선언함. 여기서도 `count`의 인라인 초기값은 제거해야 함

```swift
struct BadgeView: View {
    @State private var count: Int
    private let limit: Int

    private init(count: Int, limit: Int) {
        self.limit = limit
        self.count = count
    }

    var body: some View { Text("\(count)/\(limit)") }
}
```

## 다른 property wrapper와 함께 선언한 경우

- `@State` 프로퍼티에 다른 property wrapper를 조합하면 둘 다 `_count`를 만들면서 충돌함

```text
error: invalid redeclaration of synthesized property '_count'
```

- 추가한 wrapper를 제거하고, 값 제한 같은 처리는 값을 변경하는 코드로 옮김

## 점검 순서

- `used before being initialized` → `@State` 대입을 다른 저장 프로퍼티 초기화 뒤로 이동
- `@State`에 선언 초기값과 `init` 대입이 함께 있음 → 하나만 남김. 빌드 오류가 없는 곳도 확인
- extension의 initializer 호출 실패 → 필요한 `init`을 직접 선언

## 참고

- [Apple TN3211 · Resolving SwiftUI source incompatibilities for State and ContentBuilder](https://developer.apple.com/documentation/technotes/tn3211-resolving-swiftui-source-incompatibilities-for-state-and-contentbuilder){:target="_blank"}
- [Apple · State](https://developer.apple.com/documentation/swiftui/state){:target="_blank"}
