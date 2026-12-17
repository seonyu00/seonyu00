# 김선유 · 백엔드 개발자

웹에서 내린 명령이 실제 장비에 도달하고, 장비가 보낸 위치가 지도에 기록되는 과정을 개발했습니다.
**장비가 응답하지 않거나 데이터베이스가 멈췄을 때도 작업 기록을 지키는 방법**에 관심이 있습니다.

**[관제 데모 체험하기 ↗](https://autonomous-mower.vercel.app/demo/index.html)**　 ·　 [포트폴리오 PDF](https://github.com/seonyu00/autonomous-mower/blob/main/docs/mower-portfolio.pdf)　 ·　 [소스 코드](https://github.com/seonyu00/autonomous-mower)　 ·　 [자동 테스트](https://github.com/seonyu00/autonomous-mower/actions/workflows/verify.yml)

## 자율주행 예초기 관제 시스템

3인 캡스톤 팀에서 팀장을 맡아 **관제 웹, Spring Boot 서버, DB, Jetson 통신과 배포**를 담당했습니다. 팀원들이 개발한 자율주행·하드웨어 모듈을 연결해 웹에서 수동 주행 명령으로 실제 모터를 구동하고, 작업이 끝나면 GPS 경로를 다시 볼 수 있게 했습니다.

[![왼쪽은 GPS 궤적 재생, 오른쪽은 야간 주행 영상](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/showcase/field-run.gif)](https://autonomous-mower.vercel.app/demo/index.html)

<sub>팀의 야간 주행 시험 기록입니다. 이미지를 누르면 로그인 없이 데모를 볼 수 있습니다.</sub>

### 좌표 하나를 추가할 때, 왜 경로 전체를 읽어야 할까?

기존 좌표를 지우고 다시 쓰던 문제를 해결한 뒤에도 새 순번을 계산하려고 경로 전체를 읽고 있었습니다. 진행 중인 작업 행을 잠근 뒤 인덱스로 다음 순번을 찾도록 바꿨습니다.

| 검증 항목 | 결과 | 측정 조건 |
| :--- | :--- | :--- |
| [GPS 한 건 추가](https://github.com/seonyu00/autonomous-mower/commit/4341141) | **197.1 → 9.4 ms** | 격리 DB · 합성 좌표 10만 건 · 30회 중앙값 |
| [기존 행 재삽입 방지](https://github.com/seonyu00/autonomous-mower/blob/db68f30/backend/src/test/java/com/autonomousmower/history/service/AutonomousRunIncrementalTest.java#L46-L74) | **삽입 300건 · 삭제 0건** | 좌표 300개 입력 후 PostgreSQL 트리거로 집계 |
| [작업 이력 API](https://github.com/seonyu00/autonomous-mower/blob/main/tools/benchmark_history_api.py) | **p95 271 ms · 6,270건 성공** | 로컬 시험 · 동시 100명 · 응답당 좌표 3,600개 · 약 10초 |

짧은 부하 시험에서 동시 사용자를 50명에서 100명으로 늘리자 처리량은 2.4% 늘었지만 p95는 약 2.1배로 길어졌습니다. [전체 측정 결과와 한계](https://github.com/seonyu00/autonomous-mower/commit/49faed2)

### 장애를 재현하고 확인한 결과

- **[DB 연결 중단](https://github.com/seonyu00/autonomous-mower/commit/4c79678)**　SQLite에 모의 신호 6건을 보관했습니다. 파일을 다시 열어도 6건이 남아 있었고, DB 복구 후 중복 좌표 없이 대기열이 비었습니다.
- **[첫 영상 지연](https://github.com/seonyu00/autonomous-mower/commit/8624947)**　Jetson 인코더의 기준 프레임 간격을 약 1초로 조정했습니다. 배포 웹에서 시작 요청부터 첫 프레임 수신 표시까지 3회 평균 3.444초가 걸렸습니다.

[시스템 설계와 데이터 흐름](https://github.com/seonyu00/autonomous-mower#데이터와-명령-흐름)　 ·　 [GPS 저장 방식 변경](https://github.com/seonyu00/autonomous-mower/commit/db68f30)　 ·　 [동시 편집 충돌 테스트](https://github.com/seonyu00/autonomous-mower/commit/02cbd36)

## 프로젝트에 사용한 기술

![Java 21, Spring Boot](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/server.svg)
![PostgreSQL, PostGIS](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/data.svg)

![React, TypeScript, Vite](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/web.svg)
![MediaMTX, WebRTC](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/video.svg)

![Docker Compose, Eclipse Mosquitto, Node.js](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/dev.svg)
