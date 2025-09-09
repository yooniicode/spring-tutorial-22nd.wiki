## 스프링이란
- 자바 개발을 위한 오픈소스 경량급 애플리케이션 프레임워크
- 엔터프라이즈급 개발; 기업 환경을 대상으로 하는 개발, 스프링에서는 많은 요소를 프레임워크에 위임하고 비즈니스 로직을 구현하는데 집중 가능
- 스프링 3요소; IoC/DI, AOP, PSA

### IoC(Inversion of Control)
- 일반적으로는 객체 선언 - 의존성 생성 - 기능 사용
- new로 객체 생성하게 되면 생명주기 관리는 개발자의 역할이며, Mock 및 Test 객체를 주입하기 어려워짐.

```java
@RestController
public class NoDIController {
    private HiService service = new HiserviceImpl();

    @GetMapping("/")
    public String getHi() {
        return service.getHi();
    }
}
```

- IoC가 전제되면 사용할 객체를 생성하지 않고 생명주기 관리를 위임함(스프링 컨테이너 = IoC 컨테이너)
- 제어의 역전을 통해 의존성 주입(DI), 관점 지향 프로그래밍(AOP)이 가능해짐
- 스프링 컨테이너는 빈관리, 의존성 주입, 라이프사이클 관리, 설정 관리
- IoC는 디자인 패턴

### DI(Dependency Injection)
1. 생성자를 통한 의존성 주입
- @Autowired로 주입, 4.3 이후 버전은 생략 가능
- 결합 약해져서 가장 많이 쓰임
- @RequiredArgsConstructor + final (lombok)으로 의존성 주입 가

```java
@RestController
public class DIController {
    MyService myService; 

    @Autowired
    public DIController(MyService myService) { 
        this.myService = myService;
    }

    @GetMapping("/")
    public String getHi() {
        return myService.getHi(); 
    }
}
```

2. 필드 객체 선언을 통한 의존성 주입
- 의존성 변경 없이 유지하는 경우 적합

```java
@Restcontroller
public class DIController {
    
    @Autowired
    private MyService myService;
}
```

3. setter 메서드를 통한 의존성 주입
```java
@RestController
public class DIController {
    
    MyService myService;

    @Autowired
    public void setMyService(MyService myService){
        this.myService = myService;
    }
}
```

### AOP(Aspect-Oriented Programming)
- AOP는 OOP가 아님 ... (OOP는 추상화, 캡슐화, 상속, 다형성)
- AOP는 관점을 기준으로 묶어 개발하는 방식
- 관점; 핵심기능과 부가기능으로 구분하여 각각을 하나의 관점으로 봄
- 핵심 기능; 비즈니스 로직 구현 과정에서 처리하려는 목적 기능

단, 실제로는 핵심기능 사이에 로깅이나 트랜잭션 처리를 하게 됨.. 그게 부가기능

🚀 비즈니스 로직에서 반복되는 부가 기능을 하나의 공통 로직으로 처리하도록 모듈화해 삽입하는 것 = AOP

- target; 부가기능 부여 대상, aspect(관점)의 적용 대상
- aspect; 부가기능 모듈, advice + pointcut
- advice; aspect에서 뭘해야할지 기능을 담은 구현체, target object에 종속되지 않으며 aspect가 언제 뭘할지를 정의
- joinpoint; advice의 적용 위치
- pointcut; 부가 기능 적용 대상 정하는 방법, joinpoint의 상세 기능 정의
- proxy; target에 들어오는 요청을 대신 받는 wrapping object, 타겟 실행전 전처리 + 후처리를 실행하도록 함

```java
// Aspect class (횡단 관심사)
@Aspect // AOP 클래스 
@Component // 빈 등록
public class MemberLogging {
	
	// around, before, after, after returning, after throwing 이후에 주입도 가능함
	@Before("execution(* com.ceos22.service.MemberService.*(..))")
	public void logBeforeMember() {
		System.out.println("[멤버로그] 멤버 서비스 실행 시작");
	}

}
```

# 내일 이어서 쓰겠슨