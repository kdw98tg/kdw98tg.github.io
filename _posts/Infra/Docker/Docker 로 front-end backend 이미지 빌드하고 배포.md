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

---

PostgreSql 도커에서 띄우는 방법
ForntEnd 는 내 코드를 직접 넣어야 하기 떄문에 루트 디렉터리에 직접 dockerfile을 만들어서 관리함
PostgreSql은 그럴 필요가 없기 떄문에 그냥 docker에서 이미지 받아가지고 작업함

그리고 영속성있는 데이터를 만들기 위해서 volume을 만듦

```
docker volume create pgdata
```

```
docker run -d --name db -e POSTGRES_USER=app -e POSTGRES_PASSWORD=app -e POSTGRES_DB=app -p 5432:5432 -v pgdata:/var/lib/postgresql/data postgres:17
```

postgre sql 17버전으로 고정하는 이유는 18버전부터 데이터 경로가 바뀌어서 그럼

잘 떴는지 확인해봄
```
docker logs -f db
```

db 직접 접속
```
docker exec -it db psql -U app -d app
```

실행
```
CREATE TABLE memo (id serial PRIMARY KEY, content text);
INSERT INTO memo (content) VALUES ('도커에서 첫 데이터');
SELECT * FROM memo;
```


---

```java
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.List;


@RestController
public class MemoController {
    private final JdbcTemplate jdbc;

    public MemoController(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @GetMapping("/api/memos")
    public List<String> memos() {
        return jdbc.queryForList("SELECT content FROM memo", String.class);
    }
}
```

```yml
spring:
  application:
    name: sample-app
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/${DB_NAME:app}
    username: ${DB_USER:app}
    password: ${DB_PASSWORD:app}
```

`${DB_HOST:localhost}`는 "환경변수 `DB_HOST`가 있으면 그 값을 쓰고, 없으면 `localhost`를 쓴다"는 뜻이에요.

- 맥에서 IntelliJ로 실행할 때는 기본값 `localhost`가 쓰여요.
- 컨테이너로 실행할 때는 `-e DB_HOST=...`로 바꿔 끼워요.

**같은 이미지를 코드 수정 없이 여러 환경에서 쓰는 방법**이 이거예요. 이미지에 접속 정보를 하드코딩하지 않는 게 핵심이에요.

```
jar{
	enabled = false 
}
```

#### 3-3. plain jar 끄기
```

`build.gradle`에 아래를 추가하세요.

jar { enabled = false }

Kotlin DSL(`build.gradle.kts`)을 쓴다면 이렇게 쓰세요.

tasks.named<Jar>("jar") { enabled = false }
```

이걸 안 하면 `build/libs/`에 `xxx.jar`와 `xxx-plain.jar` 두 개가 생겨요. 그러면 Dockerfile의 `COPY *.jar app.jar`가 "파일 여러 개를 파일 하나로 복사할 수 없다"는 에러로 실패해요. plain jar는 라이브러리가 빠진 버전이라 실행용으로는 쓸모가 없어요.

jar는 모든 의존성들이 다 포함되어서 혼자서도 배포하면 돌아가는 파일이고
jar_plain은 그런거 다 빠지고 dll 처럼 라이브러리 만들때 사용하는 파일

.dockerignore 생성

```
build
.gradle
.idea
.git
.env*
```

frontend와 같은 원리예요. `build`, `.gradle`은 맥에서 생긴 빌드 결과물과 캐시라서 엔진에 보낼 필요가 없어요.

