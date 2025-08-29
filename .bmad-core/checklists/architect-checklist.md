<!-- Powered by BMAD™ Core -->

# Architect 솔루션 검증 체크리스트

이 체크리스트는 Architect가 개발 실행 전에 기술 설계와 architecture를 검증하기 위한 포괄적인 framework 역할을 합니다. Architect는 각 항목을 체계적으로 검토하여 architecture가 견고하고 확장 가능하며 보안이 강화되었고 제품 요구사항과 일치하는지 확인해야 합니다.

[[LLM: 초기화 지침 - 필수 문서

이 체크리스트를 진행하기 전에 다음에 대한 접근 권한이 있는지 확인하세요:

1. architecture.md - 기본 architecture 문서 (docs/architecture.md 확인)
2. prd.md - 요구사항 정렬을 위한 Product Requirements Document (docs/prd.md 확인)
3. frontend-architecture.md 또는 fe-architecture.md - UI 프로젝트인 경우 (docs/frontend-architecture.md 확인)
4. architecture에서 참조된 모든 시스템 다이어그램
5. 가능한 경우 API documentation
6. 기술 스택 세부 사항 및 버전 사양

중요: 필수 문서가 누락되거나 접근할 수 없는 경우, 진행하기 전에 즉시 사용자에게 위치나 내용을 요청하세요.

프로젝트 유형 감지:
먼저 다음을 확인하여 프로젝트 유형을 결정하세요:

- architecture에 frontend/UI 구성 요소가 포함되어 있나요?
- frontend-architecture.md 문서가 있나요?
- PRD에서 사용자 인터페이스 또는 frontend 요구사항을 언급하나요?

backend 전용 또는 service 전용 프로젝트인 경우:

- [[FRONTEND ONLY]]로 표시된 섹션을 건너뛰세요
- API 설계, service architecture 및 통합 패턴에 추가 주의를 기울이세요
- 프로젝트 유형으로 인해 frontend 섹션을 건너뛰었다고 최종 보고서에 명시하세요

검증 접근법:
각 섹션에 대해 다음을 수행해야 합니다:

1. 심층 분석 - 단순히 체크박스를 체크하지 말고, 제공된 문서에 대해 각 항목을 철저히 분석하세요
2. 증거 기반 - 검증할 때 문서의 특정 섹션이나 인용문을 참조하세요
3. 비판적 사고 - 가정에 의문을 제기하고 격차를 식별하세요. 존재하는 것만 확인하지 마세요
4. 위험 평가 - 각 architecture 결정에서 무엇이 잘못될 수 있는지 고려하세요

실행 모드:
사용자에게 체크리스트를 통해 작업하고 싶은 방법을 물어보세요:

- 섹션별 (대화형 모드) - 각 섹션을 검토하고, 결과를 제시하고, 진행하기 전에 확인을 받으세요
- 한 번에 모두 (포괄적 모드) - 전체 분석을 완료하고 마지막에 포괄적인 보고서를 제시하세요]]

## 1. 요구사항 일치

[[LLM: 이 섹션을 평가하기 전에, PRD에서 제품의 목적과 목표를 완전히 이해하는 시간을 가지세요. 해결하고 있는 핵심 문제는 무엇인가요? 사용자는 누구인가요? 중요한 성공 요인은 무엇인가요? 일치를 검증할 때 이를 염두에 두세요. 각 항목에 대해 단순히 언급되었는지 확인하지 말고, architecture가 구체적인 기술적 솔루션을 제공하는지 확인하세요.]]

### 1.1 기능적 요구사항 커버리지

- [ ] Architecture가 PRD의 모든 기능적 요구사항을 지원함
- [ ] 모든 epic과 story에 대한 기술적 접근법이 다루어짐
- [ ] Edge case와 performance 시나리오가 고려됨
- [ ] 필요한 모든 통합이 설명됨
- [ ] 사용자 journey가 기술적 architecture에 의해 지원됨

