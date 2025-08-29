<!-- Powered by BMAD™ Core -->

# apply-qa-fixes

QA 결과(gate 및 assessments)를 기반으로 특정 story에 대한 수정사항을 구현합니다. 이 task는 Dev agent가 QA 출력물을 체계적으로 검토하고 story 파일에서 허용된 섹션만 업데이트하면서 코드/테스트 변경사항을 적용하는 데 사용됩니다.

## 목적

- story에 대한 QA 출력물 읽기 (gate YAML + assessment markdown)
- 우선순위가 정해진 결정론적 수정 계획 생성
- 격차를 해소하고 문제를 해결하기 위한 코드 및 테스트 변경사항 적용
- Dev agent에 대해 허용된 story 섹션만 업데이트

## 입력값

```yaml
required:
  - story_id: '{epic}.{story}' # 예: "2.2"
  - qa_root: `bmad-core/core-config.yaml` key `qa.qaLocation`에서 (예: `docs/project/qa`)
  - story_root: `bmad-core/core-config.yaml` key `devStoryLocation`에서 (예: `docs/project/stories`)

optional:
  - story_title: '{title}' # 누락된 경우 story H1에서 추출
  - story_slug: '{slug}' # 누락된 경우 title에서 추출 (소문자, 하이픈 처리)
```

## 읽어야 할 QA 소스

- Gate (YAML): `{qa_root}/gates/{epic}.{story}-*.yml`
  - 여러 개가 있으면 수정 시간 기준으로 가장 최근 것 사용
- Assessments (Markdown):
  - Test Design: `{qa_root}/assessments/{epic}.{story}-test-design-*.md`
  - Traceability: `{qa_root}/assessments/{epic}.{story}-trace-*.md`
  - Risk Profile: `{qa_root}/assessments/{epic}.{story}-risk-*.md`
  - NFR Assessment: `{qa_root}/assessments/{epic}.{story}-nfr-*.md`

## 전제 조건

- 리포지토리 빌드 및 테스트가 로컬에서 실행됨 (Deno 2)
- Lint 및 test 명령어 사용 가능:
  - `deno lint`
  - `deno test -A`

## 과정 (단계를 건너뛰지 마세요)

### 0) Core Config 로드 및 Story 위치 확인

- `bmad-core/core-config.yaml`을 읽고 `qa_root` 및 `story_root` 해석
- `{story_root}/{epic}.{story}.*.md`에서 story 파일 위치 확인
  - 누락된 경우 중단하고 올바른 story id/path 요청

### 1) QA 결과 수집

- 최신 gate YAML 파싱:
  - `gate` (PASS|CONCERNS|FAIL|WAIVED)
  - `top_issues[]` with `id`, `severity`, `finding`, `suggested_action`
  - `nfr_validation.*.status` 및 notes
  - `trace` 커버리지 요약/격차
  - `test_design.coverage_gaps[]`
  - `risk_summary.recommendations.must_fix[]` (있는 경우)
- 존재하는 assessment markdown을 읽고 명시적 격차/권장사항 추출

### 2) 결정론적 수정 계획 구축 (우선순위 순서)

우선순위 순서대로 적용, 가장 높은 우선순위 먼저:

1. `top_issues`의 높은 심각도 항목 (보안/성능/신뢰성/유지보수성)
2. NFR 상태: 모든 FAIL은 수정해야 함 → 그 다음 CONCERNS
3. Test Design `coverage_gaps` (지정된 경우 P0 시나리오 우선순위)
4. Trace 미커버 요구사항 (AC 수준)
5. Risk `must_fix` 권장사항
6. 중간 심각도 이슈, 그 다음 낮은 심각도

가이드라인:

- 코드 변경 전/후에 커버리지 격차를 해소하는 테스트를 우선시
- 변경사항을 최소화하고 목표에 집중; 프로젝트 architecture 및 TS/Deno 규칙 준수

### 3) 변경사항 적용

- 계획에 따라 코드 수정사항 구현
- 커버리지 격차 해소를 위한 누락 테스트 추가 (단위 테스트 우선; AC에서 요구하는 경우 통합 테스트)
- `deps.ts`를 통한 import 중앙화 유지 (`docs/project/typescript-rules.md` 참조)
- `src/core/di.ts`의 DI 경계 및 기존 패턴 준수

### 4) 검증

- `deno lint` 실행 및 이슈 수정
- 모든 테스트가 통과할 때까지 `deno test -A` 실행
- 깨끗해질 때까지 반복

### 5) Story 업데이트 (허용된 섹션만)

중요: Dev agent는 story 파일의 다음 섹션만 업데이트할 권한이 있습니다. 다른 섹션은 수정하지 마세요 (예: QA Results, Story, Acceptance Criteria, Dev Notes, Testing):

- Tasks / Subtasks Checkboxes (추가한 수정 하위 작업을 완료로 표시)
- Dev Agent Record →
  - Agent Model Used (변경된 경우)
  - Debug Log References (명령어/결과, 예: lint/tests)
  - Completion Notes List (무엇이 변경되었는지, 왜, 어떻게)
  - File List (모든 추가/수정/삭제된 파일)
- Change Log (적용된 수정사항을 설명하는 새로운 날짜 항목)
- Status (아래 규칙 참조)

Status 규칙:

- gate가 PASS이고 식별된 모든 격차가 해소된 경우 → `Status: Ready for Done` 설정
- 그 외의 경우 → `Status: Ready for Review` 설정 및 QA에게 재검토 실행 알림

### 6) Gate 파일 편집하지 말 것

- Dev는 gate YAML을 수정하지 않습니다. 수정사항이 문제를 해결한 경우, QA에게 `review-story` 재실행을 요청하여 gate 업데이트

## 차단 조건

- `bmad-core/core-config.yaml` 누락
- `story_id`에 대한 story 파일을 찾을 수 없음
- QA 아티팩트를 찾을 수 없음 (gate도 assessment도 없음)
  - 중단하고 QA에게 최소한 gate 파일 생성 요청 (또는 명확한 개발자 제공 수정 목록으로만 진행)

## 완료 체크리스트

- deno lint: 0개 문제
- deno test -A: 모든 테스트 통과
- 모든 높은 심각도 `top_issues` 해결
- NFR FAIL → 해결됨; CONCERNS 최소화되거나 문서화됨
- 커버리지 격차 해소되거나 근거와 함께 명시적으로 문서화됨
- Story 업데이트됨 (허용된 섹션만) File List 및 Change Log 포함
- Status 규칙에 따라 Status 설정

## 예시: Story 2.2

gate `docs/project/qa/gates/2.2-*.yml`이 다음을 보여주는 경우:

- `coverage_gaps`: Back action 동작 미테스트 (AC2)
- `coverage_gaps`: 중앙화된 의존성 강제 미테스트 (AC4)

수정 계획:

- Toolkit Menu "Back" action이 Main Menu로 돌아가는지 확인하는 테스트 추가
- service/view에 대한 import가 `deps.ts`를 통과하는지 검증하는 정적 테스트 추가
- lint/tests를 재실행하고 그에 따라 Dev Agent Record + File List 업데이트

## 핵심 원칙

- 결정론적, 위험 우선 우선순위
- 최소한의 유지 관리 가능한 변경사항
- 테스트는 동작을 검증하고 격차를 해소
- 허용된 story 업데이트 영역 엄격 준수
- Gate 소유권은 QA에게 유지; Dev는 Status를 통해 준비 상태 신호