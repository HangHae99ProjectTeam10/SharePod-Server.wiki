## User

| 기능     | Method   | URL|  Request | Response|
|:-------------------:|:--------:|:-----------:|:----------------------------|:-----------------------|
| 로그인   | POST | /user/login | username : 이메일형식, <br> password : 비밀번호   | result : success, <br> msg : 로그인 성공 <br> userId : 유저 아이디<br> nickName : 닉네임 <br> userRegion : 지역<br> userimg : 프로필이미지URL <br> header : accessToken, refreshToken |
| 엑세스 토큰 만료 시, <br> 토큰 재발급   | POST | /user/reissue | accessToken : 엑세스 토큰, <br> refreshToken : 리프레쉬 토큰   | result : success,<br> msg : accessToken 정보가 갱신되었습니다. |




## Board

