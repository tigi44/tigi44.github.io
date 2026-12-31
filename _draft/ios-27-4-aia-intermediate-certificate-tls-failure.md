---
title: "[iOS] 일부 기기에서만 HTTPS 요청이 실패할 때 중간 인증서 확인하기"
excerpt: "같은 API가 기기에 따라 다르게 동작한다면 서버가 전송한 인증서 목록부터 확인함"
description: "iOS 27.4 베타의 AIA 관련 보도를 계기로 TLS 체인 누락을 OpenSSL로 재현하고 서버 설정을 점검함"
categories: "iOS"
tags: [iOS, URLSession, TLS, Nginx]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## HTTP 상태 코드가 없는 경우

- 인증서 갱신 후 브라우저에서는 정상인데 일부 기기의 `URLSession` 요청만 실패함
- TLS 인증 단계에서 중단되면 서버의 HTTP 상태 코드가 없을 수 있음
- 다른 기기는 이미 중간 인증서를 갖고 있거나 인증서의 AIA(Authority Information Access)에 지정된 `caIssuers` 주소에서 보완할 수 있음

2026년 12월 iOS 27.4 베타에서 이 자동 조회가 중단됐다는 [관련 보도](https://dev.classmethod.jp/en/articles/ios-dev-weekly-changes-20261218/)가 있음. 베타 기기의 실제 동작과 정식 적용 버전은 추가 확인이 필요함. 아래는 자동 조회에 의존하지 않고 서버 설정을 확인하는 방법임.

## 서버가 실제로 보내는 목록

```bash
# 직접 관리하는 서비스의 호스트명으로 변경
host=api.example.test
openssl s_client -connect "$host:443" -servername "$host" \
  -showcerts -verify_hostname "$host" -verify_return_error </dev/null
```

- `-servername`으로 앱과 같은 호스트명을 SNI에 전달함
- `Certificate chain`에 표시된 서버 전송 목록과 로컬에서 검증에 사용한 경로를 구분함
- 첫 인증서의 issuer가 중간 CA인데 그 인증서가 전송 목록에 없다면 누락 여부를 확인함. 목록 개수만으로 정상 여부를 판단할 수 없음

## 같은 인증서로 비교

OpenSSL에서 테스트용 루트, 중간 CA, 서버 인증서를 각각 `root.pem`, `intermediate.pem`, `leaf.pem`으로 준비함. 서버 인증서의 SAN에 `api.example.test`가 있고 중간 CA가 서명한 경우임.

```bash
openssl verify -CAfile root.pem -verify_hostname api.example.test leaf.pem

openssl verify -CAfile root.pem -verify_hostname api.example.test \
  -untrusted intermediate.pem leaf.pem
```

실행 결과

```text
error 20 at 0 depth lookup: unable to get local issuer certificate
error leaf.pem: verification failed

leaf.pem: OK
```

두 경우 모두 신뢰한 루트는 같음. 두 번째 명령에서는 경로를 구성하는 데 필요한 중간 인증서를 추가로 제공함. 여기서 확인한 오류 번호는 OpenSSL 기준이며 iOS의 `URLError` 코드와는 다름.

## 서버 설정 변경

서버 인증서부터 발급자 순서로 결합함. 중간 CA가 여러 개라면 상위 중간 인증서까지 추가하고 일반적으로 신뢰 루트는 제외함.

```bash
cat leaf.pem intermediate.pem > fullchain.pem
```

```nginx
# server 블록 일부
ssl_certificate     /etc/nginx/tls/fullchain.pem;
ssl_certificate_key /etc/nginx/tls/leaf.key;
```

TLS를 CDN이나 로드밸런서에서 종료한다면 해당 지점의 인증서도 교체해야 함. 앱의 신뢰 검증을 끄면 다른 잘못된 인증서까지 허용하게 됨.

| 확인 대상 | 점검 항목 |
| --- | --- |
| API, 로그인, 이미지 도메인 | 리다이렉트 후 최종 호스트까지 각각 점검 |
| 복수 CDN 및 리전 | 같은 SNI로 각 운영 경로의 실제 전송 목록 비교 |
| 앱 | 기존 기기와 새 테스트 환경에서 동일 요청 비교 |

## 참고

- [OpenSSL s_client](https://docs.openssl.org/3.0/man1/openssl-s_client/)
- [NGINX — SSL certificate chains](https://nginx.org/en/docs/http/configuring_https_servers.html#chains)
- [Apple — iOS & iPadOS 27.4 Release Notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27_4-release-notes)
