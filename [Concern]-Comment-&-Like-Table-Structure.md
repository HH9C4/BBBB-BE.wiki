## ✨ ERD Table Structure
ERD를 설계할 때 댓글-대댓글, 게시글좋아요-댓글좋아요 테이블을 어떻게 관리할 것인가에 대해 논의하였다.

댓글의 경우 level과 parentId라는 column을 두어 하나의 테이블로 데이터를 관리하는 것이 좋은지, Post-Comment / Comment-ReComment 로 두 개의 테이블로 나누는 게 좋은지 고민하였다.

좋아요의 경우 level을 두어 level=0일때는 post의 좋아요, 1일때는 comment의 좋아요라고 구분한 뒤 postId, commentId를 저장할 것인지 아니면 테이블을 두개로 나눌 것인지 고민하였다.
  
## ✨ Comment & Like Table Structure
Comment : 댓글과 대댓글 테이블을 분리하여 관리하기로 하였다.

Like : 계층(level)을 두어 관리하기로 하였다.