`문제상황` : 대표적인 예시로 Post 에 OneToMany 로 관계설정이 되어있는 CommentList를 가져올 시(Default fetchType인 Lazy 인 상태) Post의 개수만큼 CommentList 를 조회하는 쿼리문이 나가는 문제 발생

`해결방안` : Spring data jpa 의 join fetch 기능을 활용하여 Post 조회시 연관된 commentList를 동시에 가져올 수 있게 됨 / @EntityGraph 어노테이션을 추가하는 방법도 존재

post에 OneToMany로 관계가 설정된 CommentList를 가져올 시에 Post의 개수만큼 쿼리문이 나가는 문제가 발생하였었으나, Spring data jpa의 Join fetch 기능을 활용하여 Post 조회 시OneToMany로 연관된 CommentList를 한번의 쿼리로 호출할 수 있게 되었다. 
다른 해결방법으로는 엔티티 그래프 어노테이션을 추가하는 방법도 존재하며, 기본적으로 join fetch 는 inner join, @EntityGraph 는 outter join 이라는 차이점이 있다.
comment가 없는 post도 조회되어야 한다면 EntityGraph 어노테이션을 사용하는것이 옳다고 생각할 수 있지만 Join Fetch 도 left join fetch 가 가능하기 때문에 
조금더 간편하고 직관적으로 사용할 수 있다고 판단한 left join fetch 를 사용하여 해결했다.