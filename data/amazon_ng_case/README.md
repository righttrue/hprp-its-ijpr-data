# Amazon × Ng 대응 생산시간 데이터

> Public data-only release note: the 195 derived inputs, source manifest,
> numerical Ng transcription, and final 390-run records are included here.
> The original Amazon route and travel-time JSON files and the Python builders
> mentioned below are not bundled. Obtain the source JSON from the URLs and
> verify their SHA-256 values in `source/manifest.json`. Amazon-derived inputs
> retain CC BY-NC 4.0 terms; `LICENSE.md` explains the mixed-rights scope.

상태(2026-09-07): **195개 입력 생성·검증 완료 / MILP 195회 + LNS 195회 실행 완료**.
현재 결과는 [`amazon_ng_common_milp3600_lns60_v5_w8`](../../results/amazon_ng_common_milp3600_lns60_v5_w8/),
분석·감사는 [`amazon_v5_final_20260907/SUMMARY.json`](../../analysis/amazon_v5_final_20260907/SUMMARY.json)을 따른다.
실행 완료는 모든 MILP에서 feasible solution을 얻었다는 의미는 아니다.
전체 연구 데이터와 조회용 CSV 목록은 [`data/README.md`](../README.md)에 있다.

동결된 `protocol.json`, `manifest.json`, `validation.json`의 `not_started` 상태는
입력 생성 당시의 기록이다. 현재 실행 상태는 위 결과·분석 파일에서 확인한다.

이 폴더는 Amazon의 익명화된 실제 배송 운영 기반 공간자료와 Ng et al.의
동일 시편 조건에 대응하는 출력 추정시간–PVA 용해 실측시간을 결합합니다.
실제 AM 주문·차량 생산 실측자료가 아니라 **문헌·운영자료 기반 합성 사례**입니다.
기존 Thingi10K/SR-30, Copenhagen, Solomon, Uchoa 입력·결과는 변경하지 않았습니다.

## 어디서 확인하는가?

- `manifest.json`: 195개 입력의 목록, 차량 수, 생산 부하, 파일 해시.
- `instances/`: 완전한 방향별 이동시간 행렬과 고객별 생산시간 쌍이 있는 JSON.
- `validation.json`: 원자료 대조 및 무결성 검사 결과.
- `source/ng_2022_table2.json`: Ng의 Table 2 숫자 전사본 20행과 방법·출처.
- `source/amazon/`: 공식 위치·이동시간 원본, 이용허락문. 큰 JSON은 Git에서 제외.
- `source/manifest.json`: 원본 다운로드 주소·SHA256.
- `protocol.json`: 합성 배정, 환적지, 차량 수 등 고정된 생성 규칙.
- `build_dataset.py`: 표준 Python만 사용하는 재생성·검증 도구.

## 데이터 구성

| 차원 | 설정 |
|---|---|
| 배송망 | 공식 `training/model_apply_inputs` 예제의 13개 경로 전체 |
| 고객 수 | 5, 10, 25, 50, 99 |
| 수온 | 30, 40, 50°C, 입력 하나 안에서는 고정 |
| 총 입력 | 13 × 5 × 3 = **195** |
| 시간 단위 | 분, Amazon 값은 초에서 60으로 나눔 |
| 출력시간 | 37–40분, FlashPrint 추정값 |
| 용해시간 | 40–100분, Ng의 실험 측정값 |
| 주·보조 차량 수 | 공정별 부하/600분 올림, 최소 1; 같은 배송망·고객 수의 수온 간 고정 |
| 환적 후보 수 | 고객 수/5 올림; 기존 고객 위치 중 medoid 선택 |

예: `instances/amzng_r01_c025_t30.json`은 정렬된 첫 원본 경로에서
25개 고객을 추출하고 30°C 조건의 생산시간 쌍을 배정한 입력입니다.
`r01`은 도시 코드가 아니라 원본 RouteID 정렬 순번입니다.

13개 경로는 7개 station code에 속하며, 9,184개 전체 데이터셋을 대표하는
무작위 표본이나 13개 독립 도시가 아닙니다. 샘플 제공 경로를 전부 사용했고
최적화 성능에 의한 선별은 하지 않았습니다. 고객 수별 집합은 고정 해시 순서의
중첩 부분집합입니다. 원본은 104–192개 dropoff를 포함하므로 여기서 만든 작은
입력은 전체 관측 경로가 아니라 그 경로의 일부 고객을 사용하는 파생 문제입니다.

## 생산시간은 어떻게 대응되는가?

각 주문은 원논문 한 실험 행의 `(print_minutes, dissolution_minutes)`를
그대로 사용합니다. 두 시간을 따로 추출하거나 임의로 배율을 곱하지 않습니다.
고객에게 이 행을 배정하는 과정은 합성입니다. 관측된 Amazon 택배를 실제로
PVA 지지대가 필요한 출력물이라고 간주하거나 주장하지 않습니다.

- 30°C와 50°C: 각각 8개 지지대 설정. 같은 고객에는 두 온도에서 동일한
  지지대 설정을 배정하므로 두 조건 사이의 대응 비교가 가능합니다.
- 40°C: 중심조건 하나만 있습니다. 동일한 네 반복행 5, 7, 11, 12를 보존하되
  `(38분, 60분)` 한 유형으로 처리합니다. 네 종류 제품이나 독립 시나리오로
  중복 계산하지 않습니다.
