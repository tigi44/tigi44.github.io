---
title: "[Xcode, iOS] Xcode 27.3 xctrace triage와 --object-graph로 행·SwiftUI·Task 그래프 자동 점검하기"
excerpt: "Instruments UI를 열지 않고 CLI에서 행 리포트, SwiftUI Cause & Effect Graph, Swift Tasks Task Forest를 Markdown/JSON으로 추출하는 방법"
description: "Xcode 27.3에 추가된 xctrace triage, xctrace show --object-graph와 제거된 View Body·View Properties 인스트루먼트 전환 체크리스트"
categories: "iOS"
tags: [iOS, Xcode, Instruments, xctrace, SwiftUI, Swift Concurrency]
toc: true
header:
  teaser: /assets/images/teaser/ios-teaser.png
---

## 환경과 배경

- **대상 버전**: Xcode 27.3(빌드 `27C47`, 2026-12-14 정식 배포), Swift 6.4, iOS/iPadOS/macOS/tvOS/watchOS/visionOS 27.3 SDK
- **호스트 요구 사항**: Apple silicon Mac, macOS Tahoe 26.6 이상
- **문제 상황**: Xcode 27.2까지는 `.trace` 파일에서 행(Hang) 원인을 찾으려면 Instruments UI를 직접 열거나 `xctrace export --xpath`로 XML 테이블을 파싱해야 함
- **변경 핵심**: Xcode 27.3에서는 `xctrace triage`, `xctrace show --object-graph`, 일반 텍스트/Markdown 내보내기가 추가되고 기존 `View Body`·`View Properties` 인스트루먼트가 제거됨

> 본 초안의 명령과 옵션은 [Xcode 27.3 릴리스 노트](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes) 및 공개 기술 문서를 기준으로 작성함. 로컬 Xcode 27.3 툴체인에서 실제 `.trace` 기록 및 실행 검증은 아직 수행하지 않음.

## 27.2 대비 주요 xctrace·Instruments 변경점

| 항목 | Xcode 27.2 | Xcode 27.3 | 릴리스 노트 참조 |
| --- | --- | --- | --- |
| 행(Hang) 분석 | Instruments UI의 Hangs 트랙에서 수동 확인 | `xctrace triage` 서브커맨드로 다중 인스트루먼트 요약 리포트 생성 | `182217728` |
| 텍스트 내보내기 | `xctrace export --xpath` XML 출력 | 콜 트리·요약·리스트·비용 주석 소스를 일반 텍스트/Markdown으로 내보내기 | `184951123` |
| 객체 그래프 | Instruments UI 전용 | `xctrace show --object-graph <name>`으로 Markdown(Mermaid)/JSON 출력 | `185731918` |
| 메모리 녹화 옵션 | 저장된 템플릿에서 구성 | `Allocations`·`Leaks`·`VM Tracker`에 `--recording-options`·`--show-recording-options` 지원 | `181351150` |
| 템플릿·인스트루먼트 목록 | 이름만 출력 | `xctrace list templates` / `instruments`에서 `--verbose`(`-v`) 설명 출력 | `188404842` |
| CPU 코어 메타데이터 | 별도 UI 확인 | `xctrace export --toc`에 `cpu-cores` 요소 추가 | `188637563` |
| SwiftUI 구 인스트루먼트 | 포함 | `View Body`·`View Properties` 제거(`SwiftUI` 인스트루먼트 사용) | `188227249` |

## 1. 트레이스 기록과 `xctrace triage` 기본 흐름

- CI나 로컬 터미널에서 UI 테스트/앱 실행 구간의 트레이스를 기록한 뒤 `xctrace triage`로 행 요약을 생성하는 흐름
- 아래 스크립트는 실행 흐름을 보여주는 **스케치 예시**임. Xcode 27.3 릴리스 노트에 `xctrace triage`의 세부 플래그와 출력 포맷 전체가 명시되어 있지 않으므로, 실제 적용 전 `xcrun xctrace help triage`로 정확한 인자를 확인해야 함

