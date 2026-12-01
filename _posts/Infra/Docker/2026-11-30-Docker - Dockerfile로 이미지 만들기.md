---
layout: post

title: "[Docker] Dockerfile로 나만의 이미지 만들기 (멀티 스테이지 빌드)"

excerpt_image: /assets/images/thumbnails/docker.png

categories:
  - Docker

tags:
  - Docker
  - Server

toc: true
toc_sticky: true

published: true

date: 2026-11-30
last_modified_at: 2026-11-30
---

## 들어가며

지금까지는 Docker Hub에 있는 이미지(nginx, ubuntu, mysql 등)를 받아서 썼습니다. 이번 글에서는 **Dockerfile**을 써서 나만의 이미지를 만드는 방법을 정리합니다.

> Dockerfile은 이미지를 만드는 **설계도**입니다. 어떤 이미지에서 시작해서, 무엇을 설치하고, 어떤 파일을 넣고, 무엇을 실행할지를 순서대로 적은 파일입니다.

## 1. 첫 번째 이미지 만들기

폴더를 하나 만들고 그 안에 `Dockerfile`이라는 이름으로 파일을 만듭니다.

```dockerfile
FROM ubuntu

CMD ["echo", "Hello from my image!"]
```

```bash
docker build -t my-first-image .
```

* `-t my-first-image`: 만들 이미지의 이름(태그)입니다.
* 마지막의 `.`: 빌드에 쓸 파일들이 있는 폴더(빌드 컨텍스트)입니다. 현재 폴더의 `Dockerfile`을 읽어서 빌드합니다.

```
[+] Building 0.1s (5/5) FINISHED
 => [internal] load build definition from Dockerfile
 => [internal] load metadata for docker.io/library/ubuntu:latest
 => [1/1] FROM docker.io/library/ubuntu:latest@sha256:d66b366dac61...
 => exporting to image
 => => naming to docker.io/library/my-first-image:latest
```

만든 이미지는 다른 이미지와 똑같이 실행할 수 있습니다.

```
% docker run --rm my-first-image
Hello from my image!
```

## 2. Dockerfile 주요 명령어

### FROM - 기본 이미지

```dockerfile
FROM python:3.12-slim
FROM node:20-alpine
```

모든 Dockerfile은 `FROM`으로 시작합니다. **어떤 이미지를 기반으로 시작할지** 정하고, 그 위에 우리가 원하는 것을 추가하는 형태입니다. ([이미지 다루기](/docker/2026/11/24/Docker-이미지-받기와-정리.html) 글에서 본 `slim`, `alpine` 태그를 여기서 많이 씁니다.)

### WORKDIR - 작업 폴더

```dockerfile
FROM node:20-alpine
WORKDIR /app
```

이후 명령어들이 실행될 컨테이너 안의 폴더를 정합니다. 폴더가 없으면 만들어 줍니다.

### COPY, ADD - 파일 복사

```dockerfile
FROM node:20-alpine
WORKDIR /app
# package.json → /app/package.json
COPY package.json .
# src 폴더 → /app/src/
COPY src ./src/
# 빌드 컨텍스트의 모든 파일 → /app
COPY . .
```

> Dockerfile의 주석(`#`)은 줄 맨 앞에서만 인식됩니다. 명령어 뒤에 `#`을 붙이면 주석이 아니라 인자로 처리되니 주석은 따로 한 줄에 적어야 합니다.

* `COPY 호스트경로 컨테이너경로`: 빌드 컨텍스트의 파일을 이미지 안으로 복사합니다. 컨테이너 경로가 상대 경로면 `WORKDIR` 기준입니다.
* `ADD`도 복사를 하는데, URL에서 파일을 받아오거나(`ADD https://...`) 압축 파일을 자동으로 풀어 주는 기능이 더 있습니다. 단순 복사는 `COPY`를 쓰는 것이 일반적입니다.

### RUN - 빌드할 때 명령어 실행

