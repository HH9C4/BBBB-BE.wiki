`문제상황` : 대표적인 예시로 Post 에 OneToMany 로 관계설정이 되어있는 CommentList를 가져올 시(Default fetchType인 Lazy 인 상태) Post의 개수만큼 CommentList 를 조회하는 쿼리문이 나가는 문제 발생

`해결방안` : Spring data jpa 의 join fetch 기능을 활용하여 Post 조회시 연관된 commentList를 동시에 가져올 수 있게 됨 / @EntityGraph 어노테이션을 추가하는 방법도 존재

post에 OneToMany로 관계가 설정된 CommentList를 가져올 시에 Post의 개수만큼 쿼리문이 나가는 문제가 발생하였었으나, Spring data jpa의 Join fetch 기능을 활용하여 Post 조회 시OneToMany로 연관된 CommentList를 한번의 쿼리로 호출할 수 있게 되었다. 
다른 해결방법으로는 엔티티 그래프 어노테이션을 추가하는 방법도 존재하며, 기본적으로 join fetch 는 inner join, @EntityGraph 는 outter join 이라는 차이점이 있다.
comment가 없는 post도 조회되어야 한다면 EntityGraph 어노테이션을 사용하는것이 옳다고 생각할 수 있지만 Join Fetch 도 left join fetch 가 가능하기 때문에 
조금더 간편하고 직관적으로 사용할 수 있다고 판단한 left join fetch 를 사용하여 해결했다.


### 1 querydsl (fetchjoin)

```sql
Hibernate:
select
account0_.id as id1_0_,
account0_.created_at as created_2_0_,
account0_.modified_at as modified3_0_,
account0_.account_name as account_4_0_,
account0_.age_range as age_rang5_0_,
account0_.email as email6_0_,
account0_.gender as gender7_0_,
account0_.kakao_id as kakao_id8_0_,
account0_.my_page_id as my_page11_0_,
account0_.password as password9_0_,
account0_.profile_image as profile10_0_
from
account account0_
where
account0_.email=?
Hibernate:
select
distinct post0_.id as id1_8_0_,
taglist2_.id as id1_4_1_,
post0_.created_at as created_2_8_0_,
post0_.modified_at as modified3_8_0_,
post0_.account_id as account10_8_0_,
post0_.category as category4_8_0_,
post0_.comment_count as comment_5_8_0_,
post0_.content as content6_8_0_,
post0_.gu_name as gu_name7_8_0_,
post0_.like_count as like_cou8_8_0_,
post0_.views as views9_8_0_,
taglist2_.post_id as post_id3_4_1_,
taglist2_.tag as tag2_4_1_,
taglist2_.post_id as post_id3_4_0__,
taglist2_.id as id1_4_0__
from
post post0_
left outer join
image imagelist1_
on post0_.id=imagelist1_.post_id
left outer join
hash_tag taglist2_
on post0_.id=taglist2_.post_id
where
post0_.gu_name=?
order by
post0_.created_at desc,
post0_.created_at desc
Hibernate:
select
imagelist0_.post_id as post_id3_5_0_,
imagelist0_.id as id1_5_0_,
imagelist0_.id as id1_5_1_,
imagelist0_.image_url as image_ur2_5_1_,
imagelist0_.post_id as post_id3_5_1_
from
image imagelist0_
where
imagelist0_.post_id=?
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
account0_.id as id1_0_0_,
account0_.created_at as created_2_0_0_,
account0_.modified_at as modified3_0_0_,
account0_.account_name as account_4_0_0_,
account0_.age_range as age_rang5_0_0_,
account0_.email as email6_0_0_,
account0_.gender as gender7_0_0_,
account0_.kakao_id as kakao_id8_0_0_,
account0_.my_page_id as my_page11_0_0_,
account0_.password as password9_0_0_,
account0_.profile_image as profile10_0_0_
from
account account0_
where
account0_.id=?
Hibernate:
select
imagelist0_.post_id as post_id3_5_0_,
imagelist0_.id as id1_5_0_,
imagelist0_.id as id1_5_1_,
imagelist0_.image_url as image_ur2_5_1_,
imagelist0_.post_id as post_id3_5_1_
from
image imagelist0_
where
imagelist0_.post_id=?
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
bookmark0_.id as col_0_0_
from
bookmark bookmark0_
left outer join
gu gu1_
on bookmark0_.gu_id=gu1_.id
where
gu1_.gu_name=?
and bookmark0_.account_id=? limit ?
```

