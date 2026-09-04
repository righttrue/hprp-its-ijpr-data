# Gate 2-A small-instance optimality result

## 판정

Gate 2-A는 **PASS**다. MILP 30회와 LNS 300회가 모두 완료됐고 LNS 해는 모두
유효했다. proven optimum보다 tolerance 이상 낮은 LNS 목적값은 없었다.

- protocol canonical hash:
  `ae4cf28164e5f402832dd0b163be4c494bfabcd7244261fa1bf55eae0620d55d`
- MILP: 30/30 completed, Threads=1, 3,600초, incumbent 30/30
- LNS: 300/300 completed and valid, 300초, C03 repair-noise 0.10
- MILP optimal: 14/30
- MILP time-limit feasible: 16/30
- 논리 모순: 0건

## 크기별 결과

| Customers | MILP optimal | LNS exact hits | Optimal instances hit | LNS lower than incumbent | Equal | MILP incumbent lower | Median LNS CV | Median certified gap |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 5 | 10/10 | 32/100 (32.0%) | 7/10 | 0 | 7 | 3 | 0.344% | 0.000% |
| 7 | 4/10 | 28/40 (70.0%) | 3/4 | 0 | 5 | 5 | 0.000% | 1.408% |
| 10 | 0/10 | -- | -- | 8 | 0 | 2 | 0.209% | 39.139% |

세 비교 열은 각 인스턴스의 best-of-10 LNS와 MILP incumbent를 비교하며, 작은
makespan이 우수하다. MILP가 optimal인 경우 동일값은 exact hit다. n=7 비교에는
optimal이 증명되지 않은 6개도 포함되므로 exact-hit 지표와 분리해서 해석한다.

## 해석

MILP는 n=5에서 모든 최적성을 증명했지만 LNS는 run 단위 32%와 instance 단위 70%의
exact-hit 결과를 보였다. 최적해를 한 번도 찾지 못한 n=5 인스턴스 3개의
best-of-10 exact gap 때문에 크기별 mean best gap은 1.788%였다.

n=7에서는 MILP가 4개만 최적성을 증명했다. 해당 40개 LNS run 중 28개가 exact
hit였고 4개 optimal instance 중 3개에서 최소 한 번 최적해를 찾았다. 나머지 6개
MILP는 모두 incumbent를 보유한 time-limit feasible 상태다.

n=10에서는 MILP가 최적성을 증명하지 못했다. best-of-10 LNS는 8/10 인스턴스에서
MILP incumbent를 개선했고, 10개 전체에서의 평균 개선율은 1.641%였다. 그러나 결합
upper bound와 MILP lower bound의 median certified gap이 39.139%이므로 이 결과는
feasible-solution 개선 증거일 뿐 근최적성 증거가 아니다.

Gate 1에서 선택된 repair-noise 0.10 설정은 calibration의 n=10에서도 baseline보다
평균적으로 불리했다. Gate 2-A의 낮은 n=5 hit rate를 본 뒤 설정을 바꾸지 않으며,
operator ablation과 후속 screening에서 원인을 별도로 분석한다.

## 실행 및 측정 제한

MILP와 LNS 단계는 동시에 실행하지 않았다. 각 단계 내부에서는 20개 물리 코어에
서로 다른 1-thread MILP 또는 단일-process LNS run을 병렬 배치했다. 따라서 runtime은
동일 실행 정책의 기술 통계로만 사용하고 MILP–LNS 직접 속도 비교에는 사용하지 않는다.

release 1.0.0은 개선 timestamp를 기록하지 않으므로 정확한 time-to-best는 없다.
best-iteration fraction을 wall-clock time-to-best로 해석하지 않는다.

## 재현성 파일

- `PROTOCOL.json`: 실행 전 고정 설계와 판정 규칙
- `prepare_instances.py`: M2/S2/D3 데이터 준비기
- `run_gate2a.py`: 단계별 실행 및 1차 집계기
- `analyze_gate2a.py`: 인스턴스·크기별 상세 집계기
- `gate2a_summary.json`: Gate 판정
- `gate2a_analysis.json`: 상세 분석
- `gate2a_instance_summary.csv`: 인스턴스별 결과
- `data/instances/gate2a_optimality/manifest.json`: 30개 데이터 manifest
- raw records: `results/gate2a_optimality/` (Git 제외, 로컬 보존)
- archived Gurobi logs: `old/results/logs/gate2a_optimality/`

주요 SHA-256:

- protocol file: `a1dccce5dd75d4615700acb8b6d4c4a1fb6c8307edec367f8b12709fb1e65f54`
- prepare script: `5aea1b1b757aca38578b4c9e7b656b2afba20529c9e066910effa38aee01cb06`
- experiment runner: `6cd2666dcec4fc38af1bf1a138a9eddb5f98bb9620ecce3ff1e4d6b1431e21bd`
- analysis script: `c4068d62f42dc075ea569de525ab1474fa12094e3408388829311d5a2796281f`
- instance manifest: `252a87ba2d1b276147478cd9afdba5aefc124ed5b87dac2dee4c9444dc3463fb`
- Gate summary: `7babf7c2b92b908bf6bdd3ee89d0a183ea8ed8a641677bc8de92664fcd18e2d0`
- detailed analysis: `58cf0e54fd7f43bdecb0c41d1a41c7d5bca6010dd392f75bd694a7c89197fb88`
- instance table: `b19fe921d5da7bc6d017ff3617ab0902d9f50251cb42ef8e92d7165308c23fe0`
