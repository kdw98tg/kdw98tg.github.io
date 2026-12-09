
분산 데이터 베이스

초기에는 단일 디비
서비스가 확성화 되면서 db에 큰 부담이 생김
scale out 해서 늘림

데이터베이스가 분산되어 관리됨

샤딩(sharding): 데이터를 여러 데이터베이스에 분산하여 저장하는 기술
샤드(shard) : 샤딩된 각각의 데이터 단위

수직 샤딩 : 데이터를 수직으로 분할
각 샤드가 적은 수의 컬럼을 저장, 근데 컬럼들이 분산되어 있어서 데이터 조회할때 비용이 듬

수평 샤딩 : 데이터를 수평으로 분할
왼쪽 샤드에는 1~5000번 우측 샤드에는 5001~10000번 까지 저장
조인 또는 트랜잭션 관리 등의 어려움


range-based sharding
데이터 쏠림 현상 발생 가능

hash-based sharding: 특정값 해시 함수에 따라 분할
균등한 분산을 위해 사용함
범위 데이터 조회에 불리할 수 있음

directory based sharding
디렉토리 관리 비용이 있으나, 데이터 규모에 따라 유연한 관리 가능

외에도 다양한 샤딩 기법이 있음

논리적 샤드
물리 db는 2개, 논리적 분산은 4개


좌측 샤드의 데이터가 자연재해로 부숴짐
primary에 데이터를 쓰고 replica에 데이터를 복제함
동기적, 비동기적으로 처리 가능
고 가용성을 위해 동일 디비 센터에서 사용할 수 있고, 물리적으로 분리된 데이터베이스에서 관리

고가용성, 데이터 유실 방지 및 데이터 백업, 부하 분산 등등 다양한 이점을 가질 수 있음

---

게시글 api 설계

오름차순 유니트 숫자를 애플리케이션에서 직접 생성함
 AUTO_INCREMENT 또는 UUID 를 사용하지 않음
분산 시스템과 인덱스의 구조에 대한 이해가 필요하기 때문임

오름차순 유니크 숫자를 만들기 위한 알고리즘
이미 다양한 알고리즘이 공개되어 있음

snowflake
분산 시스템에서 고유한 64비트 IDfmf todtjdgksms dkfrhflwma

