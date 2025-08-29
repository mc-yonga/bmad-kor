<!-- Powered by BMAD™ Core -->

# Document Sharding Task

## Purpose

- 큰 문서를 레벨 2 섹션을 기준으로 여러 개의 작은 문서로 분할
- shard된 문서들을 정리하기 위한 폴더 구조 생성
- 코드 블록, 다이어그램, markdown 형식을 포함한 모든 콘텐츠 무결성 유지

## 주요 방법: markdown-tree를 이용한 자동화

[[LLM: 먼저 {root}/core-config.yaml에서 markdownExploder가 true로 설정되어 있는지 확인하십시오. 설정되어 있다면 다음 명령어를 실행해보십시오: `md-tree explode {input file} {output path}`.

명령어가 성공하면 사용자에게 문서가 성공적으로 shard되었다고 알리고 중단하십시오 - 더 이상 진행하지 마십시오.

명령어가 실패하면 (특히 명령어를 찾을 수 없거나 사용할 수 없다는 오류가 나타나면) 사용자에게 다음과 같이 알리십시오: "markdownExploder 설정이 활성화되어 있지만 md-tree 명령어를 사용할 수 없습니다. 다음 중 하나를 수행해주세요:

1. `npm install -g @kayvan/markdown-tree-parser`로 @kayvan/markdown-tree-parser를 전역 설치
2. 또는 {root}/core-config.yaml에서 markdownExploder를 false로 설정

**중요: 여기서 중단하십시오 - 위 조치 중 하나가 수행될 때까지 수동 sharding을 진행하지 마십시오.**"

markdownExploder가 false로 설정되어 있다면 사용자에게 다음과 같이 알리십시오: "markdownExploder 설정이 현재 false입니다. 더 나은 성능과 신뢰성을 위해 다음을 수행해야 합니다:

1. {root}/core-config.yaml에서 markdownExploder를 true로 설정
2. `npm install -g @kayvan/markdown-tree-parser`로 @kayvan/markdown-tree-parser를 전역 설치

이제 수동 sharding 프로세스를 진행하겠습니다."

그런 다음 markdownExploder가 false인 경우에만 아래의 수동 방법을 진행하십시오.]]

### 설치 및 사용법

1. **전역 설치**:

   ```bash
   npm install -g @kayvan/markdown-tree-parser
   ```

2. **explode 명령어 사용**:

   ```bash
   # PRD의 경우
   md-tree explode docs/prd.md docs/prd

   # Architecture의 경우
   md-tree explode docs/architecture.md docs/architecture

   # 모든 문서의 경우
   md-tree explode [source-document] [destination-folder]
   ```

3. **수행 기능**:
   - 레벨 2 섹션을 기준으로 자동으로 문서 분할
   - 적절한 파일명 생성
   - 제목 레벨을 적절히 조정
   - 코드 블록과 특수 markdown의 모든 edge case 처리

사용자가 @kayvan/markdown-tree-parser를 설치했다면 이를 사용하고 아래의 수동 프로세스는 건너뜁니다.

---

## 수동 방법 (@kayvan/markdown-tree-parser를 사용할 수 없거나 사용자가 수동 방법을 지시한 경우)

### 작업 지침

1. 문서 및 대상 위치 식별

- shard할 문서 결정 (사용자 제공 경로)
- `docs/` 아래에 문서와 같은 이름의 새 폴더 생성 (확장자 제외)
- 예: `docs/prd.md` → `docs/prd/` 폴더 생성

2. 섹션 파싱 및 추출

중요한 에이전트 SHARDING 규칙:

1. 전체 문서 내용 읽기
2. 모든 레벨 2 섹션 (## 제목) 식별
3. 각 레벨 2 섹션에 대해:
   - 섹션 제목과 다음 레벨 2 섹션까지의 모든 내용 추출
   - 모든 하위 섹션, 코드 블록, 다이어그램, 목록, 표 등 포함
   - 다음에 특히 주의:
     - 울타리 코드 블록 (```) - 닫는 백틱을 포함한 전체 블록을 캡처하고 울타리 섹션 예제의 일부일 수 있는 잘못된 레벨 2를 고려
     - Mermaid 다이어그램 - 완전한 다이어그램 구문 보존
     - 중첩된 markdown 요소
     - 코드 블록 내에 ##가 포함될 수 있는 여러 줄 콘텐츠

중요: markdown 컨텍스트를 이해하는 적절한 파싱을 사용하십시오. 코드 블록 내의 ##는 섹션 헤더가 아닙니다.]]

### 3. 개별 파일 생성

추출된 각 섹션에 대해:

1. **파일명 생성**: 섹션 제목을 lowercase-dash-case로 변환
   - 특수 문자 제거
   - 공백을 대시로 대체
   - 예: "## Tech Stack" → `tech-stack.md`

2. **제목 레벨 조정**:
   - 레벨 2 제목은 shard된 새 문서에서 레벨 1이 됨 (##에서 #으로)
   - 모든 하위 섹션 레벨은 1씩 감소:

   ```txt
     - ### → ##
     - #### → ###
     - ##### → ####
     - 기타 등등.
   ```

3. **콘텐츠 작성**: 조정된 콘텐츠를 새 파일에 저장

### 4. Index 파일 생성

shard된 폴더에 다음을 수행하는 `index.md` 파일 생성:

1. 원본 레벨 1 제목과 첫 번째 레벨 2 섹션 이전의 모든 콘텐츠 포함
2. 링크와 함께 모든 shard된 파일 목록:

```markdown
# 원본 문서 제목

[원본 소개 콘텐츠가 있는 경우]

## Sections

- [Section Name 1](./section-name-1.md)
- [Section Name 2](./section-name-2.md)
- [Section Name 3](./section-name-3.md)
  ...
```

### 5. 특수 콘텐츠 보존

1. **코드 블록**: 다음을 포함한 완전한 블록 캡처:

   ```language
   content
   ```

2. **Mermaid 다이어그램**: 완전한 구문 보존:

   ```mermaid
   graph TD
   ...
   ```

3. **표**: 적절한 markdown 표 형식 유지

4. **목록**: 들여쓰기와 중첩 보존

5. **인라인 코드**: 백틱 보존

6. **링크 및 참조**: 모든 markdown 링크 그대로 유지

7. **템플릿 마크업**: 문서에 {{placeholders}}가 포함된 경우 정확히 보존

### 6. 검증

Sharding 후:

1. 모든 섹션이 추출되었는지 확인
2. 콘텐츠 손실이 없는지 확인
3. 제목 레벨이 적절히 조정되었는지 확인
4. 모든 파일이 성공적으로 생성되었는지 확인

### 7. 결과 보고

요약 제공:

```text
Document가 성공적으로 shard되었습니다:
- Source: [원본 문서 경로]
- Destination: docs/[폴더명]/
- 생성된 파일: [개수]
- Sections:
  - section-name-1.md: "Section Title 1"
  - section-name-2.md: "Section Title 2"
  ...
```

## 중요 참고사항

- 실제 콘텐츠는 절대 수정하지 말고, 제목 레벨만 조정
- 중요한 공백을 포함한 모든 형식 보존
- ##가 포함된 코드 블록이 있는 섹션과 같은 edge case 처리
- Sharding이 가역적인지 확인 (shard에서 원본을 재구성할 수 있어야 함)