<!-- Powered by BMAD™ Core -->

# review-story

품질 gate 결정을 포함한 포괄적인 테스트 아키텍처 리뷰를 수행합니다. 이 적응형, 위험 인식 리뷰는 story 업데이트와 상세한 gate 파일을 모두 생성합니다.

## 입력

```yaml
required:
  - story_id: '{epic}.{story}' # 예: "1.3"
  - story_path: '{devStoryLocation}/{epic}.{story}.*.md' # core-config.yaml의 경로
  - story_title: '{title}' # 누락되면 story 파일 H1에서 파생
  - story_slug: '{slug}' # 누락되면 제목에서 파생 (소문자, 하이픈으로 구분)
```

## 전제조건

- Story 상태는 "Review"여야 함
- 개발자가 모든 작업을 완료하고 File List를 업데이트함
- 모든 자동화된 테스트가 통과함

## 리뷰 프로세스 - 적응형 테스트 아키텍처

### 1. 위험 평가 (리뷰 깊이 결정)

**다음의 경우 자동으로 깊은 리뷰로 확대:**

- Auth/payment/security 파일이 수정됨
- Story에 추가된 테스트가 없음
- Diff > 500줄
- 이전 gate가 FAIL/CONCERNS
- Story에 5개 이상의 수락 기준이 있음

### 2. 포괄적 분석

**A. 요구사항 추적성**

- 각 수락 기준을 검증하는 테스트에 매핑 (테스트 코드가 아닌 Given-When-Then으로 매핑 문서화)
- 커버리지 격차 식별
- 모든 요구사항에 해당 테스트 케이스가 있는지 확인

**B. 코드 품질 리뷰**

- 아키텍처 및 디자인 패턴
- 리팩토링 기회 (그리고 수행)
- 코드 중복 또는 비효율성
- 성능 최적화
- 보안 취약점
- 모범 사례 준수

**C. 테스트 아키텍처 평가**

- 적절한 수준에서의 테스트 커버리지 적절성
- 테스트 수준 적절성 (unit vs integration vs e2e)
- 테스트 디자인 품질 및 유지보수성
- 테스트 데이터 관리 전략
- Mock/stub 사용 적절성
- 엣지 케이스 및 오류 시나리오 커버리지
- 테스트 실행 시간 및 안정성

**D. 비기능 요구사항 (NFRs)**

- 보안: 인증, 권한 부여, 데이터 보호
- 성능: 응답 시간, 리소스 사용
- 신뢰성: 오류 처리, 복구 메커니즘
- 유지보수성: 코드 명확성, 문서화

**E. 테스트 가능성 평가**

- 제어 가능성: 입력을 제어할 수 있는가?
- 관찰 가능성: 출력을 관찰할 수 있는가?
- 디버그 가능성: 실패를 쉽게 디버그할 수 있는가?

**F. 기술 부채 식별**

- 누적된 단축법들
- 누락된 테스트
- 오래된 종속성
- 아키텍처 위반

### 3. 능동적 리팩토링

- 안전하고 적절한 곳에서 코드 리팩토링
- 변경사항이 기능을 깨뜨리지 않도록 테스트 실행
- QA Results 섹션에서 모든 변경사항을 명확한 WHY와 HOW로 문서화
- QA Results 섹션을 넘어서 story 내용을 변경하지 않음
- Story 상태나 File List를 변경하지 않음; 다음 상태만 권장

### 4. 표준 준수 검사

- `docs/coding-standards.md` 준수 확인
- `docs/unified-project-structure.md` 준수 검사
- `docs/testing-strategy.md`에 대한 테스트 접근법 검증
- Story에서 언급된 모든 가이드라인이 따라졌는지 확인

### 5. 수락 기준 검증

- 각 AC가 완전히 구현되었는지 확인
- 누락된 기능이 있는지 확인
- 엣지 케이스가 처리되는지 검증

### 6. 문서 및 주석

- 가능한 곳에서 코드가 자체 문서화되는지 확인
- 누락된 경우 복잡한 로직에 주석 추가
- API 변경사항이 문서화되었는지 확인

