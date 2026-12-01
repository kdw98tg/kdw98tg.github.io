---
layout: post

title: "[Docker] GitHub Actions로 EC2 자동 배포하기 (CI/CD)"

excerpt_image: /assets/images/thumbnails/docker.png

categories:
  - Docker

tags:
  - Docker
  - GitHub Actions
  - CI/CD
  - EC2
  - Deploy

toc: true
toc_sticky: true

published: true

date: 2026-12-01
last_modified_at: 2026-12-01
---
## 들어가며

[EC2 서버에 배포하기](/docker/2026/12/01/Docker-EC2-서버에-배포하기.html)까지 진행하면서, 코드를 고치면 이런 과정을 거쳐야 했습니다.

1. 맥에서 새 태그로 `docker buildx build ... --push`
2. 서버에 ssh로 접속
3. `docker-compose.yml`의 태그 수정
4. `docker compose up -d`

이번 글에서는 이 과정을 **GitHub에 코드를 push하기만 하면 자동으로 빌드하고 서버에 배포되도록** 만듭니다.

| 용어 | 의미 | 이 글에서 하는 일 |
| --- | --- | --- |
| CI (Continuous Integration) | push할 때마다 자동으로 빌드 | 이미지를 빌드해서 Docker Hub에 push |
| CD (Continuous Deployment) | 빌드 결과물을 자동으로 배포 | 서버에서 새 이미지를 받아 컨테이너 교체 |

## 1. 전체 흐름

```
[맥] git push (main)
   ↓
[GitHub Actions 러너]
   ├─ 코드 체크아웃
   ├─ backend, frontend 이미지 빌드 (태그 = 커밋 해시)
   ├─ Docker Hub에 push
   └─ ssh로 EC2 접속
         ↓
[EC2] .env의 TAG 변경 → docker compose pull → up -d → 오래된 이미지 정리
```

**GitHub Actions**는 GitHub가 빌려주는 리눅스 서버(**러너**)에서 내가 적어 둔 명령을 실행해 주는 서비스입니다. `ubuntu-latest` 러너는 **amd64** 기계라서, 맥에서처럼 에뮬레이션할 필요 없이 서버와 같은 아키텍처로 바로 빌드됩니다.

이 글에서 저장소 구조는 다음과 같습니다.

```
repo/
├─ .github/workflows/deploy.yml   ← 이번에 만들 워크플로우
├─ frontend/                       ← React + Nginx (Dockerfile)
├─ sample-app/                     ← Spring Boot (Dockerfile)
├─ docker-compose.yml              ← 로컬 개발용
└─ .gitignore
```

## 2. .gitignore 정리

저장소에 올리면 안 되는 파일을 먼저 제외합니다.

```
.env*
*.pem
.DS_Store
.vscode/
```

| 패턴 | 이유 |
| --- | --- |
| `.env*` | DB 비밀번호 같은 비밀 값 |
| `*.pem` | EC2 접속용 개인키. 유출되면 누구나 서버에 접속 가능 |
| `.DS_Store`, `.vscode/` | macOS, 에디터가 만드는 개인 설정 파일 |

GitHub 저장소가 공개되어 있다면 특히 중요합니다. 한 번 커밋된 비밀 값은 나중에 지워도 **히스토리에 남기 때문에**, 실수로 올렸다면 파일을 지우는 것만으로는 부족하고 비밀번호나 키 자체를 새로 바꿔야 합니다.

## 3. 서버: 이미지 태그를 .env에서 읽게 바꾸기

지금 서버의 `docker-compose.yml`에는 `sample-backend:1.0`처럼 태그가 직접 적혀 있습니다. 자동 배포에서 이 파일을 매번 수정하기는 번거로우므로, 태그를 `.env`의 `TAG` 값에서 읽도록 바꿉니다.

```bash
cd ~/app
echo 'TAG=1.0' >> .env
nano docker-compose.yml
```

