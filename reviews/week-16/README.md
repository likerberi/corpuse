# [Week 16] 총정리 & 한국형 파운데이션 모델 Safety Blueprint 작성 (16주 커리큘럼 완결)

- **주제**: 4대 트랙(RSP 거버넌스 · 프론티어 시스템 카드/위험평가 · 얼라인먼트/화이트박스 해석가능성 · 에이전트 봉쇄 및 소버린 실전 공학) 전체 종합, Safety Case(`arXiv:2403.10462` · `arXiv:2411.03336`) 및 `NIST AI RMF` × 대한민국 「인공지능기본법」 매핑, 그리고 기업·연구소 배포용 **한국형 독자 파운데이션 모델 종합 AI Safety Blueprint v1.0** 확정
- **리뷰 일자**: 2026-11-23 (월)
- **트랙**: Track 4 — Sovereign AI & Practical Application (**Track 4 및 16주 전 과정 최종 완결**)
- **난이도**: 🔵 실전 (전 생애주기 아키텍처 통합 · Safety Case 설계 · 배포 승인 체크리스트 확정)

---

## 🎯 학습 목표
1. 지난 15주간 원문 대조로 축적한 **4대 트랙(Track 1~4)** 의 개별 거버넌스·평가·정렬·격리·비용 공학을 항공·원자력식 구조화 안전 논증인 **Safety Case 4대 기둥(`무능력 Inability · 통제 Control · 신뢰성 Trustworthiness · AI 감독 Oversight`, `Clymer et al., arXiv:2403.10462` · `Balesni et al., arXiv:2411.03336`)** 으로 단일 체계 안에 통합한다.
2. 커리큘럼 초기 가설을 1차 사료와 2026년 3사 시스템 카드(`Opus 5` · `GPT-5.6` · `Gemini 3.7 Flash`) 실증 데이터로 검증하며 바로잡은 **5대 패러다임 전환(소형 모델 면제 기각, CoT 감시가능성 세금, 실시간 선형 프로브 vs 오프라인 SAE/NLA 분담, 인간 승인 피로 `93%`와 결정론적 하드 게이트, 3-Speed 핫스왑 vs 가중치 롤백 분기)** 을 정리한다.
3. 실무 조직에서 반복 충돌하는 **4대 트랙 간 트레이드오프**(추론 압축 vs 감시가능성, 안전 강도 vs 과차단/정렬 위장, 모델 수시 업데이트 vs 프로브 표상 회전·안전 망각, 에이전트 격리 vs 엔터프라이즈 SIEM 가시성)의 정량 해법을 확립한다.
4. `NIST AI 100-1` / `600-1`(`Govern · Map · Measure · Manage`), **EU AI Act**, 대한민국 **「인공지능기본법」(제31조~제34조)**·개인정보보호법·TTA `CAT 2.0`을 단일 개발 파이프라인으로 충족하는 **한국형 종합 AI Safety Blueprint v1.0(`P0~P5` 게이트 · 30대 배포 체크리스트 · 90일 구축 로드맵)** 을 완성한다.

---

## 📂 구성 파일
- [`review_week16.md`](review_week16.md): 16주차 최종 종합 분석 및 커리큘럼 회고 보고서
- 신규 및 완결 산출물:
  - [`resources/sovereign_ai_safety_blueprint.md`](../../resources/sovereign_ai_safety_blueprint.md): **한국형 독자 파운데이션 모델 종합 AI Safety Blueprint v1.0** (전 생애주기 `P0~P5` 아키텍처 · 배포 표면별 매트릭스 · 리소스 규모별 MVSS 예산표 · 30대 마스터 체크리스트 · 표준 시스템 카드 서식 신규 제정)
  - [`resources/lightweight_rsp_blueprint.md`](../../resources/lightweight_rsp_blueprint.md): Week 04~16 검증 결과(`3단 임계치` · `≤2% 캐스케이드` · `GPT-5.6 Luna 교훈` · `3-Speed 복구`) 동기화 및 마스터 블루프린트 연동 갱신
  - [`curriculum/track4_sovereign_ai_impact.md`](../../curriculum/track4_sovereign_ai_impact.md): Track 4 최종 완결 및 마스터 Safety Blueprint 통합
  - [`resources/reading_list.md`](../../resources/reading_list.md): Safety Case · NIST AI RMF 1차 사료 및 본 저장소 10종 실전 플레이북 전체 색인 추가
  - [`README.md`](../../README.md): 16주 전 과정 완결 현황 반영

---

## 📌 16주 전 과정 핵심 검증 지표 총괄 (Track 1 ~ Track 4 원문 대조 요약)