```dockerfile
FROM ubuntu:22.04

# 이렇게 나눠 쓰기보다
RUN apt-get update
RUN apt-get install -y curl

# 이렇게 한 줄로 합치기
RUN apt-get update && apt-get install -y curl
```

`RUN`은 **이미지를 만들 때** 명령어를 실행합니다. (패키지 설치 등)

이미지는 레이어 구조라서, `RUN`을 쓸 때마다 **레이어가 하나씩 쌓입니다.** 관련된 명령어는 `&&`로 묶어서 레이어 수를 줄이는 게 좋습니다. 특히 `apt-get update`와 `apt-get install`을 따로 쓰면, `update` 레이어가 캐시된 채로 남아서 나중에 오래된 패키지 목록으로 설치하는 문제가 생길 수 있어서 같이 쓰는 것이 좋습니다.

### CMD, ENTRYPOINT - 실행할 명령어

`RUN`이 빌드할 때 실행된다면, `CMD`와 `ENTRYPOINT`는 **컨테이너가 시작될 때** 실행할 명령어를 정합니다.

**CMD만 쓴 경우**

```dockerfile
FROM ubuntu:22.04
CMD ["echo", "기본 메시지"]
```

```bash
docker run my-image                    # → 기본 메시지
docker run my-image echo "다른 메시지"   # → 다른 메시지
```

`docker run` 뒤에 명령어를 적으면 `CMD`가 **통째로 바뀝니다.**

**ENTRYPOINT + CMD**

```dockerfile
FROM ubuntu:22.04
ENTRYPOINT ["echo"]
CMD ["기본 메시지2"]
```

```bash
docker run my-image                # → echo 기본 메시지2 → 기본 메시지2
docker run my-image "다른 메시지"    # → echo 다른 메시지 → 다른 메시지
```

`ENTRYPOINT`는 고정이고, `CMD`는 `ENTRYPOINT`에 붙는 **기본 인자** 역할을 합니다. `docker run` 뒤에 적은 값은 `CMD` 자리만 바꿉니다.

| | 실행 시점 | `docker run` 뒤에 값을 적으면 |
| --- | --- | --- |
| `RUN` | 이미지 빌드할 때 | - |
| `CMD` | 컨테이너 시작할 때 | 통째로 바뀜 |
| `ENTRYPOINT` | 컨테이너 시작할 때 | 유지되고, 값은 인자로 붙음 |

### EXPOSE - 포트 표시

```dockerfile
FROM nginx:1.25
EXPOSE 80
```

```bash
docker run -p 8080:80 my-nginx
```

`EXPOSE`는 이 컨테이너가 **어떤 포트를 쓰는지 알려주는 표시**입니다. 이것만으로는 호스트에서 접속할 수 없고, 실제 연결은 실행할 때 `-p`로 해야 합니다. ([포트 매핑](/docker/2026/11/30/Docker-포트-매핑-환경변수-볼륨.html) 참고)

## 3. 실전 Dockerfile 예시

### Node.js

```dockerfile
FROM node:20-alpine
WORKDIR /app

# COPY . .
# RUN npm install

COPY package.json package-lock.json ./
RUN npm install

COPY . .
CMD ["node", "app.js"]
```

주석 처리한 것처럼 `COPY . .`를 먼저 하고 `npm install`을 해도 동작은 합니다. 그런데 순서를 바꾼 이유는 **빌드 캐시** 때문입니다.

* Docker는 레이어별로 결과를 캐시해 두고, 해당 레이어에 들어가는 파일이 바뀌지 않았으면 캐시를 재사용합니다.
* `package.json`만 먼저 복사하고 `npm install`을 하면, 소스 코드만 바뀌었을 때는 `npm install` 레이어를 **캐시에서 재사용**합니다.
* `COPY . .`를 먼저 하면 소스 코드 한 줄만 바꿔도 `npm install`을 처음부터 다시 실행합니다.

**잘 안 바뀌는 것(의존성)을 먼저, 자주 바뀌는 것(소스 코드)을 나중에** 넣는 것이 핵심입니다.

### Python

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

