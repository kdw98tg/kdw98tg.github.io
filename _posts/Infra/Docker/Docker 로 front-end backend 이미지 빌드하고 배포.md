```
docker build -t my-frontend . 
```

이미지를 만들고 빌드하기 위해서 해당 명령어를 사용할거임
저걸 하기 위해 아래 작업들을 함.
my-frontend 라는 이미지를 만들고 나중에 서버에서 빌드된 이미지를 다운받아서 컨테이너로 실행할거임.
그러면 알아서 잘 돌아감
-t 는 tag 이름임

여기서 . 은 내가 현재 빌드를 실행하는 디렉터리가 됨
그래서 .을 쓰면 지금 현재 디렉터리 안에 있는 모든 구성요소를 컨텍스트로 쓴다는거
현재 디렉터리의 구성요소들을 이미지 빌드에 사용할 수 있다는 의미임. 단 모든 파일이 이미지에 들어가는 것은 아니고 Dockerfile의 COPY 등의 명령어에 따라서 포함됨

근데 여기서 gitignore처럼 빌드에 포함 안시킬 녀석들도 생김. node_modules 이런거는 어차피 docker file 에서 npm install 할거니 필요없음. 그래서 dockerignore 파일에 넣음

dockerignore
```
node_modules
dist
```

이렇게 하고 나서, 이제 환경 세팅을 해줘야하는데 Dockerfile 을 사용해서 자동화 스크립트를 짜줘야 함

```
# ---- 1단계: 빌드용 (Node가 있는 이미지) ----
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build
```

이렇게 빌드 하고 나서, 이제 다음으로는 배포용 스크립트도 등록해야 함
```
# 이게 멀티스테이지 빌드 방식임
# Node로 프론트엔드를 빌드한 다음, 빌드 결과물만 Nginx에 넣어 서비스하는 방식임
# 이렇게 단계를 나누는 것을 멀티 스테이지 빌드라고 함

# --- 빌드용 ---
FROM node:22-alpine AS build
# 작업 디렉터리를 app폴더로 설정함. 이후 명령은 이 위치를 기준으로 실행됨
WORKDIR /app 
# package.json, package-lock.json 을 복사해서 
# ./ 즉, app/ 폴더 아래로 이동
COPY package.json package-lock.json ./
# package-lock.json 에 기록된 버전대로 패키지 설치
# npm install 과 달리 잠금 파일을 수정하지 않고, 두 파일의 의존성 정보가 맞지 않으면 오류를 냄
RUN npm ci
# 왼쪽 . 은 내 컴퓨터의 빌드 컨텍스트인 frontend/
# 오른쪽 . 은 이미지 내부의 작업 디렉터리 /app/
# 이때, .dockerignore에 지정한 파일은 제외됨
COPY . .
# 빌드 수행
RUN npm run build

# --- 2단계: 실행용 (nginx에만 있는 가벼운 이미지) ---
FROM nginx:alpine
# 빌드된 결과물이 /app/dist 에 있다고 치고, 그걸 nginx 루트 디렉터리인 html 로 이동
COPY --from=build /app/dist /usr/share/nginx/html
```

이게 멀티스테이지 빌드 방식임
Node로 프론트엔드를 빌드한 다음, 빌드 결과물만 Nginx에 넣어 서비스하는 방식임
이렇게 단계를 나누는 것을 멀티 스테이지 빌드라고 함

**`package.json`을 먼저 COPY하는 이유**: 소스만 바꿨을 때 `npm ci` 레이어를 캐시에서 다시 쓰게 하려는 거예요.
-> Docker는 이미지를 빌드할 때 이전에 실행했던 작업의 결과를 캐시로 저장해두고, 변경사항이 없으면 재사용함.
```
FROM node:22-alpine #캐시 사용
WORKDIR /app # 캐시 사용

COPY . . # 다시 실행
RUN npm ci # 다시 실행
RUN npm run build # 다시 실행
```

여기서 Copy . . 를 하면 소스코드가 변경된거를 Docker가 감지함
그러면 해당 단계부터 이후는 기존 캐시를 사용 못함
라이브러리를 변경하지 않았는데도 npm ci 를 다시 실행하는 거임

그래서 
```
FROM node:22-alpine # 캐시 사용
WORKDIR /app # 캐시 사용

COPY package.json package-lock.json ./ # 캐시 사용
RUN npm ci # 캐시 사용

COPY . . # 다시 실행
RUN npm run build # 다시 실행
```

이렇게하면 app.tsx 의 코들 한 줄만 수정했다고 했을때, package.json과 package-lock.json은 변경되지 않기 때문에, npm ci 까지 기존 캐시를 사용할 수 있음

만약, 라이브러리를 추가로 설치했다면 Copy packe... 부터 다시 빌드 되므로 또 변경사항이 반영 되는거임

```
cd frontend
docker build -t my-frontend .
```

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261130174314482.png)

빌드 완료 됨

이렇게 하고 나서, 이미지 만들었으니까, 이미지 바탕으로 컨테이너 돌리면 됨

```
docker run -d --name fe -p 5174:80 my-frontend
```
fe라는 이름으로 my-frontend 를 열거고, 내 맥에서 5174로 들어오는 요청을 nginx의 80포트로 전달해줌

```
docker exec -it fe sh
```
이걸로 fe라는 이름을 가진 내 컨테이너의 shell로 접속해서 안에 있는 빌드 결과물 볼 수 있음

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261130175023120.png)