# 2026-12-23 — Raspberry Pi에서 Cartographer·Nav2 부하 조정

COIN D4 드라이버의 유효 범위를 조절하고, Cartographer Lua 파라미터를 변경한 뒤 Raspberry Pi에서 실행해 최적화 여부를 확인하는 실습을 했다. 참고파일은 [turtlebot3_2d.lua](../ref/ROS2/turtlebot3_2d.lua)다.

## 1. 드라이버와 SLAM의 거리 범위 구분

`coin_d4` 드라이버 노드에서 유효 거리 범위를 조정하고, Cartographer에서도 사용할 거리 범위를 설정했다. 센서가 발행한 값을 SLAM에서 어떻게 사용할지는 별도 단계다. 드라이버에서 제외한 관측을 Lua 설정으로 복원할 수는 없다.

참고 Lua의 활성 설정은 다음과 같다.

```lua
TRAJECTORY_BUILDER_2D.min_range = 0.12
TRAJECTORY_BUILDER_2D.max_range = 3.5
TRAJECTORY_BUILDER_2D.missing_data_ray_length = 3.
```

거리 범위를 줄이면 불필요한 원거리 관측과 연산을 줄일 수 있지만 지도 정합에 필요한 특징도 사라질 수 있다. 드라이버에서 실제 바꾼 파라미터 이름과 전후 수치는 별도로 남겨야 한다.

## 2. Lua에서 조절할 항목

| 구분 | 참고파일의 활성 값 | 확인할 점 |
| --- | --- | --- |
| 위치·TF 발행 | `pose_publish_period_sec = 0.005` | 200 Hz 발행. 스캔 매칭 실행 주기와는 다름 |
| Submap·경로 표시 | `0.3 s` / `0.03 s` | 시각화·통신 부담과 갱신 지연 |
| 센서 샘플링 | `rangefinder_sampling_ratio = 1.0` | 스캔 메시지 사용 비율. 드라이버 발행 주파수는 그대로 |
| Correlative scan matching | `true` | 추가 탐색의 계산량과 정합 품질 |
| Motion filter | `max_angle_radians = math.rad(0.1)` | 시간·거리 등 다른 조건과 함께 스캔 삽입 여부 결정 |

`use_odometry = true`, `use_imu_data = false`이며 추적 프레임은 `imu_link`다. IMU 데이터를 사용하지 않아도 해당 프레임의 TF 연결은 필요하다. `published_frame = "odom"`, `provide_odom_frame = false`이므로 외부 odom과 Cartographer의 전역 보정 역할도 맞춰야 한다.

파일 주석에는 발행 주기 완화, 필터·샘플링 조정, 전역 최적화 빈도 변경 등의 후보가 있다. **주석 처리된 값은 적용된 값이 아니며, 후보를 검증된 최적값으로 쓰지 않는다.**

## 3. Pi에서 실행하고 최적화 여부 확인

