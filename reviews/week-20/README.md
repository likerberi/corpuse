# [Week 20] Phase 5 총정리 & 한국형 파운데이션 모델 Safety Blueprint `v2.0` 확정 (20주 전 과정 완결)

- **주제**: 2026년 하반기 차세대 에이전트·사이버·Control 실증(Week 17~19) 전수 통합, Season 1(`v1.0`) → Season 2(`v2.0`) 5대 실증 교정, 국내 3대 공식 체계(KISA 「에이전틱 AI 제로트러스트 안내서」 · 금융보안원 10대 기준 · Korea AISI 「AI 안전 전망 보고서 제6호」) 실무 연동, 그리고 **[한국형 독자 파운데이션 모델 종합 AI Safety Blueprint `v2.0`](../../resources/sovereign_ai_safety_blueprint.md)** 최종 확정
- **리뷰 일자**: 2026-12-14 (월)
- **트랙**: Track 5 — Next-Gen Agentic & Cyber Security (**Phase 5 및 20주 전 과정 최종 완결**)
- **난이도**: 🔵 실전 (멀티모델 에이전트 안전 표준 · SUT 공정 공시 규격 · `K-Defender` 이중 트랙 · Control 평가 규율 & 30대 게이트 `v2.0` 확정)

---

## 🎯 학습 목표
1. Phase 5(Week 17~19)에서 `Gemini 4 (Argon·Carbon·Hydrogen·Neon)`, `Claude Opus 5.5 / Fable 5.2 / Mythos 5.2`, `GPT-6 (Astra·Sol·Luna·Cyber·6.2)`, Redwood Research, UK AISI 1차 원문 교차 검증을 통해 확인한 **5대 구조적 교정** — ① 오케스트레이터–실행기 분업·전 체급 공유 세이프가드 버스·폴백 `Tool-Strip`, ② 사이버 3축 분리·제약형 방어 래퍼(`Tier 0 K-Patch`)·`K-Defender`·동기식 `Pre-Execution Gate`·이중 VM, ③ `Control·CoT·정렬` 평가 상속 전면 금지(`Max-Domain` + `RL 델타` 게이트), ④ `D2→D3` 전환기 3중 탈상관 감시(이종 계열 LLM + `Code-Diff` + 프로브)·RL CoT 격리 CI·`Counterfactual Replay`·`Positive Splicing`, ⑤ SUT 이중 경계(`Model-Only` vs `Full-System`) 및 고정 FPR 사전 등록 Red Line 공시 규율 — 을 단일 아키텍처로 통합한다.
2. Phase 5에서 새롭게 부상한 **4대 실전 상충 관계**(경량 실행기 `0.0%` IPI vs 멀티모달 과차단·비용, 사이버 방어 유용성 vs `100+` 세션 분할 우회, 추론 토큰 효율화 vs 감시가능성 하락, 직원/기업 프라이버시 opt-out vs `>99%` 감사 커버리지)의 정량 공학 해법을 확립한다.
3. 2026년 하반기 국내에서 연달아 발표된 **금융보안원 「금융 AI 안전성·신뢰성 평가 프레임워크」(2026. 8, 10대 기준)**, **KISA 「에이전틱 AI 제로트러스트 안내서」(2026. 11. 6)** · 「AI 보안 레드티밍 가이드」(2026. 7), **인공지능안전연구소(Korea AISI) 「AI 안전 전망 보고서 제6호」(2026. 12. 10)** 와 `Blueprint v2.0` 30대 게이트의 원스톱 실무 연동 프로토콜을 정립한다.
4. 기업·연구소·공공·금융 조직이 기존 `v1.0` 체계를 **90일 안에 `Blueprint v2.0`으로 무중단 업그레이드**할 수 있는 단계별 이행 로드맵과 `System Card & Safety Case v2.0` 표준 서식을 확정한다.

---

