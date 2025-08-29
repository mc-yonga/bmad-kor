<!-- Powered by BMAD™ Core -->

# risk-profile

확률 × 영향 분석을 사용하여 스토리 구현에 대한 포괄적인 risk 평가 매트릭스를 생성합니다.

## Inputs

```yaml
required:
  - story_id: '{epic}.{story}' # 예: "1.3"
  - story_path: 'docs/stories/{epic}.{story}.*.md'
  - story_title: '{title}' # 누락된 경우, 스토리 파일 H1에서 추출
  - story_slug: '{slug}' # 누락된 경우, 제목에서 추출 (소문자, 하이픈 구분)
```

## Purpose

스토리 구현의 risk를 식별, 평가 및 우선순위를 지정합니다. Risk 수준에 따른 risk 완화 전략과 테스트 집중 영역을 제공합니다.

## Risk Assessment Framework

### Risk Categories

**카테고리 접두사:**

- `TECH`: Technical Risks
- `SEC`: Security Risks
- `PERF`: Performance Risks
- `DATA`: Data Risks
- `BUS`: Business Risks
- `OPS`: Operational Risks

1. **Technical Risks (TECH)**
   - Architecture 복잡성
   - 통합 문제
   - Technical debt
   - 확장성 우려사항
   - 시스템 의존성

2. **Security Risks (SEC)**
   - 인증/권한 부여 결함
   - 데이터 노출 취약점
   - 인젝션 공격
   - 세션 관리 문제
   - 암호화 취약점

3. **Performance Risks (PERF)**
   - 응답 시간 저하
   - 처리량 병목현상
   - 리소스 고갈
   - 데이터베이스 쿼리 최적화
   - 캐싱 실패

4. **Data Risks (DATA)**
   - 데이터 손실 가능성
   - 데이터 손상
   - 개인정보 침해
   - 규정 준수 문제
   - 백업/복구 격차

5. **Business Risks (BUS)**
   - 기능이 사용자 요구사항을 충족하지 못함
   - 매출 영향
   - 평판 손상
   - 규제 미준수
   - 시장 출시 타이밍

6. **Operational Risks (OPS)**
   - 배포 실패
   - 모니터링 격차
   - 사고 대응 준비상태
   - 문서화 부족
   - 지식 전수 문제

## Risk Analysis Process

### 1. Risk 식별

각 카테고리에 대해 특정 risk를 식별합니다:

```yaml
risk:
  id: 'SEC-001' # 접두사 사용: SEC, PERF, DATA, BUS, OPS, TECH
  category: security
  title: '사용자 폼의 입력 검증 부족'
  description: '폼 입력이 적절히 정리되지 않으면 XSS 공격으로 이어질 수 있음'
  affected_components:
    - 'UserRegistrationForm'
    - 'ProfileUpdateForm'
  detection_method: '코드 리뷰에서 검증 누락 발견'
```

### 2. Risk Assessment

확률 × 영향을 사용하여 각 risk를 평가합니다:

**확률 수준:**

- `High (3)`: 발생 가능성이 높음 (>70% 확률)
- `Medium (2)`: 발생 가능성이 있음 (30-70% 확률)
- `Low (1)`: 발생 가능성이 낮음 (<30% 확률)

**영향 수준:**

- `High (3)`: 심각한 결과 (데이터 침해, 시스템 다운, 주요 재정 손실)
- `Medium (2)`: 보통 수준의 결과 (성능 저하, 경미한 데이터 문제)
- `Low (1)`: 경미한 결과 (표면적 문제, 약간의 불편함)

### Risk Score = 확률 × 영향

- 9: Critical Risk (빨간색)
- 6: High Risk (주황색)
- 4: Medium Risk (노란색)
- 2-3: Low Risk (초록색)
- 1: Minimal Risk (파란색)

### 3. Risk 우선순위 지정

Risk 매트릭스 생성:

```markdown
## Risk Matrix

| Risk ID  | Description             | Probability | Impact     | Score | Priority |
| -------- | ----------------------- | ----------- | ---------- | ----- | -------- |
| SEC-001  | XSS vulnerability       | High (3)    | High (3)   | 9     | Critical |
| PERF-001 | Slow query on dashboard | Medium (2)  | Medium (2) | 4     | Medium   |
| DATA-001 | Backup failure          | Low (1)     | High (3)   | 3     | Low      |
```

### 4. Risk 완화 전략

식별된 각 risk에 대한 완화 방안을 제공합니다:

```yaml
mitigation:
  risk_id: 'SEC-001'
  strategy: 'preventive' # preventive|detective|corrective
  actions:
    - '입력 검증 라이브러리 구현 (예: validator.js)'
    - 'XSS 실행 방지를 위한 CSP 헤더 추가'
    - '저장 전 모든 사용자 입력 정리'
    - '템플릿의 모든 출력 이스케이프 처리'
  testing_requirements:
    - 'OWASP ZAP를 이용한 보안 테스트'
    - '폼의 수동 침투 테스트'
    - '검증 함수의 단위 테스트'
  residual_risk: 'Low - 일부 제로데이 취약점이 남아있을 수 있음'
  owner: 'dev'
  timeline: '배포 전'
```

## Outputs

### Output 1: Gate YAML Block

게이트 파일의 `risk_summary` 아래에 붙여넣을 내용을 생성합니다:

**출력 규칙:**

- 평가된 risk만 포함, 플레이스홀더 생성 금지
- 출력 시 최고 점수와 모든 표 형태 목록은 점수별로 정렬 (내림차순)
- risk가 없는 경우: 모든 총계는 0, 최고 점수는 생략, 권장사항 배열은 비어있게 유지

```yaml
# risk_summary (게이트 파일에 붙여넣기):
risk_summary:
  totals:
    critical: X # score 9
    high: Y # score 6
    medium: Z # score 4
    low: W # score 2-3
  highest:
    id: SEC-001
    score: 9
    title: 'XSS on profile form'
  recommendations:
    must_fix:
      - 'Add input sanitization & CSP'
    monitor:
      - 'Add security alerts for auth endpoints'
```

### Output 2: Markdown Report

**저장 위치:** `qa.qaLocation/assessments/{epic}.{story}-risk-{YYYYMMDD}.md`

```markdown
# Risk Profile: Story {epic}.{story}

Date: {date}
Reviewer: Quinn (Test Architect)

## Executive Summary

- 식별된 총 Risk 수: X
- Critical Risks: Y
- High Risks: Z
- Risk Score: XX/100 (계산됨)

## 즉시 주의가 필요한 Critical Risks

### 1. [ID]: Risk Title

**Score: 9 (Critical)**
**Probability**: High - 상세한 근거
**Impact**: High - 잠재적 결과
**Mitigation**:

- 즉시 조치 필요
- 구체적인 조치 단계
  **Testing Focus**: 필요한 구체적인 테스트 시나리오

## Risk 분포

### 카테고리별

- Security: X risks (Y critical)
- Performance: X risks (Y critical)
- Data: X risks (Y critical)
- Business: X risks (Y critical)
- Operational: X risks (Y critical)

### 컴포넌트별

- Frontend: X risks
- Backend: X risks
- Database: X risks
- Infrastructure: X risks

## 상세 Risk Register

[점수와 완화 방안이 포함된 모든 risk의 전체 표]

## Risk 기반 테스트 전략

### Priority 1: Critical Risk Tests

- Critical risk를 위한 테스트 시나리오
- 필요한 테스트 유형 (security, load, chaos)
- 테스트 데이터 요구사항

### Priority 2: High Risk Tests

- Integration 테스트 시나리오
- Edge case 커버리지

### Priority 3: Medium/Low Risk Tests

- 표준 기능 테스트
- Regression 테스트 스위트

## Risk 수용 기준

### 프로덕션 전 필수 수정

- 모든 critical risks (score 9)
- 보안/데이터에 영향을 주는 high risks

### 완화 조치와 함께 배포 가능

- 보완 통제가 있는 medium risks
- 모니터링이 준비된 low risks

### 수용된 Risks

- 팀이 수용한 모든 risk를 문서화
- 적절한 권한자의 승인 포함

## 모니터링 요구사항

배포 후 모니터링 대상:

- PERF risks에 대한 성능 메트릭
- SEC risks에 대한 보안 알림
- 운영 risks에 대한 오류율
- Business risks에 대한 비즈니스 KPI

## Risk Review Triggers

다음의 경우 risk profile을 검토하고 업데이트:

- Architecture가 크게 변경될 때
- 새로운 통합이 추가될 때
- 보안 취약점이 발견될 때
- 성능 문제가 보고될 때
- 규제 요구사항이 변경될 때
```

## Risk Scoring Algorithm

전체 스토리 risk 점수 계산:

```text
Base Score = 100
각 risk에 대해:
  - Critical (9): 20점 차감
  - High (6): 10점 차감
  - Medium (4): 5점 차감
  - Low (2-3): 2점 차감

최소 점수 = 0 (매우 위험함)
최대 점수 = 100 (최소 위험)
```

## Risk 기반 권장사항

Risk profile을 기반으로 다음을 권장합니다:

1. **테스트 우선순위**
   - 먼저 실행할 테스트
   - 필요한 추가 테스트 유형
   - 테스트 환경 요구사항

2. **개발 집중 영역**
   - 코드 리뷰 중점 영역
   - 필요한 추가 검증
   - 구현할 보안 통제

3. **배포 전략**
   - 고위험 변경사항에 대한 단계별 출시
   - 위험한 기능에 대한 Feature flags
   - 롤백 절차

4. **모니터링 설정**
   - 추적할 메트릭
   - 구성할 알림
   - 대시보드 요구사항

## Quality Gates와의 통합

**결정론적 게이트 매핑:**

- 점수 ≥ 9인 risk → Gate = FAIL (면제되지 않는 한)
- 그렇지 않으면 점수 ≥ 6 → Gate = CONCERNS
- 그렇지 않으면 → Gate = PASS
- 완화되지 않은 risks → 게이트에 문서화

### Output 3: Story Hook Line

**리뷰 작업이 인용할 수 있도록 이 라인을 출력:**

```text
Risk profile: qa.qaLocation/assessments/{epic}.{story}-risk-{YYYYMMDD}.md
```

## 주요 원칙

- Risk를 조기에 체계적으로 식별
- 일관된 확률 × 영향 점수 사용
- 실행 가능한 완화 전략 제공
- Risk를 구체적인 테스트 요구사항과 연결
- 완화 후 잔여 risk 추적
- 스토리가 발전함에 따라 risk profile 업데이트