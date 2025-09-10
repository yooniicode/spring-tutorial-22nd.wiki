### 빈 등록

* @Bean; 메서드의 이름을 카멜케이스로 변경하여 Bean을 등록한다.

* @Component; 컴포넌트 스캔을 통해 Bean이 등록될 후보 클래스를 명시한다. 메서드가 아닌 클래스 단위에 붙인다. @Controller, @Configuration 내부에 @component 어노테이션이 존재한다.

* @Controller, @RestController; Controller를 명시하여 @RequestMapping과 같이 요청을 받는다. @Controller + @ResponseBody = @RestController이며, 그냥 @Controller는 view를 리턴한다.

* @ControllerAdvice, @RestControllerAdvice; @ExceptionHandler, @InitBinder, @ModelAttribute를 공유한다.
- 전역 예외 처리 및 공통 설정 적용
- @InitBinder; Controller에 들어오는 요청에 대한 추가 설정
- 주로 @ExceptionHandler와 관련된 처리를 한다.
- @RestControllerAdvice = @ControllerAdvice + @ResponseBody
* @Service; 비즈니스 로직 처리 계층
* @Repository; DB 관련 로직 처리
* @Configuration; @Bean 이 달린 메서드를 Bean으로 등록함(빈 정의가 목적)

### 요청
@Controller, @RestController 내부에서 사용됨

* @RequestMapping; URL 매핑, 아무것도 입력하지 않으면 모든 메서드에 대한 요청을 받는다.
- 클래스 레벨에도 적용 가능(url의 prefix 부분)
- @GetMapping, @PostMapping, @PutMapping, @PatchMapping, @DeleteMapping을 더 많이 사용함

* @RequestParam
- 쿼리 스트링, x-www-form-urlencoded에 관한 요청을 받음
- /hi?name= & age= ... 의 경우에 원래는 Param이 String으로 넘어오나, 별도의 설정 없이 스프링에서는 타입 변환해준다.
- 파라미터 없을 경우 예외 발생하지만, required=false 하면 예외 발생 없음

* @RequestBody
- Body 요청 처리, 일반적으로는 application/json 요청을 객체화 시켜준다.
- Map or Java 객체로 변환되며 (Jackson을 이용하기 문에)

```java
@PostMapping(value="/post")
public Map<String, Object> post(@RequestBody Map<String, Object> dto){
// 혹은 Map<String, Object>을 RequestDto로 받기도 함
```

* @RequestHeader
- 헤더 값을 전달받는다. 보통 토큰받을때 썼던 것 같다?.. 
```java
@GetMapping("/secure")
public String secureEndpoint(@RequestHeader("Authorization") String token) {
    return "Token: " + token;
}
```

* @PathVariable
- URL에 변수를 이용할 수 있게 한다.
```java
@RestController
@RequestMapping("/members")
public class MemberController {

    @GetMapping("/{memberId}")
    public String getMember(@PathVariable("memberId") String memberId) {
        return "요청한 멤버 ID: " + memberId;
    }
}
```

* @RequestPart
- multipart/form-data의 데이터를 받는다.
- MultipartFile multipartFile

* @ModelAttribute
- 요청으로부터 받은 값을 객체로 변환하여 주고, 그 객체를 Model에 담아준다. 
- 클라이언트 요청 값 → DTO 필드에 자동 매핑 → 해당 DTO를 Model에 담음 → 뷰 템플릿에서 사용 가능
```java
@Controller
public class UserController {

    @PostMapping("/register")
    public String register(@ModelAttribute UserForm form) {
        // form 객체 안에 name, age 값이 자동으로 들어옴
        System.out.println(form.getName() + ", " + form.getAge());
        return "success"; // 뷰 이름 리턴
    }
} // 뷰 템플릿에서 ${userForm.name} 으로 접근 가능
```
- RequestScope에 담긴다 → 요청 한 번 동안만 살아있다는 뜻 (새 요청이면 새로 생성됨).
- Forward 시 HttpServletRequest에서 꺼낼 수 있다 → Spring이 결국 request attribute로 저장하기 때문에 가능하다는 뜻.

### 응답
* @ResponseBody
- 응답을 할 때, Body에 데이터가 담긴다는 것을 명시
- 사용하지 않으면 파일의 주소로 인식하여, 파일자체를 반환

* @ResponseStatus; 응답을 할 때, 응답 코드를 설정
```java
@RestController
@RequestMapping("/users")
public class UserController {

    // 201 Created 반환
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User createUser(@RequestBody User user) {
        // 사용자 저장 로직
        return user; 
    }
}
```
- ResponseEntity라는 클래스를 리턴하는 경우에도, 응답코드를 설정가능하다.
- @ResponseStatus와 ResponseEntity가 동시에 있는 경우엔 ResponseEntity에 설정된 응답 코드가 적용

#### @Autowired
- 의존성을 주입해 주는 어노테이션이다. Spring에서 의존성을 주입하는 방법은 3가지가 있는데, 필드 주입, setter주입, 생성자 주입에서 사용된다.

```java
@RestController
public class FieldInjectionController {

    @Autowired
    private MyService myService; // 필드에 바로 주입

    @GetMapping("/field")
    public String getMessage() {
        return myService.getMessage();
    }
}

// setter 주입; 런타임에 변경가능해야하거나 선택적 의존성일때
@RestController
public class SetterInjectionController {

    private MyService myService;

    @Autowired
    public void setMyService(MyService myService) { // Setter 메서드에 주입
        this.myService = myService;
    }

    @GetMapping("/setter")
    public String getMessage() {
        return myService.getMessage();
    }
}

// 생성자 주입; 권장됨. 
@RestController
public class ConstructorInjectionController {

    private final MyService myService;

    @Autowired  // 생략 가능 (4.3 이후)
    public ConstructorInjectionController(MyService myService) {
        this.myService = myService;
    }

    @GetMapping("/constructor")
    public String getMessage() {
        return myService.getMessage();
    }
}
```

#### @ExceptionHandler
- 명시한 예외가 들어올 경우, 그에 대한 처리를 해주는 어노테이션

```java
// 컨트롤러 내부에서 예외처리 할 경우
@RestController
@RequestMapping("/members")
public class MemberController {

    @GetMapping("/{id}")
    public String getMember(@PathVariable("id") Long id) {
        if (id <= 0) {
            throw new IllegalArgumentException("ID는 0보다 커야 합니다.");
        }
        return "Member " + id;
    }

    // 같은 컨트롤러 안에서 IllegalArgumentException 처리
    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleIllegalArgument(IllegalArgumentException e) {
        return ResponseEntity
                .badRequest()
                .body("잘못된 요청: " + e.getMessage());
    }
}

// 전역 예외처리 할 경우
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleIllegalArgument(IllegalArgumentException e) {
        return ResponseEntity
                .badRequest()
                .body("전역 처리 - 잘못된 요청: " + e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneral(Exception e) {
        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("서버 오류 발생: " + e.getMessage());
    }
}
```

마지막으로 .. @Value는 .properties나 yml값을 담을 수 있다.