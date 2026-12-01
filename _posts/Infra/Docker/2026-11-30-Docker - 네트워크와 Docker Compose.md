---
layout: post

title: "[Docker] 네트워크와 Docker Compose (nginx + Flask + MySQL 실습)"

excerpt_image: /assets/images/thumbnails/docker.png

categories:
  - Docker

tags:
  - Docker
  - Server
  - Nginx
  - MySQL

toc: true
toc_sticky: true

published: true

date: 2026-11-30
last_modified_at: 2026-11-30
---

## 들어가며

지금까지는 컨테이너를 하나씩 띄워 봤습니다. 실제 서비스는 보통 **웹 서버, 백엔드, 데이터베이스**처럼 여러 컨테이너가 서로 통신하면서 동작합니다.

이번 글에서는 컨테이너끼리 통신하게 해 주는 **Docker 네트워크**로 아래 구조를 직접 만들어 보고, 같은 구성을 **Docker Compose** 파일 하나로 관리하는 방법을 정리합니다.

```
브라우저 → nginx(frontend) → Flask(backend) → MySQL(db)
```

이 글에서는 앞의 글에서 다룬 [포트 매핑, 환경변수, 볼륨](/docker/2026/11/30/Docker-포트-매핑-환경변수-볼륨.html)과 [Dockerfile](/docker/2026/11/30/Docker-Dockerfile로-이미지-만들기.html)을 모두 사용합니다.

## 1. Docker 네트워크 기본

```bash
docker network ls
```

```
NETWORK ID     NAME     DRIVER    SCOPE
01d7a175534b   bridge   bridge    local
6701c84ed87d   host     host      local
657c65aa38ec   none     null      local
```

Docker를 설치하면 기본으로 세 개의 네트워크가 있습니다.

| 네트워크 | 설명 |
| --- | --- |
| `bridge` | 기본값. 따로 지정하지 않으면 컨테이너가 여기에 연결됨 |
| `host` | 컨테이너가 호스트의 네트워크를 그대로 같이 씀 (격리 없음) |
| `none` | 네트워크 없음 |

`host` 네트워크는 실무에서 잘 쓰이지 않고, 보통은 `bridge` 방식의 네트워크를 씁니다.

### 서브넷과 게이트웨이

`docker network inspect bridge`로 네트워크 정보를 보면 `Subnet`과 `Gateway` 값이 나옵니다.

* **서브넷(Subnet)**: 이 네트워크에 연결된 컨테이너들에게 나눠 줄 **IP 주소의 범위**입니다.
* **게이트웨이(Gateway)**: 컨테이너가 네트워크 **바깥으로 나갈 때 거치는 출구** 주소입니다.

## 2. 사용자 정의 네트워크

```bash
docker network create app-network
```

직접 만든 네트워크(사용자 정의 네트워크)에는 기본 `bridge`에 없는 중요한 기능이 있습니다.

* **컨테이너 이름이 자동으로 DNS 이름이 됩니다.** 같은 네트워크 안에서는 IP 대신 `db`, `backend` 같은 컨테이너 이름으로 서로를 찾을 수 있습니다.
* 컨테이너끼리 통신하려면 **반드시 같은 네트워크에** 있어야 합니다.

컨테이너 IP는 다시 만들 때마다 바뀔 수 있기 때문에, 이름으로 찾을 수 있다는 점이 아주 중요합니다.

## 3. 실습: nginx + Flask + MySQL

### 3-1. DB (MySQL)

```bash
docker run -d --name db \
  --network app-network \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=myapp \
  -e MYSQL_USER=appuser \
  -e MYSQL_PASSWORD=apppass \
  mysql:8.0
```

* `--network app-network`: 앞에서 만든 네트워크에 연결합니다.
* `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`: 처음 실행할 때 `myapp` 데이터베이스와, 그 DB를 쓸 수 있는 `appuser` 계정을 만들어 줍니다.

MySQL이 초기화를 마치면(잠깐 기다린 뒤) 테이블과 데이터를 넣습니다.

```bash
docker exec -it db mysql -u root -prootpass myapp -e "
CREATE TABLE products (
   id INT AUTO_INCREMENT PRIMARY KEY,
   name VARCHAR(100),
   price INT
);
INSERT INTO products (name, price) VALUES ('Docker 입문서', 25000);
INSERT INTO products (name, price) VALUES ('컨테이너 실전 가이드', 35000);
INSERT INTO products (name, price) VALUES ('DevOps 핸드북', 42000);
"
```

> `mysql` 명령어에서 비밀번호는 `-p` 뒤에 **띄어쓰기 없이** 붙여야 합니다(`-prootpass`). `-p rootpass`처럼 띄우면 비밀번호를 따로 물어보고, `rootpass`는 데이터베이스 이름으로 처리됩니다.

### 3-2. 백엔드 (Flask)

