<!-- Powered by BMAD™ Core -->

# test-design

스토리 구현을 위해 적절한 test level 권장사항과 함께 포괄적인 테스트 시나리오를 생성합니다.

## Inputs

```yaml
required:
  - story_id: '{epic}.{story}' # 예: "1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md' # core-config.yaml의 경로
  - story_title: '{title}' # 누락된 경우, 스토리 파일 H1에서 추출
  - story_slug: '{slug}' # 누락된 경우, 제목에서 추출 (소문자, 하이픈 구분)
```

## Purpose

무엇을 테스트할지, 어떤 레벨에서 (unit/integration/e2e) 테스트할지, 그리고 그 이유를 식별하는 완전한 테스트 전략을 설계합니다. 이를 통해 적절한 테스트 경계를 유지하면서 중복 없이 효율적인 테스트 커버리지를 보장합니다.

## Dependencies

```yaml
data:
  - test-levels-framework.md # Unit/Integration/E2E 결정 기준
  - test-priorities-matrix.md # P0/P1/P2/P3 분류 시스템
```

## Process

### 1. 스토리 요구사항 분석

각 acceptance criterion을 테스트 가능한 시나리오로 분해합니다. 각 AC에 대해:

- 테스트할 핵심 기능 식별
- 필요한 데이터 변형 결정
- 오류 조건 고려
- Edge case 주목

### 2. Test Level Framework 적용

**참조:** 상세 기준은 `test-levels-framework.md` 로드

빠른 규칙:

- **Unit**: 순수 로직, 알고리즘, 계산
- **Integration**: 컴포넌트 상호작용, DB 작업
- **E2E**: 중요한 사용자 여정, 규정 준수

### 3. 우선순위 할당

**참조:** 분류는 `test-priorities-matrix.md` 로드

빠른 우선순위 할당:

- **P0**: 매출 중요, 보안, 규정 준수
- **P1**: 핵심 사용자 여정, 자주 사용됨
- **P2**: 보조 기능, 관리자 기능
- **P3**: 있으면 좋은 기능, 거의 사용되지 않음

### 4. 테스트 시나리오 설계

식별된 각 테스트 요구사항에 대해 다음을 생성:

```yaml
test_scenario:
  id: '{epic}.{story}-{LEVEL}-{SEQ}'
  requirement: 'AC 참조'
  priority: P0|P1|P2|P3
  level: unit|integration|e2e
  description: '무엇을 테스트하는지'
  justification: '이 레벨을 선택한 이유'
  mitigates_risks: ['RISK-001'] # Risk profile이 존재하는 경우
```

### 5. 커버리지 검증

다음을 확인:

- 모든 AC에 최소 하나의 테스트가 있음
- 레벨 간 중복 커버리지 없음
- 중요한 경로에 여러 레벨이 있음
- Risk 완화 방안이 처리됨

## Outputs

### Output 1: Test Design Document

**저장 위치:** `qa.qaLocation/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md`

```markdown
# Test Design: Story {epic}.{story}

Date: {date}
Designer: Quinn (Test Architect)

## 테스트 전략 개요

- 총 테스트 시나리오: X
- Unit tests: Y (A%)
- Integration tests: Z (B%)
- E2E tests: W (C%)
- 우선순위 분포: P0: X, P1: Y, P2: Z

## Acceptance Criteria별 테스트 시나리오

### AC1: {description}

#### Scenarios

| ID           | Level       | Priority | Test                      | Justification            |
| ------------ | ----------- | -------- | ------------------------- | ------------------------ |
| 1.3-UNIT-001 | Unit        | P0       | Validate input format     | Pure validation logic    |
| 1.3-INT-001  | Integration | P0       | Service processes request | Multi-component flow     |
| 1.3-E2E-001  | E2E         | P1       | User completes journey    | Critical path validation |

[모든 AC에 대해 계속...]

## Risk 커버리지

[Risk profile이 존재하는 경우 테스트 시나리오를 식별된 risk에 매핑]

## 권장 실행 순서

1. P0 Unit tests (빠른 실패)
2. P0 Integration tests
3. P0 E2E tests
4. P1 tests 순서대로
5. 시간이 허용하는 대로 P2+
```

### Output 2: Gate YAML Block

Quality gate에 포함할 내용 생성:

```yaml
test_design:
  scenarios_total: X
  by_level:
    unit: Y
    integration: Z
    e2e: W
  by_priority:
    p0: A
    p1: B
    p2: C
  coverage_gaps: [] # 테스트가 없는 AC 목록
```

### Output 3: Trace References

trace-requirements 작업에서 사용할 내용 출력:

```text
Test design matrix: qa.qaLocation/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md
P0 tests identified: {count}
```

## Quality Checklist

마무리 전 다음을 검증:

- [ ] 모든 AC에 테스트 커버리지가 있음
- [ ] 테스트 레벨이 적절함 (과도한 테스트 아님)
- [ ] 레벨 간 중복 커버리지 없음
- [ ] 우선순위가 비즈니스 위험과 일치함
- [ ] 테스트 ID가 명명 규칙을 따름
- [ ] 시나리오가 원자적이고 독립적임

## 주요 원칙

- **Shift left**: Integration보다 unit을, E2E보다 integration을 선호
- **Risk 기반**: 잘못될 수 있는 것에 집중
- **효율적인 커버리지**: 적절한 레벨에서 한 번만 테스트
- **유지보수성**: 장기적인 테스트 유지보수 고려
- **빠른 피드백**: 빠른 테스트를 먼저 실행