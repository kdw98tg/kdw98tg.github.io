
2뎁스 댓글을 구현해봄

2뎁스는 부모 댓글의 아이디를 가지고 부모를 찾아감

그리고 softdelete 방식을 사용하여 만약 1부모를 가진 자식이 삭제가 되면 자식 댓글에 삭제되었음 을 표시함

그리고 만약에 삭제된 노드의 부모가 삭제가 되면, 그때는 아예 보여줄 필요가 없으므로 부모노드와 자식노드를 다같이 삭제해버림

---



무한 뎁스를 구현해봄

무한뎁스는 2뎁스와 다르게, 뎁스마다의 생성시간이 달라서 구현하기 까다로울 수 있음
그래서 방법이 path enumeration 이라는 방법을 사용함

path enumeration 은 컬럼을 하나 더 만들어서 데이터베이스에 경로 정보 문자열을 저장하는 방식임

문자열 순서는 = 0~9 < A-Z < a-z 이런순서로 저장됨

그래서 문자열에 대해 순서를 정의하고 인덱스를 사용하여 정렬된 데이터를 관리해야 함

데이터베이스에서 이러한 문자열 순서를 나타내기 위해, 고려해야 할 부분을 살펴본다.

총 9억개의 경로를 나타낼 수 있다고 하


데이터베이스에는 collation 이라는 설정이 있음

문자열을 정렬하고 비교하는 방법을 정의하는 설정
comment 테이블의 디폴트 collation 설정은 utf8mb4_0900_ai_ci 임

```
select table_name, table_collation FROM information_schema.TABLES where table_schema = 'comment';
```

![](assets/images/posts/kuke%20spring%20강의-3/file-20261210115320971.png)

utf8mb4는 각 문자 최대 4바이트 utf8 지원
0900 정렬방식 버전
ai 악센트 비구분
ci 대소문자 비구분

하지만 우리는 62개의 문자(0-9, A-Z, a-z)를 사용하기로 했으므로, 
utf8mb4_0900_ai_ci 설정에서는 대소문자의 순서를 비교할 수 없음.

그래서 우리는 utf8mb4_bin 설정 사용해서 대소문자의 순서를 구분해봄

```
create table comment_v2 (
comment_id bigint not null primary key,
content varchar(3000) not null,
article_id bigint not null,
writer_id bigint not null,
path varchar(25) character set utf8mb4 collate utf8mb4_bin not null,
deleted bool not null,
created_at datetime not null
);
```

```
create unique index idx_article_id_path on comment_v2(
article_id asc, path asc
);
```

path 는 독립적인 경로를 가지므로 unique index로 생성함

![](assets/images/posts/kuke%20spring%20강의-3/file-20261210123232197.png)

parentPath는 하나 정해두고
childrenTopPath 는 그 아래에서 하나씩 증가함
만약에 descendantsTopPath 가 나왔을때
childrenTopPath를 찾으려면? 그냥 앞에 문자 10개만 짜르면 됨

```
select path from comment_v2
where article_id = {article_id}
and path > {parentPath} // parent 본인은 미포함 검색 조건
and path like {parentPath}% // parentPath를 prefix로 하는 모든 자손 검색 조건
order by path desc limit 1; // 조회 결과에서 가장 큰 path
```

backward index scan
인덱스를 역순으로 스캔하는 것
인덱스 트리 leaf node 간에 연결된 양방향 포인터를 활용함