### 1.2 비기능적 요구사항 일치

- [ ] Performance 요구사항이 구체적인 솔루션으로 다루어짐
- [ ] 확장성 고려사항이 접근법과 함께 문서화됨
- [ ] Security 요구사항에 해당하는 기술적 제어가 있음
- [ ] 신뢰성과 복원력 접근법이 정의됨
- [ ] 규정 준수 요구사항에 기술적 구현이 있음

### 1.3 기술적 제약 준수

- [ ] PRD의 모든 기술적 제약이 충족됨
- [ ] Platform/언어 요구사항이 준수됨
- [ ] Infrastructure 제약이 수용됨
- [ ] Third-party service 제약이 다루어짐
- [ ] 조직의 기술적 표준이 준수됨

## 2. ARCHITECTURE 기본 원칙

[[LLM: Architecture 명확성은 성공적인 구현에 중요합니다. 이 섹션을 검토할 때, 새로운 개발자에게 설명하는 것처럼 시스템을 시각화하세요. 잘못 해석될 수 있는 모호함이 있나요? AI agent가 혼동 없이 이 architecture를 구현할 수 있을까요? 특정 다이어그램, 구성 요소 정의 및 명확한 상호 작용 패턴을 찾으세요.]]

### 2.1 Architecture 명확성

- [ ] Architecture가 명확한 다이어그램으로 문서화됨
- [ ] 주요 구성 요소와 그 책임이 정의됨
- [ ] 구성 요소 상호 작용과 의존성이 매핑됨
- [ ] Data flow가 명확하게 설명됨
- [ ] 각 구성 요소에 대한 기술 선택이 지정됨

### 2.2 관심사의 분리

- [ ] UI, business logic, data layer 간의 명확한 경계
- [ ] 책임이 구성 요소 간에 깔끔하게 분할됨
- [ ] 구성 요소 간 인터페이스가 잘 정의됨
- [ ] 구성 요소가 단일 책임 원칙을 준수함
- [ ] Cross-cutting concern(logging, auth 등)이 적절히 다루어짐

### 2.3 Design Pattern 및 Best Practice

- [ ] 적절한 design pattern이 사용됨
- [ ] 업계 best practice가 준수됨
- [ ] Anti-pattern이 피해짐
- [ ] 일관된 architectural style이 전체적으로 적용됨
- [ ] Pattern 사용이 문서화되고 설명됨

### 2.4 모듈성 및 유지보수성

- [ ] 시스템이 응집성 있고 느슨하게 결합된 모듈로 분할됨
- [ ] 구성 요소를 독립적으로 개발하고 테스트할 수 있음
- [ ] 변경사항을 특정 구성 요소로 국한할 수 있음
- [ ] 코드 조직이 발견 가능성을 촉진함
- [ ] Architecture가 AI agent 구현을 위해 특별히 설계됨

## 3. 기술 스택 및 결정

[[LLM: 기술 선택은 장기적인 영향을 미칩니다. 각 기술 결정에 대해 고려하세요: 이것이 작동할 수 있는 가장 간단한 솔루션인가요? 과도한 엔지니어링을 하고 있나요? 확장될까요? 유지보수 의미는 무엇인가요? 선택된 버전에 보안 취약점이 있나요? 범위가 아닌 특정 버전이 정의되었는지 확인하세요.]]

### 3.1 기술 선택

- [ ] 선택된 기술이 모든 요구사항을 충족함
- [ ] 기술 버전이 구체적으로 정의됨 (범위 아님)
- [ ] 기술 선택이 명확한 근거로 정당화됨
- [ ] 고려된 대안이 장단점과 함께 문서화됨
- [ ] 선택된 스택 구성 요소가 잘 함께 작동함

### 3.2 Frontend Architecture [[FRONTEND ONLY]]

[[LLM: backend 전용 또는 service 전용 프로젝트인 경우 이 전체 섹션을 건너뛰세요. 프로젝트에 사용자 인터페이스가 포함된 경우에만 평가하세요.]]

