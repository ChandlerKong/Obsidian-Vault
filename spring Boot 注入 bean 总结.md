# spring Boot 注入 bean 总结

## 什么是 Spring 中的 Bean?

Spring 中的 Bean 就是被 Spring 集中管理的对象，可以理解为 Spring 中有一个 Map，key 是 Bean 的名称，value 是 Bean 的实例。

而 Bean 实例是我们封装好的具体对象，作为核心业务组件（controller、service、repository），对外提供具体业务的功能。

### Spring 的两个核心机制

**控制反转（IoC）** 和 **依赖注入（DI）** 都是针对于 Bean 来讲的：
- **控制反转**：就是将 Bean 的创建、销毁交给 Spring；
- **依赖注入**：则是当某个 Bean 依赖另一个 Bean 时，Spring 会自动将其注入。

Bean 是 Spring 的核心之一。在此之前，需要重复的、手动地创建 Bean 来实现具体功能。

交给 Spring 处理之后，创建、注入都由 Spring 完成。开发人员只需要告诉 Spring：
- 需要创建这个 Bean；
- 它需要什么依赖；

Spring 就会创建一个全局统一的 Bean，对外提供固有的、单一的功能。

而在此基础上，Spring 又引入了代理功能，实现功能增强，我们可以指定某些 Bean 需要特殊的功能，比如：
- 事务控制、
- 异常处理、
- 执行监控等…

这意味着，我们创建的 Bean 是无状态的，只实现具体的功能或提供具体的配置，其创建与增强都交由 Spring 容器统一管理。

## 常见问题解答

### Spring Boot 中的 Bean 是否单例？

**问题**：spring boot 中的 bean 是不是单例的，当多个 http 请求同一个url进来的时候是不是多个 bean 的执行任务

**答**：
大多数情况是单例的，可以使用 @Scope 指定  
- `@Scope("prototype")` 每次注入都会创建新实例（容器不缓存）
- `@Scope("request")` / `@Scope("session")` Spring MVC 或 Spring Web 应用中才支持，分别对应一次 HTTP 请求、一次用户会话创建一个 Bean

http 请求同一个url进来的时候是多个 bean 的执行任务
执行任务的概念是每个线程在执行任务，使用同一个 bean, 可以理解为每个线程把对应方法拿到自己的方法栈，使用自己线程内的参数变量独立执行互不影响

## 注入 Bean 的方式

### 1. 早期注入使用 XML 的方式

#### 阶段 1：指定具体实现类全路径（显式属性注入（手动））
```xml
<bean id="userService" class="com.example.UserServiceImpl"/>
<bean id="orderService" class="com.example.OrderService">
    <property name="userService" ref="userService"/>
</bean>
```

#### 阶段 2：引入 autowire 自动注入（自动），byName、byType 方式
byName 要求属性名和 Bean id 一致 （'id="userService"'）属性名 = userService，
byType 容器中同类型只能有一个）（XML 中配置的 class 仍然必须是具体实现类）

```xml
<bean id="userService" class="com.example.UserService"/>
<bean id="orderService" class="com.example.OrderService" autowire="byType"/>
```

所谓的 byType、byName指的是orderService中的属性注入通过byType 去容器中寻找然后注入，如果不显性写autowire的话就不会注入
autowire 的含义是：让 Spring 自动识别属性依赖并注入，无需显式 `<property>` 标签。

#### 通过构造器 、setter注入
```java
public interface UserService {
    void doSomething();
}

public class UserServiceImpl implements UserService {
    @Override
    public void doSomething() {
        System.out.println("UserServiceImpl doing something");
    }
}

public class OrderService {

    private UserService userService;

    // Setter 注入需要有 setter 方法
    public void setUserService(UserService userService) {
        this.userService = userService;
    }

    // 构造器注入
    public OrderService(UserService userService) {
        this.userService = userService;
    }

    public void process() {
        userService.doSomething();
    }
}
```

```xml
<!-- Spring XML 配置文件示例 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
         http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- UserService 实现类 -->
    <bean id="userService" class="com.example.UserServiceImpl"/>

    <!-- 1. Setter 注入 -->
    <bean id="orderServiceSetter" class="com.example.OrderService">
        <!-- 调用 setUserService 注入 userService -->
        <property name="userService" ref="userService"/>
    </bean>

    <!-- 2. 构造器注入 -->
    <bean id="orderServiceConstructor" class="com.example.OrderService">
        <!-- 通过构造器注入 userService -->
        <constructor-arg ref="userService"/>
    </bean>

</beans>
```

### 2. 开启注解注入

#### @Autowired
Spring 官方提供的注解
- 用于在 构造器、字段、setter方法、任意方法 上标注依赖注入点
- Spring 会自动在容器中查找匹配的 Bean 并注入进来
- 默认是按类型注入（byType）
目前最常用、接触最多的

##### 1. 字段注入（最常见，但不推荐）
```java
@Autowired
private UserService userService;
```

**为什么不推荐？**
官方说：
- 难以 mock 注入依赖
- IDE/人都看不出来有依赖
- 可读性差
- 循环依赖风险
- 无法加 final

我理解：
1. 循环依赖问题不能尽早暴漏出来==》不利于开发的严谨性（Spring Boot 2.6.0之后需要手动开启）
2. 不适用 final 修饰，没有严格要求字段是不可变的
3. 可读性与依赖关系、单元测试影响不大
4. 单元测试可以通过@Mock 解决影响不大

