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
- IoC는 설계 원칙(제어의 역전)이고, DI는 IoC를 구현하는 방식 중 하나

### DI(Dependency Injection)
1. 생성자를 통한 의존성 주입
- @Autowired로 주입, 4.3 이후 버전은 생략 가능
- 결합 약해져서 가장 많이 쓰임
- @RequiredArgsConstructor + final (lombok)으로 의존성 주입 가능
- 테스트 용이성, 불변성 보장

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

Proxy = 대리 객체, 클라이언트가 실제 객체(Target)를 직접 호출하는 대신, 프록시 객체를 통해 요청을 전달
- 프록시 객체가 핵심 로직 전/후에 부가기능(Advice)을 실행; 즉, 부가기능(로깅, 트랜잭션, 보안 등)을 핵심 로직에 직접 섞지 않고, 대리 객체를 통해 투명하게 처리할 수 있게 함
- JDK 동적 프록시 방식과 CGLIB 방식이 있음

1. JDK 동적 프록시
- 인터페이스 기반으로 프록시 생성
- 장점: JVM 내장, 가볍고 안정적
- 단점: 인터페이스가 없는 클래스는 적용 불가

```java
PaymentService proxy = (PaymentService) Proxy.newProxyInstance(
    PaymentService.class.getClassLoader(),
    new Class[]{PaymentService.class},
    new MyInvocationHandler(target)
);
```

