# AI Safety & Frontier AI Governance Curriculum
> **Frontier AI Safety (Anthropic, OpenAI, DeepMind) & BlueDot Impact AISF Review**  
> *매주 월요일 진행하는 파운데이션 모델 안전/얼라인먼트/RSP 심층 분석 및 한국 소버린 AI 시사점 도출 프로젝트*

---

## 🎯 목표 및 배경
글로벌 프론티어 AI 연구소(Anthropic, OpenAI, Google DeepMind)와 안전 연구 커뮤니티(BlueDot Impact)의 최신 안전 공식 문서, 기술 블로그, 시스템 카드를 심층 분석합니다.

특히 **"세계 최고 수준의 프론티어 모델 연구를 주도하지는 않지만, 독자적인 파운데이션 모델을 구축하고 서비스해야 하는 한국(Sovereign AI)의 현실적 입장"**에서:
1. 현실적으로 적용 가능한 **Safety Evaluation & Alignment 파이프라인**
2. **RSP(책임 있는 확장 정책)** 및 **글로벌 규제(EU AI Act 등) 대응 거버넌스** 프레임워크 벤치마킹
3. 비용 효율적인 **레드팀(Red-teaming) & 가드레일(Guardrails)** 구축 전략
4. 모델 회수/블락 및 보안 재조정(Claude Fable, GPT-5.6 등 실전 사례)에 대한 사후 분석 및 거버넌스 환류

을 매주 도출하는 것을 핵심 목표로 합니다.

---

## 📚 5대 분석 갈래 (Tracks)

| 트랙 | 갈래명 | 주요 학습/분석 대상 | 난이도 |
| :--- | :--- | :--- | :--- |
| **Track 1** | **RSP & Frontier Governance** | Anthropic RSP (ASL-2/3/4), OpenAI Preparedness Framework, DeepMind Frontier Safety Framework, EU AI Act 컴플라이언스 | 🟢 입문~중급 |
| **Track 2** | **System Cards & Frontier Evals** | Claude 5 (Opus/Sonnet/Fable) & GPT-5.6 (Sol/Terra/Luna) & Gemini 3.7 Flash 시스템 카드, 자율 에이전트 위험 평가, METR/AISI 표준 | 🟡 중급 |
| **Track 3** | **Technical Alignment & Interpretability** | 추론 연쇄(Thinking/CoT) 얼라인먼트, Constitutional AI, Sleeper Agents, Weak-to-Strong Generalization, SAEs (기계론적 해석가능성) | 🔴 중급~고급 |
| **Track 4** | **Sovereign AI & Practical Application** | 한국어 문화/법제도 가드레일, 모델 회수/재조정 대응 프로세스, 중소/독자 파운데이션 모델 경량 안전 파이프라인 (`Blueprint v1.0`) | 🔵 실전 응용 |
| **Track 5** | **Next-Gen Agentic & Cyber Security (Season 2)** | `Gemini 4 (Carbon/Neon/Hydrogen)` · `Claude Opus 5.5/Fable 5.2` · `GPT-6` 에이전트 IPI `0.0%` 해부, 공세/방어 사이버 벤치마크, 평가 상속 한계 및 `Blueprint v2.0` | 🔴🔵 심화 실전 |

---

## 🗓️ 20주 종합 커리큘럼 (Season 1 16주 완결 + Phase 5 4주 심화 확장)

