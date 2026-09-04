# Gate 1 LNS parameter calibration result

## 판정

Gate 1은 **PASS**다. 사전 고정한 9개 후보에 대해 30개 인스턴스와 search seed
0–4를 조합한 1,350회가 모두 완료됐고, 유효성 실패·누락은 없었다. 선정 규칙에 따라
`C03_repair_low_noise`를 Gate 2의 단일 LNS 설정으로 고정한다.

선택된 벡터는 다음과 같다.

```text
(min_remove, max_remove, repair_noise, p_activation, p_d_relocate,
 initial_worse_fraction, initial_acceptance_probability, final_temperature_ratio)
=(0.10, 0.35, 0.10, 0.15, 0.10, 0.05, 0.50, 0.001)
```

release 1.0.0 baseline과 비교하면 `repair_noise`만 `0.50`에서 `0.10`으로 바뀐다.
동결 solver 파일은 수정하지 않았으며, Gate 2는 `SELECTED_CONFIG.json`을 외부 설정으로
읽어야 한다.

## 실행 범위

- protocol: `hprp-its-gate1-calibration-v1`
- protocol canonical hash:
  `d10783e910acb3af61e1f1049b4e69b18098650b46a20e2f113f4bde6132349e`
- code release: `1.0.0`
- solver SHA-256:
  `98ff24f3815f46226a9fef53d9f8efc2fd4b08c3e2645ed933d8c7a5e78924a9`
- 고객 수: 10, 20, 30
- data seed: 100–109
- search seed: 0–4
- 후보: 9개, 후보당 150회
- 시간 제한: run당 30초
- 병렬도: 28개 LNS 단일 프로세스
- 총 wall time: 1,476.11초

## 선정 지표

| Candidate | Median gap (%) | P90 gap (%) | Mean gap (%) | Median seed CV (%) | Median DAG eval/s |
|---|---:|---:|---:|---:|---:|
| C03 repair low noise | 0.106 | 2.683 | 0.931 | 0.505 | 487.97 |
| C01 destroy narrow | 0.370 | 3.960 | 1.363 | 1.047 | 575.12 |
| C07 annealing cold | 0.335 | 3.533 | 1.382 | 0.943 | 500.37 |
| C00 baseline | 0.863 | 8.160 | 2.460 | 1.016 | 500.87 |

모든 후보 중 C03의 median gap이 가장 낮았으며, 최선값의 0.1 percentage point 이내인
near-best set에도 C03만 포함됐다. 따라서 추가 tie-breaker 없이 C03이 선택됐다.
전체 9개 후보 결과는 `candidate_summary.csv`에 있다.

## Baseline 직접 비교와 해석 제한

C03은 baseline과 비교한 150개 paired run 중 makespan이 더 작은 경우가 70회,
동일한 경우가 35회, 더 큰 경우가 45회였고 평균 개선율은
1.391%, median은 0.000%였다. 크기별 평균 개선율은 다음과 같이 이질적이었다.

| Customers | C03 lower | Equal | Baseline lower | Median improvement (%) | Mean improvement (%) |
|---:|---:|---:|---:|---:|---:|
| 10 | 1 | 24 | 25 | -0.003 | -0.592 |
| 20 | 26 | 10 | 14 | 0.175 | 0.243 |
| 30 | 43 | 1 | 6 | 4.029 | 4.522 |

따라서 낮은 repair noise의 이점은 주로 큰 calibration 인스턴스에서 나타났다. 그러나
결과를 확인한 뒤 크기별 설정을 만드는 것은 사전 규칙 위반이므로 Gate 2에서는 C03
하나만 사용한다. 작은 최적성 실험에서의 성능은 별도 결과로 정직하게 보고한다.

release 1.0.0은 개선 timestamp를 저장하지 않으므로 정확한 time-to-best는 보고하지
않는다. `best_iteration_fraction`은 수렴 진단일 뿐 wall-clock time-to-best가 아니다.

## 재현성 파일

- `PROTOCOL.json`: 실행 전 고정 후보와 선정 규칙
- `run_gate1_calibration.py`: Gate 1 전용 실행·집계기
- `run_selected_lns.py`: 선택 설정을 주입하는 단일 인스턴스 실행기
- `candidate_summary.csv`: 후보별 집계
- `calibration_summary.json`: 전체 판정과 선택 결과
- `SELECTED_CONFIG.json`: Gate 2에서 사용할 최종 설정
- `data/instances/gate1_calibration/manifest.json`: calibration 인스턴스 manifest
- raw records: `results/gate1_calibration/records/`(Git 제외, 로컬 보존)

파일 SHA-256:

- runner: `02c440f9a3c5c09f3c1f354029d4ebbfd1a554750529882a4d1b39d4401661c3`
- protocol file: `b5a839771f6372f18e3e3b0040b7e2256a1fd5cc2d14e09d923755614550954d`
- summary: `f4860cbeb1f507828053166a37d67b174ab0811bed8a4cebeef7649d0880fef8`
- candidate table: `d496ea211514c0d31901354bf033d85523755ca9b9c6c7eed18c261cc3ad08ad`
- instance manifest: `eaf295bb028d84a10c6e2e84fee9b065e3c6981a7e5c8956a1165137f48daa93`
- selected config: `3db83652018f1f5e09f5761a0c3eac5df451ee16e93153f24804188e9d62dc03`
- selected single-runner: `315c40d695bc73669ea4a78063089180b2f8cfeded95fca30872b0bfe6d881bf`
