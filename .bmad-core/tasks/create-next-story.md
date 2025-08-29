<!-- Powered by BMAD™ Core -->

# Create Next Story Task

## Purpose

프로젝트 진행상황과 epic 정의를 바탕으로 다음 논리적 story를 식별한 후, `Story Template`을 사용하여 포괄적이고 자체 완결적이며 실행 가능한 story 파일을 준비하는 것입니다. 이 task는 필요한 모든 기술적 컨텍스트, 요구사항, 승인 기준으로 story를 풍부하게 만들어 Developer Agent가 추가적인 연구나 자체적인 컨텍스트 찾기를 최소화하고 효율적으로 구현할 수 있도록 준비합니다.

## 순차적 Task 실행 (현재 Task가 완료될 때까지 진행하지 않음)

### 0. Core Configuration 로드 및 Workflow 확인

- 프로젝트 루트에서 `.bmad-core/core-config.yaml` 로드
- 파일이 존재하지 않으면 중단하고 사용자에게 알림: "core-config.yaml을 찾을 수 없습니다. 이 파일은 story 생성에 필요합니다. 다음 중 선택할 수 있습니다: 1) GITHUB bmad-core/core-config.yaml에서 복사하여 프로젝트에 맞게 구성 또는 2) 프로젝트에 대해 BMad installer를 실행하여 업그레이드하고 파일을 자동으로 추가. core-config.yaml을 추가하고 구성한 후 진행하세요."
- 주요 구성 추출: `devStoryLocation`, `prd.*`, `architecture.*`, `workflow.*`

### 1. 준비할 다음 Story 식별

#### 1.1 Epic 파일 찾기 및 기존 Story 검토

- 구성에서 `prdSharded`를 기반으로 epic 파일 찾기 (sharded location/pattern 또는 monolithic PRD 섹션)
- `devStoryLocation`에 story 파일이 있으면 가장 높은 `{epicNum}.{storyNum}.story.md` 파일 로드
- **가장 높은 story가 존재하는 경우:**
  - 상태가 'Done'인지 확인. 그렇지 않으면 사용자에게 알림: "경고: 미완성 story를 발견했습니다! 파일: {lastEpicNum}.{lastStoryNum}.story.md 상태: [현재 상태] 이 story를 먼저 수정해야 하지만, 위험을 수용하고 다음 story를 draft로 생성하시겠습니까?"
  - 진행하는 경우, 현재 epic의 다음 순차 story 선택
  - epic이 완료된 경우, 사용자에게 묻기: "Epic {epicNum} 완료: Epic {epicNum}의 모든 story가 완료되었습니다. 다음 중 선택하세요: 1) Epic {epicNum + 1}을 story 1로 시작 2) 작업할 특정 story 선택 3) story 생성 취소"
  - **중요**: 절대 자동으로 다른 epic으로 건너뛰지 않습니다. 사용자가 어떤 story를 생성할지 명시적으로 지시해야 합니다.
- **story 파일이 없는 경우:** 다음 story는 항상 1.1 (첫 번째 epic의 첫 번째 story)
- 사용자에게 식별된 story 알림: "준비를 위해 다음 story를 식별했습니다: {epicNum}.{storyNum} - {Story Title}"

### 2. Story 요구사항 수집 및 이전 Story Context

- 식별된 epic 파일에서 story 요구사항 추출
- 이전 story가 존재하는 경우, Dev Agent Record 섹션 검토:
  - 완료 노트 및 Debug Log 참조
  - 구현 편차 및 기술적 결정
  - 마주한 어려움 및 교훈
- 현재 story 준비에 영향을 주는 관련 통찰력 추출

### 3. Architecture Context 수집

#### 3.1 Architecture 읽기 전략 결정

- **`architectureVersion: >= v4`이고 `architectureSharded: true`인 경우**: `{architectureShardedLocation}/index.md`를 읽은 다음 아래의 구조화된 읽기 순서를 따름
- **그 외**: 유사한 섹션에 대해 monolithic `architectureFile` 사용

#### 3.2 Story 유형에 따른 Architecture 문서 읽기

**모든 Story의 경우:** tech-stack.md, unified-project-structure.md, coding-standards.md, testing-strategy.md

**Backend/API Story의 경우, 추가로:** data-models.md, database-schema.md, backend-architecture.md, rest-api-spec.md, external-apis.md

**Frontend/UI Story의 경우, 추가로:** frontend-architecture.md, components.md, core-workflows.md, data-models.md