```bash
mkdir -p /tmp/backend-app

cat << 'EOF' > /tmp/backend-app/requirements.txt
flask==3.0.0
mysql-connector-python==8.2.0
EOF
```

```python
# /tmp/backend-app/app.py
from flask import Flask, jsonify
import mysql.connector

app = Flask(__name__)

def get_db_connection():
   return mysql.connector.connect(
       host='db',          # IP가 아니라 컨테이너 이름으로 접속
       user='appuser',
       password='apppass',
       database='myapp'
   )

@app.route('/api/products')
def get_products():
   conn = get_db_connection()
   cursor = conn.cursor(dictionary=True)
   cursor.execute('SELECT * FROM products')
   products = cursor.fetchall()
   cursor.close()
   conn.close()
   return jsonify(products)

@app.route('/api/health')
def health():
   return jsonify({'status': 'ok'})

if __name__ == '__main__':
   app.run(host='0.0.0.0', port=5000)
```

핵심은 `host='db'`입니다. 같은 네트워크에 있으니 DB 컨테이너 이름인 `db`로 접속할 수 있습니다. `host='0.0.0.0'`은 컨테이너 밖(다른 컨테이너)에서 오는 요청도 받기 위한 설정입니다.

Dockerfile은 [Dockerfile 글](/docker/2026/11/30/Docker-Dockerfile로-이미지-만들기.html)의 Python 예시와 같은 구조입니다.

```dockerfile
# /tmp/backend-app/Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

이미지를 빌드하고, 같은 네트워크에 `backend`라는 이름으로 실행합니다.

```bash
docker build -t backend-app /tmp/backend-app
docker run -d --name backend --network app-network backend-app
```

### 3-3. 프론트엔드 (nginx)

nginx 설정 파일입니다.

```nginx
# /tmp/frontend-app/default.conf
server {
   listen 80;

   location / {
       root /usr/share/nginx/html;
       index index.html;
   }

   location /api/ {
       proxy_pass http://backend:5000;
   }
}
```

* `/`로 오는 요청은 정적 파일(`index.html`)을 보여줍니다.
* `/api/`로 오는 요청은 `backend` 컨테이너의 5000번 포트(Flask)로 **넘겨줍니다(프록시)**. 여기서도 컨테이너 이름으로 찾습니다.

`index.html`은 `/api/products`를 호출해서 받은 상품 목록을 표로 그리는 간단한 페이지입니다.

```html
<!-- /tmp/frontend-app/index.html (핵심 부분) -->
<table>
    <thead><tr><th>ID</th><th>상품명</th><th>가격</th></tr></thead>
    <tbody id="products"></tbody>
</table>
<script>
    fetch('/api/products')
        .then(res => res.json())
        .then(data => {
            const tbody = document.getElementById('products');
            data.forEach(p => {
                tbody.innerHTML += '<tr><td>'+p.id+'</td><td>'+p.name+'</td><td>'+p.price.toLocaleString()+'원</td></tr>';
            });
        });
</script>
```

설정 파일과 HTML을 bind mount로 넣어서 nginx를 실행합니다.

```bash
docker run -d --name frontend \
  --network app-network \
  -p 8080:80 \
  -v /tmp/frontend-app/default.conf:/etc/nginx/conf.d/default.conf \
  -v /tmp/frontend-app/index.html:/usr/share/nginx/html/index.html:ro \
  nginx
```

브라우저에서 `http://localhost:8080`에 접속하면 요청이 이렇게 흘러갑니다.

```
브라우저 → localhost:8080 → frontend(nginx:80)
                              └ /api/products → backend:5000 (Flask) → db:3306 (MySQL)
```

호스트에 포트를 연 것은 `frontend`(8080) 하나뿐입니다. `backend`와 `db`는 `-p` 없이도 같은 네트워크 안에서 이름으로 통신합니다.

## 4. Docker Compose

위 실습을 하려면 네트워크 생성, 컨테이너 3개 실행에 옵션까지 긴 명령어를 순서대로 입력해야 합니다. 컨테이너가 늘어날수록 관리하기 어려워집니다.

> **Docker Compose**는 여러 컨테이너로 구성된 애플리케이션을 **파일 하나로 정의하고 관리**하는 도구입니다.

Compose는 **선언적 관리** 방식입니다. "이 명령어를 이 순서로 실행해라"가 아니라 "이런 상태가 되어야 한다"를 파일(`compose.yaml` 또는 `docker-compose.yml`)에 적어 두면, Docker가 그 상태를 맞춰 줍니다. 그래서 명령어를 하나하나 다룰 필요 없이 **이 파일만 유지보수하면** 됩니다.

### 기본 구조

```yaml
services:
  서비스이름1:
    image: 이미지이름
    ports:
      - "호스트포트:컨테이너포트"
    environment:
      - 변수명=값

  서비스이름2:
    build: ./디렉토리
    volumes:
      - 볼륨이름:컨테이너경로
    depends_on:
      - 서비스이름1
```

