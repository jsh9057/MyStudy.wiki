목차.

---

---

MessageSource는 국제화(i18n) 기능을 제공하는 인터페이스입니다.

Message를 다국화하는 방법입니다.

ApplicationContext를 보면 MessageSource를 구현하고있는 것을 확인할 수 있습니다.

## MessageSource 만들기

resources 경로 아래

messages.properties 파일을 만들어 줍니다.

```java
greeting=Hello {0}
```

그리고 같은 경로에

messages_ko_KR.properties 파일도 만들어 줍니다.( 언더 바 로 연결해 줍니다.)

```java
greeting=안녕, {0}
```

## MessageSource 가져오기

```java
@Autowired
MessageSource messageSource;
```

ApplicationContext 가 MessageSource를 구현하고 있기 때문에, ApplicationContext를 가져오는것 처럼 @Autowired를 사용해서 주입받을 수 있습니다.

```java
@Component
public class AppRunner implements ApplicationRunner {

    @Autowired
    MessageSource messageSource;

    @Override
    public void run(ApplicationArguments args) throws Exception {

        System.out.println(messageSource.getMessage("greeting",new String[]{"JeongSh"}, Locale.KOREA));
        System.out.println(messageSource.getMessage("greeting",new String[]{"JeongSh"}, Locale.getDefault()));
    }
}
```

`messageSource.getMessage("greeting",new String[]{"JeongSh"},Locale.*KOREA*`

Locale 을 KOREA로 설정 해 줍니다.

`messageSource.getMessage("greeting",new String[]{"JeongSh"}, Locale.*getDefault*())`

Locale 을 Default로 설정 해 줍니다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b79e4477-09b6-4459-99e8-a826cba202b3/Untitled.png)

둘 다 한글로 출력이 됩니다. 원래 하나는 영문으로 출력을 기대했으나, Locale.getDefault() 는 현재 OS의 Default값을 가져온다고 합니다...

## Reloading 기능

다음으로 Reloading 기능이 있는 메시지 소스 사용법을 알아봅시다.

springboot가 지원하는 기본 bean을 우리가 바꿔서 사용할 수 있습니다. 이걸 이용해서 MessageSource를 다르게 바꿀 수 있습니다.

```java
@SpringBootApplication
public class Demospring51Application {

    public static void main(String[] args) {
        SpringApplication.run(Demospring51Application.class, args);
    }

    @Bean
    public MessageSource messageSource(){
        var messageSource = new ReloadableResourceBundleMessageSource();
        messageSource.setBasename("classpath:/messages");
        messageSource.setDefaultEncoding("UTF-8");
        return messageSource;
    }

}
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/40b45265-6c42-4ddb-a244-0f662f2cac86/Untitled.png)

이걸 조금 더 이용해서 바꿔 보겠습니다.

AppRunner

```java
@Component
public class AppRunner implements ApplicationRunner {

    @Autowired
    MessageSource messageSource;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        while (true) {
            System.out.println(messageSource.getMessage("greeting", new String[]{"JeongSh"}, Locale.KOREA));
            Thread.sleep(1000l);
        }
    }
}
```

1초마다 메시지를 찍게 만들었습니다.

```java
@SpringBootApplication
public class Demospring51Application {

    public static void main(String[] args) {
        SpringApplication.run(Demospring51Application.class, args);
    }

    @Bean
    public MessageSource messageSource(){
        var messageSource = new ReloadableResourceBundleMessageSource();
        messageSource.setBasename("classpath:/messages");
        messageSource.setDefaultEncoding("UTF-8");
        messageSource.setCacheSeconds(3);
        return messageSource;
    }

}
```

그리고 이 메시지를 캐시하는 시간을 최대 3초로 설정하여 다시 읽도록 하였습니다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/68bcfd9e-8acd-43d4-8857-955f8a317bfd/Untitled.png)

Reloadable 한 Resource Bundle MessageSource 이기 때문에,

message_ko_KR.properties 파일을 수정해 줍니다.

```java
greeting=안녕,반갑습니다. {0}
```

그리고 프로젝트를 빌드해주면

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/92a9b6e6-30a8-44dc-9821-9447bcd0d1ec/Untitled.png)

이렇게 운영중에 메시지를 바꿀 수 도있습니다.