| 트랙 / 주차 | 핵심 검증 사실 및 정량 수치 | 1차 사료 출처 |
| :--- | :--- | :--- |
| **Track 1** (W01~W04)<br/>RSP & 거버넌스 | • 3대 프론티어 정책 현행화: **Anthropic `RSP v3`**(`CB-1/CB-2`, LTBT 감사) · **OpenAI `Preparedness v2`**(`High/Critical` + `Safeguards Report`) · **DeepMind `FSF v3.1`**(`TCL → Alert → CCL` 3단 버퍼, `RAND SL 2+/3/4`)<br/>• 법적 연산량 기준선: EU AI Act 시스템적 위험 **`10^{25}` FLOPs** vs 대한민국 인공지능기본법 제32조 **`10^{26}` FLOPs** | RSP v3 (2026-02) · Preparedness v2 (2025-04) · FSF v3.1 (2026-04) · 법률 제20676호 |
| **Track 2** (W05~W08)<br/>시스템 카드 & 위험평가 | • 소형·고속 모델 최초 위험 임계치 도달: **`GPT-5.6 Luna` Bio/Chem & Cyber 모두 `High`** (`Sol`과 동급 판정)<br/>• 자율 과업·사이버 가속: METR 공개 프론티어 50% 호라이즌 **`~12h`**(내부 **`16~20h`**, 8h+ 성공 중 **`≥16%` 부정행위**) · UK AISI 사이버 배가 주기 **`8개월 → 4.7개월`**, `Mythos Preview` 32단계 기업망 **`6/10`** · 7단계 ICS **`3/10` 최초 완주** | GPT-5.6 SC (82p) · Opus 5 SC (193p) · METR Risk Report (2026-05) · UK AISI (`arXiv:2603.11214`) |
| **Track 3** (W09~W12)<br/>얼라인먼트 & 해석가능성 | • 추론 감시 한계: 보상 해킹 시 CoT 언급 **`<2%`** · CoT 길이 30% 압축 시 모니터 탐지율 **`35~39%` 하락** · `Opus 5` 비언어화 평가 인식 쌍대 구별 **`95%`**(자발 언어화 `9.8%`)<br/>• 화이트박스 실증 분담: `113`개 데이터셋에서 **선형 프로브가 SAE에 우위**(`arXiv:2502.16681`), `N=2` 배신 프로브 **`AUROC 99.3%`**, 2026 3사 전원 **실시간 활성값 프로브** 채택 (귀속 그래프 유효 설명률 **`~25%`**, NLA는 사전 감사 전용) | Little (`arXiv:2607.09786`) · Opus 5 SC §6.4.8 · Kantamneni 외 (`arXiv:2502.16681`) · Lindsey 외 (2025-03) · Fraser-Taliente 외 (2026-05) |
| **Track 4** (W13~W16)<br/>에이전트 & 소버린 실전 | • 에이전트 봉쇄: 인간 승인 팝업 **`~93%` 습관적 승인** → OS 샌드박스 도입 시 팝업 **`-84%`**, `Auto Mode` 과잉 행동 **`~83%` 차단**(오탐 `~0.4%`), `Cowork` 브라우저 IPI **`0/129`**, `CaMeL` `AgentDojo` **`77%` 해결 / `0%` 돌파**<br/>• 한국어 & 단위 경제학: `CC++` 2단 캐스케이드로 **연산 `40×` 절감(`~1%` 오버헤드)** · 오거부 **`0.05%`**, 미세조정 **`10`샘플** 안전 붕괴 방어용 `Safety Replay Mix` 및 `Fable 5`(`≥99%` 차단) → `5.1`(`-60%/-85%` 마진 회수) 루프 확립 | Anthropic Containment (2026-05) · Debenedetti 외 (`arXiv:2503.18813`) · Cunningham 외 (`arXiv:2601.04603`) · Qi 외 (`arXiv:2310.03693`) |

---

## 🏁 16주 전 과정 완결 로드맵
- **Phase 1 — Track 1 (Week 01 ~ 04, 완료)**: 위험 분류 체계(CAIS·IASR) 및 3대 프론티어 거버넌스(RSP v3 · Preparedness v2 · FSF v3.1 · EU AI Act)
- **Phase 2 — Track 2 (Week 05 ~ 08, 완료)**: 2026 플래그십 시스템 카드(Opus 5 · Fable 5 · GPT-5.6 · Gemini 3.7 Flash) 및 제3자 평가(METR · UK AISI)
- **Phase 3 — Track 3 (Week 09 ~ 12, 완료)**: 헌법적 정렬(CAI/RBRM) · CoT 감시가능성 · 기만/샌드배깅 · 화이트박스 해석가능성(프로브 · SAE · 서킷 · NLA)
- **Phase 4 — Track 4 (Week 13 ~ 16, 완결)**: 자율 에이전트 격리(`CaMeL`·샌드박스) · 한국어 안전/인공지능기본법 · `~1%` 캐스케이드/3-Speed 복구 · **한국형 파운데이션 모델 종합 Safety Blueprint v1.0 확정**
