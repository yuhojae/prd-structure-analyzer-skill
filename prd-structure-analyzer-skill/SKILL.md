# PRD Structure Analyzer for Design & Development

## Purpose
PRD를 디자인 및 개발 실행 관점으로 구조화하여, 설계에 필요한 결정 단위를 명확히 추출합니다.

## When to Use
- 사용자가 PRD 문서를 제공하고 구조화 분석을 요청할 때
- "PRD 분석해줘", "이 PRD를 디자인 관점으로 정리해줘" 등의 요청
- PRD에서 디자인/개발 착수를 위한 구조화가 필요할 때

## Core Methodology

### 1. 컨텍스트 수집
먼저 사용자에게 다음 정보를 확인:
- **제품/도메인**: 어떤 영역의 제품인가?
- **대상 사용자**: 주요 역할과 권한 수준
- **출시 범위**: MVP / Phase 1 / Full
- **현재 알고 있는 제약사항**: 정책/보안/결제/데이터/일정 관련

### 2. PRD 원문 입력
사용자가 PRD를 제공하면 그대로 받습니다.

### 3. 11단계 구조화 분석 수행

#### Step 1: 한 줄 요약
- 형식: "**[대상 사용자]**가 **[문제/필요]**를 해결하기 위해 **[핵심 기능]**을 제공하는 제품"
- 왜 만드는지(비즈니스 목표)도 포함

#### Step 2: Goal / Non-goal
- **Goal**: 이번 출시로 달성할 것 (3-5개)
- **Non-goal**: 의도적으로 하지 않을 것, 범위 밖 (3-5개)
- 명확한 경계 설정이 목적

#### Step 3: 사용자 유형 & 핵심 Job-to-be-done
각 사용자 역할별로:
```
- [역할명] (예: 마케터, 어드민, 일반 사용자)
  - Job-to-be-done: "~하기 위해 이 제품을 사용한다"
  - 핵심 니즈: (2-3개 bullet points)
```

#### Step 4: Top Use Cases 5개
우선순위 순으로 정렬:
```
1. [최우선] Use Case 제목
   - Actor: 누가
   - Trigger: 언제/무엇 때문에
   - Flow: 주요 단계 (3-5 steps)
   - Success Outcome: 성공 시 결과
   
2. [High] ...
```

#### Step 5: Functional Requirements
Must / Should / Could로 분류:

**Must Have (출시 필수)**
- [ ] [사용자 행동] → [시스템 반응]
  - Acceptance Criteria: (명확한 합격 기준)
  - 예: "캠페인 생성 버튼 클릭 → 입력 폼 모달 표시, 필수 필드 5개 포함"

**Should Have (중요하지만 협상 가능)**
- [ ] ...

**Could Have (여유 있으면)**
- [ ] ...

#### Step 6: Data & Objects
주요 엔티티와 핵심 필드 정의:

```
Entity: Campaign
- id (UUID)
- name (string, required, max 100자)
- status (enum: draft, active, paused, ended)
- created_by (User ref)
- budget (decimal, nullable)
- start_date / end_date (datetime)

Entity: User
- ...

Relationships:
- Campaign → User (many-to-one, creator)
- Campaign → Analytics (one-to-many)
```

#### Step 7: Constraints & Dependencies
구분하여 나열:

**정책 제약**
- 예: "개인정보는 90일 이후 자동 삭제"

**보안 제약**
- 예: "Role-based access: Admin만 삭제 가능"

**권한**
- 역할별 접근 권한 매트릭스

**결제/과금**
- 예: "월 100건 초과 시 유료 플랜 전환 필수"

**외부 시스템 의존성**
- 예: "GA4 연동 필수, API rate limit 1000 req/hour"

**데이터 파이프라인**
- 예: "실시간 집계 vs. 배치 처리 (매시 정각)"

**일정 제약**
- 출시 데드라인, 마일스톤

#### Step 8: Success Metrics & Guardrails
각 3개씩 제안:

**Success Metrics**
1. [지표명] - 측정 방법 및 목표치
   - 예: "캠페인 생성 완료율 - 시작 대비 완료, 목표 80%"
