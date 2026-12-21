---
title: "[iOS] 로컬에서는 되는데 CI에서만 코드 서명이 실패할 때"
excerpt: "Archive와 Export 실패를 구분하고, CI 키체인과 타깃별 프로비저닝 프로파일을 확인하는 방법"
description: "macOS CI에서 iOS 코드 서명 오류의 원인을 좁히는 순서"
date: 2026-12-21 23:39:04 +0900
modified: 2026-12-21
categories: "iOS"
permalink: /ios/ios-code-signing-in-ci/
tags: [iOS, Xcode, CI, CodeSigning, ProvisioningProfile]
toc: true

header:
  teaser: /assets/images/teaser/swift-teaser.png
---

로컬 Xcode에서는 Archive가 되는데 CI에서 같은 커밋을 빌드하면 서명 오류가 날 때가 있다. 내 Mac의 로그인 키체인에는 서명에 필요한 개인 키가 있지만, CI는 다른 계정과 키체인으로 실행될 수 있다. 앱 본체의 프로파일이 있어도 위젯이나 알림 확장의 프로파일이 빠져 있을 수 있다.

이럴 때는 **실패 단계, 실패한 타깃, 해당 타깃이 사용하는 서명 자산** 순서로 확인한다. 아래 명령은 macOS 러너에서 실행할 수 있다. 인증서와 프로비저닝 프로파일의 기본 개념은 이전 글에 정리해 두었다. [iOS Code Signing]({{ "/ios/ios-code-signing/" | relative_url }})

## 1. Archive와 Export 중 어디서 실패했는지 확인

| 실패 지점 | 먼저 확인할 것 |
| --- | --- |
| `xcodebuild archive` | Archive에 사용한 빌드 구성, 실패한 타깃의 서명 설정, CI 키체인 |
| `xcodebuild -exportArchive` | `ExportOptions.plist`의 배포 방식과 팀, 수동 서명 시 타깃별 프로파일 매핑 |

로그 맨 아래에 `ARCHIVE FAILED`가 보이면 그 위의 서명 오류에서 Bundle Identifier와 타깃 이름을 찾는다. 예를 들어 아래 메시지는 알림 서비스 확장의 프로파일을 찾지 못했다는 뜻이다.

```text
No profiles for 'com.example.myapp.NotificationService' were found
```

로컬에서 비교할 때도 CI와 같은 Xcode 버전, scheme, 빌드 구성으로 Archive를 실행한다. 평소의 Debug 실행은 CI의 Release Archive와 서명 설정이 다를 수 있다.

## 2. CI에서 서명 ID를 사용할 수 있는지 확인

서명 자산을 준비하는 단계 직후에, `xcodebuild`를 실행하는 **같은 러너 계정**으로 확인한다.

```bash
security list-keychains -d user
security find-identity -v -p codesigning
```

예상한 서명 ID가 보이지 않으면 러너의 키체인 검색 목록부터 확인한다. 해당 키체인에 인증서와 그에 대응하는 개인 키가 모두 있어야 한다. `.cer` 파일에는 공개 인증서만 들어 있다. 둘 다 가져왔는데 유효한 서명 ID로 나오지 않는다면 인증서 만료와 신뢰 상태도 확인한다.

서명 ID가 보이는데 `codesign`에서 `errSecInteractionNotAllowed`가 발생하면, 키체인이 잠겨 있거나 CI 프로세스가 사용자 확인 없이 개인 키에 접근할 수 없는지 살펴본다.

## 3. 실패한 타깃의 프로파일을 확인

빌드 설정을 출력해 실패한 타깃의 Bundle Identifier, Team, 서명 방식을 확인한다.

```bash
xcodebuild -showBuildSettings \
  -workspace MyApp.xcworkspace \
  -scheme MyApp \
  -configuration Release \
  -destination 'generic/platform=iOS' |
  grep -E 'Build settings for action| (PRODUCT_BUNDLE_IDENTIFIER|DEVELOPMENT_TEAM|CODE_SIGN_STYLE|PROVISIONING_PROFILE_SPECIFIER) = '
```

워크스페이스, scheme, 빌드 구성은 CI의 Archive 단계에서 사용하는 값으로 바꾼다. 프로젝트 파일을 직접 빌드한다면 `-workspace MyApp.xcworkspace` 대신 `-project MyApp.xcodeproj`를 사용한다.

예를 들어 앱 본체가 `com.example.myapp`이고 알림 확장이 `com.example.myapp.NotificationService`라면 두 타깃의 설정을 각각 확인한다. 수동 서명으로 Export하는 경우 `ExportOptions.plist`의 `provisioningProfiles`에도 각 Bundle Identifier에 맞는 프로파일을 지정한다. 자동 서명을 사용한다면 CI의 서명 설정이 해당 팀과 타깃에 필요한 프로파일을 사용할 수 있는지 확인한다.

프로파일이 선택됐는데도 권한 관련 오류가 발생하면, 타깃이 요청하는 Entitlements와 프로파일이 허용하는 값을 비교한다. 예를 들어 앱과 확장이 같은 App Group을 쓴다면 그 그룹이 각 타깃의 프로파일에서 허용되는지 확인한다.

## 예제 검증 환경

키체인 진단과 빌드 설정 조회 명령은 macOS 15와 Xcode 16.4에서 실행했다. 실제 배포 인증서 없이 예제 앱과 알림 서비스 확장의 설정을 조회하는 범위로 검증했다.

## 로그별로 먼저 볼 항목

- **CI에서 서명 ID를 찾을 수 없다** → 러너의 키체인과 인증서·개인 키 쌍을 확인한다.
- **특정 Bundle Identifier의 프로파일을 찾을 수 없다** → 해당 타깃의 Team과 프로파일을 확인한다.
- **Archive는 되고 Export만 실패한다** → 배포 방식과 수동 서명의 타깃별 프로파일 매핑을 확인한다.

## 참고

- [Apple · Inside Code Signing: Provisioning Profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- [Apple · Entitlements Troubleshooting](https://developer.apple.com/library/archive/technotes/tn2415/_index.html)
