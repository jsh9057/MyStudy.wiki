리소스를 읽어오는 기능을 제공하는 인터페이스

ApplicationContext extends ResourceLoader

리로스 읽어오기

- 파일 시스템에서 읽어오기
- 클래스패스에서 읽어오기
- URL로 읽어오기
- 상대/절대 경로로 읽어오기

```java
@Component
public class AppRunner implements ApplicationRunner {

    @Autowired
    ResourceLoader resourceLoader;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Resource resource = resourceLoader.getResource("classpath:test.txt");
        System.out.println(resource.exists());
        System.out.println(resource.getDescription());
        System.out.println(Files.readString(Path.of(resource.getURI())));
    }
}
```

ApplicationContext 를 상속한 ResourceLoader 인터페이스 입니다.  

  

주입받을 때, ApplicationContext 를 주입받아도 무관하나 ResourceLoader 기능만 사용할 것이면 코드의 가시성을 위해 ResourceLoader 만 주입받아서 사용하는게 좋습니다.

기본적으로 classpath로 리소스를 읽어오는 루트 경로는

![rl-1](https://user-images.githubusercontent.com/31503178/147227071-a6dbc493-b0f2-4ad9-83e7-36972b721596.png)

resources 를 루트로 합니다.

![rl-2](https://user-images.githubusercontent.com/31503178/147227074-5957fd24-05c6-4a67-82fa-10224e305705.png)