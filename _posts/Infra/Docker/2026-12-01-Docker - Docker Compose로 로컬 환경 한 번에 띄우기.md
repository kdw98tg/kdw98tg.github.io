---
layout: post

title: "[Docker] Docker Compose로 로컬 환경 한 번에 띄우기 (Nginx 리버스 프록시)"

excerpt_image: /assets/images/thumbnails/docker.png

categories:
  - Docker

tags:
  - Docker
  - Docker Compose
  - Nginx
  - Reverse Proxy

toc: true
toc_sticky: true

published: true

date: 2026-12-01
last_modified_at: 2026-12-01
---

## 들어가며

지금까지 프론트엔드, PostgreSQL, Spring Boot 백엔드를 각각 컨테이너로 띄워 봤습니다.

* [프론트엔드 이미지 빌드하고 실행하기](/docker/2026/11/30/Docker-프론트엔드-이미지-빌드하고-실행하기.html)
* [PostgreSQL 컨테이너 띄우기](/docker/2026/11/30/Docker-PostgreSQL-컨테이너-띄우기.html)
* [Spring Boot 백엔드 컨테이너 띄우기](/docker/2026/12/01/Docker-Spring-Boot-백엔드-컨테이너-띄우기.html)

그런데 매번 이미지를 빌드하고, 네트워크를 만들고, 컨테이너를 하나씩 `docker run`하는 과정이 번거롭습니다. 코드를 고칠 때마다 `build → rm → run`을 반복해야 하기도 합니다.

이번 글에서는 이 과정을 **Docker Compose** 파일 하나로 정리하고, 프론트엔드의 Nginx를 **리버스 프록시**로 사용해서 API 요청을 백엔드로 넘기는 구성까지 만들어 봅니다.

## 1. 기존 컨테이너 정리

손으로 띄웠던 컨테이너는 이름이 겹치지 않도록 먼저 지웁니다.

```bash
docker rm -f fe backend db
```

DB 데이터는 `pgdata` 볼륨에 남아 있으므로 컨테이너를 지워도 사라지지 않습니다. 이 볼륨은 뒤에서 Compose에 그대로 연결합니다.

## 2. Nginx를 리버스 프록시로 설정

목표는 브라우저가 **프론트엔드(`localhost:80`) 한 곳으로만 요청**하게 만드는 것입니다.

* `/`로 오는 요청은 React 빌드 결과물(정적 파일)을 응답
* `/api/`로 시작하는 요청은 백엔드 컨테이너로 전달

`frontend/nginx.conf`를 만듭니다.

```nginx
server {
    listen 80;

    # React 빌드 결과물(정적 파일)을 응답
    location / {
        root /usr/share/nginx/html;
        index index.html;
        # /about 같은 경로에서 새로고침해도 404가 나지 않도록 index.html로 넘김
        try_files $uri $uri/ /index.html;
    }

    # /api/로 시작하는 요청을 backend 컨테이너로 전달
    location /api/ {
        proxy_pass http://backend:8080;
    }
}
```

| 설정 | 설명 |
| --- | --- |
| `try_files $uri $uri/ /index.html` | 요청한 파일이 없으면 `index.html`을 응답. React Router처럼 클라이언트에서 경로를 처리할 때 필요 |
| `proxy_pass http://backend:8080` | `backend`는 Compose의 서비스 이름. 같은 네트워크 안에서는 서비스 이름으로 접근 가능 |

### proxy_pass 끝의 `/`

`proxy_pass` 주소 끝에 `/`를 붙이는지에 따라 백엔드로 전달되는 경로가 달라집니다.

| 설정 | `/api/memos` 요청이 전달되는 경로 |
| --- | --- |
| `proxy_pass http://backend:8080;` | `/api/memos` (그대로 전달) |
| `proxy_pass http://backend:8080/;` | `/memos` (`/api/` 부분이 잘림) |

백엔드의 컨트롤러가 `/api/memos`로 매핑되어 있으므로 끝에 `/`를 붙이지 않았습니다.

### 리버스 프록시를 쓰는 이유

브라우저 입장에서는 화면과 API가 모두 `localhost`라는 같은 주소에서 옵니다. 그래서 출처(Origin)가 달라서 생기는 **CORS 설정이 필요 없습니다.** 또한 백엔드 포트를 외부에 열 필요가 없어서, 바깥에서는 Nginx를 거쳐야만 백엔드에 접근할 수 있습니다.

