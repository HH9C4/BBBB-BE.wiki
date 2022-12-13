`문제상황` : OneToMany 관계의 테이블을 fetch Join 을 한 상태에서 queryDsl의 Distinct 를 사용할 시 Many의 List 순서가 보장이 안되는 문제가 발생 (Order by 및 where절과 함께 사용 될 경우)

`해결방안` : 

1. queryDsl의 Distinct 대신 가져온 List를 stream().distinct() 하여 중복을 제거하면 
OneToMany List의 순서가 보장됨!

2. 무한스크롤을 위해 paging과 함께 Stream의 distinct 사용 시 중복 객체로 인식되어 하나의 객체만 남아있는 문제 발생 

3. 또한 검색 기능이 추가되면서 fetch join 대신 그냥 join을 해야 했고 어차피 OneToMany는 multi fetch join 이 불가능 하기 때문에(multipleBagFetchException) 순서 보장이 필요없는 다른 OneToMany Column 을 fetch join 하려 하였으나 순서보장이 필요없는 테이블은 존재하지 않았음 (2번 문제 해결 중 어차피 fetch join 대신 join을 사용해야 한다는 것을 알게 됨. (데이터의 수가 변하기 때문))

4. Hibernate의 `default_batch_fetch_size` 설정 을 해줌으로 써 추가적인 쿼리 하나로 (in절로 한번에 받아올 수 있기 때문에) N+1 문제를 보완함

5. 안전하게 ManyToOne 객체들만 join fetch 하기로 결정!