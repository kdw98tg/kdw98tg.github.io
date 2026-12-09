---
layout: post

title: "[SpringBoot] 대규모 시스템 설계 - Snowflake ID와 대량 테스트 데이터 넣기"

excerpt_image: /assets/images/thumbnails/spring-boot.png

categories:
  - Web

tags:
  - Spring-Boot
  - Snowflake
  - JPA
  - Database

toc: true
toc_sticky: true

published: true

date: 2026-12-09
last_modified_at: 2026-12-09
---

## 들어가며

게시글 API를 설계하면서 **게시글 ID를 어떻게 만들지**부터 정합니다. 이 강의에서는 DB의 `AUTO_INCREMENT`나 `UUID`를 쓰지 않고, **애플리케이션에서 오름차순 고유 숫자를 직접 생성**합니다. 그 이유와 Snowflake 알고리즘, 그리고 다음 글의 페이징 실습을 위해 게시글 1,200만 건을 넣는 방법을 정리합니다.

## 1. 왜 AUTO_INCREMENT나 UUID를 쓰지 않을까

이 선택을 이해하려면 [분산 데이터베이스](/web/2026/12/09/대규모-시스템-설계-분산-데이터베이스-%28샤딩,-복제%29.html)와 **인덱스 구조**를 같이 봐야 합니다.

| 방식 | 문제 |
| --- | --- |
| **AUTO_INCREMENT** | DB 한 대 안에서만 고유함. 샤딩으로 DB가 여러 대가 되면 **각 DB가 따로 1, 2, 3...을 만들어서 ID가 겹침**. 또 ID만 보고 전체 게시글 수를 짐작할 수 있음 |
| **UUID** | 여러 곳에서 만들어도 겹치지 않지만 **무작위 값**이라 순서가 없음. 128비트로 크기도 큼 |

UUID의 "순서가 없다"는 점이 왜 문제인지는 MySQL(InnoDB)의 인덱스 구조와 관련이 있습니다.

* InnoDB는 테이블 데이터를 **PK 순서로 정렬된 B+tree**(Clustered Index)에 저장합니다.
* PK가 오름차순이면 새 데이터는 항상 **맨 끝에** 추가되어 효율적입니다.
* PK가 무작위면 새 데이터가 **중간 아무 곳에나** 끼어들어야 해서, 페이지를 쪼개고 재배치하는 비용이 생깁니다.
* 또 보조 인덱스는 행을 찾기 위해 PK 값을 함께 저장하므로, PK가 크면 **모든 인덱스가 커집니다.**

그래서 필요한 조건은 **분산 환경에서도 고유하고, 오름차순이고, 크기가 작은 숫자**입니다. 이런 숫자를 만드는 알고리즘은 이미 여러 개 공개되어 있고, 강의에서는 **Snowflake**를 사용합니다.

## 2. Snowflake

Snowflake는 Twitter에서 만든 알고리즘으로, 분산 시스템에서 **고유한 64비트 ID**를 생성합니다. 64비트를 이렇게 나눠 씁니다.

```
| 1비트 | 41비트            | 10비트   | 12비트    |
| 부호  | 타임스탬프 (ms)   | 노드 ID  | 시퀀스    |
```

| 부분 | 역할 |
| --- | --- |
| 부호 (1비트) | 항상 0. 양수로 만들기 위함 |
| 타임스탬프 (41비트) | 기준 시점부터 지난 밀리초. **앞자리가 시간이라 ID가 시간 순으로 커짐** |
| 노드 ID (10비트) | ID를 만든 서버 번호. 서버마다 다르므로 **서로 다른 서버의 ID가 겹치지 않음** |
| 시퀀스 (12비트) | 같은 서버, 같은 밀리초 안에서 0, 1, 2... 증가. 밀리초당 서버 한 대에서 4096개까지 |

* DB에 물어보지 않고 **애플리케이션 메모리에서 바로** 만들 수 있어서 빠릅니다.
* 64비트라 Java의 `long`, DB의 `BIGINT`에 그대로 들어갑니다.
* 시간이 앞자리에 있으므로 **ID 순서 ≈ 생성 순서**입니다. 다음 글에서 이 성질을 정렬에 이용합니다.

> 각 부분의 비트 수와 기준 시점은 구현마다 조금씩 다를 수 있습니다. 강의에서는 Snowflake 클래스를 공통 모듈(`common`)에 두고 각 서비스가 가져다 씁니다.

