distinct 사용시 tag 순서가 보장이 되지 않았음
따라서 stream().distict() 사용 시 같은 객체는 중복을 제거하기 때문에 Entity를 가져왔을 때 같은 객체가 보장되나보다.(Post를 기준으로)

근데 페이징 처리시
hash_tag 로 조인하여 조회 시 stream().distinct() 사용 하면 결과가 하나로 나옴 (모두 같은 객체로 인식한 모양)
따라서 distinct()를 사용하려 했는데 그렇게되면 결국 또 순서문제에 맞딱드림

1. distinct
2. where절을 post.hash
3. post.taglist -> 엔티티 가져온다(영속화) -> 이렇게 가져오면 result.stream().distict() 했을 때 중복된 post를 다른 객체로 인식
4. hashtag - > 포스트만 가져온다 -> 이렇게 가져오면 post (다 같은 객체로 가져온다)

p1 t1
p1 t2
p1 t3
p1 t4  -> 같은 객체로 인식 -> p1, p2
p2 t1
p2 t2
p2 t3

p1
p2
p3     -> 얘를 싹다지워버림 (페이져블했을 때)
p4
p5

fetch join + distinct -> 태그순서가 뒤바뀜
join + stream.distict -> + 페이져블 = 모두 중복제거되어서 하나밖에 안나옴

join + distinct -> 문제 없음 (그러나한번더 가져와야함)

betch size 설정 시 for문돌 때 어떻게 알고 다가져와?

1. fetch join 하고 .distict()하니깐 tag의 순서가 보장이 안됨
2. fetch join 하고 stream().distinct() 하니깐 해결됨
3. 검색 시 fetch join 하게되면 검색을 할수 가 없었음 그래서 join 하고 stream.distinct했음
4. pageable 도입 -> 3번과 결합되면 모두 중복객체로 인식되어 하나의 게시글만 검색이 됨
4-1. fetch join 과 join 모두 사용 시 (둘다 left) 태그가 중복되어 나오는 문제 발생 (둘다사용하는건 아무래도 X)
5. join 후 검색하고 .distinct사용 어차피 one to many 는 multi fetch join이 불가능 하니 다른 one to many coulmn을 fetch join 함
-> 이미지의 순서가 보장이 안됨
6. 그냥 many to one만 fetch join 하기로 결정 (어차피 betch size로 n+1문제는 어느정도 해결이 가능하기 때문에 쿼리한번 더 날리는 것으로 결정)

! 왜 1번에서 순서 보장이 안되는가??
! distinct와 stream.distinct의 차이
! pageable 시 왜 동일객체가 되나?
! betch size 설정 시 어떻게 알아서 in으로 가져오나? (원래는 for문 돌때 하나씩 가져왔잖아.. 쓰기지연 저장소에서 기다리는거니?)