dockerfile 생성
```
# ---- 1단계: 빌드 (JDK) ----
# 빌드에서는 jdk가 필요함
# jdk는 Java 코드 컴파일 가능, Java 실행 가능, 사용목적은 개발 및 빌드
# jre는 Java 코드 컴파일 불가능, Java 실행 가능, 사용목적은 실행 및 배포
# 그래서 둘 다 필요함
FROM eclipse-temurin:25-jdk-noble AS build
WORKDIR /app
# 로컬 프로젝트의 Gradle 관련 파일들을 Docker 내부의 /app 에 복사
# gradlew: Gradle을 실행하는 스크립트
# settings.gradle: 프로젝트 이름 및 모듈 설정
# build.gradle: 의존성, 플러그인, 빌드 설정
COPY gradlew settings.gradle build.gradle ./
# Copy [내 컴퓨터의 경로] [Docker 내부의 경로]
# 내 컴퓨터의 gradle 폴더에 있는 내용을 app/gradle로 넣는거임
COPY gradle gradle
# 현재 디렉토리의 Gradle Wrapper를 실행
# Gradle Wrapper는 프로젝트에 저장된 Gradle 버전을 자동으로 내려받아서 실행해 주는 도구
# dependencies: 프로젝트의 의존성 정보를 확인하고 해석함
# --no-daemon: 상시 실행되는 Gradle 데몬을 사용하지 않도록 설정함
# gradle 데몬은 빌드가 끝나도 백그라운드에 남아서 다음 빌드를 기다리는 Java 프로세스 임
# --no-daemon은 다음 빌드를 위해서 데몬을 계속 유지하지 않겠다는 옵션임
# Docker 이미지 빌드 처럼 한번 빌드하고 끝내는 환경에서 자주 사용함
RUN ./gradlew dependencies --no-daemon
COPY src src
RUN ./gradlew bootJar --no-daemon

# --- 2단계 ---
# From 부터 다음 From 까지를 하나의 단계(스테이지) 라고 생각하면됨
# 그래서 1단계에서 별칭을 붙여서 2단계로 가져오는 작업을 하는거임
FROM eclipse-temurin:25-jre-noble
WORKDIR /app
# build 단계에서 만든 JAR 파일을 현재 단계로 가져와서 app.jar 이라는 이름으로 복사하는 코드
# 해당 단계의 어떤.jar 파일을 app.jar로 내 작업 디렉터리에 저장함
COPY --from=build /app/build/libs/*.jar app.jar
# 컨테이너 안의 8080포트를 사용한다는 것을 명시
# 다만 이 명령 자체가 서버의 포트를 설정하거나, 내 컴퓨터에서 접속할 수 있도록 포트를 연결하는건 아님
# 내 컴퓨터에서 접속하려면 컨테이너 실행시 -p로 연결함
# docker run -p 8080:8080 my-backend
EXPOSE 8080
# ENTRYPOINT
# 컨테이너가 시작될 때 실행할 명령을 지정함
# 아래 터미널 명령과 같은 의미임
# java -jar app.jar
# Run과 다른 점은 RUN은 이미지 빌드 중에 실행되고
# EntryPoint는 그 이미지로 컨테이너를 시작할 때 실행됨
ENTRYPOINT ["java", "-jar", "app.jar"]

```

```
cd sample-app
```

```
docker build -t my-backend .
```

```
docker run --rm -p 8080:8080 my-backend
```
-> 바로 실행 안됨. 왜냐하면 환경변수 안넣어서 localhost로 실행됐거든. localhost 즉, 내 컴퓨터에는 postgresql 이 없기 때문에 안됨. 
spring 의 application.yml 을 보면, 환경변수 넣는게 있음. 이거를 실행할 때 넣어줘야 하는듯함
그리고 app-net 이라는게 없어서 잘 안됨
네트워크를 만들어야 함

```
docker network create app-net
docker network connect app-net db
```

그리고 중간에 spring sequrity 때문에 통신이 안됐었는데 그거 의존성 지우고 하니까 됐음.
그리고 빌드를 새로하면 돌아가고 있던 컨테이너가 바로 갱신되는게 아님
그래서 이미 돌아가는 컨테이너 지우고 다시 실행해야 함

```
kdw98tg@gimdong-uui-MacBookPro sample-app % docker run -d --name backend --network app-net -p 8080:8080 -e DB_HOST=db my-backend
f933de85a59231d36c928df43b84ed16d67146365d19028e527307464f10fb0a
kdw98tg@gimdong-uui-MacBookPro sample-app % curl localhost:8080/api/memos                                                       
["도커에서 첫 데이터"]%    
```


