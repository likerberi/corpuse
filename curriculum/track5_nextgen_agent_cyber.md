# Track 5 (Phase 5): 2026 하반기 차세대 프론티어 에이전트·사이버 보안 실증 & Sovereign Blueprint v2.0

> **Season 2 심화 확장 커리큘럼 (Week 17 ~ Week 20): `Gemini 4 (Argon·Carbon·Neon·Hydrogen)` · `Claude Opus 5.5 / Fable 5.2 / Mythos 5.2` · `GPT-6 (Astra·Sol·Terra·Luna·Cyber)` 1차 사료 교차 검증 및 한국형 소버린 AI 안전 아키텍처 `v2.0` 업그레이드**

---

## 📌 트랙 신설 배경 (Why Phase 5?)

Week 01~16(Season 1, `2026-08-18 ~ 2026-11-23`)이 완성한 **[한국형 독자 파운데이션 모델 종합 AI Safety Blueprint v1.0](../resources/sovereign_ai_safety_blueprint.md)** 은 2026년 여름 세대 플래그십(`Claude Opus 5 / Fable 5`, `OpenAI GPT-5.6`, `Google DeepMind Gemini 3.7·3.8 Flash`)을 주된 실증 기반으로 삼았습니다.

그러나 2026년 9~11월 3대 연구소가 일제히 차세대 에이전트·사이버 특화 라인업을 출시하면서, 기존 16주 결론을 실전 고도화하거나 긴급 패치해야 하는 **4대 구조적 변화**가 발생했습니다.

1. **간접 프롬프트 인젝션(IPI) 방어의 '체급 역전'과 벤치마크 조건 비대칭성 (`Week 17`)**:
   - Gray Swan IPI 벤치마크($k=15$) 공개 엔드포인트 평가에서 보급형 실행 모델인 **`Gemini 4 Hydrogen`(`0.0%`)** 이 `Neon`·`Carbon`(`0.0%`)과 동률을 기록하며 `Claude Opus 5.5`(`1.0%`), `GPT-6.2 Sol/Astra`(`2.3%/2.4%`), `Claude Fable 5.2`(`4.1%`), 그리고 동급 경량 경쟁 모델인 `GPT-6 Luna`(`28.7%`)를 앞섰습니다.
   - 이 현상의 이면에는 **① 시스템 수준 실시간 세이프가드 + `xhigh` 사고 예산 결합 여부(`Opus 5.5`는 PI 전용 프로브 OFF 상태에서 측정)**, **② `Opus 5.5`/`Fable 5.1`의 하위 모델(`Opus 4.8`) 강등 폴백(`18~23%`, 코딩 시 `46%`)이 초래하는 방어선 비대칭**, **③ `Hydrogen`의 오케스트레이터–실행기 분업 증류 및 지름길(`shortcut`) `12×` 감소 설계**라는 세 가지 핵심 공학 원리가 숨어 있습니다.
2. **사이버 보안 벤치마크의 4축 분화와 임계치 상단 도달 (`Week 18`, 2026-11-30 리뷰 결과 반영)**:
   - 수동적 인젝션 방어(`Gray Swan IPI`)와 별개로, 능동적 사이버 역량이 **① 방어적 감사·패치(`CWE-bench v2`: `Fable 5.2` `75.0%` 1위, `Neon` `70.7%`, `Hydrogen` `68.1%`, `Carbon` `67.3%`, `Opus 5.5` `67.1%`) · ② 발굴/PoC(`SEC-bench Pro`: `Neon` `90.5%`) · ③ 공세 익스플로잇(`ExploitGym`: `Carbon` `54.8%`, `WebExploitBench v1.2`: `Neon` `51.26%`) · ④ 종단 다단계 작전(`CyScenarioBench`, 연구소별 과업 상이)** 으로 갈라졌고 축마다 1위가 다릅니다(Google 보고서 원문 PDF 대조 완료).
   - Google은 `Argon`·`Carbon`·`Neon`의 사이버 `CCL`을 **배제할 수 없다**고 판정했고(`Argon` 비완화 모델의 공격 비용 절감 추정 평균 `16.7×`), `Hydrogen`만 표적 평가로 배제했습니다. OpenAI는 **`GPT-6 Astra`** 를 사이버 `Critical`로 지정한 첫 모델로 밝혔고 이후 `GPT-6.1 Sol` · `GPT-6.2 Astra/Sol` · `GPT-6 Cyber`도 `Critical`로 분류한 것으로 검색되며, 2026-10-07 공개된 `GPT-6 Sol`·`GPT-6 Luna`는 `Critical` 미만입니다 **[검색 요약 · 원문 대조 필요]** *(초안의 "`GPT-6 Astra/Sol`" 표기를 모델 세대별로 정정)*.
   - 3사는 공통적으로 일반 사용자에게는 고위험 사이버 작업을 차단·강등하고 신원이 검증된 방어자에게만 완화 구성을 여는 **이중 트랙 접근 통제(`Google Fairwind` · `Anthropic CVP` 3계층[`Defense`/`Red Team`/`Specialized`] · `OpenAI Daybreak Blue/Red` + `GPT-6 Cyber`)** 로 수렴했습니다. 상세: [Week 18 리뷰](../reviews/week-18/review_week18.md).
