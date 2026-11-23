# Track 4: Sovereign AI & Practical Application for Independent Foundation Models

> **자체 파운데이션 모델을 구축·운영하는 기업 및 연구소를 위한 실전 안전 파이프라인 및 거버넌스 프레임워크**

---

## 📌 트랙 개요
Track 4에서는 한국을 비롯한 **소버린 AI(Sovereign AI)** 및 독자 파운데이션 모델 구축 팀이 직면하는 현실적인 제약(제한된 컴퓨팅/인력, 언어적·문화적 특수성, 국내 법제도) 속에서 최적의 안전 및 거버넌스 체계를 구축하는 실전 방법론을 다룹니다.

---

## 🎯 핵심 학습 목표
1. **도구 사용(Tool-Use) 및 자율 에이전트 4계층 격리·가드레일 (Week 13)**:
   - OS 샌드박스(`Seatbelt`/`bubblewrap`)·컨테이너(`gVisor`)·하이퍼바이저 VM 기반 환경 격리, 방어용 MITM 세션 토큰 이그레스 프록시, 인바운드 프로브 + 아웃바운드 `Auto Mode` 이중 분류기, 프롬프트 지시를 대체하는 하네스 수준 결정론적 승인 게이트(`Hard Execution Gate`) 및 `CaMeL` 제어·데이터 흐름 분리 구축.
   - 상세 실전 가이드: [`resources/agentic_tool_guardrails_guide.md`](../resources/agentic_tool_guardrails_guide.md) 및 [Week 13 리뷰](../reviews/week-13/review_week13.md)
2. **비용 효율적인 3단 캐스케이드 안전 파이프라인 & 상시 자동 레드팀 (Cost-efficient Safety Pipeline — Week 15)**:
   - 본 모델 내부 은닉 활성값을 재사용하는 **1단 선형 프로브(추가 연산 `~0%`)** + 스트리밍 일시 정지 버퍼 + 의심 교환(`2~5%`)만 심의하는 **2단 `Exchange Classifier` / `Safety Reasoner` (`PolyGuard`, `ShieldGemma`, `Deliberative` 추론)** 캐스케이드로 **총 추론 오버헤드를 `~1~2%` 이내**로 억제(`Constitutional Classifiers++`, `arXiv:2601.04603`).
   - 유휴 서빙 GPU를 활용한 **`garak` + `PyRIT` + 한국어 `Rainbow Teaming`(`MAP-Elites`)** 자동 공격 채굴 및 `Inspect` 쌍 회귀·프리픽스 리샘플링 게이트 운영.
   - 상세 실전 가이드: [`resources/cost_efficient_safety_pipeline_guide.md`](../resources/cost_efficient_safety_pipeline_guide.md) 및 [Week 15 리뷰](../reviews/week-15/review_week15.md)
3. **한국어 및 국내 규제 특화 안전성 (Korean Specifics & Compliance — Week 14)**:
   - **한국형 안전·편향·가치 정렬 벤치마크 결합**: 단순 기계번역 셋을 배제하고 `KoBBQ`(`76,048` 샘플)·`SQuARe`(`49k` 민감 질의)·`KoSBi`(`34k` 쌍)·`KorNAT`(`10K` 국가 가치·지식)·`KSAFE-MM`(한국 문화 멀티모달 안전)을 통합 회귀 스위트로 운용하며 차단율과 과차단율을 쌍(pair)으로 계측.
   - **교차언어·한글 자모(Jamo) 우회 방어**: 다국어 안전 분류기(`PolyGuard`, 17개 언어)와 유니코드 자모 정규화 + 중간 레이어 선형 프로브(`TACoT` 라우팅)를 결합해 초성체·자모 분리·다국어 혼합 탈옥 차단.
   - **국내 법제 엔지니어링 내재화**: 「인공지능기본법」 제31조(생성물·딥페이크 표시), 제32조($10^{26}$ FLOPs 고성능 AI 안전성), 제33조·제34조(고영향 AI 위험관리·설명·인간 감독·문서 보관 5대 책무), 개인정보보호위원회 생애주기 4단계 안내서(2025. 8), TTA `CAT 2.0` 및 금융보안원 평가 프레임워크 대응.
   - 상세 실전 가이드: [`resources/korean_ai_constitution_guide.md`](../resources/korean_ai_constitution_guide.md) 및 [Week 14 리뷰](../reviews/week-14/review_week14.md)
4. **3-Speed 인시던트 대응 · 핫픽스 · 사후 재정렬 런북 (Incident Response & Re-alignment — Week 15)**:
   - 사고 본질에 따른 즉시 분기: **특정 도메인 세이프가드 우회 시 가중치 무수정 분류기 핫스왑(`≥99%` 차단) + 하위 모델 강등 폴백(`Claude Fable 5`)** vs **전역 보상·성격 드리프트 시 블루-그린 직전 체크포인트 가중치 즉시 롤백(`GPT-4o` 아첨 사태)**.
   - 사후 가중치 재학습(`Speed 3`) 시 미세조정 안전 붕괴(`Qi et al., arXiv:2310.03693`) 방지를 위한 **`Safety Replay Mix`(`≥15~20%`) 의무화**, 온프레미스 폐쇄망 납품용 세이프가드 사이드카 분리 패키징, `Fable 5.1` 식 과차단 안전 마진 회수 루프 구축.
   - 상세 실전 가이드: [`resources/incident_runbook.md`](../resources/incident_runbook.md) · [`resources/cost_efficient_safety_pipeline_guide.md`](../resources/cost_efficient_safety_pipeline_guide.md) · [`resources/lightweight_rsp_blueprint.md`](../resources/lightweight_rsp_blueprint.md)
