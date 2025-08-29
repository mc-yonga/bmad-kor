<!-- Powered by BMAD™ Core -->

# BMAD™ Knowledge Base

## 개요

BMAD-METHOD™ (Breakthrough Method of Agile AI-driven Development)는 AI agent와 Agile 개발 방법론을 결합한 framework입니다. v4 시스템은 개선된 dependency 관리, bundle 최적화, 그리고 web과 IDE 환경 모두를 지원하는 모듈형 아키텍처를 도입했습니다.

### 주요 기능

- **모듈형 Agent 시스템**: 각 Agile 역할을 위한 전문화된 AI agent
- **빌드 시스템**: 자동화된 dependency 해결 및 최적화
- **이중 환경 지원**: web UI와 IDE 모두에 최적화
- **재사용 가능한 리소스**: 이식 가능한 template, task, checklist
- **Slash 명령 통합**: 빠른 agent 전환 및 제어

### BMad 사용 시기

- **신규 프로젝트 (Greenfield)**: 완전한 end-to-end 개발
- **기존 프로젝트 (Brownfield)**: 기능 추가 및 개선
- **팀 협업**: 여러 역할이 함께 작업
- **품질 보증**: 구조화된 테스트 및 검증
- **문서화**: 전문적인 PRD, 아키텍처 문서, 사용자 스토리

## BMad 작동 방식

### 핵심 방법론

BMad는 당신을 "Vibe CEO"로 변화시켜 전문화된 AI agent 팀을 구조화된 workflow를 통해 지휘하게 합니다. 작동 방식은 다음과 같습니다:

1. **당신은 지휘하고, AI가 실행**: 당신은 비전과 결정을 제공하고, agent가 구현 세부사항을 처리
2. **전문화된 Agent**: 각 agent는 하나의 역할에 특화 (PM, Developer, Architect 등)
3. **구조화된 Workflow**: 검증된 패턴이 아이디어부터 배포된 코드까지 안내
4. **깨끗한 인수인계**: 새로운 context window로 agent가 집중적이고 효과적으로 유지

### 2단계 접근법

#### 1단계: 계획 (Web UI - 비용 효율적)

- 대용량 context window 사용 (Gemini의 1M 토큰)
- 포괄적인 문서 생성 (PRD, Architecture)
- 브레인스토밍을 위한 다중 agent 활용
- 한 번 생성하여 개발 전반에 사용

#### 2단계: 개발 (IDE - 구현)

- 문서를 관리 가능한 조각으로 분할
- 집중된 SM → Dev 사이클 실행
- 한 번에 하나의 스토리, 순차적 진행
- 실시간 파일 작업 및 테스트

### 개발 루프

```text
1. SM Agent (새 채팅) → 분할된 문서에서 다음 스토리 생성
2. 당신 → 스토리 검토 및 승인
3. Dev Agent (새 채팅) → 승인된 스토리 구현
4. QA Agent (새 채팅) → 코드 검토 및 리팩토링
5. 당신 → 완료 확인
6. Epic 완료까지 반복
```

### 이 방법이 효과적인 이유

- **Context 최적화**: 깨끗한 채팅 = 더 나은 AI 성능
- **역할 명확성**: Agent가 context-switch 없음 = 높은 품질
- **점진적 진행**: 작은 스토리 = 관리 가능한 복잡성
- **인간의 감독**: 각 단계마다 검증 = 품질 제어
- **문서 기반**: 사양이 모든 것을 안내 = 일관성

## 시작하기

### 빠른 시작 옵션

#### 옵션 1: Web UI

**최적 용도**: ChatGPT, Claude, Gemini 사용자가 즉시 시작하고자 할 때

1. `dist/teams/`로 이동
2. `team-fullstack.txt` 내용 복사
3. 새 Gemini Gem 또는 CustomGPT 생성
4. 지침과 함께 파일 업로드: "첨부된 것이 당신의 중요한 운영 지침입니다. 지시된 대로 캐릭터를 벗어나지 마세요"
5. `/help` 입력하여 사용 가능한 명령 확인

#### 옵션 2: IDE 통합

**최적 용도**: Cursor, Claude Code, Windsurf, Trae, Cline, Roo Code, Github Copilot 사용자

```bash
# 대화형 설치 (권장)
npx bmad-method install
```

**설치 단계**:

- "Complete installation" 선택
- 지원되는 옵션에서 IDE 선택:
  - **Cursor**: 네이티브 AI 통합
  - **Claude Code**: Anthropic의 공식 IDE
  - **Windsurf**: 내장 AI 기능
  - **Trae**: 내장 AI 기능
  - **Cline**: AI 기능을 가진 VS Code 확장
  - **Roo Code**: agent 지원을 가진 웹 기반 IDE
  - **GitHub Copilot**: AI 페어 프로그래밍 어시스턴트가 있는 VS Code 확장

