<div align="center">


![88- 29](https://user-images.githubusercontent.com/84774696/162604689-6c0d21d8-0074-4a96-8b7f-0a227d55271d.png)
![image](https://user-images.githubusercontent.com/84774696/161602168-efd0b507-9116-4640-916d-c57efc2efc3a.png)

</div>

<br>


### 1️⃣ &nbsp; 프로젝트에서의 반환되는 형태를 Entity class에서 DTO의 형태로 바꾼 이유

> 하나의 서비스에 대해서 각 Entity별 모든 정보가 필요한 것이 아닌 ResponseDTO로 사용자(프론트)가 필요한 정보만을 DB에서 추출하는 방식이 
><br>훨씬 더 효율적일 것이라고 판단하였다.
>
>이를 통해 JPA형태로 EntityClass를 전체 추출하여 각 ResponseDTO의 형태에 맞게 builder 패턴을 활용할 필요도 없고 
><br>List형태의 경우, for문을 한 번 더 실행할 필요도 없어져 
>훨씬 데이터의 반환 속도에서 좋은 성능을 개선하였다.
> 
<br>

### 2️⃣ &nbsp; DTO 반환 활용방안

> 기존의 Entity 객체를 모두 호출하는 방식에서
>QueryDsl와 각 테이블간의 연관관계를 판단하여 
><br>Join을 활용하여 각 테이블에서 필요한 데이터만을 추출하였다.
>
>기존 코드의 경우
> 
> 
> ```java
> public BoardResponseDto.BoardAllList getBoardService(List<BoardResponseDto.BoardAll> boardList, int resultCount, Optional<Long> userId) {
>         // 게시글을 반환해서 저장할 리스트
>         List<BoardResponseDto.BoardAll> boardResponseDtos = new ArrayList<>();
> 
>         // 게시글 해쳐서 for문을 통해 하나씩 넣어주기
>         for (Board board : boardList) {
>             Long boardId = board.getId();
>             //로그인을 했을 경우에는 좋아요 보이도록
>             Boolean isLiked = boardValidator.DefaultLiked(userId, boardId);
>             // BoardResponseDto 생성
>             BoardResponseDto.BoardAll boardResponseDto = BoardResponseDto.BoardAll.builder()
>                     .boardId(board.getId())
>                     .category(board.getCategory())
>                     .title(board.getTitle())
>                     .firstImgUrl(board.getImgFiles().getFirstImgUrl())
>                     .dailyRentalFee(board.getAmount().getDailyRentalFee())
>                     .boardRegion(board.getBoardRegion())
>                     .boardTag(board.getBoardTag())
>                     .isLiked(isLiked)
>                     .category(board.getCategory())
>                     .modifiedAt(board.getModifiedAt())
>                     .build();
>             // 반환할 리스트에 저장하기
>             boardResponseDtos.add(boardResponseDto);
>         }
>         return BoardResponseDto.BoardAllList.builder()
>                 .result("success")
>                 .msg("게시글 반환 성공")
>                 .resultCount(resultCount)
>                 .listData(boardResponseDtos)
>                 .build();
>     }
> ```
> 
> 향상된 코드의 경우
> 
> ```java
> //Service
> List<VideoAllResponseDto> videoAllResponseDtoList = boardRepository.videoAll(startNum);
> 
> ///////////////////////////////////////////////////////////////////////
> 
> //RepositoryImpl
> private JPAQuery<VideoAllResponseDto> getVideoAll(int startNum){
>         return jpaQueryFactory.select(Projections.constructor(VideoAllResponseDto.class,
>                 board.id,
>                 board.boardRegion,
>                 board.title,
>                 imgFiles.videoUrl,
>                 user.userImg,
>                 user.nickName
>                 ))
>                 .from(board)
>                 .innerJoin(imgFiles)
>                 .on(board.id.eq(imgFiles.board.id))
>                 .innerJoin(user)
>                 .on(board.user.id.eq(user.id))
>                 .orderBy(Expressions.numberTemplate(Double.class,"function('rand')").asc())
>                 .offset(startNum)
>                 .limit(3);
>     }
> ```
> 
>
> 활용 부분: https://github.com/HangHae99ProjectTeam10/SharePod-Server/tree/main/src/main/java/com/spring/sharepod/v1/repository

<br>

### 3️⃣ &nbsp; 기술에 대한 참고 문헌

> QueryDsl 활용 원리
> [Querydsl 활용 원리](https://velog.io/@youngerjesus/%EC%9A%B0%EC%95%84%ED%95%9C-%ED%98%95%EC%A0%9C%EB%93%A4%EC%9D%98-Querydsl-%ED%99%9C%EC%9A%A9%EB%B2%95)
> 
> QueryDsl 활용 방법
> [[Querydsl] 튜플이나 DTO로 결과 반환하기](https://doing7.tistory.com/129)
> 
<br>

### 4️⃣ &nbsp; 기술의 장점

> Entity를 받아와서 For문을 다시 한 번 사용하는 형태에서 직접적으로 DTO에 맞는 형태로 반환이 가능하다. 
><br>→ 이에 따라 데이터를 반환하는 속도가 놀라울 정도로 개선되었다.
<br> 

### 5️⃣ &nbsp; 기술의 단점

> DTO에 해당하는 각 변수의 이름이 entity의 이름과 동일해야 인식할 수 있으며, 
>그렇지 않을 경우 alias를 활용하여 각 DTO의 변수에 맞게 넣어줘야 사용이 가능하다.
<br> 

### 6️⃣&nbsp; 추가적 방안은?

> 추가적인 방안으로는 각 DTO에 해당하는 변수들 중 subquery를 활용한다면 더욱 좋은 성능을 내보일 수도 있는 가능성에 대해 판단 후, 적용해보는 점이 추가적으로 생각해볼 점이다.
<br>