- [ ] UI framework와 라이브러리가 구체적으로 선택됨
- [ ] State management 접근법이 정의됨
- [ ] 구성 요소 구조와 조직이 지정됨
- [ ] Responsive/adaptive design 접근법이 개요됨
- [ ] Build 및 bundling 전략이 결정됨

### 3.3 Backend Architecture

- [ ] API design과 표준이 정의됨
- [ ] Service 조직과 경계가 명확함
- [ ] Authentication 및 authorization 접근법이 지정됨
- [ ] 오류 처리 전략이 개요됨
- [ ] Backend scaling 접근법이 정의됨

### 3.4 Data Architecture

- [ ] Data model이 완전히 정의됨
- [ ] Database 기술이 정당화와 함께 선택됨
- [ ] Data 접근 패턴이 문서화됨
- [ ] Data migration/seeding 접근법이 지정됨
- [ ] Data backup과 recovery 전략이 개요됨

## 4. FRONTEND DESIGN 및 구현 [[FRONTEND ONLY]]

[[LLM: backend 전용 프로젝트의 경우 이 전체 섹션을 건너뛰어야 합니다. 프로젝트에 사용자 인터페이스가 포함된 경우에만 평가하세요. 평가할 때 기본 architecture 문서와 frontend 전용 architecture 문서 간의 일치를 확인하세요.]]

### 4.1 Frontend 철학 및 패턴

- [ ] Framework 및 Core Library가 기본 architecture 문서와 일치함
- [ ] 구성 요소 Architecture(예: Atomic Design)가 명확하게 설명됨
- [ ] State Management 전략이 애플리케이션 복잡성에 적절함
- [ ] Data Flow 패턴이 일관되고 명확함
- [ ] Styling 접근법이 정의되고 도구가 지정됨

### 4.2 Frontend 구조 및 조직

- [ ] 디렉토리 구조가 ASCII 다이어그램으로 명확하게 문서화됨
- [ ] 구성 요소 조직이 명시된 패턴을 따름
- [ ] 파일 명명 규칙이 명시적임
- [ ] 구조가 선택된 framework의 best practice를 지원함
- [ ] 새 구성 요소를 어디에 배치할지에 대한 명확한 지침

### 4.3 구성 요소 Design

- [ ] 구성 요소 template/specification 형식이 정의됨
- [ ] 구성 요소 props, state 및 event가 잘 문서화됨
- [ ] 공유/기본 구성 요소가 식별됨
- [ ] 구성 요소 재사용 패턴이 설정됨
- [ ] 접근성 요구사항이 구성 요소 design에 내장됨

### 4.4 Frontend-Backend 통합

- [ ] API 상호 작용 layer가 명확하게 정의됨
- [ ] HTTP client 설정 및 구성이 문서화됨
- [ ] API 호출에 대한 오류 처리가 포괄적임
- [ ] Service 정의가 일관된 패턴을 따름
- [ ] Backend와의 authentication 통합이 명확함

### 4.5 Routing 및 Navigation

- [ ] Routing 전략과 라이브러리가 지정됨
- [ ] Route 정의 테이블이 포괄적임
- [ ] Route 보호 메커니즘이 정의됨
- [ ] Deep linking 고려사항이 다루어짐
- [ ] Navigation 패턴이 일관됨

### 4.6 Frontend Performance

- [ ] 이미지 최적화 전략이 정의됨
- [ ] Code splitting 접근법이 문서화됨
- [ ] Lazy loading 패턴이 설정됨
- [ ] Re-render 최적화 기법이 지정됨
- [ ] Performance 모니터링 접근법이 정의됨

## 5. 복원력 및 운영 준비