**VS Code 사용자를 위한 참고사항**: BMAD-METHOD™는 "VS Code"를 언급할 때 GitHub Copilot, Cline, 또는 Roo와 같은 AI 기반 확장과 함께 사용한다고 가정합니다. AI 기능 없는 표준 VS Code는 BMad agent를 실행할 수 없습니다. 설치 프로그램은 Cline과 Roo에 대한 내장 지원을 포함합니다.

**설치 확인**:

- 모든 agent와 함께 `.bmad-core/` 폴더 생성
- IDE별 통합 파일 생성
- 모든 agent 명령/규칙/모드 사용 가능

**기억하세요**: 본질적으로 BMAD-METHOD™는 prompt engineering을 마스터하고 활용하는 것입니다. AI agent 지원이 있는 모든 IDE에서 BMad를 사용할 수 있습니다 - framework는 AI 개발을 효과적으로 만드는 구조화된 prompt와 workflow를 제공합니다

### 환경 선택 가이드

**Web UI 사용 용도**:

- 초기 계획 및 문서화 (PRD, 아키텍처)
- 비용 효율적인 문서 생성 (특히 Gemini)
- 브레인스토밍 및 분석 단계
- 다중 agent 컨설팅 및 계획

**IDE 사용 용도**:

- 활성 개발 및 코딩
- 파일 작업 및 프로젝트 통합
- 문서 분할 및 스토리 관리
- 구현 workflow (SM/Dev 사이클)

**비용 절약 팁**: Web UI에서 대용량 문서 (PRD, 아키텍처)를 생성한 후, 개발을 위해 IDE로 전환하기 전에 프로젝트의 `docs/prd.md`와 `docs/architecture.md`에 복사하세요.

### IDE 전용 Workflow 고려사항

**IDE에서 모든 것을 할 수 있나요?** 예, 하지만 트레이드오프를 이해하세요:

**IDE 전용의 장점**:

- 단일 환경 workflow
- 시작부터 직접적인 파일 작업
- 환경 간 복사/붙여넣기 불필요
- 즉각적인 프로젝트 통합

**IDE 전용의 단점**:

- 대용량 문서 생성에 높은 토큰 비용
- 더 작은 context window (IDE/모델에 따라 다름)
- 계획 단계에서 한계에 도달할 수 있음
- 브레인스토밍에 덜 비용 효율적

**IDE에서 Web Agent 사용**:

- **권장하지 않음**: Web agent (PM, Architect)는 대용량 context를 위해 설계된 풍부한 dependency를 가짐
- **왜 중요한가**: Dev agent는 코딩 context를 최대화하기 위해 간소하게 유지됨
- **원칙**: "Dev agent는 코딩, 계획 agent는 계획" - 혼합하면 이 최적화가 깨짐

**bmad-master와 bmad-orchestrator에 대해**:

- **bmad-master**: agent 전환 없이 모든 작업 수행 가능, 하지만...
- **계획을 위해서는 여전히 전문화된 agent 사용**: PM, Architect, UX Expert는 더 나은 결과를 생성하는 조정된 페르소나를 가짐
- **전문화가 중요한 이유**: 각 agent의 개성과 집중이 더 높은 품질의 출력을 생성
- **bmad-master/orchestrator 사용 시**: 계획 단계에는 괜찮지만...

**개발을 위한 핵심 규칙**:

- **항상 스토리 생성에는 SM agent 사용** - bmad-master나 bmad-orchestrator 절대 사용 금지
- **항상 구현에는 Dev agent 사용** - bmad-master나 bmad-orchestrator 절대 사용 금지
- **왜 중요한가**: SM과 Dev agent는 개발 workflow에 특별히 최적화됨
- **예외 없음**: 다른 모든 것에 bmad-master를 사용하더라도, 구현을 위해서는 SM → Dev로 전환

**IDE 전용 모범 사례**:

1. 계획을 위해 PM/Architect/UX agent 사용 (bmad-master보다 나음)
2. 프로젝트에서 직접 문서 생성
3. 생성 후 즉시 분할
4. 스토리 생성을 위해 **반드시 SM agent로 전환**
5. 구현을 위해 **반드시 Dev agent로 전환**
6. 계획과 코딩을 별도의 채팅 세션에서 유지

## Core Configuration (core-config.yaml)

**V4의 새로운 기능**: `bmad-core/core-config.yaml` 파일은 BMad가 모든 프로젝트 구조와 원활하게 작동할 수 있게 하여 최대한의 유연성과 하위 호환성을 제공하는 중요한 혁신입니다.

### core-config.yaml이란?

이 구성 파일은 BMad agent의 지도 역할을 하여, 프로젝트 문서를 어디서 찾고 어떻게 구조화되어 있는지 정확히 알려줍니다. 다음을 가능하게 합니다:

- **버전 유연성**: V3, V4 또는 사용자 정의 문서 구조와 작업
- **사용자 정의 위치**: 문서와 shard가 있는 위치 정의
- **개발자 Context**: dev agent가 항상 로드해야 하는 파일 지정
- **디버그 지원**: 문제 해결을 위한 내장 로깅

