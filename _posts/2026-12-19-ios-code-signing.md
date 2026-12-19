---
title: "[iOS] Code Signing"
excerpt: "인증서, 프로비저닝 프로파일, Entitlements의 관계와 아카이브 서명 오류를 확인하는 방법"
description: "iOS 앱 서명의 구성 요소와 Xcode에서 서명 오류를 확인하는 순서"
modified: 2026-12-19
categories: "iOS"
tags: [iOS, Xcode, CodeSigning, Certificate, ProvisioningProfile]
permalink: /ios/ios-code-signing/
toc: true

header:
  teaser: /assets/images/teaser/swift-teaser.png
---

Xcode에서 앱이 빌드되더라도 기기에 설치하거나 App Store Connect에 업로드할 때 서명 오류가 날 수 있다. 어떤 인증서로 앱에 서명했는지, 프로비저닝 프로파일이 어떤 앱과 권한을 허용하는지, 앱이 실제로 어떤 권한을 요청하는지 순서대로 보면 원인을 좁히기 쉽다.

## 앱 서명에 필요한 것

| 항목 | 역할 |
| --- | --- |
| 서명 인증서와 개인 키 | 인증서와 그에 대응하는 개인 키를 합쳐 서명 ID를 구성한다. 인증서만 키체인에 있고 개인 키가 없으면 그 ID로 서명할 수 없다. |
| App ID와 Bundle Identifier | Bundle Identifier는 앱을 식별하는 문자열이다. 개발자 계정에 등록한 App ID는 앱 식별자와 사용할 수 있는 기능을 연결한다. |
| 프로비저닝 프로파일 | Apple이 서명한 파일이다. 어떤 인증서로 어느 앱에 서명할 수 있는지, 어느 권한이 허용되는지, 유효 기간은 언제까지인지 제한한다. 개발용과 Ad Hoc 프로파일에는 허용 기기 목록도 들어간다. |
| Entitlements | 코드 서명에 포함되는 권한 정보다. Push Notifications나 App Groups처럼 앱이 실제로 요청하는 권한을 담는다. 앱이 요청하는 프로비저닝 관련 권한은 프로파일에서도 허용되어야 한다. |

### 인증서와 개인 키

수동으로 서명 인증서를 발급할 때는 키체인 접근에서 CSR(Certificate Signing Request)을 생성한다. 이때 만들어진 개인 키는 키체인에 저장된다. Apple Developer 계정에 CSR을 제출하고 발급받은 인증서를 가져오면, 키체인에서 인증서가 기존 개인 키와 짝을 이룬다. Xcode의 자동 서명을 사용하면 Xcode가 프로젝트에 필요한 서명 자산을 관리한다.

### 배포 방식별 프로파일

| 배포 방식 | 사용 범위 |
| --- | --- |
| Development | 등록한 기기에서 개발 빌드를 설치하고 테스트할 때 사용한다. |
| Ad Hoc | 등록한 기기에 배포용 빌드를 직접 설치할 때 사용한다. |
| App Store Connect | TestFlight와 App Store 배포를 위해 빌드를 제출할 때 사용한다. App Store 배포본은 Apple이 다시 서명한다. |
| In-House (Enterprise) | Apple Developer Enterprise Program에 가입한 조직에서 내부 앱을 배포할 때 사용한다. |

## 서명 오류가 나면 확인할 순서

1. **실패하는 구성과 타깃을 확인한다.** Xcode의 Signing & Capabilities에서 아카이브에 쓰는 빌드 구성의 Team과 Bundle Identifier를 확인한다. 위젯이나 알림 서비스 확장이 있다면 해당 타깃의 설정도 각각 확인한다.
2. **빌드 환경의 서명 ID를 확인한다.** 로컬에서는 성공하고 CI에서만 실패하면, CI에서 실행 중인 계정이 올바른 키체인과 개인 키에 접근할 수 있는지 먼저 확인한다. Xcode Organizer에서 내보내기나 업로드에 실패했다면 배포 로그에서 어느 타깃이 실패했는지 확인한다.
3. **실제 아카이브를 확인한다.** 프로젝트의 설정 화면과 아카이브에 포함된 서명 정보가 다를 수 있다. 문제가 난 빌드의 앱이나 확장에서 실제 Entitlements를 확인하고, 프로파일이 포함된 경우 그 파일의 허용 값과 비교한다.

### 아카이브에서 직접 확인하기

아래 명령은 macOS에서 실행한다. 예제 경로를 실제 `.xcarchive` 안의 `.app` 경로로 바꾼다.

```bash
APP="/path/to/MyApp.xcarchive/Products/Applications/MyApp.app"

# 빌드 환경에서 사용할 수 있는 코드 서명 ID
security find-identity -v -p codesigning

# 앱이 실제로 요청하는 Entitlements
codesign -d --entitlements :- "$APP"

# 아카이브에 프로파일이 포함되어 있을 때만 실행
security cms -D -i "$APP/embedded.mobileprovision" |
  plutil -extract Entitlements xml1 -o - -
```

예를 들어 알림 권한과 관련된 오류가 발생하면 앱 서명의 `aps-environment`와 프로파일의 허용 값을 비교한다. 기기에 직접 설치하는 빌드라면 프로파일의 만료일과 등록 기기 목록도 확인한다. 에러에 확장 타깃이 표시되면 `.app` 안의 `PlugIns/*.appex` 중 해당 확장에서 같은 확인을 한다.

## 참고

- [Apple TN3125 · Inside Code Signing: Provisioning Profiles](https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles)
- [Apple TN2415 · Entitlements Troubleshooting](https://developer.apple.com/library/archive/technotes/tn2415/_index.html)
- [Apple Developer · Certificates overview](https://developer.apple.com/help/account/certificates/certificates-overview/)
- [관련 글 · Code Signing XCFramework]({{ "/ios/iOS-Code-Signing-XCFramework/" | relative_url }})
