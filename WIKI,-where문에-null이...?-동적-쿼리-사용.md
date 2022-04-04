 <div align="center">

![스크린샷 2022-04-05 오전 3 09 41](https://user-images.githubusercontent.com/84774696/161605349-866cef21-068a-4719-8472-13a05a19cb36.png)

</div>
<br>

### 1️⃣ &nbsp; 프로젝트에서의 동적 쿼리 사용의 이유

> 프로젝트를 진행함에 있어 검색 기능이 존재하였고 사용자가 카테고리 및 검색어를 설정하지 않은 전체보기의 경우에 쿼리문에서 null값이 들어가는 것을 확인.
→ 이로 인한 쿼리의 동작이 이루어지지 않는 것이 문제가 되었다.
>
>위 과정에서 처음의 단계에서는 JPA의 갯수를 늘려가는 형식과 사용자가 기본 값을 설정하지 않았을 시, 기본 default값을 부여하는 형태로 코드를 진행하였으나,
>위 방법은 올바른 방법이 아니라는 판단에 동적 쿼리를 사용하고자 하였다.
>
>Springboot에서 효과적으로 동적쿼리를 사용하려는데 JPA Module 중 BooleanExpress를 사용할 수 있는 querydsl을 사용하였다.
<br>

### 2️⃣ &nbsp; 동적 쿼리 활용 방안

> 동적 쿼리를 활용하는 방법으로 querydsl을 사용하였고 기존의 default값을 JPA에서 활용하는 방법보다 사용자(프론트)에게 전달 받은 데이터가 일부 없더라도 동적 쿼리를 통해 데이터의 반환을 이루어지도록 설계하였다.
>
>이로 인하여 변수의 값이 존재하는지 안하는지에 따라  $2^n$개가 생길 수 있는 쿼리문에 대해서 단 한가지의 동적쿼리로 해결할 수 있게 되었다.
>
>이 과정에서 BooleanExpress를 활용하여 where문 안에 존재하는 조건들을 판별할 수 있게 되었다.
> 
> 
> 
> 기존 코드
> 
> ```java
> @Query(nativeQuery = true, value = "select * from board b where b.board_region=:boardRegion and b.category=:category and b.main_appear = true order by b.dailyrentalfee desc LIMIT :startCount ,16;")
> List<Board> findByAndMapAndCategoryByCost(String boardRegion, String category,Long startCount);
> @Query(nativeQuery = true, value = "select *  from board b where b.board_region=:boardRegion and b.category=:category and b.main_appear = true order by b.modified_at desc LIMIT :startCount ,16;")
> List<Board> findByAndMapAndCategoryByCreatedAt(String boardRegion, String category,Long startCount);
> //mapdata,검색(searchtitle)를 받아서 (appear) 보여주는 정보만 보여주면서 정렬한다. 기준 cost,quility,recent
> @Query(nativeQuery = true, value = "select *  from board b where b.board_region=:boardRegion and b.main_appear = true and b.title like %:searchtitle% order by b.boardquility asc LIMIT :startCount, 16;")
> List<Board> findByAndMapAndSearchByQuality(String boardRegion, @Param("searchtitle")String searchtitle,Long startCount);
> @Query(nativeQuery = true, value = "select COUNT(*) from board b where b.board_region=:boardRegion and b.main_appear = true and b.title like %:searchtitle%;")
> int findByAndMapAndSearchByQualityCount(String boardRegion, @Param("searchtitle")String searchtitle);
> @Query(nativeQuery = true, value = "select *  from board b where b.board_region=:boardRegion and b.main_appear = true and b.title like %:searchtitle% order by b.dailyrentalfee desc LIMIT :startCount, 16;")
> List<Board> findByAndMapAndSearchByCost(String boardRegion, @Param("searchtitle")String searchtitle, Long startCount);
> @Query(nativeQuery = true, value = "select *  from board b where b.board_region=:boardRegion and b.main_appear = true and b.title like %:searchtitle% order by b.modified_at desc LIMIT :startCount,16;")
> List<Board> findByAndMapAndSearchByCreatedAt(String boardRegion, @Param("searchtitle") String searchtitle, Long startCount);
> ```
> 
> 이후 코드
> 
> ```java
> private JPAQuery<BoardAllResponseDto> getBoardBySearchFormCost(SearchForm searchForm) {
>         return jpaQueryFactory
>                 .select(Projections.bean(BoardAllResponseDto.class, board.id, board.imgFiles.firstImgUrl, board.title, board.category, board.amount.dailyRentalFee, board.boardRegion, board.boardTag, board.modifiedAt))
>                 .from(board)
>                 .orderBy(board.amount.dailyRentalFee.desc())
>                 .offset(searchForm.getStartNum())
>                 .limit(16)
>                 .where(
>                         // 3.
>                         searchTitle(searchForm.getSearchTitle()),
>                         boardRegion(searchForm.getBoardRegion()),
>                         category(searchForm.getCategory()),
>                         board.mainAppear.eq(true)
>                         // ...
>                 );
>     }
> 
> private BooleanExpression boardRegion(String boardRegion) {
>         return isEmpty(boardRegion) ? null : board.boardRegion.eq(boardRegion);
>     }
> 
> private BooleanExpression category(String category) {
>         return isEmpty(category) ? null : board.category.eq(category);
>     }
> 
> private BooleanExpression searchTitle(String searchTitle) {
>         return isEmpty(searchTitle) ? null : board.title.contains(searchTitle);
>     }
> ```
> 
> 수많은 쿼리문들을 단 하나의 쿼리문으로 문제를 해결하였다.
> 
>
> 활용 부분: https://github.com/HangHae99ProjectTeam10/SharePod-Server/blob/main/src/main/java/com/spring/sharepod/v1/repository/Board/BoardRepositoryImpl.java
<br>

### 3️⃣ &nbsp; 기술에 대한 참고 문헌

> QueryDsl의 사용 이유
> 
> 
> [[JPA] Spring Data JPA와 QueryDSL 이해, 실무 경험 공유](https://ict-nroo.tistory.com/117)
> 
> QueryDsl 동적 쿼리 활용 방법
> 
> [[querydsl] 동적 쿼리 만들기](https://devkingdom.tistory.com/254)
> 
> [querydsl 동적 쿼리](https://hjhng125.github.io/querydsl/querydsl-dynamic-query/)
> 
> [](https://velog.io/@youngerjesus/%EC%9A%B0%EC%95%84%ED%95%9C-%ED%98%95%EC%A0%9C%EB%93%A4%EC%9D%98-Querydsl-%ED%99%9C%EC%9A%A9%EB%B2%95)
> 
<br>

### 4️⃣ &nbsp; 기술의 장점

> 동적 쿼리의 이용이 가능하다.
컴파일 시점에서 문법 오류 파악이 가능하다.
@Entity를 가지고 Q를 활용하여 queryDSL 전용 객체를 만들어서 활용한다.
IDE의 도움을 받을 수 있고, 컴파일 타임에 오류를 잡아주므로 쿼리로 인한 실수를 할 일이 없다는 점이장점이다.
또한 원하는 필드만을 뽑아서 DTO로 반환이 가능하다는 점이 있다.
> 
<br>

### 5️⃣ &nbsp; 추가적 방안은?

> Like가 존재하는지에 대한 판단에 있어 count를 사용하지 않고 fetchFirst() 를 사용하는 방안으로 진행한다.
>
>페이징에 있어 현재로는 Offset limit 구조로 되어있지만 이를 No Offset을 활용하여 더욱 가벼운 페이징을 처리할 수 있다는 점을 추가적으로 생각할 수 있다.
>