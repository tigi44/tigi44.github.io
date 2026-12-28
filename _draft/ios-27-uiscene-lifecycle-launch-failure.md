---
title: "[iOS, UIKit] iOS 27 SDK로 빌드한 앱이 실행되지 않을 때 UIScene 설정 확인하기"
excerpt: "기존 단일 창 앱에서 AppDelegate의 UIWindow를 SceneDelegate로 옮기는 방법"
description: "빌드된 Info.plist의 Scene 구성과 첫 화면 생성, 푸시 알림 진입 경로를 확인함"
categories: "iOS"
tags: [iOS, UIKit, UIScene, SceneDelegate, APNs]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## 실행 환경 확인

- iOS 26에서 Scene 생명주기 관련 경고가 발생했던 UIKit 앱을 iOS 27 SDK로 다시 빌드한 경우
- iOS 27에서 실행에 실패하면 배포 대상 버전과 실제 빌드에 사용한 SDK 버전을 구분해서 확인함
- 아래 예제는 iOS 13 이상, 스토리보드 없이 코드로 첫 화면을 구성하는 단일 창 앱 기준

```bash
# macOS에서 빌드한 .app 경로 지정
app="/path/to/Sample.app"
plutil -extract DTSDKName raw "$app/Info.plist"
plutil -extract UIApplicationSceneManifest xml1 -o - "$app/Info.plist"
```

Xcode에서 Info.plist를 자동 생성하는 경우에도 최종 앱 번들의 값을 확인함. Scene 설정이 이미 있다면 기존 구성의 역할과 delegate 클래스명부터 대조함.

## 단일 창 구성

Info.plist 최상위 `dict` 안에 추가할 항목임. 기존에 같은 키가 있다면 해당 항목을 수정함.

```xml
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <false/>
    <key>UISceneConfigurations</key>
    <dict>
        <key>UIWindowSceneSessionRoleApplication</key>
        <array>
            <dict>
                <key>UISceneConfigurationName</key>
                <string>Default Configuration</string>
                <key>UISceneDelegateClassName</key>
                <string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
            </dict>
        </array>
    </dict>
</dict>
```

- Scene 생명주기를 채택해도 여러 창을 지원할 필요는 없음
- 정적 구성 하나를 사용하면 `application(_:configurationForConnecting:options:)` 구현을 생략할 수 있음
- 빌드 결과에 `$(PRODUCT_MODULE_NAME)`이 그대로 남지 않고 실제 모듈명으로 치환됐는지 확인함

## UIWindow 생성 위치 변경

기존 `AppDelegate`에서 사용하던 `window` 프로퍼티와 첫 화면 생성 코드를 옮김.

```swift
import UIKit

final class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?

    func scene(_ scene: UIScene,
               willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }

        let root = UIViewController()
        root.view.backgroundColor = .systemIndigo

        let window = UIWindow(windowScene: windowScene)
        window.rootViewController = root
        self.window = window
        window.makeKeyAndVisible()
    }
}
```

예상 결과는 남색 배경의 첫 화면이 표시되는 것임. 콜백에 진입했는데 화면이 뜨지 않으면 `windowScene` 연결과 `self.window` 보관 여부를 확인함.

| 작업 | 이전 위치 | 변경 후 |
| --- | --- | --- |
| 앱 공통 초기화 | `application(_:didFinishLaunchingWithOptions:)` | AppDelegate에 유지 |
| 첫 화면 생성 | `application(_:didFinishLaunchingWithOptions:)` | `scene(_:willConnectTo:options:)` |
| 화면 활성화 | `applicationDidBecomeActive(_:)` | `sceneDidBecomeActive(_:)` |
| 화면 상태 저장 | `applicationDidEnterBackground(_:)` | `sceneDidEnterBackground(_:)` |

## 푸시로 실행할 때

- APNs 등록 호출과 디바이스 토큰 수신은 AppDelegate에서 확인함
- 알림을 눌러 새 Scene이 연결된 경우 `connectionOptions.notificationResponse`를 확인함
- 기존 Scene으로 복귀하는 경우에는 `UNUserNotificationCenterDelegate`의 응답 처리 경로도 확인함

앱 실행 실패로 등록 코드에 도달하지 못한 경우와 등록 요청 후 실패 콜백이 호출된 경우를 구분함. Scene을 도입했다고 토큰이 새로 발급되는 것은 아님.

## 확인할 항목

같은 소스를 iOS 26 SDK와 iOS 27 SDK로 각각 빌드한 뒤 iOS 27에서 실행해 비교함. 신규 설치와 업데이트 설치에서 앱 초기화, Scene 연결, 첫 화면 표시, 알림 진입 순서를 따로 기록함. 실제 기기의 종료 로그와 APNs 동작은 추가 확인이 필요함.

## 참고

- [Apple — Transitioning to the UIKit scene-based life cycle](https://developer.apple.com/documentation/uikit/transitioning-to-the-uikit-scene-based-life-cycle)
- [Apple — TN3187](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)
