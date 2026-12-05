# Robot Scope — ROS 2 로봇 관측·매핑·주행 대시보드

Robot Scope는 ROS 2 로봇의 센서, 지도, 자율주행과 경로 계획을 한 브라우저에 모아 운영자가 상태를 확인하고 실패를 진단하도록 돕습니다. Ubuntu ROS 호스트에서 FastAPI 웹 서비스가 실행되며, 브라우저는 Cockpit에서 카메라·LiDAR와 주행 준비 상태를 보여 줍니다. 저장된 주행 기록과 지도를 분석하는 오프라인 워크벤치는 ROS와 로봇 없이 실행할 수 있습니다. [아키텍처](docs/ARCHITECTURE.md) · [오프라인 지도 작업](docs/OFFLINE_WORKBENCH.md)

영문 제품명은 *ROS2 Autonomous Mobile Robot Mapping, Navigation and Control Dashboard*입니다.

## 장비 없이 시작하기

저장소 루트에서 Python 3.10 이상의 가상환경을 만들고 오프라인 분석 의존성을 설치합니다. 아래 명령은 macOS arm64와 Python 3.13에서 확인했습니다.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-offline-slam.txt
.venv/bin/python -m robot_dashboard.offline_slam.workbench --root runtime/workbench --port 8092 --synthetic-demo
```

브라우저에서 `http://127.0.0.1:8092/`를 열고 **확장 기능 → 여러 지도 병합**을 선택하면 합성 지도 두 개로 정합 후보를 검토할 수 있습니다. **주행 기록 보정**은 키프레임과 원본 스캔이 담긴 기록을 입력받아 궤적을 보정하고 새 지도와 ZIP을 저장합니다. 예제 데이터 생성과 결과 저장은 지정한 작업 디렉터리 안에서 이뤄집니다. 서버는 터미널에서 Ctrl+C로 종료합니다. [입력 형식과 예제](docs/OFFLINE_WORKBENCH.md)

경로 계획의 신호 전환 시나리오는 서버 없이 재생할 수 있습니다. 결과 JSON에서 다음 안내와 외부 호출 횟수를 확인합니다.

```sh
.venv/bin/python scripts/replay_route_planner_scenario.py --scenario tests/fixtures/route_planner/scenarios/traffic-red-to-green.json
```

## 기능과 검증 범위

| 기능 | 현재 사용할 수 있는 경로 | 검증 기록과 남은 조건 |
|---|---|---|
| Cockpit·보드 자원 | 카메라, 3D LiDAR, Safety HUD, 저장 레이아웃과 Jetson 자원 추이를 표시합니다. | [Cockpit 운영](docs/COCKPIT_OPERATOR_GUIDE.md) · [자원 측정 기준](docs/JETSON_RESOURCE_MONITOR.md) |
| 매핑·저장 지도 | Live Mapping에서 LiDAR/FAST-LIO 또는 Stereo VSLAM을 선택합니다. Saved Maps에서 지도와 미리보기를 관리합니다. | Stereo 시작·궤적·저장은 현장 기록이 있습니다. IMU 기반 VIO와 native 지도 재위치추정에는 별도 검증이 필요합니다. [멀티 SLAM 인계](docs/multi-slam/HANDOFF.md) · [Isaac ROS 관측 결과](docs/experiments/isaac-vslam/RESULTS.md) |
| Nav2·미션 경로 | 저장 지도, 초기 위치, 준비 상태와 제어 권한을 확인한 뒤 목표를 보냅니다. E1 경로를 컴파일해 STOP/TASK 단계를 관리합니다. | 단일 목표 이동·정지를 관측했습니다. CORRIDOR/STRICT 모드는 런타임에서 차단합니다. [주행 기록](docs/operational-3d-navigation/PROGRESS.md) · [미션 경로 인계](docs/mission-route/HANDOFF.md) |
| 경로 계획·도식 | 저장 지도 위에서 경로를 편집하거나 도식에서 주문·신호·마커를 수동 기록합니다. | 식당별 준비 시간은 브라우저의 추정값입니다. [공간 편집](docs/TRACK_E1_SPATIAL_EDITOR.md) · [도식 검증](docs/COMPETITION_SCHEMATIC_ACCEPTANCE.md) · [주문서 기록](docs/ROUTE_PLANNER_GROUPED_ORDER_SHEETS.md) |
| 인지·재생 | 데이터셋 수집, 탐지만 수행하는 어댑터, shadow/replay와 관측 표시를 지원합니다. | 현장 모델의 정확도나 주행 승인은 별도 검증 대상입니다. [인지 통합 기록](docs/integration-acceptance/INTEGRATION_20261027.md) · [shadow runtime](docs/PERCEPTION_SHADOW_RUNTIME.md) |

