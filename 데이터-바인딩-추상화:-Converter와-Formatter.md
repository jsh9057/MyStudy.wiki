저번 정리에 이어서 Converter와 Formatter를 정리.  

  

## Converter

- S 타입을 T 타입으로 변환할 수 있는 매우 일반적인 변환기.
- 상태 정보 없음 == Stateless == 쓰레드세이프
- ConverterRegistry 에 등록해서 사용

  

사용할 Event 클래스  

```java
public class Event {
    private Integer id;

    private String title;

    public Event(Integer id) {
        this.id = id;
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    @Override
    public String toString() {
        return "Event{" +
                "id=" + id +
                ", title='" + title + '\'' +
                '}';
    }
}
```

Controller  

```java
@RestController
public class EventController {

    @GetMapping("/event/{event}")
    public String getEvent(@PathVariable Event event){
        System.out.println(event);
        return event.getId().toString();
    }
}
```

Converter  

```java
import org.springframework.core.convert.converter.Converter;

public class EventConverter{

    public static class StringToEventConverter implements Converter<String,Event> { // <Source,Target>
        @Override
        public Event convert(String source) {
            return new Event(Integer.parseInt(source));
        }
    }
    public static class  EventToStringConverter implements Converter<Event, String>{
        @Override
        public String convert(Event source) {
            return source.getId().toString();
        }
    }
}
```

- Converter 인터페이스를 사용하여 구현함.
- 빈으로 직접등록하여 사용해도 되지만
- 보통 Configuration 에 Converter를 등록하여 사용함

Config  

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addConverter(new EventConverter.StringToEventConverter());
    }
}
```

Test

```java
@RunWith(SpringRunner.class)
@WebMvcTest
public class EventControllerTest {
    @Autowired
    MockMvc mockMvc;

    @Test
    public void getTest() throws Exception{
        mockMvc.perform(get("/event/1"))
                .andExpect(status().isOk())
                .andExpect(content().string("1"));
    }

}
```

시나리오

1. “/event/1” get방식으로 요청을 받음
2. Controller 에서 Configuration로 등록한 Converter를 확인
3. 들어온 {event}==“1”(String) → Event 타입으로 변환.
4. Event 타입으로 변환된 event가 id 를 String 으로 반환.
5. 기대한 “1” 과 맞는지 확인.

![cf-1](https://user-images.githubusercontent.com/31503178/147822433-9931a6a8-c4da-44a1-b406-a0610029fe4d.png)

  

## Formatter

- PropertyEditor 대체제
- Object 와 String 간의 변환을 담당.
- 문자열을 Locale 에 따라 다국화하는 기능도 제공. (optional)
- FomatterRegistry 에 등록해서 사용.

```java
// 쓰레드세이프 해서 빈으로 등록해서 사용해도 됨.
public class EventFormatter implements Formatter<Event> {
    // 두개의 메소드를 구현해야 함.
    // PropertyEditor 와 비슷.
    // 문자를 받아서 오브젝트로 , 오브젝트를 받아서 문자로
    // 다른점은 locale 정보를 기반으로 변환.

    // 빈으로 등록해서 사용할 수 있다는건, 다른 빈을 주입받을 수 있다는 것.
    // 만약 locale 정보를 받아서서 메시지를 만들고 싶으면, 메시지를 등록하여 locale 정보를 받는 등 가능.
    //  @Autowired
    //  MessageSource messageSource;

   @Override
    public Event parse(String text, Locale locale) throws ParseException {
        return new Event(Integer.parseInt(text));
    }

    @Override
    public String print(Event event, Locale locale) {

        return null;
    }
}
```

이번엔 Formatter 를 사용하기 때문에, registry에 Formatter 를 등록합니다.

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addFormatter(new EventFormatter());
    }
}
```

테스트는 위와 동일

