---
layout: post

title: "[Docker] Spring Boot 백엔드 컨테이너 띄우기 (PostgreSQL 연결)"

excerpt_image: /assets/images/thumbnails/docker.png

categories:
  - Docker

tags:
  - Docker
  - Spring Boot
  - PostgreSQL
  - Backend

toc: true
toc_sticky: true

published: true

date: 2026-12-01
last_modified_at: 2026-12-01
---

## 들어가며

[PostgreSQL 컨테이너 띄우기](/docker/2026/11/30/Docker-PostgreSQL-컨테이너-띄우기.html)에서 `db` 컨테이너를 띄우고 `memo` 테이블에 데이터를 넣어 두었습니다. 이번 글에서는 **Spring Boot 백엔드를 이미지로 빌드하고 컨테이너로 실행해서, 그 PostgreSQL 컨테이너의 데이터를 조회**하는 데까지 정리합니다.

흐름은 다음과 같습니다.

1. 메모를 조회하는 간단한 API 만들기
2. DB 접속 정보를 환경변수로 분리하기
3. plain jar 끄기, `.dockerignore` 만들기
4. 멀티 스테이지 Dockerfile 작성
5. 네트워크로 백엔드와 DB 컨테이너 연결해서 실행

## 1. 메모 조회 API

`memo` 테이블의 `content`를 모두 가져오는 API입니다.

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

## 2. DB 접속 정보를 환경변수로 분리

`application.yml`에서 DB 접속 정보를 환경변수로 받도록 합니다.

```yaml
spring:
  application:
    name: sample-app
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/${DB_NAME:app}
    username: ${DB_USER:app}
    password: ${DB_PASSWORD:app}
```

`${DB_HOST:localhost}`는 **환경변수 `DB_HOST`가 있으면 그 값을 쓰고, 없으면 `localhost`를 쓴다**는 뜻입니다.

* 맥에서 IntelliJ로 실행할 때는 환경변수가 없으므로 기본값 `localhost`가 쓰입니다.
* 컨테이너로 실행할 때는 `-e DB_HOST=...`로 값을 바꿔 넣습니다.

이렇게 하면 **같은 이미지를 코드 수정 없이 여러 환경에서 쓸 수 있습니다.** 이미지 안에 접속 정보를 하드코딩하지 않는 것이 핵심입니다.

## 3. 빌드 준비

### plain jar 끄기

`build.gradle`에 아래 내용을 추가합니다.

```groovy
jar {
    enabled = false
}
```

Kotlin DSL(`build.gradle.kts`)을 쓴다면 이렇게 씁니다.

```kotlin
tasks.named<Jar>("jar") { enabled = false }
```

이 설정이 없으면 빌드했을 때 `build/libs/`에 jar 파일이 두 개 생깁니다.

| 파일 | 설명 |
| --- | --- |
| `xxx.jar` | 모든 의존성이 포함되어 있어서 이 파일 하나만으로 실행할 수 있는 jar |
| `xxx-plain.jar` | 의존성이 빠진 jar. 다른 프로젝트에서 라이브러리처럼 가져다 쓸 때 사용 |

뒤에서 볼 Dockerfile은 `*.jar`를 `app.jar` 하나로 복사하는데, 파일이 두 개면 여러 파일을 파일 하나로 복사할 수 없어서 빌드가 실패합니다. 실행용으로는 plain jar가 필요 없으므로 꺼 둡니다.

### .dockerignore

```
build
.gradle
.idea
.git
.env*
```

[프론트엔드](/docker/2026/11/30/Docker-프론트엔드-이미지-빌드하고-실행하기.html)와 같은 원리입니다. `build`, `.gradle`은 맥에서 생긴 빌드 결과물과 캐시라서 Docker로 보낼 필요가 없고, `.env*`처럼 비밀 정보가 들어갈 수 있는 파일도 빌드 컨텍스트에서 제외합니다.

## 4. Dockerfile (멀티 스테이지 빌드)

