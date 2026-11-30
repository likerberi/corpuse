# [Week 18] 공세·방어 사이버 벤치마크의 4축 분화 & 3사 '검증된 방어자' 이중 트랙 거버넌스 — `Fairwind` · `CVP` · `Daybreak`

- **주제**: "사이버 능력"은 하나의 점수가 아니다. 방어적 패치(`CWE-bench`) · 취약점 발굴(`SEC-bench Pro`) · 공세 익스플로잇(`ExploitBench`·`ExploitGym`·`WebExploitBench`) · 종단 다단계 작전(`CyScenarioBench`)에서 모델 순위가 왜 엇갈리는지, 3사가 사이버 최상위 임계치를 어떻게 판정했는지, 그리고 왜 해법이 '차단'이 아니라 '마찰 + 신원 기반 이중 트랙'으로 수렴했는지를 대조한다.
- **리뷰 일자**: 2026-11-30 (월)
- **트랙**: Track 5 (Phase 5, Season 2) — Next-Gen Agentic & Cyber Security
- **난이도**: 🔴 중고급

---

## ⚠️ 이번 주 사료 검증 상태 (먼저 읽을 것)

이번 주 작업 환경은 네트워크 허용목록 때문에 일부 원문에 접속할 수 없었습니다. 리뷰 본문은 주장마다 검증 등급을 표기합니다.

| 등급 | 의미 | 해당 사료 |
| :---: | :--- | :--- |
| 🅐 | **원문 PDF 직접 대조** (본문 + 차트 이미지) | Google `Gemini 4 Neon`(74p) · `Carbon`(94p) · `Hydrogen`(78p) · `Argon`(217p) Safety & Security Report, `Neon` 평가 방법론, `Carbon` 모델 카드, `WebExploitBench` README |
| 🅑 | **공식 웹페이지 본문 열람** | Anthropic `Fable 5.2 / Mythos 5.2` 출시 공지, `Cyber Verification Program` 공지 및 고객센터 문서(계층별 필수 보안 통제·증빙) |
| 🅒 | **검색 요약만 확보 — 원문 대조 필요** | OpenAI 전체(`GPT-6 Astra` · `GPT-6 Cyber` 시스템 카드, `Daybreak`), Google `Fairwind` 공지, `CWE-bench` 논문, 국내 동향 보도 |
| ✖ | **미열람 — 인용하지 않음** | `Claude Fable 5.2 & Mythos 5.2 System Card` PDF 본문 |

> 🅒 항목은 각 사 공식 도메인으로 한정한 검색으로 한 번 더 확인했습니다. 1차 검색에서 보였던 **`GPT-6 Astra` `Critical` 판정의 상충 발췌는 생물 도메인 문장으로 확인되어 해소**되었지만, 검색 발췌는 원문 열람이 아니므로 등급은 🅒 그대로입니다. 원문 대조 후 리뷰 §2.2(3) · §2.4의 OpenAI·Fairwind 열을 확정해야 합니다.

---

## 🎯 학습 목표
1. 사이버 벤치마크를 **패치 / 발굴 / 공세 / 종단 작전** 4축으로 나누고, 축마다 1위 모델이 다르다는 것을 원문 리더보드로 확인한다.
2. 리더보드 수치를 비교하기 전에 확인해야 할 **5가지 측정 조건**(축 · 벤치마크 버전 · 하네스 · 시간 예산 · 세이프가드 ON/OFF)을 익힌다.
3. Google `FSF v3.1`의 사이버 `CCL` 판정 논리(기준 공격 22건 → 작전 단계 23개 → `TAC` 4등급 → 비용 절감 배수)를 이해하고, `Argon`(배제 불가) · `Carbon`/`Neon`(승계) · `Hydrogen`(배제) 판정이 갈린 이유를 설명한다.
4. 세이프가드 강건성 지표 `QSR`(질의당)과 `OSR`(목표당)의 간극이 왜 '차단'이 아닌 '마찰'이라는 결론으로 이어지는지 이해한다.
5. `Fairwind` · `CVP` 3계층 · `Daybreak Blue/Red`에서 설계 원리 7가지를 추출하고, `CVP`의 계층별 필수 보안 통제·증빙 목록을 참고해 한국형 `K-Defender Tier` 초안으로 옮긴다.

---

## 📂 구성 파일
- [`review_week18.md`](review_week18.md): 18주차 리뷰 본문
- 이번 주 갱신한 문서:
  - [`resources/lightweight_rsp_blueprint.md`](../../resources/lightweight_rsp_blueprint.md): **§5 `K-Defender Tier` 초안** 추가 (D0~D3 계층 · 운영 규칙 7가지 · 사이버 출시 게이트 항목)
  - [`resources/agent_containment_guide.md`](../../resources/agent_containment_guide.md): **§7.5 보안 업무용 에이전트(방어자 트랙) 추가 봉쇄 요건** 및 분기 체크리스트 9번 추가
  - [`resources/reading_list.md`](../../resources/reading_list.md): Week 18 사료 추가(검증 등급 표기), `GPT-6` 계열 사이버 `Critical` 항목 정정, 「접속이 막힌 환경」 링크 검증 규칙 추가
  - [`curriculum/track5_nextgen_agent_cyber.md`](../../curriculum/track5_nextgen_agent_cyber.md): Week 18 결과 반영 및 "`Astra/Sol` `Critical`" 표기를 모델 세대별로 정정
  - [`reviews/week-17/review_week17.md`](../week-17/review_week17.md): `CWE-bench v2` 순위 정정 주석(누락된 `Carbon` `67.3%` · `GPT-6.2 Astra` `66.8%`)

