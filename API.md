## User

| 기능     | Method   | URL|  Request | Response|
|:------------:|:--------:|:-----------:|:----------------------------|:-----------------------|
| 로그인 | POST | /user/login  | username : 이메일형식, password : 비밀번호 | result: success, msg: 로그인 성공 <br> userId : 유저 아이디 nickName: 닉네임(String) <br> userRegion : 지역(String) userimg : 프로필이미지URL (회원가입 시, 이미지를 넣지 않았다면 null)} <br> header: accessToken, refreshToken |




## Board

