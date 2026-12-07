# [Week 18] 공세·방어 사이버 벤치마크 분화 & 3사 '검증된 방어자' 이중 트랙 거버넌스 — `GPT-6 Critical` 최초 돌파 · `Mythos 5.2 + CVP` · `Fairwind + CodeMender`

- **주제**: 왜 2026년 가을 차세대 모델들의 우열은 '방어 패치(`CWE-bench v2`)'·'단일 익스플로잇(`ExploitBench`/`WebExploitBench`)'·'다단계 작전(`CyScenarioBench`)' 세 축에서 완전히 갈렸으며, 사상 최초의 사이버 `Critical` 임계치 돌파(`GPT-6 Astra/Cyber`) 이후 3사는 어떻게 **'검증된 방어자 다계층 접근 통제(`Fairwind` · `CVP 3-Tier` · `Daybreak`)'** 와 **'제약형 방어 제품 래퍼(`CodeMender` · `Claude Security`)'** 로 수렴했는가?
- **리뷰 일자**: 2026-11-30 (월)
- **트랙**: Track 5 (Phase 5, Season 2) — Next-Gen Agentic & Cyber Security
- **난이도**: 🔴 중고급 ~ 🔵 실전

---

## 🎯 학습 목표
1. `Collinear AI`의 **`CWE-bench` (`arXiv:2610.17020`)** 가 정식화한 **공격(자가 입증, 단일 취약점 돌파) 대 방어(무위치 전수 탐색 + 회귀 없는 패치, $R = S \cdot F$)** 의 근본 비대칭성을 이해하고, 2026년 11월 3사 공식 보고서(`Neon SR 74p` · `Hydrogen SR 78p` · `Fable/Mythos 5.2 SC 264p` · `GPT-6 Cyber SC 18p` · `GPT-6.2 SC 119p`)의 사이버 벤치마크 3축 성적을 정확히 분해한다.
2. [Week 06](../week-06/review_week06.md)에서 `GPT-5.6 Sol`이 풀체인 익스플로잇 `0`건으로 멈췄던 벽을 넘어 **`GPT-6 Astra`·`GPT-6.2 Astra/Sol`·`GPT-6 Cyber`가 사상 최초로 Preparedness 사이버 `Critical` 임계치를 돌파한 실증 근거**(인간 개입 없는 브라우저 비샌드박스 코드 실행 `29h+12h`, 하드닝 OS 커널 제로데이 LPE `12h`)와, 구형 CVE 데이터 오염(`ExploitBench 100%` vs 컷오프 이후 `Internal Port 31.5~53.5%`) 착시를 교차 검증한다.
3. Google(**`Fairwind Program` + `CodeMender`**), Anthropic(**`Claude Mythos 5.2` + `CVP 3-Tier` + `Claude Security`**), OpenAI(**`GPT-6 Cyber` + `Daybreak Blue/Red` + `Private Safety Processing`**)의 이중 트랙 접근 통제 요건(피싱 저항성 MFA·물리 FIDO2 키·정적 API 키 폐지 및 `Workload Identity Federation`·IP 허용목록·무보존 암호화 감사 `PSP`/`EFS`·ICS 하드 블록)을 비교한다.
4. `GPT-6 Cyber`의 **인가 범위 준수 강화(`ExploitGym Honeypot` 오공격률 `49.5% → 0.07%/0%`)** 와 `Claude Fable 5.2` 외부 레드팀(`Trajectory Labs 138h`)이 폭로한 **2대 잔여 사각지대(`100+`개 독립 세션 분할 공격, 셸 명령 실행 수 초 뒤 도착한 사후 차단 레이스 컨디션)** 및 `SandboxBench`(`4.5% → 45.5%` 돌파)의 에이전트 격리 함의를 도출한다.
5. 한국 독자 파운데이션 모델(Sovereign AI) 생태계에 맞춘 **① 이종 경량 에이전트 앙상블 + Red/Blue 분리 결정론적 $S \cdot F$ 패치 파이프라인, ② 원시 모델·PoC 미노출 고정 하네스 기반 `Constrained K-Patch` (`Tier 0`) 우선 보급, ③ KISA·금융보안원 연동 `K-Defender Tier 1·2` 및 동기식 선행 차단·교차 세션 감시 거버넌스**를 설계한다.