Node.js와 같은 구조입니다. `--no-cache-dir`는 pip가 내려받은 패키지 캐시를 남기지 않게 해서 이미지 크기를 줄여 줍니다.

## 4. 멀티 스테이지 빌드

Go처럼 **컴파일이 필요한 언어**는 빌드할 때는 컴파일러가 필요하지만, 실행할 때는 컴파일된 실행 파일 하나만 있으면 됩니다. 그런데 컴파일러가 들어 있는 이미지(`golang`)를 그대로 쓰면 실행에 필요 없는 것까지 이미지에 다 들어갑니다.

이럴 때 쓰는 것이 **멀티 스테이지 빌드**입니다. 하나의 Dockerfile 안에서 **빌드 단계와 실행 단계를 나누는** 방법입니다.

### 실습 파일 준비

`cat << 'EOF' > 파일 ... EOF`는 `EOF`가 나올 때까지의 내용을 파일로 저장하는 쉘 문법(heredoc)입니다.

```bash
mkdir -p /tmp/multistage

cat << 'EOF' > /tmp/multistage/main.go
package main

import "fmt"

func main() {
   fmt.Println("Hello from multi-stage build!")
}
EOF
```

### 싱글 스테이지

```dockerfile
# Dockerfile.single
FROM golang:1.22
WORKDIR /app
COPY main.go .
RUN go build -o myapp main.go
CMD ["./myapp"]
```

컴파일러가 들어 있는 `golang` 이미지에서 빌드하고, 그대로 실행합니다.

### 멀티 스테이지

```dockerfile
# Dockerfile.multi
# 스테이지 1: 빌드
FROM golang:1.22 AS builder
WORKDIR /app
COPY main.go .
RUN go build -o myapp main.go

# 스테이지 2: 실행
FROM alpine:3.19
WORKDIR /app
COPY --from=builder /app/myapp .
CMD ["./myapp"]
```

* 스테이지 1: `golang` 이미지에 `AS builder`로 이름을 붙이고, 여기서 컴파일만 합니다.
* 스테이지 2: 가벼운 `alpine` 이미지에서 새로 시작하고, `COPY --from=builder`로 **빌드 결과물(myapp)만** 가져옵니다.
* 최종 이미지에는 **마지막 스테이지만** 남습니다. 컴파일러와 소스 코드는 최종 이미지에 들어가지 않습니다.

파일 이름이 `Dockerfile`이 아니므로 `-f`로 지정해서 빌드하고, `docker images`로 두 이미지의 크기를 비교해 보면 됩니다.

```bash
cd /tmp/multistage
docker build -f Dockerfile.single -t go-single .
docker build -f Dockerfile.multi -t go-multi .
docker images | grep go-
```

## 정리

| 명령어 | 설명 |
| --- | --- |
| `FROM` | 기본 이미지 (모든 Dockerfile의 시작) |
| `WORKDIR` | 작업 폴더 지정 |
| `COPY` / `ADD` | 파일 복사 (`ADD`는 URL, 압축 해제 기능 추가) |
| `RUN` | 빌드할 때 명령어 실행 (쓸 때마다 레이어 추가) |
| `CMD` | 컨테이너 시작 시 기본 명령어 (`docker run` 인자로 교체됨) |
| `ENTRYPOINT` | 컨테이너 시작 시 고정 명령어 (`CMD`는 기본 인자) |
| `EXPOSE` | 사용하는 포트 표시 (실제 연결은 `-p`) |
| `docker build -t 이름 .` | 이미지 빌드 |
| `docker build -f 파일 -t 이름 .` | 다른 이름의 Dockerfile로 빌드 |

* `RUN`은 `&&`로 묶어서 레이어를 줄이기
* 의존성 파일을 먼저 복사하고 설치한 뒤 소스 코드를 복사하면 빌드 캐시를 잘 활용할 수 있음
* 멀티 스테이지 빌드: 빌드 단계와 실행 단계를 나눠서, 실행에 필요한 결과물만 최종 이미지에 담음
