# spring Boot 参数注入方式

---

## 1. @Value 注解（最基础的方式）

适用于：请求参数、配置文件、环境变量、系统属性等单个参数注入
注意事项：
1. 基本类型无默认值必须配置

### 配置示例

```yaml
demo:
  name: 大哥
  age: 30
  enabled: true
  tags: java,spring,starter
  threshold: 0.75
  clazz: java.lang.String
```

### 代码示例

```java
import org.springframework.stereotype.Component;

@Component("valueHelper")
public class ValueHelper {
    public String getMessage() {
        return "来自 Bean 的信息";
    }
}
```

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.annotation.PostConstruct;
import java.util.List;

@Component
public class ValueDemoBean {

    // 1. 基本类型
    @Value("${demo.name}")
    private String name;

    @Value("${demo.age}")
    private int age;

    @Value("${demo.enabled}")
    private boolean enabled;

    @Value("${demo.threshold}")
    private double threshold;

    // 2. 默认值
    @Value("${demo.missing:默认值}")
    private String withDefault;

    // 3. SpEL 表达式（常量、运算）
    @Value("#{2 * 3}")
    private int expressionResult;

    @Value("#{T(Math).PI}")
    private double pi;

    @Value("#{T(Math).random()}")
    private double random;

    // 4. 读取 Environment 属性
    @Value("#{environment['server.port']}")
    private int serverPort;

    // 5. List 分割
    @Value("#{'${demo.tags}'.split(',')}")
    private List<String> tags;

    // 6. 注入 class 类型
    @Value("${demo.clazz}")
    private Class<?> clazz;

    // 7. 注入其他 Bean 方法调用
    @Value("#{valueHelper.getMessage()}")
    private String beanMessage;

    // 8. 注入其他 Bean （不推荐开发中使用，只是能这么用）
    @Value("#{valueHelper}")
    private ValueHelper valueHelper;

    @PostConstruct
    public void printAll() {
        System.out.println("=== @Value Demo Bean ===");
        System.out.println("name = " + name);
        System.out.println("age = " + age);
        System.out.println("enabled = " + enabled);
        System.out.println("threshold = " + threshold);
        System.out.println("withDefault = " + withDefault);
        System.out.println("expressionResult = " + expressionResult);
        System.out.println("pi = " + pi);
        System.out.println("random = " + random);
        System.out.println("serverPort = " + serverPort);
        System.out.println("tags = " + tags);
        System.out.println("clazz = " + clazz.getName());
        System.out.println("beanMessage = " + beanMessage);
        System.out.println("beanMessage01 = " + valueHelper.getMessage());
        System.out.println("=========================");
    }
}
```

---

## 2. @ConfigurationProperties

适用于：
批量注入配置文件中的属性，

注意：
1. 支持@Validated 注解进行参数校验
2. 支持属性嵌套注入
3. 支持 List 和 Map 类型注入
4. 注入 List 时要使用 “-” 分割
5. 注入 Map 时要使用 “key:value” 分割
6. 注入对象时要使用 “对象名.属性名” 分割
7. map与 Object 注入时 yml 配置写法相同，map 适用于属性不确定的实况，且 Object 类支持@Validated校验
8. 推荐将配置类声明为 final 类型 + 提供只读访问

注入方式
1. 使用@Component + @ConfigurationProperties （业务中使用）
2. 使用@EnableConfigurationProperties + @ConfigurationProperties （框架中使用、业务中使用）

### 配置示例

```yaml
demo:
  name: 大哥
  age: 30
  tags:
    - java
    - spring
  metadata:
    team: backend
    level: p5
  address:
    city: 大连
    zip: 116000

user:
  enabled: true
  roles:
    - admin
    - user
```

### 代码示例

#### 方式一：@Component + @ConfigurationProperties

```java
import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;
import org.springframework.validation.annotation.Validated;

import javax.validation.Valid;
import javax.validation.constraints.Min;
import javax.validation.constraints.NotBlank;
import java.util.List;
import java.util.Map;

@Data
@Component
@Validated
@ConfigurationProperties(prefix = "demo")
public class DemoProperties {

    @NotBlank
    private String name;

    @Min(18)
    private int age;

    private List<String> tags;

    private Map<String, String> metadata;

    @Valid
    private Address address;

    @Data
    public static class Address {
        @NotBlank
        private String city;

        private String zip;
    }
}
```

#### 方式二：@EnableConfigurationProperties + @ConfigurationProperties

```java
import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

import java.util.List;

@Data
@Validated
@ConfigurationProperties(prefix = "user")
public class UserProperties {
    private boolean enabled;
    private List<String> roles;
}

