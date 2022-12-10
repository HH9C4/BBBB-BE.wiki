## ✨ Images
게시글 작성시 user가 다중의 사진을 업로드할 수 있도록 기능을 구현하였다. 
user는 마이페이지에서 자신의 프로필 사진을 수정할 수 있다. 

미니프로젝트, 클론프로젝트 진행 당시에 이미지를 바이너리파일로 받아 S3에 업로드하고 url을 DB에 저장하는 로직을 백엔드에서 진행하였는데 이 방법과 프론트에서 S3에 업로드 한 후 url만 넘겨받아 db에 저장하는 로직 중 어떤 것이 더 효율적이며 이보다 나은 방법이 있는지 고민하였다.

## ✨ S3 Image Upload Control
▶ frontend에서 S3에 직접 업로드 하는 것이 유리하다라고 설명하는 글

[Velog 파일 업로드/ 파일 읽어오기는 어떤 방식으로 할 것인가.](https://velog.io/@moongq/File-upload-with-signedURL-AWS-S3)

[Youtube Upload Images Directly to S3 from Front End](https://www.youtube.com/watch?v=yGYeYJpRWPM&ab_channel=SamMeech-Ward)

