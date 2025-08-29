# BMad Method — 사용자 가이드

이 가이드는 agile AI 기반 기획 및 개발을 위한 BMad Method를 이해하고 효과적으로 사용하는 데 도움을 드릴 것입니다.

## BMad 계획 및 실행 workflow

먼저, 표준 Greenfield 기획 + 실행 workflow 전체를 소개합니다. Brownfield는 매우 유사하지만, Brownfield 프로젝트를 다루기 전에 간단한 프로젝트라도 이 greenfield를 먼저 이해하는 것을 권장합니다. BMad Method는 새 프로젝트 폴더의 루트에 설치되어야 합니다. 계획 단계의 경우, 강력한 web agent들과 함께 선택적으로 수행할 수 있으며, 일부 Agentic 도구에서 자체 API 키나 크레딧을 제공하는 것보다 훨씬 적은 비용으로 더 높은 품질의 결과를 얻을 수 있습니다. 계획을 위해서는 강력한 사고 모델과 더 큰 컨텍스트, 그리고 agent들과 파트너로 협업하는 것이 최상의 결과를 얻을 수 있습니다.

기존 프로젝트(Brownfield 프로젝트)에서 BMad Method를 사용할 예정이라면, **[Brownfield에서 작업하기](./working-in-the-brownfield.md)**를 검토하세요.

아래 다이어그램이 렌더링되지 않는다면, VSCode(또는 포크된 클론 중 하나)에 Markdown All in One과 Markdown Preview Mermaid Support 플러그인을 설치하세요. 이 플러그인들과 함께, 파일을 열었을 때 탭에서 우클릭하면 미리보기 열기 옵션이 있어야 하며, 또는 IDE 문서를 확인하세요.

### 계획 workflow (Web UI 또는 강력한 IDE Agent)

개발이 시작되기 전에 BMad는 비용 효율성을 위해 이상적으로는 web UI에서 수행되는 구조화된 계획 workflow를 따릅니다:

```mermaid
graph TD
    A["시작: 프로젝트 아이디어"] --> B{"선택사항: 분석가 리서치"}
    B -->|예| C["분석가: 브레인스토밍 (선택사항)"]
    B -->|아니오| G{"프로젝트 브리프 있음?"}
    C --> C2["분석가: 시장 조사 (선택사항)"]
    C2 --> C3["분석가: 경쟁사 분석 (선택사항)"]
    C3 --> D["분석가: 프로젝트 브리프 생성"]
    D --> G
    G -->|예| E["PM: 브리프에서 PRD 생성 (빠른 진행)"]
    G -->|아니오| E2["PM: 대화형 PRD 생성 (더 많은 질문)"]
    E --> F["FR, NFR, Epic 및 Story가 포함된 PRD 생성"]
    E2 --> F
    F --> F2{"UX 필요함?"}
    F2 -->|예| F3["UX 전문가: 프론트엔드 사양 생성"]
    F2 -->|아니오| H["설계자: PRD에서 아키텍처 생성"]
    F3 --> F4["UX 전문가: Lovable/V0용 UI 프롬프트 생성 (선택사항)"]
    F4 --> H2["설계자: PRD + UX 사양에서 아키텍처 생성"]
    H --> Q{"초기 테스트 전략? (선택사항)"}
    H2 --> Q
    Q -->|예| R["QA: 고위험 영역에 대한 초기 테스트 아키텍처 입력"]
    Q -->|아니오| I
    R --> I["PO: 마스터 체크리스트 실행"]
    I --> J{"문서가 정렬됨?"}
    J -->|예| K["계획 완료"]
    J -->|아니오| L["PO: Epic 및 Story 업데이트"]
    L --> M["필요에 따라 PRD/아키텍처 업데이트"]
    M --> I
    K --> N["📁 IDE로 전환 (Web Agent 플랫폼에 있는 경우)"]
    N --> O["PO: 문서 세분화"]
    O --> P["SM/개발 사이클 준비"]

    style A fill:#f5f5f5,color:#000
    style B fill:#e3f2fd,color:#000
    style C fill:#e8f5e9,color:#000
    style C2 fill:#e8f5e9,color:#000
    style C3 fill:#e8f5e9,color:#000
    style D fill:#e8f5e9,color:#000
    style E fill:#fff3e0,color:#000
    style E2 fill:#fff3e0,color:#000
    style F fill:#fff3e0,color:#000
    style F2 fill:#e3f2fd,color:#000
    style F3 fill:#e1f5fe,color:#000
    style F4 fill:#e1f5fe,color:#000
    style G fill:#e3f2fd,color:#000
    style H fill:#f3e5f5,color:#000
    style H2 fill:#f3e5f5,color:#000
    style Q fill:#e3f2fd,color:#000
    style R fill:#ffd54f,color:#000
    style I fill:#f9ab00,color:#fff
    style J fill:#e3f2fd,color:#000
    style K fill:#34a853,color:#fff
    style L fill:#f9ab00,color:#fff
    style M fill:#fff3e0,color:#000
    style N fill:#1a73e8,color:#fff
    style O fill:#f9ab00,color:#fff
    style P fill:#34a853,color:#fff
```

