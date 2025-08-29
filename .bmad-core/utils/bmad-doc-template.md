<!-- Powered by BMAD™ Core -->

# BMad Document Template 사양

## 개요

BMad document template은 YAML 형식으로 정의되어 인터랙티브 문서 생성과 agent 상호작용을 구동합니다. Template은 구조 정의와 콘텐츠 생성을 분리하여 인간과 LLM agent 모두에게 친화적으로 만듭니다.

## Template 구조

```yaml
template:
  id: template-identifier
  name: Human Readable Template Name
  version: 1.0
  output:
    format: markdown
    filename: default-path/to/{{filename}}.md
    title: '{{variable}} Document Title'

workflow:
  mode: interactive
  elicitation: advanced-elicitation

sections:
  - id: section-id
    title: Section Title
    instruction: |
      Detailed instructions for the LLM on how to handle this section
    # ... additional section properties
```

## 핵심 필드

### Template Metadata

- **id**: template의 고유 식별자
- **name**: UI에 표시되는 사람이 읽기 쉬운 이름
- **version**: 변경 사항 추적을 위한 template 버전
- **output.format**: document template의 기본값 "markdown"
- **output.filename**: 기본 출력 파일 경로 (변수 포함 가능)
- **output.title**: 문서 제목 (markdown에서 H1이 됨)

### Workflow 구성

- **workflow.mode**: 기본 상호작용 모드 ("interactive" 또는 "yolo")
- **workflow.elicitation**: 사용할 elicitation 작업 ("advanced-elicitation")

## Section 속성

### 필수 필드

- **id**: 고유한 section 식별자
- **title**: Section 제목 텍스트
- **instruction**: 이 section을 처리하는 방법에 대한 LLM을 위한 상세한 가이드

### 선택적 필드

#### 콘텐츠 제어

- **type**: 구조화된 section을 위한 콘텐츠 타입 힌트
- **template**: section 콘텐츠의 고정 template 텍스트
- **item_template**: section 내 반복 가능한 항목을 위한 template
- **prefix**: 번호가 매겨진 항목의 접두사 (예: "FR", "NFR")

#### 동작 플래그

- **elicit**: Boolean - section 렌더링 후 elicitation 적용
- **repeatable**: Boolean - section이 여러 번 반복될 수 있음
- **condition**: String - section 포함 조건 (예: "has ui requirements")

#### Agent 권한

- **owner**: String - 이 section을 처음 생성/채우는 agent 역할
- **editors**: Array - 이 section을 수정할 수 있는 agent 역할 목록
- **readonly**: Boolean - 초기 생성 후 section을 수정할 수 없음

#### 콘텐츠 가이드

- **examples**: 예시 콘텐츠 배열 (출력에는 포함되지 않음)
- **choices**: 일반적인 결정을 위한 선택 옵션이 있는 객체
- **placeholder**: 기본 placeholder 텍스트

#### 구조

- **sections**: 중첩된 하위 section의 배열

## 지원되는 타입

### 콘텐츠 타입

- **bullet-list**: 순서 없는 목록 항목
- **numbered-list**: 선택적 접두사가 있는 순서 있는 목록
- **paragraphs**: 자유 형식 단락 텍스트
- **table**: 구조화된 테이블 데이터
- **code-block**: 코드 또는 구성 블록
- **template-text**: 변수 치환이 있는 고정 template
- **mermaid**: 지정된 타입과 세부 사항이 있는 Mermaid 다이어그램

### 특별한 타입

- **repeatable-container**: 여러 인스턴스를 위한 컨테이너
- **conditional-block**: 조건에 따라 표시되는 콘텐츠
- **choice-selector**: 사용자에게 선택 제시

## 고급 기능

### 변수 치환

제목, template, 콘텐츠에서 `{{variable_name}}` 사용:

```yaml
title: 'Epic {{epic_number}} {{epic_title}}'
template: 'As a {{user_type}}, I want {{action}}, so that {{benefit}}.'
```

### 조건부 Section

```yaml
- id: ui-section
  title: User Interface Design
  condition: Project has UX/UI Requirements
  instruction: Only include if project has UI components
```

### Choice 통합

```yaml
choices:
  architecture: [Monolith, Microservices, Serverless]
  testing: [Unit Only, Unit + Integration, Full Pyramid]
```

### Mermaid 다이어그램

```yaml
- id: system-architecture
  title: System Architecture Diagram
  type: mermaid
  instruction: Create a system architecture diagram showing key components and data flow
  mermaid_type: flowchart
  details: |
    Show the following components:
    - User interface layer
    - API gateway
    - Core services
    - Database layer
    - External integrations
```

**지원되는 mermaid_type 값:**

**핵심 다이어그램 타입:**

- `flowchart` - 플로우 차트와 프로세스 다이어그램
- `sequenceDiagram` - 상호작용을 위한 시퀀스 다이어그램
- `classDiagram` - 클래스 관계 다이어그램 (UML)
- `stateDiagram` - 상태 전이 다이어그램
- `erDiagram` - 엔티티 관계 다이어그램
- `gantt` - 타임라인을 위한 Gantt 차트
- `pie` - 데이터 시각화를 위한 파이 차트

