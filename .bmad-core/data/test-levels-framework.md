<!-- Powered by BMAD™ Core -->

# Test 레벨 프레임워크

다양한 시나리오에서 적절한 test 레벨(unit, integration, E2E)을 결정하기 위한 포괄적 가이드.

## Test 레벨 결정 매트릭스

### Unit Test

**언제 사용하는가:**

- 순수 함수와 비즈니스 로직 테스트
- 알고리즘 정확성
- 입력 검증 및 데이터 변환
- 격리된 구성요소에서의 오류 처리
- 복잡한 계산이나 상태 기계

**특징:**

- 빠른 실행 (즉각적인 피드백)
- 외부 의존성 없음 (DB, API, 파일 시스템)
- 높은 유지보수성과 안정성
- 장애 디버깅 용이

**예시 시나리오:**

```yaml
unit_test:
  component: 'PriceCalculator'
  scenario: 'Calculate discount with multiple rules'
  justification: 'Complex business logic with multiple branches'
  mock_requirements: 'None - pure function'
```

### Integration Test

**언제 사용하는가:**

- 구성요소 간 상호작용 검증
- 데이터베이스 작업 및 트랜잭션
- API 엔드포인트 계약
- 서비스 간 통신
- 미들웨어 및 인터셉터 동작

**특징:**

- 중간 정도의 실행 시간
- 구성요소 경계를 테스트
- 테스트 데이터베이스나 컨테이너 사용 가능
- 시스템 통합 지점 검증

**예시 시나리오:**

```yaml
integration_test:
  components: ['UserService', 'AuthRepository']
  scenario: 'Create user with role assignment'
  justification: 'Critical data flow between service and persistence'
  test_environment: 'In-memory database'
```

### End-to-End Test

**언제 사용하는가:**

- 중요한 사용자 여정
- 시스템 간 워크플로우
- 시각적 회귀 테스트
- 규정 준수 및 규제 요구사항
- 출시 전 최종 검증

**특징:**

- 느린 실행
- 전체 워크플로우 테스트
- 완전한 환경 설정 필요
- 가장 현실적이지만 가장 취약함

**예시 시나리오:**

```yaml
e2e_test:
  journey: 'Complete checkout process'
  scenario: 'User purchases with saved payment method'
  justification: 'Revenue-critical path requiring full validation'
  environment: 'Staging with test payment gateway'
```

## Test 레벨 선택 규칙

### Unit Test를 선호해야 할 때:

- 로직을 격리할 수 있을 때
- 부작용이 없을 때
- 빠른 피드백이 필요할 때
- 순환 복잡도가 높을 때

### Integration Test를 선호해야 할 때:

- 영속성 계층 테스트
- 서비스 계약 검증
- 미들웨어/인터셉터 테스트
- 구성요소 경계가 중요할 때

### E2E Test를 선호해야 할 때:

- 사용자 대면 중요 경로
- 다중 시스템 상호작용
- 규제 준수 시나리오
- 시각적 회귀가 중요할 때

## 피해야 할 안티패턴

- 비즈니스 로직 검증을 위한 E2E 테스트
- 프레임워크 동작의 unit 테스트
- 서드파티 라이브러리의 integration 테스트
- 레벨 간 중복 커버리지

## 중복 커버리지 방지

**테스트 추가 전 확인사항:**

1. 이미 하위 레벨에서 테스트되고 있는가?
2. integration 대신 unit test로 커버할 수 있는가?
3. E2E 대신 integration test로 커버할 수 있는가?

**커버리지 중복이 허용되는 경우:**

- 다른 측면을 테스트할 때 (unit: 로직, integration: 상호작용, e2e: 사용자 경험)
- 심층 방어가 필요한 중요 경로
- 이전에 고장났던 기능에 대한 회귀 방지

## Test 명명 규칙

- Unit: `test_{component}_{scenario}`
- Integration: `test_{flow}_{interaction}`
- E2E: `test_{journey}_{outcome}`

## Test ID 형식

`{EPIC}.{STORY}-{LEVEL}-{SEQ}`

예시:

- `1.3-UNIT-001`
- `1.3-INT-002`
- `1.3-E2E-001`