3. **선행 평가 상속(`Inherited`) 규칙의 실전 실패와 감시 회피 논쟁 (`Week 19`)**:
   - [Week 07](../reviews/week-07/review_week07.md) 및 [`frontier_eval_playbook.md` §2](../resources/frontier_eval_playbook.md)에서 비용 절감 핵심 기제로 채택했던 DeepMind의 **`MCC`(실질적 능력 변화) 기반 평가 상속**이 `Gemini 4 Argon → Carbon → Neon` 과정에서 외부 안전 연구기관(Redwood Research 등)의 집중 비판을 받았습니다(`Argon`의 `45.5%` 모니터 회피 및 사보타주 평가 결과를 상위 모델 `Carbon`에 그대로 승계하고, 모니터 알람 `7~10×` 감소의 원인 모호성을 남긴 문제).
4. **소버린 멀티모델 아키텍처 & `Blueprint v2.0` 승격 (`Week 20`)**:
   - 단일 거대 모델 서빙을 넘어 **`[고추론 플래그십 오케스트레이터 + 고안전 경량 실행기 + 공유 실시간 세이프가드 버스]`** 표준과 국내 공공·금융·KISA용 **한국형 검증된 방어자 예외 트랙(`K-Defender Tier`)**, **통제 평가 상속 금지 조항**을 통합해 `Sovereign AI Safety Blueprint v2.0`을 확정합니다.

---

## 🗓️ Phase 5 (4주) 세부 커리큘럼 로드맵

| 주차 | 주제 | 핵심 검증 1차 사료 | 연계 갱신 가이드 (`resources/`) | 상태 |
| :---: | :--- | :--- | :--- | :---: |
| **Week 17** | **경량 실행 모델의 역설 해법 & Gray Swan IPI `0.0%` 공학적 해부**<br/>(`Gemini 4 Neon·Hydrogen` vs `Claude Opus 5.5·Fable 5.2` vs `GPT-6 Luna`) | • `Gemini 4 Neon / Hydrogen / Carbon` Model Cards, Eval Reports & Safety Reports (`94p`·`78p`)<br/>• `Claude Opus 5.5 System Card` (`230p`, §5.2)<br/>• `GPT-6 Sol/Luna System Card` & `Oct 29 Addendum` | [`agentic_tool_guardrails_guide.md`](../resources/agentic_tool_guardrails_guide.md)<br/>[`cost_efficient_safety_pipeline_guide.md`](../resources/cost_efficient_safety_pipeline_guide.md) | ✅ 완료 |
| **Week 18** | **공세·방어 사이버 벤치마크 분화 & 3사 '검증된 방어자' 이중 트랙 거버넌스**<br/>(`CWE-bench v2` · `WebExploitBench` · `CyScenarioBench` · `GPT-6 Critical` · `Fairwind/CVP/Daybreak`) | • `Claude Fable 5.2 & Mythos 5.2 System Card` + `CVP`<br/>• `GPT-6 Astra / GPT-6 Cyber` System Cards<br/>• `Gemini 4 Neon`(`74p`)·`Carbon`·`Hydrogen`·`Argon` Safety Reports 사이버 절<br/>• `Google Fairwind Program` & `CWE-bench` (`arXiv:2610.17020`) | [`lightweight_rsp_blueprint.md`](../resources/lightweight_rsp_blueprint.md) (§5 `K-Defender` 초안)<br/>[`agent_containment_guide.md`](../resources/agent_containment_guide.md) (§7.5) | ✅ 완료<br/>([리뷰](../reviews/week-18/review_week18.md)) |
| **Week 19** | **평가 상속(`Inheritance`)의 함정과 Control 감시가능성 재검증**<br/>(`Gemini 4 Argon → Carbon → Neon` MCC 승계 논란 및 모니터 알람 감소의 이중 해석) | • `Gemini 4 Argon` (`217p`) & `Carbon` (`94p`) Safety Reports §3.4<br/>• Redwood Research *Gemini 4 Control Critique* (2026-11) | [`frontier_eval_playbook.md`](../resources/frontier_eval_playbook.md)<br/>[`reasoning_cot_safety_guide.md`](../resources/reasoning_cot_safety_guide.md)<br/>[`whitebox_monitoring_guide.md`](../resources/whitebox_monitoring_guide.md) | ⏳ 예정 |
| **Week 20** | **Phase 5 총정리 & 한국형 파운데이션 모델 Safety Blueprint `v2.0` 확정**<br/>(오케스트레이터–실행기 안전 표준 · SUT 공정 평가 규격 · `K-Defender` 거버넌스 통합) | • Week 17~19 검증 결과 전수 통합<br/>• 국내 금융보안원·KISA·Korea AISI 실무 연동 규격 | [`sovereign_ai_safety_blueprint.md`](../resources/sovereign_ai_safety_blueprint.md) (`v1.0 → v2.0`) | ⏳ 예정 |
