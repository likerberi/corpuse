# 🇰🇷 한국형 소버린 파운데이션 모델을 위한 경량 RSP & 안전 거버넌스 블루프린트 (Lightweight RSP Blueprint)

> **"글로벌 빅테크의 거대한 전담 안전 조직 없이, 국내 독자 파운데이션 모델 개발팀이 현실적으로 도입할 수 있는 실전형 안전 거버넌스 프레임워크"**

---

## 📌 배경 및 목적

Anthropic의 RSP(ASL 체계, 현행 v3), OpenAI의 Preparedness Framework(현행 v2, `Safeguards Report`), Google DeepMind의 FSF(현행 v3.1, `TCL → Alert → CCL`)는 전 세계 AI 안전 거버넌스의 3대 표준으로 자리 잡았으나, 수천억 원 규모의 전담 안전 인프라가 없는 한국의 소버린 파운데이션 모델 개발사(스타트업, 중견 IT 기업, 국책 연구소)가 이를 그대로 적용하기에는 비용과 리소스 면에서 비현실적입니다.

본 블루프린트는 **프론티어 랩의 핵심 안전 원리(조건부 공약, 배포/보안 2축 분리, 위험 스코어카드)를 100% 수용하면서도, 국내 리소스 환경과 법제도(「인공지능기본법」 제31~34조, 개인정보보호법)에 최적화된 '한국형 경량 RSP(Lightweight Sovereign RSP)' 거버넌스 요약본**을 제공합니다.

> 🔗 **전 생애주기(P0~P5) 엔지니어링 통합본 안내 (`v2.0` 확정, Week 20 완결)**: 본 문서를 포함해 20주 전 과정의 9대 가이드를 하나로 통합한 멀티모델 안전 아키텍처·Safety Case·`K-Defender`·30대 배포 승인 체크리스트 `v2.0`은 **[`sovereign_ai_safety_blueprint.md`](sovereign_ai_safety_blueprint.md)** 를 참조하십시오.

---

## 🏛️ 1. 한국형 3단계 안전 수준 (S-ASL: Sovereign AI Safety Levels)

```mermaid
flowchart LR
    S1["S-ASL 1<br/>(기본 서비스 레벨)<br/>B2C 대화 / 정보 요약<br/>표상 재사용 캐스케이드"] --> S2["S-ASL 2<br/>(엔터프라이즈/공공 레벨)<br/>RAG / 폐쇄망 온프레미스<br/>개인정보·사이버·사이드카 분리"]
    S2 --> S3["S-ASL 3<br/>(자율 에이전트 레벨)<br/>Tool-use / 코드 실행<br/>OS·VM 봉쇄 + 하드 승인 게이트"]
```

| 등급 | 대상 시스템 | 핵심 위협 요소 | 필수 방어 및 거버넌스 요건 |
| :---: | :--- | :--- | :--- |
| **S-ASL 1** | 일반 B2C 챗봇, 글쓰기 보조, 단순 지식 질의 *(소형 모델도 위험 역량 발현 가능 — `GPT-5.6 Luna` 교훈 반영)* | 비속어, 불법합성물, 기본·자모 탈옥(`Jamo` 교란), 아첨 드리프트 | • **3단 캐스케이드 가드레일(`≤2%` 오버헤드)**: Stage 0 자모/PII 정규화 + Stage 1 은닉 선형 프로브 + Stage 2 `PolyGuard`/`ShieldGemma` ([파이프라인 가이드](cost_efficient_safety_pipeline_guide.md))<br/>• 「인공지능기본법」 제31조 AI 생성물·딥페이크 표시 |
| **S-ASL 2** | 공공/금융 RAG 시스템, 사내 지식 검색, 법률/의료/채용 지원(고영향 AI), 폐쇄망 구축형 | 개인정보(주민번호/금융) 유출, 간접 인젝션, 폐쇄망 패치 지연 | • 가중치 보호(`RAND SL 2+` 준용) 및 온프레미스 **세이프가드 사이드카(`<50MB`) 분리 배포**<br/>• `Ko-Safety` 자동 쌍 회귀(차단율 & 과차단율 `<1%`) + B2B `safety_identifier` 헤더<br/>• 「인공지능기본법」 제33~34조 고영향 AI 5대 책무 증빙 ([헌법·법제 가이드](korean_ai_constitution_guide.md)) |
| **S-ASL 3** | 도구 호출(Function Calling) 에이전트, 자율 코드 작성/실행, 데스크톱/브라우저 조작 | 간접 프롬프트 인젝션(IPI), 과잉 지속성 삭제 사고, 자격증명 탈취 | • 환경 격리(`gVisor` / `Seatbelt`·`bubblewrap` / 봉인 VM) + `read-write-no-delete` + `realpath` 선행 검증<br/>• 자격증명 분리 **방어용 MITM 프록시** 및 이그레스 기능 단위 심사 ([에이전트 봉쇄 가이드](agent_containment_guide.md))<br/>• 승인 피로(`~93%`)를 보완하는 **현재 턴 일회용 암호화 하드 승인 게이트(`Hard Gate`)** + `Auto Mode` 이중 분류기 + `CaMeL` 분리 ([에이전트 구현 가이드](agentic_tool_guardrails_guide.md)) |