**Full-Stack Story의 경우:** 위의 Backend 및 Frontend 섹션 모두 읽기

#### 3.3 Story별 기술 세부사항 추출

현재 story 구현과 직접 관련된 정보만 추출하세요. 소스 문서에 없는 새로운 라이브러리, 패턴 또는 표준을 발명하지 마세요.

추출 내용:

- story에서 사용할 특정 데이터 모델, 스키마 또는 구조
- story에서 구현하거나 사용해야 하는 API endpoint
- story의 UI 요소에 대한 컴포넌트 사양
- 새로운 코드의 파일 경로 및 명명 규칙
- story 기능에 특정한 테스트 요구사항
- story에 영향을 미치는 보안 또는 성능 고려사항

항상 소스 문서 인용: `[Source: architecture/{filename}.md#{section}]`

### 4. Project Structure 정렬 확인

- `docs/architecture/unified-project-structure.md`의 Project Structure Guide와 story 요구사항 상호 참조
- 파일 경로, 컴포넌트 위치 또는 모듈 이름이 정의된 구조와 일치하는지 확인
- story draft 내 "Project Structure Notes" 섹션에 구조적 충돌 문서화

### 5. 전체 Context로 Story Template 채우기

- 새 story 파일 생성: `{devStoryLocation}/{epicNum}.{storyNum}.story.md` using Story Template
- 기본 story 정보 채우기: 제목, 상태(Draft), Story statement, Epic의 승인 기준
- **`Dev Notes` 섹션 (중요):**
  - 중요: 이 섹션은 반드시 architecture 문서에서 추출한 정보만 포함해야 합니다. 절대 기술적 세부사항을 발명하거나 가정하지 마세요.
  - 단계 2-3의 모든 관련 기술적 세부사항을 카테고리별로 구성하여 포함:
    - **Previous Story Insights**: 이전 story에서 얻은 주요 교훈
    - **Data Models**: 특정 스키마, 검증 규칙, 관계 [소스 참조와 함께]
    - **API Specifications**: endpoint 세부사항, 요청/응답 형식, 인증 요구사항 [소스 참조와 함께]
    - **Component Specifications**: UI 컴포넌트 세부사항, props, 상태 관리 [소스 참조와 함께]
    - **File Locations**: 프로젝트 구조를 기반으로 새 코드가 생성되어야 할 정확한 경로
    - **Testing Requirements**: testing-strategy.md의 특정 테스트 케이스 또는 전략
    - **Technical Constraints**: 버전 요구사항, 성능 고려사항, 보안 규칙
  - 모든 기술적 세부사항은 소스 참조를 포함해야 합니다: `[Source: architecture/{filename}.md#{section}]`
  - 카테고리에 대한 정보가 architecture docs에서 발견되지 않으면 명시적으로 기술: "architecture docs에서 특정 가이드를 찾을 수 없음"
- **`Tasks / Subtasks` 섹션:**
  - Epic 요구사항, Story AC, 검토된 Architecture 정보만을 기반으로 한 상세하고 순차적인 기술적 작업 목록 생성
  - 각 작업은 관련 architecture 문서를 참조해야 함
  - Testing Strategy를 기반으로 한 unit testing을 명시적 하위작업으로 포함
  - 해당하는 경우 작업을 AC에 연결 (예: `Task 1 (AC: 1, 3)`)
- 단계 4에서 발견된 프로젝트 구조 정렬 또는 불일치에 대한 노트 추가

### 6. Story Draft 완료 및 검토

- 완전성과 정확성을 위해 모든 섹션 검토
- 기술적 세부사항에 대한 모든 소스 참조가 포함되었는지 확인
- 작업이 epic 요구사항과 architecture 제약 조건 모두와 일치하는지 확인
- 상태를 "Draft"로 업데이트하고 story 파일 저장
- `.bmad-core/tasks/execute-checklist` `.bmad-core/checklists/story-draft-checklist` 실행
- 다음을 포함하여 사용자에게 요약 제공:
  - 생성된 story: `{devStoryLocation}/{epicNum}.{storyNum}.story.md`
  - 상태: Draft
  - architecture docs에서 포함된 주요 기술적 컴포넌트
  - epic과 architecture 간에 주목된 편차 또는 충돌
  - Checklist 결과
  - 다음 단계: 복잡한 story의 경우, 사용자가 story draft를 신중히 검토하고 선택적으로 PO가 `.bmad-core/tasks/validate-next-story` task를 실행하도록 제안