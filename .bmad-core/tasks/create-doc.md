<!-- Powered by BMAD™ Core -->

# Create Document from Template (YAML Driven)

## ⚠️ 중요 실행 안내 ⚠️

**이것은 실행 가능한 WORKFLOW입니다 - 참고 자료가 아닙니다**

이 task가 호출될 때:

1. **모든 효율성 최적화 비활성화** - 이 workflow는 완전한 사용자 상호작용이 필요합니다
2. **필수 단계별 실행** - 각 섹션은 사용자 피드백과 함께 순차적으로 처리되어야 합니다
3. **유도(ELICITATION) 필수** - `elicit: true`일 때, 1-9 형식을 반드시 사용하고 사용자 응답을 기다려야 합니다
4. **단축 불허** - 이 workflow를 따르지 않고는 완전한 document를 생성할 수 없습니다

**위반 표시:** 사용자 상호작용 없이 완전한 document를 생성했다면, 이 workflow를 위반한 것입니다.

## Critical: Template Discovery

YAML Template이 제공되지 않았다면, .bmad-core/templates의 모든 template을 나열하거나 사용자에게 다른 template을 제공하도록 요청하세요.

## 중요: 필수 Elicitation Format

**`elicit: true`일 때, 이것은 사용자 상호작용이 필요한 하드 스톱입니다:**

**반드시 해야 할 것:**

1. 섹션 내용 제시
2. 상세한 근거 제공 (절충점, 가정, 내린 결정 설명)
3. **중단하고 1-9 번호 옵션 제시:**
   - **옵션 1:** 항상 "다음 섹션으로 진행"
   - **옵션 2-9:** data/elicitation-methods에서 8가지 방법 선택
   - 다음으로 끝내기: "1-9를 선택하거나 질문/피드백을 입력하세요:"
4. **사용자 응답 대기** - 사용자가 옵션을 선택하거나 피드백을 제공할 때까지 진행하지 않습니다

**WORKFLOW 위반:** 사용자 상호작용 없이 elicit=true 섹션의 내용을 생성하는 것은 이 task를 위반하는 것입니다.

**절대 예/아니오 질문을 하거나 다른 형식을 사용하지 마세요.**

## Processing Flow

1. **YAML template 파싱** - template metadata와 섹션 로드
2. **선호도 설정** - 현재 모드(Interactive) 표시, 출력 파일 확인
3. **각 섹션 처리:**
   - 조건이 충족되지 않으면 건너뛰기
   - agent 권한 확인 (owner/editors) - 섹션이 특정 agent로 제한되는지 주목
   - 섹션 지침을 사용하여 내용 초안 작성
   - 내용 + 상세한 근거 제시
   - **elicit: true인 경우** → 필수 1-9 옵션 형식
   - 가능하면 파일에 저장
4. **완료될 때까지 계속**

## Detailed Rationale Requirements

섹션 내용을 제시할 때, 항상 다음을 설명하는 근거를 포함하세요:

- 내린 절충점과 선택 (대안보다 선택한 것과 그 이유)
- 초안 작성 중 내린 주요 가정
- 사용자의 주의가 필요한 흥미롭거나 의심스러운 결정
- 검증이 필요할 수 있는 영역

## Elicitation Results Flow

사용자가 elicitation 방법(2-9)을 선택한 후:

1. data/elicitation-methods에서 방법 실행
2. 통찰력과 함께 결과 제시
3. 옵션 제공:
   - **1. 변경사항 적용하고 섹션 업데이트**
   - **2. elicitation 메뉴로 돌아가기**
   - **3. 질문하거나 이 elicitation과 추가 교류**

## Agent Permissions

agent 권한 필드가 있는 섹션을 처리할 때:

- **owner**: 섹션을 초기에 생성/채우는 agent 역할 주목
- **editors**: 섹션 수정이 허용된 agent 역할 나열
- **readonly**: 생성 후 수정할 수 없는 섹션 표시

**접근 제한이 있는 섹션의 경우:**

- 생성된 document에 담당 agent를 나타내는 노트 포함
- 예: "_(이 섹션은 dev-agent가 소유하며 dev-agent만 수정할 수 있습니다)_"

## YOLO Mode

사용자가 `#yolo`를 입력하여 YOLO 모드로 전환할 수 있습니다 (모든 섹션을 한 번에 처리).

## 중요한 알림

**❌ 절대 하지 말 것:**

- elicitation을 위해 예/아니오 질문하기
- 1-9 번호 옵션 외의 다른 형식 사용
- 새로운 elicitation 방법 생성

**✅ 항상 할 것:**

- elicit: true일 때 정확한 1-9 형식 사용
- data/elicitation-methods에서만 옵션 2-9 선택
- 결정을 설명하는 상세한 근거 제공
- "1-9를 선택하거나 질문/피드백을 입력하세요:"로 끝내기