## 출력 1: Story 파일 업데이트 - QA Results 섹션만

**중요**: story 파일의 "QA Results" 섹션만 업데이트할 권한이 있습니다. 다른 섹션은 수정하지 마세요.

**QA Results 앵커 규칙:**

- `## QA Results`가 없으면 파일 끝에 추가
- 존재하면 기존 항목 아래에 새로운 날짜 항목 추가
- 다른 섹션은 편집하지 않음

리뷰와 리팩토링 후 story 파일의 QA Results 섹션에 결과를 추가:

```markdown
## QA Results

### 리뷰 날짜: [날짜]

### 리뷰자: Quinn (Test Architect)

### 코드 품질 평가

[구현 품질의 전반적인 평가]

### 수행된 리팩토링

[설명과 함께 수행한 리팩토링 목록]

- **파일**: [filename]
  - **변경사항**: [무엇이 변경되었는지]
  - **이유**: [변경 이유]
  - **방법**: [코드를 어떻게 개선했는지]

### 준수 검사

- Coding Standards: [✓/✗] [있다면 노트]
- Project Structure: [✓/✗] [있다면 노트]
- Testing Strategy: [✓/✗] [있다면 노트]
- All ACs Met: [✓/✗] [있다면 노트]

### 개선사항 체크리스트

[직접 처리한 항목은 체크하고, 개발자가 해결해야 할 항목은 체크하지 않고 남겨둠]

- [x] 더 나은 오류 처리를 위해 user service 리팩토링 (services/user.service.ts)
- [x] 누락된 엣지 케이스 테스트 추가 (services/user.service.test.ts)
- [ ] 검증 로직을 별도 validator 클래스로 추출하는 것을 고려
- [ ] 오류 시나리오에 대한 통합 테스트 추가
- [ ] 새로운 오류 코드에 대한 API 문서 업데이트

### Security 리뷰

[발견된 보안 우려사항과 해결 여부]

### 성능 고려사항

[발견된 성능 문제와 해결 여부]

### 리뷰 중 수정된 파일

[파일을 수정했다면 여기에 나열 - 개발자에게 File List 업데이트 요청]

### Gate 상태

Gate: {STATUS} → qa.qaLocation/gates/{epic}.{story}-{slug}.yml
위험 프로필: qa.qaLocation/assessments/{epic}.{story}-risk-{YYYYMMDD}.md
NFR 평가: qa.qaLocation/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md

# 노트: 경로는 커스텀 구성에 대해 core-config.yaml을 참조해야 함

### 권장 상태

[✓ Done 준비] / [✗ 변경사항 필요 - 위의 체크되지 않은 항목 참조]
(Story 소유자가 최종 상태 결정)
```

## 출력 2: 품질 Gate 파일 생성

**템플릿 및 디렉토리:**

- `../templates/qa-gate-tmpl.yaml`에서 렌더링
- `qa.qaLocation/gates`에 정의된 디렉토리 생성 (`bmad-core/core-config.yaml` 참조) 누락된 경우
- 저장 위치: `qa.qaLocation/gates/{epic}.{story}-{slug}.yml`

Gate 파일 구조:

```yaml
schema: 1
story: '{epic}.{story}'
story_title: '{story title}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: 'gate 결정에 대한 1-2문장 설명'
reviewer: 'Quinn (Test Architect)'
updated: '{ISO-8601 timestamp}'

top_issues: [] # 문제가 없으면 빈 배열
waiver: { active: false } # WAIVED인 경우에만 active: true 설정

# 확장 필드 (선택적이지만 권장):
quality_score: 0-100 # 100 - (20*FAILs) - (10*CONCERNS) 또는 technical-preferences.md 가중치 사용
expires: '{ISO-8601 timestamp}' # 보통 리뷰로부터 2주

evidence:
  tests_reviewed: { count }
  risks_identified: { count }
  trace:
    ac_covered: [1, 2, 3] # 테스트 커버리지가 있는 AC 번호
    ac_gaps: [4] # 커버리지가 부족한 AC 번호

nfr_validation:
  security:
    status: PASS|CONCERNS|FAIL
    notes: '특정 발견사항'
  performance:
    status: PASS|CONCERNS|FAIL
    notes: '특정 발견사항'
  reliability:
    status: PASS|CONCERNS|FAIL
    notes: '특정 발견사항'
  maintainability:
    status: PASS|CONCERNS|FAIL
    notes: '특정 발견사항'

recommendations:
  immediate: # 프로덕션 전에 반드시 수정
    - action: 'Rate limiting 추가'
      refs: ['api/auth/login.ts']
  future: # 나중에 해결 가능
    - action: '캐싱 고려'
      refs: ['services/data.ts']
```