#### Web UI에서 IDE로의 전환

**중요한 전환 지점**: PO가 문서 정렬을 확인하면, web UI에서 IDE로 전환하여 개발 workflow를 시작해야 합니다:

1. **프로젝트에 문서 복사**: `docs/prd.md`와 `docs/architecture.md`가 프로젝트의 docs 폴더(또는 설치 중에 지정할 수 있는 사용자 정의 위치)에 있는지 확인
2. **IDE로 전환**: 선호하는 Agentic IDE에서 프로젝트 열기
3. **문서 세분화**: PO agent를 사용하여 PRD를 세분화한 다음 아키텍처를 세분화
4. **개발 시작**: 이어지는 핵심 개발 사이클 시작

#### 계획 산출물 (표준 경로)

```text
PRD              → docs/prd.md
아키텍처         → docs/architecture.md
세분화된 Epic    → docs/epics/
세분화된 Story   → docs/stories/
QA 평가          → docs/qa/assessments/
QA Gate         → docs/qa/gates/
```

### 핵심 개발 사이클 (IDE)

계획이 완료되고 문서가 세분화되면, BMad는 구조화된 개발 workflow를 따릅니다:

```mermaid
graph TD
    A["개발 단계 시작"] --> B["SM: 이전 Story 개발/QA 노트 검토"]
    B --> B2["SM: 세분화된 Epic + 아키텍처에서 다음 Story 초안 작성"]
    B2 --> S{"고위험 Story? (선택사항)"}
    S -->|예| T["QA: Story 초안에 *risk + *design"]
    S -->|아니오| B3
    T --> U["테스트 전략 및 위험 프로필 생성"]
    U --> B3{"PO: Story 초안 검증 (선택사항)"}
    B3 -->|검증 요청됨| B4["PO: 산출물 대비 Story 검증"]
    B3 -->|검증 생략| C{"사용자 승인"}
    B4 --> C
    C -->|승인됨| D["개발자: 순차적 작업 실행"]
    C -->|변경 필요| B2
    D --> E["개발자: 작업 + 테스트 구현"]
    E --> V{"개발 중 QA 확인? (선택사항)"}
    V -->|예| W["QA: 조기 검증을 위한 *trace 또는 *nfr"]
    V -->|아니오| F
    W --> X["개발자: 커버리지/NFR 격차 해결"]
    X --> F["개발자: 모든 검증 실행"]
    F --> G["개발자: 검토 준비 완료 표시 + 노트 추가"]
    G --> H{"사용자 확인"}
    H -->|QA 검토 요청| I["QA: 테스트 아키텍트 검토 + Quality Gate"]
    H -->|QA 없이 승인| M["중요: 모든 회귀 테스트와 린팅이 통과하는지 확인"]
    I --> J["QA: 테스트 아키텍처 분석 + 적극적 리팩토링"]
    J --> L{"QA 결정"}
    L -->|개발 작업 필요| D
    L -->|승인됨| M
    H -->|수정 필요| D
    M --> N["중요: 계속하기 전에 변경사항을 COMMIT하세요!"]
    N --> Y{"Gate 업데이트 필요?"}
    Y -->|예| Z["QA: 상태 업데이트를 위한 *gate"]
    Y -->|아니오| K
    Z --> K["Story 완료 표시"]
    K --> B

    style A fill:#f5f5f5,color:#000
    style B fill:#e8f5e9,color:#000
    style B2 fill:#e8f5e9,color:#000
    style S fill:#e3f2fd,color:#000
    style T fill:#ffd54f,color:#000
    style U fill:#ffd54f,color:#000
    style B3 fill:#e3f2fd,color:#000
    style B4 fill:#fce4ec,color:#000
    style C fill:#e3f2fd,color:#000
    style D fill:#e3f2fd,color:#000
    style E fill:#e3f2fd,color:#000
    style V fill:#e3f2fd,color:#000
    style W fill:#ffd54f,color:#000
    style X fill:#e3f2fd,color:#000
    style F fill:#e3f2fd,color:#000
    style G fill:#e3f2fd,color:#000
    style H fill:#e3f2fd,color:#000
    style I fill:#f9ab00,color:#fff
    style J fill:#ffd54f,color:#000
    style K fill:#34a853,color:#fff
    style L fill:#e3f2fd,color:#000
    style M fill:#ff5722,color:#fff
    style N fill:#d32f2f,color:#fff
    style Y fill:#e3f2fd,color:#000
    style Z fill:#ffd54f,color:#000
```

