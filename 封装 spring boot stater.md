# 学习封装一个完整的 Spring Boot Starter

心里大概知道怎么做，但是项目没有实际需求一直没有机会做
通过这个了解：
1. 封装流程
2. 注意事项  
3. 如何引用

## 一、Spring Boot 自定义线程池 Starter

### 1. 线程池配置注入
- 支持通过配置文件注入线程池参数

### 2. 条件注入线程池
- 支持通过 `@ConditionalOnProperty` 控制是否加载线程池

### 3. 提供默认线程池 Bean
- 支持通过 `@ConditionalOnMissingBean` 提供默认实现

### 4. 可选依赖注入
- 支持依赖如 Actuator 时才加载线程池监控（通过 `@ConditionalOnClass`）

### 5. 查看线程池状态
- 提供一个用于获取线程池状态的接口（监控线程池核心参数）

### 6. 与 provided 对比，使用 optional 依赖管理
- 保证 starter 最小依赖，避免依赖污染

## 二、实现步骤

1. 创建 Starter 项目结构
2. 创建 `ThreadPoolProperties` 类，绑定配置参数（如核心线程数、队列容量等）
3. 创建 `ThreadPoolAutoConfiguration` 配置类，并通过 `@ConditionalOnProperty` 控制加载开关
4. 使用 `@ConfigurationProperties` + `@Bean` 将配置类注入 Spring
5. 注入 `ThreadPoolExecutor` Bean，设置为 `@ConditionalOnMissingBean`，可被业务覆盖
6. 提供一个 `ThreadPoolMonitorEndpoint` 类暴露当前线程池运行状态
7. 使用 `@ConditionalOnClass`，如检测到 Spring Actuator 时自动注入监控功能
8. 在 starter 模块的 `pom.xml` 中使用 `optional=true` 引入可选依赖，比如 actuator、lombok
9. 编写 `META-INF/spring.factories` 注册自动配置类，兼容 Spring Boot 自动装配机制
10. 编写示例项目 demo-app 引入 starter，验证注入、开关控制、监控等功能

## 三、注意事项

### 1. @ConfigurationProperties
- 一定要有 `@EnableConfigurationProperties` 或在 `@Bean` 上使用

### 2. @ConditionalOnProperty
- 加 `matchIfMissing = true/false` 控制默认行为，防止误加载

### 3. @ConditionalOnMissingBean
- 避免 starter 注入默认实现干扰用户定义的 Bean

### 4. @ConditionalOnClass
- 用于判断可选依赖是否存在，如 actuator 或其他监控库

### 5. 可选依赖 optional
- 在 `pom.xml` 中设置 `<optional>true</optional>` 避免对用户项目造成强依赖

### 6. 提供状态监控接口
- 可以用 actuator 的 endpoint，也可以自定义 controller 曝露状态

### 7. 与 provided 的区别
- optional 只影响依赖传递，不影响加载行为，比 provided 更适用于 starter 模块

## 四、具体实现（附代码）

### 项目结构
```
threadpool-spring-boot-starter
├── src
│   └── main
│       └── java
│           └── com.example.threadpool
│               ├── config
│               │   └── ThreadPoolAutoConfiguration.java
│               ├── properties
│               │   └── ThreadPoolProperties.java
│               ├── monitor
│               │   └── ThreadPoolEndpoint.java
│               └── util
│                   └── ThreadPoolUtil.java
├── resources
│   └── META-INF
│       └── spring.factories
└── pom.xml
```

### 1. pom 文件

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">

  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>threadpool-spring-boot-starter</artifactId>
  <version>1.0.0</version>
  <packaging>jar</packaging>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.7.12</version>
    <relativePath/>
  </parent>

  <name>threadpool-spring-boot-starter</name>
  <description>自定义线程池 Spring Boot Starter</description>

  <properties>
    <java.version>1.8</java.version>
  </properties>

  <dependencies>
    <!-- Spring Boot 自动配置 -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-autoconfigure</artifactId>
    </dependency>

    <!-- 配置处理器，提供编译时配置提示 -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-configuration-processor</artifactId>
      <optional>true</optional>
    </dependency>

    <!-- Spring Boot Actuator（可选） -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
      <optional>true</optional>
    </dependency>

    <!-- Lombok（可选） -->
    <dependency>
      <groupId>org.projectlombok</groupId>
      <artifactId>lombok</artifactId>
      <optional>true</optional>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <!-- 编译插件 -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.8.1</version>
        <configuration>
          <source>1.8</source>
          <target>1.8</target>
        </configuration>
      </plugin>
    </plugins>
  </build>