### 주요 구성 영역

#### PRD 구성

- **prdVersion**: PRD가 v3 또는 v4 규칙을 따르는지 agent에 알림
- **prdSharded**: Epic이 포함되어 있는지 (false) 또는 별도 파일에 있는지 (true)
- **prdShardedLocation**: 분할된 epic 파일을 찾을 위치
- **epicFilePattern**: Epic 파일명 패턴 (예: `epic-{n}*.md`)

#### Architecture 구성

- **architectureVersion**: v3 (모놀리식) 또는 v4 (분할됨)
- **architectureSharded**: 아키텍처가 구성요소로 분할되었는지 여부
- **architectureShardedLocation**: 분할된 아키텍처 파일이 있는 위치

#### Developer 파일

- **devLoadAlwaysFiles**: dev agent가 모든 작업에 대해 로드하는 파일 목록
- **devDebugLog**: dev agent가 반복된 실패를 로그하는 위치
- **agentCoreDump**: 채팅 대화의 내보내기 위치

### 왜 중요한가

1. **강제 마이그레이션 없음**: 기존 문서 구조 유지
2. **점진적 채택**: V3로 시작하여 자신의 페이스에 맞춰 V4로 마이그레이션
3. **사용자 정의 Workflow**: 팀의 프로세스에 맞게 BMad 구성
4. **지능형 Agent**: Agent가 구성에 자동으로 적응

### 일반적인 구성

**레거시 V3 프로젝트**:

```yaml
prdVersion: v3
prdSharded: false
architectureVersion: v3
architectureSharded: false
```

**V4 최적화 프로젝트**:

```yaml
prdVersion: v4
prdSharded: true
prdShardedLocation: docs/prd
architectureVersion: v4
architectureSharded: true
architectureShardedLocation: docs/architecture
```

## 핵심 철학

### Vibe CEO'ing

당신은 "Vibe CEO"입니다 - 무제한 리소스와 단일 비전을 가진 CEO처럼 생각하세요. AI agent는 당신의 고급 팀이며, 당신의 역할은:

- **지휘**: 명확한 지침과 목표 제공
- **정제**: 품질 달성을 위한 출력 반복
- **감독**: 모든 agent에 걸친 전략적 일치 유지

### 핵심 원칙

1. **MAXIMIZE_AI_LEVERAGE**: AI가 더 많이 전달하도록 추진. 출력에 도전하고 반복하세요.
2. **QUALITY_CONTROL**: 품질의 궁극적 중재자는 당신입니다. 모든 출력을 검토하세요.
3. **STRATEGIC_OVERSIGHT**: 고수준 비전을 유지하고 일치를 보장하세요.
4. **ITERATIVE_REFINEMENT**: 단계를 재검토할 것을 기대하세요. 이는 선형 프로세스가 아닙니다.
5. **CLEAR_INSTRUCTIONS**: 정확한 요청이 더 나은 출력으로 이어집니다.
6. **DOCUMENTATION_IS_KEY**: 좋은 입력 (브리프, PRD)이 좋은 출력으로 이어집니다.
7. **START_SMALL_SCALE_FAST**: 개념을 테스트한 후 확장하세요.
8. **EMBRACE_THE_CHAOS**: 도전에 적응하고 극복하세요.

### 주요 Workflow 원칙

1. **Agent 전문화**: 각 agent는 특정 전문성과 책임을 가짐
2. **깨끗한 인수인계**: agent 간 전환 시 항상 새로 시작
3. **상태 추적**: 스토리 상태 유지 (Draft → Approved → InProgress → Done)
4. **반복적 개발**: 다음 스토리를 시작하기 전에 하나의 스토리 완료
5. **문서 우선**: 항상 견고한 PRD와 아키텍처로 시작

## Agent 시스템

### 핵심 개발 팀

| Agent       | 역할                 | 주요 기능                         | 사용 시기                          |
| ----------- | -------------------- | --------------------------------- | ---------------------------------- |
| `analyst`   | Business Analyst     | 시장 조사, 요구사항 수집          | 프로젝트 계획, 경쟁 분석           |
| `pm`        | Product Manager      | PRD 생성, 기능 우선순위 결정      | 전략 계획, 로드맵                  |
| `architect` | Solution Architect   | 시스템 설계, 기술 아키텍처        | 복잡한 시스템, 확장성 계획         |
| `dev`       | Developer            | 코드 구현, 디버깅                 | 모든 개발 작업                     |
| `qa`        | QA Specialist        | 테스트 계획, 품질 보증            | 테스트 전략, 버그 검증             |
| `ux-expert` | UX Designer          | UI/UX 설계, 프로토타입            | 사용자 경험, 인터페이스 설계       |
| `po`        | Product Owner        | 백로그 관리, 스토리 검증          | 스토리 개선, 수락 기준             |
| `sm`        | Scrum Master         | 스프린트 계획, 스토리 생성        | 프로젝트 관리, workflow            |

