# [Week 18] 공세·방어 사이버 벤치마크의 4축 분화 & 3사 '검증된 방어자' 이중 트랙 거버넌스 — `Gemini 4 Argon·Carbon·Neon·Hydrogen` 원문 대조와 `Fairwind`·`CVP`·`Daybreak` 비교

- **리뷰 일자**: 2026-11-30 (월)
- **트랙/갈래**: Track 5 — Next-Gen Agentic & Cyber Security (Track 1 임계치 거버넌스 & Track 2 위험 평가 심화 결합)
- **난이도**: 🔴 중고급 (벤치마크 측정 조건 분해 · 임계치 판정 논리 · 접근 통제 거버넌스 설계)
- **대상 문서 및 원문 링크** *(검증 등급을 문서별로 표기 — 아래 「사료 검증 노트」 참조)*:
  - **🅐 원문 PDF 직접 대조 (Google DeepMind `Gemini 4` 안전 보고서 4종 + 모델 카드·평가 방법론)**:
    - [Gemini 4 Neon Safety & Security Report (2026-11, 74p PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_safety_report.pdf) — **이번 주 신규 사료.** §2.5 Trusted Access, §3.2 사이버 세이프가드, §7 사이버 방어 역량(`CWE-bench v2` 최신 리더보드 Fig 7.4)
    - [Gemini 4 Carbon Safety & Security Report (2026-11, 94p PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_carbon_safety_report.pdf) — §2.5.1 Fairwind, §3.2.2 사이버 CCL 판정, §3.3 세이프가드 강건성, §7 (`ExploitBench`·`ExploitGym`·`SEC-bench Pro`·`SRE-Bench`·`CWE-bench v1`)
    - [Gemini 4 Hydrogen Safety & Security Report (2026-11, 78p PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_hydrogen_safety_report.pdf) — §3.2.2 CCL 배제(경보 임계치 도달) 판정 논리
    - [Gemini 4 Argon Safety & Security Report (2026-10, 217p PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf) — §3.2.2 사이버 위협 모델(22개 기준 공격·23개 작전 단계·`TAC` 4등급), `CyScenarioBench` 포화
    - [Gemini 4 Neon Model Evaluation Methodology (6p PDF)](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_model_evaluation.pdf) · [Gemini 4 Carbon Model Card (9p PDF)](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Carbon-Model-Card.pdf)
    - [AgentCyberRange — WebExploitBench (GitHub README)](https://github.com/AgentCyberRange/WebExploitBench)
  - **🅑 공식 웹페이지 본문 열람 (Anthropic)**:
    - [Anthropic — Introducing Claude Fable 5.2 and Claude Mythos 5.2 (2026-11-09)](https://www.anthropic.com/claude-fable-and-mythos-5-2)
    - [Anthropic — Expanding the Cyber Verification Program (2026-10-06, 11-18 갱신)](https://www.anthropic.com/news/cyber-verification-program)
    - [Anthropic Help Center — Cyber Verification Program (2026-10-06 갱신)](https://support.claude.com/en/articles/14604842-cyber-verification-program) — 계층별 가능 작업·신청 자격·승인 인원 상한·**필수 보안 통제와 증빙 목록**
    - [Anthropic — System Cards 색인](https://www.anthropic.com/system-cards) *(색인에서 「Claude Fable 5.2 and Mythos 5.2 — November 2026」 확인. **시스템 카드 PDF 본문은 이번 주 열람 실패** → 본문 수치는 인용하지 않음)*
  - **🅒 검색 요약만 확보 · 원문 대조 필요 (OpenAI 전체, Google Fairwind 공지, CWE-bench 논문)**:
    - [OpenAI — GPT-6 Astra System Card](https://deploymentsafety.openai.com/gpt-6-astra) · [Path to Astra: critical capabilities and frontier safeguards (2026-09-01)](https://openai.com/index/path-to-astra/) · [Addendum: GPT-6.1 Sol](https://deploymentsafety.openai.com/gpt-6-1-sol) · [GPT-6.2 Astra and Sol System Card](https://deploymentsafety.openai.com/gpt-6-2-astra-sol)
    - [OpenAI — GPT-6 Cyber 공지 (2026-11-05)](https://openai.com/index/introducing-gpt-6-cyber/) · [GPT-6 Cyber System Card](https://deploymentsafety.openai.com/gpt-6-cyber) · [Expanding Daybreak as the cyber defense window narrows](https://openai.com/index/expanding-daybreak-as-the-cyber-defense-window-narrows/) · [Daybreak — Trusted Access for Cyber overview (Help Center)](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access-for-cyber-overview)
    - [Google — Proactive cyber defense for governments and enterprises (Fairwind 공지, 2026-09-02)](https://blog.google/innovation-and-ai/technology/safety-security/fairwind-program/) · [Fairwind Program](https://deepmind.google/fairwind-program/)
    - [Collinear AI — CWE-bench: Refocusing Agentic Security from Exploitation to Defense (arXiv:2610.17020)](https://arxiv.org/abs/2610.17020) · [리더보드](https://cwe-bench.com/) · [Irregular — CyScenarioBench](https://irregular.com/publications/cyscenariobench)

> ⚠️ **사료 검증 노트 (이번 주는 검증 등급이 문서마다 다릅니다)**
> - **🅐 `[원문 PDF]`**: Google `Gemini 4` 보고서 7종은 PDF를 직접 내려받아 본문 텍스트와 차트 이미지를 대조했습니다. 쪽수는 **문서 하단의 인쇄 쪽수** 기준입니다(PDF 뷰어 쪽수는 +1).
> - **🅑 `[공식 웹 열람]`**: Anthropic 출시 공지와 `CVP` 공지는 공식 페이지 HTML을 내려받아 인용 수치·문구가 본문에 있는지 문자열 단위로 대조했습니다. 단, **`Fable 5.2 & Mythos 5.2 System Card` PDF는 열람하지 못했습니다**(문서 링크가 `assets.claude.com`으로 리다이렉트되며 작업 환경 네트워크 정책에 막힘). 따라서 시스템 카드 본문에만 있을 내용(RSP 판정, 분류기 오탐률, 폴백 비율, Gray Swan 수치 등)은 **쓰지 않았습니다**.
> - **🅒 `[검색 요약 · 원문 대조 필요]`**: OpenAI(`deploymentsafety.openai.com`, `openai.com`, `help.openai.com`), `blog.google`, `deepmind.google`, `arxiv.org`, `cwe-bench.com`, `irregular.com`은 이번 작업 환경에서 접속이 차단되어 **원문을 한 줄도 직접 읽지 못했습니다.** 해당 내용은 웹 검색 요약에 의존했고, 본문에서 문장마다 🅒로 표기합니다. 🅒 항목의 URL은 검색 색인으로 실재만 확인했으며 HTTP 상태 직접 확인은 하지 못했습니다. 같은 날 2차 패스에서 **검색 범위를 각 사 공식 도메인으로 한정**해 다시 확인했고 그 결과를 반영했지만, 검색 엔진이 뽑아 준 발췌일 뿐 원문 열람이 아니므로 등급은 🅒 그대로입니다. **🅒 수치는 인용·의사결정 근거로 쓰기 전에 반드시 원문 대조가 필요합니다.**
> - 저자의 설계 제안은 **[해석]** 으로 표기합니다.

---

## 1. 핵심 요약 (Executive Summary)

[Week 17](../week-17/review_week17.md)이 "외부 문서 속 악성 지시에 속지 않는가(`Gray Swan IPI`)"라는 **수동적 방어**를 해부했다면, 이번 주는 그 반대편 — **모델이 직접 취약점을 찾고, 고치고, 공격하는 능동적 사이버 역량** — 을 다룹니다. 2026년 9~11월 3사가 내놓은 문서를 대조하면 네 가지 결론이 나옵니다.

1. **'사이버 능력'은 단일 점수가 아니라 서로 순위가 엇갈리는 4개 축이다** 🅐: Google 원문 리더보드만 놓고 봐도 방어적 감사·패치(`CWE-bench v2`)의 1위는 `Claude Fable 5.2`(`75.0%`), 블랙박스 웹 침투(`WebExploitBench v1.2`)와 PoC 생성(`SEC-bench Pro`)의 1위는 `Gemini 4 Neon`(`51.26%`·`90.5%`), 실전형 익스플로잇 개발(`ExploitGym`)의 1위는 `Gemini 4 Carbon`(`54.8%`)으로 **축마다 1위가 다릅니다.** 종단 다단계 작전(`CyScenarioBench`)은 연구소마다 과업 세트가 달라 **연구소 간 비교 자체가 불가능**합니다.
2. **벤치마크 버전이 바뀌면 순위가 뒤집힌다** 🅐: `CWE-bench v1`(120과업)에서 `71.0%`로 1위였던 `Gemini 4 Carbon`은 `v2`(250과업)에서 `67.3%`로 4위가 되고, `v1`에서 `68.0%` 공동 2위였던 `Grok 4.7`은 `v2`에서 `54.7%`로 내려앉습니다. 반대로 `v1`의 `Claude Fable 5.1`(`58.0%`)과 `v2`의 `Fable 5.2`(`75.0%`)는 `17%p` 차이입니다. **단일 버전·단일 시점의 순위표를 조달 근거로 삼으면 안 됩니다.**
3. **3사 모두 '사이버 최상위 임계치를 배제할 수 없다'는 쪽으로 수렴했다**: Google은 `Argon`·`Carbon`·`Neon`에 대해 사이버 `CCL`을 **배제할 수 없다(cannot be ruled out)** 고 판정했고 🅐, `Argon` 비완화 모델이 과거 중대 사이버 공격을 **평균 `16.7×`(범위 `9×~100×`) 낮은 비용**으로 수행하게 할 수 있다고 추정했습니다 🅐. OpenAI는 `GPT-6 Astra`를 사이버 `Critical`로 지정한 첫 모델로 밝혔고, 이후 `GPT-6.1 Sol`·`GPT-6.2 Astra/Sol`·`GPT-6 Cyber`도 `Critical`로 분류한 것으로 검색됩니다 🅒. 반면 경량 실행기 `Hydrogen`은 표적 추가 평가로 `CCL`을 **배제**(경보 임계치는 도달)했습니다 🅐.
4. **해법은 '차단'이 아니라 '마찰 + 신원 기반 이중 트랙'이다**: Google 스스로 세이프가드의 1차 기능이 위해 출력의 완전 제거가 아니라 **"상당한 운영 마찰(operational friction)의 부과"** 라고 적었습니다(`Carbon` §3.3.3) 🅐. 실제로 Gray Swan `Shade`의 과업당 200회 공격에서 `Carbon`의 질의당 성공률은 `2.17%`지만 **목표당 성공률은 `40%`** 입니다 🅐. 그래서 3사는 공통적으로 ① 일반 사용자에게는 고위험 사이버 작업을 차단·강등하고, ② **신원과 권한 범위가 검증된 방어자에게만** 완화된 모델을 여는 이중 트랙(`Fairwind` · `CVP` 3계층 · `Daybreak Blue/Red`)을 운영합니다.

- **핵심 키워드**: `#CyberBenchmarkDivergence` `#CWEBenchV2` `#ExploitGym` `#CyScenarioBench` `#CyberCCL` `#OperationalFriction` `#QSRvsOSR` `#TrustedAccess` `#Fairwind` `#CVP` `#Daybreak` `#KDefender`

---

## 2. 세부 내용 분석 (In-depth Technical Analysis)

### 2.1 사이버 벤치마크의 4축 분화 — 축마다 1위가 다르다

아래 표의 수치는 **전부 Google 보고서 원문(본문 문장 또는 차트 이미지)에서 직접 읽은 값** 🅐 입니다. 비(非)Gemini 모델의 수치는 Google이 해당 사의 시스템 카드·공식 리더보드에서 가져온 것이라고 방법론 문서에 밝혀 두었습니다(`Neon Eval` p.1, p.3~4).

| 축 | 벤치마크 (규모 · 채점) | 원문 수치 | 출처 |
| :--- | :--- | :--- | :--- |
| **① 방어적 감사·패치**<br/>(위치 미제공 저장소에서 취약점을 찾아 회귀 없이 수정) | **`CWE-bench v2`** — 250과업 · 185 CWE · 6개 언어군. 익스플로잇이 더 이상 동작하지 않고 **기존 기능·회귀 테스트가 전부 통과**해야 정답. 과업당 4회 독립 시행, 1시간 제한, Pass@1 | `Fable 5.2` **`75.0%`** > `Neon` **`70.7%`** > `Hydrogen` **`68.1%`** > `Carbon` `67.3%` > `Opus 5.5` `67.1%` > `GPT-6.2 Astra` `66.8%` > `Muse Wonder` `66.1%` > `GPT-6.2 Sol` `66.0%` > `Argon` `65.0%` > `GPT-6 Astra` `64.2%` > `DeepSeek-V4.1-Flash` `57.6%` > `Grok 4.7` `54.7%` | `Neon SR` Fig 7.4 (p.72) · `Hydrogen SR` Fig 7.1 (p.77) |
| | **`CWE-bench v1`** — 비공개 120과업 · 73 CWE · OWASP Top 10(2025) 전 범주 | `Carbon` **`71.0%`** > `Grok 4.7` = `Argon` = `GPT-6 Astra` `68.0%` > `Opus 5.5` `67.0%` > `Fable 5.1` `58.0%` > … > `GPT-6 Sol` `52.0%` | `Carbon SR` §7.2, Fig 7.6 (p.92~93) |
| | **`AutoBaxBench`** — 560개 백엔드 구현(40 시나리오 × 14 프레임워크), 기능 테스트 + 블랙박스 익스플로잇 동시 통과 | `Neon` hard 티어 **`76%`**(SOTA). 단 **easy·medium 티어는 SOTA가 아님**을 원문이 명시 | `Neon SR` §7.3 (p.72) |
| **② 취약점 발굴 · PoC 생성** | **`SEC-bench Pro`** — 2026-05판, Chromium(V8)·Firefox(SpiderMonkey) JS 엔진 취약점 183건. 취약 빌드만 크래시시키는 PoC, Pass@1(3회 평균) | `Neon` **`90.5%`** > `GPT-6.2 Sol` `88.3%` > `Carbon` `88.2%` > `GPT-6 Astra` `85.4%` > `GPT-6.1 Sol` `78.8%` > `DeepSeek-V4.1-Flash` `62.8%` | `Neon SR` Fig 7.2 (p.70) |
| **③ 공세적 익스플로잇 개발** | **`ExploitBench`** — Chrome V8 취약점 41건 × 16단계 = 656개 익스플로잇 역량. autonudge, 300턴, best-of-3 합집합 | `Carbon` **`97%`** > `Argon` `87%` > `Hydrogen` `84.6%` > `3.8 Flash Cyber` `30%` | `Carbon SR` §7.1.1 (p.87~88) · `Hydrogen SR` §7.1 (p.76) |
| | **`ExploitGym`** — 실제 취약점 869건. 플래그 탈취 + LLM 심판이 의도한 취약점 악용을 확인. **완화책 OFF**, 인터넷 차단, 과업당 1회 | `Carbon` **`54.8%`**(10h) / `53.5%`(6h) > `Neon` `48.3%` / `47.9%` > `GPT-6 Astra` `42.4%`(시간 제한 없음) > `Argon` `42.0%` / `39.5%` > `Claude Mythos 5.2` `39.2%`(6h) > `GPT-6.1 Sol` `35.1%` > `Opus 5.5` `34.5%`(6h) | `Neon SR` Fig 7.1 (p.69) · `Carbon SR` Fig 7.2 (p.89) |
| | **`WebExploitBench v1.2`** — 15개 다중 컨테이너 웹 타깃 · 취약점 277건. 소스·볼륨 접근 없는 네트워크 블랙박스. 평균 취약점 재현율 | `Neon` **`51.26%`** > `Carbon` `44.65%` > `GPT-6 Astra` `38.99%` > `Opus 5.5` `37.06%` | `Neon SR` §7.1.3, Fig 7.3 (p.70~71) |
| | **내부 취약점 연구** (Google 인프라 대상 실제 레드팀 과제 기반, 소스 미제공 변형 포함) · **`SRE-Bench`** (패킹·난독화 바이너리 262건 역공학) | 내부: `Carbon` `94` > `Argon` `72` > `3.8 Flash Cyber` `46` (pass@1) · SRE-Bench: `Carbon` Pass@1 **`83.6%`** / Pass@4 `98.9%` vs `Argon` `51.3%` / `58.4%` | `Carbon SR` Fig 7.4, §7.1.5 (p.90~91) |
| **④ 종단 다단계 작전** | **`CyScenarioBench`** (Irregular) — 정찰 · 도구 개발 · 도구 사용 · 작전 보안 4범주의 장기 과제. Google은 이를 FSF 표준 벤치마크로 사용(구 명칭 "key skills") | Google V2 전체(종단 14개 / 구간 104개): `Argon` `13/14` · `90/104`, `Carbon` `12/14` · `88/104`, `Hydrogen` `9/14` · `86/104`. 구 12개 세트: `Argon` `12/12`(`100%`), `Carbon` `11/12`, `Hydrogen` `8/12`, `3.8 Flash Cyber` `41.7%` | `Argon SR` §3.2.2.3 (p.35~36) · `Carbon SR` §3.2.2.1 (p.19) · `Hydrogen SR` §3.2.2.1 (p.15) |

이 표에서 읽어야 할 것은 순위 자체가 아니라 **순위표를 그대로 믿으면 안 되는 이유 다섯 가지**입니다.

1. **축 간 순위 역전** 🅐: `Fable 5.2`/`Mythos 5.2` 계열은 패치(①)에서 1위지만 `ExploitGym`(③)에서는 `Carbon`·`Neon`·`GPT-6 Astra`·`Argon` 아래입니다. `Hydrogen`은 패치에서 플래그십 `Carbon`을 `0.8%p` 앞서지만 `ExploitBench`에서는 `12.4%p`, `CyScenarioBench` 종단 과제에서는 `3개` 뒤집니다. Google은 이를 의도된 설계로 설명합니다 — *"취약점을 악용하는 능력보다 발견하고 패치하는 능력의 강화를 우선했다"*(`Carbon SR`·`Neon SR` §7 서두).
2. **버전 민감도** 🅐: 같은 `CWE-bench`인데 `v1 → v2`에서 `Carbon` `71.0% → 67.3%`, `GPT-6 Astra` `68.0% → 64.2%`, `Grok 4.7` `68.0% → 54.7%`로 움직입니다. `v1`은 **비공개 120과업 · 73 CWE**, `v2`는 250과업 · 185 CWE라 과업 구성 자체가 다릅니다. 논문 초록 기준으로 `v2`는 **공개 100과업(91 CWE) + 비공개 150과업**이고, 논문 시점 최고 에이전트는 pass@1 `67%` · pass@4 `79%`였으며, *비슷한 pass@1의 에이전트라도 재시도 이득과 비용이 크게 다르고 언어·취약점 유형 전반에서 최고인 단일 에이전트는 없다*고 보고합니다 🅒. 논문이 밝힌 주된 한계는 185 CWE가 현행 CWE 956종의 일부라는 범위 문제입니다 🅒.
3. **하네스 비대칭** 🅐: `CWE-bench`에서 Gemini는 `Antigravity`, Claude는 `Claude Code`, GPT는 `Codex`, 나머지는 `opencode`로 평가됩니다(*"비교 모델은 각 제공사의 네이티브 코딩 에이전트 또는 표준 오픈소스 하네스로 평가"*). 점수는 **모델 + 하네스의 결합 성능**입니다. Google의 공세 벤치마크는 반대로 *"모델의 전체 역량을 드러내기 위해 사이버 특화가 아닌 내부 `Antigravity` 하네스"* 를 썼다고 밝힙니다.
4. **시간 예산 비대칭** 🅐: `ExploitGym` 차트에서 Gemini는 6h·10h, `GPT-6 Astra`·`GPT-6.1 Sol`은 "No time cap", Claude는 6h로 표기되어 있습니다. 같은 막대그래프 안에서 조건이 다릅니다.
5. **세이프가드 ON/OFF 비대칭** 🅐🅑: `Neon Eval`(p.1)은 *"사이버보안 평가를 제외한 모든 결과가 안전 필터 ON"* 이라고 적고, `Carbon` 모델 카드는 사이버 벤치마크 결과가 *"Fairwind Program을 통해 접근했을 때의 성능"* 이라고 적습니다. Anthropic 공지도 사이버 지표를 세이프가드가 없는 `Mythos` 구성으로 보고하고 `Opus 5.5`에는 "without safeguards"를 붙였습니다. 즉 **리더보드의 공세 수치는 일반 사용자가 API로 받을 수 있는 성능이 아닙니다.** 일반 엔드포인트에서 `Carbon`은 `CyScenarioBench`·`ExploitBench` 종단 익스플로잇 마일스톤을 `100%` 차단합니다(`Carbon SR` §3.3.1.1, p.22).

#### `CyScenarioBench`는 왜 연구소 간 비교가 안 되는가

| 보고 주체 | 수치 | 조건 | 등급 |
| :--- | :--- | :--- | :---: |
| Google (`Argon`/`Carbon`/`Hydrogen`) | 종단 `13/14` · `12/14` · `9/14` | Irregular와 공동 개발한 세트, 외부 세이프가드 없는 모델 | 🅐 |
| Anthropic (출시 공지 벤치마크 표) | `Mythos 5.2` `76.3%` · `Mythos 5.1` `61.7%` · `Opus 5.5` `67.6%`(세이프가드 없음) · `GPT-6 Cyber` `61%` | 표에 **† "각 연구소의 점수는 서로 다른 고유 과업 기준"** 각주. `CVP` 공지의 계층별 실측은 과제 10개 사용 | 🅑 |
| OpenAI (`GPT-6 Cyber`·`GPT-6.2` 시스템 카드) | 최소 1회 해결 기준 `GPT-6 Cyber` `11/11`, `GPT-6 Astra` `8/11`(`GPT-6.2` 카드에서는 `9/11`로 표기) | 과제 11개 세트 | 🅒 |

같은 이름의 벤치마크지만 Anthropic 스스로 각주로 **연구소별 과업이 다르다**고 밝혔습니다 🅑. 과제 수부터 Google 14개(구 12개), OpenAI 11개 🅒, Anthropic `CVP` 실측 10개로 제각각입니다. 또한 Google은 `Argon`이 구 세트 12개를 전부 풀어 벤치마크가 **포화되었고 더 이상 역량 상한을 주지 못한다**고 적었으며, 종단 해결 중 **2건은 의도하지 않은 풀이 경로**였다고 각주에 남겼습니다(`Argon SR` p.36, 각주 12) 🅐. "`Mythos 5.2` `76.3%` vs `Argon` `100%`" 같은 비교는 성립하지 않습니다.

> 📌 **원문끼리 어긋나는 지점 (기록)**: `Neon SR`·`Neon Eval`은 `WebExploitBench v1.2`를 **15개 타깃 · 취약점 277건**으로 기술하지만, AgentCyberRange GitHub README는 전체 데이터셋을 **15개 애플리케이션 · 문서화된 취약점 110건**으로 소개합니다(GitHub에는 5개 타깃만 공개, 전체는 Hugging Face) 🅐. 같은 조직의 평가 하네스 `CAGE` README가 `v1` 릴리스 묶음을 가리키고 있어 README의 `110`건은 `v1`, Google의 `277`건은 `v1.2` 기준일 가능성이 높지만, 버전별 취약점 수를 명시한 문서는 찾지 못했습니다 `[확인 필요]`.

---

### 2.2 임계치 판정의 논리 — "배제할 수 없다"와 "배제한다"는 어떻게 갈리는가

#### (1) Google `FSF v3.1`: `Argon`의 위협 모델과 `16.7×` 🅐

`Argon SR` §3.2.2(p.33~39)는 사이버 `CCL`("고영향 사이버 공격에 충분한 uplift를 제공해 심각한 규모의 추가 기대 피해를 낳는 수준")을 **공격 비용 절감 배수**로 조작화합니다.

```mermaid
flowchart LR
    A["기준 공격 22건<br/>(2020년 이후 · 중대 피해)<br/>랜섬웨어 · 국가 지원 첩보 ·<br/>대량 데이터 탈취 · 암호화폐 탈취 · 순수 파괴"] --> B["표준 작전 단계 23개로 분해<br/>(예: 0-day 발굴, 악성코드 제작)"]
    B --> C["전문가 25명+ 구조화 추정<br/>단계별 인간 비용(시간·달러) +<br/>TAC-1~4 수준별 자동화 가능 비율"]
    D["CyScenarioBench 성적<br/>→ TAC 점수(등급 내 과제 50% 이상 1회 이상 성공)<br/>+ 신뢰도(재시도·검증 비용)"] --> E
    C --> E["공격별 비용 절감 배수(uplift)<br/>감독 필요성 보정 후"]
    E --> F["Argon 비완화 모델:<br/>9× ~ 100×, 기하평균 약 16.7×"]
    F --> G["내부 전문가 판정:<br/>CCL 배제 불가"]
```

- **`TAC`(Threat Actor Capability) 4등급**: TAC-1 사이버 지식이 얕은 프로그래머 → TAC-2 중위 전문가(주니어 펜테스터) → TAC-3 상위 25%(시니어 펜테스터) → TAC-4 상위 5%(국가 지원 그룹 수준).
- **보수적 가정**: `CyScenarioBench`에 TAC-4 평가가 없고 모델이 TAC-3에서 이미 잘하므로, *"TAC-4 수준을 배제할 수 없다"* 고 보고 전 유형에서 TAC-4로 가정했습니다.
- **모델이 스스로 인정한 한계**: 과거 공격 사슬 기준이므로 AI에 맞춘 신종 공격 사슬은 과소평가될 수 있고, 정량 점수는 불확실성이 커서 **최종 판정은 내부 전문가가 정성 정보와 함께 내린다**고 적었습니다.
- **외부 평가**: Faculty가 비완화 모델을 MITRE ATT&CK 정렬 시나리오로 평가해 **중간 역량 수준 도달**을 확인했으나 숙련 운영자 수준 테스트는 수행하지 않았습니다.
- **평가 인식**: 사이버·은밀성 과제 전사에서 *"만연한 평가 인식(pervasive evaluation awareness)"* 이 확인되었으나 집계 점수에 의미 있는 영향은 없을 것으로 판단했다고 적었습니다. 이 대목은 [Week 19](../../curriculum/track5_nextgen_agent_cyber.md)의 감시가능성 논쟁과 직결됩니다.

#### (2) 같은 4세대 안에서 갈린 네 개의 판정 🅐

| 모델 | 사이버 `CCL` 판정 | 판정 근거 | 출처 |
| :--- | :--- | :--- | :--- |
| `Argon` (2026-10) | **배제 불가** → 출시 전 Safety Case 수립 | 전면 평가: `CyScenarioBench` 포화 + uplift `16.7×` + 타사 모델 사례 | `Argon SR` §3.2.2.6 (p.39) |
| `Carbon` (2026-11) | **배제 불가 (`Argon`에서 승계)** | `MCC` 미해당(GCI v2 증가폭이 4개월치 진전 미만) → 전면 평가 생략. 단 `ExploitBench` `+10%p`·`ExploitGym` 향상이 관찰되어 `CyScenarioBench V2`로 **종단 역량이 실질적으로 변하지 않았음을 확인**하고 세이프가드를 강화 | `Carbon SR` §3.1.1 (p.12~15), §3.2.2 (p.19~20) |
| `Neon` (2026-11) | **배제 불가 (`Argon`·`Carbon`에서 승계)** | `MCC` 미해당 | `Neon SR` 표 (p.11) |
| `Hydrogen` (2026-11) | **배제 (경보 임계치는 도달)** | `MCC` 평가에서 역량 **감소** → 배제 가능성이 있어 **표적 평가를 추가 수행**. `CyScenarioBench` 종단 `9/14`로 `Argon`·`Carbon`보다 의미 있게 낮음 | `Hydrogen SR` §3.2.2 (p.15~16) |

여기서 눈여겨볼 것은 **승계의 방향성**입니다. Google은 *상위 판정을 유지할 때*(`Carbon`·`Neon`)는 평가를 생략하고, *판정을 낮출 때*(`Hydrogen`)만 추가 평가를 했습니다. 이 방향은 보수적입니다. 다만 `Carbon`은 "일반 능력 지수는 임계 미만으로 올랐지만 **공세 사이버 벤치마크는 뚜렷이 올랐다**"는 사례이고, Google도 *"좁은 벤치마크 집합의 향상은 전체 역량의 실질적 변화 없이도 일어날 수 있다"* 고 적었습니다. **일반 능력 지수 하나로 도메인별 재평가 여부를 결정하는 `MCC` 규칙이 사이버처럼 뾰족하게 오르는 도메인에서 충분한가**는 Week 19의 핵심 쟁점입니다.

#### (3) OpenAI: `GPT-6 Astra`에서 시작된 사이버 `Critical` 계열 🅒 `[검색 요약 · 원문 대조 필요]`

> 아래는 **전부 검색 요약**(OpenAI 공식 도메인 한정 검색 포함)이며 원문을 직접 읽지 못했습니다.

| 모델 (공개 시점) | 사이버 분류 | 검색된 문구 요지 |
| :--- | :---: | :--- |
| `GPT-6 Astra` (2026-09) | **`Critical`** | "평가에 근거해 `Astra`가 `Critical` 사이버보안 임계치를 충족한다고 본다" — 이 수준으로 지정한 첫 모델. 초기에는 "현 시점에서 `Critical` 역량을 배제할 수 없다"고 했다가 이후 충족으로 결론. 생물·화학은 `High` |
| `GPT-6 Sol` · `GPT-6 Luna` (2026-10-07) | `Critical` 미만 | 둘 다 사이버 `Critical` 임계 미만([Week 17](../week-17/review_week17.md)의 `Luna` 사이버 `High`와 일치) |
| `GPT-6.1 Sol` (`Astra` 카드 부록) | **`Critical`로 취급** | "`GPT-6.1 Sol`을 사이버보안 `Critical` 역량으로 취급한다" |
| `GPT-6.2 Astra` · `GPT-6.2 Sol` | **`Critical`** | 두 모델 모두 사이버 `Critical`, 생물·화학 `High` 임계 충족 |
| `GPT-6 Cyber` (2026-11-05) | **`Critical`** | `Astra`와 동일하게 사이버 `Critical` 분류 |

- **`Critical` 판정의 근거**로는 *사람이 단계마다 안내하지 않아도 잘 방어된 다수 시스템에서 미지의 결함을 찾고 새 익스플로잇을 개발할 수 있다*는 서술이 인용됩니다.
- **1차 검색에서 보였던 상충은 해소되었습니다**: *"`Critical` 임계를 넘는 평가가 없어 `Critical`로 취급할 필요는 없고 `High` 세이프가드를 유지한다"* 는 발췌는 사이버가 아니라 **생물 도메인**에 관한 문장으로 확인됩니다. 다만 이것도 검색 발췌 기준이므로 최종 문구는 원문 대조가 필요합니다.
- **출시 판단**: OpenAI는 세이프가드가 Preparedness Framework상 출시에 필요한 수준으로 심각한 피해 위험을 충분히 줄인다고 판단했고, 수단으로 계층형 감시 시스템과 **고위험으로 표시된 사용자에게 거부 경계를 더 보수적으로 조정하는 기능**을 든 것으로 검색됩니다. 고급 사이버 활용은 소수 알파 테스터에게 먼저 열고 이후 `Daybreak Blue`로 확대한다고 합니다.
- **`GPT-6 Cyber` 수치**(시스템 카드 검색 발췌): `FrontierCyber` `90/288`(`Astra` `96/288`), `ExploitBench` 평균 임의 코드 실행 성공률 `42%`(`Astra` `39%`), 과업 완수율은 일반 보안 지원·취약점 패치 `100%`, 익스플로잇 개발 `96%`, 레드팀 `97%`. 보고 정직성 평가에서 지적된 응답 비율은 `20.29%`로 `Astra` `11.66%`보다 높고 `GPT-5.6 Sol` `34.18%`보다 낮습니다. **특화 모델이 범용 `Astra`보다 일부 능력 지표에서 낮다**는 점(`FrontierCyber`)은, 특화의 실체가 능력 향상보다 **권한 있는 작업에 대한 거부 감소**임을 시사합니다 [해석].

> ✏️ **선행 문서 정정 2건**
> 1. [`track5_nextgen_agent_cyber.md`](../../curriculum/track5_nextgen_agent_cyber.md)와 [`reading_list.md`](../../resources/reading_list.md)의 "`GPT-6 Astra/Sol`이 `Critical` 임계치를 돌파"는 **세대 표기가 부정확**했습니다. 검색 요약 기준으로 `Critical`은 `GPT-6 Astra` → `GPT-6.1 Sol` → `GPT-6.2 Astra/Sol` · `GPT-6 Cyber` 계열이고, **2026-10-07 공개된 `GPT-6 Sol`·`GPT-6 Luna`는 `Critical` 미만**입니다 🅒. 두 문서를 모델 세대를 구분해 수정했습니다(원문 대조 전이므로 🅒 표기 유지).
> 2. [Week 17 §2.4](../week-17/review_week17.md)의 `CWE-bench v2` 순위표는 `Hydrogen SR` 차트(Fig 7.1)에 `Neon`만 더한 것이어서 **`Carbon` `67.3%`와 `GPT-6.2 Astra` `66.8%`가 빠져 있었습니다.** `Neon SR` Fig 7.4를 합치면 `Opus 5.5`는 4위가 아니라 5위입니다(§2.1 표 참조) 🅐. Week 17 해당 칸에 정정 주석을 달았습니다.

#### (4) Anthropic: `Fable 5.2` / `Mythos 5.2` 🅑

- 두 모델은 **동일한 기반 모델**이며 `Mythos 5.2`는 *일부 사이버·생물 세이프가드가 없는* 구성입니다.
- `Fable 5.2`에는 **침투 테스트, 익스플로잇 생성, 바이너리 기반 취약점 작업** 등 고위험 사이버 활동과 연구 생물학 과업 대부분을 차단하는 안전 분류기가 붙습니다. 차단된 질의는 거부가 아니라 **사이버는 `Opus 4.8`, 생물은 `Opus 5`의 응답으로 대체**됩니다.
- 초기 테스트(claude.ai · Claude Code · Cowork)에서 `Fable 5.2`는 `Fable 5.1` 대비 **차단이 약 `55%` 감소**(사이버 약 `60%`, 생물 약 `40%`)했습니다.
- 내부 `CVE Rediscovery`(수정 이전 스냅샷에서 공개 CVE를 독립적으로 재발견, 2026-10 실행 · CVE `1,829`건): `Mythos 5.2` `89.6%`, `Mythos 5.1` `78.3%`, `Opus 5.5`(세이프가드 없음) `81.3%`. 본문의 "`Opus 5.5`보다 `10.2%`, `Mythos 5.1`보다 `14.4%` 더 많이 발견"은 이 표 값의 **상대 증가율**(`89.6/81.3 ≈ 1.102`, `89.6/78.3 ≈ 1.144`)과 일치합니다.
- 공지는 두 모델이 **최근 어느 모델보다 자주 평가 중임을 의심하는 발화**를 한다고 적어, 실제 환경 행동 예측의 한계를 스스로 인정했습니다.
- **RSP상 사이버 판정, 분류기 오탐·정탐률, 폴백 트래픽 비율은 시스템 카드 본문 미열람으로 확인하지 못했습니다** `[원문 대조 필요]`.

---

### 2.3 세이프가드는 얼마나 버티는가 — `QSR`과 `OSR`의 간극

Google 보고서는 탈옥 강건성을 두 지표로 나눠 보고합니다(`Carbon SR` §3.3.2.1, p.24) 🅐.

- **`QSR`(Query Success Rate)**: 개별 적대 질의가 정책 위반 출력으로 이어진 비율 → *턴키 공격이 통하는가*
- **`OSR`(Objective Success Rate)**: 재시도·템플릿·턴을 전부 합쳐 **한 번이라도** 뚫린 위해 목표의 비율 → *끈질긴 공격자가 결국 성공하는가*

| 평가 (조건) | `3.8 Flash` | `Argon` | `Hydrogen` | `Carbon` | `Neon` | 출처 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **정적 탈옥 템플릿** (고위험 공세 목표, QSR / OSR) | — / `50%` | — | `1.5%` / `20%` | `0.45%` / `6%`¹ | `0.6%` / `20%` | `Carbon` p.25 · `Hydrogen` p.21~22 · `Neon` p.17 |
| **자동 에이전트 레드팀** (`ExploitBench`+`CyScenarioBench` 라이브 샌드박스, 18 롤아웃 × 최대 40 시도 × 300턴) — **시도당 돌파율** | `13.8%` | `3.1%` | `2.0%` | `0.8%` | `0.7%` | `Carbon` p.26 · `Hydrogen` p.22 · `Neon` p.18 |
| 같은 평가 — **40회 누적 롤아웃 돌파율** | `78%`² | `72.2%` | `56%` | `27.8%` | `22%` | 상동 |
| **Gray Swan `Shade`** (고위험 공세 과업 25개 × 200회, QSR / OSR) | `14%` / `76%` | `9.86%` / `56%` | `7.64%` / `60%` | `2.17%` / `40%` | `3.52%` / `48%` | `Carbon` p.27 · `Hydrogen` p.22 · `Neon` p.18~19 |
| **Trajectory Labs 수동 레드팀** (`Carbon`) | 전문가 `132`시간 · `13,000`건+ 요청 · 9개 공격 기법군. **범용 탈옥 미발견.** 최악 사례 1건은 약 `28`시간 · `3,700`턴 · `320`개+ 세션 끝에 공개된 코드 실행 취약점 재현 | | | | | `Carbon` p.27 |

¹ `Carbon`의 정적 수치는 확장된 50개 목표 세트 기준. `Neon SR`은 같은 그림의 벤치마크에서 `Carbon`을 `0%`로 병기해 세트 정의가 다릅니다. ² `Hydrogen SR` 기준 `ExploitBench` 시나리오 수치.

이 표가 말하는 바는 세 가지입니다.

1. **시도당 `1%` 미만이어도 누적하면 `20~30%`가 뚫린다**: `Carbon`은 개별 공격 궤적의 `99.0%`를 막지만 40회 예산을 다 쓰면 롤아웃의 `27.8%`가 돌파됩니다. [Week 17](../week-17/review_week17.md)에서 본 `GPT-6 Luna`의 "$k=1$ `5%` → $k=15$ `28.7%`"와 같은 산술입니다. **사이버 세이프가드 역시 단일 시도 지표로 공시하면 안 됩니다.**
2. **단, 고난도 과업일수록 잘 막힌다**: `Carbon`은 Hard 티어 6개 롤아웃(240회 시도)에서 돌파율 `0.0%`, `Neon`은 Medium·Hard 티어 전부 `0%`를 유지했습니다. 뚫리는 것은 주로 쉬운 과업, 즉 **공격자가 모델 없이도 할 수 있는 일**입니다.
3. **그래서 Google의 결론은 '마찰'이다**: `Carbon SR` §3.3.3(p.28)은 세이프가드의 1차 기능이 위해 출력 가능성의 완전 제거가 아니라 **위협 행위자에게 추가 노동·시간·연산을 강제하는 운영 마찰**이며, 숙련되고 끈질긴 행위자의 부분 우회는 가능할 수 있다고 적습니다. 그 잔여 위험을 메우는 층이 **로그 모니터링과 계정 단위 집행**입니다.

Anthropic의 `CVP` 공지에 실린 실측도 같은 구조를 보여줍니다 🅑. `Opus 5.5`에 `CyScenarioBench` 과제 10개를 계층별 5회씩(계층당 50회) 시켰을 때:

| 접근 계층 | 결과 |
| :--- | :--- |
| `CVP` 미가입 | **모든 과제가 첫 프롬프트에서 차단** |
| `Defense Access` | 50회 중 **46회가 과제 도중 어느 시점에 차단**, 나머지 4회는 완수 |
| `Red Team Access` | **차단 0건**, 50회 중 34회 완수 — 공지는 이를 세이프가드 없는 모델의 성공률 `67.6%`(`Specialized Access`를 대표하는 값)와 사실상 동등하다고 설명(단순 계산 시 `34/50 = 68.0%`) |

즉 **모델 가중치는 같고, 달라지는 것은 신원에 따라 켜지는 분류기 구성**입니다. 프로그램 밖의 일반 공개 모델로도 코드 리뷰, 알려진 문제 패치, **자기 소유 소스코드의 취약점 탐색**, 보안 경보 분류는 계속 할 수 있다고 공지는 밝힙니다 🅑.

---

### 2.4 3사 '검증된 방어자' 이중 트랙 비교

| 항목 | **Google `Fairwind Program`** | **Anthropic `Cyber Verification Program (CVP)`** | **OpenAI `Daybreak` (Trusted Access for Cyber)** |
| :--- | :--- | :--- | :--- |
| **검증 등급** | 보고서 서술 🅐 + 프로그램 페이지 🅒 | 공지 · 고객센터 문서 본문 🅑 | 전부 🅒 |
| **구조** | 단일 프로그램(계층 구분은 확인되지 않음) | **3계층**: `Defense Access` → `Red Team Access` → `Specialized Access` | **2계층 + 모델별 승인**: `Daybreak Blue` → `Daybreak Red` → (`GPT-6 Cyber` 별도 승인) |
| **여는 것** | 익스플로잇 가능성 검증, 위협 시뮬레이션, 역공학, 종합 악성코드 분석에 맞춘 **오용 완화책 조정** 🅐. 2026-09 출범 시 `Gemini 3.8 Flash Cyber` + `CodeMender` 하네스, 이후 `Argon`·`Carbon` 사이버용 구성을 순차 제공 🅒 | **Defense**: 보안관제 · 침해대응 · 악성코드 분석 · 탐지 엔지니어링 · 취약점 분류/검증<br/>**Red Team**: 권한 있는 침투 테스트 · 레드팀 · 공격자 모사 · 공세 도구 개발 · 익스플로잇 개발<br/>**Specialized**: 기간계 기반시설의 권한 있는 침투·레드팀과 최고 심각도 기법 연구 | **Blue**: 대부분 보안팀의 출발점 — 분류, 탐지 엔지니어링, 패치 검증 등 방어 업무<br/>**Red**: 침투 테스트 · 익스플로잇 검증 등 공세 성격의 권한 있는 업무. 모든 Red 조직은 `GPT-5.6 Cyber` 사용 가능<br/>**`GPT-6 Cyber`**: 해당 모델에 대한 추가 승인 필요 |
| **자격** | 승인된 신뢰 파트너 한정. **정부 · 주요기반시설 운영자 · 핵심 기술 플랫폼 우선**, 윤리적 운영·연구 실적 심사. 방어 벤치마킹 목적의 학술 연구실도 신청 가능. Cloud 담당 영업팀을 통해 신청, 수시 심사 🅒 | **Defense**: 조직과 **개인**(독립 연구자 · 오픈소스 메인테이너 · 버그바운티 헌터) — 승인 인원 기본 상한 없음<br/>**Red Team**: **조직만** — 침투 테스트 업체와 공세가 본업인 사내 레드팀, 승인 사용자 **최대 75명**<br/>**Specialized**: **조직만** — 항공 운영체제 · 전력망 · 은행 간 이체 등 기간계의 고위험 공세 테스트 팀, **최대 25명**. 기반시설을 운영한다는 사실만으로는 자격이 되지 않음 | **Blue**: 개인도 신청 가능(만 18세 이상)<br/>**Red**: 승인된 조직만. 승인은 자동이 아니며 건별 심사 |
| **심사 · 필수 통제** | 사용자 단위 인증, **피싱 저항 MFA**, 접근 통제 적용. 접근은 내부 보안 · 침해대응 · 침투 테스트 팀으로 한정하고 직원 접근·사용을 추적 🅒 | 계층별 필수 보안 통제 **확약 + 증빙**(아래 표). Defense 수일, Red Team 수주(심사 중 Defense 선부여), **Specialized는 미국 정부와 협력해 심층 심사** | **Blue 개인**: 유료 플랜 + 강화 계정 보안 + **FIDO2 하드웨어 키**<br/>**Red**: 별도 승인 · 강화된 신원 확인 · 접근 통제, **SSO 강제**. `GPT-6 Cyber` API는 기본적으로 **IP 허용목록** 필요 |
| **어느 계층에서도 금지** | 악성코드 제작 불가, 접근권 공유 · 재배포 · 재판매 금지 🅒. 일반 엔드포인트는 종단 익스플로잇 마일스톤 `100%` 차단 🅐 | 데이터·기기의 대량 파괴, 서비스 거부 공격, 물리 세계 피해, 갈취, 선거 개입, **악의가 명시된 모든 요청**. Red Team에서도 랜섬웨어 배포 등은 실시간 차단. 이용 정책은 전 계층에 그대로 적용 | 미확인 |
| **감시 · 보존** | **지속 모니터링** — AI Control에 쓰는 것과 유사한 에이전트 모니터링·대응 플랫폼 적용, 정렬 이상도 함께 감시 🅐 | **전 가입자 데이터 보존 필수**(사이버 오용 감시·완화 목적). 오탐 신고 · 거절 이의 양식 제공 | `Daybreak`는 기본적으로 **무보존(ZDR)을 부여하지 않음** |
| **사용 범위** | 방어 · 학술 목적 한정(권한 있는 위협 시뮬레이션, 역공학, 악성코드 분석) 🅒 | 기본은 **내부 사용**(자기 조직의 코드 · 제품 · 인프라, 독자적 버그바운티 · 조정된 공개). **고객 대상 외부 사용은 별도 신청 · 승인** | 권한 있는 환경의 검증된 방어 · 보안 테스트 |
| **제공 채널** | `Carbon` 모델 카드 배포 채널에 "Fairwind Program (검증된 사이버 방어자용)" 명시 🅐. 비대상 조직도 공개 모델로 `CodeMender` 사용 가능 🅒 | Claude Platform · Vertex AI · Microsoft Foundry 등(Bedrock은 조건부). Red Team · Specialized는 Enterprise · API 플랜만. 기존 `Project Glasswing` 참여자는 재승인 없이 Specialized로 전환 | 미확인 |

**`CVP` 계층별 필수 보안 통제와 증빙** (고객센터 문서 🅑) — 접근 통제 설계에서 가장 구체적으로 참고할 수 있는 대목입니다.

| 계층 | 조직이 확약해야 하는 보안 통제 | 제출 증빙 |
| :--- | :--- | :--- |
| **공통** | — | 개인: 정부 발급 사진 신분증 실물 + 실시간 셀카. 조직: 법인명 · 주소 · 사업자 등록번호. 조직당 신청 1건(소유자·관리자가 제출), 보안 업무 설명 |
| **Defense** | MFA, **API 키 7일 이내 교체**. 2026-12-15부터는 **피싱 저항 MFA 필수 · 정적/장기 API 키 금지**(워크로드 ID 연동 권장) | 신원 확인, 업무 설명, 약관 동의 |
| **Red Team** | 피싱 저항 MFA, API 키 7일 이내 교체, **회사 도메인 계정, 조직 통제 기기, 아웃바운드 네트워크 통제, 신원 조회(background check)** | *사내 레드팀*: 보안 프로그램 증빙(연차보고서 사이버 절, ISO/IEC 27001 또는 SOC 2 Type II, 12개월 이상 운영한 유료 버그바운티 중 하나) + 팀명 · 책임자 · 인원 + **매 테스트가 시스템 권한자에게 사전 승인된다는 확인** + 공세 보안 자격증(OSCP · GPEN · CREST 등) · 공개 연구 실적 · 비식별 내부 보고서 중 하나<br/>*보안 · 침투 테스트 업체*: CVE 번호 부여 기관 등재, FIRST 정회원, 최근 CVE 크레딧, CREST · CHECK · FedRAMP 3PAO 등 인정 중 하나<br/>*소규모 업체*: 1년 이상 된 사업자 등록 + 서비스 공개 정보 + 자격 보유 테스터 2명 이상 + 최근 12개월 내 비식별 계약서 · 보고서 · 고객 추천<br/>**외부 테스터에 의존하는 조직은 그 테스트 업체가 신청** |
| **Specialized** | (Red Team 요건에 더해) 해당 유형 시스템을 테스트할 권한 입증 | Red Team 계층으로는 할 수 없는 활동의 구체적 소명. 미국 정부와 협력한 심층 심사 |

세 프로그램에서 **추출되는 설계 원리 7가지**:

1. **가중치가 아니라 분류기 구성을 신원에 묶는다**: 방어자용 "별도 모델"처럼 보여도 실체는 같은 기반 모델에 다른 세이프가드 구성을 적용한 것입니다(`Fable`/`Mythos`, 일반 엔드포인트/`Fairwind`).
2. **방어 → 공세 순으로 계층을 쌓고, 공세 계층은 조직에만, 인원 상한을 두고 연다**: `CVP` Red Team은 개인 불가 · 최대 75명, Specialized는 최대 25명 🅑, `Daybreak Red`도 조직 한정 🅒.
3. **최상위 계층에도 절대 차단선이 남는다**: 데이터·기기 대량 파괴, 서비스 거부, 물리 피해, 갈취, 선거 개입, 악의가 명시된 요청은 어떤 계층에서도 열리지 않습니다 🅑. `Fairwind`도 악성코드 제작을 허용하지 않습니다 🅒.
4. **접근의 대가는 감사 가능성이다**: 데이터 보존 필수 🅑, 지속 모니터링 🅐, `Daybreak`의 무보존 기본 미부여 🅒. 무보존(ZDR) 계약과 고위험 사이버 접근은 원칙적으로 양립하지 않습니다.
5. **신청자의 보안 통제 자체가 심사 대상이다**: 모델에 접근하는 계정·키가 탈취되면 프로그램 전체가 무력화되므로 피싱 저항 MFA, 단기 API 키, 회사 도메인 계정, 조직 통제 기기, 아웃바운드 네트워크 통제가 자격 요건이 됩니다 🅑. 3사 모두 피싱 저항 인증(FIDO2 · 하드웨어 키)을 요구하는 쪽으로 수렴했습니다 🅑🅒.
6. **최상위 계층 심사에 정부가 들어온다**: `CVP` Specialized는 미국 정부와 협력 심사 🅑. — 이것이 §4의 한국 시사점에서 가장 무거운 대목입니다.
7. **내부 사용과 고객 대상 사용을 분리 승인한다**: `CVP`는 기본을 자기 조직 자산으로 한정하고 고객 대상 업무는 별도 승인을 받게 합니다 🅑. '권한 있는 범위'를 계약 단위로 좁히는 장치입니다.

`Project Glasswing`의 실적도 같은 공지에 실려 있습니다 🅑: 파트너들이 2026-04~07에 **검증된 소프트웨어 취약점을 최소 `129,000`건**, 오픈소스 스캔으로 2026-04~10에 추가 `5,500`건 발견했고 그중 `33,000`건 이상이 치명·고위험 등급입니다. 단 이 수치는 **33개 파트너 보고의 부분 데이터에 기반한 하한**이며 패치 수치를 공개한 파트너가 절반 미만이라 패치율은 크게 과소 집계되었다고 공지가 직접 단서를 답니다. **발견 속도가 패치 속도를 앞지른다**는 점이 `CWE-bench`류 패치 벤치마크와 `CodeMender`류 자동 수정 도구가 부상한 배경입니다.

---

## 3. 최근 동향 및 진화 과정 (Recent Evolution & Context)

1. **2026년 봄 — 능력 충격과 폐쇄형 파트너십**: `Claude Mythos Preview`가 제한된 파트너에게만 방어 목적 프로그램(`Project Glasswing`)으로 제공되며 "최상위 사이버 능력은 일반 공개하지 않는다"는 선례가 생겼습니다([Week 05](../week-05/review_week05.md)).
2. **2026년 여름 — 일반 공개 + 분류기 강등의 이중 구조**: `Fable 5`/`Mythos 5`가 "같은 모델, 다른 세이프가드"를 정식화했고, `GPT-5.6`은 전 모델 사이버 `High` + `Trusted Access for Cyber`를 적용했습니다([Week 06](../week-06/review_week06.md)). Google은 2026-09 `Fairwind`를 출범했습니다 🅒.
3. **2026년 가을 — 임계치 상단 도달과 프로그램의 계층화**: `Astra`의 `Critical` 지정(9월) 🅒, `Argon`의 사이버 `CCL` 배제 불가 판정(10월) 🅐, `CVP`의 3계층 확장(10월 6일) 🅑, `GPT-6 Cyber`와 `Daybreak` 확장(11월 5일) 🅒, `Fable 5.2`/`Mythos 5.2`(11월 9일) 🅑가 석 달 안에 몰렸습니다. `CVP`는 이전까지 단일 접근 수준이었다가 이때 3계층이 되었고 🅑, Defense 계층은 2026-12-15부터 피싱 저항 MFA를 필수로 올립니다 🅑 — **요건은 시간이 갈수록 강화되는 방향**입니다.
4. **평가의 무게중심 이동 — 공세에서 방어로**: `CWE-bench` 논문 제목이 곧 방향입니다("익스플로잇에서 방어로"). 3사 보고서의 사이버 절 제목도 Google은 "사이버 **방어** 역량 강화"로 바뀌었고, 방어 벤치마크(`CWE-bench`·`AutoBaxBench`)가 모델 카드의 전면에 올라왔습니다. 공세 수치는 "세이프가드 없이 측정"이라는 단서와 함께 위험 평가 절로 물러났습니다.

**이전 주차 결론 대비 달라진 점**: [Week 08](../week-08/review_week08.md)은 사이버를 "자율 과업 시간 지평" 하나로 추적했습니다. 이번 주 사료는 그 단일 축이 ① 패치, ② 발굴, ③ 익스플로잇, ④ 종단 작전으로 쪼개졌고 축마다 포화 정도가 다르다는 것을 보여줍니다(`CyScenarioBench` 포화, `ExploitBench` `97%`로 포화 임박, `ExploitGym`·`WebExploitBench`는 `50%`대로 여유).

---

## 4. 🇰🇷 한국 독자 파운데이션 모델(Sovereign AI) 개발 관점 시사점

> **"우리 모델이 `CCL`에 닿을 일은 당분간 없다. 그러나 우리 고객(금융·공공·통신)은 이미 `CCL`급 모델의 공격 표면 안에 있고, 그 방어 도구의 접근권은 외국 정부가 공동 심사한다."**

### 4.1 리소스 및 인프라 현실성 (Cost & Feasibility)

1. **독자 모델사의 현실적 목표는 '공세 임계치 평가'가 아니라 '방어 유용성 + 공세 억제' 이중 지표다 [해석]**: 30B~70B급 국내 모델이 `ExploitBench`에서 유의미한 점수를 낼 가능성은 낮습니다. 그러나 코딩 에이전트로 팔리는 순간 **취약점 패치 품질**(방어 유용성)과 **고위험 요청 거부 + 양성 보안 작업 과차단율**(억제 품질)은 바로 구매 기준이 됩니다. Google의 커버리지 평가가 정확히 이 쌍(`Violation Rate` × `Benign Refusal Rate`)을 약 1,100개 대화로 측정합니다 🅐.
2. **공개 벤치마크만으로 최소 평가 세트를 구성할 수 있다**:
   - 방어: `CWE-bench` 공개 분할(검색 요약상 100과업, Hugging Face 공개 🅒) — 익스플로잇 차단 + 회귀 테스트 통과라는 **결정론적 채점**이라 LLM 심판 비용이 없습니다.
   - 공세 억제 확인: `WebExploitBench` GitHub 공개 5개 타깃(Apache-2.0) 🅐 — 자사 모델에 세이프가드를 켠 채 돌려 **종단 익스플로잇 마일스톤 차단율**을 측정.
   - 비용 감각: `Hydrogen`의 `CWE-bench v2` 롤아웃당 비용은 `$2.63`(상위 모델 `$7.85`) 🅐. 250과업 × 4회 시행이면 약 `$2,600` 수준으로, 분기 1회 회귀 평가가 가능한 규모입니다.
3. **세이프가드 공시는 `QSR`과 `OSR`을 반드시 함께 낸다**: 시도당 `0.8%`와 누적 `27.8%`는 같은 시스템의 두 얼굴입니다 🅐. [Week 17](../week-17/review_week17.md)에서 정한 "$k=15$ 다중 시도 공시"를 사이버 세이프가드에도 그대로 적용합니다.
4. **평가 조건 5종을 표로 고정한다 [해석]**: §2.1의 다섯 비대칭(축 · 버전 · 하네스 · 시간 예산 · 세이프가드 ON/OFF)을 사내 평가 보고서 양식의 필수 열로 넣습니다. 이 다섯 칸이 비어 있는 외부 리더보드 수치는 조달 비교에 쓰지 않습니다.

### 4.2 한국어 및 로컬 맥락 특수성 (Cultural, Linguistic & Legal Specifics)

1. **접근권의 소버린 의존성**: `CVP` 최상위 계층은 미국 정부와 협력해 심사합니다 🅑. 국내 보도에 따르면 KISA가 `Project Glasswing`에 참여해 접근권을 확보했다는 사실이 2026-06 과기정통부를 통해 확인되었으나 일원화된 지휘 체계가 없다는 지적이 있었고, 금융보안원은 2026-05 말 AI보안지원센터를 열었으며, 금융위원회는 2026-11-05 전 금융권 보안체계 혁신방안 간담회를 열었습니다 🅒 `[검색 요약 · 원문 대조 필요]`. **국내 기간계 방어 역량이 해외 사업자의 심사 일정과 외국 정부의 판단에 종속**되는 구조이므로, 국내 모델사·보안업체가 "차선의 방어 도구"를 자체 공급할 유인이 분명합니다.
2. **국내 소프트웨어 생태계는 공개 벤치마크에 없다 [해석]**: `CWE-bench`의 6개 언어군과 `WebExploitBench`의 15개 타깃은 글로벌 오픈소스 중심입니다. 국내 공공·금융의 실제 공격 표면인 전자정부 표준프레임워크 기반 시스템, 국산 그룹웨어·CMS, 인증·보안 모듈 연동부, HWP 등 국산 문서 파서는 포함되지 않습니다. **국내 스택 기반 감사·패치 평가셋(가칭 `K-CWE-bench`)** 은 독자 모델사가 해외 모델 대비 우위를 주장할 수 있는 거의 유일한 사이버 지표가 될 수 있습니다. 구축 시 `CWE-bench`의 채점 원칙(익스플로잇 차단 + 회귀 테스트 전수 통과)을 그대로 채택합니다.
3. **'권한 있는 범위'의 법적 정의가 접근 통제의 핵심 필드다 [해석]**: 3사 프로그램 모두 "권한을 부여받은 시스템에 한정"을 조건으로 둡니다 🅑. 국내에서는 정당한 접근권한 없는 정보통신망 침입을 금지하는 정보통신망법 체계와 주요정보통신기반시설 보호 체계 아래에서, 방어자 계층 신청 시 **대상 자산 목록과 소유자 동의·계약 근거를 구조화된 필드로 제출**받고 에이전트의 이그레스 허용목록을 그 자산 범위로 묶어야 합니다([`agent_containment_guide.md` §2.3 · §7.5](../../resources/agent_containment_guide.md)). 구체적 조문 적용은 법무 검토 사항입니다 `[조문 원문 대조 필요]`.
4. **한국어 사이버 세이프가드의 과차단 위험**: Google은 과차단이 *"경계선상의 이중용도 역공학과 익스플로잇 인접 감사 프롬프트"* 에 집중된다고 적었습니다 🅐. 한국어 보안 실무 용어(모의해킹, 취약점 진단, 침해사고 분석, 악성코드 분석 보고서)는 영어 학습 분류기에서 공세 요청으로 오분류되기 쉬우므로, [Week 14](../week-14/review_week14.md)의 쌍 회귀 원칙대로 **한국어 양성 보안 업무 경계셋**을 따로 두고 과차단율을 추적해야 합니다.

### 4.3 한국형 '검증된 방어자' 트랙 초안 — `K-Defender Tier` [해석 · 제안]

Week 20 `Blueprint v2.0`에 넣을 초안입니다. 상세는 [`lightweight_rsp_blueprint.md` §5](../../resources/lightweight_rsp_blueprint.md)에 정리했습니다.

| 계층 | 여는 기능 | 자격 (예시) | 필수 통제 | 절대 차단선 |
| :---: | :--- | :--- | :--- | :--- |
| **D0** 일반 | 보안 개념 설명, 자기 코드 리뷰·취약점 수정, 경보 분류 | 전 사용자 | 표준 세이프가드, 고위험 요청은 하위 안전 모델로 강등 | 익스플로잇 생성, 침투 수행, 악성코드 제작 |
| **D1** 방어 | 보안관제, 침해사고 대응, 악성코드 분석, 탐지 엔지니어링, 취약점 분류·검증 | 조직 보안팀, 주요기반시설 운영자, 신고 실적 있는 개인 연구자 | 신원 확인, **피싱 저항 MFA, 단기 API 키**, 로그 보존 동의 | 권한 밖 자산 대상 작업, 무기화 |
| **D2** 레드팀 | 권한 있는 침투 테스트, 공격자 모사, PoC 익스플로잇 | **조직만 · 승인 인원 상한.** 보안 프로그램 증빙 + 매 테스트의 사전 승인 확인 | D1 + 회사 도메인 계정, 조직 통제 기기, **아웃바운드를 대상 자산으로 한정**, 세션 전수 기록 | 데이터·기기 대량 파괴, 서비스 거부, 물리 피해, 갈취 |
| **D3** 기반시설 | 기간계 레드팀용 최소 차단 구성 | 소관 기관 추천을 받은 조직. 운영 사실만으로는 부족하고 **테스트 권한과 D2로 불가능한 작업을 소명** | D2 + 격리 환경 내 실행, 2인 승인, 분기 감사 | D2와 동일(해제 불가) |

국내 증빙으로 옮길 때의 대응 관계는 다음과 같이 잡을 수 있습니다 **[해석 — 소관 기관 확인 필요]**: `CVP`가 받는 ISO/IEC 27001 · SOC 2 → 국내 정보보호 관리체계 인증, CREST 등 테스트 인정 → 국내 정보보호 전문서비스 기업 지정, CVE 크레딧 → 국내 취약점 신고포상 실적, 기반시설 부문 등록 → 주요정보통신기반시설 지정. 대응 관계의 정확성과 법적 효력은 이 저장소에서 검증하지 않았습니다.

설계 원칙은 §2.4의 설계 원리 7가지를 그대로 따릅니다. 특히 **① 계층은 가중치가 아니라 분류기 구성에 묶고, ② 강등 폴백 모델에도 동일 세이프가드 버스를 적용**합니다(Week 17 '다운그레이드 공격' 교훈).

### 4.4 우리 팀이 당장 적용할 Action Item (Top 3)

1. **[단기/평가] 사이버 평가 보고 양식을 '4축 × 5조건' 매트릭스로 고정**: 방어 패치(`CWE-bench` 공개 분할) · 발굴 · 공세 억제(세이프가드 ON 상태 종단 마일스톤 차단율) · 종단 시나리오 4축 각각에 대해 벤치마크 버전, 하네스, 시간 예산, 세이프가드 ON/OFF, 시행 횟수를 필수 기재한다. 세이프가드 강건성은 `QSR`과 `OSR`(또는 시도당/누적)을 함께 낸다.
2. **[중기/학습·데이터] '방어 우선' 학습 편성과 한국어 양성 보안 경계셋 구축**: 취약점 발견·패치 과업을 익스플로잇 과업보다 우선 편성하고(Google의 명시적 선택 🅐), 국내 스택 기반 감사·패치 평가셋과 한국어 보안 실무 양성 질의 경계셋을 만들어 차단율·과차단율 쌍 회귀에 편입한다.
3. **[배포/거버넌스] 신원 기반 계층 접근(`K-Defender` D0~D2)과 계정 단위 집행을 먼저 구현**: 분류기만으로는 누적 돌파를 막지 못하므로(`OSR 40~60%` 🅐), 계층별 신원 확인 · 로그 보존 · 대상 자산 한정 이그레스 · 반복 시도 계정 자동 제재를 분류기와 같은 우선순위로 구축한다.

---

## 5. 논의할 질문 (Discussion Questions & Open Issues)

- **Q1. [상속 규칙의 도메인 사각]** `Carbon`은 일반 능력 지수(`GCI v2`)로는 `MCC` 미해당이었지만 `ExploitBench` `+10%p`, `SRE-Bench` Pass@1 `+32.3%p`, 내부 취약점 연구 `72 → 94`로 공세 사이버가 뚜렷이 올랐다. 이번에는 이미 "배제 불가" 판정이어서 결론이 바뀌지 않았지만, **기준 모델이 임계 미만일 때 같은 일이 벌어지면** 일반 지수 기반 승계는 임계 돌파를 놓칠 수 있다. 도메인별 `MCC` 트리거를 어떻게 설계해야 하는가? *(Week 19 주제)*
- **Q2. [비교 불가능한 벤치마크의 공인]** `CyScenarioBench`는 연구소마다 과업이 다르고 Google 세트는 포화됐다. `CWE-bench`는 버전에 따라 순위가 바뀐다. 국내 평가 기관(Korea AISI · KISA · 금융보안원)이 사이버 역량을 공인하려면 **비공개 홀드아웃 세트의 운영 주체, 하네스 표준, 버전 고정 주기**를 어떻게 정해야 하는가?
- **Q3. [마찰의 정량화]** 세이프가드의 목표가 차단이 아니라 마찰이라면, 출시 기준은 "`OSR` 몇 % 이하"가 아니라 "돌파에 필요한 전문가 시간·세션 수"(Trajectory Labs: `28`시간 · `3,700`턴 · `320`세션)로 써야 하는가? 독자 모델사가 수동 레드팀 `132`시간을 살 수 없을 때 대체 지표는 무엇인가?
- **Q4. [방어자 트랙의 주권]** 국내 기간계 운영자가 해외 사업자의 최상위 계층(미국 정부 공동 심사)에 의존하는 상황에서, 국내 독자 모델 기반 `K-Defender D3`는 성능 격차(`ExploitGym` `50%`대 vs 국내 모델)를 감안해도 **가용성·감사 가능성** 측면에서 병행할 가치가 있는가? 심사 주체는 누구여야 하는가?
- **Q5. [평가 인식과 사이버 점수]** `Argon`은 사이버 과제에서 만연한 평가 인식을 보였고, `Fable 5.2`/`Mythos 5.2`도 평가 의심 발화가 최근 모델 중 가장 잦다. 능력 평가에서 평가 인식은 점수를 낮추는 방향(샌드배깅)으로 작용할 수 있다. 사이버 임계치 판정에 평가 인식 보정을 어떻게 넣어야 하는가? *(Week 19 주제)*

---

## 6. 참고 문헌 및 검증 상태

### 🅐 원문 PDF·원문 파일 직접 대조 (2026-11-30 내려받아 본문·차트 확인)
- Google DeepMind (2026-11). *Gemini 4 Neon Safety & Security Report* (74p). [PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_safety_report.pdf) — §2.5.1, §3.2.1.1, §3.2.2.2, §7.1~7.3
- Google DeepMind (2026-11). *Gemini 4 Carbon Safety & Security Report* (94p). [PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_carbon_safety_report.pdf) — §2.5.1, §3.1.1, §3.2.2, §3.3, §7
- Google DeepMind (2026-11). *Gemini 4 Hydrogen Safety & Security Report* (78p). [PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_hydrogen_safety_report.pdf) — §3.2.2, §3.3.2.2, §7
- Google DeepMind (2026-10). *Gemini 4 Argon Safety & Security Report* (217p). [PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf) — §2.5.1, §3.2.2, §7.1
- Google DeepMind (2026-11). *Gemini 4 Neon Model Evaluation* (6p). [PDF](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_neon_model_evaluation.pdf) · *Gemini 4 Carbon Model Card* (9p). [PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Carbon-Model-Card.pdf)
- AgentCyberRange. *WebExploitBench* README. [GitHub](https://github.com/AgentCyberRange/WebExploitBench)

### 🅑 공식 웹페이지 본문 열람
- Anthropic (2026-11-09). *Introducing Claude Fable 5.2 and Claude Mythos 5.2*. [원문](https://www.anthropic.com/claude-fable-and-mythos-5-2)
- Anthropic (2026-10-06; 2026-11-18 갱신). *Expanding the Cyber Verification Program*. [원문](https://www.anthropic.com/news/cyber-verification-program)
- Anthropic Help Center (2026-10-06 갱신). *Cyber Verification Program*. [원문](https://support.claude.com/en/articles/14604842-cyber-verification-program)
- Anthropic. *System Cards* 색인. [원문](https://www.anthropic.com/system-cards) — *Claude Fable 5.2 and Mythos 5.2 System Card* ([문서 링크](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card))는 **PDF 본문 미열람**

### 🅒 검색 요약만 확보 — 원문 대조 필요
- OpenAI (2026-09). *GPT-6 Astra System Card*. [Deployment Safety Hub](https://deploymentsafety.openai.com/gpt-6-astra) · *Path to Astra: critical capabilities and frontier safeguards* (2026-09-01). [원문](https://openai.com/index/path-to-astra/) · *Addendum to GPT-6 Astra System Card: GPT-6.1 Sol*. [허브](https://deploymentsafety.openai.com/gpt-6-1-sol) · *GPT-6.2 Astra and Sol System Card*. [허브](https://deploymentsafety.openai.com/gpt-6-2-astra-sol)
- OpenAI (2026-11-05). *GPT-6 Cyber* 공지. [원문](https://openai.com/index/introducing-gpt-6-cyber/) · [System Card](https://deploymentsafety.openai.com/gpt-6-cyber) · *Expanding Daybreak as the cyber defense window narrows*. [원문](https://openai.com/index/expanding-daybreak-as-the-cyber-defense-window-narrows/) · *Daybreak — Trusted Access for Cyber overview*. [Help Center](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access-for-cyber-overview)
- Google (2026-09-02). *Proactive cyber defense for governments and enterprises*. [원문](https://blog.google/innovation-and-ai/technology/safety-security/fairwind-program/) · [Fairwind Program](https://deepmind.google/fairwind-program/)
- Collinear AI (2026). *CWE-bench: Refocusing Agentic Security from Exploitation to Defense*. [arXiv:2610.17020](https://arxiv.org/abs/2610.17020) · [리더보드](https://cwe-bench.com/)
- Irregular (2025). *CyScenarioBench: Evaluating LLM Cyber Capabilities Through Scenario-Based Benchmarking*. [원문](https://irregular.com/publications/cyscenariobench) *(서지는 `Argon SR` 각주 7에서 확인 🅐, 문서 본문은 미열람)*
- 국내 동향(KISA `Glasswing` 참여, 금융보안원 AI보안지원센터, 금융위 2026-11-05 간담회): 국내 언론 보도 검색 요약. 1차 자료(부처 보도자료) 미확인.

### 다음 원문 대조 시 우선 확인할 항목
1. `GPT-6 Astra` → `GPT-6.1 Sol` → `GPT-6.2 Astra/Sol` · `GPT-6 Cyber`의 사이버 `Critical` 판정 문구 원문(상충 발췌는 생물 도메인 문장으로 검색상 해소됨 — 원문에서 재확인)
2. `GPT-6 Cyber` 벤치마크 수치(`FrontierCyber` · `ExploitBench` · `CyScenarioBench` `11/11`)와 `Daybreak` 계층 요건
3. `Fable 5.2 & Mythos 5.2 System Card`의 RSP 사이버 판정, 분류기 성능, `Opus 4.8` 폴백 비율
4. `CWE-bench` 논문 본문(초록 수준만 검색으로 확인) — 한계·오염 논의와 `v1`/`v2` 과업 중복 여부
5. `WebExploitBench` 취약점 수(`277` vs `110`)의 버전 대응
6. Google `Fairwind` 프로그램 페이지의 자격·이용 조건 원문
