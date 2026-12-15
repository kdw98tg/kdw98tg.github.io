
게시글 당 하나만 좋아요 가능

좋아요는 행을 하나 넣고, 취소하면 빼는 식으로 설계함

좋아요 수 설계

대규모 데이터에서 count 쿼리의 성능이슈가 있음

좋아요 테이블의 게시글 별 데이터 개수를 미리 하나의 데이터로 비정규화 해둠

좋아요는 쓰기 트래픽이 비교적 크지 않고, 일관성이 중요함. 관계형 데이터베이스의 트랜잭션을 확용할 수 있음

좋아요 테이블의 데이터 생성/삭제와 좋아요 수 갱신을 하나의 트랜잭션으로 묶는 것임

Record Lock
레코드에 락을 거는거
동일한 레코드를 동시에 조회 또는 수정할 때 데이터의 무결성 보장, 경쟁 상태 방지

```
create table lock_test (
id bigint not null primary key,
content varchar(100) not null
);
insert into lock_test values(1234, 'test');
```

```
start transaction;
update lock_test
set content='test2'
where id=1234;
```

```
select * from performance_schema.data_locks;
```

위 쿼리를 이용하면 락을 조회해볼 수 있다.
레코드에 수행한 쓰기 작업에 의해,
id=1234 레코드에 Exclusive Lock(=X Lock)이 걸린 것을 확인할 수 있다.
ENGINE_TRANSACTION_ID=46988
LOCK_TYPE=RECORD, LOCK_MODE=X, LOCK_DATA=1234

새로운 터미널 2를 열고, id=1234 레코드를 조회해본다.
기존 트랜잭션 1(터미널 1)에서 쓰기 작업에 의해 Exclusive Lock이 걸려있음을 확인했었다.
트랜잭션 1이 아직 커밋 되지 않았으므로, 터미널 2에서 기존 데이터가 조회된다.

게시글은 게시글을 작성한 사용자가 쓰기 작업을 수행함
트래픽은 상대적으로 적음

좋아요 수는 게시글을 조회한 사용자들이 쓰기 작업을 수행한다.
트리팩은 상대적으로 많음

서로 다른 주체에 의해서 레코드에 락이 잡힐 수 있는 것임
게시글 쓰기와 좋아요 수 쓰기는 사용자 입장에서 독립적으로 수행되는 기능임
타임아웃을 짧게 가져가거나 요청량에 제하을 둔다면 독립적인 두 기능이 서로에 의해 실패할 수 있음 작성자와 관계 없는 좋아요 수 갱신으로 인해 작성자의 쓰기작업이 실패할 수 있음

그러면 좋아요 수는 어떤 테이블에서 관리해야 할까
좋아요와 좋아요 수 데이터의 일관성을 위해 노력중임
분산 트랜잭션 개념이 필요함. 하지만 분산 트랜잭션은 상대적으로 느리고 복잡함

좋아요 테이블과 좋아요 수 테이블을 따로 나눠서 관리함

높은 쓰기 트래픽이 들어올 수 있느 ㄴ상황에 좋아요 수는 어떻게 증가 감소 될 수 있을까?

트랜잭션을  사용하더라도 동시성 문제로 인해 데이터의 일관성은 여전히 꺠질 수 있음

우리는 앞서 Lock 의 개념을 살펴봤음. 

동시 쓰기 요청이 들어올 때 데이터 유실 또는 장애 없이 처리 가능

비관적 락
낙관적 락
비동기 순차 처리

비관적 락
데이터 접근시에 항상 충돌이 발생할 가능성이 있다고 가정함
무조건 락 걸고 트랜잭션 수행
Record Lock은 비관적 락임

```
1. transaction start;
2. insert into article_like values({article_like_id}, {article_id}, {user_id},
{created_at});
• 좋아요 데이터 삽입
3. update article_like_count set like_count = like_count + 1 where article_id =
{article_id};
• 좋아요 수 데이터 갱신
• Pessimistic Lock 점유
4. commit;
• Pessimistic Lock 해제
```

```
1. transaction start;
2. insert into article_like values({article_like_id}, {article_id}, {user_id}, {created_at});
• 좋아요 데이터 삽입
3. select * from article_like_count where article_id = {article_id} for update;
• for update 구문으로 데이터 조회
• 조회된 데이터에 대해서 Pessimistic Lock 점유(이 시점부터 다른 Lock은 점유될 수 없다.)
• 애플리케이션에서 JPA를 사용하는 경우, 객체(엔티티)로 조회할 수 있다.
4. update article_like_count set like_count = {updated_like_count} where article_id = {article_id};
• 좋아요 수 데이터 갱신
• 조회된 데이터를 기반으로 새로운 좋아요 수를 만들어준다. (조회 시점부터 Lock을 점유하고 있기 때문에 가능)
• Client(애플리케이션)에서 JPA를 사용하는 경우, 엔티티로 위 과정을 수행할 수 있다.
5. commit;
• Pessimistic Lock 해제
```


낙관적 락
데이터 접근 시에 항상 충돌이 발생할 가능성이 없다고 가정함
데이터의 변경 여부를 확인하여 충돌을 처리함
데이터가 다른 트랜잭션에 의해 수정되었는지 확인

데이터의 변경은 어떻게 확인할까? 
각 테이블은 version 컬럼으로 데이터의 변경 여부를 추적함

충돌은 각 트랜잭션에서 version을 함께 조회함
레코드를 업데이트 함
충돌을 업데이트 함

비동기 순차 처리
모든 상황을 실시간으로 처리하고 즉시 응답해줄 필요는 없다느 ㄴ관점임
비동기 처리를 위한 시스템 구축 비용이 듦
실시간으로 결과 응답이 안되기 때문에 클라이언트 측 추가 처리가 필요함
서비스 정책으로 납득이 되어야 함
데이터의 일관성 관리를 위한 비용

