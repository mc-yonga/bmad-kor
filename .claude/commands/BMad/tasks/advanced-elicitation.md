# /advanced-elicitation Task

When this command is used, execute the following task:

<!-- Powered by BMAD™ Core -->

# Advanced Elicitation Task

## 목적

- 콘텐츠 품질 향상을 위한 선택적 성찰 및 브레인스토밍 작업 제공
- 구조화된 elicitation 기법을 통한 아이디어의 심층 탐구 활성화
- 다양한 분석 관점을 통한 반복적 개선 지원
- template 기반 문서 생성 또는 모든 채팅 대화 중 사용 가능

## 사용 시나리오

### 시나리오 1: Template 문서 생성

문서 생성 중 섹션 출력 후:

1. **섹션 검토**: 사용자에게 작성된 섹션 검토 요청
2. **Elicitation 제공**: 신중하게 선택된 9가지 elicitation 방법 제시
3. **간단한 선택**: 사용자가 숫자(0-8)를 입력하여 방법 사용, 또는 9를 입력하여 진행
4. **실행 및 반복**: 선택된 방법 적용 후, 사용자가 진행할 때까지 선택지 재제공

### 시나리오 2: 일반 채팅 Elicitation

사용자가 모든 agent 출력에 대해 advanced elicitation 요청 가능:

- 사용자가 "advanced elicitation 해줘" 또는 유사한 표현 사용
- Agent가 맥락에 관련된 9가지 방법 선택
- 동일한 간단한 0-9 선택 프로세스

## Task 지침

### 1. 지능적 방법 선택

**맥락 분석**: 선택지 제시 전 다음 사항 분석:

- **콘텐츠 타입**: 기술 사양, user story, architecture, 요구사항 등
- **복잡도 수준**: 단순, 보통, 또는 복잡한 콘텐츠
- **이해관계자 요구**: 이 정보를 사용할 대상
- **위험 수준**: 고영향 의사결정 vs 일상적 항목
- **창의적 잠재력**: 혁신 또는 대안에 대한 기회

**방법 선택 전략**:

1. **핵심 방법 항상 포함** (3-4개 선택):
   - Expand or Contract for Audience
   - Critique and Refine
   - Identify Potential Risks
   - Assess Alignment with Goals

2. **맥락별 방법** (4-5개 선택):
   - **기술 콘텐츠**: Tree of Thoughts, ReWOO, Meta-Prompting
   - **사용자 대상 콘텐츠**: Agile Team Perspective, Stakeholder Roundtable
   - **창작 콘텐츠**: Innovation Tournament, Escape Room Challenge
   - **전략 콘텐츠**: Red Team vs Blue Team, Hindsight Reflection

3. **항상 포함**: "Proceed / No Further Actions"를 옵션 9로

### 2. 섹션 맥락 및 검토

섹션 출력 후 호출 시:

1. **맥락 요약 제공**: 방금 제시된 섹션에서 사용자가 확인해야 할 내용을 1-2문장으로 간략히 요약

2. **시각적 요소 설명**: 섹션에 다이어그램이 포함된 경우, elicitation 옵션 제공 전에 간략히 설명

3. **범위 옵션 명확화**: 섹션에 여러 개별 항목이 포함된 경우, 사용자가 elicitation 작업을 다음에 적용할 수 있음을 알림:
   - 섹션 전체
   - 섹션 내 개별 항목 (작업 선택 시 어떤 항목인지 명시)

### 3. Elicitation 옵션 제시

**검토 요청 프로세스:**

- 사용자에게 작성된 섹션 검토 요청
- 동일한 메시지에서 직접 변경 제안 또는 elicitation 방법 선택 가능함을 알림
- 지능적으로 선택된 9가지 방법(0-8)과 "진행"(9) 제시
- 설명은 간략하게 - 방법명만
- 간단한 숫자 선택 대기

**작업 목록 제시 형식:**

```text
**Advanced Elicitation Options**
번호를 선택하세요 (0-8) 또는 9를 선택하여 진행:

0. [방법명]
1. [방법명]
2. [방법명]
3. [방법명]
4. [방법명]
5. [방법명]
6. [방법명]
7. [방법명]
8. [방법명]
9. Proceed / No Further Actions
```

**응답 처리:**

- **숫자 0-8**: 선택된 방법 실행 후 선택지 재제공
- **숫자 9**: 다음 섹션으로 진행 또는 대화 계속
- **직접 피드백**: 사용자의 제안 변경사항 적용 후 계속

### 4. 방법 실행 프레임워크

**실행 프로세스:**

1. **방법 검색**: elicitation-methods 데이터 파일에서 특정 elicitation 방법 접근
2. **맥락 적용**: 현재 역할의 관점에서 방법 실행
3. **결과 제공**: 콘텐츠에 관련된 통찰, 비평 또는 대안 제공
4. **선택지 재제공**: 사용자가 9를 선택하거나 직접 피드백을 제공할 때까지 동일한 9가지 옵션 재제시

**실행 가이드라인:**

- **간결하게**: 장황한 설명이 아닌 실행 가능한 통찰에 집중
- **관련성 유지**: 모든 elicitation을 분석 중인 특정 콘텐츠에 연결
- **페르소나 식별**: 다중 페르소나 방법의 경우, 어떤 관점에서 말하는지 명확히 식별
- **흐름 유지**: 프로세스를 효율적으로 진행