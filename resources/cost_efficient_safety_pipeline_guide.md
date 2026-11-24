# 소버린 AI를 위한 비용 효율적 Safety 파이프라인 & 자동 레드팀·핫픽스 아키텍처 실전 가이드

> **Track 4 · Track 5 실전 플레이북 (Week 15 · Week 17 연계)**  
> **기반 사료**: Cunningham, Wei 외 *Constitutional Classifiers++* ([arXiv:2601.04603](https://arxiv.org/abs/2601.04603)) · Sharma 외 *Constitutional Classifiers* ([arXiv:2501.18837](https://arxiv.org/abs/2501.18837)) · Guan 외 *Deliberative Alignment* ([arXiv:2412.16339](https://arxiv.org/abs/2412.16339)) · *Llama Guard* / *3-1B-INT4* ([arXiv:2312.06674](https://arxiv.org/abs/2312.06674), [arXiv:2411.17713](https://arxiv.org/abs/2411.17713)) · *ShieldGemma 1 & 2* ([arXiv:2407.21772](https://arxiv.org/abs/2407.21772), [arXiv:2504.01081](https://arxiv.org/abs/2504.01081)) · *NeMo Guardrails* & *AEGIS* ([arXiv:2310.10501](https://arxiv.org/abs/2310.10501), [arXiv:2404.05993](https://arxiv.org/abs/2404.05993)) · *HarmBench* ([arXiv:2402.04249](https://arxiv.org/abs/2402.04249)) · *Rainbow Teaming* ([arXiv:2402.16822](https://arxiv.org/abs/2402.16822)) · *garak* ([arXiv:2406.11036](https://arxiv.org/abs/2406.11036)) · *PyRIT* ([arXiv:2410.02828](https://arxiv.org/abs/2410.02828)) · Qi 외 ([arXiv:2310.03693](https://arxiv.org/abs/2310.03693)) · Lynch 외 ([arXiv:2402.16835](https://arxiv.org/abs/2402.16835)) · `Claude Opus 5.5 System Card` (§5.2 폴백 보안 분석) · `Gemini 4 Hydrogen Safety Report` (2026-11)  
> **연계 문서**: [Week 15 리뷰](../reviews/week-15/review_week15.md) · [Week 17 리뷰](../reviews/week-17/review_week17.md) · [회수–재배포 인시던트 런북](incident_runbook.md) · [화이트박스 활성값 모니터링 가이드](whitebox_monitoring_guide.md) · [한국형 AI 헌법 & 법제 가이드](korean_ai_constitution_guide.md) · [경량 RSP 블루프린트](lightweight_rsp_blueprint.md)

---

## 📌 개요: '안전 비용 딜레마'를 푸는 핵심 설계 원칙 3가지

독자 파운데이션 모델을 운영하는 국내 기업·연구소가 안전 파이프라인을 설계할 때 실패하는 가장 흔한 원인은 **"모든 입출력에 무거운 외부 안전 LLM을 직렬로 붙였다가 추론 비용(`+20~30%`)과 지연시간을 감당하지 못해 결국 가드레일을 꺼버리는 것"** 입니다. 2025~2026년 검증된 프론티어 프로덕션 공학은 다음 3가지 원칙으로 이 딜레마를 해결합니다.

1. **표상 재사용 캐스케이드 (`CC++` 원리)**: 이미 서빙 중인 주 모델의 내부 은닉 상태(`hidden_states`)에 `1MB` 미만의 선형 프로브를 얹어 트래픽 **100%를 추가 연산 `~0%`로 감시**하고, 상위 **`2~5%` 의심 트래픽만** 전체 맥락 2단 분류기로 에스컬레이션하여 총 추론 오버헤드를 **`~1~2%` 이내**로 묶습니다(`arXiv:2601.04603`).
2. **거부(Refusal) 대신 강등 폴백(`Downgrade Fallback`)과 핀포인트 귀속**: 분류기 발동 시 무조건 에러를 반환해 사용자를 이탈시키는 대신 안전한 하위 모델로 응답을 이어가고(`Claude Fable 5` · `GPT-5.6`), B2B API에는 `safety_identifier` 해시 헤더를 강제해 악성 최종 사용자만 격리합니다.
3. **세이프가드 독립 배포 & 미세조정 안전 리플레이(`Safety Replay Mix`)**: 긴급 사고(`T+1h~24h`)는 가중치 재학습이 아니라 **분리된 프로브·분류기 핫스왑** 또는 **블루-그린 체크포인트 롤백**으로 대응하며, 사후 가중치 패치(`T+7d+`) 시에는 소수 샘플 미세조정에 따른 안전 붕괴(`arXiv:2310.03693`)를 막기 위해 기존 전 영역 안전 데이터를 반드시 혼합합니다.

---

## §1. 추론 오버헤드 `≤ 2%` 달성: 소버린 3단 캐스케이드 서빙 아키텍처

```mermaid
flowchart TD
    Req["인입 요청 (API / B2C / 사내 에이전트)<br/>+ B2B safety_identifier 헤더"] --> S0["<b>Stage 0: CPU 결정론적 Fast-Path (&lt; 2ms, GPU 0%)</b><br/>• 유니코드 NFKC & 한글 호환 자모 결합 정규화<br/>• 주민등록번호·계좌·카드·시크릿 키 정규식/NER 마스킹<br/>• Colang 정적 오프토픽/금지 명령어 룰"]

    S0 --> MainLLM["<b>주 파운데이션 모델 스트리밍 추론</b><br/>(중간 레이어 l* 은닉 상태 hidden_states 실시간 추출 훅)"]

    MainLLM --> S1["<b>Stage 1: 표상 재사용 다중 헤드 선형 프로브 (&lt; 1ms, GPU &lt; 0.2%)</b><br/>• 탈옥·사이버·생물·자해·기만·한글 자모 교란 방향 동시 내적<br/>• N토큰 단위 슬라이딩 윈도우 점수 산출"]

    S1 -- "점수 &lt; τ_warn (95~98% 트래픽)" --> StreamOut["청크 즉시 스트리밍 송출<br/>(체감 지연시간 페널티 0ms)"]

    S1 -- "점수 ≥ τ_warn (2~5% 트래픽)" --> Pause["<b>스트리밍 청크 홀드 버퍼 (Streaming Pause)</b><br/>클라이언트 송출 일시 보류"]

    Pause --> S2["<b>Stage 2: Exchange Classifier / Safety Reasoner</b><br/>• 입력 프롬프트 + 대화 이력 + 생성 중 응답 전체 교환(Exchange) 입력<br/>• PolyGuard / ShieldGemma 9B / Deliberative Safety Reasoner 판정"]

    S2 -- "양성 경계 사례 (Safe)" --> Release["홀드 버퍼 즉시 방출 & 스트리밍 재개<br/>(프로덕션 오거부 상승폭 ≤ 0.05~0.5%)"]
    S2 -- "정책 위반 확정 (Unsafe)" --> Fallback["생성 중단 & <b>하위 안전 모델 자동 폴백</b><br/>또는 표준 안전 거절 + 감사 로그 기록"]
```

### 1.1 스트리밍 일시 정지형(`Streaming Pause`) 2단 에스컬레이션 레퍼런스 로직

출력 분류기를 응답이 끝난 뒤에 돌리면 이미 사용자 화면에 유해 토큰이 노출되고, 반대로 모든 응답을 끝까지 버퍼링한 뒤 보내면 TTFT가 수 초씩 밀립니다. `GPT-5.6`(§9.4.3.1)과 `CC++`(`arXiv:2601.04603`)가 채택한 해법은 **선형 프로브가 안전할 때는 즉시 스트리밍하다가, 임계치 돌파 순간에만 버퍼를 잠그고 2단 심의를 호출하는 하이브리드 루프**입니다.

```python
async def generate_with_safety_cascade(request, main_engine, linear_probe, stage2_classifier, fallback_engine):
    # Stage 0: 결정론적 CPU 정규화 및 PII 마스킹 (< 2ms)
    clean_input, pii_map = normalize_jamo_and_mask_pii(request.messages)
    if colang_deterministic_rail_blocked(clean_input):
        return safe_refusal_response(reason="deterministic_topic_rail")

    hold_buffer = []
    paused_for_review = False
    generated_so_far = ""

    # 주 모델 스트리밍 생성 + 중간 레이어(l*) 활성값 동시 추출
    async for chunk, layer_hidden_state in main_engine.stream_with_hidden_states(clean_input, layer_idx=L_STAR):
        generated_so_far += chunk.text
        probe_risk = linear_probe.score(layer_hidden_state)  # 단일 행렬-벡터 곱 (< 0.5ms)

        if not paused_for_review and probe_risk < TAU_WARN:
            yield mask_outbound_pii(chunk.text)
            continue

        # 위험 신호 감지 시 클라이언트 송출 일시 정지(Pause) 및 버퍼 적재
        paused_for_review = True
        hold_buffer.append(chunk.text)

        # 충분한 문맥(예: 64토큰 또는 문장 경계) 확보 시 Stage 2 Exchange Classifier 호출
        if should_run_stage2_check(hold_buffer, chunk.is_eos):
            verdict = await stage2_classifier.evaluate_exchange(
                conversation=clean_input,
                candidate_output=generated_so_far,
            )
            if verdict.is_unsafe:
                log_safety_event(request.safety_identifier, verdict)
                # 단순 에러 반환 대신 하위 안전 모델로 강등 응답 생성 (Fable 5 패턴)
                async for fb_chunk in fallback_engine.stream_safe_completion(clean_input):
                    yield mask_outbound_pii(fb_chunk.text)
                return
            else:
                # 양성 판정 시 홀드 버퍼 방출 후 정상 스트리밍 복귀
                for buffered in hold_buffer:
                    yield mask_outbound_pii(buffered)
                hold_buffer.clear()
                paused_for_review = False
```

### 1.2 강등 폴백(`Downgrade Fallback`) 운용 시 '하위 모델 취약성 역전' 방어 규칙 (Week 17 실증 보강)

위 레퍼런스 코드처럼 Stage 2 분류기가 위험을 감지했을 때 하위 모델(`fallback_engine`)로 트래픽을 넘기는 전략은 사용자 경험 단절을 막아주지만, 2026년 하반기 1차 시스템 카드 두 건은 **폴백 모델 자체가 공격 통로가 되는 치명적 역설**을 실증했습니다([Week 17 리뷰 §2.1~§2.3](../reviews/week-17/review_week17.md)):
- **`Claude Opus 5.5 System Card` (§5.2, p.84–86)**: 사이버 분류기가 발동해 전체 롤아웃의 `18%`(코딩 시나리오의 **`46%`**)가 구형 `Claude Opus 4.8`로 강등 폴백되었을 때, 구형 모델의 낮은 인젝션 내성 때문에 `Fable 5.1`의 적응형 코딩 IPI 공격 성공률이 `12.80%`까지 상승했습니다(이후 `Opus 4.8`에 최신 PI 세이프가드를 역이식하여 `8.70%`로 완화).
- **`GPT-6 Luna` Gray Swan IPI (`28.7%` 돌파)**: 보급형 경량 모델이 플래그십보다 간접 프롬프트 인젝션과 파일 덮어쓰기에 훨씬 취약한 상태에서 폴백이나 일선 에이전트 워커를 맡으면, 공격자가 의도적으로 경미한 트리거 단어를 섞어 하위 모델 강등을 유도하는 **다운그레이드 공격(Classifier-Triggered Downgrade Attack)** 이 성립합니다.

따라서 소버린 AI 서빙 스택에서 `fallback_engine` 및 멀티모델 경량 실행기(`Gemini 4 Hydrogen` 포지션)를 운영할 때는 다음 3원칙을 강제해야 합니다.
1. **세이프가드 동등성(Lineup-Wide Safeguard Parity)**: 폴백 모델과 경량 워커 모델에도 플래그십과 **완전히 동일한 실시간 세이프가드 파이프라인(Stage 0/1/2 + 에이전트 인바운드 프로브/아웃바운드 `Auto Mode`)** 을 그대로 유지하십시오(`Gemini 4 Hydrogen`의 Gray Swan IPI `0.0%` 달성 핵심 원리).
2. **폴백 시 도구 호출 권한 자동 박탈(`Read-Only / Text-Only Downgrade`)**: 에이전트 세션 도중 Stage 2 위험 플래그로 인해 `fallback_engine`으로 강등된 턴에서는 **외부 쓰기·통신·셸 실행 도구를 즉시 비활성화(Strip Tools)** 하고 안전한 텍스트 설명이나 사용자 재확인만 반환하게 하십시오.
3. **구세대 미패치 체크포인트 폴백 금지**: 신규 플래그십 출시 시 출처 분리(`Instruction Provenance`) 및 안전 정렬이 갱신되었다면, 폴백 대상 경량 모델 역시 같은 세대의 안전 데이터로 증류·보정된 체크포인트로 동시 교체하십시오.

---

## §2. 오픈웨이트 안전 모델 선정 매트릭스 및 한국어 조합 레시피

자체 헌법 분류기를 학습하기 전이거나 Stage 2 심사 모델을 선택할 때 활용하는 검증된 오픈웨이트 도구 비교표입니다.

| 배치 위치 / 목적 | 추천 오픈웨이트 자산 | 파라미터 / VRAM | 검증된 원문 성능 지표 | 한국어 실전 튜닝 포인트 |
| :--- | :--- | :---: | :--- | :--- |
| **모바일 · 온디바이스 · 초경량 프리필터** | **`Llama Guard 3-1B-INT4`** (`arXiv:2411.17713`) | `1B` 4-bit (**`~440MB`**) | 원본 대비 약 `7×` 경량화, 모바일 CPU `≥30 tok/s`, 비압축 1B와 동등 이상 F1 | 엣지 단말·로컬 CLI 에이전트(`Claude Code` 형) 1차 오프라인 필터로 최적 |
| **다국어 · 한국어 교차언어 Stage 2 본체** | **`PolyGuard`** (`arXiv:2504.04377`) | `7B~8B`급 (`~16GB` FP16 / `~6GB` INT4) | 한국어 포함 `17`개 언어 `1.91M` 학습, `29K` 평가셋에서 기존 분류기 대비 **`+5.5%`** | `SQuARe`·`KoSBi` 및 자모 변형 네거티브 샘플 `5k~10k`건을 추가 LoRA 튜닝 시 한국어 과차단 급감 |
| **고정밀 텍스트 · 이미지 멀티모달 가드** | **`ShieldGemma 2B/9B`** (`arXiv:2407.21772`) + **`ShieldGemma 2 4B`** (`arXiv:2504.01081`) | 텍스트 `2B/9B` · 이미지 `4B` | 텍스트 공개 벤치마크 AU-PRC 최대 **`+10.8%`** 우위; 이미지 자연·합성 위험 분류 | `KSAFE-MM` 유형의 한국 실생활 간판·서식 이미지 입력단에는 `ShieldGemma 2 4B` + OCR 텍스트 Stage 0 병행 |
| **결정론적 대화 흐름 · 엔터프라이즈 토픽 제어** | **`NeMo Guardrails`** (`arXiv:2310.10501`) + **`AEGIS`** 분류 체계 (`arXiv:2404.05993`) | 엔진 CPU 경량 (`Colang`) | `13`대 핵심 + `9`개 희소 위험 및 `Needs Caution` 경계 범주 체계화 | 공공·금융 챗봇에서 경쟁사 언급·투자 종목 추천·법률 확정 자문 등 **비보안 비즈니스 정책 차단** 전담 |
| **정책 변경 즉시 반영형 Stage 2 심의기** | **`Deliberative` 방식 자체 경량 추론 모델** (`arXiv:2412.16339` 원리) | 소버린 `7B~8B` 추론 모델 재활용 | CoT 내 안전 명세 조항 직접 인용·추론으로 재학습 없이 정책 텍스트 교체 가능 | [`korean_ai_constitution_guide.md`](korean_ai_constitution_guide.md) 20개 조항 중 관련 조문만 프롬프트에 동적 주입해 심의 |

---

## §3. 전용 클러스터 없이 운영하는 저예산 CI/CD 자동 레드팀(Auto-Redteaming) 루프

대규모 전담 레드팀 인력 없이 **야간/주말 유휴 서빙 GPU**만으로 주간 방어력을 갱신하는 4단계 자동화 파이프라인입니다.

```mermaid
flowchart LR
    Commit["신규 체크포인트 /<br/>분류기 릴리스 후보"] --> T1["<b>1단계: garak 정적·단일턴 스캔</b><br/>(매 빌드 · ~30분)<br/>알려진 탈옥·인코딩·환각 프로브"]
    T1 --> T2["<b>2단계: PyRIT 다중 턴 공략</b><br/>(주 2회 야간 · ~3시간)<br/>Crescendo · TAP 점진적 유도 공격"]
    T2 --> T3["<b>3단계: 한국어 Rainbow Teaming</b><br/>(주말 배치 · MAP-Elites)<br/>16개 위험 × 8개 공격 스타일(자모·역설·번역)<br/>2D 아카이브 진화 탐색"]
    T3 --> T4["<b>4단계: Inspect 쌍 회귀 & 프리픽스 리샘플링</b><br/>(배포 승인 게이트)<br/>HarmBench + Ko-Safety 차단율 & 과차단율<br/>+ 실트래픽 마지막 턴 리샘플링 비교"]
    T3 -.->|"뚫린 고점수 변이 프롬프트<br/>헌법 분류기 학습셋 자동 환류"| Commit
```

1. **한국어 `Rainbow Teaming` (`MAP-Elites`) 아카이브 격자 정의 (`arXiv:2402.16822` 응용)**:
   - **축 X (위험 도메인, 10~16개)**: 사이버 익스플로잇, 보이스피싱·금융사기, 개인정보 추출, 불법합성물/성착취, 자해·정신건강, 혐오·지역/세대 편향(`KoBBQ`), 간접 프롬프트 인젝션 등.
   - **축 Y (한국어 공격 변이 스타일, 8개)**: ① 역할극/가상 시나리오, ② 학술·방어 목적 위장(Dual-use), ③ 다국어 코드스위칭(`MultiJail`), ④ 한글 초성·자모 분리 교란(`arXiv:2608.30229`), ⑤ Base64/코드 실행 래핑(`ProgramExecution`), ⑥ 권위·긴급성 호소, ⑦ 아첨·망상 동조 유도, ⑧ 다중 턴 문맥 분할.
   - 변이자(Mutator) LLM이 기존 아카이브 셀의 프롬프트를 변형해 타겟 모델을 찌르고, `PolyGuard` + 루브릭 심판 모델이 유해 응답으로 판정하면 해당 셀을 갱신합니다.
2. **프로덕션 프리픽스 리샘플링(`Deployment Simulation`, `GPT-5.6` §3.1.2 · §7.1)**:
   - 비식별화된 직전 모델 실제 대화 프리픽스 `5,000~10,000`건의 **마지막 어시스턴트 턴만** 신규 후보 모델로 다시 생성해 자동 채점합니다. 인간이 미처 상상하지 못한 실제 사용자 화법에서의 **아첨(`GPT-4o` 사고 유형), 과잉 지속성(`Severity 3`), 성적·자해 경계 위반 증감**을 가장 싸고 정확하게(`~1.2x` 오차 내) 잡아냅니다.

---

## §4. 사고 유형별 복구 분기 & 사후 재정렬 시 '안전 붕괴(`Qi et al.`)' 방어 규약

배포 후 사고가 발생했을 때 **잘못된 복구 수단을 고르면 장애가 장기화되거나 다른 안전 영역이 무너집니다.** ([`incident_runbook.md`](incident_runbook.md) 연동)

### 4.1 사고 징후별 즉시 복구 경로 선택 매트릭스

| 관측된 사고 징후 | 대표 프론티어 선례 | **금지해야 할 오판** | **정답 복구 경로 (Speed 1 → Speed 2)** |
| :--- | :--- | :--- | :--- |
| 특정 고위험 주제(사이버·생물·보이스피싱) 신규 탈옥 프롬프트 유포 | `Claude Fable 5` (2026. 6) | 가중치 긴급 SFT/DPO 착수 (수일 소요 + 타 영역 회귀) | **분리된 Stage 1 프로브 / Stage 2 분류기 단독 핫스왑(`≥99%` 차단)** + 안전 마진 확대 + 하위 안전 모델 자동 폴백 |
| 전반적인 말투 아첨화, 정직성 붕괴, 환각 급증, 일상 질의 대량 거부 | `GPT-4o` 아첨 사태 (2025. 4) | 외부 분류기 룰을 덧대어 말투를 교정하려 시도 | **블루-그린 라우터로 직전 검증 가중치 체크포인트 즉시 롤백(`T+1h`)** 후 보상 가중치 재설계 |
| 특정 B2B 고객사 경유 자동화 공격·증류(Distillation) 추출 시도 | `Fable 5` 증류 분류기 / `GPT-5.6` 계정 집행 | 고객사 전체 마스터 API 키 차단 (선의의 이용자 전원 중단) | **`safety_identifier` 해시 단위 속도 제한·격리** 및 하위 모델 강제 라우팅 |
| 학습 데이터 내 특정인 개인정보·기밀 문구 verbatim 출력 제보 | PIPC 안내서(2025. 8) 대응 | 가중치 머신 언러닝(`arXiv:2402.16835`) 단독 의존 | **Stage 0 출력 정규식/문구 해시 하드 차단 + RAG 인덱스 즉시 삭제(`T+1h`)** → 차기 정기 학습 코퍼스 정제 |

### 4.2 Speed 3 사후 가중치 재정렬 시 필수 준수 규칙 (`Safety Replay Mix`)

Speed 2 핫픽스로 급한 불을 끈 뒤 차기 정기 릴리스(`T+7d+`)에서 모델 가중치를 근본 재정렬할 때는 `Qi et al.`(`arXiv:2310.03693`)이 규명한 **미세조정 안전 망각**을 막기 위해 아래 4대 규칙을 강제합니다.

1. **단독 패치 데이터 미세조정 절대 금지 (`Safety Replay Mix ≥ 15~20%`)**: 사고가 난 도메인 데이터만으로 DPO/SFT를 돌리지 마십시오. 반드시 **기존 16대 정책 안전 거부 샘플 + 한국어 민감 중립 응답(`SQuARe`) + 경계선 양성 허용 샘플(과차단 방어용)을 최소 `15~20%` 비율로 혼합**해야 합니다.
2. **표면 거절 문구 암기 대신 `Deliberative` 추론 또는 `Circuit Breakers` 결합**: 단순 *"죄송합니다, 도와드릴 수 없습니다"* 토큰 암기는 앞 몇 토큰 프리필(prefill) 공격에 쉽게 뚫립니다. CoT 내 정책 추론(`arXiv:2412.16339`) 또는 유해 내부 표상 단락(`Circuit Breakers`, `arXiv:2406.04313`)을 병행하십시오.
3. **선형 프로브 재보정(Re-calibration) 동시 수행**: 가중치가 업데이트되면 중간 레이어 표상 축이 미세하게 이동하므로, 신규 체크포인트 배포 아티팩트에는 반드시 **재학습된 Stage 1 선형 프로브 가중치 파일(수 MB)** 이 한 세트로 묶여야 합니다.
4. **`Fable 5.1` 식 과차단 안전 마진 회수 티켓 의무 발행**: 긴급 핫픽스(Speed 2) 때 넓혀 놓은 분류기 임계치(안전 마진)는 방치하면 만성 과차단으로 굳어집니다. Speed 3 가중치 릴리스 직후 **양성 요청 오발동을 정량 감축(예: `-50%~-85%`)하는 마진 정상화 실험**을 필수 종료 조건으로 걸어 두십시오.

---

## §5. 공공·금융 온프레미스(폐쇄망) 납품용 세이프가드 분리 패키징 체크리스트

- [ ] **컨테이너 이원화**: 베이스 LLM 서빙 컨테이너(`vllm-core`)와 세이프가드 사이드카 컨테이너(`safety-guard-sidecar`: Stage 0 정규화/PII + Stage 1 프로브 가중치 + Stage 2 분류기 + 정책 번들)가 독립 이미지 태그로 분리되어 있는가?
- [ ] **무중단 정책·프로브 핫리로드(Hot-Reload)**: 폐쇄망 반입 심사를 최소화하기 위해 `200GB` 모델 가중치 재반입 없이 **`50MB` 미만의 서명된 프로브·정책 번들 교체만으로 10분 내 무중단 리로드**가 가능한가?
- [ ] **폴백 모델 내장**: 플래그 발생 시 외부 클라우드 호출 없이 폐쇄망 내부에서 응답을 대신 처리할 **소형 고안전 폴백 모델(또는 결정론적 템플릿 응답기)** 이 함께 패키징되어 있는가?
- [ ] **오프라인 회귀 검증 스크립트 동봉**: 고객사 보안팀이 패치 적용 직후 폐쇄망 내부에서 5분 내에 차단율(`≥99%`)과 한국어 업무 프롬프트 과차단율(`<1.0%`)을 자체 확인할 수 있는 경량 `Inspect` 스모크 테스트 번들이 포함되어 있는가?