---

지금까지는 손으로 front 빌드하고, db 빌드하고, backend 빌드해서 사용함

근데 이게 귀찮음

그래서 사용하는게 docker compose 임

그리고 리버스 프록시까지 구현해봄

기존 컨테이너 정리
```
docker rm -f fe backend db
```

nginx conf 만들기
/frontend/nginx.conf
```
server{
    listen 80;

    # React 빌드 결과물(정적 파일)을 보여줌.
    location / {
        root /usr/share/nginx/html;
        index index.html;
        # /about 같은 경로로 새로고침해도 404가 나지 않게 해줌. React 라우터를 쓸때 필요함
        try_files $uri $uri/ /index.html;
    }

    # api로 시작하는 요청을 backend 컨테이너로 그대로 넘김
    # 컨테이너 별칭을 사용해서 사용할거임
    location /api/{
        # 주소 끝에 /를 붙이지 않아야함
        # 그래야 api/memos가 그대로 전달됨.
        # 끝에 /를 붙이면, /api 부분이 잘려서 /memos 로만 전달됨
        proxy_pass http://backend:8080;
    }
}
```

**왜 이렇게 할까요?** 브라우저 입장에서는 화면과 API가 둘 다 `localhost`(같은 주소)에서 와요. 그래서 **CORS 설정이 필요 없어요.** backend 포트를 바깥에 열 필요도 없어서 보안상으로도 좋아요.

```
# --- 2단계: 실행용 (nginx에만 있는 가벼운 이미지) ---
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
# 빌드된 결과물이 /app/dist 에 있다고 치고, 그걸 nginx 루트 디렉터리인 html 로 이동
COPY --from=build /app/dist /usr/share/nginx/html
```

```
#nginx의 설정을 복사해서 기본 설정을 덮어씀
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

```
import { useEffect, useState } from "react";
import "./App.css";

function App() {
  const [memos, setMemos] = useState<string[]>([]);
  useEffect(() => {
    //지금 보면 디폴트 경로 안적혀 있음
    //nginx conf 에서 작업 해놔서 그럼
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

docker-compose.yml 생성
```
services:
  db:

  backend:

  frontend:
  
  volumes:
```

이렇게하고 원래는 다 따로 돌렸던거를 한번에 선언할 수 있다

```
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    volumes:
      # pgdata라는 볼륨을 컨테이너 내부의 /var/... 에 연결함
      # 컨테이너 내부의 DB 저장경로로 옮기는거임
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      # 컨테이너 안의 셸로 뒤의 명령을 실행함
      # cmd 창에 "pg_isready -U app -d app" 라는 명령어 실행
      # 사용자 이름 app, db 이름 app으로 설정
      # 검사를 5초 간격으로 수행함
      # retries: 10  연속으로 10번 실패하면 컨테이너 상태를 unhealthy로 표시함
      # unhealthy가 된다고 컨테이너가 자동으로 재시작되지는 않습니다.
      # 또한 pg_isready는 준비 상태 검사이므로, 계정 인증이나 실제 쿼리 성공까지 보장하는 것은 아닙니다.
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      retries: 10


  backend:
    # sample-app 를 빌드 컨텍스트로 사용함
    # 그 안의 Dockerfile로 이미지를 만듦
    build: ./sample-app
    # 백엔드 컨테이너에 환경변수 주입
    environment: 
      DB_HOST: db
    # 앞서 설정한 db의 healthcheck가 성공해 healthy 상태가 될때까지 기다렸다가 
    # 백엔드를 시작하는 설정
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
  #이미 만들어져있는 pgdata를 사용하겠다는 뜻
  pgdata:
    #true로 해두면 Compose가 볼륨을 새로 만들지 않으므로, 미리 생성해 둬야함
    # compose가 관리하는 volume 이아니라 외부에서 생성된 볼륨을 끼워넣겠다는 뜻
    external: true

```


```
docker compose up --build
```

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201125410389.png)

흐름은 다음과 같음

브라우저 -> localhost:80 -> frontend: nginx ->  /  -> 리엑트 정적 파일 
									->  /api -> backend:8080 -> db:5432 -> pgdata

지금은 build 해서 터미널 하나 잡아먹는데
```
docker compose up -d --build
```
하면 백그라운드로 동작함
`up -d --build`: 바뀐 부분만 다시 빌드하고, 바뀐 컨테이너만 새로 만들어요. 앞에서 손으로 하던 `build → rm → run`을 한 번에 해 줘요.

```
docker compose ps
docker compose logs -f backend
docker compose down
```

등등 많이 사용함

---

지금 보면 모든 파일들은 내 pc 안에 저장되어 있음
이거를 docker hub에 올려서 다른 pc에서도 같은 환경을 쓰게 하는거임

이번 포스팅은 올려보는거 할거임

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201130454426.png)

docker hub 가입, Account Settings

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201130516613.png)