## 3. 프론트엔드 수정

### Dockerfile에 nginx.conf 추가

실행 단계에서 기본 설정 파일을 방금 만든 `nginx.conf`로 덮어씁니다.

```dockerfile
# --- 2단계: 실행용 (nginx만 있는 가벼운 이미지) ---
FROM nginx:alpine
# nginx 기본 설정을 내 설정으로 덮어씀
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
```

1단계(빌드용)는 [이전 글](/docker/2026/11/30/Docker-프론트엔드-이미지-빌드하고-실행하기.html)과 같습니다.

### API 호출 코드

React에서 백엔드의 메모 목록을 불러와 화면에 출력합니다.

```tsx
import { useEffect, useState } from "react";
import "./App.css";

function App() {
  const [memos, setMemos] = useState<string[]>([]);

  useEffect(() => {
    // 호스트 없이 경로만 적음. Nginx가 /api/ 요청을 백엔드로 넘겨줌
    fetch("/api/memos")
      .then((r) => r.json())
      .then(setMemos);
  }, []);

  return (
    <ul>
      {memos.map((m) => (
        <li key={m}>{m}</li>
      ))}
    </ul>
  );
}

export default App;
```

`http://localhost:8080` 같은 백엔드 주소를 적지 않고 `/api/memos`만 적었습니다. 요청은 현재 페이지와 같은 주소(Nginx)로 가고, Nginx가 백엔드로 전달합니다.

## 4. docker-compose.yml 작성

프로젝트 루트(`frontend/`와 `sample-app/`이 있는 위치)에 `docker-compose.yml`을 만듭니다. 큰 구조는 다음과 같습니다.

```yaml
services:
  db:
  backend:
  frontend:

volumes:
```

지금까지 따로 실행하던 컨테이너 세 개를 `services` 아래에 선언하고, 사용할 볼륨을 `volumes`에 선언합니다. 전체 내용은 이렇습니다.

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      retries: 10

  backend:
    build: ./sample-app
    environment:
      DB_HOST: db
    depends_on:
      db:
        condition: service_healthy

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  pgdata:
    external: true
```

### db

| 설정 | 설명 |
| --- | --- |
| `image: postgres:17` | 공식 이미지를 그대로 사용 (`docker run ... postgres:17`과 같음) |
| `environment` | `-e` 옵션으로 넘기던 환경변수 |
| `volumes` | `pgdata` 볼륨을 PostgreSQL 데이터 경로에 연결 (`-v`와 같음) |
| `healthcheck` | 컨테이너가 정상인지 주기적으로 검사하는 설정 |

`healthcheck`는 컨테이너 안에서 `pg_isready -U app -d app` 명령을 5초 간격으로 실행해서 DB가 접속을 받을 준비가 됐는지 확인합니다. 연속으로 10번 실패하면 컨테이너 상태가 `unhealthy`로 표시됩니다.

> `unhealthy`가 된다고 컨테이너가 자동으로 재시작되지는 않습니다. 또한 `pg_isready`는 접속 준비 상태만 검사하므로, 계정 인증이나 실제 쿼리가 성공하는 것까지 보장하지는 않습니다.

`db`에는 `ports`를 적지 않았습니다. 백엔드는 Compose 네트워크 안에서 `db:5432`로 접근하므로, 내 컴퓨터에서 DB에 직접 붙을 필요가 없다면 포트를 열지 않아도 됩니다.

### backend

| 설정 | 설명 |
| --- | --- |
| `build: ./sample-app` | `sample-app` 폴더를 빌드 컨텍스트로, 그 안의 Dockerfile로 이미지를 빌드 |
| `environment: DB_HOST: db` | 백엔드의 `application.yml`에서 쓰는 `DB_HOST`를 `db`로 지정 |
| `depends_on` + `condition: service_healthy` | `db`의 healthcheck가 성공해서 `healthy`가 될 때까지 기다린 뒤 백엔드 시작 |

`depends_on`만 쓰면 `db` 컨테이너가 **시작된 직후** 백엔드가 실행됩니다. 이때 PostgreSQL이 아직 접속을 받을 준비가 안 됐다면 백엔드가 DB 연결에 실패할 수 있습니다. 그래서 healthcheck와 `condition: service_healthy`를 함께 사용했습니다.

백엔드도 `ports`가 없습니다. 외부 요청은 모두 Nginx를 거쳐 들어오기 때문입니다.

### frontend

| 설정 | 설명 |
| --- | --- |
| `build: ./frontend` | `frontend` 폴더의 Dockerfile로 이미지 빌드 |
| `ports: "80:80"` | 내 컴퓨터의 80 포트를 Nginx의 80 포트에 연결. 세 서비스 중 유일하게 외부에 열린 포트 |
| `depends_on: backend` | 백엔드 컨테이너가 시작된 뒤에 프론트엔드 시작 |

### volumes

`external: true`는 **Compose가 볼륨을 새로 만들지 않고, 이미 만들어 둔 볼륨을 사용한다**는 뜻입니다. 이전 글에서 `docker volume create pgdata`로 만들어 둔 볼륨과 그 안의 데이터를 그대로 이어서 씁니다.

`external: true`로 지정한 볼륨이 없으면 Compose가 오류를 내므로, 처음 실행하는 환경이라면 볼륨을 미리 만들어 둬야 합니다.

### 네트워크는 따로 만들지 않아도 된다

백엔드 글에서는 `docker network create app-net`으로 네트워크를 직접 만들었습니다. Compose는 실행할 때 **기본 네트워크를 자동으로 만들고 모든 서비스를 연결**합니다. 그래서 `db`, `backend` 같은 서비스 이름으로 서로 접근할 수 있습니다.

## 5. 실행

```bash
docker compose up --build
```

`--build`는 서비스 이미지를 빌드한 뒤 컨테이너를 실행하는 옵션입니다. 세 컨테이너가 모두 뜬 뒤 브라우저에서 `localhost/api/memos`로 접속하면, Nginx를 거쳐 백엔드가 DB에서 읽은 데이터가 나옵니다.

![localhost/api/memos 접속 결과](/assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201125410389.png)

포트 번호 없이 `localhost`(80 포트)로 요청했는데 백엔드의 응답이 온 것을 볼 수 있습니다. 요청 흐름은 다음과 같습니다.

```
브라우저 → localhost:80 → frontend (Nginx)
                            ├─ /      → React 정적 파일
                            └─ /api/  → backend:8080 → db:5432 → pgdata 볼륨