### 2 querydsl  ( hibernate.default_batch_fetch_size: 1000)

```sql
Hibernate:
select
account0_.id as id1_0_,
account0_.created_at as created_2_0_,
account0_.modified_at as modified3_0_,
account0_.account_name as account_4_0_,
account0_.age_range as age_rang5_0_,
account0_.email as email6_0_,
account0_.gender as gender7_0_,
account0_.kakao_id as kakao_id8_0_,
account0_.my_page_id as my_page11_0_,
account0_.password as password9_0_,
account0_.profile_image as profile10_0_
from
account account0_
where
account0_.email=?
Hibernate:
select
distinct post0_.id as id1_8_0_,
taglist2_.id as id1_4_1_,
post0_.created_at as created_2_8_0_,
post0_.modified_at as modified3_8_0_,
post0_.account_id as account10_8_0_,
post0_.category as category4_8_0_,
post0_.comment_count as comment_5_8_0_,
post0_.content as content6_8_0_,
post0_.gu_name as gu_name7_8_0_,
post0_.like_count as like_cou8_8_0_,
post0_.views as views9_8_0_,
taglist2_.post_id as post_id3_4_1_,
taglist2_.tag as tag2_4_1_,
taglist2_.post_id as post_id3_4_0__,
taglist2_.id as id1_4_0__
from
post post0_
left outer join
image imagelist1_
on post0_.id=imagelist1_.post_id
left outer join
hash_tag taglist2_
on post0_.id=taglist2_.post_id
where
post0_.gu_name=?
order by
post0_.created_at desc,
post0_.created_at desc
Hibernate:
select
imagelist0_.post_id as post_id3_5_1_,
imagelist0_.id as id1_5_1_,
imagelist0_.id as id1_5_0_,
imagelist0_.image_url as image_ur2_5_0_,
imagelist0_.post_id as post_id3_5_0_
from
image imagelist0_
where
imagelist0_.post_id in (
?, ?
)
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
account0_.id as id1_0_0_,
account0_.created_at as created_2_0_0_,
account0_.modified_at as modified3_0_0_,
account0_.account_name as account_4_0_0_,
account0_.age_range as age_rang5_0_0_,
account0_.email as email6_0_0_,
account0_.gender as gender7_0_0_,
account0_.kakao_id as kakao_id8_0_0_,
account0_.my_page_id as my_page11_0_0_,
account0_.password as password9_0_0_,
account0_.profile_image as profile10_0_0_
from
account account0_
where
account0_.id=?
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
bookmark0_.id as col_0_0_
from
bookmark bookmark0_
left outer join
gu gu1_
on bookmark0_.gu_id=gu1_.id
where
gu1_.gu_name=?
and bookmark0_.account_id=? limit ?
```

### 3 JPA