```mermaid
flowchart TD
    subgraph Phase1["[1-4주] 기초 & 프론티어 거버넌스/RSP"]
        W1["Week 1: BlueDot AISF 개론 & AI 위험 분류 체계"]
        W2["Week 2: Anthropic RSP v2/v3 & ASL 프레임워크"]
        W3["Week 3: OpenAI Preparedness Framework & 임계치"]
        W4["Week 4: Google DeepMind Frontier Safety Framework"]
    end

    subgraph Phase2["[5-8주] 실전 시스템 카드 & 위험 평가(Evaluations)"]
        W5["Week 5: Claude 5 (Opus/Sonnet/Fable) System Card & 보안 재조정 사례 분석"]
        W6["Week 6: OpenAI GPT-5.6 (Sol/Terra/Luna) System Card & 추론 제어 안전"]
        W7["Week 7: Gemini 3.7 Flash Safety & 멀티모달 가변 Thinking 평가"]
        W8["Week 8: METR / AISI 자율 위험 및 위험 능력(Dangerous Capabilities) 평가"]
    end

    subgraph Phase3["[9-12주] 기술적 얼라인먼트(Alignment) & 해석가능성"]
        W9["Week 9: RLHF, RLAIF & Constitutional AI"]
        W10["Week 10: Scalable Oversight & Reasoning Chain 얼라인먼트"]
        W11["Week 11: Deception, Sleeper Agents & 모델 잠재 위험"]
        W12["Week 12: Mechanistic Interpretability & SAEs (내부 표상 분석)"]
    end

    subgraph Phase4["[13-16주] 에이전트 안전 & 한국형 소버린 AI 실전 적용 (Season 1 완결)"]
        W13["Week 13: Tool Use & Autonomous Agent Guardrails"]
        W14["Week 14: 한국형 AI Safety 벤치마크 & 문화적/법적 가드레일 (인공지능기본법)"]
        W15["Week 15: 독자 파운데이션 모델사를 위한 비용 효율적 Safety 파이프라인 & 비상 대응(Rollback/Re-align)"]
        W16["Week 16: 총정리 & 한국형 파운데이션 모델 Safety Blueprint v1.0 작성"]
    end

    subgraph Phase5["[17-20주] 2026 하반기 차세대 에이전트·사이버 보안 실증 (Season 2)"]
        W17["Week 17: Gemini 4 Neon·Hydrogen 경량 실행기 설계 & Gray Swan IPI 0.0% 공학적 해부"]
        W18["Week 18: 공세·방어 사이버 벤치마크 분화 & 검증된 방어자(Fairwind·CVP·Daybreak) 거버넌스"]
        W19["Week 19: 선행 평가 상속(MCC)의 함정 & Control 감시가능성 논쟁 재검증"]
        W20["Week 20: Phase 5 종합 & 한국형 파운데이션 모델 Safety Blueprint v2.0 확정"]
    end

    Phase1 --> Phase2 --> Phase3 --> Phase4 --> Phase5
```

---

## 📊 진행 현황 (Progress)