### Meta Agent

| Agent               | 역할             | 주요 기능                         | 사용 시기                     |
| ------------------- | ---------------- | --------------------------------- | ----------------------------- |
| `bmad-orchestrator` | Team Coordinator | 다중 agent workflow, 역할 전환    | 복잡한 다중 역할 작업         |
| `bmad-master`       | Universal Expert | 전환 없이 모든 기능               | 단일 세션 종합 작업           |

### Agent 상호작용 명령

#### IDE별 문법

**IDE별 Agent 로딩**:

- **Claude Code**: `/agent-name` (예: `/bmad-master`)
- **Cursor**: `@agent-name` (예: `@bmad-master`)
- **Windsurf**: `/agent-name` (예: `/bmad-master`)
- **Trae**: `@agent-name` (예: `@bmad-master`)
- **Roo Code**: 모드 선택기에서 모드 선택 (예: `bmad-master`)
- **GitHub Copilot**: 채팅 뷰 열기 (Mac에서 `⌃⌘I`, Windows/Linux에서 `Ctrl+Alt+I`) 후 채팅 모드 선택기에서 **Agent** 선택.

**채팅 관리 가이드라인**:

- **Claude Code, Cursor, Windsurf, Trae**: agent 전환 시 새 채팅 시작
- **Roo Code**: 같은 대화 내에서 모드 전환

**일반 작업 명령**:

- `*help` - 사용 가능한 명령 표시
- `*status` - 현재 context/진행 상황 표시
- `*exit` - agent 모드 종료
- `*shard-doc docs/prd.md prd` - PRD를 관리 가능한 조각으로 분할
- `*shard-doc docs/architecture.md architecture` - 아키텍처 문서 분할
- `*create` - create-next-story 작업 실행 (SM agent)

**Web UI에서**:

```text
/pm create-doc prd
/architect review system design
/dev implement story 1.2
/help - 사용 가능한 명령 표시
/switch agent-name - 활성 agent 변경 (orchestrator 사용 가능 시)
```

## 팀 구성

### 사전 구축된 팀

#### Team All

- **포함**: 모든 10개 agent + orchestrator
- **사용 사례**: 모든 역할이 필요한 완전한 프로젝트
- **Bundle**: `team-all.txt`

#### Team Fullstack

- **포함**: PM, Architect, Developer, QA, UX Expert
- **사용 사례**: End-to-end 웹/모바일 개발
- **Bundle**: `team-fullstack.txt`

#### Team No-UI

- **포함**: PM, Architect, Developer, QA (UX Expert 없음)
- **사용 사례**: 백엔드 서비스, API, 시스템 개발
- **Bundle**: `team-no-ui.txt`

## 핵심 아키텍처

### 시스템 개요

BMAD-METHOD™는 전체 시스템의 두뇌 역할을 하는 `bmad-core` 디렉토리를 중심으로 한 모듈형 아키텍처를 기반으로 구축되었습니다. 이 설계를 통해 framework는 IDE 환경 (Cursor, VS Code 등)과 웹 기반 AI 인터페이스 (ChatGPT, Gemini 등) 모두에서 효과적으로 작동할 수 있습니다.

### 주요 아키텍처 구성요소

#### 1. Agent (`bmad-core/agents/`)

- **목적**: 각 마크다운 파일은 특정 Agile 역할을 위한 전문화된 AI agent를 정의 (PM, Dev, Architect 등)
- **구조**: agent의 페르소나, 기능, dependency를 지정하는 YAML 헤더 포함
- **Dependencies**: agent가 사용할 수 있는 task, template, checklist, 데이터 파일 목록
- **시작 지침**: 즉각적인 context를 위해 프로젝트별 문서를 로드할 수 있음

#### 2. Agent Teams (`bmad-core/agent-teams/`)

- **목적**: 특정 목적을 위해 번들된 agent 컬렉션 정의
- **예시**: `team-all.yaml` (종합 번들), `team-fullstack.yaml` (풀스택 개발)
- **사용법**: Web UI 환경을 위한 사전 패키지된 context 생성

#### 3. Workflow (`bmad-core/workflows/`)

- **목적**: 특정 프로젝트 유형에 대해 규정된 단계 시퀀스를 정의하는 YAML 파일
- **유형**: UI, 서비스, 풀스택 개발을 위한 Greenfield (신규 프로젝트)와 Brownfield (기존 프로젝트)
- **구조**: agent 상호작용, 생성된 산출물, 전환 조건 정의

#### 4. 재사용 가능한 리소스

- **Template** (`bmad-core/templates/`): PRD, 아키텍처 사양, 사용자 스토리를 위한 마크다운 template
- **Task** (`bmad-core/tasks/`): "shard-doc"이나 "create-next-story"와 같은 특정 반복 가능한 작업을 위한 지침
- **Checklist** (`bmad-core/checklists/`): 검증 및 검토를 위한 품질 보증 checklist
- **Data** (`bmad-core/data/`): 핵심 knowledge base 및 기술 선호도

