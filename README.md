# 김선유 · 백엔드 개발자

자율주행 예초기의 웹 관제 시스템과 기사 간 유사도를 활용한 뉴스 추천 서비스를 개발했습니다.
**장애가 생겨도 지켜야 할 데이터를 먼저 정합니다.** 예초기에서는 DB 연결이 끊겼을 때의 주행 기록을, 뉴스 서비스에서는 일부 데이터가 손상됐을 때의 정상 추천 결과를 테스트로 확인했습니다.

[**포트폴리오 PDF ↗**](https://github.com/seonyu00/autonomous-mower/blob/main/docs/mower-portfolio.pdf)　 ·　 [예초기 관제 데모 ↗](https://autonomous-mower.vercel.app/demo/index.html)　 ·　 [Daily Widget 데모 ↗](https://seonyu00.github.io/daily-widget/)

## 01　자율주행 예초기 관제 시스템

[소스 코드](https://github.com/seonyu00/autonomous-mower)　 ·　 [자동 테스트](https://github.com/seonyu00/autonomous-mower/actions/workflows/verify.yml)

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

### 관제 시스템 기술 스택

![Java 21, Spring Boot](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/server.svg)
![PostgreSQL, PostGIS](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/data.svg)

![React, TypeScript, Vite](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/web.svg)
![MediaMTX, WebRTC](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/video.svg)

![Docker Compose, Eclipse Mosquitto, Node.js](https://raw.githubusercontent.com/seonyu00/autonomous-mower/main/docs/stack/dev.svg)

## 02　Daily Widget · 뉴스 추천 서비스

[**뉴스 데모 체험하기 ↗**](https://seonyu00.github.io/daily-widget/)　 ·　 [소스 코드](https://github.com/seonyu00/daily-widget)　 ·　 [자동 테스트](https://github.com/seonyu00/daily-widget/actions/workflows/test.yml)

관심 키워드로 첫 기사를 고르고, 읽고 있는 기사와 주제가 비슷한 글을 이어서 볼 수 있습니다. 팀 프로젝트에서 뉴스 화면 개발로 시작해 프론트엔드와 백엔드 개발에 참여했습니다.

[![풍력을 관심 키워드로 선택한 뒤 공장 기사를 열고 관련 기사를 보관하는 과정](assets/daily-widget.gif)](https://seonyu00.github.io/daily-widget/)

<sub>화면을 누르면 가입 없이 체험할 수 있습니다. 데모에서는 가상 기사 12편과 예시 벡터로 미리 계산한 추천 결과를 사용합니다.</sub>

### 기사 하나의 데이터가 깨지면 나머지 추천은 어떻게 될까?

공개 데모의 첫 화면은 **관심 키워드가 많이 겹치는 기사**를 먼저 보여줍니다. 실제 서비스의 관련 기사 API는 **본문 임베딩의 코사인 유사도**를 비교해 0.7을 초과한 기사 중 최대 5편을 추천합니다.

후속 작업에서 추천 후보를 한 건씩 검증하도록 개선했습니다. 잘못된 JSON 하나 때문에 전체 요청이 실패하거나, 비교할 수 없는 벡터가 순위에 섞이는 일을 막기 위해서입니다.

| 테스트 조건 | 확인한 결과 |
| --- | --- |
| 정상 후보 2건에 깨진 JSON, 영벡터, 차원 불일치, 누락값을 섞어 입력 | 정상 후보만 **1.0 → 0.8** 순으로 반환 |
| 유사도 기준값과 그보다 높은 값을 함께 입력 | **0.7 제외 · 0.8 포함** |

[추천 함수](https://github.com/seonyu00/daily-widget/blob/main/utils/relatedNews.js)　 ·　 [경계값과 예외 처리 테스트](https://github.com/seonyu00/daily-widget/blob/main/tests/related.test.js)　 ·　 [API 명세](https://github.com/seonyu00/daily-widget/blob/main/api_specification.md)

**기술 스택**　Node.js · Express · Sequelize · MySQL · JavaScript