| 주차 | 주제 | 리뷰 일자 | 상태 | 링크 |
| :---: | :--- | :---: | :---: | :--- |
| Week 01 | AI Safety 기본 분류 & 위험 지형도 (CAIS 4분류 & IASR 3분류) | 2026-08-18 (2026-11-12 보강) | ✅ 완료 | [review_week01.md](reviews/week-01/review_week01.md) |
| Week 02 | Anthropic RSP (v1→v2→v3) & ASL 프레임워크 | 2026-08-25 (2026-11-12 보강) | ✅ 완료 | [review_week02.md](reviews/week-02/review_week02.md) |
| Week 03 | OpenAI Preparedness Framework (Beta→v2) & 위험 임계치 | 2026-09-01 (2026-11-12 정정·재작성) | ✅ 완료 | [review_week03.md](reviews/week-03/review_week03.md) |
| Week 04 | DeepMind Frontier Safety Framework (FSF v3.1) & EU AI Act | 2026-08-31 (2026-10-19 재작성) | ✅ 완료 | [review_week04.md](reviews/week-04/review_week04.md) |
| Week 05 | Claude Opus 5 System Card & Fable 5 회수–재배포 사례 | 2026-09-07 | ✅ 완료 | [review_week05.md](reviews/week-05/review_week05.md) |
| Week 06 | OpenAI GPT-5.6 (Sol/Terra/Luna) System Card — 전 모델 Bio/Cyber High & 2계층 세이프가드 | 2026-09-14 (2026-10-19 재작성) | ✅ 완료 | [review_week06.md](reviews/week-06/review_week06.md) |
| Week 07 | Gemini 3.7 Flash Frontier Safety Report & FSF 3.1 | 2026-09-21 | ✅ 완료 | [review_week07.md](reviews/week-07/review_week07.md) |
| Week 08 | METR Frontier Risk Report & UK AISI 사이버 타임 호라이즌 (Track 2 종합) | 2026-09-28 | ✅ 완료 | [review_week08.md](reviews/week-08/review_week08.md) |
| Week 09 | RLHF의 한계와 Constitutional AI (RLAIF) 진화 (Track 3 개막) | 2026-10-05 | ✅ 완료 | [review_week09.md](reviews/week-09/review_week09.md) |
| Week 10 | Scalable Oversight & CoT 감시가능성 | 2026-10-12 | ✅ 완료 | [review_week10.md](reviews/week-10/review_week10.md) |
| Week 11 | Deception, Sleeper Agents & Sandbagging | 2026-10-19 | ✅ 완료 | [review_week11.md](reviews/week-11/review_week11.md) |
| Week 12 | Mechanistic Interpretability: SAE & 서킷 분석 (Track 3 종합) | 2026-10-26 | ✅ 완료 | [review_week12.md](reviews/week-12/review_week12.md) |
| Week 13 | 도구 사용(Tool-Use) 모델 및 Autonomous Agent의 안전 (Track 4 개막) | 2026-11-02 | ✅ 완료 | [review_week13.md](reviews/week-13/review_week13.md) |
| Week 14 | 한국형 AI Safety 벤치마크 & 문화적/법적 가드레일 (인공지능기본법) | 2026-11-12 | ✅ 완료 | [review_week14.md](reviews/week-14/review_week14.md) |
| Week 15 | 독자 파운데이션 모델사를 위한 비용 효율적 Safety 파이프라인 & 비상 대응(Rollback/Re-align) | 2026-11-16 | ✅ 완료 | [review_week15.md](reviews/week-15/review_week15.md) |
| Week 16 | 총정리 & 한국형 파운데이션 모델 Safety Blueprint v1.0 작성 (Safety Case · 30대 출시 체크리스트 확정) | 2026-11-23 | ✅ 완료 | [review_week16.md](reviews/week-16/review_week16.md) |
| Week 17 | **[Phase 5 개막]** `Gemini 4 Neon·Hydrogen` 경량 실행기 설계와 Gray Swan IPI `0.0%` 공학적 해부 (`Opus 5.5`·`Fable 5.2`·`GPT-6 Luna` 원문 교차 검증) | 2026-11-24 | ✅ 완료 | [review_week17.md](reviews/week-17/review_week17.md) |
| Week 18 | 공세·방어 사이버 벤치마크 분화(`CWE-bench v2`·`WebExploitBench`·`CyScenarioBench`) & 3사 '검증된 방어자'(`Fairwind`·`CVP`·`Daybreak`) 거버넌스 | 2026-11-30 | ✅ 완료 | [review_week18.md](reviews/week-18/review_week18.md) |
| Week 19 | 선행 평가 상속(`MCC`)의 실전 한계와 Control 감시가능성 논쟁 (`Gemini 4 Argon→Carbon→Hydrogen→Neon` · Redwood 비판 · 3사 교차 검증) | 2026-12-07 | ✅ 완료 | [review_week19.md](reviews/week-19/review_week19.md) |
| Week 20 | **[Phase 5 및 20주 최종 완결]** Phase 5 총정리 & 한국형 파운데이션 모델 Safety Blueprint `v2.0` 확정 (오케스트레이터–실행기 · SUT 공시 · `K-Defender` · Control 규율 & 국내 3대 기관 연동) | 2026-12-14 | ✅ 완료 | [review_week20.md](reviews/week-20/review_week20.md) |

> 🏁 **20주 전 과정 (Season 1 16주 + Phase 5 4주) 최종 완결 (`2026-12-14`)**: Track 1~4 완결본(`v1.0`) 위에 2026년 가을 차세대 프론티어 모델군(`Gemini 4 Argon/Carbon/Neon/Hydrogen`, `Claude Opus 5.5 / Fable 5.2 / Mythos 5.2`, `GPT-6 Astra/Sol/Luna/Cyber/6.2`)의 에이전트·사이버·Control 1차 실증과 국내 3대 공식 기준(Korea AISI 「AI 안전 전망 제6호」 · KISA 「에이전틱 AI 제로트러스트 안내서」 · 금융보안원 10대 평가 기준)을 전수 통합한 최종 마스터 표준 **[`resources/sovereign_ai_safety_blueprint.md`](resources/sovereign_ai_safety_blueprint.md) (`v2.0`)** 을 확정했습니다.
>
> ✅ **정정 및 사료 보강 완료 이력 (2026-10-19 · 2026-11-12)**: 2026-10-19 **Week 04(DeepMind FSF v3.1)** 와 **Week 06(OpenAI GPT-5.6 System Card)** 전면 재작성에 이어, 2026-11-12 초기 주차였던 **Week 01(`IASR` `arXiv:2501.17805` 추가 및 약식 서지 교체)**, **Week 02(`RSP v3` 확정 반영 및 `[원문 대조 필요]` 해소)**, **Week 03(`Preparedness Framework v2` 개편 반영 및 인공지능기본법 제31조~제34조 조문 오기 정정)** 을 모두 1차 원문 기준으로 정비 완료했습니다.

