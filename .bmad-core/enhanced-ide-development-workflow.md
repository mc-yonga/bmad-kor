# 향상된 IDE Development Workflow

이것은 BMad Method를 사용하여 development workflow를 효율적으로 관리하는 데 도움을 주는 간단한 단계별 가이드입니다. 이 workflow는 품질을 보장하고 regression을 방지하며 높은 표준을 유지하기 위해 development lifecycle 전반에 걸쳐 Test Architect (QA agent)를 통합합니다. 여기에서 다루지 않는 시나리오에 대해서는 **[<ins>User Guide</ins>](user-guide.md)**를 참조하세요.

## 새 Branch 생성

1. **새 branch 시작**

## Story 생성 (Scrum Master)

1. **새 chat/conversation 시작**
2. **SM agent 로드**
3. **실행**: `*draft` (create-next-story task 실행)
4. **생성된 story 검토** `docs/stories/`에서
5. **상태 업데이트**: "Draft"에서 "Approved"로 변경

## Story 구현 (Developer)

1. **새 chat/conversation 시작**
2. **Dev agent 로드**
3. **실행**: `*develop-story {selected-story}` (execute-checklist task 실행)
4. **생성된 report 검토** `{selected-story}`에서

## Workflow 전반에 걸친 Test Architect 통합

Test Architect (Quinn)는 development lifecycle 전반에 걸쳐 포괄적인 품질 보증을 제공합니다. 적절한 시점에 각 기능을 활용하는 방법은 다음과 같습니다.

**Command 별칭:** 문서에서는 전체 command (`*risk-profile`, `*test-design`, `*nfr-assess`, `*trace-requirements`)에 대해 짧은 형태 (`*risk`, `*design`, `*nfr`, `*trace`)를 사용합니다.

### 빠른 Command 참조

| **단계**                | **Command** | **목적**                             | **출력**                                                      | **우선순위**                |
| ------------------------ | ----------- | --------------------------------------- | --------------------------------------------------------------- | --------------------------- |
| **Story 승인 후** | `*risk`     | 통합 및 regression 위험 식별 | `docs/qa/assessments/{epic}.{story}-risk-{YYYYMMDD}.md`         | 복잡/brownfield에서 높음 |
|                          | `*design`   | 개발을 위한 test 전략 생성            | `docs/qa/assessments/{epic}.{story}-test-design-{YYYYMMDD}.md`  | 새 기능에서 높음       |
| **개발 중**   | `*trace`    | test coverage 검증                    | `docs/qa/assessments/{epic}.{story}-trace-{YYYYMMDD}.md`        | 중간                      |
|                          | `*nfr`      | 품질 속성 검증             | `docs/qa/assessments/{epic}.{story}-nfr-{YYYYMMDD}.md`          | 중요 기능에서 높음  |
| **개발 완료 후**    | `*review`   | 포괄적인 평가                | QA Results in story + `docs/qa/gates/{epic}.{story}-{slug}.yml` | **필수**                |
| **검토 후**          | `*gate`     | 품질 결정 업데이트                 | Updated `docs/qa/gates/{epic}.{story}-{slug}.yml`               | 필요에 따라                   |

### 1단계: Story 생성 후 (개발 시작 전)

**권장사항 - Developer의 성공을 위한 설정:**

```bash
# 1. RISK ASSESSMENT (복잡한 story에 대해 먼저 실행)
@qa *risk {approved-story}
# 식별 항목:
#   - Technical debt 영향
#   - 통합 복잡성
#   - Regression 가능성 (1-9 점수)
#   - 완화 전략
# 중요한 경우: Brownfield, API 변경, 데이터 마이그레이션

# 2. TEST DESIGN (구현을 안내하기 위해 두 번째로 실행)
@qa *design {approved-story}
# 제공 항목:
#   - 수락 기준별 test 시나리오
#   - Test level 권장사항 (unit/integration/E2E)
#   - 위험 기반 우선순위 (P0/P1/P2)
#   - Test 데이터 요구사항
# Dev와 공유: story 코멘트에 포함하거나 티켓에 첨부
```

### 2단계: 개발 중 (구현 중간 체크포인트)