- 40°C와 다른 온도 간 차이에는 지지대 설정 변화도 포함됩니다. 이를
  순수한 온도 효과로 해석하면 안 됩니다.
- 원논문 run 19처럼 수온 증가에 따라 시간이 감소하지 않는 값도 수정하지
  않았습니다. 단조 관계를 강제하거나 불리한 관측을 제거하지 않았습니다.

한 기본 시편의 지지대 설정별 결과를 여러 주문에 반복 사용하므로, 이 데이터가
195회 실물실험이나 다품종 제품의 측정 분포를 뜻하지는 않습니다. 원시 초시계
로그, 실측 프린터 가동시간, 재료별 외삽 모형은 확보하지 않았습니다.

## 좌표·이동시간·환적지

`geographic_coordinates`는 원본의 익명화된 WGS84 `lat`, `lng`를 복사합니다.
실제 주소와 일치한다고 주장하거나 도로 지도에 맞춰 복원하지 않습니다.
최적화 비용은 **오직 `travel_time[i][j]`**입니다. 대칭화, 직선거리 치환,
최단경로 폐쇄, 평균 이동시간 재조정은 하지 않았습니다.

환적지 medoid를 선정할 때에만 두 방향 이동시간의 평균을 사용합니다.
선정 후 환적지 관련 비용도 각 방향의 원자료 값으로 복사합니다. 환적지와
해당 고객은 별도 노드지만 같은 장소이므로 둘 사이의 이동시간은 0입니다.
이곳에 대형 차량 주차나 제품 인계가 가능한지는 검증하지 않았습니다.

차량 수·환적지·공정의 이동 중 수행·0분 handover는 모델 설계 가정입니다.
600분은 차량 수 설정 기준이지 시간 제한이나 10시간 내 완료 보장이 아닙니다.
Amazon의 용량·시간창·서비스시간·실제 방문 순서는 사용하지 않았으며,
적재·세척·건조·검수·포장 시간도 추가하지 않았습니다.

## Solver 연결과 현재 실행 기준

형식은 `amazon-ng-directed-1.0`입니다. 기존 schema 4로 바꾸지 마십시오.
현재 일반 `code/milp_solver.py`는 좌표의 유클리드 거리를 계산합니다.
위경도를 좌표에 넣으면 이를 분 단위 이동시간으로 잘못 계산할 수 있습니다.
현재는 LNS와 MILP의 방향별 행렬 처리를 점검한 전용 실행기로 통합·실행을
완료했습니다. 실행기는
[`amazon_ng_common_v5_lns60_w8/run_experiment.py`](../../experiments/amazon_ng_common_v5_lns60_w8/run_experiment.py)이며,
입력마다 MILP 3,600초, LNS 60초, seed 0, solver 1 thread를 사용합니다.
이전 유효 기록의 이관 이력과 실제 실행별 자원 설정은 결과 폴더에 보존합니다.
이 형식을 일반 유클리드 loader에 직접 넣는 방식은 사용하지 않습니다.

## 재생성 및 검사

프로젝트 루트에서:

```powershell
.venv/Scripts/python.exe 05.Final_Study/data/amazon_ng_case/build_dataset.py --download
.venv/Scripts/python.exe 05.Final_Study/data/amazon_ng_case/build_dataset.py --verify-only
.venv/Scripts/python.exe -m unittest discover -s 05.Final_Study/data/amazon_ng_case -p test_dataset.py -v
```

원본이 존재하면 재사용하고, 사라진 원본만 `--download`로 받습니다.
한 번 고정한 원본의 해시가 달라지면 자동 덮어쓰기하지 않고 오류를 냅니다.
파일·행렬·출처·시간쌍 검증을 통과한 것은 입력 일관성의 확인이며,
실제 차량 운영 가능성이나 해 품질을 검증한 것은 아닙니다.

## 출처와 이용조건

1. Merchán et al. (2022), *2021 Amazon Last Mile Routing Research Challenge:
   Data Set*, Transportation Science. [DOI](https://doi.org/10.1287/trsc.2022.1173).
   [공식 데이터](https://registry.opendata.aws/amazon-last-mile-challenges/),
   [공식 데이터 사전](https://github.com/MIT-CAVE/rc-cli/blob/main/templates/data_structures.md).
   Amazon 데이터는 **CC BY-NC 4.0**이며 익명화되어 있습니다. 파생 데이터의
   재배포도 원 출처 표기 및 해당 비상업적 이용조건을 확인해야 합니다.
2. Ng et al. (2022), *Optimization of polyvinyl alcohol (PVA) support parameters
   for fused deposition modelling (FDM) by using design of experiments (DOE)*,
   Materials Today: Proceedings 57, 1226–1234.
   [DOI](https://doi.org/10.1016/j.matpr.2021.11.046).
   Table 2 숫자를 전사하고 Section 2.4로 측정방법을 확인했습니다.
   공개 저자 원문에서 확인한 숫자이며 출판사 제공 원시 데이터가 아닙니다.
   논문 전체/PDF나 원문 그림은 이 데이터 폴더에 재배포하지 않습니다.

권장 논문 표현:

> We construct scenario instances by combining anonymised operational routing
> data with specimen-matched printing-time estimates and experimentally measured
> PVA support-dissolution times from the literature. Order assignments, transfer
> locations, and mobile-processing operations are modelling assumptions.