2. ...
3. ...

**Guardrails (리스크 지표)**
1. [지표명] - 측정 방법 및 임계값
   - 예: "캠페인 생성 실패율 - 5% 초과 시 알림"
2. ...
3. ...

#### Step 9: Edge Cases / Failure Modes (최소 10개)
각 케이스를 명확히 정의:

1. **케이스**: 사용자가 필수 필드를 비우고 저장 시도
   - **기대 동작**: 필드별 인라인 에러 메시지 표시
   
2. **케이스**: 동시에 같은 캠페인을 두 명이 수정
   - **기대 동작**: 낙관적 락, 나중에 저장하는 사람에게 경고
   
3. **케이스**: 외부 API 타임아웃 (5초 초과)
   - **기대 동작**: Retry 3회, 실패 시 fallback UI

... (총 10개 이상)

#### Step 10: Open Questions (최소 10개)
PM/백엔드/디자인 팀에 물어볼 질문:

**PM에게**
1. [우선순위] 캠페인 복제 기능은 MVP에 포함되나요?
2. ...

**Backend에게**
1. [기술] 실시간 집계가 가능한가요? 레이턴시는?
2. ...

**Design/UX에게**
1. [플로우] 여러 캠페인 일괄 수정 시나리오가 있나요?
2. ...

**Legal/Compliance에게**
1. [정책] GDPR 대응 필요한가요?

#### Step 11: 디자인 착수 체크리스트
즉시 그릴 수 있는 화면/플로우를 우선순위 순으로:

**P0 (즉시 착수)**
- [ ] 캠페인 목록 화면 (테이블 뷰, 필터/정렬)
- [ ] 캠페인 생성 폼 (모달 vs. 풀페이지 결정 필요)

**P1 (다음 단계)**
- [ ] 캠페인 상세 보기
- [ ] 통계 대시보드

**P2 (나중에)**
- [ ] ...

각 항목에 "결정 필요 사항" 플래그 추가

---

## Output Format Template

사용자에게 다음 형식으로 결과 제공:

```markdown
# PRD 구조화 분석 결과

## 컨텍스트
- **제품/도메인**: 
- **대상 사용자**: 
- **출시 범위**: 
- **제약사항**: 

---

## 1. 한 줄 요약
[요약문]

## 2. Goal / Non-goal

### Goal
1. ...

### Non-goal
1. ...

## 3. 사용자 유형 & Job-to-be-done
...

## 4. Top Use Cases
...

## 5. Functional Requirements

### Must Have
...

### Should Have
...

### Could Have
...

## 6. Data & Objects
...

## 7. Constraints & Dependencies
...

## 8. Success Metrics & Guardrails
...

## 9. Edge Cases / Failure Modes
...

## 10. Open Questions
...

## 11. 디자인 착수 체크리스트
...
```

---

## Quality Checklist

분석 완료 후 자체 검증:
- [ ] 각 섹션이 PRD 원문을 **요약**이 아닌 **구조화**했는가?
- [ ] Functional Requirements가 "해야 할 일" 형태로 명확한가?
- [ ] Edge Cases가 10개 이상이며, 구체적인가?
- [ ] Open Questions가 실행 가능한 질문인가?
- [ ] 디자인 체크리스트가 우선순위화되어 있는가?
- [ ] 모든 제약사항을 빠짐없이 분류했는가?

---

## Important Notes

1. **요약 금지**: PRD를 줄이는 게 아니라, 실행을 위한 결정 단위로 분해
2. **역할별 관점**: PM/디자이너/개발자/QA가 각자 필요한 정보를 찾을 수 있게
3. **불확실성 명시**: 애매한 부분은 "결정 필요" 플래그 또는 Open Question으로
4. **우선순위 필수**: 모든 리스트에 우선순위 레이블 부여
5. **측정 가능성**: Success Metrics는 측정 방법까지 구체적으로

---

## Example Trigger Phrases
- "이 PRD 분석해줘"
- "PRD를 디자인 관점으로 구조화해줘"
- "개발 착수를 위해 PRD 정리 필요해"
- "이 문서에서 기능 요구사항 뽑아줘"