**Developer 셀프 서비스 품질 검사:**

```bash
# 3. REQUIREMENTS TRACING (개발 중간에 coverage 검증)
@qa *trace {story-in-progress}
# 검증 항목:
#   - 모든 수락 기준에 test가 있는지
#   - 누락된 test 시나리오가 없는지
#   - 적절한 test level인지
#   - Given-When-Then 문서 명확성
# 실행 시점: 초기 test 작성 후

# 4. NFR VALIDATION (품질 속성 확인)
@qa *nfr {story-in-progress}
# 평가 항목:
#   - Security: 인증, 권한, 데이터 보호
#   - Performance: 응답 시간, 리소스 사용량
#   - Reliability: 오류 처리, 복구
#   - Maintainability: 코드 품질, 문서화
# 실행 시점: "Ready for Review"로 표시하기 전
```

### 3단계: Story 검토 (품질 게이트 평가)

**필수 - 포괄적인 Test Architecture 검토:**

**전제조건:** 모든 test가 로컬에서 성공; lint 및 type 검사 통과.

```bash
# 5. FULL REVIEW (표준 검토 프로세스)
@qa *review {completed-story}
```

**검토 중 진행되는 작업:**

1. **심층 코드 분석**
   - Architecture pattern 준수
   - 코드 품질 및 유지보수성
   - Security 취약점 스캔
   - Performance 병목 지점 감지

2. **능동적 Refactoring**
   - 안전할 때 코드를 직접 개선
   - 명백한 문제를 즉시 수정
   - 개발자에게 복잡한 refactoring 제안

3. **Test 검증**
   - 모든 level에서의 coverage (unit/integration/E2E)
   - Test 품질 (불안정한 test 없음, 적절한 assertion)
   - Regression test 적절성

4. **게이트 결정**
   - 생성: `docs/qa/gates/{epic}.{story}-{slug}.yml`
   - 추가: story 파일에 QA Results 섹션
   - 상태: PASS/CONCERNS/FAIL/WAIVED

### 4단계: 검토 후 (문제 해결 후)

**수정 후 게이트 상태 업데이트:**

```bash
# 6. GATE UPDATE (최종 결정 문서화)
@qa *gate {reviewed-story}
# 업데이트: 새 상태로 품질 게이트
# 사용 시점: 검토 피드백 대응 후
# 문서화: 수정된 내용, 면제된 내용
```

### 게이트 결정 이해

| **상태**   | **의미**                                  | **필요한 조치**     | **진행 가능?** |
| ------------ | -------------------------------------------- | ----------------------- | ---------------- |
| **PASS**     | 모든 중요 요구사항 충족                | 없음                    | ✅ 예           |
| **CONCERNS** | 중요하지 않은 문제 발견                    | 팀 검토 권장 | ⚠️ 주의하여 진행  |
| **FAIL**     | 중요한 문제 (security, P0 test 누락) | 반드시 수정                | ❌ 아니오            |
| **WAIVED**   | 문제 인정하고 수용             | 이유 문서화      | ✅ 승인과 함께 |

### 위험 기반 Testing 전략

Test Architect는 위험 점수를 사용하여 testing 우선순위를 정합니다:

| **위험 점수** | **계산**                | **Testing 우선순위**      | **게이트 영향**          |
| -------------- | ------------------------------ | ------------------------- | ------------------------ |
| **9**          | 높은 확률 × 높은 영향 | P0 - 철저히 test해야 함 | test하지 않으면 FAIL         |
| **6**          | 중간-높음 조합       | P1 - 잘 test해야 함     | gap이 있으면 CONCERNS         |
| **4**          | 중간 조합            | P1 - test해야 함          | 주목할 만한 gap이 있으면 CONCERNS |
| **2-3**        | 낮음-중간 조합        | P2 - 있으면 좋음         | 검토에서 언급           |
| **1**          | 최소 위험                   | P2 - 최소              | 검토에서 언급           |

### 특수 상황 및 모범 사례

#### 고위험 또는 Brownfield Story