import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableConfigurationProperties(UserProperties.class)
public class AppConfig {
}
// 或者直接在启动类标记  @EnableConfigurationProperties(UserProperties.class)
```

注意：
1. @Configuration 标记 Spring 配置类然后使用 @EnableConfigurationProperties 注解启动自动配置

---

## 3. @Configuration + @Bean 参数注入

使用场景：
1. 一般搭配 @ConfigurationProperties 使用，将配置文件的数据绑定到一个java Bean 实例上，然后注册为 Spring 容器中的 Bean
2. 一般@Configuration + @Bean注入的是功能性 bean,而@EnableConfigurationProperties + @ConfigurationProperties注入的是配置类
### 配置示例
（与上述@EnableConfigurationProperties + @ConfigurationProperties 效果一致）
```yaml
app:
  name: demo-app
  version: 1.0.0
  features:
    - featureA
    - featureB
  settings:
    timeout: 5000
    enabled: true
```

### 代码示例

```java
@Data
public class AppProperties {
    private String name;
    private String version;
    private List<String> features;
    private Map<String, Object> settings;
}

@Configuration
public class AppConfig {

    @Bean
    @ConfigurationProperties(prefix = "app")
    public AppProperties appProperties() {
        return new AppProperties();
    }
}
```

#### @Bean场景举例

```java
// RestTemplate 配置
@Configuration
public class RestTemplateConfig {
    @Bean
    public RestTemplate restTemplate(ClientHttpRequestFactory factory) {
        return new RestTemplate(factory);
    }

    @Bean
    public ClientHttpRequestFactory simpleClientHttpRequestFactory(){
        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setReadTimeout(20000);
        factory.setConnectTimeout(20000);
        return factory;
    }
}

// Redis 配置
@Configuration
public class RedisConfig {
    @Bean
    public RedisTemplate<String, Object> redisTemplate(LettuceConnectionFactory lettuceConnectionFactory) {
        // 设置序列化
        final Jackson2JsonRedisSerializer<Object> jackson2JsonRedisSerializer = new Jackson2JsonRedisSerializer<Object>(Object.class);
        // 配置redisTemplate
        final RedisTemplate<String, Object> redisTemplate = new RedisTemplate<>();
        final RedisSerializer<?> stringSerializer = new StringRedisSerializer();
        redisTemplate.setConnectionFactory(lettuceConnectionFactory);
        redisTemplate.setKeySerializer(stringSerializer);
        redisTemplate.setValueSerializer(jackson2JsonRedisSerializer);
        redisTemplate.setHashKeySerializer(stringSerializer);
        redisTemplate.setHashValueSerializer(jackson2JsonRedisSerializer);
        redisTemplate.afterPropertiesSet();
        return redisTemplate;
    }
}
```

---

## 4. 使用 Environment 手动读取配置

（使用场景较少、暂时不深研究）（没有具体使用过）
1. 相较于@Value 使用更加灵活，@value 是静态注入，而Environment可以在代码的任意位置获取当前的数据变量
2. Environment 也可用于读取系统环境变量、JVM 参数、当前激活 profile 等

### 配置示例

```yaml
spring:
  datasource:
    ds1:
      url: jdbc:mysql://localhost:3306/db1
      username: user1
      password: pass1
      driver-class-name: com.mysql.cj.jdbc.Driver
    ds2:
      url: jdbc:mysql://localhost:3306/db2
      username: user2
      password: pass2
      driver-class-name: com.mysql.cj.jdbc.Driver
```

### 代码示例

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.env.Environment;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.stereotype.Component;

import javax.sql.DataSource;

@Component
public class DynamicDataSourceProvider {

    @Autowired
    private Environment environment;

    public DataSource getDataSource(String dataSourceName) {
        String prefix = "spring.datasource." + dataSourceName + ".";
        String url = environment.getProperty(prefix + "url");
        String username = environment.getProperty(prefix + "username");
        String password = environment.getProperty(prefix + "password");
        String driverClassName = environment.getProperty(prefix + "driver-class-name");

        DriverManagerDataSource dataSource = new DriverManagerDataSource();
        dataSource.setUrl(url);
        dataSource.setUsername(username);
        dataSource.setPassword(password);
        dataSource.setDriverClassName(driverClassName);

        return dataSource;
    }
}
```

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import javax.sql.DataSource;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.Statement;

@Service
public class MyService {

    @Autowired
    private DynamicDataSourceProvider dataSourceProvider;

    public void queryFromDataSource(String dataSourceName) throws Exception {
        DataSource dataSource = dataSourceProvider.getDataSource(dataSourceName);
        try (Connection conn = dataSource.getConnection();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery("SELECT NOW()")) {
            while (rs.next()) {
                System.out.println("当前时间：" + rs.getString(1));
            }
        }
    }
}
```

// 比如在 Controller 或测试类中调用
myService.queryFromDataSource("ds1");
myService.queryFromDataSource("ds2");