### 1️⃣ 프로젝트에서의 에러 핸들링 사용 이유

> 메시지를 영구적으로 DB에 보관하게 될 경우 메시지의 특정상 매우 많은 INSERT가 발생되고, DB의 한계점에 도달할 확률이 높다. 그래서 지속적으로 생기는 메시지의 데이터들을 해결할 방안이 필요하다.
<br>

### 2️⃣ 에러 핸들링 활용 방안

> 보통 메신저의 경우 일정 기간이 지나게 되면 해당 데이터를 삭제해주게 된다. 현재는 메시지의 양이 많지 않아, 기간을 한달로 잡고, 한달이 지난 메시지의 경우 DB에서 삭제해주게 된다. Scheduler기능의 CRON을 통해서 매일 새벽 3시에, 현재 시간을 기준으로 한달이 지난 데이터들을 삭제해둔다. Application에는 @EnableScheduling을 추가시켜준다.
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

### 3️⃣ 기술에 대한 참고 문헌

> 
> [JAVA에서 날짜,시간 제대로 사용하는 LocalDate, LocalTime, LocalDateTime](https://jeong-pro.tistory.com/163)
> 
> [@scheduled 스케줄 처리, corn 설정](https://velog.io/@ggujunhee/scheduled-%EC%8A%A4%EC%BC%80%EC%A4%84-%EC%B2%98%EB%A6%AC-corn-%EC%84%A4%EC%A0%95)