
## 메타 어노테이션 정리

### 1. @Retention  
- 어노테이션의 **유지 기간**을 정의  
- `RetentionPolicy` 옵션  

| 옵션 | 설명 |
|------|------|
| **SOURCE** | 소스 코드에만 존재, 컴파일하면 제거됨 |
| **CLASS** | 컴파일된 클래스 파일까지는 남아있지만, JVM 실행 시에는 사라짐 |
| **RUNTIME** | 런타임 시에도 JVM이 참조 가능 → 리플렉션으로 읽을 수 있음 |

---

### 2. @Target  
- 어노테이션을 적용할 **대상(위치)** 지정  

| 옵션 | 적용 위치 |
|------|-----------|
| **PACKAGE** | 패키지 선언 |
| **TYPE** | 클래스, 인터페이스, enum 등 타입 선언 |
| **ANNOTATION_TYPE** | 어노테이션 타입 선언 |
| **CONSTRUCTOR** | 생성자 선언 |
| **FIELD** | 멤버 변수 선언 |
| **LOCAL_VARIABLE** | 지역 변수 선언 |
| **METHOD** | 메서드 선언 |
| **PARAMETER** | 메서드 전달인자 |
| **TYPE_PARAMETER** | 제네릭 타입 매개변수 |
| **TYPE_USE** | 타입 선언(예: `List<@NotNull String>`) |

---

### 3. 그 외 메타 어노테이션  

| 어노테이션 | 설명 |
|------------|------|
| **@Documented** | Javadoc에 어노테이션 정보 포함 |
| **@Inherited** | 부모 클래스의 어노테이션을 자식 클래스가 상속 가능 |
| **@Repeatable** | 하나의 선언부에 같은 어노테이션을 여러 번 적용 가능 (Java 8+) |
| **@Constraint** | validation을 커스텀 어노테이션을 통해 할 수 있게 함 |
---

- @Constraint(validatedBy = CategoriesExistValidator.class)는
-- Validator 클래스를 통해 커스텀 어노테이션이 붙은 대상을 검증한다.

```java
@Component
@RequiredArgsConstructor
public class CategoriesExistValidator implements ConstraintValidator<ExistCategories, List<Long>> {

    private final FoodCategoryRepository foodCategoryRepository;

    @Override
    public void initialize(ExistCategories constraintAnnotation) {
        ConstraintValidator.super.initialize(constraintAnnotation);
    }

    @Override
    public boolean isValid(List<Long> values, ConstraintValidatorContext context) {
        boolean isValid = values.stream()
                .allMatch(value -> foodCategoryRepository.existsById(value));

        if (!isValid) {
            context.disableDefaultConstraintViolation();
            context.buildConstraintViolationWithTemplate(ErrorStatus.FOOD_CATEGORY_NOT_FOUND.toString()).addConstraintViolation();
        }

        return isValid;
        // List<Long>의 값을 가진 카테고리가 모두 DB에 있는지를 확인함
    }
}

// 근데 이코드는 repository에 접근하므로 service단에서 접근하도록 수정해야함.
```

1. Controller에서 클라이언트가 넘겨준 HTTP RequestBody의 데이터를 DTO로 변환함
2. 그 과정에서 @ExistCategories가 동작
3. Validator에서 isValid의 false 값을 확인하고 `ConstraintViolationException` 를 발생
4. @Valid(컨트롤러의 Request Body 부분)가 있으므로 `ConstraintViolationException` 가 곧바로 전달되지 않음
5. @Valid입장에서 역시나 검증이 실패 한 것을 감지하여 `MethodArgumentNotValidException` 생성
6. 최종적으로 ExceptionAdvice가 감지 후 응답 생성

- 단, Request Body부분이 아니라 PathVariable에 붙였다면 @Valid 안타고 ConstraintViolationException이 전달됨. 