**고급 다이어그램 타입:**

- `journey` - 사용자 여정 맵
- `mindmap` - 브레인스토밍을 위한 마인드맵
- `timeline` - 시간순 이벤트를 위한 타임라인 다이어그램
- `quadrantChart` - 데이터 분류를 위한 사분면 차트
- `xyChart` - XY 차트 (막대 차트, 선 차트)
- `sankey` - 플로우 시각화를 위한 Sankey 다이어그램

**특화 타입:**

- `c4Context` - C4 context 다이어그램 (실험적)
- `requirement` - 요구사항 다이어그램
- `packet` - 네트워크 패킷 다이어그램
- `block` - 블록 다이어그램
- `kanban` - 칸반 보드

### Agent 권한 예제

```yaml
- id: story-details
  title: Story
  owner: scrum-master
  editors: [scrum-master]
  readonly: false
  sections:
    - id: dev-notes
      title: Dev Notes
      owner: dev-agent
      editors: [dev-agent]
      readonly: false
      instruction: Implementation notes and technical details
    - id: qa-results
      title: QA Results
      owner: qa-agent
      editors: [qa-agent]
      readonly: true
      instruction: Quality assurance test results
```

### 반복 가능한 Section

```yaml
- id: epic-details
  title: Epic {{epic_number}} {{epic_title}}
  repeatable: true
  sections:
    - id: story
      title: Story {{epic_number}}.{{story_number}} {{story_title}}
      repeatable: true
      sections:
        - id: criteria
          title: Acceptance Criteria
          type: numbered-list
          item_template: '{{criterion_number}}: {{criteria}}'
          repeatable: true
```

### 코드 블록이 있는 예제

````yaml
examples:
  - 'FR6: The system must authenticate users within 2 seconds'
  - |
    ```mermaid
    sequenceDiagram
        participant User
        participant API
        participant DB
        User->>API: POST /login
        API->>DB: Validate credentials
        DB-->>API: User data
        API-->>User: JWT token
    ```
  - |
    **Architecture Decision Record**

    **Decision**: Use PostgreSQL for primary database
    **Rationale**: ACID compliance and JSON support needed
    **Consequences**: Requires database management expertise
````

## Section 계층구조

Template은 첫 번째 H2부터 시작하는 완전한 문서 구조를 정의합니다 - 각 레벨은 다음 H#입니다:

```yaml
sections:
  - id: overview
    title: Project Overview
    sections:
      - id: goals
        title: Goals
      - id: scope
        title: Scope
        sections:
          - id: in-scope
            title: In Scope
          - id: out-scope
            title: Out of Scope
```

## 처리 흐름

1. **Template 파싱**: YAML 구조 로드 및 검증
2. **Workflow 초기화**: 상호작용 모드와 elicitation 설정
3. **Section 처리**: 각 section을 순서대로 처리:
   - 조건 확인
   - 지시사항 적용
   - 콘텐츠 생성
   - choice와 변수 처리
   - 지정된 경우 elicitation 적용
   - 중첩된 section 처리
4. **출력 생성**: 깔끔한 markdown 문서 생성

## 모범 사례

### Template 디자인

- 지시사항을 명확하고 구체적으로 유지
- 복잡한 콘텐츠에는 예제 사용
- section을 논리적으로 구조화
- LLM을 위한 모든 필요한 가이드 포함

### 콘텐츠 지시사항

- 예상 형식에 대해 명시적으로 기술
- 결정에 대한 이유 포함
- 상호작용 패턴 명시
- 필요시 다른 문서 참조

### 변수 명명

- 설명적인 변수 이름 사용
- 일관된 명명 규칙 준수
- 예상 변수 값 문서화

### 예제 사용

- 복잡한 section에 구체적인 예제 제공
- 간단하고 복잡한 경우 모두 포함
- 현실적인 프로젝트 시나리오 사용
- 도움이 될 때 코드 블록과 다이어그램 포함

## 검증

Template은 다음 사항에 대해 검증되어야 합니다:

- 유효한 YAML 구문
- 필수 필드 존재
- 일관된 section ID
- 적절한 중첩 구조
- 유효한 변수 참조

## 레거시에서 마이그레이션

markdown+frontmatter template에서 변환할 때:

1. 임베디드 `[[LLM:]]` 지시사항을 `instruction` 필드로 추출
2. `<<REPEAT>>` 블록을 `repeatable: true` section으로 변환
3. `^^CONDITIONS^^`를 `condition` 필드로 추출
4. `@{examples}`를 `examples` 배열로 이동
5. `{{placeholders}}`를 적절한 변수 구문으로 변환

이 사양은 template이 복잡한 문서 생성에 필요한 유연성을 유지하면서 인간이 읽을 수 있고 기계가 처리할 수 있도록 보장합니다.