```bash
# 항상 이 순서로 실행:
@qa *risk {story}    # 첫 번째 - 위험 식별
@qa *design {story}  # 두 번째 - 방어 계획
# 개발 중:
@qa *trace {story}   # Regression coverage 검증
@qa *nfr {story}     # Performance 영향 확인
# 마지막:
@qa *review {story}  # 심층 통합 분석
```

#### 복잡한 통합

- 개발 중 `*trace`를 여러 번 실행
- Integration test coverage에 집중
- `*nfr`을 사용하여 시스템 간 performance 검증
- API contract에 특별한 주의를 기울여 검토

#### Performance 중요 기능

- `*nfr`을 일찍 그리고 자주 실행 (검토 시에만 하지 말고)
- 변경 전에 performance 기준선 설정
- 허용 가능한 performance 저하 문서화
- `*design`에서 load testing 요구사항 고려

### 시행되는 Test 품질 표준

Quinn은 모든 test가 이러한 표준을 충족하도록 보장합니다:

- **불안정한 Test 없음**: 적절한 비동기 처리, 명시적 대기
- **Hard Wait 없음**: 동적 전략만 사용 (polling, event)
- **Stateless**: Test가 독립적으로 병렬 실행
- **Self-Cleaning**: Test가 자체 test 데이터 관리
- **적절한 Level**: 로직은 unit, 상호작용은 integration, 여정은 E2E
- **명확한 Assertion**: Test에서 assertion 유지, helper에 묻지 말고

### 문서화 및 감사 추적

모든 Test Architect 활동은 영구 기록을 생성합니다:

- **평가 Report**: `docs/qa/assessments/`에 타임스탬프 분석
- **게이트 파일**: `docs/qa/gates/`에 결정 기록
- **Story 업데이트**: story 파일의 QA Results 섹션
- **추적성**: 요구사항에서 test로의 매핑 유지

## 변경사항 Commit 및 Push

1. **변경사항 commit**
2. **원격으로 push**

## 완전한 Development Cycle Flow

### Test Architect와 함께하는 전체 Workflow

1. **SM**: 다음 story 생성 → 검토 → 승인
2. **QA (선택사항)**: 위험 평가 (`*risk`) → Test 설계 (`*design`)
3. **Dev**: Story 구현 → Test 작성 → 완료
4. **QA (선택사항)**: 개발 중 검사 (`*trace`, `*nfr`)
5. **Dev**: Ready for Review로 표시
6. **QA (필수)**: Story 검토 (`*review`) → 게이트 결정
7. **Dev (필요시)**: 문제 해결
8. **QA (필요시)**: 게이트 업데이트 (`*gate`)
9. **Commit**: 모든 변경사항
10. **Push**: 원격으로
11. **계속**: 모든 기능이 구현될 때까지

### 빠른 결정 가이드

**Test Architect command를 실행해야 할까?**

| **시나리오**             | **개발 전**                  | **개발 중**               | **개발 후**                |
| ------------------------ | ------------------------------- | ---------------------------- | ---------------------------- |
| **간단한 버그 수정**       | 선택사항                        | 선택사항                     | 필수 `*review`           |
| **새로운 기능**          | 권장 `*risk`, `*design`  | 선택사항 `*trace`            | 필수 `*review`           |
| **Brownfield 변경**    | **필수** `*risk`, `*design` | 권장 `*trace`, `*nfr` | 필수 `*review`           |
| **API 수정**     | **필수** `*risk`, `*design` | **필수** `*trace`        | 필수 `*review`           |
| **Performance 중요** | 권장 `*design`           | **필수** `*nfr`          | 필수 `*review`           |
| **데이터 마이그레이션**       | **필수** `*risk`, `*design` | **필수** `*trace`        | 필수 `*review` + `*gate` |

### 성공 지표

Test Architect는 다음을 달성하는 데 도움을 줍니다:

- **Production에서 regression 결함 0개**
- **Test로 100% 요구사항 coverage**
- **Go/no-go 결정을 위한 명확한 품질 게이트**
- **Technical debt에 대한 위험 수용 문서화**
- **팀 전체의 일관된 test 품질**
- **조기 위험 식별을 통한 Shift-left testing**