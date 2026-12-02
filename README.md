# 네팔 뎅기열 대시보드 시연 데이터

2025년 8~11월에 대해 네팔 77개 지역의 월별 예상 신고 건수, 실제 신고 건수, 순위를 담았습니다. 총 308행이며 한 행은 지역 한 곳의 한 달을 뜻합니다.

## Git 저장소에 넣기

ZIP 안의 `data/nepal_dengue_dashboard_predictions.csv`를 대시보드 저장소의 `data/` 폴더에 복사합니다. 이 문서는 팀 저장소에 이미 `README.md`가 있다면 `docs/dengue-predictions.md`로 넣어도 됩니다.

- GitHub Pages의 HTML에서 읽는 경우 `./data/nepal_dengue_dashboard_predictions.csv`처럼 상대 경로를 사용합니다. 프론트엔드 빌드 도구를 쓴다면 배포 결과에 CSV가 복사되는 정적 파일 폴더에 둡니다.
- Streamlit에서 읽는 경우 앱 파일을 기준으로 CSV의 경로를 구성합니다. 예를 들어 저장소 루트에 `app.py`가 있다면 `Path(__file__).resolve().parent / 'data' / 'nepal_dengue_dashboard_predictions.csv'`를 사용할 수 있습니다.

## CSV 열

| 열 | 내용 |
|---|---|
| `period` | 예측 대상 월. `YYYY-MM` 형식 |
| `province` | 주 이름 |
| `district` | 지역 이름 |
| `predicted_cases` | 전국 계절 보정을 적용한 예상 신고 건수. 소수 둘째 자리까지 저장 |
| `predicted_rank` | 해당 월의 예측 순위. 1위가 예상 건수가 가장 많은 지역 |
| `actual_cases` | 해당 월에 보고된 실제 신고 건수 |
| `actual_rank` | 해당 월의 실제 신고 건수 순위 |

행을 식별하는 키는 `period`, `province`, `district`입니다. 지도 경계 파일에 지역명 표기가 다르면 `province`와 `district`를 사용해 이름을 대응시킵니다.

## 화면에 연결하기

1. `period`로 월을 고릅니다.
2. 지도 색과 툴팁에 `predicted_cases`를 사용합니다. 화면에서 건수를 정수로 표시해도 됩니다.
3. `predicted_rank <= 5`인 지역을 강조합니다. 상위 5곳은 저장된 순위를 기준으로 표시합니다.
4. 실제값 비교에는 `actual_cases`를 사용합니다. 예측과 실제의 상위 5곳을 비교하려면 `actual_rank <= 5`를 사용합니다.

권장 화면 표기 ‘과거 자료 기반 예측 시연 · 2025년 8~11월’. 값의 단위는 뎅기열 **신고 건수**입니다.

## 예측 방식과 범위

지역별 직전 달 신고 건수에 전년도 같은 시기의 전국 신고 증감률을 25% 반영했습니다. 보정 배율은 0.75~1.35로 제한했습니다. 같은 달에는 모든 지역에 같은 배율을 적용하므로 예측 지역 순위는 전월 신고 건수 순위와 같습니다.

2025년 8~11월의 평균 절대 오차는 9.97건입니다. 월별 실제 상위 5개 지역을 모두 합친 20자리 중 14자리를 맞혔습니다. 이 수치는 프로젝트에서 이미 살펴본 과거 참고 구간의 결과입니다. 예측 시점에 직전 달 신고 건수를 이용할 수 있다고 가정했습니다.

출처는 네팔 역학·질병관리국(EDCD)의 지역별 월간 뎅기열 신고 자료입니다. 이 CSV의 `predicted_cases`와 `predicted_rank`는 모델링 v2 결과의 `pred_national`과 `rank_national`에서 가져왔습니다.

이 패키지는 계산해 둔 예측값을 읽는 시연용입니다. 새 월의 예측값이 필요하면 예측 계산을 다시 실행해 CSV를 갱신합니다.

