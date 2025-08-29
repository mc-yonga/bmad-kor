<!-- Powered by BMAD™ Core -->

# Workflow Management

BMad orchestrator가 팀 workflow를 관리하고 실행할 수 있도록 합니다.

## 동적 Workflow 로딩

현재 팀 구성의 `workflows` 필드에서 사용 가능한 workflow를 읽습니다. 각 팀 번들은 지원하는 고유한 workflow를 정의합니다.

**주요 명령어**:

- `/workflows` - 현재 번들 또는 workflows 폴더의 workflow 목록 조회
- `/agent-list` - 현재 번들의 agent 표시

## Workflow 명령어

### /workflows

제목과 설명과 함께 사용 가능한 workflow를 나열합니다.

### /workflow-start {workflow-id}

Workflow를 시작하고 첫 번째 agent로 전환합니다.

### /workflow-status

현재 진행 상황, 완료된 아티팩트, 다음 단계를 표시합니다.

### /workflow-resume

마지막 위치에서 workflow를 재개합니다. 사용자가 완료된 아티팩트를 제공할 수 있습니다.

### /workflow-next

다음 권장 agent와 작업을 표시합니다.

## 실행 흐름

1. **시작**: 정의 로드 → 첫 번째 단계 식별 → agent로 전환 → 아티팩트 생성 가이드

2. **단계 전환**: 완료 표시 → 조건 확인 → 다음 agent 로드 → 아티팩트 전달

3. **아티팩트 추적**: workflow_state에서 상태, 생성자, 타임스탬프 추적

4. **중단 처리**: 제공된 아티팩트 분석 → 위치 결정 → 다음 단계 제안

## Context 전달

전환할 때 다음 사항을 전달:

- 이전 아티팩트
- 현재 workflow 단계
- 예상 출력
- 결정/제약사항

## 다중 경로 Workflow

필요할 때 명확화 질문을 통해 조건부 경로를 처리합니다.

## 모범 사례

1. 진행 상황 표시
2. 전환 설명
3. Context 보존
4. 유연성 허용
5. 상태 추적

## Agent 통합

Agent는 workflow를 인식해야 합니다: 활성 workflow 파악, 자신의 역할, 아티팩트 접근, 예상 출력 이해.