```bash
#!/bin/bash
set -euo pipefail

APP="build/Debug-iphonesimulator/MyApp.app"
DEVICE="${DEVICE:-iPhone 17}"
OUT="build/perf"
mkdir -p "$OUT"

# 사용 가능한 템플릿과 설명 확인
xcrun xctrace list templates --verbose > "$OUT/templates.txt"

# 실행 구간 60초 기록
xcrun xctrace record \
  --template 'Time Profiler' \
  --device "$DEVICE" \
  --time-limit 60s \
  --output "$OUT/launch.trace" \
  --launch -- "$APP"

# Xcode 27.3 신규: 다중 인스트루먼트 데이터 기반 행(Hang) 요약 리포트
# 주의: 실제 옵션명은 로컬 환경에서 `xcrun xctrace help triage`로 확인 필요
xcrun xctrace triage --input "$OUT/launch.trace" > "$OUT/hangs.md"
```

- **기준선(Baseline) 비교 권장**: 기존 앱의 첫 실행에서는 이미 존재하는 행이 잡힐 수 있으므로 무조건 실패시키기보다 직전 승인 결과 대비 증가분만 경고·차단하는 방식이 안정적임
- **실행 환경 차이 기록**: `xctrace export --toc`에 추가된 `cpu-cores` 요소를 함께 저장하면 로컬 Mac과 CI 러너 간 코어 수 차이를 추적하기 쉬움

## 2. `xctrace show --object-graph`로 그래프 추출

- `xctrace show`가 지원하는 핵심 옵션(릴리스 노트 명시 기준):
  - `--object-graph <name>`: **SwiftUI Cause & Effect Graph** 또는 **Swift Tasks Task Forest** 등 객체 그래프 지정
  - `--seed <id>`: 탐색 시작 노드 ID 지정(전체 덤프를 피하고 특정 상호작용 주변으로 범위 제한)
  - `--depth <count>`: 시작 노드 기준 탐색 깊이 제한
  - `--format markdown`: Mermaid 다이어그램과 백트레이스 등 상세 정보를 포함한 문서 출력(PR 코멘트 첨부에 적합)
  - `--format json`: 스크립트·자동화 비교용 구조화 출력

```bash
# 실제 환경에서 그래프 이름과 시드 ID 확인
xcrun xctrace help show

# 코드 리뷰/PR 첨부용 Mermaid 다이어그램 포함 Markdown 출력 예시
xcrun xctrace show \
  --input "$OUT/launch.trace" \
  --object-graph "<graph-name>" \
  --seed "<node-id>" \
  --depth 3 \
  --format markdown > "$OUT/graph.md"

# CI 스크립트 비교용 JSON 출력 예시
xcrun xctrace show \
  --input "$OUT/launch.trace" \
  --object-graph "<graph-name>" \
  --seed "<node-id>" \
  --depth 3 \
  --format json > "$OUT/graph.json"
```

### CI 회귀 게이트 설계 시 주의할 점

- **노드 ID 정규화**: 실행마다 달라지는 노드 ID·타임스탬프·스레드 ID를 그대로 diff하면 매 실행마다 실패할 수 있음. 심볼명, `file:line`, 뷰/태스크 타입 조합으로 키를 재구성하고 배열을 정렬한 뒤 비교하는 전략이 필요함
- **확인할 대표 지표**:
  - **Swift Tasks Task Forest**: 특정 부모 태스크의 직속 자식 수 급증(Fan-out), 최상위 루트 태스크 증가, 의도치 않은 직렬 체인 심화
  - **SwiftUI Cause & Effect Graph**: 단일 상태 변경으로 무효화되는 뷰 범위 확대, 기존에 연결되지 않던 원인-결과 경로 추가, 상태 갱신 순환(Cycle)
- **비결정적 입력 통제**: 네트워크 재시도, 백그라운드 갱신, 분석 로그, 피처 플래그 등이 섞이면 그래프 노이즈가 커지므로 고정 픽스처 기반 시나리오에서만 게이트를 적용하는 편이 적합함

## 3. 샘플 재현 대상(검증 예정)

