# /create-brownfield-story Task

When this command is used, execute the following task:

<!-- Powered by BMAD™ Core -->

# Create Brownfield Story Task

## 목적

전통적인 샤드된 PRD/architecture 문서가 존재하지 않을 수 있는 brownfield 프로젝트를 위한 상세하고 구현 준비가 완료된 story를 생성합니다. 이 task는 다양한 문서 형식(document-project 출력, brownfield PRD, epic 또는 사용자 문서)과 Dev agent를 위한 실행 가능한 story 사이의 격차를 해소합니다.

## 이 Task를 사용하는 경우

**다음 경우에 이 task 사용:**

- 비표준 문서화를 가진 brownfield 프로젝트에서 작업
- document-project 출력에서 story를 생성해야 함
- 전체 PRD/architecture가 없는 brownfield epic에서 작업
- 기존 프로젝트 문서가 BMad v4+ 구조를 따르지 않음
- story 생성 중 사용자로부터 추가 맥락을 수집해야 함

**다음 경우에는 create-next-story 사용:**

- 적절히 샤드된 PRD 및 v4 architecture 문서로 작업
- 표준 greenfield 또는 잘 문서화된 brownfield workflow 따름
- 모든 기술적 맥락이 구조화된 형식으로 사용 가능

## Task 실행 지침

### 0. 문서 맥락

다음 순서로 사용 가능한 문서를 확인하세요:

1. **샤드된 PRD/Architecture** (docs/prd/, docs/architecture/)
   - 발견되면 대신 create-next-story task 사용 권장

2. **Brownfield Architecture 문서** (docs/brownfield-architecture.md 또는 유사)
   - document-project task에 의해 생성
   - 실제 시스템 상태, 기술 부채, 해결책 포함

3. **Brownfield PRD** (docs/prd.md)
   - 포함된 기술적 세부사항을 포함할 수 있음

4. **Epic 파일** (docs/epics/ 또는 유사)
   - brownfield-create-epic task에 의해 생성

5. **사용자 제공 문서**
   - 사용자에게 위치와 형식 명시 요청

### 1. Story 식별 및 맥락 수집

#### 1.1 Story 소스 식별

사용 가능한 문서를 바탕으로:

- **Brownfield PRD에서**: epic 섹션에서 story 추출
- **Epic 파일에서**: epic 정의와 story 목록 읽기
- **사용자 지시에서**: 사용자에게 구현할 특정 개선사항 문의
- **명확한 소스 없음**: 사용자와 함께 story 범위 정의

#### 1.2 필수 맥락 수집

중요: brownfield story의 경우, 안전한 구현을 위해 충분한 맥락을 수집해야 합니다. 누락된 정보에 대해 사용자에게 질문할 준비를 하세요.

**필수 정보 체크리스트:**

- [ ] 영향받을 수 있는 기존 기능은 무엇인가?
- [ ] 현재 코드와의 통합 지점은 무엇인가?
- [ ] 따라야 할 패턴은 무엇인가 (예시와 함께)?
- [ ] 어떤 기술적 제약이 존재하는가?
- [ ] 알아야 할 "함정"이나 해결책이 있는가?

필수 정보가 누락된 경우, 누락된 정보를 나열하고 사용자에게 제공을 요청하세요.

### 2. 사용 가능한 소스에서 기술적 맥락 추출

#### 2.1 Document-Project 출력에서

document-project의 brownfield-architecture.md를 사용하는 경우:

- **기술 부채 섹션**: 이 story에 영향을 주는 해결책 확인
- **주요 파일 섹션**: 수정이 필요한 파일 식별
- **통합 지점**: 기존 통합 패턴 찾기
- **알려진 이슈**: story가 문제가 있는 영역에 접촉하는지 확인
- **실제 기술 스택**: 버전과 제약사항 확인

#### 2.2 Brownfield PRD에서

brownfield PRD를 사용하는 경우:

- **기술적 제약 섹션**: 모든 관련 제약사항 추출
- **통합 요구사항**: 호환성 요구사항 확인
- **코드 조직**: 명시된 패턴 따르기
- **위험 평가**: 잠재적 영향 이해

#### 2.3 사용자 문서에서

사용자에게 다음 사항 식별 도움 요청:

- 관련 기술 사양
- 따라야 할 기존 코드 예시
- 통합 요구사항
- 프로젝트에서 사용되는 테스트 접근법

### 3. 점진적 세부사항 수집을 통한 Story 생성

#### 3.1 초기 Story 구조 생성

알려진 내용을 채워 story template으로 시작:

```markdown
# Story {{Enhancement Title}}

## Status: Draft

## Story

As a {{user_type}},
I want {{enhancement_capability}},
so that {{value_delivered}}.

## Context Source

- Source Document: {{document name/type}}
- Enhancement Type: {{single feature/bug fix/integration/etc}}
- Existing System Impact: {{brief assessment}}
```

#### 3.2 Acceptance Criteria 개발

중요: brownfield의 경우, 기존 기능 유지에 대한 기준을 항상 포함하세요

표준 구조:

1. 명시된 대로 새로운 기능 작동
2. 기존 {{영향받는 기능}}이 변경 없이 계속 작동
3. {{기존 시스템}}과의 통합이 현재 동작 유지
4. {{관련 영역}}에서 회귀 없음
5. 성능이 허용 가능한 범위 내에서 유지

#### 3.3 기술적 가이던스 수집

중요: 정보가 누락된 경우 사용자와 상호작용해야 하는 부분입니다

사용 가능한 정보로 Dev Technical Guidance 섹션 생성:

````markdown
## Dev Technical Guidance

### 기존 시스템 맥락

[사용 가능한 문서에서 추출]