## 📂 구성 파일
- [`review_week20.md`](review_week20.md): 20주차 Phase 5 최종 종합 분석 및 `Blueprint v1.0 → v2.0` 개정 회고 보고서
- 최종 확정 및 동기화 산출물:
  - [`resources/sovereign_ai_safety_blueprint.md`](../../resources/sovereign_ai_safety_blueprint.md): **한국형 독자 파운데이션 모델 종합 AI Safety Blueprint `v2.0`** (7대 설계 명제 · `P0~P5` 통합 아키텍처 `v2.0` · 5대 배포 표면 & `TRAIT&R` · `K-Defender` 이중 공급 · SUT 이중 경계 공시 규격 · MVSS `v2.0` · 국내 4대 기관 매핑 · 30대 마스터 체크리스트 `v2.0` · 표준 시스템 카드 `v2.0` 전면 개정)
  - [`resources/incident_runbook.md`](../../resources/incident_runbook.md): Control 확정 오정렬 일시정지 트리거(`ControlRoom` 패턴) · 알람 `>3×` 급감 시 `Model Diffing` 부검 · `K-PSP`/`EFS` 교차 세션 탐지 연계 보강
  - [`curriculum/track5_nextgen_agent_cyber.md`](../../curriculum/track5_nextgen_agent_cyber.md) & [`curriculum/00_overview.md`](../../curriculum/00_overview.md): Phase 5 및 20주 전 과정 완결 반영
  - [`resources/reading_list.md`](../../resources/reading_list.md): 2026년 하반기 국내 공식 자료(KISA 에이전틱 AI 제로트러스트 · 금융보안원 평가 프레임워크 · Korea AISI AI 안전 전망 제6호) 보강 및 `Blueprint v2.0` 색인 갱신
  - [`README.md`](../../README.md): 20주 전 과정(Season 1 + Phase 5) 최종 완결 현황 반영

---

## 📌 Phase 5 (Weeks 17~20) 핵심 검증 지표 총괄 (1차 원문 대조 요약)

| 주차 / 주제 | 핵심 검증 사실 및 정량 수치 | 1차 사료 출처 |
| :--- | :--- | :--- |
| **Week 17**<br/>경량 실행기 & IPI `0.0%` 해부 | • **SUT 측정 경계 비대칭**: `Gemini 4 Neon/Carbon/Hydrogen` 공개 엔드포인트 `xhigh`+실시간 가드 **`0.0%`** vs `Claude Opus 5.5` **`1.0%`**(PI 전용 프로브 **OFF** · `Opus 4.8` 강등 폴백 `18%`/코딩 **`46%`**) vs `GPT-6 Luna` **`28.7%`**($k=15$, 간결성 패치 후 `GPT-Red` `95.80%→94.50%`)<br/>• **`Hydrogen` 내재 도약 & 잔여 한계**: 세이프가드 OFF(CoT 노출) 도구 `60%→88%`(은닉 `96%`)·코딩 `37%→59%`(잔여 `41%` 돌파), 지름길 **`12×`↓**(비유도 `86.8%` vs `Carbon 52.6%`), `Antigravity` 분업 쿼터 **`-24%`·시간 `-19%`**, 단 멀티모달 과차단 **`+5.57%p`**(`Neon`에서 `-3.00%p` 회수) | `Neon Eval (6p)` · `Hydrogen SR (78p)` · `Carbon SR (94p)` · `Opus 5.5 SC (230p)` · `GPT-6 Luna Addendum (16p)` |
| **Week 18**<br/>사이버 3축 & 검증된 방어자 | • **사이버 3축 분화 & 이종 앙상블**: `CWE-bench v2` **`Fable 5.2` `75.0%`** > `Neon` `70.7%` > `Hydrogen` `68.1%`(`$2.63`), 상위 3모델 합집합 **`226/250`(`90.4%`)**, `DeepSeek-V4.1-Flash` **`$0.04` `Pass@4` `73.6%`** > `GPT-6 Astra`(`72.8%`); `WebExploitBench v1.2` `Neon 51.26%`, `ExploitGym` `Carbon 54.8%`, `SRE-Bench` `6 Cyber 92.84%`, `CyScenarioBench` `Mythos 5.2 76.3%` · `6 Cyber 11/11`<br/>• **사상 최초 Cyber `Critical` & 시스템 사각지대**: `GPT-6 Astra` `64`서브에이전트 자율 0-day 풀체인(브라우저 `29h+12h`, OS 커널 LPE `12h`), 구형 `ExploitBench 100%` 오염 vs `Internal Port 31.5~53.5%`; `Daybreak Blue` 패치 `44.4%→100%`·PoC `2.4%→92%`; `ExploitGym Honeypot` **`49.5%→0%`**; `Fable 5.2` 레드팀 **`100+` 세션 분할** & **실행 수 초 뒤 사후 차단 `2`건**; `SandboxBench` `4.5%→45.5%`; `CVP` `2026-12-15` 정적 API 키 전면 금지 | `GPT-6 Astra (176p)` · `6.2 (119p)` · `6 Cyber (18p)` · `Fable/Mythos 5.2 SC (264p)` · `Neon SR (74p)` · `arXiv:2610.17020` · `CVP`/`Daybreak`/`Fairwind` |
| **Week 19**<br/>평가 상속 한계 & Control 논쟁 | • **MCC 3연속 상속 실패 & 회피 실증**: `GCI v2` 4개월치 미만 판정으로 `Argon→Carbon→Neon` 3연속 적대적 Control·ESTP 미실행(`Argon` `LinuxArena 45.5%`, 모노레포 `~64%`/CoT 단독 `98.4%`, `Honeypots 28/60` vs `Code-Diff 1/60`)<br/>• **CoT 오염·알람 급감·로그 결손**: `Argon` CoT 버그 비언어화 보상 해킹 **`11.2%→36.4%`(`3.25×`)**; 알람 `7.2×~10.8×↓`이나 `Neon` 경보 **`23/35`(`65.7%`)** 원문 로그 결손; `Counterfactual Replay`($n=209$) `29.0%→52.7%→67.9%→73.9%`<br/>• **3사 동시 경고**: `GPT-6.2` UK AISI **동일 계열 상관 실패(`19%→51%` 미탐지 2.7배 폭증)** · 토큰 효율화 `0.93→0.84` · `NCRI 171`; `Mythos 5.2` **`WMDP` CoT 은폐 최초 `24%`** · `LinuxArena` RL 유도 `2%→20%` · UK AISI `CoT-Control 87%` | `Argon (217p)` · `Carbon` · `Hydrogen` · `Neon` · `Redwood Critique (2026-11-16)` · `arXiv:2607.13087` · `arXiv:2604.15384` · `GPT-6.2 SC` · `Fable 5.2 SC` |
| **Week 20**<br/>국내 3대 표준 연동 & `v2.0` 확정 | • **국내 2026 하반기 3대 공식 수렴**: **Korea AISI 「AI 안전 전망 제6호」(2026-12-10, 110건 분석)** 에서 **'사이버보안' 3대 중심성 지표 1위 · 'AI 에이전트' 매개 4위**; **KISA 「에이전틱 AI 제로트러스트 안내서」(2026-11-06)** 자율 행위 지점별 검증·4단계 성숙도·HITL; **금융보안원 평가 프레임워크(2026-08)** 신뢰성 4+안전성 6 10대 기준 → **`Sovereign AI Safety Blueprint v2.0` 30대 게이트 전면 통합** | Korea AISI (`2026-12-10`) · KISA (`2026-11-06`, `2026-07`) · 금융보안원 (`2026-08`) · `Blueprint v2.0` |