- 로컬 Xcode 27.3 환경에서 확인을 위해 준비할 최소 SwiftUI + Swift Concurrency 화면 스케치(컴파일·트레이스 기록 미실행)
- 아래 코드는 (1) 버튼 탭 시 동기적 메인 액터 지연(Hang 후보), (2) 여러 자식 `Task` 팬아웃(Task Forest 관찰 후보), (3) 상위 상태 변경으로 하위 행 재계산(Cause & Effect Graph 관찰 후보)을 한 화면에 배치한 구조임

```swift
import SwiftUI

struct TraceSampleView: View {
    @State private var filterText = ""
    @State private var refreshCount = 0
    @State private var items = (0..<200).map { "Item \($0)" }

    var body: some View {
        VStack(spacing: 12) {
            TextField("Filter", text: $filterText)
                .textFieldStyle(.roundedBorder)

            Button("Trigger Fan-Out & Main Thread Work") {
                refreshCount += 1
                simulateFanOut()
            }

            List(filteredItems, id: \.self) { item in
                HStack {
                    Text(item)
                    Spacer()
                    Text("#\(refreshCount)")
                }
            }
        }
        .padding()
    }

    private var filteredItems: [String] {
        guard !filterText.isEmpty else { return items }
        return items.filter { $0.localizedCaseInsensitiveContains(filterText) }
    }

    private func simulateFanOut() {
        for index in 0..<8 {
            Task {
                try? await Task.sleep(for: .milliseconds(50 * index))
            }
        }
    }
}
```

## 4. `View Body`·`View Properties` 제거 대응 체크리스트

- Xcode 27.3에서 `View Body`와 `View Properties` 인스트루먼트가 제거됨(`188227249`)
- 저장된 커스텀 `.tracetemplate` 파일이나 CI 스크립트에서 `--instrument 'View Body'` / `--instrument 'View Properties'`를 참조하고 있다면 업그레이드 직후 실패할 수 있음

```bash
# 텍스트 기반 템플릿·CI 설정에서 제거된 인스트루먼트 이름 검색
grep -rIl -e 'View Body' -e 'View Properties' \
  --include='*.tracetemplate' --include='*.sh' --include='*.yml' --include='*.yaml' .
```

- 바이너리 plist 형태의 `.tracetemplate` 파일은 `grep`으로 검출되지 않을 수 있으므로 Instruments 27.3에서 직접 열어 인스트루먼트 목록을 확인해야 함
- 대체 인스트루먼트인 `SwiftUI`는 iOS/iPadOS/macOS/tvOS/watchOS/visionOS 26 이상 실행 환경을 요구함. 앱 배포 타깃이 iOS 18이더라도 프로파일링 기기·시뮬레이터만 iOS 26 이상으로 선택하면 측정 가능함

## 로컬 Xcode 27.3에서 추가 검증할 항목

- `xcrun xctrace help triage`의 정확한 인자 이름과 생성되는 Markdown 리포트 섹션 구조 확인
- `xcrun xctrace help show`에서 SwiftUI Cause & Effect Graph 및 Swift Tasks Task Forest의 정확한 `--object-graph` 이름 문자열 확인
- `TraceSampleView`로 기록한 `.trace`의 JSON 실제 스키마와 재실행 시 노드 ID 변동 패턴 확인
- 시뮬레이터와 실기기에서 `xctrace triage` 및 `SwiftUI` 인스트루먼트 출력 차이 확인

## 참고 자료

- [Xcode 27.3 Release Notes — Apple Developer Documentation](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)
- [Apple Developer Releases](https://developer.apple.com/news/releases/)
- [xctrace in Xcode 27.3: hang triage and Markdown exports for CI — Ideaxecution](https://www.ideaxecution.com/xctrace-xcode-27-3-triage-markdown-export-ci/)
- [Xcode 27.3 xctrace object graphs in CI — Codeversols](https://www.codeversols.com/blogs/xcode-27-3-xctrace-object-graph-export-ci-regression-gate)
- [Xcode 27.3 & Swift 6.4.4: Concurrency Fixes and Open Caveats — 3 Days of Swift Concurrency](https://www.3daysofswiftconcurrency.com/post/what-changed-for-swift-concurrency-developers-in-xcode-27-3-and-swift-6-4-4)