```yaml
  backend:
    image: kdw98tg/sample-backend:${TAG}
  ...
  frontend:
    image: kdw98tg/sample-frontend:${TAG}
```

이제 `.env`의 `TAG` 한 줄만 바꾸고 `docker compose up -d`를 하면, 그 태그의 이미지로 교체됩니다. 자동 배포에서는 이 `TAG`를 **커밋 해시**로 바꿔 넣습니다.

## 4. 배포 전용 SSH 키 만들기

GitHub Actions가 서버에 접속하려면 SSH 키가 필요합니다. AWS에서 받은 `.pem`을 그대로 쓸 수도 있지만, **배포 전용 키를 따로 만드는 것이 좋습니다.** 키가 유출되거나 더 이상 필요 없을 때 이 키만 따로 폐기할 수 있기 때문입니다.

맥에서 실행합니다.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github-deploy -N "" -C "github-actions-deploy"
```

| 옵션 | 의미 |
| --- | --- |
| `-t ed25519` | 키 종류. RSA보다 짧고 안전한 최신 방식 |
| `-f ~/.ssh/github-deploy` | 키를 저장할 파일 경로 |
| `-N ""` | 암호(passphrase) 없음. 자동화에서 사람이 암호를 입력할 수 없기 때문 |
| `-C "..."` | 키를 구분하기 위한 메모 |

파일이 두 개 만들어집니다.

| 파일 | 역할 | 어디에 두는지 |
| --- | --- | --- |
| `~/.ssh/github-deploy.pub` | 공개키 (자물쇠) | **서버**에 등록 |
| `~/.ssh/github-deploy` | 개인키 (열쇠) | **GitHub Secrets**에 등록. 그 외 어디에도 올리지 않음 |

### 공개키를 서버에 등록

맥에서 공개키 내용을 출력해서 복사합니다.

```bash
cat ~/.ssh/github-deploy.pub
```

서버에 접속해서, 복사한 내용을 `authorized_keys`에 추가합니다. 이 파일에 등록된 공개키와 짝이 맞는 개인키로만 접속할 수 있습니다.

```bash
echo '<공개키 내용>' >> ~/.ssh/authorized_keys
```

`>`가 아니라 `>>`를 써야 합니다. `>`를 쓰면 기존 내용을 덮어써서 AWS `.pem` 키로 접속하지 못하게 될 수 있습니다.

맥에서 새 키로 접속되는지 확인합니다.

```bash
ssh -i ~/.ssh/github-deploy ubuntu@<퍼블릭IP> "echo ok"
```

```
ok
```

`ok`가 나오면 등록된 것입니다.

## 5. GitHub Secrets 등록

워크플로우 파일은 저장소에 올라가므로, 비밀 값은 파일에 적지 않고 **GitHub Secrets**에 저장해서 꺼내 씁니다. 저장소의 **Settings → Secrets and variables → Actions → New repository secret**에서 등록합니다.

![GitHub Actions secret 등록 화면](/assets/images/posts/Docker2/github-secret-masked.png)

| 이름 | 값 |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub 아이디 |
| `DOCKERHUB_TOKEN` | Docker Hub Personal Access Token (Read & Write) |
| `EC2_SSH_KEY` | 개인키 `~/.ssh/github-deploy`의 **전체 내용** (`-----BEGIN ...`부터 `-----END ...`까지) |
| `EC2_HOST` | EC2 퍼블릭 IP |

* Docker Hub 토큰은 [Docker Hub 글](/docker/2026/12/01/Docker-Docker-Hub에-이미지-올리기.html)에서 만든 것을 써도 되지만, CI 전용 토큰을 따로 만들어 두면 나중에 이것만 폐기할 수 있습니다.
* 등록한 Secret은 다시 볼 수 없고, 워크플로우 로그에도 `***`로 가려져서 출력됩니다.

## 6. 보안 그룹: 러너가 SSH로 들어올 수 있어야 한다

여기서 놓치기 쉬운 부분이 있습니다. [EC2 글](/docker/2026/12/01/Docker-EC2-서버에-배포하기.html)에서 SSH(22) 규칙의 소스를 **내 IP**로만 열어 두었습니다. 그런데 GitHub Actions 러너는 **GitHub의 서버에서 실행되고, 실행할 때마다 IP가 바뀝니다.** 그대로 두면 배포 단계에서 `ssh: connect to host ... port 22: Connection timed out`이 납니다.

선택지는 다음과 같습니다.

| 방법 | 장점 | 단점 |
| --- | --- | --- |
| SSH(22)를 `0.0.0.0/0`으로 열기 | 가장 간단 | 누구나 22 포트에 접속 시도 가능. 키 인증만 허용되므로 비밀번호 대입은 막히지만 노출 범위는 넓어짐 |
| 배포할 때만 러너 IP를 보안 그룹에 추가했다가 제거 | 노출 시간이 짧음 | AWS 자격 증명을 GitHub에 등록하고 단계를 더 작성해야 함 |
| AWS SSM(Session Manager)으로 명령 실행 | 22 포트를 아예 열지 않아도 됨 | IAM 역할 등 AWS 설정이 더 필요 |

연습용 서버라면 첫 번째 방법으로 시작하되, Ubuntu AMI는 기본적으로 **비밀번호 로그인이 꺼져 있고 키로만 접속**할 수 있다는 점을 확인해 두면 좋습니다. 실제 서비스라면 두 번째나 세 번째 방법을 고려합니다.

## 7. 워크플로우 작성: .github/workflows/deploy.yml

저장소 루트에 `.github/workflows/deploy.yml` 파일을 만듭니다. GitHub는 이 경로에 있는 YAML 파일을 워크플로우로 인식합니다.

```yaml
name: deploy