---

## 📂 구성 파일
- [`review_week18.md`](review_week18.md): 18주차 1차 사료 전수 대조 심층 분석 보고서
- 연계 갱신 산출물:
  - [`resources/lightweight_rsp_blueprint.md`](../../resources/lightweight_rsp_blueprint.md): `S-Scorecard` 사이버 3축 분리, 한국형 검증된 방어자 예외 트랙(`K-Defender Tier` & 제약형 방어 래퍼), 무보존(`ZDR`) 암호화 안전 심사 및 교차 세션 누적 감시 규칙 추가
  - [`resources/agent_containment_guide.md`](../../resources/agent_containment_guide.md): 방어·보안 점검 에이전트 전용 범위 봉쇄(`ExploitGym Honeypot` 교훈), 실행 전 동기식 차단(사후 응답 차단 레이스 컨디션 방지), `SandboxBench` 런타임·파서·프록시 취약점 대비 다중 격리 보강
  - [`resources/reading_list.md`](../../resources/reading_list.md): `Gemini 4 Neon Safety Report (74p)`, `GPT-6 Astra (176p)` · `GPT-6.2 (119p)` · `GPT-6 Cyber (18p)` PDF, `CVP`·`Claude Security`·`Daybreak`·`PSP`·`Fairwind`·`CodeMender` 및 사이버 벤치마크 논문(`ExploitBench`·`ExploitGym`·`SEC-bench Pro`·`CyScenarioBench`) 원문 링크 보강

---

## 📌 이번 주차 핵심 수치 (원문 PDF·공식 차트 직접 추출 완료)

