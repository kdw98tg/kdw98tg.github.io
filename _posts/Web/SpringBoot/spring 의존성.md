

spring 4.2 + java 25 선택

### 백엔드: 지금 start.spring.io에서 고를 것

|의존성|목적|
|---|---|
|**Spring Web**|HTTP 요청을 받아 JSON으로 응답하는 API 서버를 만듭니다. 백엔드의 뼈대입니다|
|**Validation**|"제목은 비어 있으면 안 됨" 같은 입력 검증을 어노테이션 한 줄로 처리합니다|
|**Spring Data JPA**|SQL을 직접 쓰지 않고 Java 객체로 DB를 다룹니다 (ORM)|
|**PostgreSQL Driver**|Java가 PostgreSQL과 통신하게 해 줍니다. Beta도 PostgreSQL을 썼습니다|
|**Flyway Migration**|DB 테이블 구조 변경을 SQL 파일로 버전 관리합니다. "DB용 Git"이라고 생각하면 됩니다. 배포할 서비스라면 처음부터 쓰는 게 좋습니다|
|**Docker Compose Support**|서버를 실행하면 `compose.yml`에 적힌 PostgreSQL을 자동으로 같이 띄워 줍니다|
|**Lombok**|getter, 생성자 같은 반복 코드를 어노테이션으로 줄여 줍니다. 한국 자료 대부분이 써서 넣는 걸 추천합니다|
|**Spring Boot DevTools**|코드를 고치면 서버가 자동으로 재시작됩니다. 개발할 때만 동작합니다|

### 백엔드: 기능을 만들 때 추가할 것

| 의존성                        | 언제           | 목적                                                                  |
| -------------------------- | ------------ | ------------------------------------------------------------------- |
| **Spring Security**        | 로그인 만들 때     | 인증과 권한 처리 ("로그인한 사람만 글쓰기")                                          |
| **OAuth2 Client**          | 로그인 만들 때     | 구글, 카카오, 네이버, GitHub 소셜 로그인                                         |
| **OAuth2 Resource Server** | 로그인 만들 때     | 프론트가 보내는 JWT 토큰 검증                                                  |
| **springdoc-openapi**      | API가 몇 개 생기면 | API 문서 화면(Swagger UI)을 자동으로 만들어 줍니다. start.spring.io에는 없어서 직접 추가합니다 |
| **Actuator**               | 배포 준비할 때     | 서버가 살아 있는지 확인하는 health 주소를 제공합니다                                    |
| **jsoup**                  | 에디터 글 저장할 때  | 사용자가 쓴 HTML에서 위험한 스크립트를 제거합니다 (보안). Beta도 이 용도로 썼습니다                |