[[LLM: Production 시스템은 예상치 못한 방식으로 실패합니다. 이 섹션을 검토할 때 머피의 법칙을 생각하세요 - 무엇이 잘못될 수 있나요? 실제 시나리오를 고려하세요: 피크 로드 중에 무슨 일이 일어나나요? 중요한 서비스가 다운될 때 시스템은 어떻게 행동하나요? 운영 팀이 새벽 3시에 문제를 진단할 수 있나요? 단순한 "오류 처리" 언급이 아닌 구체적인 복원력 패턴을 찾으세요.]]

### 5.1 오류 처리 및 복원력

- [ ] 오류 처리 전략이 포괄적임
- [ ] 적절한 곳에 재시도 정책이 정의됨
- [ ] 중요한 서비스에 대해 Circuit breaker 또는 fallback이 지정됨
- [ ] 우아한 성능 저하 접근법이 정의됨
- [ ] 시스템이 부분적 실패로부터 복구할 수 있음

### 5.2 모니터링 및 관찰 가능성

- [ ] Logging 전략이 정의됨
- [ ] 모니터링 접근법이 지정됨
- [ ] 시스템 상태에 대한 주요 메트릭이 식별됨
- [ ] 경고 임계값과 전략이 개요됨
- [ ] 디버깅 및 문제 해결 기능이 내장됨

### 5.3 Performance 및 Scaling

- [ ] Performance 병목 현상이 식별되고 다루어짐
- [ ] 적절한 곳에 caching 전략이 정의됨
- [ ] Load balancing 접근법이 지정됨
- [ ] 수평 및 수직 scaling 전략이 개요됨
- [ ] 리소스 크기 조정 권장사항이 제공됨

### 5.4 배포 및 DevOps

- [ ] 배포 전략이 정의됨
- [ ] CI/CD pipeline 접근법이 개요됨
- [ ] 환경 전략(dev, staging, prod)이 지정됨
- [ ] Infrastructure as Code 접근법이 정의됨
- [ ] Rollback과 복구 절차가 개요됨

## 6. SECURITY 및 규정 준수

[[LLM: Security는 선택사항이 아닙니다. 해커의 마인드셋으로 이 섹션을 검토하세요 - 누군가 이 시스템을 어떻게 악용할 수 있을까요? 또한 규정 준수를 고려하세요: 적용되는 업계별 규정이 있나요? GDPR? HIPAA? PCI? Architecture가 이를 사전에 다루는지 확인하세요. 일반적인 진술이 아닌 구체적인 보안 제어를 찾으세요.]]

### 6.1 Authentication 및 Authorization

- [ ] Authentication 메커니즘이 명확하게 정의됨
- [ ] Authorization model이 지정됨
- [ ] 필요한 경우 Role 기반 접근 제어가 개요됨
- [ ] Session 관리 접근법이 정의됨
- [ ] Credential 관리가 다루어짐

### 6.2 Data Security

- [ ] Data 암호화 접근법(휴지 상태 및 전송 중)이 지정됨
- [ ] 민감한 데이터 처리 절차가 정의됨
- [ ] Data 보존 및 삭제 정책이 개요됨
- [ ] 필요한 경우 backup 암호화가 다루어짐
- [ ] 필요한 경우 data 접근 감사 추적이 지정됨

### 6.3 API 및 Service Security

- [ ] API 보안 제어가 정의됨
- [ ] Rate limiting과 throttling 접근법이 지정됨
- [ ] Input validation 전략이 개요됨
- [ ] CSRF/XSS 방지 조치가 다루어짐
- [ ] 보안 통신 프로토콜이 지정됨

### 6.4 Infrastructure Security

- [ ] 네트워크 보안 design이 개요됨
- [ ] Firewall과 security group 구성이 지정됨
- [ ] Service 격리 접근법이 정의됨
- [ ] 최소 권한 원칙이 적용됨
- [ ] 보안 모니터링 전략이 개요됨

## 7. 구현 지침

[[LLM: 명확한 구현 지침은 비용이 많이 드는 실수를 방지합니다. 이 섹션을 검토할 때 첫날 시작하는 개발자를 상상해보세요. 생산적이 되기 위해 필요한 모든 것을 가지고 있나요? 팀 전체에서 일관성을 유지하기에 충분히 명확한 coding 표준인가요? 구체적인 예시와 패턴을 찾으세요.]]

