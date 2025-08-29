<!-- Powered by BMAD™ Core -->

# Document an Existing Project

## Purpose

AI development agent를 위해 최적화된 기존 프로젝트에 대한 포괄적인 문서를 생성합니다. 이 task는 AI agent가 프로젝트 컨텍스트, 규칙 및 패턴을 이해하고 모든 codebase에 효과적으로 기여할 수 있도록 구조화된 참조 자료를 만듭니다.

## Task Instructions

### 1. 초기 프로젝트 분석

**중요:** 먼저 컨텍스트에 PRD나 요구사항 문서가 있는지 확인하세요. 있다면 관련 영역에만 집중하여 문서화 노력을 집중하세요.

**PRD가 존재하는 경우**:

- PRD를 검토하여 계획된 개선사항/기능 이해
- 영향을 받을 모듈, 서비스 또는 영역 식별
- 이러한 관련 영역에만 문서화 집중
- 문서를 간결하게 유지하기 위해 관련 없는 codebase 부분 건너뛰기

**PRD가 존재하지 않는 경우**:
사용자에게 문의:

"PRD나 요구사항 문서를 제공하지 않으신 것을 알았습니다. 더 집중적이고 유용한 문서를 만들기 위해 다음 옵션 중 하나를 권장합니다:

1. **먼저 PRD 생성** - 문서화하기 전에 brownfield PRD 생성을 도와드릴까요? 이렇게 하면 관련 영역에 문서화를 집중하는 데 도움이 됩니다.

2. **기존 요구사항 제공** - 공유할 수 있는 요구사항 문서, epic 또는 기능 설명이 있나요?

3. **초점 설명** - 계획 중인 개선사항이나 기능을 간략히 설명해주실 수 있나요? 예를 들어:
   - '사용자 서비스에 결제 처리 추가'
   - '인증 모듈 리팩토링'
   - '새로운 third-party API와 통합'

4. **모든 것을 문서화** - 또는 전체 codebase의 포괄적인 문서화를 진행할까요? (참고: 대규모 프로젝트의 경우 과도한 문서가 생성될 수 있습니다)

선호사항을 알려주시거나, 원한다면 전체 문서화를 진행하겠습니다."

그들의 응답에 따라:

- 옵션 1-3을 선택하는 경우: 해당 컨텍스트를 사용하여 문서화 집중
- 옵션 4를 선택하거나 거부하는 경우: 아래의 포괄적인 분석으로 진행

기존 프로젝트 분석을 수행하는 것으로 시작합니다. 사용 가능한 도구를 사용하여:

1. **Project Structure Discovery**: 루트 디렉터리 구조 검사, 주요 폴더 식별, 전체 구성 이해
2. **Technology Stack Identification**: package.json, requirements.txt, Cargo.toml, pom.xml 등을 찾아 언어, 프레임워크, 종속성 식별
3. **Build System Analysis**: 빌드 스크립트, CI/CD 구성, 개발 명령어 찾기
4. **Existing Documentation Review**: README 파일, docs 폴더, 기존 문서 확인
5. **Code Pattern Analysis**: 주요 파일을 샘플링하여 코딩 패턴, 명명 규칙, 아키텍처 접근법 이해

사용자의 요구사항을 더 잘 이해하기 위해 다음 유도 질문을 하세요:

- 이 프로젝트의 주요 목적은 무엇인가요?
- agent가 이해하기에 특히 복잡하거나 중요한 codebase의 특정 영역이 있나요?
- AI agent가 이 프로젝트에서 어떤 유형의 작업을 수행하기를 기대하시나요? (예: 버그 수정, 기능 추가, 리팩토링, 테스팅)
- 선호하는 기존 문서 표준이나 형식이 있나요?
- 문서가 대상으로 해야 할 기술적 세부사항의 수준은 어느 정도인가요? (주니어 개발자, 시니어 개발자, 혼합 팀)
- 계획 중인 특정 기능이나 개선사항이 있나요? (이는 문서화 집중에 도움이 됩니다)

