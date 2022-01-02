**스프링 EL 이란?**

- 객체 그래프를 조회하고 조작하는 기능을 제공한다.
- Unified EL 과 비슷하지만, 메소드 호출을 지원하며, 문자열 템플릿 기능도 제공한다.
- OGNL, MVEL, JbOss EL 등 자바에서 사용할 수 있는 여러 EL이 있지만, SpEl은 모든 스프링 프로젝트 전반에 걸쳐 사용할 EL로 만들었다.
- 스프링 3.0 부터 지원.

  

**SpEL 구성**

- **ExpressionParser** parser = new SpelExpressionParser()
- StandardEvaluationContext context = new  StandardEvaluationContext(bean)
- Expression expression = parser.parserExpression(”SpEL 표현식”)
- String value = expression.getvalue(context, String.clss)

  

**문법**

- #{”표현식”}
- ${”프로퍼티”}
- 표현식은 프로퍼티를 가질 수 있지만, 반대는 안 됨.
    - #{${my.data}+1}
- 도큐먼트 [https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#expressions-ref-literal](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#expressions-ref-literal)

  

**실제로 어디서 쓰나?**

- @Value 애노테이션
- @ConditionalOnExpression 애노테이션
- 스프링 시큐리티
    - 메소드 시큐리티, @PreAuthorize, @PostAuthorize, @PreFilter, @PostFilter
    - XML 인터셉터 URL 설정
    - ...
- 스프링 데이터
    - @Query 애노테이션
- Thymeleaf
- ...

  

AppRunner 로 확인

```java
@Component
public class AppRunner implements ApplicationRunner {
    @Value ("#{1 + 1}")     //연산 가능
    int value;

    @Value("#{'hello '+'world'}")       // 문자열 연산도 가능
    String greeting;

    @Value("#{1 eq 1}")             // boolean 가능
    boolean trueOrFalse;

    @Value("hello")                 // 표현식없이 넣으면 그 값을 가짐.
    String hello;

    @Value("${my.value}")           // property 참조는 $ 를 사용
    int myValue;

    @Value("#{${my.value} eq 100}") // 표현식 안에 프로퍼티를 가질 수 있음.
    boolean isMyValue;

    @Value("#{sample.data}")        // 빈을 가져올 수 있음.
    int sampleData;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        System.out.println("===================");
        System.out.println(value);
        System.out.println(greeting);
        System.out.println(trueOrFalse);
        System.out.println(hello);
        System.out.println(myValue);
        System.out.println(isMyValue);
        System.out.println(sampleData);
    }
}
```

property

```java
my.value = 100
```

bean

```java
@Component
public class Sample {
    private int data =200;

    public int getData() {
        return data;
    }

    public void setData(int data) {
        this.data = data;
    }
}
```

결과

![sp-1](https://user-images.githubusercontent.com/31503178/147871901-a6ce1480-188f-40e2-addf-00e90e2981b4.png)

## parser 직접 사용

```java
omponent
public class AppRunner implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) throws Exception {
        ExpressionParser parser = new SpelExpressionParser();   // parser 를 직접 사용할 수도있음.
        Expression expression = parser.parseExpression("2 + 100");  // 이거 자체가 expression 이기때문에 #{ } 안에 들어갈 내용만 작성하면 됨.
        Integer value = expression.getValue(Integer.class);     // Integr 타입으로 가져옴.
        System.out.println(value);

    }
}
```

결과값.

```java
102
```