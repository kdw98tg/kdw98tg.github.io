---
layout: post

title: "[Docker] PostgreSQL 컨테이너 띄우기 (볼륨으로 데이터 유지)"

excerpt_image: /assets/images/thumbnails/docker.png

categories:
  - Docker

tags:
  - Docker
  - PostgreSQL
  - Database

toc: true
toc_sticky: true

published: true

date: 2026-11-30
last_modified_at: 2026-11-30
---

## 들어가며

[프론트엔드 이미지 빌드하고 실행하기](/docker/2026/11/30/Docker-프론트엔드-이미지-빌드하고-실행하기.html)에 이어서, 이번에는 백엔드가 사용할 **PostgreSQL을 Docker 컨테이너로 띄우는 방법**을 정리합니다.

프론트엔드는 내 코드를 이미지에 넣어야 하기 때문에 프로젝트 루트에 Dockerfile을 직접 만들어서 관리했습니다. 반면 PostgreSQL은 내 코드를 넣을 필요가 없으므로, **Docker Hub의 공식 이미지를 그대로 받아서** 실행하면 됩니다.

## 1. 볼륨 만들기

컨테이너는 삭제하면 안에 있던 데이터도 함께 사라집니다. DB 데이터는 컨테이너를 지우거나 새로 만들어도 남아 있어야 하므로, 데이터를 저장할 **볼륨**을 먼저 만듭니다.

```bash
docker volume create pgdata
```

볼륨에 대한 자세한 내용은 [포트 매핑, 환경변수, 볼륨](/docker/2026/11/30/Docker-포트-매핑-환경변수-볼륨.html) 글에 정리해 두었습니다.

## 2. PostgreSQL 컨테이너 실행

```bash
docker run -d --name db \
  -e POSTGRES_USER=app \
  -e POSTGRES_PASSWORD=app \
  -e POSTGRES_DB=app \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:17
```

| 옵션 | 설명 |
| --- | --- |
| `-d` | 백그라운드로 실행 |
| `--name db` | 컨테이너 이름을 `db`로 지정 |
| `-e POSTGRES_USER=app` | 생성할 DB 사용자 이름 |
| `-e POSTGRES_PASSWORD=app` | 그 사용자의 비밀번호 |
| `-e POSTGRES_DB=app` | 처음 실행할 때 만들 데이터베이스 이름 |
| `-p 5432:5432` | 내 컴퓨터의 5432 포트를 컨테이너의 PostgreSQL 포트(5432)에 연결 |
| `-v pgdata:/var/lib/postgresql/data` | 앞에서 만든 `pgdata` 볼륨을 PostgreSQL의 데이터 경로에 연결 |
| `postgres:17` | PostgreSQL 17 버전 공식 이미지 |

> 여기서 사용자 이름과 비밀번호를 `app`으로 둔 것은 로컬 연습용입니다. 실제 서버에 배포할 때는 추측하기 어려운 비밀번호를 쓰고, 명령어에 직접 적기보다 환경변수 파일로 분리하는 것이 좋습니다.

### 17 버전으로 고정한 이유

태그 없이 `postgres`만 쓰면 최신 버전이 받아지는데, **PostgreSQL 18 이미지부터는 데이터가 저장되는 경로가 바뀌었습니다.** 위 명령어처럼 볼륨을 `/var/lib/postgresql/data`에 연결하는 방식은 17 버전 기준이라, 버전을 `postgres:17`로 고정했습니다.

이렇게 버전을 명시해 두면 나중에 이미지를 다시 받아도 같은 버전으로 실행되기 때문에, 예상하지 못한 변경으로 데이터 경로가 어긋나는 일을 막을 수 있습니다.

## 3. 실행 확인

컨테이너 로그로 PostgreSQL이 정상적으로 떴는지 확인합니다.

```bash
docker logs -f db
```

`-f`는 로그를 계속 따라가며 출력하는 옵션입니다. 확인이 끝나면 `Ctrl + C`로 빠져나오면 됩니다. (컨테이너는 계속 실행됩니다.)

## 4. DB에 직접 접속해서 쿼리 실행

컨테이너 안의 `psql`로 DB에 접속합니다.

```bash
docker exec -it db psql -U app -d app
```

* `docker exec -it db`: 실행 중인 `db` 컨테이너에서 명령어를 대화형으로 실행
* `psql -U app -d app`: `app` 사용자로 `app` 데이터베이스에 접속

접속한 뒤 테이블을 만들고 데이터를 넣어 봅니다.

```sql
CREATE TABLE memo (id serial PRIMARY KEY, content text);
INSERT INTO memo (content) VALUES ('도커에서 첫 데이터');
SELECT * FROM memo;
```

`SELECT` 결과에 방금 넣은 데이터가 나오면 PostgreSQL 컨테이너가 정상적으로 동작하는 것입니다. `psql`에서는 `\q`로 빠져나올 수 있습니다.

## 정리

| 명령어 | 설명 |
| --- | --- |
| `docker volume create pgdata` | DB 데이터를 저장할 볼륨 생성 |
| `docker run ... postgres:17` | 환경변수, 포트, 볼륨을 지정해 PostgreSQL 실행 |
| `docker logs -f db` | 실행 로그 확인 |
| `docker exec -it db psql -U app -d app` | 컨테이너 안의 psql로 DB 접속 |

* 내 코드가 필요 없는 DB는 Dockerfile 없이 공식 이미지를 그대로 사용
* 컨테이너가 사라져도 데이터가 남도록 볼륨을 연결
* 18 버전부터 데이터 경로가 바뀌었으므로 버전을 `postgres:17`로 고정

다음 글 [Spring Boot 백엔드 컨테이너 띄우기](/docker/2026/12/01/Docker-Spring-Boot-백엔드-컨테이너-띄우기.html)에서는 백엔드를 컨테이너로 실행해서 이 DB의 데이터를 조회해 봅니다.
