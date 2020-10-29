## ✔BASE_URL : EC2엔 서버통신 시작하면 올릴게요~.~

### ✔유저
|기능|URL| HTTP Method|
|----|---|------------|
|[아이디 중복 확인](https://github.com/21-animore/animore_Server/wiki/%5BPOST%5D-%EC%95%84%EC%9D%B4%EB%94%94-%EC%A4%91%EB%B3%B5-%ED%99%95%EC%9D%B8)|/user/checkid|POST|
|[회원가입](https://github.com/21-animore/animore_Server/wiki/%5BPOST%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|/user/signup|POST|
|[로그인](https://github.com/21-animore/animore_Server/wiki/%5BPOST%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|/user/signin|POST|
|[마이페이지 조회]()|/user/mypage/:user_idx|GET|
|[마이페이지 정보 수정]()|/user/mypage/edit|PUT|

## </br>

### ✔메인 뷰
|기능|URL| HTTP Method|
|----|---|------------|
|[랜덤 문장 출력]()|/card/getrandomsentence|GET|
|[진행중인 전체 카드 조회]()|/card/getallcards/:user_idx|GET|
|[진행중인 일반 카드 조회]()|/card/getnormalcards/:user_idx|GET|
|[진행중인 연속 카드 조회]()|/card/getcontinuouscards/:user_idx|GET|
|[카드 상세 보기]()|/card/readcardinfo/:card_idx|GET|
|[미션 포기하기]()|/card/giveup/:user_idx/:card_idx|DELETE|

## </br>

### ✔카드 추가 뷰
|기능|URL| HTTP Method|
|----|---|------------|
|[랜덤 카드 제공]()|/card/showrandomcard/:card_category_flag|GET|
|[카드 추가]()|/card/start|POST|

## </br>

### ✔지난 카드 조회 뷰
|기능|URL| HTTP Method|
|----|---|------------|
|[지난 카드 조회]()|/card/getpastcards/:user_idx|GET|