```
package comok.article.data;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.transaction.support.TransactionTemplate;

import comok.article.entity.Article;
import jakarta.persistence.PersistenceContext;
import kuke.board.common.snowflake.Snowflake;
import jakarta.persistence.EntityManager;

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

![](assets/images/posts/kuke%20spring%20강의-2/file-20261209131226745.png)


---

게시글이 복잡한 이유

모든 데이터를 한 번에 보여줄 수가 없음
- 메모리, 네트워크, 성능 등의 제약이 있음

페이징이 필요함

모든 데이터를 가져와서 뿌려주면 비효율적임
특정 페이지의 데이터만 바로 추출하는 방법 필요
페이징 쿼리 방식 필요함

페이지 번호, 무한 스크롤 방식

페이지 당 30개의 게시글을 보여주고, 총 94개의 게시글이 있다면
사용자는 클라이언트 화면에서 4번 페이지까지 이동할 수 있따는 사실을 인지해야 함

페이지 번호 활성화에 필요함

N개의 빈 페이지에서 M개의 게시글을 조회하려면?
SQL offest, limit을 활용하여 페이지 쿼리를 할 수 있음
offset 지점부터 limit 개의 데이터 조회

```
mysql> select * from article where board_id = 1 order by created_at desc limit 30 offset 90;
```

![](assets/images/posts/kuke%20spring%20강의-2/file-20261209150247792.png)

3.12초 걸림 개오래 걸림

```
explain select * from article where board_id = 1 order by created_at desc limit 30 offset 90;
```

인덱스
RDB에는 B+tree 알고리즘이 사용됨

```
create index idx_board_id_article_id on article(board_id asc, article_id desc);
```

왜 최신순인데 id 기준으로  정렬을 했냐

분산 데이터베이스 환경에서 index를 넣는거라서 지금 비슷하게 멀티스레드로 시간 넣었는데, 동일 시간들이 많을 수 있어서 그럼. 

created_at 을 정렬 조건으로 사용한다면 동일한 생성 시간 간에 순서가 명확하지 않음

ms 단위로 해도 똑같은 문제가 있음

article_id 는 분산 시스템에서 고유한 오름차순을 위해 고안된 알고리즘(snowflake)를 사용함.

충돌 확률이 완전히 0은 아니지만, 생성시간(created_at) 보다 충돌 가능성이 현저히 작음
오름차순이기 때문에 생성 시간에 의해 정렬된 상태를 가지고 있음

```
select * from article where board_id = 1 order by article_id desc limit 30 offset 90;
```

![](assets/images/posts/kuke%20spring%20강의-2/file-20261209155923755.png)ㅈㄴ 빨라짐

```
select * from article where board_id = 1 order by article_id desc limit 30 offset 1499970;
```

![](assets/images/posts/kuke%20spring%20강의-2/file-20261209160034482.png)

다시 오래 걸림

뒤페이지로 갈 수록 성능이 느려진 것임

테이블마다 Clustered Index를 자동 생성함 
PK를 기준으로 정렬된 Clustered Index
정확히는 규칙이 있지만, 일반적으로는 PK에 생성됨

Clustered Index는 LeafNode의 값으로 행 데이터를 가짐 

그러면 우리가 생성한 Index는 뭐지? -> Secondary Index 라고 부름. Non- clustered Index라고도 부름

SecondaryIndex의 leafNode는 다음 데이터를 가지고 있음

데이터에 접근하기 위한 폳인터

Secondary Index를 이용한 데이터 조회는 인덱스 2조회가 두번 일어남
SecondaryIndex를 바탕으로 Clustered Index를 통해 데이터를 찾음

Covering Index
인덱스만으로 쿼리의 모든 데이터를 처리할 수 있는 인덱스
데이터(Clustered Index)를 읽지 않고, 인덱스(Secondary Index) 포함된 정보만으로 쿼리 가능한 인덱스임

Covering INdex 로 추출된 30건의 article_id 에 대해서만 Clustered Index에 접근하면 됨.
30건의 article_id를 subquery의 결과로 만들고, article 테이블과 Join 해봄

```
select * from (select article_id from article where board_id = 1 order by article_id desc limit 30 offset 1499970) t left join article on t.article_id = article.article_id;
```

![](assets/images/posts/kuke%20spring%20강의-2/file-20261209162754789.png)

서브쿼리로 조회 성능 개선

여기까지 하면 대충 해결된듯함.

근데 300,000번째 페이지 조회 하는 경우

```
select * from (select article_id from article where board_id = 1 order by article_id desc limit 30 offset 8999970) t left join
article on t.article_id = article.article_id;
```

![](assets/images/posts/kuke%20spring%20강의-2/file-20261209163010983.png)

데이터를 한번 더 분리함
-> 1년 단위로 테이블 분리함
조회하고자 하는 offset이 1년 동안 작성된 게시글 수보다 크면, 해당 개수만큼 즉시 skip 함. 더 큰 단위로 skip을 수행하게 됨

300,000 페이지를 조회하는게 정상적인 페이지일까?
-> 게시글 목록 조회는 10,000번째까지 제한

시간범위 또는 텍스트 검색 기능을 제공

무한 스크롤
-> 페이지 번호 방식에는 동작 특성 상, 뒷 페이지로 갈 수록 속도가 느려짐
하지만 무한 스크롤에서는 아무리 뒷 페이지로 가더라도 균등한 조회 속도를 가짐
페이지 끝나고 보자.

페이지 방식에서는 
N번 페이지에서 M개의 게시글
게시글의 개수 

정보가 필요함

---

무한 스크롤 방식

무한 스크롤에서는 마지막으로 불러온 데이터를 기준점으로 사용함
기준점을 하나 세우고 기준점을 계속 갱신하면서 조회하는 방식

첫 페이지를 조회한 client는 마지막 조회한 데이터 기준점을 알고 있으니까
다음 페이지를 불러올 때 마지막 조회한 데이터의 기준점을 파라미터로 전달한다면
DB에서 그걸 전달받아서 조회하면 됨

1번 페이지에서는 
```
select * from article where board_id = {board_id} order by article_id desc limit 30;
```

```
select * from article where board_id = {board_id} and article_id < {last_article_id} order by article_id desc limit 30;
```

기준점을 인덱스에서 로그 시간에 즉식 찾을 수 있으므로, 아무리 뒷 페이지를 가더라도 균등한 조회 속도가 보장되는 것임


DB Auto Increment
-> 분산 데이터베이스 환경일떄는 PK가 중복될 수 있기 때문에, 식별자의 유일성이 보장되지 않음

여러 샤드에서 동일한 PK를 가지는 경우

클라측에 노출되면 보안문제가 생길 수 있음
방금 가입했더니 내 아이디가 1000이다? 그러면 1000명이라는 사실 유추

보안적인 문제를 크게 고려하지 않거나
단일 DB를 사용하고 , 앱에서 PK를 직접 구분하는 상황

보안적인 문제만 염려된다면

PK는 데이터베이스 내에서의 식별자로만 사용하고
애플리케이션에서의 식별자를 위해 별도 유니크 인덱스를 사용할 수도 있음

UUID 또는 난수를 해서 넣는 방식
하지만 랜덤 데이터라 성능 저하 발생가능

Clustered Index는 정렬된 상태를 유지함
데이터 삽입 필요한 인덱스 페이지가 가득 찼다면, B+ tree 재구성 및 페이지 분할로 디스크 IO 증가
PK를 이용한 범위 조회가 필요하다면 디스크에서 랜덤 IO가 발생하기 때문에 순차 IO보다 성능 저하됨

유니크 정렬 숫자를 사용함

snowflake 나 tsid 등의 알고리즘을 사용함

db auto increment
유니크 문자열 또는 숫자
유니크 정렬 문자열
유니크 정렬 숫자 등등

이런게 있는데 이 시스템에서는 snowflake를 사용함. 각 특성을 이해하고 적절히 선택해서 사용할 것

---

clustered index, secondray index, coverind index 이해

일단 기본적으로 pk를 만들게 되면 pk를 기준으로 clustered index가 생성됨
만약 다음 컬럼을 가진 테이블이 있다고 생각해보자
![](assets/images/posts/kuke%20spring%20강의-2/file-20261209232934433.png)
article_id, title, content, board_id, writer_id, created_at, modified_at

이렇게 있음.

이런 쿼리를 날린다고 생각해보자

```sql
select * from article where article_id = 4;
```

이러면 pk 라서 이미 clustered index 인 article_id 는 순서대로 정리된 index 가 있기 때문에, 빠르게 찾을 수 있음. 

근데 이런 경우가 있다고 생각해보자

```sql
select * from article where board_id = 1;
```

이런경우가 생기면, 지금은 조회 기준이 board_id 이기 떄문에, 인덱스화 되어있지 않아서 시간이 엄청 오래 걸린다.

그래서 고민해낸게 새로운 index 매핑을 만들자 라는거임

그걸 secondary index 라고 함

지금 조회가 필요한게 어떤 board 에 있는 article_id 인지가 궁금한거니까
그거 두개를 매핑하는 인덱스 테이블을 만드는거임

```sql
create index idx_board_article on article(board_id asc, article_id desc);
```

이렇게 만들면 board_id 기준으로 먼저 오름차순 정렬하고 같은 board_id 들 안에서 article_id 를 내림차순 정렬함.

![](assets/images/posts/kuke%20spring%20강의-2/file-20261209233312528.png)

이렇게 하면, board_id 를 기준으로 조회했을때, 거기에 해당하는 article_id 를 빠르게 찾을 수 잇음

그다음에 article_id 를 가지고 다른 데이터들을 조회하면 됨. 

그러면 article_id 가 이미 clustered index 이기 때문에 다른 데이터도 빠르게 찾을 수 있음

```sql
select * from (select article_id from article where board_id=1) t left join article on t.article_id = article.article_id;
```

이런식으로 하면 됨.

여기서 이제 covering index가 뭐냐?

이제 만들어둔 secondray index를 어떻게 사용하느냐에 따라서 covering index가 되는지가 결정됨

```sql
select * from article where board_id = 1;
```

이렇게하면 secondary index가 article_id 를 찾음
clustred index 기준으로 실제 데이터 조회함

이러면 covering index가 아님

근데 만약
```sql
select article_id from article where board_id = 1;
```

이렇게 되면, secondary index 기준으로 찾아서 바로 반환하면 됨. 이러면 covering index라고 부르는거임

