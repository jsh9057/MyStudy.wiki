org.springframework.validation.Validator

애플리케이션에서 사용하는 객체 검증용 인터페이스

- validator 은 주로 스프링MVC에서 사용하지만 웹 계층에서만 사용하라고 만든 개념은 아님.
- 계층형 아키텍쳐를 사용하고있다면
- 웹, 서비스, 데이터 레이어든 어떤 레이어든지 상관없이 사용할 수 있는 일반적인 인터페이스

인터페이스

- 두가지 메소드를 구현해야 함
- boolean surpports(Class clazz) : 어떤 타입의 객체를 검증할 때 사용할 것인지 결정함.
- void validate(Object obj, Errors e) : 실제 검증 로직을 이 안에서 구현
    - 구현할 때 ValiationUtills 사용하면 편리 함

valiator 을 사용하는 방식은 크게 두 가지가있습니다.

## 1. Validator 구현

```java
public class Event {
    Integer id;
    String title;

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
}
```

```java
public class EventValidator implements Validator {
    @Override
    public boolean supports(Class<?> Clazz) {    // 맞는 타입의 클래스가 들어왔는지 체크
        return Event.class.equals(Clazz);
    }

    @Override
    public void validate(Object o, Errors errors) {     // 실질적으로 validate 검사
        ValidationUtils.rejectIfEmptyOrWhitespace(errors,"title","notempty","Empty title is not allowed.");
    }
}
```

- title 필드가 empty 면 error 를 출력합니다.

```java
@Component
public class MyRunner implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Event event = new Event();
        EventValidator eventValidator = new EventValidator();
        Errors errors = new BeanPropertyBindingResult(event,"event");

        eventValidator.validate(event, errors);
        System.out.println(errors.hasErrors());
        errors.getAllErrors().forEach(e->{
            System.out.println("======== error code =======");
            Arrays.stream(e.getCodes()).forEach(System.out::println);
            System.out.println(e.getDefaultMessage());
        });
    }
}
```

- runner 로 확인.

![v-1](https://user-images.githubusercontent.com/31503178/147747630-85655160-c6a1-488b-8e92-6ed2fe8b3aed.png)

## 어노테이션 과 Validator 빈 사용.

요즘은 어노테이션을 사용하여 간단하게 하기도합니다.

다만, 복잡한 로직에서 valiation 체크를 할때는 여전히 위의 인터페이스를 구현하여 검증합니다.

```java
public class Event {
    Integer id;

    @NotEmpty           // notempty
    String title;

    @NotNull @Min(0)     // 최소값은 0
    Integer limit;

    @Email              // email 형식
    String email;

    public Integer getLimit() {
        return limit;
    }

    public void setLimit(Integer limit) {
        this.limit = limit;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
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
}
```

```java
@Component
public class MyRunner implements ApplicationRunner {

    @Autowired
    Validator validator;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Event event = new Event();
        event.setLimit(-1);
        event.setEmail("asd");
        Errors errors = new BeanPropertyBindingResult(event,"event");

        validator.validate(event,errors);
        System.out.println(errors.hasErrors());
        errors.getAllErrors().forEach(e->{
            System.out.println("======== error code =======");
            Arrays.stream(e.getCodes()).forEach(System.out::println);
            System.out.println(e.getDefaultMessage());
        });
    }
}
```

- EventValidator 는 사용하지않습니다.
- 어노테이션을 사용하여 validator 를 체크합니다.
- @Autowired 를 사용하여 Validator 를 주입받습니다.

![v-2](https://user-images.githubusercontent.com/31503178/147747627-2002be96-0418-4681-a6a3-8eb6084b1df6.png)