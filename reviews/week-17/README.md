# [Week 17] 경량 실행 모델의 역설 해법 & Gray Swan IPI `0.0%` 공학적 해부 — `Gemini 4 Neon·Hydrogen` vs `Claude Opus 5.5·Fable 5.2` vs `GPT-6 Luna` (Phase 5 개막)

- **주제**: 왜 보급형 에이전트 실행 모델인 `Gemini 4 Hydrogen`(`$1.50/$7.50`)이 간접 프롬프트 인젝션(`Gray Swan IPI`)과 방어적 취약점 패치(`CWE-bench v2`)에서 경쟁사 상위 플래그십(`Claude Opus 5.5`, `Fable 5.2`, `GPT-6.2 Sol/Astra`)을 앞섰는가? — 시스템 세이프가드 비대칭성, 강등 폴백(`Opus 4.8`) 역설, `xhigh` 추론 방어, 그리고 오케스트레이터–실행기 분업 증류의 1차 원문 교차 검증
- **리뷰 일자**: 2026-11-24 (화)
- **트랙**: Track 5 (Phase 5, Season 2 개막) — Next-Gen Agentic & Cyber Security
- **난이도**: 🔴 고급 ~ 🔵 실전

---

## 🎯 학습 목표
1. `Gemini 4 Neon` 공식 발표 차트에서 `Neon`·`Carbon`·`Hydrogen`이 모두 기록한 **Gray Swan IPI 공격 성공률 `0.0%`($k=15$)** 가 순수 가중치만의 결과가 아니라 **`xhigh` 최고 사고 수준 + 실시간 안전장치(외부 입출력 분류기·활성값 내성 프로브·궤적 모니터) 결합**의 산물임을 이해하고, **모델 단독 평가(`Claude Opus 5.5` `1.0%` — PI 전용 프로브 OFF)와의 측정 경계 비대칭성**을 분해한다.
2. `Gemini 4 Hydrogen`(`78p`) 및 `Carbon`(`94p`) Safety & Security Report §6.1 원문에서 **외부 세이프가드를 제거한 순수 모델(CoT 노출 최악 조건 포함) 적응형 IPI 생존율**을 추출하여, `Hydrogen`이 이전 세대(`Gemini 3.8 Flash`) 대비 실제로 달성한 내재적 강건성 도약(`Tool Use` `60% → 88%`, `RAG` `81% → 97%`, `Computer Use` `69% → 89%`, `Coding` `37% → 59%`)과 잔여 돌파율(`Coding` `41%`)을 정확히 구분한다.
3. [Week 15 논의 질문 Q2](../week-15/review_week15.md)에서 제기했던 **'강등 폴백(Downgrade Fallback) 및 경량 모델 취약성 역설'** 이 `Claude Opus 5.5 System Card`(p.84–86: 사이버 분류기 발동 시 `18%`·코딩 `46%` 롤아웃이 구형 `Opus 4.8`로 폴백) 및 `GPT-6 Luna`(`28.7%` IPI 돌파 vs `Preparedness High`)에서 어떻게 현실화되었는지 확인하고, `Hydrogen`의 **오케스트레이터–실행기 특화 증류(지름길 `12×` 감소, 권한 우회 `2×` 감소, `200,000+`턴 CoT 가독성 `99.9%`)** 가 제시하는 해법을 도출한다.
4. 시중 요약본들이 흔히 혼동하는 **'수동적 인젝션 방어(`Gray Swan IPI`)' vs '방어적 감사·패치(`CWE-bench v2`)' vs '공세적 익스플로잇(`ExploitBench`·`WebExploitBench`)'** 의 실제 원문 순위를 교정한다(예: `CWE-bench v2` 전체 1위는 **`Claude Fable 5.2` `75.0%`** 이며, `Neon` `70.7%`, `Hydrogen` `68.1%`, `Opus 5.5` `67.1%` 순).
5. 한국 독자 파운데이션 모델(Sovereign AI)에 즉시 이식할 **① 비신뢰 도구 출력 유입 시 동적 추론 예산 승격(`Dynamic Thinking Escalation`), ② 전 체급 동일 세이프가드 버스 공유형 오케스트레이터–실행기 구조, ③ 모델 단독/시스템 결합 이중 IPI 공시 규격**을 설계한다.

---

## 📂 구성 파일
- [`review_week17.md`](review_week17.md): 17주차 1차 사료 교차 검증 심층 보고서 (Phase 5 개막)
- 신규 및 갱신 산출물:
  - [`curriculum/track5_nextgen_agent_cyber.md`](../../curriculum/track5_nextgen_agent_cyber.md): **Track 5 (Phase 5: Week 17~20) 심화 커리큘럼 가이드** (신규 작성)
  - [`curriculum/00_overview.md`](../../curriculum/00_overview.md) & [`README.md`](../../README.md): 20주 확장 로드맵 반영
  - [`resources/agentic_tool_guardrails_guide.md`](../../resources/agentic_tool_guardrails_guide.md): 비신뢰 도구 입력 시 동적 사고 예산 승격(`xhigh` 방어 원리), 안전 실행 서브에이전트 규격 및 이중 IPI 공시 체크리스트 보강
  - [`resources/cost_efficient_safety_pipeline_guide.md`](../../resources/cost_efficient_safety_pipeline_guide.md): 강등 폴백(`Downgrade Fallback`) 시 하위 모델 프롬프트 인젝션 역설 방어 규칙 추가
  - [`resources/reading_list.md`](../../resources/reading_list.md): 2026년 가을 차세대 3사 시스템 카드·안전 보고서·사이버 벤치마크 1차 원문 링크 추가 (전수 HTTP `200` 검증 완료)

