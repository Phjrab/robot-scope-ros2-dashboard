# 2026-12-05 브랜치 정리 · robot-scope-ros2-dashboard

최초 원격 브랜치는 21개(main 1, integration 1, review 19)였고 열린 PR은 0개였다. 정리 PR에서는 4개 원본에서 누락된 파일 5개를 복원한다. 원본 20개의 삭제는 보류 중이다.

## 브랜치별 판정

대조 기준은 [main 46ed350](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/46ed350eac44fd890b05f4b208982b36712c558b)이다. 원격 HEAD 별칭은 집계에서 제외했다. ‘고유’는 merge-base에서 tip까지 트리 항목이 바뀐 경로 수다. ‘상이’는 그 경로 중 기준 main과 tip의 파일 내용·모드·존재 여부가 다른 수다. 이름 변경을 분리해 원래 경로도 셌다. 이미 병합된 tip은 merge-base와 같아 두 수치가 0이다. OPEN 17개는 모두 고유 패치가 있으며 서로 다른 미병합 tip의 조상인 경우는 없었다.

| 브랜치 | tip | 분류 | 고유 | 상이 | 조치 | 백업 태그 | 관련 PR | 근거 |
|---|---|---|---:|---:|---|---|---|---|
| `integration/20261101-expansion` | [`ae41a9b6cf`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/ae41a9b6cf5cf5c7c133e818e3fad4693eb2053e) | MERGED | 0 | 0 | 삭제 예정 | `archive/integration/20261101-expansion` (예정) | — | I0 통합 tip. ae41a9b가 main 이력에 포함된다. |
| `review/20261024-c1-ci-integration` | [`2034cc7284`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/2034cc72842ebda1e73f39d12021fb898e75e0b8) | OPEN | 7 | 3 | 아카이브 예정 | `archive/review/20261024-c1-ci-integration` (예정) | — | cddec81이 CI와 브라우저 fixture 수정 두 건을 인수했다. 다른 세 파일은 이후 main에서 갱신했다. |
| `review/20261024-c1-integration-r2` | [`7777f47165`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/7777f471654d6da0afd3580a870d80b7b0b3eb4d) | MERGED | 0 | 0 | 삭제 예정 | `archive/review/20261024-c1-integration-r2` (예정) | [#3](https://github.com/Phjrab/robot-scope-ros2-dashboard/pull/3) | PR #3이 해당 tip을 병합했다. merge commit d6e3fe9. |
| `review/20261024-c2-mission-adapter` | [`2f85adbb19`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/2f85adbb19da9c0ace02e561e54474cbf57b7c9b) | OPEN | 28 | 3 | 아카이브 예정 | `archive/review/20261024-c2-mission-adapter` (예정) | — | 50ad488이 0dd534f의 설정 바인딩을 인수했다. 남은 차이는 보고서 2개와 main에 추가된 STOP 경합 테스트다. |
| `review/20261024-c3-nav2-benchmark` | [`8aef2fb972`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/8aef2fb972af1358929774b85b642b6fc5f6c06b) | OPEN | 103 | 53 | 아카이브 예정 | `archive/review/20261024-c3-nav2-benchmark` (예정) | — | Round 7의 단일 사례에서 격자 경로 연결성은 개선됐으나 목표 도달·진행·실행 시간 조건이 미달이었다. 채택 보류 결론과 실험 runner는 원본에 보존한다. |
| `review/20261024-c4-traffic-replay` | [`ed8ce49692`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/ed8ce496928c7ba61f33b5d02e839bbce59d6687) | OPEN | 52 | 18 | salvage 후 아카이브 예정 | `archive/review/20261024-c4-traffic-replay` (예정) | 정리 PR | 2862d80이 detection-only 처리 경로를 인수했다. 미채택 신호 검출기는 보존하고, C1이 인용하는 라벨 인계 문서를 복원한다. |
| `review/20261024-d0-vm-offline` | [`83d30385df`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/83d30385dfe311b5559cb61b8efefee7eed82cea) | OPEN | 489 | 396 | 아카이브 예정 | `archive/review/20261024-d0-vm-offline` (예정) | — | C3가 사용하는 24개 고정 입력은 83f4ee8로 공급된다. Round 9의 lifecycle patch는 당시 runner 해시 전용이고 현재 runner와 일치하지 않는다. |
| `review/20261024-l1-lidar-stale` | [`d8c3be6553`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/d8c3be6553910dda2bf0e87b22545ff5a59b0be5) | OPEN | 7 | 7 | 아카이브 예정 | `archive/review/20261024-l1-lidar-stale` (예정) | — | 5339e3b의 stale 표시를 인수했고 2862d80에서 샘플링과 복구를 반영했다. 이후 리뷰 문서는 당시 anchor 진단이다. |
| `review/20261026-i1-map-seed` | [`ca6e999639`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/ca6e999639ad0f7d267f62b44a366de4975be3f7) | MERGED | 0 | 0 | 삭제 예정 | `archive/review/20261026-i1-map-seed` (예정) | — | ca6e999가 main 이력에 포함된다. 후속 2862d80에 I1 인수가 기록돼 있다. |
| `review/20261029-x-c1-services` | [`8fd42bdd5a`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/8fd42bdd5a1cdf2b5bf26eeab830e071988ac7d3) | OPEN | 57 | 31 | 아카이브 예정 | `archive/review/20261029-x-c1-services` (예정) | — | b267f1f가 서비스·계약 35개를 선별 인수했다. 현재 라우터·scene의 권한 및 검증 변경은 3bcb1d5 등 후속 구현이다. |
| `review/20261029-x-c2-map-ui` | [`7625c87ede`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/7625c87ede2489143c44862d883e10fc1791df28) | OPEN | 60 | 45 | 아카이브 예정 | `archive/review/20261029-x-c2-map-ui` (예정) | — | b267f1f가 UI·fixture·테스트 22개를 인수했다. 7개는 이후 수정됐고 나머지 차이는 당시 화면·보고서와 출력이다. |
| `review/20261029-x-c3-scene-ui` | [`e394b09022`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/e394b090221c555cf0649021d132163596c19fe2) | OPEN | 125 | 106 | salvage 후 아카이브 예정 | `archive/review/20261029-x-c3-scene-ui` (예정) | 정리 PR | 83859c6이 24개를 인수했다. 현재 테스트가 사용하는 fixture의 ES 모듈 선언과 합성 응답 JSON을 복원한다. |
| `review/20261029-x-c4-runtime` | [`b7242fca7c`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/b7242fca7c1b863ef111978debe444b2a74cc3d3) | OPEN | 80 | 20 | salvage 후 아카이브 예정 | `archive/review/20261029-x-c4-runtime` (예정) | 정리 PR | f110bed에서 인수한 60개가 main과 일치한다. 남아 있는 ament_cmake 패키지에 필요한 CMakeLists.txt를 복원한다. 기존 native 실패 기록은 원본에 보존한다. |
| `review/20261029-x-d1-multimap` | [`203c144f6b`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/203c144f6b4a90966839c34b603ae12ee676cb12) | OPEN | 21 | 7 | 아카이브 예정 | `archive/review/20261029-x-d1-multimap` (예정) | — | b267f1f의 solver·생성기·테스트 14개가 일치한다. 차이는 당시 문서 5개와 결과 스냅샷 2개다. |
| `review/20261029-x-d2-perception` | [`7313f0a31c`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/7313f0a31c00ae87ae216b84ca41a23804e91917) | OPEN | 20 | 8 | salvage 후 아카이브 예정 | `archive/review/20261029-x-d2-perception` (예정) | 정리 PR | f110bed의 소스·테스트 12개가 일치한다. 보존된 과거 VM 전용 실행기가 읽는 누락된 입력 목록을 복원한다. |
| `review/20261029-x-d3-collision-sim` | [`0bb91b70b4`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/0bb91b70b4ffd3801a5a5562637309eb595813c9) | OPEN | 32 | 11 | 아카이브 예정 | `archive/review/20261029-x-d3-collision-sim` (예정) | — | f110bed에서 인수한 코드·테스트·URDF·라이선스 21개가 일치한다. 나머지는 검증 기록 10개와 브랜치 전용 workflow다. |
| `review/20261030-c0-3d-field-sweep` | [`5bdd038e44`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/5bdd038e44455ec8b0bee40745481087a11130a3) | OPEN | 13 | 8 | 아카이브 예정 | `archive/review/20261030-c0-3d-field-sweep` (예정) | — | 8eb2305가 두 고유 커밋을 이식했다. 13개 중 12개는 이식 당시 일치했고 라우터에는 main의 수동 2D 검사도 남겼다. |
| `review/20261030-x-c5-ui-usability` | [`2a51d9906c`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/2a51d9906c39bd332191ce4c570b4152f13c2676) | OPEN | 114 | 106 | 아카이브 예정 | `archive/review/20261030-x-c5-ui-usability` (예정) | — | UI 구현 2개와 테스트 6개가 일치한다. 나머지는 리뷰 문서·화면 104개와 실험 기록 2개다. |
| `review/20261030-x-c6-run-review` | [`23da4f7360`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/23da4f7360dbc0336496a6cd4c8b2e664062af74) | OPEN | 34 | 13 | 아카이브 예정 | `archive/review/20261030-x-c6-run-review` (예정) | — | 99dd359에서 CLI의 설치된 계약 검증과 슬라이더 탐색을 조정했다. 다른 11개는 과거 리뷰 기록이다. |
| `review/20261030-x-c7-capacity-diagnostics` | [`ec724dafd3`](https://github.com/Phjrab/robot-scope-ros2-dashboard/commit/ec724dafd33db92ecb27db17e0bdd2eee5a30455) | OPEN | 46 | 31 | 아카이브 예정 | `archive/review/20261030-x-c7-capacity-diagnostics` (예정) | — | 8e22f6f와 974653f에서 고정 의존성과 루프백 HTTP 검사를 위해 4개를 수정했다. 다른 27개는 원래 경로의 CI·실험 기록이다. |


## 복구 파일과 채택 근거

다섯 파일의 바이트가 각각의 원본 tip과 일치한다.

- `docs/mission-competition/traffic-input/EMITTER_DATA_REQUEST.md`는 C1 Round 5에서 인용한 공개 라벨 형식과 녹화 단위 분리 기준이다. [C1 인계](../parallel-review/20261024/C1/ROUND5.md)
- `experiments/expansion_20261029/c3_scene_ui/package.json`은 fixture.js의 ES 모듈 형식을 선언한다. 자동 형식 판별을 끈 Node에서 `SCENARIOS` named import가 실패하는 현상을 재현했다.
- `docs/parallel-expansion-20261029/C3/evidence/round2-v02/PREDICTED_CONTACT.http-body.json`은 paused_browser.mjs가 시작 시 읽는 합성 응답이다. 일시정지 중 C1 만료 통지를 재생하는 회귀 사례의 입력이다.
- `ros2/robot_scope_obstacle_adapter/CMakeLists.txt`는 package.xml의 빌드 방식에 맞춰 기존 launch와 config를 설치한다. 원래 launch의 기본값은 disabled다.
- `experiments/expansion_20261029/d2_perception/known_environment_blocks.json`은 해당 실험 runner가 직접 읽는 36건의 과거 VM 제약 목록이다. 현재 정리 검사는 표준 테스트 탐색 명령으로 수행했다.

10월 24일의 인수 범위는 [C1 Round 4](../parallel-review/20261024/C1/ROUND4.md)에 기록돼 있다. C3 Round 7과 D0 Round 9는 각 tip에서 원본 결론과 실행 조건을 확인할 수 있다. [C3 Round 7](https://github.com/Phjrab/robot-scope-ros2-dashboard/blob/8aef2fb972af1358929774b85b642b6fc5f6c06b/docs/parallel-review/20261024/C3/ROUND7.md) · [D0 Round 9](https://github.com/Phjrab/robot-scope-ros2-dashboard/blob/83d30385dfe311b5559cb61b8efefee7eed82cea/docs/parallel-review/20261024/D0/ROUND9.md)

I0는 리뷰 브랜치 10개에서 258개 경로를 선별 인수했다. C0의 후속 이식은 별도 기록으로 확인했다. [I0 인수 목록](../integration/i0/INTEGRATION_MATRIX.md) · [파일별 원본 해시](../integration/i0/SOURCE_LOCK.json) · [보존 결정](../release/i0-main-20261102/BRANCH_RETIREMENT.json) · [C0 통합 기록](../coordination/C0_MAIN_INTEGRATION_20261110.md)

C3 리뷰 전용 push workflow는 브랜치가 삭제되면 해당 이름으로 트리거되지 않는다. 당시 workflow는 원본 tip에서 복구할 수 있다. I0 workflow는 main push와 수동 실행을 지원한다. CI 및 재현 도구의 고정 입력은 커밋 SHA로 조회한다.

## 검사와 보류

JavaScript 기본 테스트 781개, C3 ES 모듈 테스트 22개, 프런트엔드 구문 136개, Ruff, mypy 설정 범위 4개 파일, 추적 파일 비밀값 검사 및 원본 Git blob 대조가 통과했다. C4는 package.xml의 빌드 방식과 설치 입력 경로를 대조했다. 로컬에 ROS Humble/ament_cmake가 없어 native 빌드는 미실행이다. 장치 운용은 0회다.

로컬 macOS 전체 Python 탐색과 C3 브라우저 회귀의 최종 결과를 확인 중이다. 첫 브라우저 실행은 Chromium 11/11, WebKit 7/11로, WebKit의 실시간 pose 및 일시정지 사례 4개가 실패했다. 복원한 JSON을 쓰는 C1 만료 통지 사례는 두 엔진에서 통과했다. 병합 시에는 해당 PR의 CI 결과를 함께 확인한다.