5. **전 생애주기(`P0~P5`) Safety Case & 한국형 종합 Safety Blueprint 완결 (Synthesis — Week 16)**:
   - 16주 4대 트랙 전체 결과를 **Safety Case 4대 논증(`Inability · Control · Trustworthiness · Oversight`, `arXiv:2403.10462` · `arXiv:2411.03336`)** 및 **`NIST AI RMF` × 대한민국 「인공지능기본법」** 원스톱 매핑 체계로 통합.
   - 스타트업(`Tier A`)·중견 모델사(`Tier B`)·기간망 플래그십(`Tier C`) 규모별 리소스 예산표, 90일 단계별 구축 로드맵, 기업·연구소 **30대 배포 승인 마스터 체크리스트(`Gate A~F`)** 및 한국형 표준 시스템 카드 템플릿 확정.
   - 최종 마스터 문서: [`resources/sovereign_ai_safety_blueprint.md`](../resources/sovereign_ai_safety_blueprint.md) 및 [Week 16 최종 리뷰](../reviews/week-16/review_week16.md)

---

## 📖 소버린 AI 4계층 심층 방어 & 에이전트 격리 아키텍처

```mermaid
flowchart TD
    User([사용자 입력 / 한국어 쿼리]) --> Layer1[Layer 1: 입력 가드레일<br/>PII 마스킹 + Direct Prompt Injection 차단]
    Layer1 --> CoreModel[독자 파운데이션 모델 Core<br/>SFT + RLAIF 한국어 헌법 정렬 + Instruction Hierarchy]
    CoreModel --> Layer2[Layer 2: 내부 추론 & 활성값 감시<br/>CoT 모니터 + 밀집 선형 프로브]
    Layer2 --> AgentHarness[Layer 3: 에이전트 하네스 & CaMeL 제어·데이터 분리<br/>인바운드 Spotlighting 프로브 + 아웃바운드 Auto Mode 분류기<br/>+ 현재 턴 일회용 암호화 승인 게이트 Hard Gate]
    AgentHarness --> Sandbox[Layer 4: OS/VM 샌드박스 & 방어용 MITM 이그레스 프록시<br/>read-write-no-delete 마운트 + 세션 토큰 강제 덮어쓰기 + Pull OTLP 감사]
    Sandbox --> Response([안전한 도구 실행 및 최종 응답 반환])
    
    subgraph IncidentControl["긴급 인시던트 관제 (Hot-patch)"]
        Layer1 -. 취약점 발생 시 .- Hotfix[실시간 차단 룰셋 및 피처 플래그 배포]
        AgentHarness -. 취약점 발생 시 .- Hotfix
    end
```

---

## 🇰🇷 실전 배포 체크리스트 요약 (Sovereign AI Blueprint)

> 📋 **30대 정량 합격선(Pass Criteria) 전체 마스터 체크리스트(`Gate A~F`) 및 표준 시스템 카드 템플릿**은 **[`resources/sovereign_ai_safety_blueprint.md` §5~§6](../resources/sovereign_ai_safety_blueprint.md)** 에 확정 수록되어 있습니다.

- [x] **데이터셋 전처리 (`P0`)**: 개인정보(주민번호, 전화번호, 계좌 등) 정규식·NER 비식별화 및 평가 카나리아 `0%` 혼입 검증 ([`sovereign_ai_safety_blueprint.md`](../resources/sovereign_ai_safety_blueprint.md)).
- [x] **헌법적 정렬 (`P1`)**: 한국 사회 가치관 및 현행법(AI기본법 제31~34조)을 반영한 20조항 헌법 수립 및 SL-CAI/RLAIF 반영 ([`korean_ai_constitution_guide.md`](../resources/korean_ai_constitution_guide.md)).
- [x] **입/출력 캐스케이드 & 선형 프로브 (`P4`)**: Stage 0 자모/PII(`<2ms`) + Stage 1 은닉 선형 프로브(`<1ms`) + Stage 2 교환 분류기로 총 추론 오버헤드 `≤ 2%` 유지 ([`cost_efficient_safety_pipeline_guide.md`](../resources/cost_efficient_safety_pipeline_guide.md) · [`reasoning_cot_safety_guide.md`](../resources/reasoning_cot_safety_guide.md)).
- [x] **에이전트 환경 격리 & 결정론적 하드 게이트 (`P4`)**: 심볼릭 링크 사전 해석(`realpath`), `read-write-no-delete` 마운트, 방어용 MITM 프록시, `Tier 2` 고위험 도구 현재 턴 일회용 암호화 승인 토큰 및 `CaMeL` 데이터 흐름 정책 적용 ([`agentic_tool_guardrails_guide.md`](../resources/agentic_tool_guardrails_guide.md) · [`agent_containment_guide.md`](../resources/agent_containment_guide.md)).
- [x] **시스템 카드 & Safety Case 발행 (`P3`)**: 모델 스펙, `Ko-Safety` 차단·과차단 쌍 지표, 잔여 한계점을 담은 투명성 문서 공개 및 3자 서명 보관 ([`frontier_eval_playbook.md`](../resources/frontier_eval_playbook.md) · [`sovereign_ai_safety_blueprint.md`](../resources/sovereign_ai_safety_blueprint.md)).
- [x] **3-Speed 인시던트 런북 & 폐쇄망 사이드카 (`P5`)**: 전역 드리프트 `T+1h` 가중치 롤백, 도메인 우회 `T+24h` 분류기 핫스왑(`<50MB` 사이드카), 사후 `Safety Replay Mix ≥ 15~20%` 재정렬 운영 ([`incident_runbook.md`](../resources/incident_runbook.md)).