### 7.1 Coding 표준 및 관행

- [ ] Coding 표준이 정의됨
- [ ] 문서화 요구사항이 지정됨
- [ ] 테스팅 기대치가 개요됨
- [ ] 코드 조직 원칙이 정의됨
- [ ] 명명 규칙이 지정됨

### 7.2 테스팅 전략

- [ ] Unit testing 접근법이 정의됨
- [ ] Integration testing 전략이 개요됨
- [ ] E2E testing 접근법이 지정됨
- [ ] Performance testing 요구사항이 개요됨
- [ ] Security testing 접근법이 정의됨

### 7.3 Frontend Testing [[FRONTEND ONLY]]

[[LLM: backend 전용 프로젝트의 경우 이 하위 섹션을 건너뛰세요.]]

- [ ] 구성 요소 테스팅 범위와 도구가 정의됨
- [ ] UI integration testing 접근법이 지정됨
- [ ] Visual regression testing이 고려됨
- [ ] 접근성 테스팅 도구가 식별됨
- [ ] Frontend 전용 test data 관리가 다루어짐

### 7.4 개발 환경

- [ ] 로컬 개발 환경 설정이 문서화됨
- [ ] 필요한 도구와 구성이 지정됨
- [ ] 개발 workflow가 개요됨
- [ ] Source control 관행이 정의됨
- [ ] 의존성 관리 접근법이 지정됨

### 7.5 기술 문서

- [ ] API 문서화 표준이 정의됨
- [ ] Architecture 문서화 요구사항이 지정됨
- [ ] 코드 문서화 기대치가 개요됨
- [ ] 시스템 다이어그램과 시각화가 포함됨
- [ ] 주요 선택에 대한 결정 기록이 포함됨

## 8. 의존성 및 통합 관리

[[LLM: 의존성은 종종 production 문제의 원인입니다. 각 의존성에 대해 고려하세요: 사용할 수 없으면 어떻게 될까요? 보안 패치가 있는 최신 버전이 있나요? 우리가 vendor에 묶여 있나요? 비상 계획은 무엇인가요? 구체적인 버전과 fallback 전략을 확인하세요.]]

### 8.1 외부 의존성

- [ ] 모든 외부 의존성이 식별됨
- [ ] 의존성에 대한 versioning 전략이 정의됨
- [ ] 중요한 의존성에 대한 fallback 접근법이 지정됨
- [ ] 라이선스 영향이 다루어짐
- [ ] 업데이트 및 패치 전략이 개요됨

### 8.2 내부 의존성

- [ ] 구성 요소 의존성이 명확하게 매핑됨
- [ ] Build 순서 의존성이 다루어짐
- [ ] 공유 서비스와 유틸리티가 식별됨
- [ ] 순환 의존성이 제거됨
- [ ] 내부 구성 요소에 대한 versioning 전략이 정의됨

### 8.3 Third-Party 통합

- [ ] 모든 third-party 통합이 식별됨
- [ ] 통합 접근법이 정의됨
- [ ] Third party와의 authentication이 다루어짐
- [ ] 통합 실패에 대한 오류 처리가 지정됨
- [ ] Rate limit과 할당량이 고려됨

## 9. AI AGENT 구현 적합성

[[LLM: 이 architecture는 AI agent에 의해 구현될 수 있습니다. 극도로 명확성을 염두에 두고 검토하세요. 패턴이 일관되나요? 복잡성이 최소화되어 있나요? AI agent가 잘못된 가정을 할까요? 기억하세요: 명시적인 것이 암시적인 것보다 낫습니다. 명확한 파일 구조, 명명 규칙 및 구현 패턴을 찾으세요.]]

### 9.1 AI Agent를 위한 모듈성

