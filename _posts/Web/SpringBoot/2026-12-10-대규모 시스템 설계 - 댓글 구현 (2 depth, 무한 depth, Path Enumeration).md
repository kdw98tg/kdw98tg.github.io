---
layout: post

title: "[SpringBoot] 대규모 시스템 설계 - 댓글 구현 (2 depth, 무한 depth, Path Enumeration)"

excerpt_image: /assets/images/thumbnails/spring-boot.png

categories:
  - Web

tags:
  - Database
  - MySQL
  - Index
  - Collation

toc: true
toc_sticky: true

published: true

date: 2026-12-10
last_modified_at: 2026-12-10
---

## 들어가며

[게시글 목록 페이징](/web/2026/12/09/대규모-시스템-설계-게시글-목록-페이징-%28인덱스,-커버링-인덱스,-무한-스크롤%29.html)에 이어서 **댓글**을 구현합니다. 댓글에는 대댓글이 달리므로 **계층 구조**를 DB에 어떻게 저장하고, 화면에 보일 순서대로 어떻게 정렬해서 꺼낼지가 핵심입니다.

* **2 depth**: 댓글과 대댓글까지만 허용
* **무한 depth**: 대댓글의 대댓글... 깊이 제한 없음 → **Path Enumeration**

## 1. 2 depth 댓글

### 구조

대댓글은 **부모 댓글의 ID**(`parent_comment_id`)를 가지고 있어서, 이 값으로 부모를 찾아갑니다.

```
댓글 A            (parent = A, 최상위 댓글은 자기 자신)
 ├─ 대댓글 A-1    (parent = A)
 └─ 대댓글 A-2    (parent = A)
댓글 B            (parent = B)
 └─ 대댓글 B-1    (parent = B)
```

깊이가 2로 고정되어 있으니, **부모 댓글 ID → 댓글 ID** 순으로 정렬하면 화면에 보일 순서가 그대로 나옵니다. 댓글 ID는 Snowflake라서 생성 순서대로 커지므로, 부모 댓글끼리도 작성 순, 같은 부모 아래 대댓글끼리도 작성 순이 됩니다.

### 삭제: Soft Delete

댓글을 지울 때 DB에서 바로 지우면 **그 아래 달린 대댓글이 고아**가 됩니다. 그래서 상황에 따라 삭제 방식을 나눕니다.

| 상황 | 처리 |
| --- | --- |
| 지우려는 댓글에 **자식이 있음** | **Soft Delete**: 행은 남기고 `deleted = true`로 표시. 화면에는 "삭제된 댓글입니다"로 보여 줌 |
| 지우려는 댓글에 **자식이 없음** | 바로 삭제 (Hard Delete) |
| 자식을 지웠더니, **이미 soft delete된 부모**에 남은 자식이 없음 | 더 이상 보여 줄 이유가 없으므로 **부모도 함께 삭제** |

```
댓글 A (삭제됨 표시)   ← 자식이 있어서 soft delete
 └─ 대댓글 A-1

대댓글 A-1 삭제
→ A-1 삭제, 그리고 A도 남은 자식이 없으니 같이 삭제
```

## 2. 무한 depth 댓글이 어려운 이유

2 depth에서는 "부모 ID → 자기 ID" 두 단계 정렬로 충분했습니다. 깊이가 정해져 있지 않으면 이 방법이 통하지 않습니다.

```
댓글 A                 (10:00)
 ├─ A-1                (10:05)
 │   └─ A-1-1          (10:30)   ← A-2보다 늦게 썼지만 A-1 밑에 보여야 함
 └─ A-2                (10:10)
```

화면 순서는 **트리를 위에서부터 깊이 우선으로 훑은 순서**인데, 깊이마다 생성 시간이 제각각이라 생성 시간이나 ID 하나로는 이 순서를 만들 수 없습니다. 부모를 따라 재귀로 조회하면 깊이만큼 쿼리가 늘어납니다.