### 2. 심층 Codebase 분석

중요: 문서 생성 전에 기존 codebase의 광범위한 분석을 수행하세요:

1. **주요 영역 탐색**:
   - 진입점 (메인 파일, 인덱스 파일, 앱 초기화 도구)
   - 구성 파일 및 환경 설정
   - 패키지 종속성 및 버전
   - 빌드 및 배포 구성
   - 테스트 스위트 및 커버리지

2. **명확화 질문하기**:
   - "[기술 X]를 사용하시는 걸 보았습니다. 제가 문서화해야 할 커스텀 패턴이나 규칙이 있나요?"
   - "개발자들이 어려워하는 이 시스템의 가장 중요하거나 복잡한 부분은 무엇인가요?"
   - "제가 파악해야 할 문서화되지 않은 '부족 지식' 영역이 있나요?"
   - "제가 문서화해야 할 기술적 부채나 알려진 이슈가 있나요?"
   - "codebase에서 가장 자주 변경되는 부분은 어디인가요?"

3. **현실 매핑**:
   - 사용된 실제 패턴 식별 (이론적 모범 사례가 아닌)
   - 핵심 비즈니스 로직이 있는 위치 찾기
   - 통합 지점과 외부 종속성 찾기
   - 해결책과 기술적 부채 문서화
   - 표준 패턴과 다른 영역 주목

**PRD가 제공된 경우**: 개선을 위해 무엇을 변경해야 하는지도 분석

### 3. Core Documentation 생성

