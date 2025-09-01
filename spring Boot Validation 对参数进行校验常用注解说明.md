
⚠️  只分析常用注解
## 一、常用注解说明（按类型分类）

### 1 通用类型注解
| 注解名             | 作用                    | 适用对象                                                                       |
| --------------- | --------------------- | -------------------------------------------------------------------------- |
| **`@NotNull`**  | 不能为 null              | 所有引用类型                                                                     |
| **`@NotEmpty`** | 非 null 且非空（集合、数组、字符串） | 支持 size/length 概念的容器类型或字符串（String  Collection  List Map  Array (String[])） |
| **`@NotBlank`** | 非 null、非空白字符（仅限字符串）   | 仅适用于 String 对象                                                             |
#### 1.1 同时作用于 String 属性时
	@NotEmpty 不做空字符串检查  "   " ✅  "" ❌    
	@NotBlank 做空字符串检查  "   " ❌ "" ❌ 
#### 1.2 @NotNull 和 @NotEmpty **同时作用于 List、Map、数组**
	@NotEmpty 会检查元素 Size 是否大于 0
#### 1.3 作用于 List 时子元素的检查
	当出现下列代码时需要注意：
``` java
@NotEmpty(message = "服务信息不能为空")  
private List<AddOrderServiceDTO> serviceDTOS;
```
	a. 如果入参为[null,null,null] 可以通过校验，可以结合NotNull 使用即可通过校验：
	
``` java
private List<@NotNull(message = "子元素不能为null")AddOrderServiceDTO> serviceDTOS;
```

	b. 如果入参为[{},{},{}] 使用上述写法也可以通过校验，{}区分与 null ， 会创建一个对象但是对应对象属性内部全部是 null,需要靠AddOrderServiceDTO 内部校验注解，组合使用如下：
``` java
@Valid  
@NotEmpty(message = "服务信息不能为空")  
private List<@NotNull(message = "子元素不能为null")AddOrderServiceDTO> serviceDTOS;
```
	

### 2 数值类注解
| 注解                              | 作用       |
| ------------------------------- | -------- |
| **`@Min(value)`**               | 最小值（含）   |
| **`@Max(value)`**               | 最大值（含）   |
| `@DecimalMin` / `@DecimalMax`   | 精确控制小数边界 |
| `@Positive` / `@PositiveOrZero` | 正数       |
| `@Negative` / `@NegativeOrZero` | 负数       |
#### 2.1  @Min  @Max 可以直接作用于 int/long 不必非是 Integer包装类型
``` java
@Min(value = 1, message = "数量不能小于1")
private Integer quantity;
```
	
	
	a. 当作用于Integer**（包装类型）**时 需要结合@NotNull 使用，如果直接
		@Min(1)
		private Integer age;
		当传入对象{"a": null}, 会直接跳过检查

### 3 字符串格式校验
| 注解                             | 作用              |
| ------------------------------ | --------------- |
| **`@Size(min, max)`**          | 长度范围（字符串、集合、数组） |
| `@Email`                       | 邮箱格式            |
| **`@Pattern(regexp)`**         | 自定义正则           |
| `@Length`（Hibernate Validator） | 指定长度            |

### 4 日期时间校验
| 注解                                    | 作用         |
| ------------------------------------- | ---------- |
| `@Future` / `@Past`                   | 时间必须是未来/过去 |
| `@FutureOrPresent` / `@PastOrPresent` | 包含当前时间     |

## 二、使用断言校验联动关系逻辑
1. @AssertTrue用于标注**返回布尔值为 true 的方法**，返回结果为 true 时校验通过（@AssertFalse 同理）
2. 使用示例
```java
public class InputDTO {

    private Integer type;

    private Integer value;

    @AssertTrue(message = "当类型为1时，value 必须为正数")
    public boolean isValidValueForType() {
        return type == null || type != 1 || (value != null && value > 0);
    }
}
```

## 三、自定义注解（代码示例）
### 创建注解
```java
import jakarta.validation.Constraint;  
import jakarta.validation.Payload;  
  
import java.lang.annotation.ElementType;  
import java.lang.annotation.Retention;  
import java.lang.annotation.RetentionPolicy;  
import java.lang.annotation.Target;  
  
@Constraint(validatedBy = DateTimeFormatValidator.class)  
@Target({ ElementType.FIELD })  
@Retention(RetentionPolicy.RUNTIME)  
public @interface ValidDateTimeFormat {  
    String message() default "Invalid date format";  
    String pattern() default "yyyy-MM-dd HH:mm:ss"; // 添加 pattern 属性  
    Class<?>[] groups() default {};  
    Class<? extends Payload>[] payload() default {};  
}
```
### 编写校验实现逻辑
```java
import jakarta.validation.ConstraintValidator;  
import jakarta.validation.ConstraintValidatorContext;  
  
import java.text.ParseException;  
import java.text.SimpleDateFormat;  
  
public class DateTimeFormatValidator implements ConstraintValidator<ValidDateTimeFormat, String> {  
  
    private String datePattern;  
  
    @Override  
    public void initialize(ValidDateTimeFormat constraintAnnotation) {  
        this.datePattern = constraintAnnotation.pattern(); // 获取自定义的时间格式  
    }  
  
    @Override  
    public boolean isValid(String value, ConstraintValidatorContext context) {  
        if (value == null || value.isEmpty()) {  
            return true; // null 或空值是有效的  
        }  
        SimpleDateFormat sdf = new SimpleDateFormat(datePattern);  
        sdf.setLenient(false);  
        try {  
            sdf.parse(value);  
        } catch (ParseException e) {  
            return false;  
        }  
        return true;  
    }  
}
```
### 配合使用示例
```java
@ValidDateTimeFormat(message = "日期时间格式不正确")
private String createTimeStart;

@ValidDateTimeFormat(message = "日期时间格式不正确",pattern = "yyyy-MM-dd")  
private String completeTimeBegin;
```