## 전제 조건

BMad Method를 설치하기 전에 다음을 확인하세요:

- **Node.js** ≥ 18, **npm** ≥ 9
- **Git** 설치 및 구성
- **(선택사항)** VS Code와 "Markdown All in One" + "Markdown Preview Mermaid Support" 확장

## 설치

### 선택사항

Claude (Sonnet 4 또는 Opus), Gemini Gem (2.5 Pro), 또는 Custom GPT로 웹에서 계획을 수행하려는 경우:

1. `dist/teams/`로 이동
2. `team-fullstack.txt` 복사
3. 새 Gemini Gem 또는 CustomGPT 생성
4. 다음 지침과 함께 파일 업로드: "중요한 운영 지침이 첨부되어 있습니다. 지시된 대로 캐릭터를 깨뜨리지 마세요"
5. `/help`를 입력하여 사용 가능한 명령 확인

### IDE 프로젝트 설정

```bash
# 대화형 설치 (권장)
npx bmad-method install
```

## 특수 Agent

BMad agent는 두 가지가 있으며, 향후 단일 BMad-Master로 통합될 예정입니다.

### BMad-Master

이 agent는 실제 story 구현을 제외하고 다른 모든 agent가 할 수 있는 모든 작업이나 명령을 수행할 수 있습니다. 또한 이 agent는 지식 기반에 액세스하여 BMad Method를 설명하고 프로세스에 대한 모든 것을 설명할 수 있습니다.

개발자를 제외하고 다른 agent들 사이를 전환하는 것을 귀찮아하지 않는다면, 이것이 당신을 위한 agent입니다. 단, 컨텍스트가 증가할수록 agent의 성능이 저하되므로, agent에게 대화를 압축하고 압축된 대화를 초기 메시지로 하여 새 대화를 시작하도록 지시하는 것이 중요합니다. 각 story가 구현된 후에 자주 이렇게 하는 것이 바람직합니다.

### BMad-Orchestrator

이 agent는 IDE 내에서 사용해서는 안 되며, 많은 컨텍스트를 활용하고 다른 agent로 변형할 수 있는 중량급 특수 목적 agent입니다. 이것은 web bundle 내의 팀을 촉진하기 위해서만 존재합니다. web bundle을 사용하면 BMad Orchestrator가 환영할 것입니다.

### Agent 작동 방식

#### 종속성 시스템

각 agent는 종속성을 정의하는 YAML 섹션을 가지고 있습니다:

```yaml
dependencies:
  templates:
    - prd-template.md
    - user-story-template.md
  tasks:
    - create-doc.md
    - shard-doc.md
  data:
    - bmad-kb.md
```

**핵심 포인트:**

- Agent는 필요한 리소스만 로드 (lean 컨텍스트)
- 번들링 중에 종속성이 자동으로 해결됨
- 일관성을 유지하기 위해 agent 간 리소스 공유

#### Agent 상호작용

**IDE에서:**

```bash
# Cursor나 Windsurf 같은 일부 IDE는 수동 규칙을 사용하므로 '@' 기호로 상호작용
@pm 작업 관리 앱용 PRD 생성
@architect 시스템 아키텍처 설계
@dev 사용자 인증 구현

# Claude Code 같은 일부 IDE는 대신 슬래시 명령 사용
/pm 사용자 story 생성
/dev 로그인 버그 수정
```

#### 대화형 모드