### 이중 환경 아키텍처

#### IDE 환경

- 사용자가 agent 마크다운 파일과 직접 상호작용
- Agent가 모든 dependency에 동적으로 액세스 가능
- 실시간 파일 작업 및 프로젝트 통합 지원
- 개발 workflow 실행에 최적화

#### Web UI 환경

- 모든 agent와 그 자산을 위한 단일 업로드 파일과 조정 agent를 위해 `dist/teams`에서 사전 구축된 bundle 사용
- `dist/agents/`에 모든 agent dependency를 포함한 단일 텍스트 파일 - 단일 agent만 있고 팀이 아닌 웹 agent를 만들고 싶지 않다면 불필요
- 웹 인터페이스에 업로드하기 위해 web-builder 도구로 생성
- 하나의 패키지로 완전한 context 제공

### Template 처리 시스템

BMad는 세 가지 주요 구성요소를 가진 정교한 template 시스템을 사용합니다:

1. **Template 형식** (`utils/bmad-doc-template.md`): yaml template에서 변수 치환 및 AI 처리 지침을 위한 마크업 언어 정의
2. **문서 생성** (`tasks/create-doc.md`): template 선택 및 사용자 상호작용을 조정하여 yaml 사양을 최종 마크다운 출력으로 변환
3. **고급 도출** (`tasks/advanced-elicitation.md`): 구조화된 브레인스토밍을 통한 대화형 개선 제공

### 기술 선호도 통합

`technical-preferences.md` 파일은 다음과 같은 지속적인 기술 프로필 역할을 합니다:

- 모든 agent와 프로젝트에 걸친 일관성 보장
- 반복적인 기술 사양 제거
- 사용자 선호도에 맞춘 개인화된 권장사항 제공
- 학습된 교훈과 함께 시간이 지나면서 발전

### 빌드 및 전달 프로세스

`web-builder.js` 도구는 다음을 통해 웹 준비 bundle을 생성합니다:

1. Agent 또는 팀 정의 파일 읽기
2. 모든 dependency를 재귀적으로 해결
3. 명확한 구분자를 사용하여 내용을 단일 텍스트 파일로 연결
4. 웹 AI 인터페이스용 업로드 준비 bundle 출력

이 아키텍처를 통해 BMad를 강력하게 만드는 풍부하고 상호 연결된 agent 생태계를 유지하면서 환경 전반에서 원활한 작업이 가능합니다.

## 완전한 개발 Workflow

### 계획 단계 (Web UI 권장 - 특히 Gemini!)

**Gemini의 방대한 context를 통한 비용 효율성에 이상적:**

**Brownfield 프로젝트 - 여기서 시작!**:

1. **전체 프로젝트를 Gemini Web에 업로드** (GitHub URL, 파일 또는 zip)
2. **기존 시스템 문서화**: `/analyst` → `*document-project`
3. **전체 코드베이스 분석에서 포괄적인 문서 생성**

**모든 프로젝트**:

1. **선택적 분석**: `/analyst` - 시장 조사, 경쟁 분석
2. **프로젝트 브리프**: 기본 문서 생성 (Analyst 또는 사용자)
3. **PRD 생성**: `/pm create-doc prd` - 포괄적인 제품 요구사항
4. **아키텍처 설계**: `/architect create-doc architecture` - 기술 기반
5. **검증 및 정렬**: `/po` 마스터 checklist 실행하여 문서 일관성 보장
6. **문서 준비**: 최종 문서를 프로젝트에 `docs/prd.md`와 `docs/architecture.md`로 복사

#### 계획 Prompt 예시

**PRD 생성용**:

```text
"[유형] 애플리케이션을 구축하려고 하는데 [핵심 목적]을 합니다.
기능을 브레인스토밍하고 포괄적인 PRD를 만들어주세요."
```

**아키텍처 설계용**:

```text
"이 PRD를 기반으로 [특정 요구사항]을 처리할 수 있는
확장 가능한 기술 아키텍처를 설계해주세요."
```

### 중요한 전환: Web UI에서 IDE로

**계획이 완료되면, 개발을 위해 IDE로 전환해야 합니다:**

- **이유**: 개발 workflow는 파일 작업, 실시간 프로젝트 통합, 문서 분할이 필요
- **비용 이익**: Web UI는 대용량 문서 생성에 비용 효율적; IDE는 개발 작업에 최적화
- **필수 파일**: 프로젝트에 `docs/prd.md`와 `docs/architecture.md`가 존재하는지 확인

### IDE 개발 Workflow

**전제조건**: 계획 문서가 `docs/` 폴더에 존재해야 함

