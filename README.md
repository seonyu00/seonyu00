# 김선유 · 백엔드와 실시간 관제

웹에서 보낸 명령이 장비에 도달하고, 현장 데이터가 다시 화면에 표시되는 과정을 개발합니다. 특히 **통신이 끊겼을 때 어떤 기록을 남기고, 복구 후 어떻게 중복 없이 처리할지**에 관심이 있습니다.

## [자율주행 예초기 관제 시스템](https://github.com/seonyu00/autonomous-mower#readme)

**[로그인 없이 체험하기 ↗](https://autonomous-mower.vercel.app/demo/index.html)**　·　[포트폴리오 PDF](https://github.com/seonyu00/autonomous-mower/blob/main/docs/mower-portfolio.pdf)　·　[설계와 코드](https://github.com/seonyu00/autonomous-mower#데이터와-명령-흐름)

3인 캡스톤 팀에서 **React 관제 웹, Spring Boot 서버, 데이터베이스, Jetson 통신과 배포**를 맡았습니다. 웹에서 실제 예초기의 주행 모터를 제어하고, 작업이 끝나면 GPS 기록을 지도에서 다시 볼 수 있도록 만들었습니다.

[![야간 시험에서 기록한 GPS 궤적과 실제 예초기 주행 영상](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/showcase/field-run.gif)](https://autonomous-mower.vercel.app/demo/index.html)

<sub>팀의 야간 주행 시험 · 왼쪽은 GPS 기록 재현, 오른쪽은 현장 촬영입니다.</sub>

## 코드로 보는 문제 해결

| 문제 | 설계와 검증 |
| --- | --- |
| [좌표를 추가할 때마다 경로 전체를 다시 저장했습니다.](https://github.com/seonyu00/autonomous-mower/commit/db68f30) | 저장 순번과 재생 순서를 분리했습니다. 격리 DB에서 GPS 300건을 입력하고 [트리거로 삽입 300건, 삭제 0건을 확인했습니다.](https://github.com/seonyu00/autonomous-mower/blob/db68f30/backend/src/test/java/com/autonomousmower/history/service/AutonomousRunIncrementalTest.java#L46-L74) |
| [DB가 멈추면 작업 종료 기록도 잃을 수 있었습니다.](https://github.com/seonyu00/autonomous-mower/commit/4c79678) | SQLite에 신호를 임시 보관했습니다. 격리 시험에서 DB 중단 중 받은 모의 신호 6건을 보존하고 복구 후 중복 좌표 없이 처리했습니다. |
| [영상 연결 후에도 첫 화면이 늦게 떴습니다.](https://github.com/seonyu00/autonomous-mower/commit/8624947) | Jetson 인코더의 기준 프레임 주기를 조정했습니다. 배포 웹에서 요청부터 프레임 수신 표시까지 3회 평균 3.444초를 측정했습니다. |

## 사용한 기술

![Java 21, Spring Boot](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/server.svg)
![PostgreSQL, PostGIS](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/data.svg)

![React, TypeScript, Vite](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/web.svg)
![MediaMTX, WebRTC](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/video.svg)

![Docker Compose, Mosquitto, Node.js](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/dev.svg)