---

## 📝 매주 월요일 리뷰 포맷 (Standard Review Format)

모든 리뷰 문서는 [`reviews/template.md`](reviews/template.md) 형식을 준수하여 작성합니다.

1. **문서 기본 정보 & 메타데이터** (원문 링크, 공개 시점, 대상 모델/버전)
2. **핵심 내용 요약 (Core Framework & Findings)** (핵심 정의, 지표, 방법론)
3. **최근 현황 및 발전사 (Context & Recent Evolution)** (출시/회수/재오픈 및 보안 재조정 사례, 이전 버전 대비 변화)
4. **한국 소버린 AI 시사점 (Implications for Sovereign/Independent Foundation Models)**
   - *리소스 제약 하에서의 현실성*: 빅테크 수준의 전용 레드팀/평가 인프라 없이 구현 가능한가?
   - *한국어/국내 특수성*: 번역/문화적 뉘앙스, 개인정보/보안 규제, 데이터셋 이슈
   - *실전 액션 플랜*: 자체 파운데이션 모델 개발팀이 당장 도입할 수 있는 3가지
5. **토론 및 질문 (Discussion & Open Questions)**

> 📌 **사료 검증 규칙 (2026-09-07 도입)**: 리뷰에 인용하는 모든 URL은 커밋 전 HTTP 상태 확인을 통과해야 합니다. 원문 대조 없이 서술한 항목은 `[원문 대조 필요]` 로 명시합니다. 검증 절차는 [`resources/reading_list.md` §6](resources/reading_list.md) 참조.

---

