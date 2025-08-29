# /test-design Task

이 명령어가 사용될 때, 다음 작업을 실행하세요:

<!-- Powered by BMAD™ Core -->

# test-design

스토리 구현을 위한 적절한 테스트 레벨 권장사항이 포함된 포괄적인 테스트 시나리오를 생성합니다.

## Inputs

```yaml
required:
  - story_id: '{epic}.{story}' # 예: "1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md' # core-config.yaml의 경로
  - story_title: '{title}' # 누락된 경우, 스토리 파일 H1에서 추출
  - story_slug: '{slug}' # 누락된 경우, 제목에서 추출 (소문자, 하이픈 구분)
```

## 목적

무엇을 테스트할지, 어떤 레벨에서 (unit/integration/e2e), 그리고 왜 그래야 하는지 식별하는 완전한 테스트 전략을 설계합니다. 이는 적절한 테스트 경계를 유지하면서 중복 없이 효율적인 테스트 커버리지를 보장합니다.

## Dependencies

```yaml
data:
  - test-levels-framework.md # Unit/Integration/E2E 결정 기준
  - test-priorities-matrix.md # P0/P1/P2/P3 분류 시스템
```

## 프로세스

### 1. 스토리 요구사항 분석

각 수용 기준을 테스트 가능한 시나리오로 분해합니다. 각 AC에 대해:

- 테스트할 핵심 기능 식별
- 필요한 데이터 변형 결정
- 오류 조건 고려
- Edge case 주목

### 2. 테스트 레벨 Framework 적용

**참조:** 상세한 기준을 위해 `test-levels-framework.md` 로드

간단한 규칙:

- **Unit**: 순수 로직, 알고리즘, 계산
- **Integration**: 컴포넌트 상호작용, DB 연산
- **E2E**: 중요한 사용자 여정, 규정 준수

### 3. 우선순위 할당

**참조:** 분류를 위해 `test-priorities-matrix.md` 로드

빠른 우선순위 할당:

- **P0**: 수익 중요, 보안, 규정 준수
- **P1**: 핵심 사용자 여정, 자주 사용됨
- **P2**: 보조 기능, 관리자 기능
- **P3**: 좋으면 좋은, 드물게 사용됨

### 4. 테스트 시나리오 설계

식별된 각 테스트 요구사항에 대해 생성:

```yaml
test_scenario:
  id: '{epic}.{story}-{LEVEL}-{SEQ}'
  requirement: 'AC 참조'
  priority: P0|P1|P2|P3
  level: unit|integration|e2e
  description: '테스트되는 내용'
  justification: '이 레벨이 선택된 이유'
  mitigates_risks: ['RISK-001'] # 위험 프로필이 존재하는 경우
```

### 5. 커버리지 검증

확인사항:

- 모든 AC에 최소 하나의 테스트가 있음
- 레벨 간 중복 커버리지 없음
- 중요 경로는 여러 레벨을 가짐
- 위험 완화가 다뤄짐

## Outputs

### Output 1: 테스트 설계 문서

**저장 위치:** `qa.qaLocation/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md`

```markdown
# 테스트 설계: 스토리 {epic}.{story}

날짜: {date}
설계자: Quinn (Test Architect)

## 테스트 전략 개요

- 총 테스트 시나리오: X
- Unit 테스트: Y (A%)
- Integration 테스트: Z (B%)
- E2E 테스트: W (C%)
- 우선순위 분포: P0: X, P1: Y, P2: Z

## 수용 기준별 테스트 시나리오

### AC1: {설명}

#### 시나리오

| ID           | 레벨        | 우선순위 | 테스트                    | 근거                     |
| ------------ | ----------- | -------- | ------------------------- | ------------------------ |
| 1.3-UNIT-001 | Unit        | P0       | 입력 형식 검증            | 순수 검증 로직           |
| 1.3-INT-001  | Integration | P0       | 서비스가 요청 처리        | 다중 컴포넌트 흐름       |
| 1.3-E2E-001  | E2E         | P1       | 사용자가 여정 완료        | 중요 경로 검증           |

[모든 AC에 대해 계속...]

## 위험 커버리지

[위험 프로필이 존재하는 경우 테스트 시나리오를 식별된 위험에 매핑]

## 권장 실행 순서

1. P0 Unit 테스트 (빠른 실패)
2. P0 Integration 테스트
3. P0 E2E 테스트
4. P1 테스트 순서대로
5. 시간이 허락하는 한 P2+
```

### Output 2: Gate YAML Block

품질 게이트 포함을 위해 생성:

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

### Output 3: 추적 참조

trace-requirements 작업에서 사용하기 위해 출력:

```text
테스트 설계 매트릭스: qa.qaLocation/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md
식별된 P0 테스트: {개수}
```

## 품질 체크리스트

완료하기 전에 확인:

- [ ] 모든 AC에 테스트 커버리지가 있음
- [ ] 테스트 레벨이 적절함 (과도한 테스트 없음)
- [ ] 레벨 간 중복 커버리지 없음
- [ ] 우선순위가 비즈니스 위험과 일치함
- [ ] 테스트 ID가 명명 규칙을 따름
- [ ] 시나리오가 원자적이고 독립적임

## 핵심 원칙

- **Shift left**: integration보다 unit을, E2E보다 integration을 선호
- **위험 기반**: 무엇이 잘못될 수 있는지에 집중
- **효율적인 커버리지**: 올바른 레벨에서 한 번 테스트
- **유지보수성**: 장기 테스트 유지보수 고려
- **빠른 피드백**: 빠른 테스트를 먼저 실행