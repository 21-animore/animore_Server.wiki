## [POST] 회원가입

<br>
<br>

![회원가입](https://user-images.githubusercontent.com/55133871/97523964-dc0dda80-19e6-11eb-8d65-80cae21fda2a.png)


<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /user/signup | 회원가입 |



<br>
<br>



### Request Header

```
{
 "Content-Type": "application/json"
}
```


<br>
<br>




### Request Body

```javascript
{
  "user_id": STRING,
  "user_password": STRING,
  "user_name": STRING,
  "user_eco_flag": INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* user_id : 유저의 아이디
* user_password : 유저의 비밀번호
* user_name : 유저의 닉네임
* user_eco_flag : 유저의 에코 지식 지수(일단 받아놓는 정보)


<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공",
    "data": 1
}
```
- data : user_idx

**ㅤ**

<br>

<b> < Fail >

1. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

2. 이메일 중복
```javascript
{
    "status": 600,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
}
```

3. DB 오류

```javascript
{
  "status": 600,
  "success": false,
  "message": "DB 오류"
}
```

4. 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```