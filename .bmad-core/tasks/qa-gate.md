<!-- Powered by BMAD™ Core -->

# qa-gate

리뷰 결과를 바탕으로 story에 대한 품질 gate 결정 파일 생성 또는 업데이트.

## 목적

명확한 통과/실패 결정과 실행 가능한 피드백을 제공하는 독립형 품질 gate 파일을 생성합니다. 이 gate는 팀이 품질 상태를 이해할 수 있도록 하는 자문 체크포인트 역할을 합니다.

## 전제조건

- Story가 검토됨 (수동으로 또는 review-story task를 통해)
- 리뷰 발견사항 사용 가능
- Story 요구사항 및 구현에 대한 이해

## Gate 파일 위치

**항상** `bmad-core/core-config.yaml`에서 `qa.qaLocation/gates` 확인

Slug 규칙:

- 소문자로 변환
- 공백을 하이픈으로 바꾸기
- 구두점 제거
- 예: "User Auth - Login!"은 "user-auth-login"이 됨

## 최소 필수 스키마

```yaml
schema: 1
story: '{epic}.{story}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: 'gate 결정에 대한 1-2문장 설명'
reviewer: 'Quinn'
updated: '{ISO-8601 timestamp}'
top_issues: [] # 문제가 없으면 빈 배열
waiver: { active: false } # WAIVED인 경우에만 active: true 설정
```

## 문제가 있는 스키마

```yaml
schema: 1
story: '1.3'
gate: CONCERNS
status_reason: 'Auth endpoint에서 rate limiting 누락으로 보안 위험 있음.'
reviewer: 'Quinn'
updated: '2025-01-12T10:15:00Z'
top_issues:
  - id: 'SEC-001'
    severity: high # 오직: low|medium|high
    finding: '로그인 endpoint에 rate limiting 없음'
    suggested_action: '프로덕션 전에 rate limiting 미들웨어 추가'
  - id: 'TEST-001'
    severity: medium
    finding: 'Auth flow에 대한 통합 테스트 없음'
    suggested_action: '통합 테스트 커버리지 추가'
waiver: { active: false }
```

## Waived인 경우의 스키마

```yaml
schema: 1
story: '1.3'
gate: WAIVED
status_reason: 'MVP 릴리스를 위해 알려진 문제들을 승인함.'
reviewer: 'Quinn'
updated: '2025-01-12T10:15:00Z'
top_issues:
  - id: 'PERF-001'
    severity: low
    finding: '1000개 이상의 항목으로 대시보드가 느리게 로드됨'
    suggested_action: '다음 스프린트에서 페이지네이션 구현'
waiver:
  active: true
  reason: 'MVP 릴리스 - 성능 최적화 연기'
  approved_by: 'Product Owner'
```

## Gate 결정 기준

### PASS

- 모든 수락 기준 충족
- 높은 심각도 문제 없음
- 테스트 커버리지가 프로젝트 표준 충족

### CONCERNS

- 차단하지 않는 문제 존재
- 추적하고 일정을 잡아야 함
- 인식을 가지고 진행 가능

### FAIL

- 수락 기준 충족되지 않음
- 높은 심각도 문제 존재
- InProgress로 돌아가는 것을 권장

### WAIVED

- 문제가 명시적으로 승인됨
- 승인과 이유 필요
- 알려진 문제에도 불구하고 진행

## 심각도 척도

**고정 값 - 변형 없음:**

- `low`: 사소한 문제, 외관상 문제
- `medium`: 곧 수정해야 하지만 차단하지 않음
- `high`: 중요한 문제, 릴리스를 차단해야 함

## 문제 ID 접두사

- `SEC-`: 보안 문제
- `PERF-`: 성능 문제
- `REL-`: 신뢰성 문제
- `TEST-`: 테스트 격차
- `MNT-`: 유지보수성 우려사항
- `ARCH-`: 아키텍처 문제
- `DOC-`: 문서 격차
- `REQ-`: 요구사항 문제

## 출력 요구사항

1. **항상** `bmad-core/core-config.yaml`의 `qa.qaLocation/gates`에 gate 파일 생성
2. **항상** story의 QA Results 섹션에 이 정확한 형식 추가:

   ```text
   Gate: {STATUS} → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
   ```

3. status_reason을 최대 1-2문장으로 유지
4. 심각도 값을 정확히 사용: `low`, `medium`, 또는 `high`

## 예시 Story 업데이트

Gate 파일 생성 후 story의 QA Results 섹션에 추가:

```markdown
## QA Results

### 리뷰 날짜: 2025-01-12

### 리뷰자: Quinn (Test Architect)

[... 기존 리뷰 내용 ...]

### Gate 상태

Gate: CONCERNS → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
```

## 핵심 원칙

- 최소화되고 예측 가능하게 유지
- 고정된 심각도 척도 (low/medium/high)
- 항상 표준 경로에 쓰기
- 항상 gate 참조로 story 업데이트
- 명확하고 실행 가능한 발견사항