Personal access tokens

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201131100053.png)


```
docker login -u kdw98tg
```

지금 이미지 이름은 `my-backend`, `my-frontend`였죠. 레지스트리에 올리려면 이런 형식이어야 해요.

<도커허브아이디>/<저장소이름>:<태그>
예: kdw98/sample-backend:1.0

- **아이디 부분**: 어느 계정의 저장소에 올릴지 정해요. 이 부분이 없으면 push가 거부돼요.
- **태그**: 버전 이름표예요. 생략하면 `latest`가 붙어요. 그런데 `latest`만 쓰면 "서버에 지금 어떤 버전이 떠 있는지" 알 수 없고 되돌리기도 어려워요. **`1.0`, `1.1`처럼 버전을 붙이는 습관**을 들이세요.

맥으로 빌드하면 좀 오래걸릴 수 있긴함 arm 이 amd 를 흉내내면서 하기 때문
```
docker buildx build --platform linux/amd64 -t kdw98tg/sample-backend:1.0 --push ./sample-app
```

```
docker buildx build --platform linux/amd64 -t kdw98tg/sample-frontend:1.0 --push ./frontend
```

```

```

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201141340310.png)

![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201141840762.png)

---

EC2 설정

docker 설치
```
curl -fsSL https://get.docker.com | sudo sh
```

관리자 권한 주기
```
sudo usermod -aG docker ubuntu
```

되는지 확인
```
docker run --rm hello-world
```