```dockerfile
# ---- 1단계: 빌드 (JDK) ----
FROM eclipse-temurin:25-jdk-noble AS build
WORKDIR /app

# Gradle 관련 파일만 먼저 복사하고 의존성 받기
COPY gradlew settings.gradle build.gradle ./
COPY gradle gradle
RUN ./gradlew dependencies --no-daemon

# 소스를 복사하고 실행 가능한 jar 빌드
COPY src src
RUN ./gradlew bootJar --no-daemon

# ---- 2단계: 실행 (JRE) ----
FROM eclipse-temurin:25-jre-noble
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### JDK와 JRE

| 구분 | 컴파일 | 실행 | 용도 |
| --- | --- | --- | --- |
| JDK | 가능 | 가능 | 개발, 빌드 |
| JRE | 불가능 | 가능 | 실행, 배포 |

빌드할 때는 Java 코드를 컴파일해야 하므로 JDK가 필요하고, 실행할 때는 JRE만 있으면 됩니다. 그래서 1단계는 JDK 이미지에서 jar를 만들고, 2단계는 더 가벼운 JRE 이미지에 jar만 가져옵니다. `FROM`부터 다음 `FROM` 전까지가 하나의 단계(스테이지)이고, 1단계에 `build`라는 별칭을 붙여서 2단계의 `COPY --from=build`로 결과물을 가져오는 구조입니다.

### 각 줄의 의미

| 명령어 | 설명 |
| --- | --- |
| `COPY gradlew settings.gradle build.gradle ./` | Gradle 실행 스크립트(`gradlew`), 프로젝트·모듈 설정(`settings.gradle`), 의존성·플러그인 설정(`build.gradle`)을 `/app`에 복사 |
| `COPY gradle gradle` | 내 컴퓨터의 `gradle` 폴더(Gradle Wrapper 설정)를 `/app/gradle`로 복사 |
| `RUN ./gradlew dependencies --no-daemon` | 프로젝트에 지정된 Gradle 버전을 받아 실행하고, 의존성을 미리 받아 둠 |
| `COPY src src` | 소스 코드 복사 |
| `RUN ./gradlew bootJar --no-daemon` | 실행 가능한 jar 빌드 |
| `COPY --from=build /app/build/libs/*.jar app.jar` | 1단계에서 만든 jar를 `app.jar`라는 이름으로 가져옴 |
| `EXPOSE 8080` | 컨테이너가 8080 포트를 쓴다는 표시 (실제 연결은 실행할 때 `-p`로) |
| `ENTRYPOINT ["java", "-jar", "app.jar"]` | 컨테이너가 시작될 때 `java -jar app.jar` 실행 |

> `--no-daemon`: Gradle 데몬은 빌드가 끝나도 백그라운드에 남아서 다음 빌드를 기다리는 Java 프로세스입니다. Docker 이미지 빌드처럼 한 번 빌드하고 끝나는 환경에서는 데몬을 남길 필요가 없으므로 이 옵션을 씁니다.

> `RUN`은 **이미지를 빌드할 때** 실행되고, `ENTRYPOINT`는 **그 이미지로 컨테이너를 시작할 때** 실행됩니다.

프론트엔드에서 `package.json`을 먼저 복사한 것처럼, 여기서도 Gradle 설정 파일을 먼저 복사하고 의존성을 받은 뒤에 `src`를 복사합니다. 그래서 소스만 바뀌었을 때는 의존성 받는 단계까지 캐시를 그대로 쓸 수 있습니다.

## 5. 이미지 빌드

```bash
cd sample-app
docker build -t my-backend .
```

## 6. 실행하면서 만난 문제들

### 처음 실행: DB에 연결되지 않음

```bash
docker run --rm -p 8080:8080 my-backend
```

(`--rm`은 컨테이너가 종료되면 자동으로 삭제하는 옵션입니다.)

이렇게 실행하면 DB에 연결되지 않습니다. 환경변수를 넣지 않았으니 `DB_HOST`가 기본값인 `localhost`가 되는데, **컨테이너 안에서 `localhost`는 내 맥이 아니라 백엔드 컨테이너 자기 자신**입니다. 백엔드 컨테이너 안에는 PostgreSQL이 없으니 접속할 수 없습니다.

### 네트워크로 컨테이너 연결

백엔드 컨테이너가 `db` 컨테이너를 찾으려면 두 컨테이너가 같은 네트워크에 있어야 합니다. 네트워크를 만들고, 이미 실행 중인 `db` 컨테이너를 연결합니다.

```bash
docker network create app-net
docker network connect app-net db
```

직접 만든 네트워크 안에서는 **컨테이너 이름으로 서로를 찾을 수 있습니다.** 그래서 백엔드를 같은 네트워크로 실행하면서 `DB_HOST`를 `db`로 넘겨 주면 됩니다. 네트워크에 대한 자세한 내용은 [네트워크와 Docker Compose](/docker/2026/11/30/Docker-네트워크와-Docker-Compose.html) 글에 정리해 두었습니다.

### Spring Security 때문에 요청이 막힘

중간에 API 요청이 막히는 문제도 있었습니다. 프로젝트에 Spring Security 의존성이 들어 있었는데, Spring Security는 따로 설정하지 않으면 **모든 요청에 인증을 요구**합니다. 이번 실습에서는 인증이 필요 없으므로 Spring Security 의존성을 지워서 해결했습니다. 인증이 필요한 실제 서비스라면 의존성을 지우는 대신, 허용할 경로를 Security 설정에서 지정해야 합니다.

### 다시 빌드해도 실행 중인 컨테이너는 그대로

코드를 고치고 이미지를 다시 빌드해도, **이미 실행 중인 컨테이너는 이전 이미지로 계속 돌아갑니다.** 컨테이너는 만들어질 때의 이미지를 기준으로 실행되기 때문입니다. 새 이미지를 반영하려면 기존 컨테이너를 지우고 다시 실행해야 합니다.

```bash
docker rm -f backend
```

## 7. 최종 실행

```bash
docker run -d --name backend --network app-net -p 8080:8080 -e DB_HOST=db my-backend
```

| 옵션 | 설명 |
| --- | --- |
| `--name backend` | 컨테이너 이름 |
| `--network app-net` | `db`와 같은 네트워크에서 실행 |
| `-p 8080:8080` | 내 맥의 8080 포트를 컨테이너의 8080 포트에 연결 |
| `-e DB_HOST=db` | DB 주소를 `db` 컨테이너로 지정 (나머지는 기본값 `app` 사용) |

API를 호출해 봅니다.

```bash
curl localhost:8080/api/memos
```

```
["도커에서 첫 데이터"]
```

PostgreSQL 글에서 `psql`로 넣었던 데이터가 백엔드 API를 통해 조회되면 성공입니다.

## 정리

| 명령어 / 파일 | 설명 |
| --- | --- |
| `application.yml` | `${DB_HOST:localhost}` 형태로 접속 정보를 환경변수로 분리 |
| `jar { enabled = false }` | plain jar를 만들지 않도록 설정 |
| `Dockerfile` | 1단계 JDK로 jar 빌드, 2단계 JRE로 jar만 실행 |
| `docker build -t my-backend .` | 백엔드 이미지 빌드 |
| `docker network create app-net` | 컨테이너끼리 통신할 네트워크 생성 |
| `docker network connect app-net db` | 실행 중인 `db` 컨테이너를 네트워크에 연결 |
| `docker run -d --name backend --network app-net -p 8080:8080 -e DB_HOST=db my-backend` | 백엔드 실행 |

* 컨테이너 안의 `localhost`는 내 컴퓨터가 아니라 그 컨테이너 자신
* 같은 네트워크 안에서는 컨테이너 이름으로 다른 컨테이너에 접속
* 이미지를 다시 빌드하면 컨테이너도 지우고 다시 실행해야 반영됨

다음 글 [Docker Compose로 로컬 환경 한 번에 띄우기](/docker/2026/12/01/Docker-Docker-Compose로-로컬-환경-한-번에-띄우기.html)에서는 지금까지 손으로 실행한 세 컨테이너를 Compose 파일 하나로 묶어 봅니다.