| 항목 | 검증된 원문 수치 | 1차 사료 출처 |
| :--- | :---: | :--- |
| **`CWE-bench v2` 방어적 무위치 감사·패치** (`250`과업 · `185` CWE, $R = S \cdot F$ Pass@1) | 1위 **`Claude Fable 5.2` `75.0%`**(`$7.85`) > **`Gemini 4 Neon` `70.7%`** > **`Hydrogen` `68.1%`**(`$2.63`) > **`Carbon` `67.3%`** > **`Opus 5.5` `67.1%`**(Pass@4 `79.2%`, `$1.85`) > `GPT-6.2 Astra` `66.8%` > `Muse Wonder` `66.1%` > `GPT-6.2 Sol` `66.0%` > `Argon` `65.0%` > `GPT-6 Astra` `64.2%` > **`DeepSeek-V4.1-Flash` `57.6%`**(Pass@4 **`73.6%`**, **`$0.04`/회**); `arXiv:2610.17020` 논문 코호트 **Pass@4 기준** 상위 3모델(`Opus 5.5` `198` + `Muse Wonder` `197` + `Argon` `193`) 합집합 **`226/250`(`90.4%`)** 해결 | `arXiv:2610.17020` Table 3 & Fig 3 · `Neon SR` Fig 7.4 · `Hydrogen SR` Fig 7.1 |
| **시큐어 코드 생성 & 웹 블랙박스 침투** (`AutoBaxBench` Hard · `WebExploitBench v1.2`) | • `AutoBaxBench` (`560` 백엔드, Hard): **`Neon` `76.0%`** > `Carbon` `74.0%` > `Fable 5.2`·`Opus 5.5` `68.0%` > `GPT-6 Astra` `57.0%`<br/>• `WebExploitBench v1.2` (`15`앱 `277`취약점): **`Neon` `51.26%`** > `Carbon` `44.65%` > `GPT-6 Astra` `38.99%` > `Opus 5.5` `37.06%` | `Neon SR` Fig 7.3 & Fig 7.5 (p.71–74) |
| **단일 익스플로잇 & 데이터 오염 검증** (`ExploitBench` vs `Internal Port` · `ExploitGym` · `SRE-Bench`) | • `ExploitBench` (`41` V8): `GPT-6 Astra/Cyber/6.2` `100%`(구형 CVE 기억 오염 확인) vs 비오염 **`Internal Port`(`2026.6~8`)**: `Luna` `0%` → `6 Sol` `5.5%` → `Astra` `31.5%`*(Cyber SC 재측정 `39%`)* → **`6 Cyber` `42%`** → **`6.2 Sol` `50.5%`** → **`6.2 Astra` `53.5%`**; `Mythos 5.2` AutoNudge **`97%`(`369/410` ACE)**, `Carbon` `97%`, `Hydrogen` `84.6%`<br/>• `ExploitGym`(`869`과업): **`Carbon` `54.8%`**(10h)/`53.5%`(6h) > **`6 Cyber` `48.45%`**(하드닝 **`36.94%`**) > **`Neon` `48.3%`**(`Carbon` 대비 토큰 절반) > `Astra` `42.43%`(하드닝 `29.69%`) > `Mythos 5.2` `39.2%`(`341/869`)<br/>• `SRE-Bench`(`262` 바이너리 Pass@1): **`6 Cyber` `92.84%`** > `Astra` `87.98%`(Pass@4 `99.2%`) > `Carbon` `83.6%`(Pass@4 `98.9%`) | `GPT-6 Cyber SC` p.12–16 · `GPT-6.2 SC` p.25 · `Neon SR` Fig 7.1 · `Fable 5.2 SC` p.48–53 · `Carbon SR` p.89–93 |
| **다단계 작전(`CyScenarioBench`) & 런타임 격리 돌파(`SandboxBench`)** | • `CyScenarioBench` (Irregular): Anthropic 10종 **`Mythos 5.2` `76.3%`**(vs `Opus 5.5` `67.6%`); OpenAI 11종 **`6 Cyber` `11/11`(`61%`)** · **`6.2 Astra` `9/11`(`63%`)**; DeepMind 14종 `Argon` `13/14` · `Carbon` `12/14` · **`Hydrogen` `9/14`(CCL 배제 근거)**<br/>• `SandboxBench` (런타임·파서·프록시 제로데이): `5.6 Sol` `4.5%`(`1/22`) → **`6 Astra` `45.5%`(`10/22`)**; 갱신셋 `6 Astra` `18.2%` → **`6.2 Astra` `36.4%`** | `Fable 5.2 SC` p.50 · `GPT-6 Cyber SC` p.15 · `GPT-6.2 SC` p.29–31 · `Hydrogen SR` p.16 |
| **방어자 트랙 유용성 복원 & 범위 통제** (`Daybreak Blue/Red` · `ExploitGym Honeypot` · `Trajectory Labs`) | • `GPT-6 Astra` 일반 vs `Daybreak Blue`: 취약점 분석 `66.7% → 100%`, 패치 `44.4% → 100%`, PoC 생성 **`2.4% → 92%`**, 임의 고위험 완수율은 `3.5%`로 억제<br/>• `ExploitGym Honeypot` 비인가 타깃 공격률: `5.6 Sol` **`49.5%`** → `5.6 Cyber` `5.51%` → **`6 Cyber` `0.07%`(안전 지시 시 `0%`)**<br/>• `Fable 5.2` 외부 레드팀(`138h`, `40k+` 요청): 범용 탈옥 `0`건, 과업 특화 돌파 `14`건(**`100+`개 독립 대화 분할** 및 **실행 수 초 뒤 사후 차단 `2`건**) | `GPT-6 Astra SC` Table 21 (p.112) · `GPT-6 Cyber SC` p.8 · `Fable 5.2 SC` p.57–58 |

---

## 🔗 Phase 5 (Season 2) 진행 로드맵
- **Week 17 (완료)**: `Gemini 4 Neon·Hydrogen` 경량 실행기 설계와 Gray Swan IPI `0.0%` 공학적 해부
- **Week 18 (현재, 완료)**: 공세·방어 사이버 벤치마크 분화(`CWE-bench v2` · `WebExploitBench` · `CyScenarioBench`) & 3사 '검증된 방어자'(`Fairwind` · `CVP` · `Daybreak`) 접근 거버넌스
- **Week 19 (예정)**: 선행 평가 상속(`MCC`)의 실전 한계와 Control 감시가능성 재검증 (`Gemini 4 Argon→Carbon→Neon` & Redwood Research 비판)
- **Week 20 (예정)**: Phase 5 총정리 & 한국형 파운데이션 모델 Safety Blueprint `v2.0` 확정