제일 낮은거 해서 메모리 1기가임 혹시나 죽을까봐 스왑 메모리 추가
```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

```
mkdir ~/app && cd ~/app
```
```
nano .env
```

```
chmod 600 .env
```

```
nano init.sql
```

```
CREATE TABLE memo (id serial PRIMARY KEY, content text);
INSERT INTO memo (content) VALUES ('EC2에서 첫 데이터');
```
![](assets/images/posts/Docker%20로%20front-end%20backend%20이미지%20빌드하고%20배포/file-20261201154129441.png)

# Step 6. EC2에 배포하기

## 시작 전 체크리스트

- [ ] Step 5 완료: Docker Hub에 `<아이디>/sample-backend:1.0`, `<아이디>/sample-frontend:1.0`이 올라가 있음
- [ ] 두 이미지가 `linux/amd64`로 빌드됨 (맥에서 확인)
  ```bash
  docker buildx imagetools inspect <아이디>/sample-backend:1.0
  ```
- [ ] AWS 계정 있음

이 문서의 `<아이디>`는 본인 Docker Hub 아이디, `<퍼블릭IP>`는 EC2 퍼블릭 IPv4 주소로 바꿔서 쓰세요.

```
[맥] 이미 push 완료 → [Docker Hub] → pull → [EC2] docker compose up
```

서버에서는 **빌드하지 않아요.** 만들어 둔 이미지를 받아서 실행만 해요.

---

## 6-1. EC2 인스턴스 만들기

AWS 콘솔 → EC2 → **인스턴스 시작**. 먼저 오른쪽 위 리전이 **서울(ap-northeast-2)**인지 확인하세요.

| 항목 | 선택 | 이유 |
|---|---|---|
| 이름 | `docker-test` 등 자유 | |
| AMI (OS) | **Ubuntu Server 24.04 LTS** | 자료가 가장 많아요 |
| 아키텍처 | **64비트(x86)** ⚠️ | amd64로 빌드했으니 맞춰야 해요. `Arm`을 고르면 `exec format error`가 나요 |
| 인스턴스 유형 | **"프리 티어 사용 가능"** 표시가 있는 것 (t2.micro / t3.micro) | `t4g`로 시작하는 건 ARM이라 안 돼요 |
| 키 페어 | **새 키 페어 생성** → RSA, `.pem` | 서버 접속 열쇠예요. **다시 받을 수 없으니** 잘 보관하세요 |
| 스토리지 | 8GB → **20GB** 정도 | 이미지 몇 개만 받아도 8GB는 금방 차요 |

**보안 그룹 (서버 방화벽)**

| 규칙 | 소스 | 의미 |
|---|---|---|
| SSH (22) | **내 IP** | 나만 서버에 접속할 수 있게 |
| HTTP (80) | 위치 무관 (0.0.0.0/0) | 누구나 웹페이지를 볼 수 있게 |

5432(DB)와 8080(backend)은 **열지 마세요.** 바깥으로 열린 입구는 nginx(80번) 하나뿐이에요. 로컬(Step 4) 구조가 서버에서도 그대로 보안 설계가 돼요.

인스턴스가 만들어지면 상세 화면에서 **퍼블릭 IPv4 주소**를 복사해 두세요.

---

## 6-2. 서버 접속 (맥 터미널)

`.pem` 파일이 있는 폴더에서 실행하세요.

```bash
chmod 400 내키.pem
```

```bash
ssh -i 내키.pem ubuntu@<퍼블릭IP>
```

- `chmod 400`: 키 파일을 나만 읽을 수 있게 해요. 권한이 넓으면 ssh가 `UNPROTECTED PRIVATE KEY FILE` 에러를 내면서 접속을 거부해요.
- `ubuntu`: Ubuntu AMI의 기본 사용자 이름이에요.
- 처음 접속할 때 `Are you sure you want to continue connecting?`라고 물으면 `yes`를 입력하세요.

프롬프트가 `ubuntu@ip-172-...:~$`로 바뀌면 **지금부터 입력하는 명령은 서버에서 실행돼요.**

---

## 6-3. Docker 설치 (서버)

Docker 공식 설치 스크립트를 써요.

```bash
curl -fsSL https://get.docker.com | sudo sh
```

```bash
sudo usermod -aG docker ubuntu
```

```bash
exit
```

- `usermod`: `sudo` 없이 `docker` 명령을 쓸 수 있게 `ubuntu` 사용자를 docker 그룹에 추가해요.
- 그룹 변경은 **다시 로그인해야 적용돼요.** `exit`로 나갔다가 6-2의 `ssh` 명령으로 다시 접속하세요.

다시 접속한 다음 확인하세요.

```bash
docker compose version
```

버전이 나오면 설치 완료예요. (맥의 Docker Desktop과 달리 서버에는 Docker 엔진만 설치돼요.)

---

## 6-4. 스왑 메모리 추가 (서버) ⚠️ 중요

프리티어 서버는 메모리가 **1GB**예요. Spring + Postgres + nginx를 같이 띄우면 메모리가 부족해서 backend가 **아무 에러 메시지 없이 죽는** 일이 자주 생겨요. 디스크 일부를 메모리처럼 쓰는 스왑을 2GB 추가하세요.

```bash
sudo fallocate -l 2G /swapfile
```

```bash
sudo chmod 600 /swapfile
```

```bash
sudo mkswap /swapfile
```

```bash
sudo swapon /swapfile
```

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

마지막 줄은 재부팅해도 스왑이 유지되게 하는 설정이에요. 확인은 이렇게 하세요.

```bash
free -h
```

`Swap: 2.0Gi`가 보이면 돼요.

---

## 6-5. 서버용 파일 3개 만들기 (서버)

```bash
mkdir ~/app && cd ~/app
```

파일은 `nano`로 만들어요. `nano 파일이름`으로 열고, 붙여 넣은 뒤 `Ctrl+O` → `Enter`(저장) → `Ctrl+X`(종료)를 누르면 돼요.

### ① `.env`: 비밀 값을 모아 두는 파일

```bash
nano .env
```

```
DB_NAME=app
DB_USER=app
DB_PASSWORD=여기에-길고-복잡한-비밀번호
```

저장한 뒤 나만 읽을 수 있게 권한을 바꾸세요.

```bash
chmod 600 .env
```

진짜 서버라서 비밀번호를 `app`으로 두면 안 돼요. 이 파일은 **서버에만** 두고 git이나 이미지에는 절대 넣지 마세요.

### ② `init.sql`: 빈 DB에 테이블 자동 생성

서버의 DB는 비어 있어서 memo 테이블이 없어요. Step 2에서 손으로 했던 테이블 생성을 자동으로 하게 만들 거예요.

```bash
nano init.sql
```

```sql
CREATE TABLE memo (id serial PRIMARY KEY, content text);
INSERT INTO memo (content) VALUES ('EC2에서 첫 데이터');
```

Postgres 이미지는 `/docker-entrypoint-initdb.d/` 폴더에 있는 `.sql` 파일을 **DB를 처음 만들 때 한 번만** 실행해요. Step 2의 "환경변수는 볼륨이 비어 있을 때 한 번만 적용된다"와 같은 규칙이에요.

### ③ `docker-compose.yml`

```bash
nano docker-compose.yml
```

`<아이디>`는 본인 Docker Hub 아이디로 바꾸세요.

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 5s
      retries: 10
    restart: unless-stopped

  backend:
    image: <아이디>/sample-backend:1.0
    environment:
      DB_HOST: db
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  frontend:
    image: <아이디>/sample-frontend:1.0
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: unless-stopped

volumes:
  pgdata:
```