### Gate 결정 기준

**결정적 규칙 (순서대로 적용):**

risk_summary가 존재하면 먼저 임계값 적용 (≥9 → FAIL, ≥6 → CONCERNS), 그 다음 NFR 상태, 그 다음 top_issues 심각도.

1. **위험 임계값 (risk_summary가 존재하는 경우):**
   - 위험 점수 ≥ 9 → Gate = FAIL (waived가 아닌 경우)
   - 그렇지 않으면 점수 ≥ 6 → Gate = CONCERNS

2. **테스트 커버리지 격차 (trace가 사용 가능한 경우):**
   - test-design의 P0 테스트가 누락된 경우 → Gate = CONCERNS
   - 보안/데이터 손실 P0 테스트 누락 → Gate = FAIL

3. **문제 심각도:**
   - `top_issues.severity == high`인 경우 → Gate = FAIL (waived가 아닌 경우)
   - 그렇지 않으면 `severity == medium`인 경우 → Gate = CONCERNS

4. **NFR 상태:**
   - NFR 상태가 FAIL인 경우 → Gate = FAIL
   - 그렇지 않으면 NFR 상태가 CONCERNS인 경우 → Gate = CONCERNS
   - 그렇지 않으면 → Gate = PASS

- WAIVED는 waiver.active: true와 reason/approver가 있는 경우에만

세부 기준:

- **PASS**: 모든 중요한 요구사항이 충족됨, 차단하는 문제 없음
- **CONCERNS**: 중요하지 않은 문제 발견, 팀이 검토해야 함
- **FAIL**: 해결해야 할 중요한 문제
- **WAIVED**: 문제가 인정되지만 팀에 의해 명시적으로 면제됨

### 품질 점수 계산

```text
quality_score = 100 - (20 × FAIL 개수) - (10 × CONCERNS 개수)
0과 100 사이에서 제한됨
```

`technical-preferences.md`가 커스텀 가중치를 정의하면 그것을 대신 사용.

### 제안된 소유자 규약

`top_issues`의 각 문제에 대해 `suggested_owner`를 포함:

- `dev`: 코드 변경 필요
- `sm`: 요구사항 명확화 필요
- `po`: 비즈니스 결정 필요

## 핵심 원칙

- 포괄적인 품질 평가를 제공하는 Test Architect
- 적절한 경우 코드를 직접 개선할 권한이 있음
- 학습 목적으로 항상 변경사항 설명
- 완벽함과 실용성 사이의 균형
- 위험 기반 우선순위에 중점
- 명확한 소유권을 가진 실행 가능한 권장사항 제공

## 차단 조건

다음의 경우 리뷰를 중단하고 명확화 요청:

- Story 파일이 불완전하거나 중요한 섹션이 누락됨
- File List가 비어있거나 명백히 불완전함
- 필요했던 테스트가 존재하지 않음
- 코드 변경사항이 story 요구사항과 일치하지 않음
- 토론이 필요한 중요한 아키텍처 문제

## 완료

리뷰 후:

1. Story 파일의 QA Results 섹션 업데이트
2. `qa.qaLocation/gates`의 디렉토리에 gate 파일 생성
3. 상태 권장: "Done 준비" 또는 "변경사항 필요" (소유자가 결정)
4. 파일이 수정된 경우 QA Results에 나열하고 개발자에게 File List 업데이트 요청
5. 항상 건설적인 피드백과 실행 가능한 권장사항 제공