## 3. 대량 테스트 데이터 넣기

페이징 성능을 제대로 확인하려면 데이터가 많아야 합니다. 테스트 코드로 게시글을 **1,200만 건** 넣습니다.

```java
@SpringBootTest
public class DataInitializer {
    @PersistenceContext
    private EntityManager entityManager;

    @Autowired
    TransactionTemplate transactionTemplate;

    Snowflake snowflake = new Snowflake();
    CountDownLatch latch = new CountDownLatch(EXECUTE_COUNT);

    static final int BULK_INSERT_SIZE = 2000;
    static final int EXECUTE_COUNT = 6000;

    @Test
    void initialize() throws InterruptedException {
        ExecutorService executorService = Executors.newFixedThreadPool(10);

        for (int i = 0; i < EXECUTE_COUNT; i++) {
            executorService.submit(() -> {
                insert();
                latch.countDown();
                System.out.println("latch.getCount() = " + latch.getCount());
            });
        }
        latch.await();
        executorService.shutdown();
    }

    void insert() {
        transactionTemplate.executeWithoutResult(status -> {
            for (int i = 0; i < BULK_INSERT_SIZE; ++i) {
                Article article = Article.create(snowflake.nextId(), "title" + i, "content" + i, 1L, 1L);
                entityManager.persist(article);
            }
        });
    }
}
```

### 코드 읽기

| 부분 | 역할 |
| --- | --- |
| `Executors.newFixedThreadPool(10)` | 스레드 10개로 동시에 insert해서 시간을 줄임 |
| `EXECUTE_COUNT = 6000`, `BULK_INSERT_SIZE = 2000` | 작업 6000번 × 한 번에 2000건 = **1,200만 건** |
| `transactionTemplate.executeWithoutResult` | 2000건을 **트랜잭션 하나**로 묶어서 커밋. 한 건마다 커밋하면 훨씬 느림 |
| `CountDownLatch` | 6000개 작업이 **모두 끝날 때까지** 테스트 메서드가 기다리게 함 |
| `snowflake.nextId()` | 게시글 ID를 애플리케이션에서 직접 생성 |

**왜 `@Transactional` 대신 `TransactionTemplate`을 쓸까**

`@Transactional`은 스프링이 만든 **프록시를 거쳐 호출될 때만** 동작합니다. 여기서는 `insert()`를 같은 클래스 안에서, 그것도 다른 스레드의 람다 안에서 호출하므로 `@Transactional`을 붙여도 트랜잭션이 걸리지 않습니다. `TransactionTemplate`은 코드로 직접 트랜잭션을 열고 닫으므로 이런 상황에서도 확실하게 동작합니다.

**왜 `CountDownLatch`가 필요할까**

`executorService.submit`은 작업을 맡기기만 하고 바로 다음 줄로 넘어갑니다. 기다리지 않으면 테스트 메서드가 먼저 끝나고, 스프링 컨텍스트가 종료되면서 insert 도중에 멈춥니다. 작업이 하나 끝날 때마다 `countDown()`으로 숫자를 줄이고, `await()`는 숫자가 0이 될 때까지 기다립니다.

### 결과

![게시글 1,200만 건](/assets/images/posts/2026-12-09-대규모%20시스템%20설계%20-%20Snowflake%20ID와%20대량%20테스트%20데이터/file-20261209131226745.png)

`article` 테이블에 1,200만 건이 들어갔습니다. 개수만 세는 `count(*)`도 0.39초가 걸립니다. 데이터가 이 정도로 많으면 쿼리 하나하나의 방식이 성능에 큰 차이를 만듭니다.

## 정리

* 샤딩 환경에서 `AUTO_INCREMENT`는 ID가 겹치고, `UUID`는 순서가 없어 인덱스에 불리함
* **Snowflake**: 타임스탬프 + 노드 ID + 시퀀스로 만든 64비트 ID. 분산 환경에서 고유하고 **시간 순 오름차순**
* 대량 데이터는 스레드 풀 + 트랜잭션 단위 bulk insert + `CountDownLatch`로 넣음

다음 글 [게시글 목록 페이징](/web/2026/12/09/대규모-시스템-설계-게시글-목록-페이징-%28인덱스,-커버링-인덱스,-무한-스크롤%29.html)에서는 1,200만 건에서 게시글 목록을 빠르게 조회하는 방법을 봅니다.
