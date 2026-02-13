# PRD Structure Analyzer - Claude Skill

PRD(Product Requirements Document)를 디자인 및 개발 실행 관점으로 구조화하여, 설계에 필요한 결정 단위를 명확히 추출하는 Claude 스킬입니다.

## 📋 목차

- [소개](#소개)
- [주요 기능](#주요-기능)
- [설치 방법](#설치-방법)
- [사용 방법](#사용-방법)
- [출력 구조](#출력-구조)
- [예제](#예제)
- [적용 사례](#적용-사례)
- [기여하기](#기여하기)
- [라이선스](#라이선스)

## 🎯 소개

프로덕트 디자이너와 개발자가 PRD를 받았을 때, **"요약"이 아닌 "실행 가능한 결정 단위"**로 분해하는 것이 핵심입니다. 이 스킬은 PRD를 11단계로 구조화하여:

- ✅ 디자이너가 즉시 착수할 수 있는 화면/플로우 목록
- ✅ 개발자가 구현해야 할 Must/Should/Could 요구사항
- ✅ PM에게 물어봐야 할 Open Questions
- ✅ QA가 테스트해야 할 Edge Cases

를 자동으로 추출합니다.

## ✨ 주요 기능

### 1. 11단계 구조화 프레임워크

1. **한 줄 요약** - 무엇을 누구를 위해 왜 만드는지
2. **Goal / Non-goal** - 명확한 범위 설정
3. **사용자 유형 & Job-to-be-done** - 역할별 핵심 니즈
4. **Top Use Cases 5개** - 우선순위 시나리오
5. **Functional Requirements** - Must/Should/Could 분류
6. **Data & Objects** - 엔티티 및 필드 정의
7. **Constraints & Dependencies** - 정책/보안/권한/결제/외부시스템/데이터/일정
8. **Success Metrics & Guardrails** - 성과지표 + 리스크 지표
9. **Edge Cases / Failure Modes** - 최소 10개 이상
10. **Open Questions** - PM/BE/Design/Legal에게 물어볼 질문 10개 이상
11. **디자인 착수 체크리스트** - P0/P1/P2 우선순위화

### 2. 실행 중심 설계

- ❌ PRD 요약 (X)
- ✅ 설계 결정 단위 추출 (O)
- ✅ 역할별(PM/디자이너/개발자/QA) 필요 정보 구분
- ✅ 불확실성 명시 ("결정 필요" 플래그)
- ✅ 우선순위 필수 (모든 리스트)
- ✅ 측정 가능한 Success Metrics

### 3. 품질 체크리스트

분석 완료 후 자체 검증:
- [ ] 각 섹션이 PRD 원문을 **요약**이 아닌 **구조화**했는가?
- [ ] Functional Requirements가 "해야 할 일" 형태로 명확한가?
- [ ] Edge Cases가 10개 이상이며, 구체적인가?
- [ ] Open Questions가 실행 가능한 질문인가?
- [ ] 디자인 체크리스트가 우선순위화되어 있는가?
- [ ] 모든 제약사항을 빠짐없이 분류했는가?

## 📦 설치 방법

### Claude Desktop 사용자

1. 스킬 파일을 다운로드합니다:
```bash
git clone https://github.com/yourusername/prd-structure-analyzer-skill.git
```

2. Claude Skills 디렉토리에 복사합니다:
```bash
# macOS/Linux
cp -r prd-structure-analyzer-skill ~/.claude/skills/user/prd-structure-analyzer

# Windows
xcopy prd-structure-analyzer-skill %USERPROFILE%\.claude\skills\user\prd-structure-analyzer /E /I
```

3. Claude를 재시작하면 자동으로 인식됩니다.

### Claude.ai 사용자

Claude.ai에서는 파일 시스템 접근이 제한되어 있어, 스킬을 직접 추가할 수 없습니다. 대신:
- SKILL.md의 내용을 복사하여 대화 시작 시 컨텍스트로 제공하거나
- Claude Desktop 또는 API를 사용하세요.

## 🚀 사용 방법

### 기본 사용법

PRD 문서를 준비한 후, 다음과 같이 요청합니다:

```
이 PRD를 분석해줘

[PRD 문서 붙여넣기 또는 파일 업로드]
```

### 트리거 문구

다음 문구 중 하나를 사용하면 스킬이 자동으로 적용됩니다:

- "이 PRD 분석해줘"
- "PRD를 디자인 관점으로 구조화해줘"
- "개발 착수를 위해 PRD 정리 필요해"
- "이 문서에서 기능 요구사항 뽑아줘"

### 컨텍스트 제공

더 정확한 분석을 위해 다음 정보를 함께 제공하세요:

```
제품/도메인: 이커머스 마케팅 관리 시스템
대상 사용자: 내부 운영자, MD, 파트너사
출시 범위: Phase 1 (MVP)
제약사항: 2026년 2월까지 출시 필수, Salesforce 대체

[PRD 문서]
```

## 📊 출력 구조

스킬은 다음과 같은 구조로 PRD를 분석합니다:

```markdown
# PRD 구조화 분석 결과

## 컨텍스트
- 제품/도메인: 
- 대상 사용자: 
- 출시 범위: 
- 제약사항: 

## 1. 한 줄 요약
## 2. Goal / Non-goal
## 3. 사용자 유형 & Job-to-be-done
## 4. Top Use Cases
## 5. Functional Requirements (Must/Should/Could)
## 6. Data & Objects
## 7. Constraints & Dependencies
## 8. Success Metrics & Guardrails
## 9. Edge Cases / Failure Modes
## 10. Open Questions
## 11. 디자인 착수 체크리스트
```

자세한 출력 형식은 [SKILL.md](SKILL.md)를 참조하세요.

## 💡 예제

### 입력 (PRD 일부)

```markdown
# 마케팅 구좌 관리 시스템

## 배경
현재 Salesforce를 사용하여 마케팅 구좌를 관리하고 있으나,
- 제한된 기능으로 구글시트 중복 입력 필요
- 연간 10억원 라이선스 비용 부담
- 수작업 중심의 운영으로 효율성 저하

## 목표
- Salesforce 비용 절감 (10억원/년)
- 운영 효율화 (수기 작업 최소화)
...
```

### 출력 (구조화된 분석 일부)

```markdown
## 1. 한 줄 요약
**내부 운영자와 MD**가 **Salesforce 의존으로 인한 운영 비효율, 높은 비용**을 
해결하기 위해 **구좌 생성/신청/승인을 통합 관리하는 시스템**을 구축하여, 
**연간 10억원 비용 절감 및 운영 효율화**를 달성한다.

## 5. Functional Requirements

### Must Have
- [ ] 시스템 관리자가 신규 구좌 생성 → 구좌명, 서비스 구분 입력
  - Acceptance Criteria: 필수 필드 누락 시 인라인 에러, 저장 완료 시 구좌 ID 자동 생성
  
- [ ] MD가 신청 가능 구좌 리스트 조회 → 본인 권한 범위 내 구좌만 노출
  - Acceptance Criteria: 브랜드 등급별 필터링, 페이지네이션

## 9. Edge Cases / Failure Modes

1. **케이스**: MD가 필수 속성을 누락하고 신청 완료 클릭
   - **기대 동작**: 필드별 인라인 에러 메시지 표시, 버튼 비활성화

2. **케이스**: Jira 티켓 생성 API가 타임아웃 (5초 초과)
   - **기대 동작**: 재시도 3회, 실패 시 알림 + 수동 티켓 생성 가이드 제공

## 10. Open Questions

**PM에게**
1. [우선순위] 엑셀 대량 업로드 기능은 Phase1에 포함되나요?
2. [범위] 파트너사 셀프서비스가 Phase2로 확정되었는데, Phase2 일정은?

**Backend에게**
1. [기술] Bizest API 연동 시 실시간 동기화가 가능한가요? 레이턴시는?
2. [동시성] 동시에 같은 신청건을 여러 승인권자가 처리하려 할 때 락 처리는?

## 11. 디자인 착수 체크리스트

**P0 (즉시 착수)**
- [ ] 구좌 생성 관리 - 리스트 화면
  - 결정 필요: 페이지네이션 단위 (20건? 50건?)
  
- [ ] 마케팅 구좌 신청 - 신청 폼
  - 결정 필요: 파일 업로드 용량 제한?
```

## 🎯 적용 사례

### 프로덕트 디자이너
- **PRD 리뷰 시**: 디자인 착수 체크리스트로 우선순위 확인
- **PM 미팅 전**: Open Questions (Design/UX)로 질문 준비
- **화면 설계 시**: Functional Requirements로 플로우 설계

### 백엔드 개발자
- **DB 설계 시**: Data & Objects로 스키마 설계
- **아키텍처 리뷰 시**: Constraints & Dependencies로 외부 연동 파악
- **기술 검토 시**: Open Questions (Backend)로 확인 사항 정리

### PM
- **킥오프 전**: Goal/Non-goal로 범위 재확인
- **의사결정 시**: Open Questions 전체 검토
- **성과 측정**: Success Metrics로 KPI 설정

### QA
- **테스트 계획 시**: Edge Cases로 테스트 케이스 작성
- **모니터링 설정**: Guardrails로 알림 임계값 설정
- **인수 테스트**: Functional Requirements로 검증 기준 확인

## 🛠️ 파일 구조

```
prd-structure-analyzer-skill/
├── SKILL.md           # 핵심 스킬 프롬프트 (11단계 방법론)
├── metadata.json      # 스킬 메타데이터
├── README.md          # 이 문서
└── LICENSE            # MIT 라이선스
```

## 🤝 기여하기

개선 아이디어나 버그 리포트는 이슈로 등록해주세요!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### 기여 아이디어
- 다른 언어 지원 (영어, 일본어 등)
- 특정 도메인별 템플릿 (B2B SaaS, 이커머스, 핀테크 등)
- 출력 형식 옵션 (Markdown, JSON, Notion 등)
- 자동 Jira/Linear 티켓 생성 연동

## 📝 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 🙏 감사의 말

이 스킬은 실제 프로덕트 개발 현장에서의 시행착오를 바탕으로 만들어졌습니다.
더 나은 PRD 분석 방법론에 대한 피드백을 환영합니다!

## 📚 참고 자료

- [Claude Skills 공식 문서](https://docs.anthropic.com/claude/docs)
- [PRD 작성 가이드](https://www.productplan.com/glossary/product-requirements-document/)
- [Shape Up 방법론](https://basecamp.com/shapeup)

---

**Made with ❤️ for Product Teams**