##### 2. Setter 注入（不常用 不做深入分析）
```java
@Service
public class OrderService {
    private UserService userService;

    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```

##### 3. 构造器注入（官方推荐）（spring boot 1.4.0+ 可以省略 @Autowired）
```java
@Service
public class OrderService {
    private final UserService userService;

    @Autowired  // Spring 4.3+ 可以省略
    public OrderService(UserService userService) {
        this.userService = userService;
    }
}
```

**优点**：
1. final 修饰，严格要求字段是不可变的，无法修改
2. 循环依赖问题在程序启动时就暴漏出来
3. 可以搭配@RequiredArgsConstructor注解不写构造器方法自动生成

#####  **问题**：

###### 1. 多个实现如何处理
```java
public interface UserService { }

@Service("userServiceImpl1")
public class UserServiceImpl1 implements UserService {}

@Service("userServiceImpl2")
public class UserServiceImpl2 implements UserService {}

注入：
@Autowired
private UserService userService;

报错：
NoUniqueBeanDefinitionException: expected single matching bean but found 2
```

**解决**：

**方法一**：@Qualifier("beanName")
```java
@Autowired
@Qualifier("userServiceImpl1")
private UserService userService;
```

**方法二**：用 @Primary 标注某一个实现类为默认
```java
@Primary
@Service
public class UserServiceImpl1 implements UserService { }
```

注意：使用构造器注入不能在使用 @RequiredArgsConstructor ==》 需要自己写构造器并在参数上加注解

###### 2. required 默认是 true
1. 要求容器内必须有实现
2. 为 false ==> 容器内没有的话自动赋值为 null
```java
@Service
public class OrderService {

    private final UserService userService;

    @Autowired
    public OrderService(@Autowired(required = false) UserService userService) {
        this.userService = userService;
    }
}
```

用的不多 ==》 多参数时官方更推荐使用Optional<>
```java
public OrderService(Optional<UserService> userService,
                Optional<OrderRepository> orderRepository) {
    this.userService = userService.orElse(null);
    this.orderRepository = orderRepository.orElse(null);
}
```

***！！！*** 多个实现类 ==》 Spring 默认按 byType（类型）注入时才会要求只有一个实现类 

#### @Resource
JDK 提供的标准注解，位于 javax.annotation.Resource，在 Spring 中也能使用
1. 默认按 名称（byName） 注入，先根据字段名找 bean
2. 如果找不到，再按 类型（byType） 注入，类型必须唯一，否则报错
3. 不支持 required = false，找不到 bean 就直接抛异常（默认必须注入成功）
4. 支持字段注入、setter 注入，不支持构造器注入

**注入优先顺序**：
1. 优先根据 name 找 Bean
   - 明确指定：@Resource(name = "userServiceImpl1")
   - 未指定：@Resource 默认使用字段名（如 userService）
2. 如果找不到，再根据类型找（byType）
3. 如果找到多个类型匹配，直接抛异常

#### @Inject（几乎没用过）
Java 注解，但 Spring 对它提供了完全兼容
1. 与@Autowired功能几乎一致 
2. 不支持 required = false
3. @Qualifier 需要替换为@Named (javax.inject.Named)

## 使用技巧

### 1. 循环依赖问题

#### Spring Boot 2.6.0 开始默认禁用循环依赖
Spring Boot 2.6.0 开始默认禁用循环依赖（字段注入、setter 注入 还是 构造器注入，都不再自动支持循环依赖）

**启用循环依赖**：
```yaml
spring:
    main:
        allow-circular-references: true
```

#### 解决办法：

##### 1. 中间类解耦
```java
@Component
public class Mediator {
    @Autowired
    private A a;
    @Autowired
    private B b;

    public void handle() {
        a.doA();
        b.doB();
    }
}
```

##### 2. @Lazy 延迟注入

##### 3. SpringUtils.getBean(clazz)

##### 4. ApplicationEventPublisher （回头详细了解一下 没用过）
```java
@Service
public class UserService {
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    public void processUser() {
        // 处理用户逻辑
        eventPublisher.publishEvent(new UserProcessedEvent(userData));
    }
}

@Service
public class OrderService {
    @EventListener
    public void handleUserProcessed(UserProcessedEvent event) {
        // 处理订单逻辑
    }
}
```

### 2. 使用技巧

#### 1. 使用 static 关键字注入
看过同事代码 使用 static 关键字注入（只能使用 set 注入）， 静态方法可以使用（不推荐）：
```java
@Component
public class DemoService {

    private static UserService userService;

    @Autowired
    public void setUserService(UserService userService) {
        DemoService.userService = userService;
    }

    public static void doSomething() {
        userService.doIt(); // ✅ 可以用了
    }
}
```

#### 2. 注入字段可以当做方法参数使用
工具类或静态类中不能注入字段时
```java
public void doSomething(RedisTemplate<String, Object> redisTemplate) {
    redisTemplate.opsForValue().get("key");
}
```

#### 3. 按条件选择 Bean：@Primary / @Profile / @Conditional

##### @Primary：多个实现类中，设置优先注入
```java
@Primary
@Service
public class UserServiceImpl1 implements UserService {}
```

##### @Profile：环境隔离加载
```java
@Profile("dev")
@Service
public class DevUserService implements UserService {}

@Profile("prod")
@Service
public class ProdUserService implements UserService {}
```