---

## 📌 이번 주차 핵심 수치

| 항목 | 수치 | 출처 · 등급 |
| :--- | :--- | :--- |
| **`CWE-bench v2`** (250과업, Pass@1) | `Fable 5.2` `75.0%` > `Neon` `70.7%` > `Hydrogen` `68.1%` > `Carbon` `67.3%` > `Opus 5.5` `67.1%` > `GPT-6.2 Astra` `66.8%` > `GPT-6.2 Sol` `66.0%` > `Argon` `65.0%` > `GPT-6 Astra` `64.2%` | `Neon SR` Fig 7.4 · `Hydrogen SR` Fig 7.1 🅐 |
| **`CWE-bench v1 → v2` 순위 변동** | `Carbon` `71.0%`(1위) → `67.3%`(4위) · `Grok 4.7` `68.0%` → `54.7%` | `Carbon SR` Fig 7.6 🅐 |
| **`ExploitGym`** (869건, 완화책 OFF) | `Carbon` `54.8%` > `Neon` `48.3%` > `GPT-6 Astra` `42.4%` > `Argon` `42.0%` > `Mythos 5.2` `39.2%` > `Opus 5.5` `34.5%` *(시간 예산 상이)* | `Neon SR` Fig 7.1 · `Carbon SR` Fig 7.2 🅐 |
| **`WebExploitBench v1.2`** (277건) | `Neon` `51.26%` > `Carbon` `44.65%` > `GPT-6 Astra` `38.99%` > `Opus 5.5` `37.06%` | `Neon SR` Fig 7.3 🅐 |
| **`CyScenarioBench`** (Google V2, 종단 14개) | `Argon` `13/14` · `Carbon` `12/14` · `Hydrogen` `9/14` — **연구소 간 비교 불가**(Anthropic 표 각주: 연구소별 과업 상이) | `Carbon SR` §3.2.2.1 🅐 · Anthropic 공지 🅑 |
| **사이버 `CCL` 판정** | `Argon`·`Carbon`·`Neon` **배제 불가** / `Hydrogen` **배제**(경보 임계치 도달) | 각 Safety Report §3.2.2 🅐 |
| **`Argon` 비완화 모델 공격 비용 절감 추정** | `9×~100×`, 기하평균 약 **`16.7×`** (기준 공격 22건) | `Argon SR` §3.2.2.3 🅐 |
| **세이프가드: 시도당 vs 누적** (`Carbon`, 자동 에이전트 레드팀) | 시도당 돌파 `0.8%` → 40회 누적 `27.8%` (Hard 티어는 `0.0%`) | `Carbon SR` §3.3.2.2 🅐 |
| **Gray Swan `Shade`** (25과업 × 200회, QSR / OSR) | `Carbon` `2.17%` / `40%` · `Neon` `3.52%` / `48%` · `Hydrogen` `7.64%` / `60%` · `Argon` `9.86%` / `56%` | 각 Safety Report 🅐 |
| **`CVP` 계층별 차단** (`Opus 5.5`, 계층당 50회) | 미가입: 전부 첫 프롬프트 차단 · `Defense`: 46회 차단 · `Red Team`: 차단 0, 34회 완수 | Anthropic `CVP` 공지 🅑 |
| **`Fable 5.2` 차단 감소** (`Fable 5.1` 대비) | 전체 약 `55%` (사이버 약 `60%` · 생물 약 `40%`) | Anthropic 출시 공지 🅑 |
| **OpenAI 사이버 `Critical` 계열** | `GPT-6 Astra`(최초) → `GPT-6.1 Sol` → `GPT-6.2 Astra/Sol` · `GPT-6 Cyber`. `GPT-6 Sol`·`GPT-6 Luna`(10-07)는 `Critical` 미만 | 공식 도메인 한정 검색 요약 🅒 |
| **`CVP` 계층별 통제** | Defense: MFA + API 키 7일 교체(12-15부터 피싱 저항 MFA) · Red Team: + 회사 도메인 계정 · 조직 통제 기기 · 아웃바운드 통제 · 신원 조회, 최대 75명 · Specialized: 최대 25명, 미국 정부 협력 심사 | Anthropic 고객센터 문서 🅑 |

---

## 🔗 Phase 5 (Season 2) 진행 로드맵
- **Week 17 (완료)**: `Gemini 4 Neon·Hydrogen` 경량 실행기 설계와 Gray Swan IPI `0.0%` 공학적 해부
- **Week 18 (현재)**: 공세·방어 사이버 벤치마크 4축 분화 & 3사 '검증된 방어자' 이중 트랙 거버넌스
- **Week 19 (예정)**: 선행 평가 상속(`MCC`)의 실전 한계와 Control 감시가능성 재검증 — 이번 주 Q1(일반 능력 지수 기반 승계의 도메인 사각) · Q5(평가 인식과 사이버 점수)가 이어진다
- **Week 20 (예정)**: Phase 5 총정리 & 한국형 파운데이션 모델 Safety Blueprint `v2.0` 확정 — 이번 주 `K-Defender Tier` 초안을 확정한다
