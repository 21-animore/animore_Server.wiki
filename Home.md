## ✔BASE_URL : EC2엔 서버통신 시작하면 올릴게요~.~

### ✔유저
|기능|URL| HTTP Method|
|----|---|------------|
|[이메일 중복 확인]()|/user/checkid|POST|
|[회원가입](https://github.com/21-animore/animore_Server/wiki/%5BPOST%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|/user/signup|POST|
|[로그인]()|/user/signin|POST|
|[비밀번호 확인]()|/user/checkpassword|POST|
|[마이페이지 조회]()|/mypage/:user_idx|GET|
|[마이페이지 정보 수정]()|/mypage/name|PUT|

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