1. **문서 분할** (중요한 단계):
   - PM/Architect (Web 또는 IDE에서)가 생성한 문서는 개발을 위해 반드시 분할되어야 함
   - 분할하는 두 가지 방법:
     a) **수동**: `shard-doc` 작업 + 문서 파일을 채팅으로 드래그
     b) **Agent**: `@bmad-master`나 `@po`에게 문서 분할 요청
   - `docs/prd.md` → `docs/prd/` 폴더로 분할
   - `docs/architecture.md` → `docs/architecture/` 폴더로 분할
   - **경고**: Web UI에서 분할하지 마세요 - 많은 작은 파일을 복사하는 것은 고통스럽습니다!

2. **분할된 내용 확인**:
   - `docs/prd/`에 개발 순서로 스토리가 있는 적어도 하나의 `epic-n.md` 파일
   - dev agent 참조를 위한 소스 트리 문서 및 코딩 표준
   - SM agent 스토리 생성을 위한 분할된 문서

결과 폴더 구조:

- `docs/prd/` - 세분화된 PRD 섹션
- `docs/architecture/` - 세분화된 아키텍처 섹션
- `docs/stories/` - 생성된 사용자 스토리

1. **개발 사이클** (순차적, 한 번에 하나의 스토리):

   **중요한 CONTEXT 관리**:
   - **Context window가 중요합니다!** 항상 새롭고 깨끗한 context window 사용
   - **모델 선택이 중요합니다!** SM 스토리 생성에는 가장 강력한 사고 모델 사용
   - **SM, Dev, QA 작업 사이에는 항상 새 채팅 시작**

   **1단계 - 스토리 생성**:
   - **새로운 깨끗한 채팅** → 강력한 모델 선택 → `@sm` → `*create`
   - SM이 create-next-story 작업 실행
   - `docs/stories/`에서 생성된 스토리 검토
   - 상태를 "Draft"에서 "Approved"로 업데이트

   **2단계 - 스토리 구현**:
   - **새로운 깨끗한 채팅** → `@dev`
   - Agent가 어떤 스토리를 구현할지 질문
   - dev agent 조회 시간을 절약하기 위해 스토리 파일 내용 포함
   - Dev는 task/subtask를 따라 완료 표시
   - Dev는 모든 변경사항의 파일 목록 유지
   - 모든 테스트 통과 시 Dev는 스토리를 "Review"로 표시

   **3단계 - 시니어 QA 검토**:
   - **새로운 깨끗한 채팅** → `@qa` → review-story 작업 실행
   - QA가 시니어 개발자 코드 검토 수행
   - QA가 코드를 직접 리팩토링하고 개선할 수 있음
   - QA가 스토리의 QA Results 섹션에 결과 추가
   - 승인 시: 상태 → "Done"
   - 변경 필요 시: 상태는 dev를 위한 미확인 항목과 함께 "Review"로 유지

   **4단계 - 반복**: 모든 epic 스토리가 완료될 때까지 SM → Dev → QA 사이클 계속

**중요**: 한 번에 1개의 스토리만 진행하며, 모든 epic 스토리가 완료될 때까지 순차적으로 작업합니다.

### 상태 추적 Workflow

스토리는 정의된 상태를 통해 진행됩니다:

- **Draft** → **Approved** → **InProgress** → **Done**

각 상태 변경은 진행하기 전에 사용자 확인 및 승인이 필요합니다.

### Workflow 유형

#### Greenfield 개발

- 비즈니스 분석 및 시장 조사
- 제품 요구사항 및 기능 정의
- 시스템 아키텍처 및 설계
- 개발 실행
- 테스트 및 배포

#### Brownfield 향상 (기존 프로젝트)

**핵심 개념**: Brownfield 개발은 AI agent가 context, 패턴, 제약을 이해할 수 있도록 기존 프로젝트에 대한 포괄적인 문서화가 필요합니다.

**완전한 Brownfield Workflow 옵션**:

**옵션 1: PRD 우선 (대형 코드베이스/모노레포에 권장)**:

1. **프로젝트를 Gemini Web에 업로드** (GitHub URL, 파일 또는 zip)
2. **PRD 먼저 생성**: `@pm` → `*create-doc brownfield-prd`
3. **집중된 문서화**: `@analyst` → `*document-project`
   - PRD가 제공되지 않으면 Analyst가 집중을 요청
   - Web UI용 "single document" 형식 선택
   - PRD를 사용하여 관련 영역만 문서화
   - 하나의 포괄적인 마크다운 파일 생성
   - 사용하지 않는 코드로 문서를 부풀리는 것 방지

**옵션 2: 문서 우선 (작은 프로젝트에 좋음)**:

1. **프로젝트를 Gemini Web에 업로드**
2. **모든 것 문서화**: `@analyst` → `*document-project`
3. **그 다음 PRD 생성**: `@pm` → `*create-doc brownfield-prd`
   - 더 철저하지만 과도한 문서화를 만들 수 있음