</project>
```

### 2. 实现代码

#### ThreadPoolAutoConfiguration.java
```java
package com.example.threadpool.config;

import com.example.threadpool.properties.ThreadPoolProperties;
import org.springframework.boot.autoconfigure.condition.*;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.*;

@Configuration
@ConditionalOnClass(Executor.class)
@EnableConfigurationProperties(ThreadPoolProperties.class)
@ConditionalOnProperty(prefix = "threadpool", name = "enabled", havingValue = "true", matchIfMissing = true)
public class ThreadPoolAutoConfiguration {

    /**
     * 默认线程池，允许用户通过自定义 Bean 覆盖
     */
    @Bean
    @ConditionalOnMissingBean(name = "customThreadPoolExecutor")
    public ThreadPoolExecutor customThreadPoolExecutor(ThreadPoolProperties properties) {
        return new ThreadPoolExecutor(
                properties.getCorePoolSize(),
                properties.getMaxPoolSize(),
                properties.getKeepAliveSeconds(),
                TimeUnit.SECONDS,
                new LinkedBlockingQueue<>(properties.getQueueCapacity()),
                new ThreadFactory() {
                    private final ThreadFactory defaultFactory = Executors.defaultThreadFactory();
                    private int count = 1;

                    @Override
                    public Thread newThread(Runnable r) {
                        Thread thread = defaultFactory.newThread(r);
                        thread.setName(properties.getThreadNamePrefix() + count++);
                        return thread;
                    }
                },
                new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

#### ThreadPoolEndpoint.java
```java
package com.example.threadpool.monitor;

import com.example.threadpool.util.ThreadPoolUtil;
import org.springframework.boot.actuate.endpoint.annotation.*;
import org.springframework.stereotype.Component;

import javax.annotation.Resource;
import java.util.concurrent.ThreadPoolExecutor;

@Component
@Endpoint(id = "threadpool")
public class ThreadPoolEndpoint {

    @Resource(name = "customThreadPoolExecutor")
    private ThreadPoolExecutor executor;

    @ReadOperation
    public String threadPoolStatus() {
        return ThreadPoolUtil.getThreadPoolStatus(executor);
    }
}
```

#### ThreadPoolProperties.java
```java
package com.example.threadpool.properties;

import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;

@Data
@ConfigurationProperties(prefix = "threadpool")
public class ThreadPoolProperties {

    /**
     * 是否启用线程池（默认启用）
     */
    private boolean enabled = true;

    /**
     * 核心线程数
     */
    private int corePoolSize = 5;

    /**
     * 最大线程数
     */
    private int maxPoolSize = 10;

    /**
     * 队列容量
     */
    private int queueCapacity = 100;

    /**
     * 空闲线程最大存活时间（秒）
     */
    private int keepAliveSeconds = 60;

    /**
     * 线程名前缀
     */
    private String threadNamePrefix = "custom-threadpool-";
}
```

#### ThreadPoolUtil.java
```java
package com.example.threadpool.util;

import java.util.concurrent.ThreadPoolExecutor;

public class ThreadPoolUtil {

    public static String getThreadPoolStatus(ThreadPoolExecutor executor) {
        if (executor == null) return "ThreadPoolExecutor is null";

        return String.format("ActiveCount=%d, PoolSize=%d, CorePoolSize=%d, MaxPoolSize=%d, QueueSize=%d, CompletedTaskCount=%d",
                executor.getActiveCount(),
                executor.getPoolSize(),
                executor.getCorePoolSize(),
                executor.getMaximumPoolSize(),
                executor.getQueue().size(),
                executor.getCompletedTaskCount()
        );
    }
}
```

### 3. 打包
```bash
mvn clean install
```

### 4. 引入对应项目
可以打包放到对应自己的本地仓库或者私有 mvn 仓库
为了方便测试 我这里直接打包好 jar 放到 resources/lib 目录下了

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>custom-threadpool-spring-boot-starter</artifactId>
    <version>1.0.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/src/main/resources/lib/threadpool-spring-boot-starter-1.0.0.jar</systemPath>
</dependency>
```

### 5. 对应pom 应该引入对应jar 需要依赖
```xml
（其他的项目都有，这里只拿这个举例）
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
    <optional>true</optional>
</dependency>
```

### 6. 配置文件示例

#### 6.1 线程池配置
```yaml
# application.yml
threadpool:
  enabled: true
  core-pool-size: 5
  max-pool-size: 10
  queue-capacity: 100
  keep-alive-seconds: 60
  thread-name-prefix: "custom-threadpool-"
```

#### 6.2 Actuator 配置（用于监控）
```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```

### 7. spring.factories 自动装配配置

在 `src/main/resources/META-INF/spring.factories` 文件中添加：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.threadpool.config.ThreadPoolAutoConfiguration
```

这样 Spring Boot 启动时会自动加载我们的配置类，无需手动扫描包。

### 8. 编写测试类
```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.concurrent.ThreadPoolExecutor;

// 直接注入使用
@RestController
public class TestController {

    private final ThreadPoolExecutor executor;

    public TestController(@Qualifier("customThreadPoolExecutor") ThreadPoolExecutor executor) {
        this.executor = executor;
    }

    @GetMapping("/test")
    public String test() {
        executor.submit(() -> {
            System.out.println("Hello from custom thread pool");
            try {
                Thread.sleep(1000 * 10);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
            System.out.println("Bye Bye");
        });
        return "OK";
    }
}
```

### 9. Bean 覆盖示例

用户可以通过自定义 Bean 来覆盖 starter 提供的默认实现：

```java
@Configuration
public class CustomThreadPoolConfig {

    @Bean("customThreadPoolExecutor")
    public ThreadPoolExecutor customThreadPoolExecutor() {
        return new ThreadPoolExecutor(
                10,  // 自定义核心线程数
                20,  // 自定义最大线程数
                120, // 自定义空闲时间
                TimeUnit.SECONDS,
                new LinkedBlockingQueue<>(200), // 自定义队列容量
                new ThreadFactory() {
                    private int count = 1;
                    @Override
                    public Thread newThread(Runnable r) {
                        Thread thread = new Thread(r);
                        thread.setName("my-custom-thread-" + count++);
                        return thread;
                    }
                },
                new ThreadPoolExecutor.CallerRunsPolicy() // 自定义拒绝策略
        );
    }
}
```

由于 starter 中使用了 `@ConditionalOnMissingBean(name = "customThreadPoolExecutor")`，当用户定义同名 Bean 时，会自动覆盖默认实现。

### 10. 通过请求查看线程池使用情况
```
http://***/actuator/threadpool
```

## 五、问题

### 1. 为什么使用 optional 依赖管理，他是怎么解决依赖冲突的 与 provided 对比有什么优势

optional是告诉maven需要什么依赖才能够运行，但是传递依赖时不把它带给对应引用的项目，依然会参加本地的编译
starter 自身仍能编译使用该依赖；对下游不传递，需要下游按需声明

eg:
A → (optional) B，C → B(v2.0)，那么当 A 和 C 一起被引入时，B 只有 C 的版本，不会因为 A 也引入一个不同版本的 B 而冲突

provided编译期可用，打包时不包含，运行时由外部容器/环境提供
编译期可用、打包不带；

也就是这两个无论怎么样想要正常运行都需要引用方自己引入依赖，听起来provided似乎隔绝的更彻底，为什么我们在实际选择需要尽量使用optional呢？

1. optional没有强依赖，用户可以根据是否需要某个功能自行决定是否引入相关依赖，不引入不会报错可正常运行；provided是强依赖，引用方必须引入对应依赖

### 2. stater 中的 bean注册到容器的两种方式

1. 通过spring.factories （多个用，隔开）
```
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.threadpool.config.ThreadPoolAutoConfiguration
```

2. 通过`@SpringBootApplication(scanBasePackages = {"com.example.threadpool","com.demo"})` 增加扫描
   包括（`@ComponentScan(basePackages = {"com.xxx"})`）

### 3. 对应注解功能说明：

#### 1. @ConditionalOnClass(Executor.class)
只有当 类路径下存在 `java.util.concurrent.Executor` 时，才会加载这个配置类，避免在缺少相关依赖时启动报错==》（比如 Redis Starter 会检查 RedisTemplate 是否存在）

#### 2. @ConditionalOnProperty
```java
(prefix = "threadpool", 
name = "enabled", 
havingValue = "true", 
matchIfMissing = true)
```

检查 application.yml 中是否存在： `threadpool.enabled=true`

`matchIfMissing = true` → 即使配置文件里没写，也默认匹配（相当于默认开启功能）

`havingValue` → 当对应 value 是 true 是才会加载

#### 3. @ConditionalOnMissingBean(name = "customThreadPoolExecutor")
只有当容器中不存在名为 "customThreadPoolExecutor" 的 Bean 时，才注册自动配置的这个 Bean

作用：
- 允许用户自定义 Bean 覆盖默认实现
- 避免 Bean 重复注册导致冲突

补充：
1. 默认情况下，`@Bean` 标注的方法的 BeanName = 方法名
2. 如果你写成 `@Bean("myExecutor")`，那 BeanName 就是 "myExecutor"，而不是方法名
