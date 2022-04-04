<div align="center">

![image](https://user-images.githubusercontent.com/84774696/161598647-00320961-c0ff-41f8-b007-e719dce5568b.png)

</div>
<br>

### 1️⃣ &nbsp; 프로젝트에서의 에러 핸들링 사용 이유
> 이번 프로젝트에 있어 에러 핸들링을 생각할 수 있는 부분을 모두 생각하여 사용하였다.
><br>그 이유로는 사용자에게 있어서 많은 오류인 Request가 존재할 것이고 
><br>내부의 정책에 의해 에러 메시지를
>클라이언트에게 전달해야하는 부분도 존재한다고 판단하여 위 프로젝트에서 에러 핸들링을 사용하였다.
> 
<br>

### 2️⃣ &nbsp; 에러 핸들링 활용 방안

> ErrorCode만을 모아놓는 코드와 그 Code들을 RuntimeException을 extend 받아 Exception과 ExceptionHandler를 통하여 
><br>기존의 단순히 오류 메시지만 다시 프론트에게 전달하는 것이 아닌, 
><br>HttpStatue나 ErrorCode의 지정한 텍스트, msg들은 한 번에 프론트에게 전달이 가능한 방식으로
활용하였다.
> 
> 활용 부분: https://github.com/HangHae99ProjectTeam10/SharePod-Server/tree/main/src/main/java/com/spring/sharepod/exception/CommonError
<br>

![error](https://user-images.githubusercontent.com/84774696/160905279-0202c3f7-956f-49b0-90ac-9f39e0582db8.png)
<br>


### 3️⃣ &nbsp; 기술에 대한 참고 문헌

> ErrorException
> 
> 
> 1. [Springboot Exception Handling(스프링부트 exception 핸들링)](https://samtao.tistory.com/42)
> 
> 2. [Spring boot 에러처리하기! (feat. @ExceptionHandler & @ControllerAdvice)](https://dev-alxndr.tistory.com/18)
> 
<br>

### 4️⃣ &nbsp; 기술의 장점

> 많은 부분 에러코드가 중복되는 현상이 많아 한 번 ErrorCode를 작성한다면 재사용성 또한 높다고 판단하여 에러 핸들링을 사용하였다.
> 
<br>

### 5️⃣ &nbsp; 추가적 방안은?

> 추가적으로는 각각의 service 로직에 맞게 각 class를 분할한 뒤에 각 ErrorCode를 작성한다면 
><br>보다 더욱 관리에 있어서 유동적으로 또한 편리하게 관리가 가능하다는 점이 추가적으로 생각해봐야할 점이다.
>
<br>