---
layout: post

title: "[Docker] Docker Hub에 이미지 올리기 (buildx로 amd64 빌드 & push)"

excerpt_image: /assets/images/thumbnails/docker.png

categories:
  - Docker

tags:
  - Docker
  - Docker Hub
  - buildx
  - Deploy

toc: true
toc_sticky: true

published: true

date: 2026-12-01
last_modified_at: 2026-12-01
---

## 들어가며

[Docker Compose로 로컬 환경 한 번에 띄우기](/docker/2026/12/01/Docker-Docker-Compose로-로컬-환경-한-번에-띄우기.html)까지 진행하면서 프론트엔드와 백엔드 이미지를 만들었습니다. 그런데 지금 이 이미지들은 **내 컴퓨터 안에만** 있습니다.

서버나 다른 PC에서 같은 환경을 실행하려면 이미지를 어딘가에 올려 두고 내려받을 수 있어야 합니다. 이렇게 이미지를 저장하고 공유하는 곳을 **레지스트리**라고 하고, 그중 가장 대표적인 것이 **Docker Hub**입니다.

이번 글에서는 프론트엔드와 백엔드 이미지를 Docker Hub에 올리는 과정까지 정리합니다.

> PostgreSQL은 공식 이미지(`postgres:17`)를 그대로 쓰기 때문에 따로 올릴 필요가 없습니다. 내가 직접 빌드한 프론트엔드와 백엔드만 올리면 됩니다.

## 1. Personal Access Token 만들기

Docker Hub에 가입한 뒤, 터미널에서 로그인할 때 쓸 **Personal Access Token(PAT)** 을 만듭니다. 비밀번호 대신 쓰는 값으로, 토큰마다 권한과 만료일을 따로 정할 수 있고 필요 없어지면 해당 토큰만 폐기할 수 있습니다.

오른쪽 위 프로필 메뉴에서 **Account settings**로 들어갑니다.

![Docker Hub 프로필 메뉴의 Account settings](/assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201130454426.png)

왼쪽 메뉴에서 **Personal access tokens**를 선택합니다.

![Account settings의 Personal access tokens 메뉴](/assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201130516613.png)

토큰 설명을 적고, 권한을 정해서 토큰을 생성합니다.

![Create access token 화면](/assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201131100053.png)

| 항목 | 설명 |
| --- | --- |
| Access token description | 토큰을 구분하기 위한 이름 |
| Expiration date | 만료일. 연습이 끝나면 쓰지 않을 토큰이라면 만료일을 정해 두는 것이 안전 |
| Repository permissions | 이미지를 올려야 하므로 **Read & Write** 선택 |

생성된 토큰 값은 **생성 직후 한 번만 보여 주므로** 바로 복사해 둬야 합니다. 비밀번호와 같은 값이니 코드나 글에 남기지 않도록 주의합니다.

## 2. docker login

```bash
docker login -u <도커허브아이디>
```

비밀번호를 물어보면 방금 복사한 토큰을 붙여 넣습니다. `Login Succeeded`가 나오면 로그인된 것입니다.

## 3. 이미지 이름 규칙

지금까지 이미지 이름은 `my-backend`, `my-frontend`였습니다. Docker Hub에 올리려면 이름이 다음 형식이어야 합니다.

```
<도커허브아이디>/<저장소이름>:<태그>

예) kdw98tg/sample-backend:1.0
```

* **아이디 부분**: 어느 계정의 저장소에 올릴지 정합니다. 이 부분이 없으면 push가 거부됩니다.
* **태그**: 버전 이름표입니다. 생략하면 `latest`가 붙습니다.

`latest`만 쓰면 서버에 지금 어떤 버전이 떠 있는지 알기 어렵고, 문제가 생겼을 때 이전 버전으로 되돌리기도 어렵습니다. 그래서 `1.0`, `1.1`처럼 **버전을 명시하는 습관**을 들이는 것이 좋습니다.

