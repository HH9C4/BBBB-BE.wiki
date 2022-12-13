## ✨ Validation Logic
붐비붐비 프로젝트는 서울시 25개의 구 기반 커뮤니티이기 때문에 게시글 작성요청이나 조회요청, 검색 요청시 구 이름을 받는다. 카테고리또한 공유/질문/일상/맛집 네 가지로 고정되어 있으며 필수 선택이기 때문에 항상 고정된 값이 들어온다. 

값이 올바르게 들어왔는지 검사하는 로직이 필요한지, 필요하다면 어떻게 검증하면 좋을지 고민하였다.

## ✨ Validating Gu
구와 카테고리, 최신순 좋아요순을 구분하는 sort까지 모두 검증이 필요하다고 판단하여 검증 로직을 짰다.

먼저 구의 경우 DB에 Gu라는 table로 구 컬럼을 가지고 있기 때문에 repository에서 꺼내와 검증하는 것으로 구현하였다.

추후 구가 늘어나거나 변경되어도 db에 row를 추가/삭제하는 것만으로도 validation을 동일하게 진행할 수 있다.
```java
    private void validateGu(String guName) {
        List<Gu> guList = guRepository.findAll();
        for(Gu gu : guList){
            if(gu.getGuName().equals(guName)){
                return;
            }
        }
        throw new CustomException(ErrorCode.NotFoundGu);
    }
```

## ✨ Validating Category & Sort
category와 sort의 경우 Enum으로 관리하여 Enum 검증 어노테이션을 만들어 validation을 진행하였다.

```java
@NoArgsConstructor
public enum CategoryEnum {
    ALL, 공유, 질문, 맛집, 일상
}
```
```java
public enum SortEnum {
    HOT, NEW
}
```
```java
@Constraint(validatedBy = EnumValidator.class)
@Target({ElementType.METHOD, ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidEnum {
    String message() default "잘못된 요청입니다.";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
    Class<? extends java.lang.Enum<?>> enumClass();

    boolean ignoreCase() default false;
}
```
```java
public class EnumValidator implements ConstraintValidator<ValidEnum, String> {
    private ValidEnum annotation;

    @Override
    public void initialize(ValidEnum constraintAnnotation) {
        this.annotation = constraintAnnotation;
    }

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        boolean result = false;
        Object[] enumValues = this.annotation.enumClass().getEnumConstants();
        if (enumValues != null) {
            for (Object enumValue : enumValues) {
                if (value.equalsIgnoreCase(enumValue.toString()) || (this.annotation.ignoreCase() && value.equalsIgnoreCase(enumValue.toString()))) {
                    result = true;
                    break;
                }
            }
        }
        return result;
    }
}
```
