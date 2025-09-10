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

### PSA (Portable Service Abstraction)
- 환경의 변화와 관계 없이 일관된 방식(하나의 추상화)으로 여러 서비스를 묶어둔 것
- 서비스 추상화를 통해 비즈니스 로직을 수정하지 않고 여러 서비스를 교체할 수 있도록 하는 것
⭐ 구현 기술이 달라도 동일한 방식으로 사용 가능하도록 함

- 일반적으로는 HttpServlet을 상속받아서 오버라이딩하여 사용해야 하나, Spring Web MVC에서는 @Controller를 사용하여 요청을 매핑할 수 있음.
- MVC에서 톰캣이 아닌 다른 서버(spring-boot-starter-webflux를 통해 netty 기반의 실행)도 가능함.

- DriverManager에서 getConnection을 통해서 트랜잭션 statement 처리를 하지 않아도(setAutoCommit(false), rollback(), commit()을 통해 구현) @Transactional을 통해서 트랜잭션을 수행할 수 있음. DB의 종류에 구애받지 않음(JDBC, JPA, Hibernate 등)

## 스프링부트
- 자바 엔터프라이즈 에디션을 경량화하려고 시작되었음. 시작 시 설정을 줄여줌
- WAS: 톰캣 내장
- 라이브러리 관리: 빌드 구성을 위한 스타터(spring-boot-starter-web 등) 종속성, 버전 관리
- 자동 구성: 빈을 자동 등록, 공통으로 필요한 애플리케이션 기능을 구성
@EnableAutoConfiguration → 조건에 따라 적절한 빈을 등록해줌
ex. spring-boot-starter-web을 추가하면 DispatcherServlet, Jackson, Tomcat 자동 등록하여 직접 @Bean 정의하지 않아도 기본적인 환경이 준비됨

- 외부 설정: 환경에 따라 달라져야 하는 설정의 공통화 (properties, yml)
- 프로덕션 준비: 메트릭, 상태 확인 기능 제공(actuator 말하는 것 같음)

@SpringBootApplication
- @Configuration : 설정 파일 역할
- @EnableAutoConfiguration : 자동 설정 수행
- @ComponentScan : 같은 패키지 및 하위 패키지를 스캔하여 빈 자동 등록


***

### Spring Bean, 라이프사이클, Bean Scope
- 어노테이션
; 메타데이터의 일종으로, @를 붙여서 클래스, 메서드, 필드에 메타데이터를 추가하여 원하는 동작을 수행시킬 수 있다.
[🚀 Annotation 정리](https://github.com/yooniicode/spring-tutorial-22nd/wiki/%F0%9F%9A%80-Annotation-%EC%A0%95%EB%A6%AC)


- 어노테이션의 구현
* 서비스단에서 validation하는 것이 아닌 어노테이션으로 검증할 수 있다.

1. implementation 'org.springframework.boot:spring-boot-starter-validation'을 추가하고
2. validation/annotation 안에 ExistCategories를 만든다면
```java
@Documented
@Constraint(validatedBy = CategoriesExistValidator.class)
@Target( { ElementType.METHOD, ElementType.FIELD, ElementType.PARAMETER })
@Retention(RetentionPolicy.RUNTIME)
public @interface ExistCategories {

    String message() default "해당하는 카테고리가 존재하지 않습니다.";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

* @interface는 자동으로 Annotation 클래스를 상속(확장)한다.
* 내부의 메소드들은 abstract 키워드가 붙는다. 
* 어노테이션 인터페이스는 extends 불가하며, 어노테이션 타입 선언은 제네릭일 수 없다. 메소드는 매개변수를 가질 수 없다. 메소드는 타입 매개변수를 가질 수 없다. 메소드 선언은 throws 절을 가질 수 없다.
* 제네릭 사용 불가 이유; 어노테이션은 컴파일 시점에 상수 값으로 평가되는 메타데이터이기 때문, 
제네릭은 타입 매개변수가 런타임에는 사라지므로(Type Erasure) 어노테이션 속성으로 사용 불가하다. 즉, 제네릭처럼 동적인 타입은 런타임 시 정보가 사라지므로 상수 값으로만 평가되는 어노테이션 속성과 맞지 않음
* throws 불가한 이유; 런타임 예외 처리를 전제로 하지 않고 상수 값을 가진 단순 메타데이터이기 때문이다. 값 할당이 컴파일 시점에서 결정되므로, 예외를 던질 필요가 없고, 던지면 어노테이션 처리 방식이 복잡해짐

- 어노테이션을 통한 빈 등록시의 과정

- @ComponentScan 등을 사용하여 컴포넌트를 찾는 과정

- 하나의 interface를 구현한 service가 여러개일때, 어떻게 주입해야 하는가

### Spring MVC
- MVC 패턴과 Spring MVC의 차이
- Servlet
- 웹 요청의 처리 방식

- 톰캣
- WAS

- Dispatcher Servlet
- Dispatcher Servlet의 동작 과정