[[LLM: codebase의 실제 상태를 반영하는 포괄적인 BROWNFIELD architecture document를 생성하세요.

**중요**: 이것은 열망적인 architecture document가 아닙니다. 다음을 포함하여 존재하는 것을 문서화하세요:

- 기술적 부채와 해결책
- 다른 부분 간의 일관되지 않은 패턴
- 변경할 수 없는 레거시 코드
- 통합 제약 사항
- 성능 병목 현상

**Document Structure**:

# [Project Name] Brownfield Architecture Document

## Introduction

이 문서는 기술적 부채, 해결책, 실세계 패턴을 포함한 [Project Name] codebase의 현재 상태를 포착합니다. 개선 작업을 하는 AI agent를 위한 참조 역할을 합니다.

### Document Scope

[PRD가 제공된 경우: "{개선사항 설명}과 관련된 영역에 집중"]
[PRD가 없는 경우: "전체 시스템의 포괄적인 문서"]

### Change Log

| Date   | Version | Description                 | Author    |
| ------ | ------- | --------------------------- | --------- |
| [Date] | 1.0     | Initial brownfield analysis | [Analyst] |

## Quick Reference - Key Files and Entry Points

### 시스템 이해를 위한 중요 파일

- **Main Entry**: `src/index.js` (또는 실제 진입점)
- **Configuration**: `config/app.config.js`, `.env.example`
- **Core Business Logic**: `src/services/`, `src/domain/`
- **API Definitions**: `src/routes/` 또는 OpenAPI 사양 링크
- **Database Models**: `src/models/` 또는 스키마 파일 링크
- **Key Algorithms**: [복잡한 로직이 있는 특정 파일 목록]

### PRD가 제공된 경우 - Enhancement 영향 영역

[계획된 개선사항에 의해 영향을 받을 파일/모듈 강조]

## High Level Architecture

### Technical Summary

### 실제 Tech Stack (package.json/requirements.txt에서)

| Category  | Technology | Version | Notes                      |
| --------- | ---------- | ------- | -------------------------- |
| Runtime   | Node.js    | 16.x    | [제약 사항]                |
| Framework | Express    | 4.18.2  | [커스텀 미들웨어?]         |
| Database  | PostgreSQL | 13      | [연결 풀링 설정]           |

등...

### Repository Structure Reality Check

- Type: [Monorepo/Polyrepo/Hybrid]
- Package Manager: [npm/yarn/pnpm]
- Notable: [특이한 구조 결정]

## Source Tree and Module Organization

### Project Structure (실제)

```text
project-root/
├── src/
│   ├── controllers/     # HTTP 요청 핸들러
│   ├── services/        # 비즈니스 로직 (참고: 사용자와 결제 서비스 간 일관되지 않은 패턴)
│   ├── models/          # 데이터베이스 모델 (Sequelize)
│   ├── utils/           # 혼재된 내용 - 리팩토링 필요
│   └── legacy/          # 수정하지 마세요 - 이전 결제 시스템이 여전히 사용 중
├── tests/               # Jest 테스트 (60% 커버리지)
├── scripts/             # 빌드 및 배포 스크립트
└── config/              # 환경 구성
```

### 주요 모듈과 목적

- **User Management**: `src/services/userService.js` - 모든 사용자 작업 처리
- **Authentication**: `src/middleware/auth.js` - JWT 기반, 커스텀 구현
- **Payment Processing**: `src/legacy/payment.js` - 중요: 리팩토링하지 말 것, 강결합
- **[실제 파일과 함께 다른 주요 모듈 목록]**

## Data Models and APIs

### Data Models

복제하는 대신 실제 모델 파일 참조:

- **User Model**: `src/models/User.js` 참조
- **Order Model**: `src/models/Order.js` 참조
- **Related Types**: `src/types/`의 TypeScript 정의

### API Specifications

- **OpenAPI Spec**: `docs/api/openapi.yaml` (존재하는 경우)
- **Postman Collection**: `docs/api/postman-collection.json`
- **Manual Endpoints**: [발견된 문서화되지 않은 endpoint 목록]

## Technical Debt and Known Issues

### 중요한 기술적 부채

1. **Payment Service**: `src/legacy/payment.js`의 레거시 코드 - 강결합, 테스트 없음
2. **User Service**: 다른 서비스와 다른 패턴, promise 대신 callback 사용
3. **Database Migrations**: 수동으로 추적, 적절한 마이그레이션 도구 없음
4. **[기타 중요한 부채]**

### 해결책과 주의사항

- **Environment Variables**: staging이라도 `NODE_ENV=production`으로 설정해야 함 (역사적 이유)
- **Database Connections**: 연결 풀이 10으로 하드코딩됨, 변경하면 결제 서비스 중단
- **[개발자가 알아야 할 기타 해결책]**

## Integration Points and External Dependencies

### External Services

| Service  | Purpose  | Integration Type | Key Files                      |
| -------- | -------- | ---------------- | ------------------------------ |
| Stripe   | Payments | REST API         | `src/integrations/stripe/`     |
| SendGrid | Emails   | SDK              | `src/services/emailService.js` |

등...

### Internal Integration Points

- **Frontend Communication**: 포트 3000의 REST API, 특정 헤더 예상
- **Background Jobs**: Redis 큐, `src/workers/` 참조
- **[기타 통합]**

## Development and Deployment

### Local Development Setup

1. 작동하는 실제 단계 (이상적인 단계가 아닌)
2. 설정 관련 알려진 문제
3. 필요한 환경 변수 (`.env.example` 참조)

### Build and Deployment Process

- **Build Command**: `npm run build` (`webpack.config.js`의 webpack 구성)
- **Deployment**: `scripts/deploy.sh`를 통한 수동 배포
- **Environments**: Dev, Staging, Prod (`config/environments/` 참조)

## Testing Reality

### 현재 테스트 커버리지

- Unit Tests: 60% 커버리지 (Jest)
- Integration Tests: 최소한, `tests/integration/`에 있음
- E2E Tests: 없음
- Manual Testing: 주요 QA 방법

### 테스트 실행

```bash
npm test           # 단위 테스트 실행
npm run test:integration  # 통합 테스트 실행 (로컬 DB 필요)
```

## Enhancement PRD가 제공된 경우 - 영향 분석

### 수정이 필요한 파일

개선 요구사항을 기반으로 다음 파일들이 영향을 받습니다:

- `src/services/userService.js` - 새로운 사용자 필드 추가
- `src/models/User.js` - 스키마 업데이트
- `src/routes/userRoutes.js` - 새로운 endpoint
- [등...]

### 필요한 새 파일/모듈

- `src/services/newFeatureService.js` - 새로운 비즈니스 로직
- `src/models/NewFeature.js` - 새로운 데이터 모델
- [등...]

### 통합 고려사항

- 기존 auth 미들웨어와 통합 필요
- `src/utils/responseFormatter.js`의 기존 응답 형식을 따라야 함
- [기타 통합 지점]

## Appendix - 유용한 명령어와 스크립트

### 자주 사용하는 명령어

```bash
npm run dev         # 개발 서버 시작
npm run build       # 프로덕션 빌드
npm run migrate     # 데이터베이스 마이그레이션 실행
npm run seed        # 테스트 데이터 시딩
```

### Debugging and Troubleshooting

- **Logs**: 애플리케이션 로그는 `logs/app.log` 확인
- **Debug Mode**: 자세한 로깅을 위해 `DEBUG=app:*` 설정
- **Common Issues**: `docs/troubleshooting.md` 참조]]

