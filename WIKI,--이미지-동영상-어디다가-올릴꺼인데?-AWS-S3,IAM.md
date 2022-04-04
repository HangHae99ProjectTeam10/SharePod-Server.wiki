 

<div align="center">

![awss3wiki](https://user-images.githubusercontent.com/84774696/161593949-6caad666-f544-4388-a69a-3f7816bb73fa.png)



</div>
<br>


### 1️⃣ &nbsp;  프로젝트에서의 S3 파일 업로드의 사용 이유

> 프로젝트에 있어 이미지와 동영상을 저장해야하는 기능이 존재하였다. 
><br>위 과정에 있어 springboot의 내부 저장소에 저장을 하는 방법과 서버(ubuntu)의 내부 공간에 저장을 하는 방식도 
><br>존재하나 수많은 데이터들이 내부 저장소에 저장되는 형태가 올바르지 않다고 판단하였고
><br>AWS의 S3를 통해 파일 데이터들을 보다 효율적이고 안정성 있게 관리하기 위해 사용하였다.
> 
<br>

### 2️⃣ &nbsp; Springboot + AWS S3 활용 방안

> Springboot 내부(application.properties)에 환경 변수를 설정하여 
><br>AWS IAM 사용자에 대한 권한을 세팅한 후, 
>S3 버킷 자체에도 IAM S3FullAccess 권한을 가진 사용자에 대하여 PUT,DELETE를 실행할 수 있도록 
>설정하였다.
>
>AWS의 S3 버킷의 권한을 퍼블릭으로 설정하였으며 버킷정책과 객체 소유권을 객체 라이터로 설정하므로써
>프론트에게 S3 버킷에서 제공하는 객체 URL에 접근할 수 있도록 활용하였다.
>
>위 과정을 거치면서 파일 데이터에 대해서는 S3 저장소에서 관리할 수 있고 또한 반환되는 URL은 String 형식으로 DB에 저장할 수 있게 되었다.
>
>S3에 업로드할 때, 주의 사항으로는 파일의 명칭이 같다면 중복될 수 있다는 문제점을 파악한 후, UUID를 활용하여 파일의 이름을 암호화 및 분류할 수 있게 되었다.
> 
> 활용 부분: https://github.com/HangHae99ProjectTeam10/SharePod-Server/blob/main/src/main/java/com/spring/sharepod/v1/service/AwsS3Service.java
<br>

### 3️⃣ &nbsp; 기술에 대한 참고 문헌

> springboot + s3 이미지 업로드
> 
> 
> [[Spring] Spring Boot AWS S3 사진 업로드 하는 법](https://devlog-wjdrbs96.tistory.com/323)
> 
> s3 이미지 업로드, 삭제 및 IAM 권한 설정
> 
> [[SpringBoot] SpringBoot를 이용한 AWS S3에 여러 파일 업로드 및 삭제 구현하기](https://earth-95.tistory.com/117)
> 
<br>

### 4️⃣ &nbsp; 기술의 장점

> 권한을 설정할 수 있기에 다른 사용자로 하여금 무단으로 엑세스하지 못하도록 설정이 가능하다.
><br>HTTP 프로토콜을 지원하여 springboot 서버와 통신이 가능하다.
><br>데이터의 백업 주기가 설정되어 혹여나 사용자의 데이터가 손실될 가능성이 줄어든다.
><br>업로드 한 객체에 대해서 다시 다운로드도 가능하며 웹 자체에서 파일을 직접적으로 볼 수 있다.
> 
<br>

### 5️⃣ &nbsp; 추가적 방안은?

> 추가적인 방향으로는 파일의 형태, 사용자, 기간에 대해서 일정한 패턴을 내부에서 논의한 후, 
><br>그에 해당하는 분류기준으로 디렉토리를 생성하고 파일들을 관리한다면 다량의 파일 데이터에 대해서 관리 감독이 편리해질 수 있다.
>