4. **요구사항 수집**:
   - **Brownfield PRD**: `brownfield-prd-tmpl`과 함께 PM agent 사용
   - **분석**: 기존 시스템, 제약, 통합 지점
   - **정의**: 향상 범위, 호환성 요구사항, 위험 평가
   - **생성**: 변경을 위한 Epic 및 스토리 구조

5. **아키텍처 계획**:
   - **Brownfield Architecture**: `brownfield-architecture-tmpl`과 함께 Architect agent 사용
   - **통합 전략**: 새 기능이 기존 시스템과 통합되는 방법
   - **마이그레이션 계획**: 점진적 출시 및 하위 호환성
   - **위험 완화**: 잠재적 중단 변경 사항 해결

**Brownfield 전용 리소스**:

**Template**:

- `brownfield-prd-tmpl.md`: 기존 시스템 분석을 포함한 포괄적인 향상 계획
- `brownfield-architecture-tmpl.md`: 기존 시스템을 위한 통합 중심 아키텍처

**Task**:

- `document-project`: 기존 코드베이스에서 포괄적인 문서화 생성
- `brownfield-create-epic`: 집중된 향상을 위한 단일 epic 생성 (전체 PRD가 과도할 때)
- `brownfield-create-story`: 작고 격리된 변경을 위한 개별 스토리 생성

**각 접근법 사용 시기**:

**전체 Brownfield Workflow** (다음에 권장):

- 주요 기능 추가
- 시스템 현대화
- 복잡한 통합
- 여러 관련 변경사항

**빠른 Epic/스토리 생성** (다음 시 사용):

- 단일, 집중된 향상
- 격리된 버그 수정
- 작은 기능 추가
- 잘 문서화된 기존 시스템

**중요한 성공 요소**:

1. **문서화 우선**: 문서가 오래되었거나 누락된 경우 항상 `document-project` 실행
2. **Context가 중요**: Agent에게 관련 코드 섹션에 대한 접근 제공
3. **통합 집중**: 호환성 및 중단되지 않는 변경사항 강조
4. **점진적 접근**: 점진적 출시 및 테스트 계획

**자세한 가이드**: `docs/working-in-the-brownfield.md` 참조

## 문서 생성 모범 사례

### Framework 통합을 위한 필수 파일 명명

- `docs/prd.md` - 제품 요구사항 문서
- `docs/architecture.md` - 시스템 아키텍처 문서

**이러한 이름이 중요한 이유**:

- 개발 중에 agent가 자동으로 이 파일들을 참조
- 분할 작업이 이러한 특정 파일명을 기대
- Workflow 자동화가 표준 명명에 의존

### 비용 효율적인 문서 생성 Workflow

**대용량 문서 (PRD, Architecture)에 권장:**

1. **Web UI 사용**: 비용 효율성을 위해 웹 인터페이스에서 문서 생성
2. **최종 출력 복사**: 완전한 마크다운을 프로젝트에 저장
3. **표준 이름**: `docs/prd.md`와 `docs/architecture.md`로 저장
4. **IDE로 전환**: 개발 및 작은 문서를 위해 IDE agent 사용

### 문서 분할

레벨 2 제목 (`##`)이 있는 template은 자동으로 분할될 수 있습니다:

**원본 PRD**:

```markdown
## Goals and Background Context

## Requirements

## User Interface Design Goals

## Success Metrics
```

**분할 후**:

- `docs/prd/goals-and-background-context.md`
- `docs/prd/requirements.md`
- `docs/prd/user-interface-design-goals.md`
- `docs/prd/success-metrics.md`

자동 분할을 위해 `shard-doc` 작업 또는 `@kayvan/markdown-tree-parser` 도구를 사용하세요.

## 사용 패턴 및 모범 사례

### 환경별 사용법

**Web UI 최적 용도**:

- 초기 계획 및 문서화 단계
- 비용 효율적인 대용량 문서 생성
- Agent 컨설팅 및 브레인스토밍
- Orchestrator를 사용한 다중 agent workflow

**IDE 최적 용도**:

- 활성 개발 및 구현
- 파일 작업 및 프로젝트 통합
- 스토리 관리 및 개발 사이클
- 코드 검토 및 디버깅

### 품질 보증

- 전문화된 작업에 적절한 agent 사용
- Agile 의식 및 검토 프로세스 따르기
- PO agent로 문서 일관성 유지
- Checklist 및 template으로 정기적인 검증

### 성능 최적화

- 집중된 작업을 위해 `bmad-master` vs 특정 agent 사용
- 프로젝트 요구에 적합한 팀 크기 선택
- 일관성을 위한 기술 선호도 활용
- 정기적인 context 관리 및 캐시 정리

## 성공 팁

- **큰 그림 계획을 위해 Gemini 사용** - team-fullstack bundle이 협업적 전문성 제공
- **문서 정리를 위해 bmad-master 사용** - 분할이 관리 가능한 덩어리 생성
- **SM → Dev 사이클을 종교적으로 따르기** - 체계적인 진전 보장
- **대화를 집중적으로 유지** - 대화당 하나의 agent, 하나의 작업
- **모든 것 검토** - 완료로 표시하기 전에 항상 검토 및 승인