### 로컬 compose(Step 4)와 달라진 점

| 로컬 (Step 4) | 서버 (Step 6) | 이유 |
|---|---|---|
| `build: ./sample-app` | `image: <아이디>/sample-backend:1.0` | 서버에는 소스코드가 없어요. 이미지를 받아서 실행만 해요 |
| 비밀번호를 파일에 직접 적음 | `${DB_PASSWORD}` | compose가 같은 폴더의 `.env`를 자동으로 읽어서 채워 줘요. compose 파일은 공개돼도 괜찮게 만들어요 |
| `external: true` | 일반 볼륨 | 서버에는 기존 볼륨이 없으니 compose가 새로 만들게 해요 |
| 없음 | `init.sql` 마운트 | 빈 DB에 테이블을 자동으로 만들어요 |
| 없음 | `restart: unless-stopped` | 컨테이너가 죽거나 서버가 재부팅돼도 **자동으로 다시 떠요.** 서버에서는 필수예요 |

backend에 넘기는 `DB_NAME`, `DB_USER`, `DB_PASSWORD`가 Step 3-2의 `${DB_PASSWORD:app}` 빈칸을 채워요. 같은 이미지가 로컬에서는 기본값 `app`으로, 서버에서는 `.env`의 비밀번호로 동작해요. **같은 이미지, 다른 설정.**

---

## 6-6. 실행 (서버)

Docker Hub 저장소가 private이면 먼저 로그인하세요. 서버용으로는 **Read-only Access Token**을 따로 만들어서 쓰는 걸 추천해요.

```bash
docker login
```

```bash
docker compose up -d
```

`build`가 없으니 이미지를 **pull**해서 바로 실행해요.

```bash
docker compose ps
```

세 서비스가 모두 `Up` 상태이고, db는 `(healthy)`여야 해요.

```bash
docker compose logs -f backend
```

`Started ...Application`이 나오면 `Ctrl+C`로 빠져나오세요.

---

## 6-7. 확인 (맥 브라우저)

```
http://<퍼블릭IP>
```

