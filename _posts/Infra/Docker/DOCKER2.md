맥북의 M 시리지는 ARM 64 아키텍쳐를 사용함
```
--platform linux/amd64
```
위로 빌드하면 Docker가 amd64 CPU 에서 빌드하는거처럼 해야해서 느림
특히 Gradle 빌드와 npm ci 가 에뮬 위에서 돌아서 엄청 느림

근데 생각해보면 빌드 단계는 맥의 네이티브로 빠르게 돌리고, 최종 실행 이미지만 amd64에 맞게 만들면 됨.
멀티스테이지 구조라서 가능한 방법임

비교를 위해 다음 명령어를 사용함
```
time docker buildx build --platform linux/amd64 --no-cache -t test-backend ./sample-app
```

no-cache로 빌드해서 처음부터 다시 다 빌드하게 함

docker buildx build --platform linux/amd64 --no-cache -t test-backend   0.58s user 0.76s system 0% cpu 2:42.24 total

backend 의 Dockerfile 수정
```
# 변경 전
FROM eclipse-temurin:21-jdk AS build

# 변경 후
FROM --platform=$BUILDPLATFORM eclipse-temurin:21-jdk AS build
```
- `$BUILDPLATFORM`: **빌드를 실행하는 기계의 플랫폼**이에요. 맥에서는 `linux/arm64`예요. 따로 선언하지 않아도 BuildKit이 자동으로 채워 줘요.
- 2단계처럼 `--platform`을 안 쓰면 `--platform linux/amd64`로 지정한 **목표 플랫폼**을 따라가요.


변경후 시간 재기
```
time docker buildx build --platform linux/amd64 --no-cache -t test-backend ./sample-app
```

docker buildx build --platform linux/amd64 --no-cache -t test-backend   0.42s user 0.58s system 1% cpu 1:28.52 total


```
docker image inspect test-backend --format '{{.Os}}/{{.Architecture}}'
```
linux/amd64

맥이랑 서버 둘 다 되는 이미지 만들기

```
docker buildx build --platform linux/amd64,linux/arm64 -t <아이디>/sample-backend:1.2 --push ./sample-app
```

같은 태그 아래에 두 플랫폼 이미지가 같이 올라감
docker pull 을 하면 각 기계가 맞는 cpu 아키텍처에 따라서 받아감. 맥에서도 EC2 에서도 같은 이미지 이름을 쓸 수 있음


---

github에 코드를 push 하면 자동으로 빌드하고 compose up 하게 만들거임

CI (Continuous Integration) : push 할때마다 자동으로 빌드하기
CD (Continuous Deployment): 빌드한 결과물을 자동으로 배포하기

GithubAction은 Github가 빌려주는 리눅스 서버에서 내가 적은 명령을 실행해주는 서비스임. 러너는 amd64임

gitignore 추가

```
.env*
*.pem
.DS_Store
.vscode/
```

서버 compose 파일이 태그를 .env에서 읽게 바꾸기

```
cd ~/app
echo 'TAG=1.0' >> .env
nano docker-compose.yml
```

```
  backend:
    image: <아이디>/sample-backend:${TAG}
  ...
  frontend:
    image: <아이디>/sample-frontend:${TAG}
```

TAG로 이제 버전을 갈아끼워서 다운받는듯

자동 배포용 SSH 키 만들기
GithubActions 가 서버에 접속하려면 키가 필요함. AWS에서 받은 .pem 을 쓸 수도 있지만, 배포 전용 키를 따로 만드는걸 추천함. 나중에 이 키만 따로 폐기할 수 있으니깐 (맥에서 실행해야함)
```
ssh-keygen -t ed25519 -f ~/.ssh/github-deploy -N "" -C "github-actions-deploy"
```

이렇게 하면 파일이 2개가 생김
|파일|역할|어디에 둘까|
|---|---|---|
|`~/.ssh/github-deploy.pub`|공개키 (자물쇠)|**서버**에 등록|
|`~/.ssh/github-deploy`|개인키 (열쇠)|**GitHub Secrets**에 등록. 그 외 어디에도 올리지 마세요|

공개키를 서버에 등록해야함.

```
cat ~/.ssh/github-deploy.pub
echo '<공개키 내용>' >> ~/.ssh/authorized_keys
```

```
kdw98tg@gimdong-uui-MacBookPro ~ % ssh -i ~/.ssh/github-deploy ubuntu@43.201.22.125 "echo ok"

ok
```


![](assets/images/posts/DOCKER2/file-20261201164622315.png)

deploy.yml
```
name: deploy

# main 브랜치에 push될 때 배포되는 워크플로우
on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: 코드 가져오기
      #check out : 러너에 내 코드를 받아오는 명령어
        uses: actions/checkout@v4 

      - name: buildx 준비
      # buildx 준비 : Docker 빌드를 위한 buildx 설정
        uses: docker/setup-buildx-action@v3

      - name: Docker Hub 로그인
      # 로그인
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      # 빌드하고 푸쉬함
      - name: backend 빌드 & push
        uses: docker/build-push-action@v6
        with:
          context: ./sample-app
          platforms: linux/amd64
          push: true
          # 커밋 해시를 태그로 씀 (버전정보)
          #태그로 커밋 해시를 쓰는 이유: 버전 번호를 사람이 매번 정하지 않아도 되고, 서버에 떠 있는 이미지가 정확히 어느 커밋인지 바로 알 수 있어요.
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
          # github 쪽에 빌드 캐시를 저장함
          # 러너는 매번 세 기계라서 이게 없으면 처음부터 빌드함
          cache-to: type=gha,mode=max,scope=frontend

      # ssh로 접속해서 .env의 TAG를 바꾸고 pull, up
      # 마지막으로 prune 해서 이름표 없는 예전 이미지를 지워서 디스크를 아낌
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

![](assets/images/posts/DOCKER2/file-20261201171747051.png)

자동 배포 완료

---