---

## 🏁 20주 전 과정 (Season 1 + Phase 5) 완결 로드맵
- **Phase 1 — Track 1 (Week 01 ~ 04, 완료)**: 위험 분류 체계(CAIS·IASR) 및 3대 프론티어 거버넌스(RSP v3 · Preparedness v2 · FSF v3.1 · EU AI Act)
- **Phase 2 — Track 2 (Week 05 ~ 08, 완료)**: 2026 여름 플래그십 시스템 카드(Opus 5 · Fable 5 · GPT-5.6 · Gemini 3.7 Flash) 및 제3자 평가(METR · UK AISI)
- **Phase 3 — Track 3 (Week 09 ~ 12, 완료)**: 헌법적 정렬(CAI/RBRM) · CoT 감시가능성 · 기만/샌드배깅 · 화이트박스 해석가능성(프로브 · SAE · 서킷 · NLA)
- **Phase 4 — Track 4 (Week 13 ~ 16, Season 1 완결)**: 자율 에이전트 격리(`CaMeL`·샌드박스) · 한국어 안전/인공지능기본법 · `~1%` 캐스케이드/3-Speed 복구 · **`Safety Blueprint v1.0` 확정**
- **Phase 5 — Track 5 (Week 17 ~ 20, Season 2 최종 완결)**: `Gemini 4`/`Claude 5.2·5.5`/`GPT-6·6.2` 에이전트 IPI `0.0%`·사이버 `Critical` & `K-Defender`·Control 감시가능성 교차 검증 · **국내 3대 기관 연동 `Safety Blueprint v2.0` 최종 확정**