### 4. Document 전달

1. **Web UI (Gemini, ChatGPT, Claude)에서**:
   - 전체 문서를 한 번의 응답으로 제시 (너무 길면 여러 번)
   - 사용자에게 `docs/brownfield-architecture.md` 또는 `docs/project-architecture.md`로 복사하여 저장하라고 알림
   - 필요시 IDE에서 나중에 분할 가능하다고 언급

2. **IDE 환경에서**:
   - `docs/brownfield-architecture.md`로 문서 생성
   - 이 단일 문서에 모든 아키텍처 정보가 포함되어 있다고 사용자에게 알림
   - 원하는 경우 PO agent를 사용하여 나중에 분할 가능

문서는 미래의 agent들이 다음을 이해할 수 있을 만큼 포괄적이어야 합니다:

- 시스템의 실제 상태 (이상화된 것이 아닌)
- 주요 파일과 로직을 찾을 위치
- 어떤 기술적 부채가 존재하는지
- 어떤 제약 사항을 준수해야 하는지
- PRD가 제공된 경우: 개선을 위해 무엇을 변경해야 하는지]]

### 5. Quality Assurance

중요: 문서를 완료하기 전에:

1. **정확성 확인**: 모든 기술적 세부사항이 실제 codebase와 일치하는지 확인
2. **완전성 검토**: 모든 주요 시스템 구성 요소가 문서화되었는지 확인
3. **초점 검증**: 사용자가 범위를 제공한 경우, 관련 영역이 강조되었는지 확인
4. **명확성 평가**: AI agent를 위한 설명이 명확한지 확인
5. **네비게이션**: 쉬운 참조를 위해 문서에 명확한 섹션 구조가 있는지 확인

주요 섹션 후에 고급 유도 task를 적용하여 사용자 피드백을 바탕으로 개선하세요.

## Success Criteria

- 단일 포괄적인 brownfield architecture document 생성
- 기술적 부채와 해결책을 포함한 현실 반영 문서
- 실제 경로와 함께 주요 파일과 모듈 참조
- 내용을 복제하는 대신 소스 파일을 참조하는 모델/API
- PRD가 제공된 경우: 무엇을 변경해야 하는지 보여주는 명확한 영향 분석
- AI agent가 실제 codebase를 탐색하고 이해할 수 있게 하는 문서
- 기술적 제약 사항과 "주의사항"이 명확하게 문서화됨

## Notes

- 이 task는 시스템의 진실한 상태를 포착하는 하나의 문서를 생성합니다
- 가능한 경우 내용을 복제하는 대신 실제 파일을 참조합니다
- 기술적 부채, 해결책, 제약 사항을 솔직하게 문서화합니다
- PRD가 있는 brownfield 프로젝트의 경우: 명확한 개선 영향 분석 제공
- 목표는 실제 작업을 하는 AI agent를 위한 실용적인 문서화입니다