```

### 백그라운드로 실행

`docker compose up --build`는 로그를 계속 출력하면서 터미널을 차지합니다. `-d`를 붙이면 백그라운드로 실행됩니다.

```bash
docker compose up -d --build
```

이 명령은 **변경된 서비스만 다시 빌드하고, 변경된 컨테이너만 새로 만듭니다.** 백엔드 글에서 손으로 하던 `build → rm → run`을 명령 하나로 처리할 수 있습니다.

### 자주 쓰는 명령어

```bash
docker compose ps                # 서비스별 컨테이너 상태 확인
docker compose logs -f backend   # backend 서비스 로그 따라가기
docker compose down              # 컨테이너와 기본 네트워크 정리
```

`docker compose down`은 컨테이너와 Compose가 만든 네트워크를 지우지만, `external`로 지정한 `pgdata` 볼륨은 지우지 않습니다. 다시 `up`하면 이전 데이터가 그대로 남아 있습니다.

## 정리

| 손으로 실행할 때 | Compose에서 |
| --- | --- |
| `docker build -t ...` | `build: ./폴더` |
| `docker run ... postgres:17` | `image: postgres:17` |
| `-e KEY=VALUE` | `environment` |
| `-p 80:80` | `ports` |
| `-v pgdata:/...` | `volumes` |
| `docker network create` + `--network` | 기본 네트워크 자동 생성 |
| 실행 순서를 직접 맞춤 | `depends_on` + `healthcheck` |

* Nginx를 리버스 프록시로 두면 화면과 API가 같은 주소에서 나오므로 CORS 설정이 필요 없음
* 외부에는 프론트엔드의 80 포트만 열고, 백엔드와 DB는 Compose 네트워크 안에서만 통신
* `depends_on`에 `condition: service_healthy`를 붙여 DB가 준비된 뒤에 백엔드를 시작
* `docker compose up -d --build` 하나로 빌드부터 컨테이너 교체까지 처리

다음 글 [Docker Hub에 이미지 올리기](/docker/2026/12/01/Docker-Docker-Hub에-이미지-올리기.html)에서는 만든 이미지를 Docker Hub에 올려서 다른 환경에서도 내려받을 수 있게 만듭니다.