- **점진적 모드**: 사용자 입력과 함께 단계별로
- **YOLO 모드**: 최소한의 상호작용으로 빠른 생성

## IDE 통합

### IDE 모범 사례

- **컨텍스트 관리**: 관련 파일만 컨텍스트에 유지하고, 파일을 최대한 간결하고 집중적으로 유지
- **Agent 선택**: 작업에 적합한 agent 사용
- **반복적 개발**: 작고 집중된 작업으로 작업
- **파일 구성**: 깔끔한 프로젝트 구조 유지
- **정기적 커밋**: 작업을 자주 저장

## 테스트 아키텍트 (QA Agent)

### 개요

BMad의 QA agent는 단순한 "시니어 개발자 검토자"가 아닙니다. 테스트 전략, quality gate, 위험 기반 테스트에 대한 깊은 전문 지식을 가진 **테스트 아키텍트**입니다. Quinn이라는 이름의 이 agent는 안전할 때 적극적으로 코드를 개선하면서 품질 문제에 대한 자문 권한을 제공합니다.

#### 빠른 시작 (필수 명령)

```bash
@qa *risk {story}       # 개발 전 위험 평가
@qa *design {story}     # 테스트 전략 생성
@qa *trace {story}      # 개발 중 테스트 커버리지 확인
@qa *nfr {story}        # 품질 속성 확인
@qa *review {story}     # 전체 평가 → gate 작성
```

#### 명령 별칭 (테스트 아키텍트)

문서에서는 편의를 위해 축약형을 사용합니다. 두 스타일 모두 유효합니다:

```text
*risk    → *risk-profile
*design  → *test-design
*nfr     → *nfr-assess
*trace   → *trace-requirements (또는 그냥 *trace)
*review  → *review
*gate    → *gate
```

### 핵심 기능

#### 1. 위험 프로파일링 (`*risk`)

**언제:** story 초안 작성 후, 개발 시작 전 (가장 빠른 개입 지점)

구현 위험을 식별하고 평가:

- **카테고리**: 기술적, 보안, 성능, 데이터, 비즈니스, 운영
- **점수**: 확률 × 영향 분석 (1-9 척도)
- **완화**: 각 식별된 위험에 대한 구체적인 전략
- **Gate 영향**: 위험 ≥9는 FAIL 트리거, ≥6은 CONCERNS 트리거 (권위적인 규칙은 `tasks/risk-profile.md` 참조)

#### 2. 테스트 설계 (`*design`)

**언제:** story 초안 작성 후, 개발 시작 전 (작성할 테스트를 안내)

다음을 포함한 포괄적인 테스트 전략 생성:

- 각 수락 기준에 대한 테스트 시나리오
- 적절한 테스트 수준 권장사항 (unit vs integration vs E2E)
- 위험 기반 우선순위 (P0/P1/P2)
- 테스트 데이터 요구사항 및 mock 전략
- CI/CD 통합을 위한 실행 전략

**예시 출력:**

```yaml
test_summary:
  total: 24
  by_level:
    unit: 15
    integration: 7
    e2e: 2
  by_priority:
    P0: 8 # 필수 - 중요한 위험과 연결
    P1: 10 # 권장 - 중간 위험
    P2: 6 # 추가 - 낮은 위험
```

#### 3. 요구사항 추적 (`*trace`)

**언제:** 개발 중 (중간 구현 체크포인트)

요구사항을 테스트 커버리지에 매핑:

- 각 수락 기준을 검증하는 테스트를 문서화
- 명확성을 위해 Given-When-Then 사용 (문서용으로만, BDD 코드 아님)
- 심각도 등급으로 커버리지 격차 식별
- 감사 목적의 추적 가능성 매트릭스 생성

#### 4. NFR 평가 (`*nfr`)

**언제:** 개발 중 또는 초기 검토 (품질 속성 검증)

비기능 요구사항 검증:

- **핵심 4가지**: 보안, 성능, 신뢰성, 유지보수성
- **증거 기반**: 실제 구현 증거를 찾음
- **Gate 통합**: NFR 실패가 quality gate에 직접 영향

#### 5. 포괄적 테스트 아키텍처 검토 (`*review`)

**언제:** 개발 완료 후, story가 "검토 준비" 표시된 후

`@qa *review {story}`를 실행하면, Quinn이 수행하는 작업:

- **요구사항 추적성**: 모든 수락 기준을 검증하는 테스트에 매핑
- **테스트 수준 분석**: unit, integration, E2E 수준에서 적절한 테스트 보장
- **커버리지 평가**: 격차와 중복 테스트 커버리지 식별
- **적극적 리팩토링**: 안전할 때 코드 품질을 직접 개선
- **Quality Gate 결정**: 결과에 따라 PASS/CONCERNS/FAIL 상태 발행

#### 6. Quality Gate (`*gate`)

**언제:** 검토 수정 후 또는 gate 상태 업데이트가 필요할 때

quality gate 결정 관리:

- **결정적 규칙**: PASS/CONCERNS/FAIL에 대한 명확한 기준
- **병렬 권한**: QA가 `docs/qa/gates/`의 gate 파일 소유
- **자문 성격**: 권장사항 제공, 차단하지 않음
- **면제 지원**: 필요시 수용된 위험 문서화

**참고:** Gate는 자문적이며, 팀이 품질 기준을 선택합니다. WAIVED는 이유, 승인자, 만료일이 필요합니다. 스키마는 `templates/qa-gate-tmpl.yaml` 참조, gate 규칙은 `tasks/review-story.md`, 점수는 `tasks/risk-profile.md` 참조하세요.

### 테스트 아키텍트와 작업하기

#### BMad workflow와의 통합

테스트 아키텍트는 전체 개발 생명주기에 걸쳐 가치를 제공합니다. 각 기능을 언제 어떻게 활용할지는 다음과 같습니다:

| **단계**          | **명령**   | **사용 시기**         | **가치**                  | **출력**                                                     |
| ------------------ | ----------- | ----------------------- | -------------------------- | -------------------------------------------------------------- |
| **Story 작성** | `*risk`     | SM이 story 초안 작성 후   | 함정을 조기에 식별    | `docs/qa/assessments/{epic}.{story}-risk-{YYYYMMDD}.md`        |
|                    | `*design`   | 위험 평가 후   | 테스트 전략에 대해 개발자에게 안내 | `docs/qa/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md` |
| **개발**    | `*trace`    | 구현 중간      | 테스트 커버리지 확인       | `docs/qa/assessments/{epic}.{story}-trace-{YYYYMMDD}.md`       |
|                    | `*nfr`      | 기능 구축 중 | 품질 이슈를 조기에 발견 | `docs/qa/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`         |
| **검토**         | `*review`   | story 완료 표시   | 전체 품질 평가    | story의 QA 결과 + gate 파일                                |
| **검토 후**    | `*gate`     | 이슈 수정 후     | 품질 결정 업데이트    | 업데이트된 `docs/qa/gates/{epic}.{story}-{slug}.yml`              |

#### 명령 예시

```bash
# 계획 단계 - 개발 시작 전에 실행
@qa *risk {draft-story}     # 무엇이 잘못될 수 있을까?
@qa *design {draft-story}   # 어떤 테스트를 작성해야 할까?

# 개발 단계 - 코딩 중에 실행
@qa *trace {story}          # 모든 것을 테스트하고 있나?
@qa *nfr {story}            # 품질 기준을 만족하고 있나?

# 검토 단계 - 개발 완료 시 실행
@qa *review {story}         # 포괄적 평가 + 리팩토링

# 검토 후 - 이슈 해결 후 실행
@qa *gate {story}           # gate 상태 업데이트
```

### 시행하는 품질 기준

Quinn은 다음 테스트 품질 원칙을 시행합니다:

- **불안정한 테스트 없음**: 적절한 비동기 처리를 통해 신뢰성 보장
- **하드 대기 없음**: 동적 대기 전략만
- **상태 없음 및 병렬 안전**: 테스트는 독립적으로 실행
- **자체 정리**: 테스트는 자체 테스트 데이터를 관리
- **적절한 테스트 수준**: 로직은 unit, 상호작용은 integration, 여정은 E2E
- **명시적 검증**: 검증을 테스트에 유지, helper에는 두지 않음

### Gate 상태 의미

- **PASS**: 모든 중요한 요구사항 충족, 차단 이슈 없음
- **CONCERNS**: 중요하지 않은 이슈 발견, 팀이 검토해야 함
- **FAIL**: 해결해야 할 중요한 이슈 (보안 위험, P0 테스트 누락)
- **WAIVED**: 이슈는 인정하지만 팀에서 명시적으로 수용