`EC2에서 첫 데이터`가 보이면 **배포 성공이에요.** 🎉 이 주소는 다른 사람 폰에서도 열려요.

---

## 6-8. 문제가 생겼을 때

| 증상 | 원인과 해결 |
|---|---|
| 브라우저가 계속 로딩하다 시간 초과 | 보안 그룹에 HTTP(80)가 안 열렸어요. EC2 → 인스턴스 → 보안 탭 → 인바운드 규칙을 확인하세요 |
| `exec format error` | 이미지와 서버의 CPU가 안 맞아요. 인스턴스가 x86인지, 이미지가 `linux/amd64`인지 확인하세요 |
| backend가 계속 재시작됨, `Exited (137)` | 메모리 부족이에요. `free -h`로 6-4 스왑이 적용됐는지 확인하세요 |
| `pull access denied` | private 저장소인데 로그인을 안 했거나, 이미지 이름에 오타가 있어요 |
| 화면은 뜨는데 목록이 비어 있음 / 502 | `docker compose logs backend`를 확인하세요. DB 비밀번호 문제라면, 처음 실행한 **뒤에** `.env`를 바꾼 경우예요. 볼륨에는 처음 비밀번호가 남아 있어요 |
| `relation "memo" does not exist` | `init.sql`은 볼륨이 비어 있을 때만 실행돼요. 파일을 나중에 추가했다면 `docker compose down -v`로 볼륨을 지우고 다시 `up -d`하세요 (**DB 데이터가 전부 삭제돼요**) |
| `ssh: Connection timed out` | 내 IP가 바뀌었어요(카페, 다른 와이파이 등). 보안 그룹의 SSH 규칙을 현재 IP로 수정하세요 |

---

## 6-9. 코드를 고쳤을 때 업데이트하는 흐름

**맥에서:** 새 태그로 빌드하고 push하세요.

```bash
docker buildx build --platform linux/amd64 -t <아이디>/sample-backend:1.1 --push ./sample-app
```

**서버에서:** `docker-compose.yml`의 태그를 `1.0`에서 `1.1`로 바꾸고 실행하세요.

```bash
docker compose up -d
```

바뀐 backend만 새로 받아서 교체돼요. 문제가 생기면 태그를 `1.0`으로 되돌리고 다시 `up -d`하면 **롤백**이 끝나요. `latest` 대신 버전 태그를 쓰는 이유가 이거예요.

---

## 6-10. ⚠️ 비용 관리

- 연습이 끝나면 인스턴스를 **중지(Stop)** 또는 **종료(Terminate)**하세요. 중지해도 디스크(EBS) 비용은 계속 나갈 수 있어요. 완전히 끝냈으면 종료하세요.
- 중지했다가 다시 시작하면 **퍼블릭 IP가 바뀌어요.** 고정 IP(탄력적 IP)도 조건에 따라 과금돼요.
- AWS 콘솔 → **Billing → Budgets**에서 예산 알림(예: 1달러)을 꼭 걸어 두세요.

---

## 다음에 해볼 것 (선택)

- **CI/CD**: GitHub Actions로 6-9의 "빌드 → push → 서버에서 태그 바꾸고 up"을 git push만으로 자동화
- **도메인 + HTTPS**: IP 대신 도메인 주소로 접속하고 HTTPS 적용
- **빌드 속도 개선**: Dockerfile 1단계(빌드용) `FROM` 줄에 `--platform=$BUILDPLATFORM`을 붙이면, 에뮬레이션 없이 맥 네이티브로 빌드돼서 amd64 빌드가 훨씬 빨라져요
  ```dockerfile
  FROM --platform=$BUILDPLATFORM eclipse-temurin:21-jdk AS build
  ```

---

> 이 문서의 명령어는 실제 서버에서 실행해 보지 않은 상태로 작성했어요. AWS 콘솔 메뉴 이름, 프리티어 인스턴스 유형, 요금 정책은 바뀌었을 수 있으니 화면과 다르면 콘솔을 기준으로 하세요.