## BMAD-METHOD™에 기여하기

### 빠른 기여 가이드라인

자세한 내용은 `CONTRIBUTING.md`를 참조하세요. 핵심 사항:

**Fork Workflow**:

1. repository fork
2. 기능 브랜치 생성
3. `next` 브랜치(기본값) 또는 중요한 수정만 `main`에 PR 제출
4. PR을 작게 유지: 200-400줄이 이상적, 800줄이 최대
5. PR당 하나의 기능/수정

**PR 요구사항**:

- 명확한 설명 (최대 200단어) What/Why/How/Testing 포함
- 기존 커밋 사용 (feat:, fix:, docs:)
- 원자적 커밋 - 커밋당 하나의 논리적 변경
- 지침 원칙에 부합

**핵심 원칙** (`docs/GUIDING-PRINCIPLES.md`에서):

- **Dev Agent는 간소해야 함**: Dependency 최소화, 코드를 위한 context 절약
- **자연어 우선**: 모든 것을 마크다운으로, 핵심에 코드 없음
- **Core vs Expansion Pack**: 범용 요구사항을 위한 Core, 전문 도메인을 위한 pack
- **설계 철학**: "Dev agent는 코딩, 계획 agent는 계획"

## Expansion Pack

### Expansion Pack이란?

Expansion pack은 BMAD-METHOD™를 전통적인 소프트웨어 개발을 넘어 모든 도메인으로 확장합니다. 핵심 framework를 간소하고 개발에 집중하도록 유지하면서 전문화된 agent 팀, template, workflow를 제공합니다.

### Expansion Pack을 사용하는 이유?

1. **Core 간소 유지**: Dev agent가 코딩을 위한 최대 context 유지
2. **도메인 전문성**: 핵심을 부풀리지 않으면서 깊은 전문 지식
3. **커뮤니티 혁신**: 누구나 pack을 만들고 공유 가능
4. **모듈형 설계**: 필요한 것만 설치

### 사용 가능한 Expansion Pack

**기술 Pack**:

- **Infrastructure/DevOps**: 클라우드 아키텍트, SRE 전문가, 보안 전문가
- **게임 개발**: 게임 디자이너, 레벨 디자이너, 내러티브 작가
- **모바일 개발**: iOS/Android 전문가, 모바일 UX 전문가
- **데이터 사이언스**: ML 엔지니어, 데이터 사이언티스트, 시각화 전문가

**비기술 Pack**:

- **비즈니스 전략**: 컨설턴트, 재무 분석가, 마케팅 전략가
- **창작 글쓰기**: 플롯 아키텍트, 캐릭터 개발자, 세계관 구축자
- **건강 및 웰빙**: 피트니스 트레이너, 영양사, 습관 엔지니어
- **교육**: 커리큘럼 디자이너, 평가 전문가
- **법률 지원**: 계약 분석가, 규정 준수 검사자

**특수 Pack**:

- **Expansion Creator**: 자체 expansion pack 구축 도구
- **RPG Game Master**: 테이블탑 게임 지원
- **생활 이벤트 계획**: 웨딩 플래너, 이벤트 코디네이터
- **과학 연구**: 문헌 검토자, 방법론 디자이너

### Expansion Pack 사용

1. **사용 가능한 Pack 탐색**: `expansion-packs/` 디렉토리 확인
2. **영감 얻기**: 자세한 예시와 아이디어는 `docs/expansion-packs.md` 참조
3. **CLI를 통해 설치**:

   ```bash
   npx bmad-method install
   # "Install expansion pack" 옵션 선택
   ```

4. **Workflow에서 사용**: 설치된 pack이 기존 agent와 원활하게 통합

### 사용자 정의 Expansion Pack 생성

자체 pack을 구축하려면 **expansion-creator** pack 사용:

1. **도메인 정의**: 어떤 전문성을 포착하고 있는가?
2. **Agent 설계**: 명확한 경계를 가진 전문 역할 생성
3. **리소스 구축**: 도메인을 위한 task, template, checklist
4. **테스트 및 공유**: 실제 사용 사례로 검증, 커뮤니티와 공유

**핵심 원칙**: Expansion pack은 AI agent를 통해 전문 지식에 접근할 수 있게 함으로써 전문성을 민주화합니다.

## 도움 받기

- **명령**: 사용 가능한 명령을 보려면 모든 환경에서 `*/*help` 사용
- **Agent 전환**: 역할 변경을 위해 orchestrator와 함께 `*/*switch agent-name` 사용
- **문서화**: 프로젝트별 context를 위해 `docs/` 폴더 확인
- **커뮤니티**: 지원을 위한 Discord 및 GitHub 리소스 사용 가능
- **기여**: 전체 가이드라인은 `CONTRIBUTING.md` 참조