### 특수 상황

**고위험 Story:**

- 개발 시작 전 항상 `*risk`와 `*design` 실행
- 개발 중 `*trace`와 `*nfr` 체크포인트 고려

**복잡한 통합:**

- 모든 통합 지점이 테스트되도록 개발 중 `*trace` 실행
- 통합 전반의 성능을 검증하기 위해 `*nfr`로 후속 조치

**성능 중요:**

- 개발 중 `*nfr`를 조기에 자주 실행
- 성능 이슈를 발견하기 위해 검토까지 기다리지 말기

**Brownfield/레거시 코드:**

- 회귀 위험을 식별하기 위해 `*risk`로 시작
- 하위 호환성에 추가 초점을 두고 `*review` 사용

### 모범 사례

- **조기 참여**: story 작성 중 `*design`과 `*risk` 실행
- **위험 기반 초점**: 위험 점수로 테스트 우선순위 결정
- **반복적 개선**: QA 피드백을 사용하여 향후 story 개선
- **Gate 투명성**: gate 결정을 팀과 공유
- **지속적 학습**: QA가 팀 지식 공유를 위한 패턴 문서화
- **Brownfield 주의**: 기존 시스템의 회귀 위험에 추가 주의

### 출력 경로 참조

테스트 아키텍트 출력이 저장되는 위치에 대한 빠른 참조:

```text
*risk-profile  → docs/qa/assessments/{epic}.{story}-risk-{YYYYMMDD}.md
*test-design   → docs/qa/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md
*trace         → docs/qa/assessments/{epic}.{story}-trace-{YYYYMMDD}.md
*nfr-assess    → docs/qa/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md
*review        → story의 QA 결과 섹션 + gate 파일 참조
*gate          → docs/qa/gates/{epic}.{story}-{slug}.yml
```

## 기술적 선호도 시스템

BMad는 `.bmad-core/data/`에 위치한 `technical-preferences.md` 파일을 통한 개인화 시스템을 포함합니다. 이는 PM과 Architect가 디자인 패턴, 기술 선택 또는 여기에 넣고 싶은 다른 선호도를 추천하도록 편향시키는 데 도움이 될 수 있습니다.

### Web Bundle과 사용

사용자 정의 web bundle을 생성하거나 AI 플랫폼에 업로드할 때, `technical-preferences.md` 내용을 포함하여 agent가 대화 시작부터 선호도를 갖도록 보장하세요.

## 핵심 구성

`bmad-core/core-config.yaml` 파일은 BMad가 다양한 프로젝트 구조와 원활하게 작동할 수 있게 하는 중요한 구성입니다. 향후 더 많은 옵션이 제공될 예정입니다. 현재 가장 중요한 것은 yaml의 devLoadAlwaysFiles 목록 섹션입니다.

### 개발자 컨텍스트 파일

dev agent가 항상 로드해야 하는 파일을 정의:

```yaml
devLoadAlwaysFiles:
  - docs/architecture/coding-standards.md
  - docs/architecture/tech-stack.md
  - docs/architecture/project-structure.md
```

아키텍처를 세분화할 때 이러한 문서가 존재하고, 최대한 간결하며, dev agent가 항상 컨텍스트에 로드하기를 원하는 정확한 정보를 포함하는지 확인해야 합니다. 이것이 agent가 따를 규칙입니다.

프로젝트가 성장하고 코드가 일관된 패턴을 구축하기 시작하면, 코딩 표준은 agent가 여전히 시행해야 하는 표준만 포함하도록 축소해야 합니다. agent는 파일 주변 코드를 보고 현재 작업과 관련된 코딩 표준을 추론할 것입니다.

## 도움 받기

- **Discord 커뮤니티**: [Discord 참가](https://discord.gg/gk8jAdXWmj)
- **GitHub Issues**: [버그 신고](https://github.com/bmadcode/bmad-method/issues)
- **문서**: [문서 찾아보기](https://github.com/bmadcode/bmad-method/docs)
- **YouTube**: [BMadCode 채널](https://www.youtube.com/@BMadCode)

## 결론

기억하세요: BMad는 여러분의 개발 프로세스를 향상시키기 위해 설계되었으며, 여러분의 전문성을 대체하지 않습니다. 설계 결정과 구현 세부사항에 대한 제어를 유지하면서 프로젝트를 가속화하는 강력한 도구로 사용하세요.