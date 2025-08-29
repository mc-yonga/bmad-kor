# /apply-qa-fixes Task

When this command is used, execute the following task:

<!-- Powered by BMAD™ Core -->

# apply-qa-fixes

특정 story에 대한 QA 결과(gate 및 assessment)를 기반으로 수정사항을 구현합니다. 이 task는 Dev agent가 QA 출력을 체계적으로 소비하고 코드/테스트 변경을 적용하면서 story 파일의 허용된 섹션만 업데이트하도록 합니다.

## 목적

- story에 대한 QA 출력 읽기 (gate YAML + assessment markdown)
- 우선순위가 있는 결정론적 수정 계획 생성
- 격차를 메우고 이슈를 해결하기 위한 코드 및 테스트 변경 적용
- Dev agent의 허용된 story 섹션만 업데이트

## 입력값

```yaml
required:
  - story_id: '{epic}.{story}' # 예: "2.2"
  - qa_root: `bmad-core/core-config.yaml` 키 `qa.qaLocation`에서 (예: `docs/project/qa`)
  - story_root: `bmad-core/core-config.yaml` 키 `devStoryLocation`에서 (예: `docs/project/stories`)

optional:
  - story_title: '{title}' # 누락된 경우 story H1에서 파생
  - story_slug: '{slug}' # 누락된 경우 title에서 파생 (소문자, 하이픈 처리)
```

## 읽어야 할 QA 소스

- Gate (YAML): `{qa_root}/gates/{epic}.{story}-*.yml`
  - 여러 개인 경우, 수정 시간을 기준으로 가장 최근 것 사용
- Assessment (Markdown):
  - Test Design: `{qa_root}/assessments/{epic}.{story}-test-design-*.md`
  - Traceability: `{qa_root}/assessments/{epic}.{story}-trace-*.md`
  - Risk Profile: `{qa_root}/assessments/{epic}.{story}-risk-*.md`
  - NFR Assessment: `{qa_root}/assessments/{epic}.{story}-nfr-*.md`

## 사전 요구사항

- 저장소가 로컬에서 빌드되고 테스트 실행됨 (Deno 2)
- Lint 및 test 명령 사용 가능:
  - `deno lint`
  - `deno test -A`

## 프로세스 (단계 건너뛰지 마세요)

### 0) Core Config 로드 및 Story 위치 찾기

- `bmad-core/core-config.yaml` 읽고 `qa_root` 및 `story_root` 해석
- `{story_root}/{epic}.{story}.*.md`에서 story 파일 위치 찾기
  - 누락된 경우 중단하고 올바른 story id/path 요청

### 1) QA 발견사항 수집

- 최신 gate YAML 파싱:
  - `gate` (PASS|CONCERNS|FAIL|WAIVED)
  - `top_issues[]` with `id`, `severity`, `finding`, `suggested_action`
  - `nfr_validation.*.status` 및 notes
  - `trace` coverage 요약/격차
  - `test_design.coverage_gaps[]`
  - `risk_summary.recommendations.must_fix[]` (있는 경우)
- 존재하는 assessment markdown 읽고 명시적 격차/권장사항 추출

### 2) 결정론적 수정 계획 구축 (우선순위 순서)

순서대로 적용, 우선순위가 높은 것부터:

1. `top_issues`의 높은 심각도 항목 (보안/성능/신뢰성/유지보수성)
2. NFR 상태: 모든 FAIL은 수정되어야 함 → 그다음 CONCERNS
3. Test Design `coverage_gaps` (P0 시나리오가 지정된 경우 우선순위)
4. Trace에서 커버되지 않은 요구사항 (AC 수준)
5. Risk `must_fix` 권장사항
6. 중간 심각도 이슈, 그다음 낮은 심각도

가이드라인:

- 코드 변경 전/과 함께 coverage 격차를 메우는 테스트 선호
- 변경사항을 최소화하고 타겟팅; 프로젝트 architecture 및 TS/Deno 규칙 따르기

### 3) 변경사항 적용

- 계획에 따른 코드 수정 구현
- coverage 격차를 메우기 위한 누락된 테스트 추가 (unit 우선; AC에서 요구되는 경우 integration)
- `deps.ts`를 통한 import 중앙화 유지 (`docs/project/typescript-rules.md` 참조)
- `src/core/di.ts`의 DI 경계 및 기존 패턴 따르기

### 4) 검증

- `deno lint` 실행하고 이슈 수정
- 모든 테스트가 통과할 때까지 `deno test -A` 실행
- 깔끔해질 때까지 반복

### 5) Story 업데이트 (허용된 섹션만)

중요: Dev agent는 story 파일의 다음 섹션만 업데이트할 권한이 있습니다. 다른 섹션 (예: QA Results, Story, Acceptance Criteria, Dev Notes, Testing)은 수정하지 마세요:

- Tasks / Subtasks Checkboxes (추가한 수정 subtask를 완료로 표시)
- Dev Agent Record →
  - Agent Model Used (변경된 경우)
  - Debug Log References (명령/결과, 예: lint/tests)
  - Completion Notes List (무엇이 변경되었는지, 왜, 어떻게)
  - File List (추가/수정/삭제된 모든 파일)
- Change Log (적용된 수정사항을 설명하는 새로운 날짜 항목)
- Status (아래 규칙 참조)

Status 규칙:

- gate가 PASS이고 식별된 모든 격차가 메워진 경우 → `Status: Ready for Done` 설정
- 그렇지 않은 경우 → `Status: Ready for Review` 설정하고 QA에 재검토 실행 통지

### 6) Gate 파일 편집 금지

- Dev는 gate YAML을 수정하지 않습니다. 수정사항이 이슈를 해결하는 경우, QA에 `review-story` 재실행을 요청하여 gate 업데이트

## 차단 조건

- `bmad-core/core-config.yaml` 누락
- `story_id`에 대한 Story 파일을 찾을 수 없음
- QA artifact를 찾을 수 없음 (gate도 assessment도 없음)
  - 중단하고 QA에 최소한 gate 파일 생성 요청 (또는 명확한 개발자 제공 수정 목록으로만 진행)

## 완료 체크리스트

- deno lint: 0개 문제
- deno test -A: 모든 테스트 통과
- 모든 높은 심각도 `top_issues` 해결
- NFR FAIL → 해결됨; CONCERNS 최소화 또는 문서화
- Coverage 격차 메워짐 또는 근거와 함께 명시적으로 문서화
- Story 업데이트 (허용된 섹션만) File List 및 Change Log 포함
- Status 규칙에 따른 Status 설정

## 예시: Story 2.2

gate `docs/project/qa/gates/2.2-*.yml`이 다음을 보여주는 경우:

- `coverage_gaps`: Back action 동작이 테스트되지 않음 (AC2)
- `coverage_gaps`: 중앙화된 종속성 강제가 테스트되지 않음 (AC4)

수정 계획:

- Toolkit Menu "Back" action이 Main Menu로 돌아가는지 확인하는 테스트 추가
- service/view의 import가 `deps.ts`를 통해 이루어지는지 확인하는 정적 테스트 추가
- lint/tests 재실행하고 Dev Agent Record + File List 적절히 업데이트

## 핵심 원칙

- 결정론적, 위험 우선 순위
- 최소한이고 유지보수 가능한 변경
- 테스트가 동작을 검증하고 격차를 메움
- 허용된 story 업데이트 영역 엄격 준수
- Gate 소유권은 QA에 남겨둠; Dev는 Status를 통해 준비 상태 신호