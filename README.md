# 2026 KSME | 초음파 액적 부양 시뮬레이션 데이터 취합

초음파로 물 액적을 부양시켜 미세입자를 포집하는 시뮬레이션의 **결과 데이터를 취합하고 비교하는 후처리 코드**입니다. 저장된 유속·초음파 구동 조건별 결과에서 부양 액적 수, 항력, 입자 포집률을 읽어 비교표를 만들고, 두 운전 변수를 한눈에 비교할 수 있는 운전 지도로 정리합니다. [집계 코드](ksme_test_layers/make_report_layers.py) · [결과표](ksme_test_layers/RESULTS.txt)

## 입력 데이터

| 파일 | 집계에 사용하는 데이터 |
| --- | --- |
| `results/E1_*.json` | 기준 구동에서 유속을 5단계로 바꾼 결과 25건. 액적별 항력과 포집 단면적, 후류 보정 계수, 출구 농도 등을 읽습니다. |
| `results/E2_*.json` | 유속 1.5 m/s에서 구동비를 5단계로 바꾼 결과 25건. 부양 액적 수, 축·횡방향 힘의 여유, 제거율 등을 읽습니다. |
| `acoustic_layers_ref.npz` | 물 액적 60개의 기준 포획력, 횡방향 복원력, 위치와 강성 등 부양 상태를 재계산할 때 사용하는 값입니다. |
| `results/traj_E1_*.npz` | 입자의 위치 이력과 포집 상태를 저장한 데이터입니다. 입자 궤적 그림을 만들 때 사용합니다. |

원자료는 [`results/`](ksme_test_layers/results/)와 [`acoustic_layers_ref.npz`](ksme_test_layers/acoustic_layers_ref.npz)에서 확인할 수 있습니다.

## 취합 알고리즘

1. **조건별 그룹화** · `load()`가 E1·E2 JSON을 읽습니다. `group()`은 E1을 유속 `U`, E2를 구동비 `drive`에 따라 묶습니다. 각 조건에는 메시와 입자 난수 시드를 달리한 5개 실현이 있습니다.
2. **반복 결과 요약** · `pick()`으로 액적별 항력이나 포집 단면적처럼 JSON 내부에 중첩된 값을 추출하고, `ms()`로 평균과 표본 표준편차를 계산합니다. 실현별 값과 함께 기둥 항력, 제거율, 출구 농도, 액적에 의한 압력 손실 등을 정리합니다.
3. **유속 × 구동비 운전 지도 재구성** · `operating_map()`은 E1의 유속별 평균 항력과 포집 단면적에 음향 기준장을 결합합니다. 구동비의 제곱으로 음향력을 환산하고 층별 유속으로 항력을 보정한 뒤, 중력과 항력을 모두 견디는 액적을 셉니다.
4. **층별 포집과 입자 수지 집계** · 부양이 유지된 액적의 포집 단면적을 층별로 합산하고, 앞 층을 통과한 농도에 다음 층의 제거율을 적용해 출구 농도를 구합니다. 액적 포집, 덕트 바닥 침강, 부양기 연결부 유입은 입자 수지에 개별 항목으로 기록합니다. [집계 코드](ksme_test_layers/make_report_layers.py) · [부양 판정 및 층별 계산](ksme_test_layers/run_sweeps_layers.py)

## 결과 확인

[`RESULTS.txt`](ksme_test_layers/RESULTS.txt)의 2~3절은 조건별 원자료와 통계, 5절은 입자 수지, 6절은 재구성한 운전 지도를 담고 있습니다. 아래 그림의 각 칸은 해당 유속과 구동비에서 모델이 추정한 포집률과 부양 액적 수를 보여줍니다.

![유속과 초음파 구동비별 입자 포집률 및 부양 액적 수](ksme_test_layers/figures/fig15_opmap.png)

## 기존 데이터로 결과표 다시 만들기

Python 환경에 NumPy, SciPy, Matplotlib와 스크립트가 불러오는 Gmsh, FEniCSx(DOLFINx), MPI/PETSc 의존성이 필요합니다. 저장소 루트에서 아래 명령을 실행하면 포함된 데이터로 `ksme_test_layers/RESULTS.txt`를 다시 작성합니다. [저장소의 해석 환경 및 실행 절차](ksme_test_layers/METHODS.md#7-파일-구성과-실행-방법)

```bash
cd ksme_test_layers
python3 make_report_layers.py tables
```