# main 브랜치에 push될 때 실행
on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: 코드 가져오기
        uses: actions/checkout@v4

      - name: buildx 준비
        uses: docker/setup-buildx-action@v3

      - name: Docker Hub 로그인
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: backend 빌드 & push
        uses: docker/build-push-action@v6
        with:
          context: ./sample-app
          platforms: linux/amd64
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/sample-backend:${{ github.sha }}
          cache-from: type=gha,scope=backend
          cache-to: type=gha,mode=max,scope=backend

      - name: frontend 빌드 & push
        uses: docker/build-push-action@v6
        with:
          context: ./frontend
          platforms: linux/amd64
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/sample-frontend:${{ github.sha }}
          cache-from: type=gha,scope=frontend
          cache-to: type=gha,mode=max,scope=frontend

      - name: EC2에 배포
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.EC2_SSH_KEY }}" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          ssh -i ~/.ssh/deploy_key -o StrictHostKeyChecking=accept-new ubuntu@${{ secrets.EC2_HOST }} \
            "cd ~/app \
             && sed -i 's/^TAG=.*/TAG=${{ github.sha }}/' .env \
             && docker compose pull \
             && docker compose up -d \
             && docker image prune -f"
```

### 단계별 설명

| 단계 | 하는 일 |
| --- | --- |
| `on: push: branches: [main]` | `main` 브랜치에 push될 때만 실행 |
| `runs-on: ubuntu-latest` | GitHub가 제공하는 Ubuntu(amd64) 러너에서 실행 |
| `actions/checkout` | 러너에 저장소 코드를 내려받음. 러너는 빈 기계라서 이 단계가 없으면 빌드할 코드가 없음 |
| `docker/setup-buildx-action` | buildx 빌더 준비. 아래의 GitHub 캐시(`type=gha`)를 쓰려면 필요 |
| `docker/login-action` | Secrets에 저장한 아이디와 토큰으로 Docker Hub 로그인 |
| `docker/build-push-action` | 지정한 폴더(`context`)의 Dockerfile로 빌드하고 push. 맥에서 하던 `docker buildx build ... --push`와 같음 |
| `EC2에 배포` | Secret의 개인키를 파일로 만들어 ssh로 접속한 뒤, 서버에서 배포 명령 실행 |

### 태그로 커밋 해시를 쓰는 이유

`${{ github.sha }}`는 이번 실행을 일으킨 **커밋의 해시**입니다. 이 값을 이미지 태그로 쓰면 다음과 같은 장점이 있습니다.

* `1.0`, `1.1`처럼 버전 번호를 사람이 매번 정하지 않아도 됨
* 서버에 떠 있는 이미지가 **정확히 어느 커밋으로 만든 것인지** 바로 알 수 있음
* 커밋마다 태그가 다르므로, `latest`처럼 같은 이름에 다른 이미지가 덮어써지는 일이 없음

### 빌드 캐시: `cache-from`, `cache-to`

러너는 **실행할 때마다 새 기계**입니다. 맥에서는 Docker가 레이어 캐시를 기억하고 있지만, 러너에는 이전 빌드의 캐시가 남아 있지 않아서 매번 처음부터 빌드하게 됩니다.

* `cache-to: type=gha,mode=max`: 빌드한 레이어를 GitHub Actions 캐시 저장소에 저장. `mode=max`는 최종 이미지뿐 아니라 1단계(빌드용) 레이어까지 저장
* `cache-from: type=gha`: 다음 빌드에서 저장해 둔 캐시를 가져와서 재사용
* `scope=backend` / `scope=frontend`: 두 이미지의 캐시가 서로 덮어쓰지 않도록 이름을 나눔

[프론트엔드 글](/docker/2026/11/30/Docker-프론트엔드-이미지-빌드하고-실행하기.html)에서 `package.json`을 먼저 `COPY`한 것처럼 Dockerfile을 캐시를 활용하는 순서로 작성해 두었기 때문에, 의존성이 바뀌지 않았다면 `npm ci`와 Gradle 의존성 단계는 캐시로 건너뜁니다.

### 서버에서 실행되는 명령

```bash
cd ~/app
sed -i 's/^TAG=.*/TAG=<커밋해시>/' .env   # .env의 TAG 줄을 새 커밋 해시로 교체
docker compose pull                        # 새 태그의 이미지 받기
docker compose up -d                       # 바뀐 컨테이너만 새로 만들어 교체
docker image prune -f                      # 이름표(태그) 없는 예전 이미지 정리
```

`&&`로 연결했기 때문에 **앞 명령이 실패하면 뒤 명령은 실행되지 않습니다.** 예를 들어 `pull`에 실패하면 `up -d`를 하지 않으므로, 지금 떠 있는 컨테이너가 그대로 유지됩니다.

커밋마다 새 이미지가 쌓이기 때문에, 마지막의 `docker image prune -f`로 쓰지 않는 예전 이미지를 지워서 디스크가 차지 않게 합니다. `-f`는 확인 질문 없이 바로 지우는 옵션입니다.

`-o StrictHostKeyChecking=accept-new`는 처음 접속하는 서버의 호스트 키를 자동으로 등록하는 옵션입니다. 러너는 매번 새 기계라서 `Are you sure you want to continue connecting?`에 `yes`를 입력할 사람이 없기 때문에 필요합니다.

## 8. 실행 확인

코드를 수정해서 `main`에 push합니다. 저는 프론트엔드 화면에 `안녕하세요.` 문구를 추가해서 push했습니다.

```bash
git add .
git commit -m "메인 화면 문구 추가"
git push origin main
```

GitHub 저장소의 **Actions** 탭에서 워크플로우가 실행되는 것을 볼 수 있습니다. 각 단계를 펼치면 로그를 확인할 수 있고, 실패한 단계는 빨간색으로 표시됩니다.

모든 단계가 성공한 뒤 서버 주소로 접속하면, 서버에 직접 들어가지 않았는데도 수정한 내용이 반영되어 있습니다.

![자동 배포 후 접속 화면](/assets/images/posts/Docker2/autodeploy-result-masked.png)

서버에서 확인해 보면 `.env`의 `TAG`가 방금 push한 커밋 해시로 바뀌어 있습니다.

```bash
cat ~/app/.env | grep TAG
docker compose ps
```

## 9. 롤백

새 버전에 문제가 있으면, 서버의 `TAG`를 **이전에 잘 동작하던 커밋 해시**로 되돌리면 됩니다. 이전 커밋 해시는 GitHub의 커밋 목록이나 Actions 실행 기록에서 확인할 수 있습니다.

```bash
cd ~/app
sed -i 's/^TAG=.*/TAG=<이전커밋해시>/' .env
docker compose pull
docker compose up -d
```

이미지가 Docker Hub에 커밋별로 남아 있기 때문에 다시 빌드할 필요가 없습니다. 또는 문제가 된 커밋을 `git revert`해서 push하면, 되돌린 코드로 다시 자동 배포됩니다.

## 10. 문제가 생겼을 때

| 증상 | 원인과 해결 |
| --- | --- |
| `ssh: connect to host ... Connection timed out` | 보안 그룹의 SSH 규칙이 내 IP로만 열려 있음. 6번 참고 |
| `Permission denied (publickey)` | 공개키가 서버 `authorized_keys`에 없거나, `EC2_SSH_KEY`에 개인키 일부만 복사됨. BEGIN/END 줄까지 전체 복사했는지 확인 |
| Docker Hub 로그인 실패 | `DOCKERHUB_TOKEN`이 만료됐거나 Read 전용 토큰. push하려면 Read & Write 권한 필요 |
| `variable is not set. Defaulting to a blank string` | 서버 `.env`에 `TAG` 줄이 없음. 3번의 `echo 'TAG=1.0' >> .env` 확인 |
| 배포는 성공했는데 화면이 그대로 | 브라우저 캐시일 수 있음. 강력 새로고침 후 확인하고, 서버에서 `docker compose ps`로 이미지 태그 확인 |

## 더 해볼 것

* **동시 배포 막기**: push를 연달아 하면 배포가 겹칠 수 있습니다. 워크플로우에 `concurrency: deploy`를 추가하면 한 번에 하나만 실행됩니다.
* **바뀐 쪽만 빌드**: 지금은 프론트엔드만 고쳐도 백엔드까지 빌드합니다. `paths` 필터나 변경 감지 액션으로 바뀐 서비스만 빌드할 수 있습니다.
* **PR에서는 빌드만**: `pull_request` 이벤트에서는 빌드와 테스트만 하고, `main`에 병합될 때만 배포하도록 나눌 수 있습니다.
* **도메인 + HTTPS**: IP 대신 도메인으로 접속하고 HTTPS를 적용하면 주소창의 "주의 요함" 표시가 사라집니다.

## 정리

| 구성 요소 | 역할 |
| --- | --- |
| `.gitignore` | `.env`, `.pem` 같은 비밀 파일이 저장소에 올라가지 않게 함 |
| 서버 `.env`의 `TAG` | Compose가 어떤 버전의 이미지를 실행할지 결정 |
| 배포 전용 SSH 키 | 공개키는 서버 `authorized_keys`, 개인키는 GitHub Secrets |
| GitHub Secrets | Docker Hub 토큰, SSH 개인키, 서버 IP를 워크플로우에 안전하게 전달 |
| `.github/workflows/deploy.yml` | push → 빌드 → Docker Hub push → ssh로 서버에서 `pull`, `up -d` |

* `main`에 push하기만 하면 빌드부터 배포까지 자동으로 진행
* 이미지 태그로 커밋 해시를 써서 어떤 코드가 떠 있는지 추적하고, 롤백도 태그만 바꾸면 됨
* 러너는 매번 새 기계이므로 GitHub Actions 캐시로 빌드 시간을 줄임
* 러너의 IP는 매번 바뀌므로 보안 그룹의 SSH 규칙을 함께 고려해야 함