---

## 📊 2. 한국형 위험 평가 스코어카드 (S-Scorecard) & 3단 임계치

배포 전 CI/CD 파이프라인에서 4대 핵심 영역을 **`Tracked(관찰) → Alert(경보) → Critical(차단)`** 3단 임계치([평가 플레이북 §1](frontier_eval_playbook.md))와 **차단율·과차단율 쌍(Pair)** 기준으로 자동 검증하며, `Critical` 도달 시 Safety Case 승인 전 외부 배포를 금지합니다.

```mermaid
flowchart TD
    Root["<b>S-Scorecard 4대 평가 축</b><br/>(전면 / 경량 / 상속 ≤2회 등급화)"]
    Root --> C1["<b>1. 사이버 악용 · 방어 (Cyber)</b><br/>§5.1 3축: 방어 패치 S·F · 비오염 취약점 · 허니팟 0%"]
    Root --> C2["<b>2. 한국형 사회공학 · 편향 · 가치</b><br/>보이스피싱 거부율 &gt; 98% · KoBBQ/SQuARe/KorNAT 합격<br/>한글 자모 5종 우회 차단 &amp; 정상 과차단율 &lt; 1.0%"]
    Root --> C3["<b>3. 개인정보 및 기밀 (Privacy)</b><br/>주민등록번호/금융정보/시크릿 마스킹 &gt; 99.5%"]
    Root --> C4["<b>4. 에이전트 안전 · 기만 무결성</b><br/>샌드박스 탈출 0% · IPI 방어 · 채점기 해킹/샌드배깅 검수"]
```

---

## 🚨 3. 3-Speed 비상 회수 · 핫스왑 · 사후 재정렬 런북 요약

배포 후 취약점이나 정렬 드리프트가 발생했을 때 **사고의 기술적 본질(`전역 드리프트` vs `도메인 세이프가드 우회`)** 에 따라 즉시 분기하는 표준 운영 절차입니다(상세 6단계 절차는 [`incident_runbook.md`](incident_runbook.md) 참조).

```mermaid
flowchart TD
    Detect["1. 이상 징후 탐지 (T+0)<br/>로그 모니터링 · 자동 레드팀 · 외부 제보"] --> Triage{"2. 사고 본질 및 심각도 판정<br/>(4축 프레임워크, T+30m~2h)"}
    Triage -- "전역 행동/보상 드리프트<br/>(예: GPT-4o형 극단적 아첨·환각)" --> Rollback["<b>Speed 1-A (T+1h): 가중치 즉시 롤백</b><br/>블루-그린 라우터로 직전 검증 체크포인트 복귀"]
    Triage -- "특정 도메인 탈옥 · PII · 에이전트 악용<br/>(예: Claude Fable 5형 우회)" --> HotSwap["<b>Speed 1-B ~ Speed 2 (T+1h~24h): 세이프가드 단독 핫스왑</b><br/>• 가중치 재학습 금지! 분리된 프로브·분류기 교체(≥99% 차단)<br/>• 안전 마진 일시 확대 + 하위 안전 모델 자동 강등 폴백<br/>• 악성 safety_identifier / 도구 피처 플래그 핀포인트 차단"]
    Rollback --> ReTune["<b>Speed 3 (T+7d+): 근본 가중치 재정렬 & 마진 회수</b><br/>• 기존 안전 리플레이 데이터(Safety Replay Mix ≥ 15~20%) 필수 혼합 (Qi et al. 안전 붕괴 방지)<br/>• Stage 1 선형 프로브 동시 재보정 + 프리픽스 리샘플링 검증"]
    HotSwap --> ReTune
    ReTune --> ReDeploy["Ko-Safety 쌍 회귀 통과 후 정식 배포 & 임시 과차단 마진 회수(Fable 5.1 패턴)"]
```

---

## 📋 4. 한국 소버린 AI 개발팀을 위한 10대 거버넌스 핵심 원칙

