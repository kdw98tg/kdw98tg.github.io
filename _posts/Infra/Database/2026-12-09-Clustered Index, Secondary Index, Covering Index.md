---
layout: post

title: "[Database] Clustered Index, Secondary Index, Covering Index 이해하기"

categories:
  - Infra

tags:
  - Database
  - MySQL
  - Index

toc: true
toc_sticky: true

published: true

date: 2026-12-09
last_modified_at: 2026-12-09
---

## 들어가며

[게시글 목록 페이징](/web/2026/12/09/대규모-시스템-설계-게시글-목록-페이징-%28인덱스,-커버링-인덱스,-무한-스크롤%29.html) 글에서 인덱스로 조회 속도를 개선해 봤습니다. 이번 글에서는 그때 나온 세 가지 인덱스를 따로 떼어서 정리합니다.

* **Clustered Index** : PK 기준으로 실제 데이터를 정렬해 둔 인덱스
* **Secondary Index** : PK가 아닌 컬럼으로 찾기 위해 따로 만드는 인덱스
* **Covering Index** : 인덱스만 보고 쿼리가 끝나는 경우

설명은 MySQL(InnoDB) 기준이고, 예제로 아래 게시글 테이블을 사용합니다.

| 컬럼 | 설명 |
| --- | --- |
| `article_id` | 게시글 ID (PK) |
| `title` | 제목 |
| `content` | 내용 |
| `board_id` | 게시판 ID |
| `writer_id` | 작성자 ID |
| `created_at` | 작성 시각 |
| `modified_at` | 수정 시각 |

## 1. Clustered Index

PK를 만들면 **PK를 기준으로 Clustered Index가 자동으로 생성**됩니다. InnoDB는 테이블 데이터 자체를 PK 순서로 정렬된 B+tree에 저장합니다. 즉 **Clustered Index = 테이블 데이터**입니다.

```
Clustered Index (article_id 순서)
article_id | title | content | board_id | writer_id | created_at | ...
    1      |  ...  |   ...   |    1     |    ...    |    ...     |
    2      |  ...  |   ...   |    2     |    ...    |    ...     |
    3      |  ...  |   ...   |    1     |    ...    |    ...     |
    4      |  ...  |   ...   |    1     |    ...    |    ...     |
```

그래서 PK로 찾는 쿼리는 빠릅니다.

```sql
select * from article where article_id = 4;
```

`article_id`가 이미 정렬되어 있으므로 B+tree를 따라 내려가서 바로 찾고, 찾은 곳에 행 전체가 있으니 그대로 반환합니다.

## 2. Secondary Index

### PK가 아닌 컬럼으로 찾으면

이번에는 게시판 1번의 게시글을 찾습니다.

```sql
select * from article where board_id = 1;
```

데이터는 `article_id` 순서로만 정렬되어 있고, `board_id` 기준으로는 정리된 것이 없습니다. 그래서 **테이블 전체를 처음부터 끝까지 읽으면서**(full scan) `board_id`가 1인 행을 골라야 합니다. 데이터가 많으면 시간이 엄청 오래 걸립니다.

### board_id 기준 인덱스 만들기

그래서 `board_id` 기준으로 정렬된 **별도의 인덱스**를 만듭니다. 이것이 **Secondary Index**(보조 인덱스)입니다. 지금 알고 싶은 것은 "어떤 게시판에 있는 게시글의 `article_id`"이므로, 이 두 값을 짝지어 둡니다.

```sql
create index idx_board_id_article_id on article(board_id asc, article_id desc);
```

이렇게 만들면 `board_id` 오름차순으로 먼저 정렬하고, **같은 `board_id` 안에서는 `article_id` 내림차순**으로 정렬합니다.

```
Secondary Index (board_id asc, article_id desc)
board_id | article_id
    1    |     4
    1    |     3
    1    |     1
    2    |     2
```

