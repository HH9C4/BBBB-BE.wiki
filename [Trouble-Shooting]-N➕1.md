`문제상황` : Post 에 OneToMany로 관계설정이 되어있는 CommentList (Default fetchType인 Lazy 인 상태)를 가져올 시 (Post.getCommentList()) Post의 개수만큼 쿼리문이 나가는 문제 발생

`해결방안` : Spring data jpa 의 fetch join 기능을 활용하여 Post 조회시 연관된 commentList를 동시에 가져올 수 있게 됨 / @EntityGraph 애너테이션을 추가하는 방법도 존재

post list 조회할 때 n+1 해결하기 위해
처음에 tag가 많을거라 판단 join fetch하였고
one to many 는 multifetch가 안되기 때문에
many to one 인 account를 join fetch하였다.
like에서 쿼리많이나가는거 해결하려고 List를 먼저 받아오는 방법을 택하였다.

[ JPA N+1 문제 해결 방법 및 실무 적용 팁 - 삽질중인 개발자](https://programmer93.tistory.com/83)