```sql
Hibernate:
select
account0_.id as id1_0_,
account0_.created_at as created_2_0_,
account0_.modified_at as modified3_0_,
account0_.account_name as account_4_0_,
account0_.age_range as age_rang5_0_,
account0_.email as email6_0_,
account0_.gender as gender7_0_,
account0_.kakao_id as kakao_id8_0_,
account0_.my_page_id as my_page11_0_,
account0_.password as password9_0_,
account0_.profile_image as profile10_0_
from
account account0_
where
account0_.email=?
Hibernate:
select
post0_.id as id1_8_,
post0_.created_at as created_2_8_,
post0_.modified_at as modified3_8_,
post0_.account_id as account10_8_,
post0_.category as category4_8_,
post0_.comment_count as comment_5_8_,
post0_.content as content6_8_,
post0_.gu_name as gu_name7_8_,
post0_.like_count as like_cou8_8_,
post0_.views as views9_8_
from
post post0_
where
post0_.gu_name=?
order by
post0_.created_at desc
Hibernate:
select
imagelist0_.post_id as post_id3_5_0_,
imagelist0_.id as id1_5_0_,
imagelist0_.id as id1_5_1_,
imagelist0_.image_url as image_ur2_5_1_,
imagelist0_.post_id as post_id3_5_1_
from
image imagelist0_
where
imagelist0_.post_id=?
Hibernate:
select
taglist0_.post_id as post_id3_4_0_,
taglist0_.id as id1_4_0_,
taglist0_.id as id1_4_1_,
taglist0_.post_id as post_id3_4_1_,
taglist0_.tag as tag2_4_1_
from
hash_tag taglist0_
where
taglist0_.post_id=?
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
account0_.id as id1_0_0_,
account0_.created_at as created_2_0_0_,
account0_.modified_at as modified3_0_0_,
account0_.account_name as account_4_0_0_,
account0_.age_range as age_rang5_0_0_,
account0_.email as email6_0_0_,
account0_.gender as gender7_0_0_,
account0_.kakao_id as kakao_id8_0_0_,
account0_.my_page_id as my_page11_0_0_,
account0_.password as password9_0_0_,
account0_.profile_image as profile10_0_0_
from
account account0_
where
account0_.id=?
Hibernate:
select
imagelist0_.post_id as post_id3_5_0_,
imagelist0_.id as id1_5_0_,
imagelist0_.id as id1_5_1_,
imagelist0_.image_url as image_ur2_5_1_,
imagelist0_.post_id as post_id3_5_1_
from
image imagelist0_
where
imagelist0_.post_id=?
Hibernate:
select
taglist0_.post_id as post_id3_4_0_,
taglist0_.id as id1_4_0_,
taglist0_.id as id1_4_1_,
taglist0_.post_id as post_id3_4_1_,
taglist0_.tag as tag2_4_1_
from
hash_tag taglist0_
where
taglist0_.post_id=?
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
bookmark0_.id as col_0_0_
from
bookmark bookmark0_
left outer join
gu gu1_
on bookmark0_.gu_id=gu1_.id
where
gu1_.gu_name=?
and bookmark0_.account_id=? limit ?
```

### 4 JPA ( hibernate.default_batch_fetch_size: 1000)

```sql
Hibernate:
select
account0_.id as id1_0_,
account0_.created_at as created_2_0_,
account0_.modified_at as modified3_0_,
account0_.account_name as account_4_0_,
account0_.age_range as age_rang5_0_,
account0_.email as email6_0_,
account0_.gender as gender7_0_,
account0_.kakao_id as kakao_id8_0_,
account0_.my_page_id as my_page11_0_,
account0_.password as password9_0_,
account0_.profile_image as profile10_0_
from
account account0_
where
account0_.email=?
Hibernate:
select
post0_.id as id1_8_,
post0_.created_at as created_2_8_,
post0_.modified_at as modified3_8_,
post0_.account_id as account10_8_,
post0_.category as category4_8_,
post0_.comment_count as comment_5_8_,
post0_.content as content6_8_,
post0_.gu_name as gu_name7_8_,
post0_.like_count as like_cou8_8_,
post0_.views as views9_8_
from
post post0_
where
post0_.gu_name=?
order by
post0_.created_at desc
Hibernate:
select
imagelist0_.post_id as post_id3_5_1_,
imagelist0_.id as id1_5_1_,
imagelist0_.id as id1_5_0_,
imagelist0_.image_url as image_ur2_5_0_,
imagelist0_.post_id as post_id3_5_0_
from
image imagelist0_
where
imagelist0_.post_id in (
?, ?
)
Hibernate:
select
taglist0_.post_id as post_id3_4_1_,
taglist0_.id as id1_4_1_,
taglist0_.id as id1_4_0_,
taglist0_.post_id as post_id3_4_0_,
taglist0_.tag as tag2_4_0_
from
hash_tag taglist0_
where
taglist0_.post_id in (
?, ?
)
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
account0_.id as id1_0_0_,
account0_.created_at as created_2_0_0_,
account0_.modified_at as modified3_0_0_,
account0_.account_name as account_4_0_0_,
account0_.age_range as age_rang5_0_0_,
account0_.email as email6_0_0_,
account0_.gender as gender7_0_0_,
account0_.kakao_id as kakao_id8_0_0_,
account0_.my_page_id as my_page11_0_0_,
account0_.password as password9_0_0_,
account0_.profile_image as profile10_0_0_
from
account account0_
where
account0_.id=?
Hibernate:
select
like0_.id as col_0_0_
from
likes like0_
where
like0_.post_id=?
and like0_.account_id=? limit ?
Hibernate:
select
bookmark0_.id as col_0_0_
from
bookmark bookmark0_
left outer join
gu gu1_
on bookmark0_.gu_id=gu1_.id
where
gu1_.gu_name=?
and bookmark0_.account_id=? limit ?
```