> Secondary Index에는 실제 데이터가 아니라 **인덱스 컬럼과 PK 값만** 들어 있습니다. InnoDB는 Secondary Index에 PK를 자동으로 붙여 두기 때문에, 인덱스에 `article_id`를 적지 않아도 PK로 원래 행을 찾아갈 수 있습니다. 여기서 `article_id desc`를 명시한 것은 **최신 글 순서로 정렬**해 두기 위해서입니다.

### 조회 과정

이제 `board_id = 1`로 조회하면 두 단계로 찾습니다.

1. **Secondary Index**에서 `board_id = 1`인 항목을 찾아 `article_id` 목록(4, 3, 1)을 얻습니다.
2. 얻은 `article_id`로 **Clustered Index**에서 실제 행을 찾습니다. `article_id`는 PK라서 이것도 빠릅니다.

이 두 단계를 SQL로 풀어 쓰면 이런 모습입니다.

```sql
select *
from (
  select article_id from article where board_id = 1
) t
left join article on t.article_id = article.article_id;
```

> `select * from article where board_id = 1;`만 써도 DB가 알아서 위 두 단계로 실행합니다. 굳이 서브쿼리로 나눠 쓰는 것은 **페이징처럼 `limit`/`offset`이 붙을 때** 효과가 있습니다. 서브쿼리 안에서 필요한 `article_id`만 먼저 골라내면, 건너뛸 행까지 Clustered Index를 읽지 않아도 되기 때문입니다. 자세한 예는 [게시글 목록 페이징](/web/2026/12/09/대규모-시스템-설계-게시글-목록-페이징-%28인덱스,-커버링-인덱스,-무한-스크롤%29.html) 글에 있습니다.

## 3. Covering Index

**Covering Index**는 새로 만드는 인덱스의 종류가 아니라, 만들어 둔 인덱스를 **어떻게 쓰느냐**에 따라 붙는 이름입니다. 쿼리에 필요한 컬럼이 **모두 인덱스 안에 있어서**, 인덱스만 읽고 결과를 돌려줄 수 있으면 Covering Index라고 부릅니다.

### Covering Index가 아닌 경우

```sql
select * from article where board_id = 1;
```

1. Secondary Index에서 `article_id`를 찾습니다.
2. `title`, `content` 등은 인덱스에 없으므로 **Clustered Index로 가서** 실제 데이터를 읽습니다.

인덱스만으로 끝나지 않으므로 Covering Index가 아닙니다.

### Covering Index인 경우

```sql
select article_id from article where board_id = 1;
```

필요한 컬럼이 `board_id`와 `article_id`뿐인데, 둘 다 Secondary Index에 들어 있습니다. 그래서 **Secondary Index에서 찾은 값을 바로 반환**하고 끝납니다. Clustered Index까지 가지 않으므로 더 빠릅니다. 이것을 Covering Index라고 부릅니다.

> MySQL에서 `explain`으로 실행 계획을 보면, Covering Index로 처리된 쿼리는 `Extra` 항목에 **`Using index`**라고 표시됩니다.

## 정리

| 인덱스 | 무엇을 담고 있나 | 특징 |
| --- | --- | --- |
| Clustered Index | PK 순서로 정렬된 **행 전체** | PK를 만들면 자동 생성. 테이블당 하나 |
| Secondary Index | **인덱스 컬럼 + PK** | PK가 아닌 컬럼으로 찾을 때 사용. 찾은 PK로 Clustered Index를 다시 조회 |
| Covering Index | (인덱스 종류가 아님) | 필요한 컬럼이 모두 인덱스에 있어서 **Clustered Index를 읽지 않고** 끝나는 경우 |

* PK로 찾으면 Clustered Index에서 바로 찾습니다.
* PK가 아닌 컬럼으로 찾으면 Secondary Index에서 PK를 찾고, 그 PK로 Clustered Index를 한 번 더 조회합니다.
* `select`에 인덱스에 있는 컬럼만 쓰면 Covering Index가 되어 두 번째 조회를 생략할 수 있습니다.