제어에는 명시적인 ARM, deadman, watchdog과 제한된 명령 목록을 적용합니다. Settings의 SOFTWARE STOP과 로봇 쪽 브리지가 각각 맡는 역할은 운영 문서에서 확인할 수 있습니다. [운영 안내](docs/OPERATOR_GUIDE.md) · [호스트별 책임](docs/TOPOLOGY.md)

### 현장에서 확인한 결과

- 10월 30일 근거리 회전 목표에서 Nav2가 `SUCCEEDED`를 반환했습니다. 정지 후 측정한 방향 오차는 0.10 rad 허용값을 벗어났고, 같은 날 두 번째 접근 목표는 취소됐습니다. 11월 15일에는 전진 후 `command_timeout`으로 취소된 사례도 있습니다. 전체 경기 완주와 정밀 도착은 미확인입니다. [10월 두 목표의 측정](docs/operational-3d-navigation/GOAL_HEADING_FIELD_CHECK_20261030.md) · [11월 취소 원인](docs/GOAL_COMMAND_TIMEOUT_20261115.md) · [후속 진단](docs/FIELD_DIAGNOSTICS_REPAIR_20261116.md)
- 11월 19일 경기장 매핑 자료에는 세 번 저장한 3D PCD와 2D 지도 7종, 좌우 경로의 CSV·JSON 및 파일별 체크섬이 있습니다. 날짜별 원본과 공통 좌표계로 변환한 경로를 함께 제공합니다. [지도·궤적 아카이브](assets/field-mapping/2026-11-19/README.md)

2026년 9월 28일에 촬영한 실제 Cockpit과 Live Mapping 화면입니다. 촬영 당시에는 수신 중인 LiDAR를 읽기 전용으로 관측했습니다.

| Cockpit | Live Mapping |
|---|---|
| ![Cockpit의 LiDAR와 DISARMED 상태](docs/images/readme/02_cockpit_live_lidar.png) | ![Live Mapping 화면의 LiDAR 관측](docs/images/readme/03_mapping_live_lidar.png) |

## Ubuntu·ROS 2 설치와 운영

| 용도 | 대상 환경 |
|---|---|
| Generic 센서·지도 관측 | Ubuntu 22.04/Humble 또는 24.04/Jazzy, x86_64·arm64 |
| Go2 제어·XT16·Nav2 | Ubuntu 22.04/Humble. Jetson, 전용 네트워크, 제조사 드라이버와 FAST-LIO 등 프로필별 의존성 필요 |

처음 설치할 때는 설치 가이드의 `observer` dry-run으로 호스트와 ROS 구성을 검사합니다. 구성 완료 후 Generic 호스트는 `scripts/run_generic.sh`로 시작합니다. Go2 내부 Orin NX 단독 운영에는 `go2-onboard` 프로필의 설치·인수 절차를 따릅니다. 장비 절차의 검증 환경은 각 인수 기록에 명시돼 있습니다. [설치](docs/INSTALL.md) · [의존성](docs/DEPENDENCIES.md) · [온보드 이전](docs/GO2_ONBOARD_MIGRATION.md) · [하드웨어 인수](docs/HARDWARE_ACCEPTANCE.md)

## 저장소 안내

| 경로 | 내용 |
|---|---|
| [robot_dashboard/](robot_dashboard/) | FastAPI 앱, 웹 UI, 지도·주행 로직, 오프라인 분석 |
| [ros2/](ros2/) · [config/](config/) | ROS 2 패키지와 호스트·로봇별 프로필 |
| [scripts/](scripts/) · [deploy/](deploy/) | 설치·실행·진단 도구와 서비스 구성 |
| [tests/](tests/) · [experiments/](experiments/) | Python·JavaScript·브라우저 회귀 검사와 개별 실험 |
| [docs/](docs/) · [assets/](assets/) | 운영 절차, 현장 기록, 화면 및 지도 자료 |

`main`이 통합 기준입니다. 기본 개발 흐름과 커밋 전 검사 명령은 저장소 작업 지침에 있습니다. 별도 PR로 요청된 변경은 작업 브랜치에서 검토하고, 정리한 과거 브랜치의 tip은 `archive/` 태그로 찾을 수 있습니다. [저장소 작업 지침](AGENTS.md)

[문제 해결](docs/TROUBLESHOOTING.md) · [업데이트와 롤백](docs/UPDATE_ROLLBACK.md) · [라이선스](LICENSE) · [외부 자산 출처](THIRD_PARTY_NOTICES.md)