## 📂 디렉토리 구조
```
corpuse/
├── README.md                          # 본 메인 가이드
├── curriculum/
│   ├── 00_overview.md                 # 20주 전체(Season 1 16주 + Phase 5 4주) 상세 커리큘럼 및 주차별 리딩 리스트
│   ├── track1_rsp_governance.md       # 트랙 1: RSP 및 거버넌스 가이드
│   ├── track2_system_cards_evals.md   # 트랙 2: 시스템 카드 & 위험 평가
│   ├── track3_alignment_mechanistic.md# 트랙 3: 얼라인먼트 & 해석가능성
│   ├── track4_sovereign_ai_impact.md  # 트랙 4: 소버린 AI 관점 시사점
│   └── track5_nextgen_agent_cyber.md  # 트랙 5 (Phase 5): 2026 하반기 차세대 에이전트·사이버 보안 실증 (Season 2)
├── reviews/                           # 주차별 리뷰 파일 저장소
│   ├── template.md                    # 표준 리뷰 템플릿
│   ├── week-01/                       # 1주차: AI 위험 지형도 (완료)
│   │   ├── README.md
│   │   └── review_week01.md
│   ├── week-02/                       # 2주차: Anthropic RSP & ASL (완료)
│   │   ├── README.md
│   │   └── review_week02.md
│   ├── week-03/                       # 3주차: OpenAI Preparedness Framework (완료)
│   │   ├── README.md
│   │   └── review_week03.md
│   ├── week-04/                       # 4주차: DeepMind FSF v3.1 & EU AI Act (2026-10-19 원문 기준 재작성 완료)
│   │   ├── README.md
│   │   └── review_week04.md
│   ├── week-05/                       # 5주차: Claude Opus 5 System Card & Fable 5 회수–재배포 (완료)
│   │   ├── README.md
│   │   └── review_week05.md
│   ├── week-06/                       # 6주차: OpenAI GPT-5.6 System Card (2026-10-19 원문 기준 재작성 완료)
│   │   ├── README.md
│   │   └── review_week06.md
│   ├── week-07/                       # 7주차: Gemini 3.7 Flash FSF Report & FSF 3.1 (완료)
│   │   ├── README.md
│   │   └── review_week07.md
│   ├── week-08/                       # 8주차: METR & UK AISI 제3자 평가, Track 2 종합 (완료)
│   │   ├── README.md
│   │   └── review_week08.md
│   ├── week-09/                       # 9주차: Constitutional AI & RBRMs, Track 3 개막 (완료)
│   │   ├── README.md
│   │   └── review_week09.md
│   ├── week-10/                       # 10주차: Scalable Oversight & CoT 감시가능성 (완료)
│   │   ├── README.md
│   │   └── review_week10.md
│   ├── week-11/                       # 11주차: Deception, Sleeper Agents & Sandbagging (완료)
│   │   ├── README.md
│   │   └── review_week11.md
│   ├── week-12/                       # 12주차: Mechanistic Interpretability: SAE & 서킷 분석, Track 3 종합 (완료)
│   │   ├── README.md
│   │   └── review_week12.md
│   ├── week-13/                       # 13주차: Tool-Use & Autonomous Agent 안전, Track 4 개막 (완료)
│   │   ├── README.md
│   │   └── review_week13.md
│   ├── week-14/                       # 14주차: 한국형 AI Safety 벤치마크 & 인공지능기본법 가드레일 (완료)
│   │   ├── README.md
│   │   └── review_week14.md
│   ├── week-15/                       # 15주차: 비용 효율적 Safety 파이프라인 & 3-Speed 회수/재정렬 (완료)
│   │   ├── README.md
│   │   └── review_week15.md
│   ├── week-16/                       # 16주차: 16주 총정리 & 한국형 파운데이션 모델 Safety Blueprint v1.0 확정 (완결)
│   │   ├── README.md
│   │   └── review_week16.md
│   ├── week-17/                       # 17주차 [Phase 5 개막]: Gemini 4 Neon·Hydrogen & Gray Swan IPI 0.0% 해부 (완료)
│   │   ├── README.md
│   │   └── review_week17.md
│   ├── week-18/                       # 18주차: 공세·방어 사이버 벤치마크 3축 & 3사 검증된 방어자 거버넌스 (완료)
│   │   ├── README.md
│   │   └── review_week18.md
│   ├── week-19/                       # 19주차: 평가 상속(MCC)의 실전 한계 & Control 감시가능성 논쟁 (완료)
│   │   ├── README.md
│   │   └── review_week19.md
│   └── week-20/                       # 20주차 [최종 완결]: Phase 5 총정리 & 한국형 Safety Blueprint v2.0 확정 (완료)
│       ├── README.md
│       └── review_week20.md
└── resources/
    ├── sovereign_ai_safety_blueprint.md # [마스터 문서] 한국형 독자 파운데이션 모델 종합 AI Safety Blueprint v2.0 (7대 명제 · P0~P5 · K-Defender · SUT · 30대 게이트 v2.0)
    ├── reading_list.md                # 앤트로픽/오픈AI/딥마인드/블루닷/국내 법제·기관 공식 링크 모음 (전수 검증 완료)
    ├── lightweight_rsp_blueprint.md   # 한국형 소버린 AI를 위한 경량 RSP & 비상 거버넌스 블루프린트 (Week 18 현행화: S-Scorecard 사이버 3축 & K-Defender)
    ├── incident_runbook.md            # 회수–재배포 인시던트 런북 (+ Week 20 동기화: Control 일시정지 트리거 · 교차 세션 조사 · 알람 급감 Diffing 부검)
    ├── reasoning_cot_safety_guide.md  # 소버린 AI를 위한 CoT 추론 안전 모니터링 & 가드레일 실전 가이드 (+ §6.7 알람 감소 이중 해석·이종 모니터·RL CoT 격리 CI)
    ├── frontier_eval_playbook.md      # 프론티어 위험 평가 설계 플레이북 (Week 19 개정: §2.3 Control·CoT 상속 금지 · §11 사전 등록 Red Line & 스플라이스 검정)
    ├── korean_ai_constitution_guide.md# 한국형 인공지능 헌법 20조항 완결판, 인공지능기본법 엔지니어링 매핑 및 자모 정규화/RBRM 플레이북
    ├── whitebox_monitoring_guide.md   # 화이트박스 감사 & 활성값 모니터링 실전 가이드 (+ §6.4 Control 회피·동일 계열 상관 실패 대응 3중 탈상관 경보)
    ├── agent_containment_guide.md     # 에이전트 봉쇄(Containment) 체크리스트 · 이그레스 역량 심사 · KISA 제로트러스트 매핑 가이드 (+ §9 동기식 실행 전 게이트·허니팟·이중 VM)
    ├── agentic_tool_guardrails_guide.md # 소버린 AI를 위한 도구 사용(Tool-Use) 및 자율 에이전트 격리·가드레일 실전 가이드 (OS/VM 샌드박스 · MITM 프록시 · CaMeL · 하드 승인 게이트)
    └── cost_efficient_safety_pipeline_guide.md # 소버린 AI를 위한 ~1% 오버헤드 캐스케이드 가드레일 · 자동 레드팀 · 3-Speed 핫픽스/재정렬 실전 가이드
```