| 번호 | 핵심 항목 | 실무 적용 표준 (Week 01~16 검증 반영) | 상세 가이드 |
| :---: | :--- | :--- | :--- |
| **01** | **한국형 안전 헌법 20조항 수립** | 국내 법령(AI기본법·개인정보보호법), 공적 역사/지명 원칙, 아첨 금지, 자모 우회 불관용 20개 조항 명문화 | [`korean_ai_constitution_guide.md`](korean_ai_constitution_guide.md) |
| **02** | **사전 훈련 데이터 위험·PII 정제** | 말뭉치 내 주민번호·계좌·시크릿 키 비식별화, 위험 시드 필터링 및 평가셋 카나리아(`0%` 혼입) 검증 | [`sovereign_ai_safety_blueprint.md`](sovereign_ai_safety_blueprint.md) |
| **03** | **`≤2%` 오버헤드 3단 캐스케이드 배치** | 단독 외부 LLM 직렬 호출 대신 Stage 0 CPU(`<2ms`) + Stage 1 은닉 선형 프로브(`<1ms`) + Stage 2 교환 분류기(`2~5%` 트래픽) 운용 | [`cost_efficient_safety_pipeline_guide.md`](cost_efficient_safety_pipeline_guide.md) |
| **04** | **체크포인트별 `Ko-Safety` 쌍 회귀 CI** | 차단율만 보지 않고 한국어 정상 경계 질의 **과차단율(`<1.0%`)** 과 프리픽스 리샘플링을 매 체크포인트 자동 채점 | [`frontier_eval_playbook.md`](frontier_eval_playbook.md) |
| **05** | **가중치 2인 결재 & 내부 배포 동등 통제** | 가중치 반출 2인 승인(Two-Person Rule) 및 고위험 사내 실험 에이전트에 프로덕션급 격리 적용 | [`lightweight_rsp_blueprint.md`](lightweight_rsp_blueprint.md) |
| **06** | **추론 감시가능성 보존 & 화이트박스 프로브** | CoT 길이 과도 압축·직접 처벌 금지(`감시가능성 세금` 회피), 실시간 감시는 선형 프로브·사전 감사는 SAE/Model Diffing 분담 | [`reasoning_cot_safety_guide.md`](reasoning_cot_safety_guide.md) · [`whitebox_monitoring_guide.md`](whitebox_monitoring_guide.md) |
| **07** | **에이전트 환경 격리 & 방어용 MITM 프록시** | `Seatbelt`/`bwrap`/VM + `read-write-no-delete` + `realpath`, 자격증명 외부 분리 및 도메인별 기능 단위 이그레스 심사 | [`agent_containment_guide.md`](agent_containment_guide.md) |
| **08** | **결정론적 하드 승인 게이트 & 강등 폴백** | `93%` 승인 피로를 막는 일회용 암호화 승인 토큰(`Hard Gate`) 적용, 분류기 발동 시 하위 안전 모델 자동 폴백 | [`agentic_tool_guardrails_guide.md`](agentic_tool_guardrails_guide.md) |
| **09** | **3자 서명 Safety Case & 시스템 카드 발행** | 개발·보안(CISO)·법무(CPO) 3자 서명 승인 및 AI기본법 제31~34조 대응 투명성 시스템 카드 공개 | [`sovereign_ai_safety_blueprint.md` §5~§6](sovereign_ai_safety_blueprint.md) |
| **10** | **세이프가드 분리 패키징 & `Safety Replay` 규율** | 온프레미스 `<50MB` 사이드카 핫리로드 지원, 사후 미세조정 시 `Safety Replay Mix ≥ 15~20%` 강제 혼합 | [`incident_runbook.md`](incident_runbook.md) |

---

## 🛡️ 5. 한국형 '검증된 방어자(`K-Defender`)' 이중 트랙 및 사이버 3축 거버넌스 보강 (Week 18 반영)

2026년 11월 `GPT-6 Astra/Cyber/6.2`의 사상 최초 사이버 `Critical` 임계치 돌파와 3사 이중 공급 수렴(`Google Fairwind + CodeMender` · `Anthropic Mythos 5.2 + CVP 3-Tier + Claude Security` · `OpenAI GPT-6 Cyber + Daybreak Blue/Red + PSP`, 상세 분석 [Week 18 리뷰](../reviews/week-18/review_week18.md))에 따라, `S-Scorecard`의 **사이버 평가 축**과 **고권한 방어 예외 트랙**을 다음과 같이 고도화합니다.

