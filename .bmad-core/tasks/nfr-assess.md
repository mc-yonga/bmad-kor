<!-- Powered by BMAD™ Core -->

# nfr-assess

핵심 4가지에 중점을 둔 신속한 NFR 유효성 검사: 보안, 성능, 신뢰성, 유지보수성.

## 입력

```yaml
required:
  - story_id: '{epic}.{story}' # 예: "1.3"
  - story_path: `bmad-core/core-config.yaml`의 `devStoryLocation`

optional:
  - architecture_refs: `bmad-core/core-config.yaml`의 `architecture.architectureFile`
  - technical_preferences: `bmad-core/core-config.yaml`의 `technicalPreferences`
  - acceptance_criteria: Story 파일에서
```

## 목적

Story에 대한 비기능 요구사항 평가하고 다음을 생성:

1. Gate 파일의 `nfr_validation` 섹션을 위한 YAML 블록
2. `qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`에 저장되는 간단한 markdown 평가

## 프로세스

### 0. 누락된 입력에 대한 안전장치

story_path나 story 파일을 찾을 수 없는 경우:

- 여전히 "소스 story 없음" 노트와 함께 평가 파일 생성
- 선택된 모든 NFR을 CONCERNS로 설정하고 노트: "대상 알 수 없음 / 증거 누락"
- 가치를 제공하기 위해 평가 계속

### 1. 범위 도출

**대화형 모드:** 어떤 NFR을 평가할지 묻기
**비대화형 모드:** 기본적으로 핵심 4가지 (보안, 성능, 신뢰성, 유지보수성)

```text
어떤 NFR을 평가해야 할까요? (숫자 입력 또는 기본값으로 Enter)
[1] Security (기본값)
[2] Performance (기본값)
[3] Reliability (기본값)
[4] Maintainability (기본값)
[5] Usability
[6] Compatibility
[7] Portability
[8] Functional Suitability

> [1-4는 Enter]
```

### 2. 임계값 확인

다음에서 NFR 요구사항 찾기:

- Story 수락 기준
- `docs/architecture/*.md` 파일들
- `docs/technical-preferences.md`

**대화형 모드:** 누락된 임계값 묻기
**비대화형 모드:** "대상 알 수 없음"으로 CONCERNS 표시

```text
성능 요구사항을 찾을 수 없습니다. 목표 응답 시간은?
> API 호출 200ms

보안 요구사항을 찾을 수 없습니다. 필요한 인증 방법은?
> refresh token을 사용하는 JWT
```

**알 수 없는 대상 정책:** 대상이 누락되고 제공되지 않은 경우, "대상 알 수 없음" 노트와 함께 상태를 CONCERNS로 표시

### 3. 신속 평가

선택된 각 NFR에 대해 확인:

- 구현되었다는 증거가 있는가?
- 유효성을 검사할 수 있는가?
- 명백한 간격이 있는가?

### 4. 출력 생성

## 출력 1: Gate YAML 블록

실제로 평가된 NFR에 대해서만 생성 (플레이스홀더 없음):

```yaml
# Gate YAML (복사/붙여넣기):
nfr_validation:
  _assessed: [security, performance, reliability, maintainability]
  security:
    status: CONCERNS
    notes: 'Auth endpoint에 rate limiting 없음'
  performance:
    status: PASS
    notes: '200ms 미만 응답 시간 확인됨'
  reliability:
    status: PASS
    notes: '오류 처리 및 재시도 구현됨'
  maintainability:
    status: CONCERNS
    notes: '테스트 커버리지 65%, 목표는 80%'
```

## 결정적 상태 규칙

- **FAIL**: 선택된 NFR이 중요한 간격을 가지거나 대상이 명확히 충족되지 않음
- **CONCERNS**: FAIL 없음, 하지만 NFR이 알 수 없음/부분적/증거 누락
- **PASS**: 선택된 모든 NFR이 증거와 함께 대상을 충족

## 품질 점수 계산

```
quality_score = 100
- 각 FAIL 속성마다 20
- 각 CONCERNS 속성마다 10
최소값 0, 최대값 100
```

`technical-preferences.md`가 커스텀 가중치를 정의하면 그것을 대신 사용.

## 출력 2: 간단한 평가 보고서

**항상 저장위치:** `qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`