## 3. Path Enumeration

**Path Enumeration**(경로 열거)은 컬럼을 하나 추가해서 **루트부터 자기까지의 경로를 문자열로 저장**하는 방식입니다.

```
댓글 A        path = 00000
 ├─ A-1       path = 00000 00000
 │   └─ A-1-1 path = 00000 00000 00000
 └─ A-2       path = 00000 00001
댓글 B        path = 00001
```
(보기 쉽게 띄어 썼지만 실제로는 붙여서 `000000000000000`처럼 저장합니다.)

* depth 하나당 **5글자**를 씁니다.
* 자식의 path는 **부모 path + 자기 5글자**입니다.
* path를 문자열 순으로 정렬하면 **깊이 우선 순서 = 화면 순서**가 그대로 나옵니다. 위 예에서 `A-1-1`(`000000000000000`)은 `A-2`(`0000000001`)보다 앞에 정렬됩니다.

### 한 칸에 몇 개까지?

한 글자에 숫자와 영문 대소문자 **62개 문자**(`0-9`, `A-Z`, `a-z`)를 쓰면, 5글자로 62⁵ ≈ **약 9억 개**의 경로를 표현할 수 있습니다. 즉 한 부모 아래 형제 댓글을 약 9억 개까지 만들 수 있습니다.

문자의 순서는 이렇게 정의합니다.

```
0 ~ 9  <  A ~ Z  <  a ~ z
```

마지막 칸부터 1씩 올리고, `z` 다음에는 `0`으로 돌아가면서 앞자리를 올립니다. 62진법 숫자라고 보면 됩니다.

```
00000 → 00001 → ... → 00009 → 0000A → ... → 0000Z → 0000a → ... → 0000z → 00010
```

## 4. Collation: 대소문자를 구분해서 정렬하기

이 순서가 DB에서도 그대로 지켜져야 인덱스로 정렬된 데이터를 관리할 수 있습니다. 여기서 **collation** 설정을 확인해야 합니다.

**Collation**은 DB가 문자열을 **정렬하고 비교하는 규칙**입니다. 테이블의 현재 설정은 이렇게 확인합니다.

```sql
select table_name, table_collation from information_schema.TABLES where table_schema = 'comment';
```

![comment 테이블의 collation](/assets/images/posts/2026-12-10-대규모%20시스템%20설계%20-%20댓글%20구현%20%282%20depth,%20무한%20depth,%20Path%20Enumeration%29/file-20261210115320971.png)

기본값은 `utf8mb4_0900_ai_ci`입니다.

| 부분 | 의미 |
| --- | --- |
| `utf8mb4` | 문자당 최대 4바이트 UTF-8 (이모지까지 저장 가능) |
| `0900` | 정렬 규칙 버전 (Unicode 9.0 기준) |
| `ai` | Accent Insensitive, 악센트 구분 안 함 (`a` = `á`) |
| `ci` | Case Insensitive, **대소문자 구분 안 함** (`a` = `A`) |

대소문자를 구분하지 않으면 `0000a`와 `0000A`를 **같은 값**으로 봅니다. 62개 문자를 쓰기로 했으니 이러면 순서가 틀어지고, 아래에서 만들 unique 인덱스에서는 **중복으로 판단되어 저장이 실패**합니다.

그래서 path 컬럼만 **`utf8mb4_bin`** 으로 설정합니다. `bin`은 문자를 **바이트 값 그대로** 비교합니다. ASCII 코드가 `0-9`(48~57) < `A-Z`(65~90) < `a-z`(97~122) 순이므로, 위에서 정한 순서와 정확히 같습니다.

