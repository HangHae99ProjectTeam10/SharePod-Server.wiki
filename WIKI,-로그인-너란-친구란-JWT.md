<br> 

<div align="center">

![스크린샷 2022-04-05 오전 2 38 05](https://user-images.githubusercontent.com/84774696/161600371-a4fdbf52-a1c4-4099-bb66-3cfc223cfe8c.png)

</div>


### 1️⃣ &nbsp; 프로젝트에서의 JWT 토큰과 Request에서의 user 정보의 일치 확인 과정의 사용 이유

>프로젝트에 있어 회원의 권한이 필요한 경우가 많아 로그인의 기능이 필수적으로 필요하다.
><br>위 과정에서 프론트 서버와의 통신을 위해서 세션 방식을 사용할 수 없다는 것을 알게 되었고 이를 통해 토큰 방식인 JWT 토큰을 사용하였다.
>
>이 과정에서 사용자에게 받은 토큰의 정보와 Request에서의 제공해주는 user의 정보가 일치함을 판단해야한다고 생각하였다.
><br>그 이유로는 Request로 데이터를 주고 받을 시에는 탈취가 일어날 가능성이 높고 이로 인한 사용자의 피해가 존재할 수 있을 것이라 판단하였다.
><br>→ 위와 같은 문제 상황을 겪으면서 판단하기로 JWT 토큰을 통해 받은 정보와 Request를 통해 받은 정보의 일치가 되어야지만 실제 service 로직을 수행할 수 있도록 설계하였다.
<br>

### 2️⃣ &nbsp;  JWT 활용 방안


>JWT와 springboot Security와 함께 사용하여 권한이 필요한 서비스의 경우, 우선 사용자의 토큰을 보고 실 사용자가 맞는지에 대한 판단으로 활용한다.
>
>1차적으로 header의 jwt 토큰을 가지고 사용자를 판단하기에 만약 로그인이 되어 있지 않거나, 다른 사용자의 경우, Controller에 가지 않고도 반환할 수 있는 활용 방안이 존재한다. 
>
>또한 Request를 통해 받아온 사용자의 데이터와 토큰을 통해 전달한 사용자의 데이터가 일치하는지 2차적인 확인을 통하여 
><br>실제 토큰 혹은 RequestBody가 둘 중 하나만 탈취 당했을 시에도 충분히 에러 핸들링이 가능하기에 JWT 토큰을 활용하였다.
>
><br> 활용 부분: https://github.com/HangHae99ProjectTeam10/SharePod-Server/tree/main/src/main/java/com/spring/sharepod/jwt


<div align="center">

<img src = "https://user-images.githubusercontent.com/84774696/161273952-16f1151c-4a2f-44a5-960b-6c3f224b3e19.png" width="700px">


</div>

<br>

### 3️⃣ &nbsp;  기술에 대한 참고 문헌


>JWT 장단점에 대한 참고 문헌
>[JWT토큰이란, 장단점, 구현]
><br>(https://gorokke.tistory.com/181)
>
>
>JWT + Springboot tutorial
>[[무료] Spring Boot JWT Tutorial - 인프런 | 강의]
><br>(https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8-jwt)
>
>
>JWT + addFilter
>[Spring Boot JWT Tutorial (3) - JWT 코드, Security 설정 추가 - SilverNine Area]
><br>(https://silvernine.me/wp/?p=1135)
>
>
>JWT 예외처리
>[스프링시큐리티 JWT 예외처리]
><br>(https://velog.io/@dltkdgns3435/%EC%8A%A4%ED%94%84%EB%A7%81%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0-JWT-%EC%98%88%EC%99%B8%EC%B2%98%EB%A6%AC)
>
>
>JWT + RefreshToken
>[spring boot REST API Web 프로젝트 (10) - Jwt AccessToken + RefreshToken으로 보안성과 사용자 편의성 고도화하기]
><br>(https://ws-pace.tistory.com/87?category=964036)
><br>[spring security + JWT 로그인 기능 파헤치기 - 1]
><br>(https://wildeveloperetrain.tistory.com/57)
<br>

### 4️⃣ &nbsp;  기술의 장점


>별도의 인증 저장소가 필요 없으며 쿠키를 전달하지 않아도 되므로 쿠키 사용의 취약점이 사라지는 것이 장점입니다.
>
>또한 유저가 보낸 토큰으로만 판단이 가능하고 정보가 sign이 되어 있기 때문에 정보를 보낸 사람이가 바뀌진 않았는지, 
><br>정보가 조작되지는 않았는지 검증 가능하기에 사용하였다.
>REST 서비스로 제공 가능하다는 점이 장점입니다.
>
<br>

### 5️⃣ &nbsp;  기술의 단점


>self-contained: 토큰 자체에 정보를 담고 있다는 점이 단점입니다.
>
>Payload 인코딩이 단점입니다. 
>Payload 자체가 암호화 되 것이 아니라 base64로 인코딩 된 것으로 중간에 payload를 탈취하여
><br>디코딩하면 데이터를 볼 수 있으므로 중요 데이터를 payload를 넣지 않아야합니다.
<br>

### 6️⃣ &nbsp; 추가적 방안은?


>추가적으로 Redis를 활용하여 Refresh Token 같은 accessToken이 만료되었을 경우, 재발급을 해주기 위하여 자주 변동되지 않고 유저당 하나씩 가지고 있는 key의 경우
>인 메모리 DB인 Redis를 이용하여 인원당 하나의 key(username):value(refreshToken)을 이용하여 
><br> 보다  빠르게 refreshToken을 찾고 이로 인해 accessToken을 재발급 해주는 과정을 진행할 수 있게 되었다.