실제로 launch가 읽는 Lua 경로와 설정 반영 여부를 확인한 뒤 같은 주행 조건에서 비교한다. 한 항목씩 바꾸며 CPU·메모리·온도, 센서 처리 지연·TF 갱신과 지도 품질을 함께 본다. 부하만 줄고 벽이 겹치거나 위치가 튀면 좋은 설정이라고 보기 어렵다. [Cartographer 공식 튜닝 가이드](https://google-cartographer-ros.readthedocs.io/en/latest/tuning.html)도 설정을 다른 데이터에서 검증하고 한 번에 하나의 조정을 비교하도록 안내한다.

이번 기록에는 실습한 절차와 참고 설정을 남겼다. 변경 전후 측정 로그와 지도 비교 결과는 전달되지 않아 성능 개선율이나 최적화 완료 여부는 확정하지 않았다.

참고파일에는 `return options`가 두 번 있다. 실행용 파일의 문법과 중복 여부를 확인할 필요가 있으며, 자료의 튜닝 주석과 실제 Pi 실행 파일이 같은지도 대조해야 한다.

## 4. 두 번째 실습 — Nav2에서 먼저 줄일 부하

Cartographer에 이어 Nav2 구성별 연산과 조정 순서를 정리했다. 아래 우선순위는 이번 실습의 출발점이며, 실제 병목은 측정해서 확인한다.

| 대상 | 주요 연산 | 실습 우선순위 |
| --- | --- | --- |
| Local Costmap | 장애물 처리·격자 갱신 | 매우 높음 |
| Controller Server | 경로 추종·후보 궤적 평가 | 매우 높음 |
| Global Costmap·Planner Server | 전역 격자 갱신·경로 탐색 | 높음 |
| AMCL | 파티클 필터 위치 추정 | 사용 시 높음 |
| Inflation Layer | 장애물 주변 비용 계산 | 높음 |
| Visualization | 지도·궤적 표시용 메시지 발행 | 보통 |
| Behavior Tree·Velocity Smoother | 실행 관리·속도 평활화와 제한 | 낮음 |

Inflation은 Costmap 안에서 수행되는 레이어다. 표의 항목을 모두 독립 프로세스처럼 보거나 CPU 사용량을 단순 합산하지 않는다. 또한 낮은 우선순위는 해당 기능이 불필요하다는 뜻이 아니다.

### Controller별 계산 방식

| Controller | 방식 | 상대적 부담의 출발 가정 |
| --- | --- | --- |
| RPP | 경로 기하를 이용한 추종과 속도 조절 | 낮음 |
| DWB | 속도 후보별 궤적 생성·Critic 평가 | 보통 |
| MPPI | 여러 제어 시퀀스를 샘플링하고 궤적 비용으로 갱신 | 설정에 따라 높음 |

[제공된 Controller 비교 그림](../ref/ROS2/2026-12-23_RPP_DWB_MPPI_비교.png)은 계산 방식의 개념도다. 선 개수가 실제 샘플 수를 뜻하거나 알고리즘의 성능 순위를 보장하지는 않는다.

### MPPI는 표시 기능부터 한 항목씩 비교

```text
visualize → publish_optimal_trajectory → batch_size → time_steps
```

먼저 표시·발행 부담을 비교한 다음 후보 수와 예측 길이를 조절한다. 이후 voxel 지도 발행, Costmap 전체 발행, 격자 해상도를 각각 독립 비교한다. 샘플과 예측 길이를 줄이면 계산량은 줄일 수 있지만 회피·추종 품질도 달라질 수 있다. `model_dt`를 바꿀 때는 제어 주기와 `time_steps × model_dt`의 예측 시간도 함께 확인한다.

전달된 설정 설명상 활성 레이어는 local의 voxel·inflation, global의 static·obstacle·inflation이다. nvblox와 local static은 정의만 있고 `plugins` 목록에는 없다. YAML에 설정 블록이 있다는 사실만으로 활성화됐다고 볼 수 없다. 전체 Costmap·MPPI 설정 파일은 아직 전달되지 않아 설치본과 실제 활성값은 추가 대조가 필요하다.

### AMCL·BT에서 확인한 설정

- AMCL은 `likelihood_field`, `max_beams=60`, 파티클 500~2000개다. 빔·파티클 수 감소는 실험 후보이며 재위치추정과 정확도를 확인해야 한다.
- `laser_max_range=100.0`은 AMCL 설정의 상한이다. 실제 센서와 전처리의 유효 범위를 100 m로 늘리는 것은 아니다.
- `tf_broadcast=true`이므로 Cartographer와 같은 `map → odom`을 중복 발행하지 않도록 한다.
- AMCL `transform_tolerance=1.0`은 발행 TF의 미래 유효시간에 쓰인다. 다른 노드의 동명 파라미터와 의미가 같다고 가정하지 않는다.
- BT의 `bt_loop_duration=10 ms`는 명목상 100 Hz 틱이며 Controller 주기와 별개다. Groot 모니터링과 introspection은 비활성 설정이다.
- 설정에 `base_footprint`와 `base_link`가 함께 등장하므로 실제 TF 연결을 확인한다. launch 치환용 `KEEPOUT_ZONE_ENABLED`·`SPEED_ZONE_ENABLED`도 일반 bool 값처럼 취급하지 않는다.

### Pi에서의 판정 기준

20 Hz 제어의 주기 예산은 50 ms다. P95 40 ms 이하는 이번 자료의 초기 목표이지 측정 결과가 아니다. P95만 보면 나머지 지연을 놓칠 수 있어 실제 제어 주기와 누락률도 함께 기록한다.

코어별 CPU, RSS, 온도, 제어 지연, 목표 도달률, 최소 장애물 거리를 같은 경로·센서 조건에서 반복 비교한다. 실물은 저속·비상정지 확보 후 확인하고, 연산량을 줄이려고 footprint나 센서 범위를 실제 안전 조건과 다르게 축소하지 않는다. 설치된 Nav2 버전의 파라미터 지원 여부도 확인한다. 아직 전후 측정값이 없어 특정 Controller나 설정이 최적이라고 결론 내리지는 않았다.