```sql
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

`path varchar(25)`는 5글자 × **5 depth**까지 저장할 수 있는 크기입니다. 더 깊이 허용하려면 길이만 늘리면 됩니다.

```sql
create unique index idx_article_id_path on comment_v2(article_id asc, path asc);
```

path는 댓글마다 **고유한 경로**이므로 unique 인덱스로 만듭니다. 게시글별로 path 순서대로 정렬된 상태가 인덱스에 유지됩니다.

## 5. 새 댓글의 path 정하기

새 대댓글을 달 때는 **같은 부모 아래 자식 중 가장 큰 path**를 찾아서 1을 더하면 됩니다.

![parentPath, childrenTopPath, descendantsTopPath](/assets/images/posts/2026-12-10-대규모%20시스템%20설계%20-%20댓글%20구현%20%282%20depth,%20무한%20depth,%20Path%20Enumeration%29/file-20261210123232197.png)

| 이름 | 의미 | 예 |
| --- | --- | --- |
| `parentPath` | 댓글을 달 부모의 path | `00a0z` |
| `childrenTopPath` | 부모의 **직계 자식** 중 가장 큰 path | `00a0z00002` |
| `descendantsTopPath` | 부모의 **모든 자손** 중 가장 큰 path | `00a0z0000200000` |
| 새 path (`?`) | `childrenTopPath` + 1 | `00a0z00003` |

그런데 직계 자식만 골라내는 조건(path 길이가 정확히 부모 + 5)은 인덱스를 타기 어렵습니다. 대신 **모든 자손 중 가장 큰 path**(`descendantsTopPath`)를 찾는 건 인덱스로 쉽습니다.

```sql
select path from comment_v2
where article_id = {article_id}
  and path > {parentPath}         -- 부모 본인은 제외
  and path like '{parentPath}%'   -- 부모 path로 시작하는 모든 자손
order by path desc limit 1;       -- 그중 가장 큰 path
```

`descendantsTopPath`가 나오면 **앞에서부터 (부모 path 길이 + 5)글자만 자르면** `childrenTopPath`가 됩니다. 부모가 depth 1(5글자)이면 앞의 10글자입니다.

```
descendantsTopPath = 00a0z 00002 00000
앞 10글자          = 00a0z 00002        = childrenTopPath
새 path            = 00a0z 00003
```

가장 큰 자손은 반드시 가장 큰 자식 아래에 있으므로 이 방법이 성립합니다. 자손이 하나도 없으면 첫 자식이므로 `parentPath + "00000"`을 씁니다.

### Backward Index Scan

`order by path desc limit 1`은 인덱스를 **역순으로** 읽습니다. 이것을 **Backward Index Scan**이라고 합니다.

* B+tree의 리프 노드들은 **양방향 포인터**로 서로 연결되어 있습니다.
* 그래서 인덱스 끝(가장 큰 값)에서부터 거꾸로 읽어 올 수 있습니다.
* `path like '00a0z%'` 범위의 마지막 위치를 찾은 뒤 한 건만 읽으면 끝나므로, 자손이 아무리 많아도 빠릅니다.

## 정리

| 구분 | 2 depth | 무한 depth |
| --- | --- | --- |
| 계층 저장 | `parent_comment_id` | `path` 문자열 (depth당 5글자) |
| 정렬 | 부모 ID → 댓글 ID | path 문자열 순 = 깊이 우선 순서 |
| 한 부모 아래 자식 수 | 제한 없음 | 62⁵ ≈ 9억 개 |

* 자식이 있는 댓글은 **soft delete**, 부모가 이미 삭제 표시 상태면 마지막 자식을 지울 때 함께 삭제
* 62개 문자로 path를 만들 때는 **`utf8mb4_bin`** collation이어야 대소문자 순서가 지켜지고 unique 인덱스가 깨지지 않음
* 새 path = 자손 중 가장 큰 path를 **Backward Index Scan**으로 찾고, 앞부분을 잘라 자식 path를 구한 뒤 +1

다음 글 [좋아요 구현](/web/2026/12/10/대규모-시스템-설계-좋아요-구현-%28좋아요-수,-비관적-락,-낙관적-락%29.html)에서는 좋아요 수와 동시성 문제를 다룹니다.
