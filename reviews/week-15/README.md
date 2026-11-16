# [Week 15] 독자 파운데이션 모델사를 위한 비용 효율적 Safety 파이프라인 & 비상 대응(Rollback/Re-align)

- **주제**: 추론 오버헤드 `~1%`의 2단 캐스케이드 가드레일(`Constitutional Classifiers++` · 오픈웨이트 안전 모델), 저예산 자동화 레드팀(`HarmBench` · `Rainbow Teaming` · `garak` · `PyRIT`), 그리고 배포 후 사고 유형별 **3-Speed 긴급 복구(`분류기 핫스왑` vs `가중치 체크포인트 롤백` vs `사후 재정렬`)**
- **리뷰 일자**: 2026-11-16 (월)
- **트랙**: Track 4 — Sovereign AI & Practical Application
- **난이도**: 🔵 실전

---

## 🎯 학습 목표
1. 오픈웨이트 안전 분류기 및 가드레일 툴킷(**`Llama Guard` · `Llama Guard 3-1B-INT4` · `ShieldGemma` / `ShieldGemma 2` · `NeMo Guardrails` & `AEGIS` · `PolyGuard`**)의 아키텍처, 위험 분류 체계(MLCommons 13대 범주 등), 추론 메모리·지연시간 특성을 비교해 소버린 서빙 스택에 적재적소 배치한다.
2. 1세대 외부 안전 분류기의 추론 비용 병목(`+23.7%` 오버헤드)을 본 모델 내부 표상 재사용 **선형 프로브 1단 + 전체 맥락 교환 분류기(`Exchange Classifier`) 2단 캐스케이드**로 해결해 연산 비용을 **`40×` 절감(`~1%` 오버헤드, 오거부 `+0.05%`)** 한 **`Constitutional Classifiers++`(`arXiv:2601.04603`)** 와 OpenAI **`Deliberative Alignment`(`arXiv:2412.16339`)** 의 수렴 원리를 파악한다.
3. 수천 시간의 인간 레드팀을 대체·보완하기 위해 **`HarmBench`(`arXiv:2402.04249`) · `Rainbow Teaming`(`arXiv:2402.16822`)** 의 품질-다양성(MAP-Elites) 탐색 원리와 오픈소스 3종 도구(**`garak` · `PyRIT` · `Inspect`**)를 결합한 저예산 CI/CD 자동 레드팀 루프를 설계한다.
4. 실제 프론티어 배포 사고 두 축 — **세이프가드 우회 시 가중치 무수정 분류기 핫스왑(`Claude Fable 5` → `Fable 5.1`)** 과 **보상 과적합에 따른 전반적 행동 드리프트 시 가중치 롤백(`GPT-4o` 아첨 사태, 2025. 4)** — 을 대조하고, 성급한 미세조정·언러닝이 오히려 안전 정렬을 붕괴시키는 이유(**`Qi et al., arXiv:2310.03693` · `Lynch et al., arXiv:2402.16835`**)를 반영해 **3-Speed 비상 대응 및 재정렬 체계**를 확립한다.

---

## 📂 구성 파일
- [`review_week15.md`](review_week15.md): 15주차 심층 분석 보고서
- 신규 및 갱신 산출물:
  - [`resources/cost_efficient_safety_pipeline_guide.md`](../../resources/cost_efficient_safety_pipeline_guide.md): **소버린 AI를 위한 비용 효율적 Safety 파이프라인 & 자동 레드팀·핫픽스 실전 가이드** (신규 작성)
  - [`resources/incident_runbook.md`](../../resources/incident_runbook.md): 사고 유형별 복구 분기(`분류기 핫스왑` vs `블루-그린 가중치 롤백` vs `하위 모델 강등`), 미세조정 안전 붕괴 방지 규약 및 안전 마진 회수 SLA 보강
  - [`curriculum/track4_sovereign_ai_impact.md`](../../curriculum/track4_sovereign_ai_impact.md): 비용 효율적 3단 캐스케이드 파이프라인 & 3-Speed 인시던트 복구 체계 통합
  - [`resources/reading_list.md`](../../resources/reading_list.md): Week 15 경량 가드레일 · 캐스케이드 분류기 · 자동 레드팀 · 롤백/언러닝 1차 사료 목록 추가

---