### 통합 접근법

[발견된 패턴을 바탕으로 또는 사용자에게 문의]

### 기술적 제약사항

[문서 또는 사용자 입력에서]

### 누락된 정보

중요: dev가 필요로 하지만 찾을 수 없었던 내용을 나열하고 누락된 정보 요청

### 4. 안전 확인을 포함한 Task 생성

#### 4.1 구현 Task 생성

수집된 맥락을 바탕으로 다음을 포함하는 task 생성:

- 시스템 이해가 불완전한 경우 탐구 task 포함
- 기존 기능에 대한 검증 task 추가
- 롤백 고려사항 포함
- 알려진 경우 특정 파일/패턴 참조

brownfield를 위한 예시 task 구조:

```markdown
## Tasks / Subtasks

- [ ] Task 1: 기존 {{구성요소/기능}} 구현 분석
  - [ ] 현재 패턴에 대한 {{특정 파일}} 검토
  - [ ] 통합 지점 문서화
  - [ ] 잠재적 영향 식별

- [ ] Task 2: {{새로운 기능}} 구현
  - [ ] {{예시 파일}}의 패턴 따르기
  - [ ] {{기존 구성요소}}와 통합
  - [ ] {{제약사항}}과의 호환성 유지

- [ ] Task 3: 기존 기능 확인
  - [ ] {{기존 기능 1}}이 여전히 작동하는지 테스트
  - [ ] {{통합 지점}} 동작이 변경되지 않았는지 확인
  - [ ] 성능 영향 확인

- [ ] Task 4: 테스트 추가
  - [ ] {{프로젝트 테스트 패턴}}을 따르는 단위 테스트
  - [ ] {{통합 지점}}에 대한 통합 테스트
  - [ ] 필요한 경우 기존 테스트 업데이트
```
````

### 5. 위험 평가 및 완화

중요: brownfield의 경우 - 항상 위험 평가 포함

brownfield 특정 위험에 대한 섹션 추가:

```markdown
## 위험 평가

### 구현 위험

- **주요 위험**: {{기존 시스템에 대한 주요 위험}}
- **완화 방안**: {{해결 방법}}
- **검증**: {{안전성 확인 방법}}

### 롤백 계획

- {{필요한 경우 변경사항을 되돌리는 간단한 단계}}

### 안전 확인

- [ ] 변경 전 기존 {{기능}} 테스트
- [ ] 변경사항이 feature flag로 처리되거나 격리될 수 있음
- [ ] 롤백 절차 문서화
```

### 6. 최종 Story 검증

완료 전:

1. **완성도 확인**:
   - [ ] Story가 명확한 범위와 승인 기준을 가짐
   - [ ] 구현을 위한 기술적 맥락이 충분함
   - [ ] 통합 접근법이 정의됨
   - [ ] 완화 방안과 함께 위험이 식별됨

2. **안전 확인**:
   - [ ] 기존 기능 보호가 포함됨
   - [ ] 롤백 계획이 실행 가능함
   - [ ] 테스트가 새로운 기능과 기존 기능 모두 커버

3. **정보 격차**:
   - [ ] 사용자로부터 모든 중요한 누락 정보 수집
   - [ ] dev agent를 위해 남은 미지수 문서화
   - [ ] 필요한 곳에 탐구 task 추가

### 7. Story 출력 형식

적절한 이름으로 story 저장:

- epic에서: `docs/stories/epic-{n}-story-{m}.md`
- 독립형: `docs/stories/brownfield-{feature-name}.md`
- 순차적: 기존 story 번호 따르기

문서 맥락을 언급하는 헤더 포함:

```markdown
# Story: {{Title}}

<!-- Source: {{사용된 문서 유형}} -->
<!-- Context: {{기존 시스템}}에 대한 Brownfield enhancement -->

## Status: Draft

[나머지 story 내용...]
```

### 8. 인수인계 소통

사용자에게 명확한 인수인계 제공:

```text
Brownfield story 생성 완료: {{story title}}

Source Documentation: {{사용된 것}}
Story Location: {{file path}}

식별된 주요 통합 지점:
- {{통합 지점 1}}
- {{통합 지점 2}}

확인된 위험:
- {{주요 위험}}

{{정보 누락시}}:
참고: 일부 기술적 세부사항이 불분명했습니다. Story에는 구현 중 필요한 정보를 수집하기 위한 탐구 task가 포함되어 있습니다.

다음 단계:
1. 정확성을 위해 story 검토
2. 통합 접근법이 시스템에 맞는지 확인
3. story 승인 또는 조정 요청
4. Dev agent가 안전 확인과 함께 구현 가능
```

## 성공 기준

다음 경우 brownfield story 생성이 성공적입니다:

1. Story를 여러 문서를 검색할 필요 없이 구현할 수 있음
2. 통합 접근법이 명확하고 기존 시스템에 안전함
3. 사용 가능한 모든 기술적 맥락이 추출되고 조직됨
4. 누락된 정보가 식별되고 해결됨
5. 완화 전략과 함께 위험이 문서화됨
6. Story에 기존 기능 검증이 포함됨
7. 롤백 접근법이 정의됨

## 중요 참고사항

- 이 task는 특히 비표준 문서화를 가진 brownfield 프로젝트를 위한 것입니다
- 새로운 기능보다 기존 시스템 안정성을 항상 우선시하세요
- 의심스러울 때는 탐구 및 검증 task를 추가하세요
- 가정하기보다는 사용자에게 명확화를 요청하는 것이 좋습니다
- 각 story는 dev agent를 위해 자체 완결적이어야 합니다
- 사용 가능한 경우 기존 코드 패턴에 대한 참조를 포함하세요