```markdown
# NFR 평가: {epic}.{story}

날짜: {date}
검토자: Quinn

<!-- 노트: 소스 story 없음 (해당하는 경우) -->

## 요약

- Security: CONCERNS - Rate limiting 누락
- Performance: PASS - <200ms 요구사항 충족
- Reliability: PASS - 적절한 오류 처리
- Maintainability: CONCERNS - 테스트 커버리지가 목표 미달

## 중요한 문제

1. **Rate limiting 없음** (Security)
   - 위험: 무차별 대입 공격 가능
   - 수정: Auth endpoint에 rate limiting 미들웨어 추가

2. **테스트 커버리지 65%** (Maintainability)
   - 위험: 테스트되지 않은 코드 경로
   - 수정: 커버되지 않은 브랜치에 대한 테스트 추가

## 빠른 개선

- Rate limiting 추가: ~2시간
- 테스트 커버리지 증가: ~4시간
- 성능 모니터링 추가: ~1시간
```

## 출력 3: Story 업데이트 라인

**review task가 인용할 수 있도록 이 라인으로 끝내기:**

```
NFR 평가: qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md
```

## 출력 4: Gate 통합 라인

**항상 마지막에 출력:**

```
Gate NFR 블록 준비 → qa.qaLocation/gates/{epic}.{story}-{slug}.yml의 nfr_validation 아래에 붙여넣기
```

## 평가 기준

### Security

**PASS인 경우:**

- 인증 구현됨
- 권한 부여 적용됨
- 입력 유효성 검사 있음
- 하드코딩된 비밀 없음

**CONCERNS인 경우:**

- Rate limiting 누락
- 약한 암호화
- 불완전한 권한 부여

**FAIL인 경우:**

- 인증 없음
- 하드코딩된 자격 증명
- SQL 주입 취약점

### Performance

**PASS인 경우:**

- 응답 시간 목표 충족
- 명백한 병목 없음
- 합리적인 리소스 사용

**CONCERNS인 경우:**

- 한계에 가까움
- 인덱스 누락
- 캐싱 전략 없음

**FAIL인 경우:**

- 응답 시간 한계 초과
- 메모리 누수
- 최적화되지 않은 쿼리

### Reliability

**PASS인 경우:**

- 오류 처리 있음
- 우아한 성능 저하
- 필요한 곳에 재시도 로직

**CONCERNS인 경우:**

- 일부 오류 케이스 처리되지 않음
- Circuit breakers 없음
- Health checks 누락

**FAIL인 경우:**

- 오류 처리 없음
- 오류 시 충돌
- 복구 메커니즘 없음

### Maintainability

**PASS인 경우:**

- 테스트 커버리지가 목표 충족
- 코드 잘 구조화됨
- 문서 있음

**CONCERNS인 경우:**

- 테스트 커버리지가 목표 미달
- 일부 코드 중복
- 문서 누락

**FAIL인 경우:**

- 테스트 없음
- 높은 결합도 코드
- 문서 없음

## 빠른 참조

### 확인할 것

```yaml
security:
  - 인증 메커니즘
  - 권한 부여 검사
  - 입력 유효성 검사
  - 비밀 관리
  - Rate limiting

performance:
  - 응답 시간
  - 데이터베이스 쿼리
  - 캐싱 사용
  - 리소스 소비

reliability:
  - 오류 처리
  - 재시도 로직
  - Circuit breakers
  - Health checks
  - 로깅

maintainability:
  - 테스트 커버리지
  - 코드 구조
  - 문서
  - 종속성
```

## 핵심 원칙

- 기본적으로 핵심 4가지 NFR에 중점
- 깊은 분석이 아닌 빠른 평가
- Gate 준비 출력 형식
- 간단하고 실행 가능한 발견사항
- 적용되지 않는 것은 건너뛰기
- 일관성을 위한 결정적 상태 규칙
- 알 수 없는 대상 → CONCERNS, 추측 아님

---

## 부록: ISO 25010 참조

<details>
<summary>전체 ISO 25010 품질 모델 (클릭하여 확장)</summary>

### 8가지 품질 특성 전체

1. **Functional Suitability**: 완전성, 정확성, 적절성
2. **Performance Efficiency**: 시간 동작, 리소스 사용, 용량
3. **Compatibility**: 공존, 상호 운용성
4. **Usability**: 학습 가능성, 운용성, 접근성
5. **Reliability**: 성숙도, 가용성, 내결함성
6. **Security**: 기밀성, 무결성, 진정성
7. **Maintainability**: 모듈성, 재사용성, 테스트 가능성
8. **Portability**: 적응성, 설치 가능성

핵심 4가지를 넘어서 평가할 때 이것들을 사용하세요.

</details>

<details>
<summary>예시: 깊은 성능 분석 (클릭하여 확장)</summary>

```yaml
performance_deep_dive:
  response_times:
    p50: 45ms
    p95: 180ms
    p99: 350ms
  database:
    slow_queries: 2
    missing_indexes: ['users.email', 'orders.user_id']
  caching:
    hit_rate: 0%
    recommendation: '세션 데이터를 위한 Redis 추가'
  load_test:
    max_rps: 150
    breaking_point: 200 rps
```

</details>