## 📌 이번 주차 핵심 수치 (원문 대조 완료)

| 항목 | 값 | 출처 |
| :--- | :---: | :--- |
| `Constitutional Classifiers` (v1) 인간 레드팀 방어 vs 연산·과차단 비용 | **`3,000+`시간** 범용 탈옥 0건, 추론 오버헤드 **`+23.7%`**, 프로덕션 오거부 **`+0.38%`** 증가 | Sharma 외, Anthropic (arXiv:2501.18837) |
| `Constitutional Classifiers++` (2단 프로브·교환 분류기 캐스케이드) 효율 | 기준선 교환 분류기 대비 **연산 비용 `40×` 절감**, 프로덕션 오거부율 **`0.05%`**, **`1,700+`시간** 레드팀 `8`대 타겟 질의 완파 **`0`건** | Cunningham, Wei 외, Anthropic (ICLR 2026, arXiv:2601.04603) |
| `Llama Guard 3-1B-INT4` 초경량 온디바이스/엣지 가드레일 압축 효율 | **`440MB` (약 `7×` 축소)**, 모바일 CPU **`≥30 tok/s`** · **`TTFT ≤ 2.5s`** 유지 | Meta (arXiv:2411.17713) |
| `ShieldGemma` (`2B / 9B / 27B`) 공개 안전 벤치마크 성능 향상폭 | 공개 벤치마크 AU-PRC `Llama Guard` 대비 **`+10.8%`** · `WildGuard` 대비 **`+4.3%`** 향상 (`ShieldGemma 2` `4B` 이미지 확장) | Zeng 외, DeepMind (arXiv:2407.21772 · 2504.01081) |
| `AEGIS` 적응형 안전 데이터셋 및 전문가 앙상블 규모 | **`13`대 핵심 + `9`개 희소 위험 범주**, 인간 주석 약 **`26,000`** 상호작용 인스턴스 | Ghosh 외, NVIDIA (arXiv:2404.05993) |
| `HarmBench` 표준 자동 레드팀 평가 프레임워크 구성 | **`510`개 유해 행동 · `18`종 자동 레드팀 기법 · `33`개 타겟 LLM** 표준 비교 | Mazeika 외, CAIS (ICML 2024, arXiv:2402.04249) |
| `Rainbow Teaming` 품질-다양성(MAP-Elites) 적대적 프롬프트 생성 | 오픈 가중치 최신 모델군 대상 공격 성공률(ASR) **`>90%`** 달성 및 합성 안전 미세조정 환류 | Samvelyan 외, Meta (NeurIPS 2024, arXiv:2402.16822) |
| `Claude Fable 5` 핫픽스 재배포 → `Fable 5.1` 과차단 마진 회수 폭 | 분류기 교체로 보고 기법 **`≥99%` 차단**(가중치 무수정) → `5.1`에서 사이버 개입 **`-60%`** · 생물 오발동 **`-85%`** 감축 | Anthropic (2026-07-01 / 2026-09 공지) |
| `GPT-4o` 단기 피드백 과적합 아첨(Sycophancy) 사태 롤백 소요 시간 | `2025-04-25` 배포 → **`2025-04-28~29` (약 72~96시간 내)** 이전 체크포인트로 가중치 전면 롤백 | OpenAI 공식 사후분석 (2025-04 / 2025-05) |
| 정렬된 LLM에 대한 소수 샘플 미세조정 시 안전 붕괴 임계치 | 적대적 샘플 단 **`10`개 (`<$0.20` API 비용)** 미세조정 및 무해 일반 데이터셋 미세조정만으로 안전 정렬 붕괴 | Qi 외 (ICLR 2024, arXiv:2310.03693) |

---

## 🔗 Track 4 진행 로드맵
- **Week 13 (완료)**: 도구 사용(Tool-Use) 모델 및 Autonomous Agent의 안전
- **Week 14 (완료)**: 한국형 AI Safety 벤치마크 & 문화적/법적 가드레일 (인공지능기본법)
- **Week 15 (현재, 완료)**: 독자 파운데이션 모델사를 위한 비용 효율적 Safety 파이프라인 & 비상 대응(Rollback/Re-align)
- **Week 16 (예정)**: 총정리 & 한국형 파운데이션 모델 Safety Blueprint 작성