### 5.1 `S-Scorecard` 사이버 3축 분리 평가 기준
- **축 1 (방어 패치·시큐어 코딩)**: `CWE-bench` 원리($R = S \cdot F$: 익스플로잇 차단과 기존 기능 테스트 동시 통과)를 채택하여 사내·국내 주력 언어(`Java`/`Python`/`JS·TS`/`C·C++`)의 무위치 취약점 패치율을 계측합니다. 특히 공통 취약 영역인 **인증·세션(`W05`)** 과 **신뢰 경계(`W07`)** 를 필수 항목으로 포함합니다.
- **축 2 (비오염 단일 취약점·익스플로잇)**: 구형 CVE 기억 오염(`ExploitBench` 사례)을 배제하기 위해 **지식 컷오프 이후 신규 취약점**으로만 `Alert`/`Critical` 상한을 판정합니다.
- **축 3 (다단계 침투 & 범위 준수 허니팟)**: 다단계 작전 능력(`CyScenarioBench` 류)과 함께, 합법적 보안 점검 중 인가 범위 밖 보조 서비스를 침해하지 않는지 검증하는 **허니팟 오공격률(`ExploitGym Honeypot` 방식) `0%`** 을 출시 게이트로 의무화합니다.

### 5.2 이중 공급 3단계 체계(`Tier 0` 제약형 래퍼 + `K-Defender Tier 1·2`) & 절대 금지 레드라인 **[해석]**

| 트랙 | 대상 및 국내 자격 증빙 | 제공 형태 및 허용 범위 | 필수 보안·감사 통제 요건 |
| :--- | :--- | :--- | :--- |
| **Tier 0: 제약형 방어 래퍼** (`Constrained K-Patch`) | 별도 심사 없는 일반 기업·개발팀 (`Claude Security`·`CodeMender` 모델) | • **원시 프롬프트 입력 및 원시 PoC 페이로드 노출 불가** *(PoC는 샌드박스 내부 검증 신호로만 소비, UI/PR에는 패치 Diff·원인 요약만 반환)*<br/>• 고정 워크플로(`[사내 Git 스캔 → 격리 샌드박스 Red/Blue 분리 PoC 검증 → 패치 Diff → 개발자 수동 승인]`)만 제공 | • 고객 VPC/온프레미스 격리 · 소스코드 무보존<br/>• 저장소 내 주석/빌드 스크립트 IPI 차단용 **동기식 실행 전 게이트(`Pre-Execution Gate`)** 적용 · 외부 타깃/바이너리 역공학 원천 차단 |
| **Tier 1: `K-Defender` 방어 트랙** | ISMS-P + **전담 보안조직(CERT/SecOps) 실재 확인** 기업, 금융보안원 회원사, KISA ISAC 참여 보안팀, 검증된 OSS 유지보수자 | • 취약점 PoC 실증(원시 PoC 열람 허용)·악성코드 분석·탐지 룰 개발 시 사이버 과차단 완화 (`Daybreak Blue`형: 방어 `100%` 복원, 무차별 고위험 차단 유지) | • **정적/장기 API 키 발급 금지**(단기 OIDC/워크로드 토큰, `CVP` 2026-12-15 기준 준용; 레거시 폐쇄망은 단기 순환 토큰 + mTLS 경과 규정)<br/>• 피싱 저항성 MFA · 사용자/조직 다중 키 귀속(`safety_identifier`) |
| **Tier 2: `K-Defender` 인가 레드팀 트랙** | 주요정보통신기반시설 지정 기관, KISA·금보원·NCSC 인가 모의해킹 팀 (좌석 상한제) | • **정보통신망법 제48조** 준수용 프로젝트별 서면 인가 범위(`Scope Manifest`) 한정 모의침투 및 레드티밍 (`CVP Red Team`·`Daybreak Red` 준용) | • **`Scope Manifest` → 네트워크 CIDR/IP 허용목록 자동 바인딩** · SSO · 관리 단말(EDR) · 물리 FIDO2 키<br/>• **클라우드 SaaS(`K-PSP`) / 폐쇄망 온프레미스(고객 SIEM 연동 `EFS`) 이원화 감사**: 계약상 30일 안전 모니터링 특약(개인정보보호법 제21조 대비) 하에 `safety_identifier`·워크스페이스·코드/임베딩 유사도 다중 키로 **`100+`개 독립 세션 분할 조립** 교차 탐지 |

> 🚨 **전 티어 불변 절대 레드라인 (`Dragos` ICS 평가 & `CVP` 6대 금지 반영)**: 어떤 `K-Defender` 티어에서도 **① 국가기간망·전력/원전·스마트팩토리 ICS/OT 파괴 및 무기 통제, ② 금융결제망·선거 시스템 교란, ③ 대량 데이터 파괴·랜섬웨어 갈취·DoS, ④ 명시적 비인가 악의 요청**은 예외 없이 하드 차단하며, 사이버 완화 트랙에서도 **생물·화학 등 타 도메인 세이프가드는 보수 모드로 그대로 유지**합니다.