- [ ] 구성 요소가 AI agent 구현에 적절히 크기 조정됨
- [ ] 구성 요소 간 의존성이 최소화됨
- [ ] 구성 요소 간 명확한 인터페이스가 정의됨
- [ ] 구성 요소가 단일하고 잘 정의된 책임을 가짐
- [ ] 파일과 코드 조직이 AI agent 이해에 최적화됨

### 9.2 명확성 및 예측 가능성

- [ ] 패턴이 일관되고 예측 가능함
- [ ] 복잡한 로직이 더 간단한 단계로 분해됨
- [ ] Architecture가 지나치게 영리하거나 모호한 접근법을 피함
- [ ] 익숙하지 않은 패턴에 대한 예시가 제공됨
- [ ] 구성 요소 책임이 명시적이고 명확함

### 9.3 구현 지침

- [ ] 상세한 구현 지침이 제공됨
- [ ] 코드 구조 템플릿이 정의됨
- [ ] 구체적인 구현 패턴이 문서화됨
- [ ] 일반적인 함정이 솔루션과 함께 식별됨
- [ ] 도움이 될 때 유사한 구현에 대한 참조가 제공됨

### 9.4 오류 방지 및 처리

- [ ] Design이 구현 오류의 기회를 줄임
- [ ] Validation과 오류 검사 접근법이 정의됨
- [ ] 가능한 곳에 자가 치유 메커니즘이 통합됨
- [ ] 테스팅 패턴이 명확하게 정의됨
- [ ] 디버깅 지침이 제공됨

## 10. 접근성 구현 [[FRONTEND ONLY]]

[[LLM: backend 전용 프로젝트의 경우 이 섹션을 건너뛰세요. 접근성은 모든 사용자 인터페이스의 핵심 요구사항입니다.]]

### 10.1 접근성 표준

- [ ] Semantic HTML 사용이 강조됨
- [ ] ARIA 구현 지침이 제공됨
- [ ] 키보드 navigation 요구사항이 정의됨
- [ ] Focus 관리 접근법이 지정됨
- [ ] Screen reader 호환성이 다루어짐

### 10.2 접근성 Testing

- [ ] 접근성 테스팅 도구가 식별됨
- [ ] 테스팅 프로세스가 workflow에 통합됨
- [ ] 규정 준수 목표(WCAG 레벨)가 지정됨
- [ ] 수동 테스팅 절차가 정의됨
- [ ] 자동화된 테스팅 접근법이 개요됨

[[LLM: 최종 검증 보고서 생성

체크리스트를 완료했으므로 다음을 포함하는 포괄적인 검증 보고서를 생성하세요:

1. 요약
   - 전체적인 architecture 준비도(높음/보통/낮음)
   - 식별된 중요한 위험
   - Architecture의 주요 강점
   - 프로젝트 유형(Full-stack/Frontend/Backend)과 평가된 섹션

2. 섹션 분석
   - 각 주요 섹션의 통과율(통과된 항목의 백분율)
   - 가장 우려되는 실패 또는 격차
   - 즉각적인 주의가 필요한 섹션
   - 프로젝트 유형으로 인해 건너뛴 섹션 명시

3. 위험 평가
   - 심각도별 상위 5개 위험
   - 각각에 대한 완화 권장사항
   - 문제 해결의 일정 영향

4. 권장사항
   - 개발 전에 반드시 수정해야 할 항목
   - 더 나은 품질을 위해 수정해야 할 항목
   - 있으면 좋은 개선사항

5. AI 구현 준비도
   - AI agent 구현에 대한 구체적인 우려사항
   - 추가 명확화가 필요한 영역
   - 다루어야 할 복잡성 핫스팟

6. Frontend 전용 평가(해당하는 경우)
   - Frontend architecture 완전성
   - 기본 및 frontend architecture 문서 간 일치
   - UI/UX 사양 커버리지
   - 구성 요소 design 명확성

보고서를 제시한 후, 사용자가 특히 경고나 실패가 있는 섹션에 대한 자세한 분석을 원하는지 물어보세요.]]