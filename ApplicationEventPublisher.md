ApplicationContext를 상속받는 인터페이스인 ApplicationEventPublisher에 대해 알아보겠습니다.

ApplicationEventPublisher 인터페이스는 옵저버 패턴의 구현체로 Event 기반의 프로그래밍을 할 때 유용한 인터페이스 입니다.

## 1. ApplicationEvent를 상속하는 클래스 만들기

```java
public class MyEvent extends ApplicationEvent {
 
    private int data;
 
    public MyEvent(Object source) {
        super(source);
    }
 
    public MyEvent(Object source, int data) {
        super(source);
        this.data = data;
    }
 
    public int getData() {
        return data;
    }
}
```

spring4.2 이전에는 항상 ApplicationEvent를 상속받아서 새로운 Event를 만들었습니다. 이 Evnet는 빈으로 등록되지않습니다.

기본은 sourec 만 전달합니다. 
하지만 원하는 데이터가 있다면 데이터를 실어서 전송할 수 있습니다.

## 2. AppRunner 만들기

이벤트를 발생 시키기 위해 AppRunner 기능을 이용합니다.

```java
@Component
public class AppRunner implements ApplicationRunner {
 
    @Autowired
    ApplicationEventPublisher eventPublisher;
 
    @Override
    public void run(ApplicationArguments args) throws Exception {
        eventPublisher.publishEvent(new MyEvent(this, 100));
    }
}
```

ApplicationEventPublisher 는 ApplicaitionContext 상속받기 때문에, ApplicaitionContext 로 ApplicationEventPublisher 가져올 수도 있습니다.

## 3. EventHandler 만들기

```java
@Component
public class MyEventHandler implements ApplicationListener<MyEvent> {
    
    @Override
    public void onApplicationEvent(MyEvent event) {
        System.out.println("이벤트 받았다. 데이터는 " + event.getData());
    }
}
```

이벤트 핸들러는 빈으로 등록되어야 합니다.

spring4.2 이번에는 ApplicationListener 를 상속받아서 정의해야합니다.

실행을 해보면

