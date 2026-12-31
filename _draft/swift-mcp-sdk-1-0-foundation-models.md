---
title: "[iOS] Swift MCP SDK 1.0으로 Foundation Models 도구 호출 전에 승인받기"
excerpt: "온디바이스 모델이 외부 서버로 어떤 인자를 보내는지 호출 직전에 확인하는 방법"
description: "iOS 18 앱에서 iOS 26의 LanguageModelSession과 MCP 클라이언트를 연결하고 승인과 연결 종료를 처리함"
categories: "iOS"
tags: [iOS, Swift, MCP, FoundationModels]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## 도구 목록과 호출 권한

- 모델이 기기에서 실행돼도 MCP 서버로 전달한 도구 인자는 기기 밖으로 나감
- 예를 들어 일정 조회 도구를 한 번 허용해도 모델이 다음 요청에서 조회 기간을 변경할 수 있음
- 도구를 목록에 추가할 때와 실제 인자를 넣어 실행할 때를 구분해야 함

## 패키지 추가

Swift MCP SDK 1.0.0 기준 Swift tools 6.2.3 이상, iOS 18 이상이 필요함. 아래는 `Package.swift`의 패키지 의존성과 앱 타깃 의존성에 각각 넣을 항목임.

```swift
// Package.dependencies
.package(url: "https://github.com/modelcontextprotocol/swift-sdk.git",
         exact: "1.0.0")

// Target.dependencies
.product(name: "MCP", package: "swift-sdk")
```

`LanguageModelSession`을 사용하는 부분만 iOS 26 이상으로 제한함. SDK에 모듈이 포함됐는지, 실행 OS가 지원하는지, 실제 기기에서 모델을 사용할 수 있는지 각각 확인함.

## 호출 직전에 승인받기

인증이 필요 없는 개발용 HTTPS 서버에서 `lookup_events`를 제공한다고 가정함. 승인 화면 구현은 앱에서 주입함.

```swift
import Foundation
import MCP

#if canImport(FoundationModels)
import FoundationModels

@available(iOS 26.0, *)
func ask(
    endpoint: URL,
    question: String,
    confirm: @escaping @Sendable (MCP.Tool, [String: Value]) async throws -> Bool
) async throws -> String {
    guard case .available = SystemLanguageModel.default.availability else {
        return "현재 기기에서 모델을 사용할 수 없음"
    }

    let client = Client(name: "CalendarDemo", version: "1.0")
    do {
        let transport = HTTPClientTransport(endpoint: endpoint)
        _ = try await client.connect(transport: transport)
        let tools = try await client.listLanguageModelTools { tool, arguments in
            guard tool.name == "lookup_events" else { return false }
            return try await confirm(tool, arguments)
        }
        let session = LanguageModelSession(tools: tools)
        let response = try await session.respond(to: question)
        await client.disconnect()
        return response.content
    } catch {
        await client.disconnect()
        throw error
    }
}
#endif
```

- `endpoint`는 앱에서 신뢰한 서버로 고정함. 승인 화면에 서버, 도구 이름, 조회 기간 등 실제 전송 인자를 표시함
- `confirm`에서 UI를 갱신할 때는 MainActor에서 처리함. 취소하거나 인자가 예상 범위를 벗어나면 `false` 반환
- 서버가 보내는 `readOnlyHint`는 참고값임. 이 값만 보고 자동 승인하지 않음
- 위 코드는 단발성 질문 기준임. 대화를 이어가는 경우 마지막 도구 호출이 끝날 때까지 클라이언트를 유지함

## 거절 시 서버 호출 확인

모델의 답변 문구만으로 실제 실행 여부를 판단하기 어려움. 테스트 서버에서 도구 핸들러 진입 횟수를 기록함.

| 입력 | 기대 결과 |
| --- | --- |
| 허용 목록에 없는 도구 | 승인 화면과 서버 핸들러 모두 호출되지 않음 |
| 일정 조회를 요청하고 거절 | 해당 호출의 핸들러 실행 0회 |
| 동일한 도구에 다른 날짜를 전달 | 변경된 인자로 다시 승인 요청 |

통합 테스트에서 `InMemoryTransport.makePair()`를 사용하면 네트워크 없이 클라이언트와 서버를 연결할 수 있음. 아래는 두 끝점을 직접 사용한 테스트의 종료 부분임.

```swift
let pair = InMemoryTransport.makePair()
// 테스트에서 pair.client와 pair.server를 연결하고 요청 처리
await pair.client.disconnect()
await pair.server.disconnect()
```

실패 경로에서도 정리하고, 실제 기기에서는 모델 미지원 상태와 사용자 거절을 별도로 점검함.

## 참고

- [Swift MCP SDK 1.0.0](https://github.com/modelcontextprotocol/swift-sdk/releases/tag/1.0.0)
- [Foundation Models 가이드](https://github.com/modelcontextprotocol/swift-sdk/blob/1.0.0/Sources/MCP/MCP.docc/Articles/FoundationModelsGuide.md)
- [공식 클라이언트 예제](https://github.com/modelcontextprotocol/swift-sdk/blob/1.0.0/Examples/Snippets/Client/FoundationModels.swift)