## 4. buildx로 amd64 이미지 빌드하고 올리기

여기서 한 가지 문제가 있습니다. 저는 Apple Silicon 맥(ARM)에서 빌드하는데, 이미지를 실행할 서버는 대부분 **x86_64(amd64)** 입니다. 그냥 `docker build`로 만들면 ARM용 이미지가 만들어져서 서버에서 실행되지 않을 수 있습니다.

그래서 `docker buildx`로 **실행할 플랫폼을 지정해서** 빌드하고, 바로 Docker Hub에 올립니다.

```bash
docker buildx build --platform linux/amd64 -t kdw98tg/sample-backend:1.0 --push ./sample-app
```

```bash
docker buildx build --platform linux/amd64 -t kdw98tg/sample-frontend:1.0 --push ./frontend
```

| 옵션 | 설명 |
| --- | --- |
| `--platform linux/amd64` | amd64 서버에서 실행할 수 있는 이미지로 빌드 |
| `-t kdw98tg/sample-backend:1.0` | Docker Hub 형식의 이미지 이름과 태그 |
| `--push` | 빌드가 끝나면 바로 Docker Hub에 업로드 |
| `./sample-app` | 빌드 컨텍스트 (Dockerfile이 있는 폴더) |

`--push`를 붙이면 `docker build` → `docker tag` → `docker push`를 따로 실행할 필요 없이 한 번에 처리됩니다.

> ARM 맥에서 amd64 이미지를 빌드하면 CPU를 에뮬레이션하면서 빌드하기 때문에, 평소보다 시간이 꽤 오래 걸릴 수 있습니다.

## 5. 올라간 이미지 확인

`imagetools inspect`로 Docker Hub에 올라간 이미지의 정보를 확인할 수 있습니다.

```bash
docker buildx imagetools inspect kdw98tg/sample-backend:1.0
```

![imagetools inspect 결과](/assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201141340310.png)

`Platform: linux/amd64`인 매니페스트가 있으므로 amd64용 이미지가 제대로 올라간 것입니다.

함께 보이는 `Platform: unknown/unknown` 항목은 실행용 이미지가 아니라, buildx가 빌드 과정 정보(provenance)를 기록해 함께 올린 **attestation 매니페스트**입니다. `vnd.docker.reference.type: attestation-manifest`라고 표시되어 있는 것을 볼 수 있습니다.

Docker Hub의 Repositories 화면에서도 두 저장소가 만들어진 것을 확인할 수 있습니다.

![Docker Hub Repositories 목록](/assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201141840762.png)

저장소의 Visibility가 **Public**이면 누구나 이 이미지를 내려받을 수 있습니다. 이미지 안에 비밀번호나 키 같은 민감한 값이 들어가지 않도록 주의하고, 공개하면 안 되는 이미지라면 Private 저장소를 사용합니다.

## 정리

| 명령어 | 설명 |
| --- | --- |
| `docker login -u <아이디>` | Personal Access Token으로 Docker Hub 로그인 |
| `docker buildx build --platform linux/amd64 -t <아이디>/<저장소>:<태그> --push <폴더>` | amd64용으로 빌드해서 바로 업로드 |
| `docker buildx imagetools inspect <이미지>` | 올라간 이미지의 플랫폼, 매니페스트 확인 |

* Docker Hub에 올리려면 이미지 이름이 `<아이디>/<저장소>:<태그>` 형식이어야 함
* 태그는 `latest` 대신 `1.0`처럼 버전을 명시
* ARM 맥에서 빌드할 때는 `--platform linux/amd64`로 서버 환경에 맞춰 빌드
* 공식 이미지를 쓰는 DB는 올릴 필요 없이, 직접 만든 이미지만 올리면 됨

다음 글 [EC2 서버에 배포하기](/docker/2026/12/01/Docker-EC2-서버에-배포하기.html)에서는 올린 이미지를 EC2 서버에서 받아 실행하고, 외부에서 접속할 수 있게 만듭니다.