![e-1](https://user-images.githubusercontent.com/31503178/143562321-c139fc70-38a0-4a30-bbda-8c1159043caa.png)

이벤트를 발생시킨 이벤트를 등록되어있는 Listener 빈중에서 받아서 출력하게 됩니다.

# Spring4.2 이후

Spring4.2 이후 부터는 이런 제약 사항이 사라졌습니다.

**MyEnvent**

```java
public class MyEvent {
   private int data;

   private Object source;

    public MyEvent(Object source, int data){
        this.source = source;
        this.data = data;
    }

    private Object getSource(){
        return source;
    }

    public int getData(){
        return data;
    }
}
```

Spring 소스코드가 들어가지않은 POJO 객체가 되었습니다.

**MyEnventHandler**

```java
@Component
public class MyEventHandler {

    @EventListener
    public void handle(MyEvent event) {
        System.out.println("이벤트 받았다. 데이터는 "+event.getData());
    }
}
```

ApplicationListener를 구현하는 대신 @EnventListener 애노테이션을 붙여줍니다. 메소드 명은 자유롭게 명명할 수 있습니다.

이렇게 spring 4.2부터는 이벤트 클래스에 spring 소스 코드가 전혀 필요 없게 되고 이벤트 핸들러에는 @EventListener 애노테이션만 붙여주면 됩니다.

이러한 구현 방식은 소스 코드에 spring 코드가 들어가지 않도록, 노출되지 않도록 하는 spring의 '비침투성' 철학과 일치합니다.

이런 것이 POJO 기반 프로그래밍이며 이는 개발자로 하여금 더 편하게 테스트할 수 있게 하고 코드를 유지보수하기 쉽게해줍니다. 

## 여러 개의 이벤트 핸들러

```java
@Component
public class AnotherHandler {
    @EventListener
    public void handle(MyEvent myEvent){
        System.out.println("Another "+ myEvent.getData());
    }
}
```

이렇게 정의 한 뒤, 실행하게 되면 두 이벤트 핸들가 다 '순차적'으로 동작합니다.

여기서 순차적이라는 뜻은, 뭐가 먼저 실행 될지는 모르지만 서로 다른 Thread에서 실행하는 것이 아닌 하나의 Thread에서 실행함을 의미합니다.

### 확인

두 핸들러의 Thread를 확인해 봅시다.

```java
@Component
public class AnotherHandler {
    @EventListener
    public void handle(MyEvent myEvent){
        System.out.println(Thread.currentThread().toString());
        System.out.println("Another "+ myEvent.getData());
    }
}
```

```java
@Component
public class MyEventHandler {

    @EventListener
    public void handle(MyEvent event) {
        System.out.println(Thread.currentThread().toString());
        System.out.println("이벤트 받았다. 데이터는 "+event.getData());
    }
}
```

![e-2](https://user-images.githubusercontent.com/31503178/143562319-0c2bb5b6-9498-4ee5-891f-805d8fd70b47.png)

같은 Thread에서 동작하는 것을 확인할 수 있습니다.

## 1. 이벤트 핸들러에 순서 부여하기

이렇게 순차적으로 실행 되는 경우에는 순서를 정해줄 수 있습니다.

@Order 애노테이션을 사용하면 됩니다.

```java
@Component
public class AnotherHandler {
    @EventListener
    @Order(Ordered.HIGHEST_PRECEDENCE + 2)
    public void handle(MyEvent myEvent){
        System.out.println(Thread.currentThread().toString());
        System.out.println("Another "+ myEvent.getData());
    }
}
```

```java
@Component
public class MyEventHandler {

    @EventListener
    @Order(Ordered.HIGHEST_PRECEDENCE)
    public void handle(MyEvent event) {
        System.out.println(Thread.currentThread().toString());
        System.out.println("이벤트 받았다. 데이터는 "+event.getData());
    }
}
```

MyEvent를 HIGHEST_PRECEDENCE 가장 높은 우선순위를 줄 수 있습니다.

AnotherEvent에는 HIGHEST_PRECEDENCE + 2 주어 우선순위를 낮추어 줄 수도 있습니다.

![e-3](https://user-images.githubusercontent.com/31503178/143562317-fc08feab-2593-4e4d-b124-dfbf7b948be2.png)

두 이벤트 핸들러의 동작 순서가 변한것을 확인할 수 있습니다.

## 2. 비동기적 이벤트 핸들링

이벤트 핸들러는 기본적으로 동기적으로 실행됩니다.

비동기적으로 처리되게 하려면 @Async 애노테이션을 붙여줍니다.

```java
@Component
public class MyEventHandler {

    @EventListener
    @Async
    public void handle(MyEvent event) {
        System.out.println(Thread.currentThread().toString());
        System.out.println("이벤트 받았다. 데이터는 "+event.getData());
    }
}
```

```java
@Component
public class AnotherHandler {
    @EventListener
    @Async
    public void handle(MyEvent myEvent){
        System.out.println(Thread.currentThread().toString());
        System.out.println("Another "+ myEvent.getData());
    }
}
```

@Configuration 클래스에는 @EnableAsync 애노테이션을 붙여줍니다.

```
@SpringBootApplication
@EnableAsync
public class Demospring51Application {

    public static void main(String[] args) {
        SpringApplication.run(Demospring51Application.class, args);
    }
}

```

![e-4](https://user-images.githubusercontent.com/31503178/143562315-e8161a30-e3f0-4530-b786-cac3c41de9d0.png)

서로 다른 Thread에서 실행되는 것을 확인할 수 있습니다.

## 3.  Spring 제공 이벤트

Spring이 기본으로 제공하는 이벤트 핸들러를 구현해서 이벤트 발생 시 필요작을 해줄수 있습니다.

```java
@Component
public class MyEventHandler {

    @EventListener
    @Async
    public void handle(MyEvent event) {
        System.out.println(Thread.currentThread().toString());
        System.out.println("이벤트 받았다. 데이터는 "+event.getData());
    }

    @EventListener
    @Async
    public void handle(ContextRefreshedEvent event) {
        System.out.println(Thread.currentThread().toString());
        System.out.println("ContextRefreshedEvent");
    }

    @EventListener
    @Async
    public void handle(ContextClosedEvent event) {
        System.out.println(Thread.currentThread().toString());
        System.out.println("ContextClosedEvent");
    }
}
```

![e-5](https://user-images.githubusercontent.com/31503178/143562311-87dbd8bb-2313-4daa-8d8b-1056784fe2a0.png)

각각의 이벤트가 실행되는것을 확인할 수 있습니다.