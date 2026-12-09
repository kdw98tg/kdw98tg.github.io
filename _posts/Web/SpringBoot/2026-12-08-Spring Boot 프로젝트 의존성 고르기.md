---
layout: post

title: "[SpringBoot] Spring Boot 프로젝트 의존성 고르기 (start.spring.io)"

excerpt_image: /assets/images/thumbnails/spring-boot.png

categories:
  - Web

tags:
  - Spring-Boot
  - Java
  - Gradle

toc: true
toc_sticky: true

published: true

date: 2026-12-08
last_modified_at: 2026-12-08
---

## 들어가며

새 백엔드 프로젝트를 [start.spring.io](https://start.spring.io)에서 만들면서 어떤 의존성을 넣을지 정리했습니다. 버전은 **Spring Boot 4.2 + Java 25**를 골랐습니다.

의존성을 처음부터 다 넣을 필요는 없습니다. **지금 바로 쓸 것**만 생성할 때 고르고, 나머지는 **그 기능을 만들 때** `build.gradle`에 추가합니다. 쓰지 않는 의존성이 있으면 설정을 요구하거나 서버 시작 시 동작이 바뀔 수 있기 때문입니다. 예를 들어 Spring Security를 넣는 순간 모든 API에 로그인이 필요해집니다.

## 1. 프로젝트 생성할 때 고를 것

| 의존성 | 목적 |
| --- | --- |
| **Spring Web** | HTTP 요청을 받아 JSON으로 응답하는 API 서버를 만듭니다. 백엔드의 뼈대입니다 |
| **Validation** | "제목은 비어 있으면 안 됨" 같은 입력 검증을 어노테이션 한 줄로 처리합니다 |
| **Spring Data JPA** | SQL을 직접 쓰지 않고 Java 객체로 DB를 다룹니다 (ORM) |
| **PostgreSQL Driver** | Java가 PostgreSQL과 통신하게 해 줍니다 |
| **Flyway Migration** | DB 테이블 구조 변경을 SQL 파일로 버전 관리합니다. "DB용 Git"이라고 생각하면 됩니다. 배포할 서비스라면 처음부터 쓰는 게 좋습니다 |
| **Docker Compose Support** | 서버를 실행하면 `compose.yml`에 적힌 PostgreSQL을 자동으로 같이 띄워 줍니다 |
| **Lombok** | getter, 생성자 같은 반복 코드를 어노테이션으로 줄여 줍니다. 한국 자료 대부분이 써서 넣는 걸 추천합니다 |
| **Spring Boot DevTools** | 코드를 고치면 서버가 자동으로 재시작됩니다. 개발할 때만 동작합니다 |

### 몇 가지 보충

**Validation 예시**

```java
public record IdeaCreateRequest(
    @NotBlank String title,
    @Size(max = 1000) String content
) {}

@PostMapping("/ideas")
public IdeaResponse create(@RequestBody @Valid IdeaCreateRequest request) { ... }
```

`@Valid`가 붙은 요청이 조건을 어기면 컨트롤러 코드가 실행되기 전에 400 오류가 나갑니다.

**Flyway를 처음부터 쓰는 이유**

JPA에는 엔티티를 보고 테이블을 자동으로 만들어 주는 `ddl-auto` 설정이 있습니다. 개발 초기엔 편하지만, 운영 DB에서 컬럼이 자동으로 바뀌거나 지워질 위험이 있습니다. Flyway를 쓰면 테이블 변경을 이런 SQL 파일로 남깁니다.

```
src/main/resources/db/migration/
 ├─ V1__create_member.sql
 └─ V2__add_nickname_to_member.sql
```

서버가 시작할 때 아직 실행되지 않은 파일만 순서대로 실행하고, 어디까지 실행했는지 DB에 기록합니다. Flyway를 쓸 때는 JPA가 테이블을 건드리지 않도록 `ddl-auto`를 `validate`(엔티티와 테이블이 맞는지 확인만)로 둡니다.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

**Docker Compose Support**

프로젝트 루트에 `compose.yml`이 있으면, IDE에서 서버를 실행할 때 Spring Boot가 `docker compose up`을 대신 실행하고 DB 접속 정보도 자동으로 연결합니다. `application.yml`에 DB 주소를 따로 적지 않아도 로컬에서 바로 실행됩니다. Docker Compose에 대한 내용은 [Docker Compose로 로컬 환경 한 번에 띄우기](/docker/2026/12/01/Docker-Docker-Compose로-로컬-환경-한-번에-띄우기.html)에 정리했습니다.

## 2. 기능을 만들 때 추가할 것

| 의존성 | 언제 | 목적 |
| --- | --- | --- |
| **Spring Security** | 로그인 만들 때 | 인증과 권한 처리 ("로그인한 사람만 글쓰기") |
| **OAuth2 Client** | 로그인 만들 때 | 구글, 카카오, 네이버, GitHub 소셜 로그인 |
| **OAuth2 Resource Server** | 로그인 만들 때 | 프론트가 보내는 JWT 토큰 검증 |
| **springdoc-openapi** | API가 몇 개 생기면 | API 문서 화면(Swagger UI)을 자동으로 만들어 줍니다. start.spring.io에는 없어서 직접 추가합니다 |
| **Actuator** | 배포 준비할 때 | 서버가 살아 있는지 확인하는 health 주소를 제공합니다 |
| **jsoup** | 에디터 글 저장할 때 | 사용자가 쓴 HTML에서 위험한 스크립트를 제거합니다 (XSS 방지) |

### 나중에 추가하는 방법

start.spring.io에 있는 의존성은 사이트에서 같은 버전으로 프로젝트를 다시 만들고 **EXPLORE** 버튼으로 `build.gradle`을 열어서, 추가된 줄만 복사해 오면 됩니다. 버전은 Spring Boot가 관리하므로 적지 않습니다.

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
}
```

springdoc-openapi와 jsoup처럼 start.spring.io에 없는 라이브러리는 **버전을 직접 적어야** 합니다. 특히 springdoc은 Spring Boot 메이저 버전마다 맞는 버전이 다르므로, 공식 문서에서 사용 중인 Spring Boot 버전과 호환되는 버전을 확인하고 넣습니다.

```groovy
dependencies {
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:<호환 버전>'
    implementation 'org.jsoup:jsoup:<버전>'
}
```

## 정리

* 생성할 때: Web, Validation, JPA, PostgreSQL Driver, Flyway, Docker Compose Support, Lombok, DevTools
* 필요할 때: Security/OAuth2(로그인), springdoc(API 문서), Actuator(배포), jsoup(HTML 정리)
* Flyway를 쓰면 `ddl-auto`는 `validate`
* start.spring.io에 없는 라이브러리는 Spring Boot 버전과 호환되는 버전을 직접 확인
