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