2) CGLIB 프록시 
- 클래스 상속 기반으로 프록시 생성
- 인터페이스 없어도 가능, 런타임에 Target 클래스를 상속받아 Proxy 생성
- 단점: final 클래스/메서드에는 적용 불가, 상대적으로 무거움
- Spring AOP는 인터페이스가 있으면 JDK 동적 프록시, 없으면 CGLIB를 사용하여 Proxy를 생성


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
Spring에서는 JDBC, JPA, Hibernate 등 DB 접근 구현체를 바꿔도 @Transactional 등의 동일 방식 사용 가능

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
[🚀 Annotation 구현](https://github.com/yooniicode/spring-tutorial-22nd/wiki/%F0%9F%9A%80-Annotation%EC%9D%98-%EA%B5%AC%ED%98%84)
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
@Configuration 어노테이션을 사용하면 된다.
> @Component와의 차이? 설정 클래스에 사용된다. 싱글톤으로 관리되며 관계를 설정하는데 사용된다. 반면 Component는 단일 빈을 등록할때 사용한다.

1. Bean 등록
- 빈(Bean): 스프링 컨테이너가 관리하는 객체
- 클래스에 @Component를 붙이면 컴포넌트 스캔을 통해 자동으로 Bean으로 등록됨
- @Controller, @Service, @Repository 등은 @Component를 포함한 특화 어노테이션이므로 스캔 시 자동 등록됨

단,
- 아무 클래스에나 붙인다고 다 Bean으로 등록되는 건 아님
- 스캔 범위가 정해져 있음
- 기본: @ComponentScan이 붙은 클래스 패키지 하위
- 커스터마이징: @SpringBootApplication(scanBasePackages = {"패키지경로"})

2. 의존성 주입(DI)
- DI(Dependency Injection): 객체가 필요한 의존성을 외부에서 주입받는 구조
- @Autowired를 사용하면 스프링이 컨테이너에서 Bean을 찾아 자동으로 연결

***

- @ComponentScan 등을 사용하여 컴포넌트를 찾는 과정
[패키지 탐색] --(컴포넌트 스캔)--> [Bean 후보 클래스 확인] 
      --> [@Component / @Service / @Controller 발견] --> [Bean 등록] 
      --> [@Autowired 확인] --> [의존성 주입 @Autowired] --> [컨테이너 완성]

- 하나의 interface를 구현한 service가 여러개일때, 어떻게 주입해야 하는가
> NoUniqueBeanDefinitionException이 발생할 수 있다.

```java
public interface PaymentService { ... }

@Service
public class CardPaymentService implements PaymentService { ... }

@Service
public class PaypalPaymentService implements PaymentService { ... }

// 컨트롤러에서
@Autowired
    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService; // 어떤 Bean을 주입할지 모름
    }
```
1. @Qualifier 사용
```java
 @Autowired
    public PaymentController(@Qualifier("cardPaymentService") PaymentService paymentService) {
        this.paymentService = paymentService;
    }
```

2. bean 이름으로 주입
```java
@Service
public class CardPaymentService implements PaymentService { ... }

@RestController
public class PaymentController {

    @Autowired
    private PaymentService cardPaymentService; // 필드 이름과 Bean 이름 일치
}
```

3. Map, List로 주입
- 모든 구현체를 한번에 주입받아서 선택하도록 한다.
```java
@RestController
public class PaymentController {

    private final Map<String, PaymentService> paymentServices;

    @Autowired
    public PaymentController(Map<String, PaymentService> paymentServices) {
        this.paymentServices = paymentServices;
    }

    @GetMapping("/pay")
    public void pay(String type) {
        PaymentService service = paymentServices.get(type); // "cardPaymentService" 등
        service.pay();
    }
}
```

### Spring MVC
- MVC 패턴과 Spring MVC의 차이
> MVC 패턴은 Model, View, Controller의 세 가지 구성 요소로 애플리케이션을 분리하는 설계 패턴 
- Model은 데이터와 비즈니스 로직을 처리하고, View는 사용자에게 보여지는 화면과 UI를 담당하며, Controller는 사용자 입력을 받아 Model과 View를 연결하는 역할
- MVC 패턴은 개념적인 구조이기 때문에 특정 언어나 프레임워크에 종속되지 않고, 단순히 애플리케이션의 관심사를 분리하고 유지보수성을 높이기 위한 방법을 정의함

> Spring MVC는 이 MVC 패턴을 Java 웹 애플리케이션에서 실제로 구현한 프레임워크이다. 
- Spring MVC에서 Controller는 @Controller 또는 @RestController를 사용해 사용자 요청을 처리하고, Model은 Service나 Repository 계층에서 처리된 데이터를 전달하며, View는 JSP, Thymeleaf 같은 템플릿 엔진을 통해 화면을 렌더링
- 요청은 DispatcherServlet이 중앙에서 받아 처리하며, DI, AOP, Bean 관리 등 스프링의 핵심 기능과 통합되어 있어 개발자는 반복적인 코드 없이도 MVC 패턴을 적용할 수 있음

- 주요 특징
DispatcherServlet : Spring MVC의 진입점으로, 모든 요청을 받아서 적절한 Controller로 분배
Controller : 사용자의 요청을 처리하고 적절한 Model과 View를 연결
ModelAndView : Controller가 처리한 데이터를 담아 View에 전달할 때 사용하는 객체
View Resolver : View 이름을 기반으로 실제 View 파일의 위치를 찾는 역할

- Spring MVC의 흐름
1. 사용자의 요청이 DispatcherServlet으로 전달
2. DispatcherServlet은 요청을 처리할 적절한 Controller를 호출
3. Controller는 비즈니스 로직을 처리하기 위해 Model을 호출
4. Model에서 처리된 데이터는 ModelAndView를 통해 View로 전달
5. View Resolver가 실제 View 파일을 찾아 사용자에게 결과를 보여주기

- Servlet
> Java 기반 웹 애플리케이션에서 클라이언트 요청을 처리, 그 결과를 반환하는 서버측 프로그램
> HTTP 프로토콜 서비스를 지원하는 javax.servlet.http.HttpServlet을 상속하여 doGet(), doPost() 등 메서드 오버라이드로 요청 처리
> HTTP 요청 수신 → 로직 처리 → HTML/JSON 등으로 응답 생성
> Java EE 표준 API를 통해 제공
- 동적으로 작동하는 컴포넌트, html을 사용하여 요청에 응답함
- java thread 이용하여 동작함
- controller(MVC 패턴에서)로 이용됨
- 자바로 구현된 CGI(Common Gateway Interface)라고도 하는데, CGI; 특별한 라이브러리나 도구를 의미하는 것이 아니고, 별도로 제작된 웹서버와 프로그램간의 교환방식
- 서블릿 컨테이너는 서블릿을 관리한다. 웹서버와 소켓으로 통신하며 톰캣이 이에 해당함
> 1. 웹서버 통신 지원
> 2. 서블릿 생명주기 관리
> 3. 멀티쓰레드 지원 및 관리
> 4. 선언적인 보안 관리

- 웹 요청의 처리 방식
> 클라이언트가 HTTP 요청(GET, POST 등) 전송
> 서버가 요청 수신
> 요청 URL과 HTTP 메서드에 따라 적절한 Servlet/Controller로 전달
> Controller에서 비즈니스 로직(Service) 호출
> 처리 결과를 Model에 담아 View로 전달
> View가 클라이언트가 이해할 수 있는 형태(HTML, JSON 등)로 응답 생성

- Servlet 기반의 전통적인 처리 방식에서는 서블릿이 직접 요청을 받아 doGet/doPost 메서드에서 처리함
- 스프링 MVC와 같은 프레임워크에서는 DispatcherServlet이 Front Controller로 동작하여 모든 요청을 중앙에서 받고, URL 매핑과 핸들러(Controller)를 연결함.

클라이언트 → 서버 → DispatcherServlet/Servlet → Controller → Service → View → 클라이언트

- 톰캣
> Java 기반 서블릿 컨테이너(Servlet Container)
> 서블릿과 JSP(JavaServer Pages, HTML 소스코드 속에 자바 소스코드가 들어가는 구조를 갖는 웹어플리케이션 프로그래밍 기술)를 실행할 수 있는 환경 제공
> HTTP 요청을 받아 Servlet에 전달하고, Servlet이 생성한 응답을 클라이언트로 전송
> 스프링부트에서는 내장 톰캣을 사용하여 별도의 WAS 설치 없이 실행 가능
> 특징: 경량, 서블릿/JSP 처리에 특화

- WAS [WS vs WAS](https://yoonot.notion.site/SpringBoot-Server-Basics-1bafc8937f65805db482d76c328372b0?pvs=74)
> 웹 애플리케이션을 실행하고 관리하는 서버 소프트웨어
> Servlet/JSP 처리뿐 아니라, 트랜잭션 관리, 보안, 세션 관리, 로깅, 연결 풀 등 다양한 기능 제공
> 예: Tomcat, Jetty, JBoss, WebLogic, WebSphere
> 톰캣은 WAS 중 서블릿 컨테이너 역할에 집중된 경량 WAS라고 볼 수 있음
> WAS를 사용하면 엔터프라이즈급 웹 애플리케이션 개발 및 배포 용이

- Dispatcher Servlet
<img width="1280" height="512" alt="다운로드" src="https://github.com/user-attachments/assets/57abc5f2-88ee-4bc7-8893-3c82406a2c55" />
- 초록색은 스프링 컨테이너가, 파란색은 개발자의 구현.

> 서블릿의 일종, HttpServlet을 상속한다.
> 디스패처 서블릿을 프론트 컨트롤러라고도 부르며, 프론트 컨트롤러는 서블릿 컨테이너 맨 앞에서 요청을 받는 컨트롤러를 의미한다.
> 정적 자원과 동적 자원을 따로 처리할 수 있다. (컨트롤러 없으면 정적 자원을 탐색함)
[참고자료](https://velog.io/@betterfuture4/Spring-Dispatcher-Servlet-%EC%A0%95%EB%A6%AC)

- Dispatcher Servlet의 동작 과정
package org.springframework.web.servlet;

(DispatcherServlet -> FrameworkServlet -> HttpServletBean -> HttpServlet -> 
GenericServlet -> Servlet)의 계층 구조를 갖는다.

1. httpservlet, 서블릿의 request/response를 httpservlet의 request/response로 변환
- httpservlet내의 service()에서 요청을 받음
- request = (HttpServletRequest) req; 와 같이 변환하여 service() 메서드로 반환함
- service()메서드는 frameworkservlet에서 오버라이드됨, req, res는 Facade 클래스이다.

2. frameworkservlet, 분기처리
- httpServlet.service() > FrameworkServlet.service
- patch method일경우 processrequest를 호출하며 그 이외는 super.service()를 호출(super = httpServlet)
** doPatch가 존재하지 않음.

3. patch method가 아니라는 가정하에, 다시 httpservlet의 service(), do@@@ 메서드(frameworkservlet내)를 호출함
- 템플릿 메서드 패턴

4. frameworkServlet 내에서 do@@@ > processRequest > doService()
- doService() 내에서는 DispatcherServlet을 호출하게 되어있음

5. dispatcherServlet의 doService > doDispatch()
- doDispatch 내에서 handlerMapping(핸들러) 조회 > handlerAdapter(핸들러 처리 어댑터) 조회 > Controller 호출
- 핸들러 조회 시 없을 경우 404를 반환
- 핸들러 찾고 어댑터가 없을경우 ServletException
- 로직 수행되면 결과로 ModelAndView를 받아옴
- ModelAndView를 viewResolver로, ViewResolver는 View를 반환하고 이후 렌더링함.


#### 기타 커스터마이징
1. **커스텀 핸들러 매핑**: `HandlerMapping` 인터페이스를 구현하여 사용자 정의 핸들러 매핑 전략 추가
2. **커스텀 핸들러 어댑터**: `HandlerAdapter` 인터페이스를 구현하여 사용자 정의 핸들러 어댑터를 추가
3. **커스텀 뷰 리졸버**: `ViewResolver` 인터페이스를 구현하여 사용자 정의 뷰 리졸버를 추가
4. **인터셉터**: `HandlerInterceptor` 인터페이스를 구현하여 요청 전후에 특정 작업을 수행할 수 있음, 이는 `preHandle`, `postHandle`, `afterCompletion` 메서드를 통해 구현 가능함