![cf-2](https://user-images.githubusercontent.com/31503178/147822435-fdcb8607-48ba-4b6a-b13c-c10dd08bcdd7.png)

  

## ConversionService

- 기존에 타입을 변환하는 PropertyEditor를 DataBinder 를 통해서 사용했다면
- 이 두가지는 ConversionService를 사용하는 것.
- 인터페이스를 통해 등록된 Converter 와 Formatter 들은 ConversionService에 등록 됨.
- 실제 변환 작업은 이 인터페이스를 통해서 쓰레드-세이프하게 사용할 수 있음
- 스프링 MVC, 빈(value) 설정, SpEL 에서 사용
- DefaultFormattingConversionService
    - FomatterRegistry
    - ConversionService
    - 여러 기본 컴버터와 포메터 등록 해 줌.

  

![cf-3](https://user-images.githubusercontent.com/31503178/147822437-def758e5-3544-4801-9b75-d91df2ae3470.png)

스프링 부트

- 웹 애플리케이션인 경웨 DefaultFormattingConversionService 를 상속하여 만든  
WebConversionService 를 빈으로 등록해 준다.
- Formatter 와 Converter 빈을 찾아 자동으로 등록해 준다. (별도의 config 파일을 만들 필요 X)

WebConfig 를 삭제하고, Converter 와 Formatter 를 빈으로 등록해서 사용해보겠습니다.

### converter

```java
import org.springframework.core.convert.converter.Converter;
import org.springframework.stereotype.Component;

public class EventConverter{
    // 이 클래스를 빈으로 등록해야 됨.
    @Component
    public static class StringToEventConverter implements Converter<String,Event> { // <Source,Target>
        @Override
        public Event convert(String source) {
            return new Event(Integer.parseInt(source));
        }
    }
    // 이 클래스를 빈으로 등록해야 됨.
    @Component
    public static class  EventToStringConverter implements Converter<Event, String>{
        @Override
        public String convert(Event source) {
            return source.getId().toString();
        }
    }
}
```

![cf-4](https://user-images.githubusercontent.com/31503178/147822438-fb883a9f-596c-45a6-861a-78b7fb41fae1.png)

### Formatter

```java
@Component
public class EventFormatter implements Formatter<Event> {
    
   @Override
    public Event parse(String text, Locale locale) throws ParseException {
        return new Event(Integer.parseInt(text));
    }

    @Override
    public String print(Event event, Locale locale) {

        return null;
    }
}
```

![cf-5](https://user-images.githubusercontent.com/31503178/147822439-db649abb-ac8f-4945-9575-68d669006244.png)

### test

```java
@RunWith(SpringRunner.class)
@WebMvcTest({                                               // test 에 사용할 빈을 정의할 수 있습니다.
//        EventConverter.StringToEventConverter.class,      // default 로 @Controller 들은 자동으로 빈으로 등록됩니다.
        EventFormatter.class,                               // Converter 나 Formatter 를 사용하기 위해 사용할 빈으로 등록해 줍니다.
        EventController.class})                             // 테스트를 할 때 명시적으로 사용할 빈들을 작성하는게 좋습니다.

public class EventControllerTest {
    @Autowired
    MockMvc mockMvc;

    @Test
    public void getTest() throws Exception{
        mockMvc.perform(get("/event/1"))
                .andExpect(status().isOk())
                .andExpect(content().string("1"));
    }

}
```

![cf-6](https://user-images.githubusercontent.com/31503178/147822440-c8fba1f9-368b-43e0-bb7d-edd985a1d2f9.png)

  

- 보통 데이터 바인딩을 만들 때 웹과 관련해서 만들기 때문에
- Formatter 사용을 추천하나, Converter를 사용해도 무관.

> 💡@WebMvcTest 
@WebMvcTest 는 아래 내용들만 스캔 함
> 

```
@Controller, @ControllerAdvice, @JsonComponent,
Converter, GenericConverter, Filter, HandlerInterceptor,
WebMvcConfigurer, HandlerMethodArgumentResolver
```