<div align="center">

![image](https://user-images.githubusercontent.com/84774696/161619565-7efcc13f-cabd-46ba-9494-b0a8211d866d.png)

</div>

<br>

### 1️⃣ &nbsp; 프로젝트에서의 많은 데이터를 처리하기 위한 Cron과 NoOffset을 사용한 이유

> 메시지를 영구적으로 DB에 보관하게 될 경우 메시지의 특정상 매우 많은 INSERT가 발생되고, DB의 한계점에 도달할 확률이 높다. 
> <br> 그래서 지속적으로 생기는 메시지의 데이터들을 해결할 방안이 필요하다.
> <br> <br> 또한 대량의 데이터를 무한 스크롤로 처리함에 있어 Offset Limit 구조를 사용하게 된다면 
> <br> 구현 자체는 쉬울 수 있으나 페이징 쿼리가 뒤로 갈수록 느려진다.
>
>그 이유로는 앞에서 읽었던 행을 다시 읽어야하기 때문이다.
>
>예를 들어 offset 10000, limit 20이라는 갖어하에 최종적으로 10020개의 행을 읽어야하고 그 중 10000개의 데이터는 사용하지 않는다.
> 
> 
> 즉 뒤로 갈수록 사용하지 않지만 읽어야할 행의 갯수가 많아지기 때문에, 
> 점점 이전의 데이터를 불러옴에 있어 느려지게 된다.
> 

<br> 

### 2️⃣ &nbsp; Cron 활용 방안

> 보통 메신저의 경우 일정 기간이 지나게 되면 해당 데이터를 삭제해주게 된다. 현재는 메시지의 양이 많지 않아, 기간을 한달로 잡고, 한달이 지난 메시지의 경우 DB에서 삭제해주게 된다. Scheduler기능의 CRON을 통해서 매일 새벽 3시에, 현재 시간을 기준으로 한달이 지난 데이터들을 삭제해둔다. Application에는 @EnableScheduling을 추가시켜준다.

활용 부분: [https://github.com/HangHae99ProjectTeam10/SharePod-Server/blob/dev/src/main/java/com/spring/sharepod/Scheduler/MessageScheduler.java](https://github.com/HangHae99ProjectTeam10/SharePod-Server/blob/dev/src/main/java/com/spring/sharepod/Scheduler/MessageScheduler.java)
> 

```java
@Component
@Service
@RequiredArgsConstructor
public class MessageScheduler {
    private final ChatMessageRepository chatMessageRepository;

    @Transactional
    @Scheduled(cron = "0 0 3 * * *")
    public void MessageDate () {
        LocalDateTime dateAndtime = LocalDateTime.now();
        chatMessageRepository.deleteAllByModifiedAtBefore(dateAndtime.minusMonths(1));
    }
}

```

```java
@EnableJpaAuditing //시간 자동 변경 가능하게
@EnableScheduling // 특정 시간에 발동됨
@SpringBootApplication //스프링 부트 어플
public class SharepodApplication {

    public static void main(String[] args) {
        SpringApplication.run(SharepodApplication.class, args);
    }

```

<br>

### 2️⃣ &nbsp; Offset → NoOffset 활용 방안

> 이전의 경우, QueryDsl 기준으로 offset, limit구조를 활용하였다면
> where절에 BooleanExpression과 Lt를 활용하여 마지막에 검색되었던 채팅의
> <br> modifiedAt을 기준으로 이전의 5개의 데이터만을 전송해준다.
>
> 위와 같은 이유로 No Offset 방식을 도입하였고 
> 직전 조회 결과의 마지막 시간을 where절을 통해 이전에 조회했던 내용들이 걸러지기 때문에 매번 이전 페이지 전체를 건너뛸 수 있다.
> 
> 
> 이는 즉 아무리 이전의 데이터를 찾더라도 처음의 데이터를 읽는 것과 동일한 성능을 가지므로 위 방법을 이용하였다.
> 
> 활용 부분: [https://github.com/HangHae99ProjectTeam10/SharePod-Server/blob/dev/src/main/java/com/spring/sharepod/v1/repository/ChatMessage/ChatMessageRepositoryImpl.java](https://github.com/HangHae99ProjectTeam10/SharePod-Server/blob/dev/src/main/java/com/spring/sharepod/v1/repository/ChatMessage/ChatMessageRepositoryImpl.java)
> 

이전 코드

```java
private JPAQuery<ChatMessage> getChatMessages(Long chatRoomId,int StartNum){
        return jpaQueryFactory.selectFrom(chatMessage).where(chatMessage.chatRoom.id.eq(chatRoomId))
                .orderBy(chatMessage.modifiedAt.desc())
		.offset(startNum)
                .limit(5);
    }

```

이후 코드

```java
private JPAQuery<ChatMessage> getChatMessages(Long chatRoomId,LocalDateTime localDateTime){
        return jpaQueryFactory.selectFrom(chatMessage).where(chatMessage.chatRoom.id.eq(chatRoomId),
                startDate(localDateTime)
                )
                .orderBy(chatMessage.modifiedAt.desc())
                .limit(5);
    }

    private BooleanExpression startDate(LocalDateTime localDateTime) {
        return localDateTime != null ? board.modifiedAt.lt(localDateTime) : null;
    }

```
<br> 

### 3️⃣ &nbsp; 기술에 대한 참고 문헌

> JAVA에서 날짜,시간 제대로 사용하는 LocalDate, LocalTime, LocalDateTime
> 
> 
> [@scheduled 스케줄 처리, corn 설정](https://velog.io/@ggujunhee/scheduled-%EC%8A%A4%EC%BC%80%EC%A4%84-%EC%B2%98%EB%A6%AC-corn-%EC%84%A4%EC%A0%95)
> 
> NoOffset을 사용하는 이유 및 활용 방안
> 
> [1. 페이징 성능 개선하기 - No Offset 사용하기](https://jojoldu.tistory.com/528)
>