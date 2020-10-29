## [POST] 아이디 중복 확인
<br>
<br>

![아이디중복](https://user-images.githubusercontent.com/55133871/97525647-a66af080-19ea-11eb-9cc1-e04e7ac4ff64.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /user/checkid | 회원가입 전 아이디 중복 체크 |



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
  "user_id": STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* user_id : 유저의 아이디


<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "사용 가능한 아이디입니다."
}
```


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