`docker run`의 옵션들이 거의 그대로 대응됩니다.

| `docker run` | Compose |
| --- | --- |
| 이미지 이름 | `image:` |
| `docker build` | `build:` |
| `-p` | `ports:` |
| `-e` | `environment:` |
| `-v` | `volumes:` |

### 이미지 vs 빌드

```yaml
services:
  db:
    image: mysql:8.0        # 이미지를 받아서 사용

  api:
    build: ./backend        # ./backend의 Dockerfile로 빌드
    ports:
      - "5000:5000"
```

Dockerfile 이름이 다르면 `context`와 `dockerfile`을 나눠서 적습니다.

```yaml
services:
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile.prod
```

### 환경변수 두 가지 문법

리스트 방식과 키-값 방식 둘 다 쓸 수 있고, 결과는 같습니다.

```yaml
# 리스트 방식
environment:
  - MYSQL_ROOT_PASSWORD=rootpass
  - MYSQL_DATABASE=myapp

# 키-값 방식
environment:
  MYSQL_ROOT_PASSWORD: rootpass
  MYSQL_DATABASE: myapp
```

### 많이 쓰는 템플릿: 프론트엔드 + API + DB

```yaml
services:
  frontend:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./frontend/index.html:/usr/share/nginx/html/index.html:ro
    depends_on:
      - api

  api:
    build: ./backend
    environment:
      - DB_HOST=db
      - DB_USER=appuser
      - DB_PASSWORD=apppass
      - DB_NAME=myapp
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: myapp
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppass
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

* 맨 아래 `volumes:`에 named volume(`mysql-data`)을 선언하고, `db` 서비스에서 사용합니다.
* Compose는 이 파일의 서비스들을 위한 **네트워크를 자동으로 하나 만들고**, 모든 서비스를 거기에 연결합니다. 그래서 `docker network create`를 따로 하지 않아도 **서비스 이름**(`db`, `api`)으로 서로 찾을 수 있습니다.
* 그래서 앞의 실습 코드를 이 파일에 그대로 쓰려면 nginx 설정의 `proxy_pass`는 `http://api:5000`으로 바꿔야 합니다. 또 Flask 코드가 `DB_HOST` 같은 환경변수를 쓰려면, `host='db'`처럼 값을 직접 적는 대신 `os.environ['DB_HOST']`로 읽도록 바꿔야 합니다.

### 실행과 종료

```bash
docker compose up -d     # 파일에 정의한 서비스 전부 빌드·실행 (백그라운드)
docker compose ps        # 서비스 상태 확인
docker compose logs -f   # 전체 로그 보기
docker compose down      # 컨테이너와 네트워크 정리 (볼륨은 유지)
```

`docker compose down`은 named volume을 지우지 않기 때문에 DB 데이터는 남아 있습니다. 볼륨까지 지우려면 `docker compose down -v`를 써야 하는데, 볼륨은 복구가 안 되니 주의해야 합니다.

### depends_on의 함정

`depends_on`은 **컨테이너를 실행하는 순서**만 보장합니다. 그 안의 **애플리케이션이 준비됐는지는 보장하지 않습니다.**

MySQL은 컨테이너가 올라간 뒤에도 초기화하는 데 시간이 좀 걸립니다. 그래서 `api`가 먼저 DB에 접속하려고 하면 MySQL을 찾지 못하고 실패할 수 있습니다.

이럴 때는 `healthcheck`로 DB가 실제로 응답하는지 확인하고, `condition: service_healthy`로 **DB가 준비된 뒤에** `api`를 실행하도록 할 수 있습니다.

```yaml
services:
  db:
    image: mysql:8.0
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      retries: 10

  api:
    build: ./backend
    depends_on:
      db:
        condition: service_healthy
```

## 정리

| 명령어 | 설명 |
| --- | --- |
| `docker network ls` | 네트워크 목록 (`bridge`, `host`, `none`) |
| `docker network inspect bridge` | 네트워크 상세 정보 (서브넷, 게이트웨이) |
| `docker network create app-network` | 사용자 정의 네트워크 생성 |
| `docker run --network app-network ...` | 네트워크에 연결해서 실행 |
| `docker compose up -d` | Compose 파일의 서비스 전부 실행 |
| `docker compose down` | 서비스 정리 (볼륨은 유지) |

* 사용자 정의 네트워크에서는 **컨테이너 이름이 DNS 이름**이 되어 이름으로 통신할 수 있음
* 통신하려면 같은 네트워크에 있어야 함. 외부에 열 컨테이너만 `-p`로 포트를 열면 됨
* Docker Compose는 여러 컨테이너 구성을 파일 하나로 **선언적으로** 관리하는 도구
* Compose는 네트워크를 자동으로 만들고, 서비스 이름으로 통신
* `depends_on`은 실행 순서만 보장하고, 애플리케이션 준비는 보장하지 않음 (`healthcheck`로 보완)