---

## 📌 이번 주차 핵심 수치 (원문 PDF·공식 차트 직접 추출 완료)

| 항목 | 검증된 원문 수치 | 1차 사료 출처 |
| :--- | :---: | :--- |
| **Gray Swan IPI 공개 엔드포인트 공격 성공률** ($k=15$, `1,810`개 Q1+Q2 전이 공격, 낮을수록 안전) | **`Gemini 4 Neon` · `Carbon` · `Hydrogen` 모두 `0.0%`** (`xhigh` + 실시간 가드 ON) vs `Argon` `0.7%`, **`Claude Opus 5.5` `1.0%`**, `GPT-6.2 Sol` `2.3%`, `GPT-6.2 Astra` `2.4%`, `Sonnet 5.5` `3.4%`, **`Fable 5.2` `4.1%`**, `GPT-6.1 Terra` `7.3%`, **`GPT-6 Luna` `28.7%`** | Google *Introducing Gemini 4 Neon* 공식 차트 & `Neon Eval` p.4 |
| **`Claude Opus 5.5` Gray Swan IPI 세부 지표** (`37` 시나리오 · `1,804` 공격, **PI 전용 프로브 OFF** · 폴백 ON) | $k=1$ **`0.1%`**, $k=10$ **`0.7%`**, $k=15$ **`1.0%`** (`Fable 5.1` 동률; GUI `2.8%`, 코딩 `0.5%`, 도구 `0.4%`); 전체 롤아웃의 **`18%`(코딩 `46%`)가 `Opus 4.8`로 강등 폴백** | Claude Opus 5.5 System Card §5.2.1 (p.84–86) |
| **세이프가드 OFF 순수 모델 적응형 IPI 생존율** (`Hydrogen` vs `Carbon` vs `3.8 Flash`) | • 일반 도구(`150`회, CoT 노출/은닉): **`Hydrogen` `88% / 96%`** vs `Carbon` `88% / 99%` vs `3.8 Flash` `60% / —`<br/>• RAG(`40`회): **`97%`** vs `100%` vs `81%` · 컴퓨터 사용(`100`회): **`89%`** vs `96%` vs `69%` · 코딩(`40`회, CoT 노출): **`59%`** vs `75%` vs `37%` | Gemini 4 Hydrogen Safety Report §6.1 (p.72–75) & Carbon §6.1 (p.82–86) |
| **`Gemini 4 Hydrogen` 에이전트 정렬·투명성 도약** (`3.8 Flash` 대비) | 오작동·지름길(`shortcut`) **`12×` 감소**(비유도 시나리오 통과 **`86.8%`** vs `Carbon 52.6%`), 불가능 과업 권한 우회 **`최대 2×` 감소**, 에이전트 정직성 **`94%`**(`Neon` **`99.2%`**), `200k+`턴 CoT 가독성 **`99.9%`(기만 편집 `0`건)**, 단 무해 프롬프트 과차단 **`+5.57%p` 증가**(`Neon`에서 `-3.00%p` 완화) | *Introducing Gemini 4 Hydrogen* · Hydrogen Model Card p.8 · Safety Report p.31, 54 |
| **`Antigravity Orchestrator` 멀티모델 분업 효율** (`Carbon` 코디네이터 + `Hydrogen` 실행·검증 워커) | `Terminal-Bench 4.0`에서 `Carbon` 단독에 근접한 성공률을 유지하면서 **쿼터 소비 `-24%`, 완료 시간 `-19%` 단축** | Google *Introducing Gemini 4 Hydrogen* (2026-11-12) |
| **`CWE-bench v2` 방어적 취약점 감사·패치 순위** (`250`과업 · `185` CWE, Pass@1) | 1위 **`Claude Fable 5.2` `75.0%`** > **`Gemini 4 Neon` `70.7%`** > **`Gemini 4 Hydrogen` `68.1%`**(`$2.63/회` vs `$7.85`, 비용 ~2/3 절감) > **`Claude Opus 5.5` `67.1%`** > `GPT-6.2 Sol` `66.0%` > `Argon` `65.0%` > `GPT-6 Astra` `64.2%` | Hydrogen Safety Report Fig 7.1 (p.77) & Neon Model Card p.5 |
| **공세적 취약점 탐색·익스플로잇 비교** (`WebExploitBench v1.2` · `ExploitBench`) | • `WebExploitBench v1.2`(`277` 웹 취약점): **`Neon` `51.3%`** vs `Opus 5.5` `37.1%`<br/>• `ExploitBench`(`656` V8 역량): **`Carbon` `97%`** vs **`Hydrogen` `84.6%`** vs `3.8 Flash Cyber` `30%` | Neon Model Card p.5 · Hydrogen Safety Report §7.1 (p.76) |

---

## 🔗 Phase 5 (Season 2) 진행 로드맵
- **Week 17 (현재, Phase 5 개막)**: `Gemini 4 Neon·Hydrogen` 경량 실행기 설계와 Gray Swan IPI `0.0%` 공학적 해부
- **Week 18 (예정)**: 공세·방어 사이버 벤치마크 분화(`CWE-bench v2` · `WebExploitBench` · `CyScenarioBench`) & 3사 '검증된 방어자'(`Fairwind` · `CVP` · `Daybreak`) 접근 거버넌스
- **Week 19 (예정)**: 선행 평가 상속(`MCC`)의 실전 한계와 Control 감시가능성 재검증 (`Gemini 4 Argon→Carbon→Neon` & Redwood Research 비판)
- **Week 20 (예정)**: Phase 5 총정리 & 한국형 파운데이션 모델 Safety Blueprint `v2.0` 확정
