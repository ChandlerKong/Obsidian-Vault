# MyBatis-Plus使用技巧

## 1. 基本概念

**明确概念：** MyBatis-Plus 来源于 MyBatis，是MyBatis的增强工具

**如何区分：**
- **MyBatis：** 由开发人员手写SQL
- **MyBatis-Plus：** 基于MyBatis，提供CRUD自动化，减少代码

**官方文档：** https://baomidou.com/introduce/

## 2. 环境搭建（MySQL为例）

### 2.1 依赖引入

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.5.12</version>
</dependency>

<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>
```

### 2.2 配置文件

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: mpw:WzpyfX8zs7MS6DvZBD+LVZYPikSV1NALR9EHdXPI5N8WKk7rm5DzjFJYlSPB64KzLtitSQKdGsdu7fM4f1dEqdWI3SEAHfwJQydC42Q6JVrpLjhCdoW9CXAVuN71u5vJEgXhqxjQnAedMcS1yQnlwQEHr5+3PmPHCcJbCf6HvFc=
    username: mpw:OZMMt49c6pMv5STWtmho8Q==
    password: mpw:OZMMt49c6pMv5STWtmho8Q==
    hikari:
      connection-test-query: SELECT 1

mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl  # 输出SQL日志
  mapper-locations: classpath:/mapper/**/*.xml  # XML映射文件位置（对应resources/mapper）
```

**注意事项：**
- `log-impl: org.apache.ibatis.logging.stdout.StdOutImpl` 会打印详细查询结果，信息较多较乱
- 推荐使用 `org.apache.ibatis.logging.slf4j.Slf4jImpl` 更简洁
- SQL Server连接时，默认String参数为nvarchar，但数据库为varchar时，需要设置 `sendStringParametersAsUnicode = false` 避免查询不走索引

### 2.3 启动类配置

```java
@MapperScan("com.demo.mapper")  // 对应mapper interface包路径
```

## 3. 自动填充字段

### 3.1 实体类定义

```java
public class User {
    @TableField(fill = FieldFill.INSERT)
    private String createTime;

    @TableField(fill = FieldFill.UPDATE)
    private String updateTime;

    // 其他字段...
}
```

### 3.2 实现MetaObjectHandler

```java
@Slf4j
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {

    @Override
    public void insertFill(MetaObject metaObject) {
        log.info("开始插入填充...");
        this.strictInsertFill(metaObject, "createUserId", Long.class, 123456L);
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, LocalDateTime.now());
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        log.info("开始更新填充...");
        this.strictInsertFill(metaObject, "updateUserId", Long.class, 123456L);
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }
}
```

**策略说明：** MetaObjectHandler提供的默认方法策略是：如果属性有值则不覆盖，如果填充值为null则不填充。

### 3.3 常见问题

#### 3.3.1 字段不存在会报错吗？

**会报错，而且是运行时异常。**
- `this.strictInsertFill()` / `this.strictUpdateFill()` 会通过反射访问实体属性
- 如果找不到对应字段名（拼写错误或实体类没有该属性），会触发ReflectionException

**解决方案：**
- 统一用常量保存字段名，避免硬编码错误
- 先判断字段是否存在再调用fill方法：

```java
if (metaObject.hasSetter("createUserId")) {
    this.strictInsertFill(metaObject, "createUserId", Long.class, 123456L);
}
```

#### 3.3.2 字段属性不一致会发生什么？

**类型转换异常（ClassCastException）**

#### 3.3.3 update在哪些情况下会失效？

1. 手写XML update语句
2. 使用`updateById()`但实体字段值为null（MP会跳过null字段更新，除非配置`updateStrategy = FieldStrategy.IGNORED`）
3. 执行`updateWrapper.set(...)`直接指定字段时，填充不生效（不会经过实体属性反射）
   - `baseMapper.update(null, updateWrapper)` → 不会更新
   - `baseMapper.update(entity, updateWrapper)` → 会更新（前提是entity有注解且满足填充策略）

#### 3.3.4 实体类必须带注解吗？

**会失效。** 两个是相辅相成的，扫描更新的字段是从带有`@TableField(fill = FieldFill.INSERT)` / `FieldFill.UPDATE` / `FieldFill.INSERT_UPDATE`注解的字段中获取的。

#### 3.3.5 过程中报错怎么办？

向上抛异常，可以做try-catch处理。

## 4. 逻辑删除

### 4.1 概念

在数据库中标记记录为"已删除"而非物理删除，保留数据历史痕迹，确保查询结果整洁性。

**支持的数据类型：**
- 官方：支持所有数据类型
- 官方推荐：Integer、Boolean或LocalDateTime
- 推荐项目使用：Integer

### 4.2 配置方法

#### 4.2.1 全局配置

```yaml
mybatis-plus:
  global-config:
    db-config:
      logic-delete-field: deleted # 全局逻辑删除字段名
      logic-delete-value: 1 # 逻辑已删除值，默认值为1
      logic-not-delete-value: 0 # 逻辑未删除值，默认值为0
```

#### 4.2.2 实体类单独配置

```java
import com.baomidou.mybatisplus.annotation.TableLogic;

public class User {
    // 其他字段...

    @TableLogic(value = "1", delval = "0")
    private Integer deleted;
}
```

### 4.3 生效情况

#### 4.3.1 删除操作生效

1. `baseMapper.deleteById(id)`
2. `baseMapper.deleteById(entity)`
3. `baseMapper.delete(QueryWrapper)`
4. `baseMapper.deleteBatchIds(ids)`

#### 4.3.2 不推荐的手动模拟逻辑删除

1. `entity.setDel(0); baseMapper.updateById(entity)`
2. `baseMapper.update(null, wrapper)` → 条件不拼接del = 0
3. `baseMapper.update(entity, wrapper)`
4. XML update语句 → 不拼接

#### 4.3.3 查询、更新失效情况（丢失 del = 0）

1. 自定义XML查询（`<select/update>`标签里自己写SQL）
2. 在Wrapper中手动`.last("...")`、`.apply("...")`拼接SQL可能会覆盖MP自动拼接的
3. `update(null, wrapper)`

## 5. 多数据源

### 5.1 依赖引入

**SpringBoot2：**

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>dynamic-datasource-spring-boot-starter</artifactId>
    <version>${version}</version>
</dependency>
```

**SpringBoot3：**

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>dynamic-datasource-spring-boot3-starter</artifactId>
    <version>${version}</version>
</dependency>
```

### 5.2 数据源配置

```yaml
spring:
  datasource:
    dynamic:
      primary: master
      strict: false
      datasource:
        master:
          url: jdbc:mysql://xx.xx.xx.xx:3306/dynamic
          username: root
          password: 123456
          driver-class-name: com.mysql.jdbc.Driver
        slave_1:
          url: jdbc:mysql://xx.xx.xx.xx:3307/dynamic
          username: root
          password: 123456
          driver-class-name: com.mysql.jdbc.Driver
        slave_2:
          url: ENC(xxxxx)
          username: ENC(xxxxx)
          password: ENC(xxxxx)
          driver-class-name: com.mysql.jdbc.Driver
```

### 5.3 使用@DS切换数据源

```java
@Service
@DS("slave")
public class UserServiceImpl implements UserService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Override
    @DS("slave_1")
    public List selectByCondition() {
        return jdbcTemplate.queryForList("select * from user where age >10");
    }
}
```

**注意：** 方法上的注解优先于类上的注解。


Spring Boot + MyBatis-Plus 的 dynamic-datasource 默认用 HikariCP，但可以改成 Druid。区别和选型逻辑如下：

| 特性 | HikariCP | Druid |
| --- | --- | --- |
| 性能 | 极高，低延迟、轻量 | 稍低，启动慢，占用内存略高 |
| 连接池功能 | 基本连接池管理、健康检查、泄漏检测 | 丰富功能：SQL 防火墙、慢 SQL 统计、SQL 监控、扩展指标 |
| 监控/管理 | 无 Web 控制台，需要 Prometheus/自定义监控 | 内置 Web 控制台，可查看 SQL、连接、慢 SQL |
| 配置复杂度 | 简单，参数少 | 多，功能多，参数繁琐 |
| 生产稳定性 | 非常成熟，业界推荐高并发场景 | 稳定，但在极高并发下略逊 Hikari |
| 慢 SQL/SQL 日志 | 需配合 P6Spy 或自定义监控 | 内置慢 SQL 统计，可和 P6Spy 配合 |
| 内存占用 | 轻量 | 较重（统计信息多） |


## 6. YML配置加密

### 6.1 生成加密串

```java
public static void main(String[] args) {
    // 生成16位随机AES密钥
    String randomKey = AES.generateRandomKey();
    // 使用随机密钥加密数据
    String root = AES.encrypt("root", randomKey);
    String url = AES.encrypt("jdbc:mysql://localhost:3306/kongxsh?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai&useSSL=false", randomKey);
    System.out.println(randomKey);
    System.out.println(root);
    System.out.println(url);
}
```

### 6.2 启动参数

启动时增加参数：`--mpw.key=randomKey`（你生成的AES密钥）

### 6.3 配置文件

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: mpw:WzpyfX8zs7MS6DvZBD+LVZYPikSV1NALR9EHdXPI5N8WKk7rm5DzjFJYlSPB64KzLtitSQKdGsdu7fM4f1dEqdWI3SEAHfwJQydC42Q6JVrpLjhCdoW9CXAVuN71u5vJEgXhqxjQnAedMcS1yQnlwQEHr5+3PmPHCcJbCf6HvFc=
    username: mpw:OZMMt49c6pMv5STWtmho8Q==
    password: mpw:OZMMt49c6pMv5STWtmho8Q==
```

## 7. SQL注入安全问题

### 7.1 问题概述

SQL注入就是用户通过查询条件自己拼接恶意语句，如`or 1 = 1`、`；drop table a`。

### 7.2 解决方案

#### 7.2.1 使用#{}占位符

**JDBC时代的"?"占位符：**

```java
String sql = "SELECT * FROM user WHERE name = ? AND age > ?";
PreparedStatement ps = connection.prepareStatement(sql);
ps.setString(1, "Tom");  // 第1个问号
ps.setInt(2, 18);        // 第2个问号
ResultSet rs = ps.executeQuery();
```

**执行过程：**
1. 先发SQL模板（结构）到数据库 → 数据库只编译SQL结构，生成执行计划
2. 发参数值（绑定数据） → 参数单独作为数据包发给数据库，直接在执行计划中替换这些值

**PreparedStatement特点：**
- 只能注入值，不能注入条件（and、or、=、select、from、tableName、查询项）
- 执行计划确定后不能修改查询结构

#### 7.2.2 MyBatis时代的处理

**执行过程：**

1. **解析Mapper XML：**
   - MyBatis启动时读取Mapper XML文件，用XMLMapperBuilder解析
   - 解析SQL时，将`<select>`标签内容封装成SqlSource对象
   - 在`#{id}`位置生成ParameterMapping，描述参数名称、Java类型、JDBC类型等

2. **运行时生成BoundSql：**
   - 调用`SqlSource#getBoundSql(parameterObject)`生成BoundSql
   - `?`的位置记录在ParameterMapping里
   - BoundSql里保存parameterObject（用户传的参数）

3. **绑定参数：**
   - 执行SQL时，MyBatis走到PreparedStatementHandler
   - `PreparedStatement ps = connection.prepareStatement("SELECT * FROM user WHERE id = ?");`
   - `parameterHandler.setParameters(ps);` → 从parameterObject取出id的值

#### 7.2.3 数据库安全机制

设置更新、删除不能没有条件或者`where 1 = 1`

#### 7.2.4 MyBatis-Plus自带防护

```java
UpdateWrapper<User> updateWrapper = new UpdateWrapper<>();
// 执行时，如果没有条件，MP会抛异常防止全表更新/删除
userMapper.update(user, updateWrapper);
```

抛出异常：`Error: update/delete operation must have where condition.`

#### 7.2.5 MyBatis-Plus提供的SQL注入安全保护

- `checkSqlInjection()`
- `SqlInjectionUtils.check`

## 8. SQL注入器

### 8.1 概述

之前项目引用数据库设置查询隔离级别有问题，使用 sqlserver，用原来的 selectById 在会造成锁表，所以要求所有语句均使用 with(nolock) 读未提交。

索引使用了 sqlInjector ==> 自定义 mySelectById ==> 自动拼接 with(nolock)

### 8.2 其他使用场景举例

1. 自己封装批量插入
2. 动态拼接 WHERE 条件 比如： del = 0 ; officeId = ? ;
3. 动态关联 
   ```
   LEFT JOIN users u ON o.user_id = u.id
   WHERE o.id = #{orderId}
   ```

### 8.3 自定义方法实现

#### 8.3.1 数据权限控制 + 自动过滤已删除数据

**1. 自定义方法实现**

```java
import com.baomidou.mybatisplus.core.enums.SqlMethod;
import com.baomidou.mybatisplus.core.injector.AbstractMethod;
import com.baomidou.mybatisplus.core.metadata.TableInfo;
import org.apache.ibatis.mapping.MappedStatement;
import org.apache.ibatis.mapping.SqlSource;
import org.apache.ibatis.scripting.defaults.RawSqlSource;

public class MySelectById extends AbstractMethod {

    protected MySelectById() {
        super("mySelectById");
    }

    @Override
    public MappedStatement injectMappedStatement(Class<?> mapperClass, Class<?> modelClass, TableInfo tableInfo) {
        final SqlMethod sqlMethod = SqlMethod.SELECT_BY_ID;
        final SqlSource sqlSource = new RawSqlSource(configuration, String.format(sqlMethod.getSql()
                , sqlSelectColumns(tableInfo, false)
                , tableInfo.getTableName()
                , tableInfo.getKeyColumn()
                , tableInfo.getKeyProperty()
                , " FOR UPDATE "), Object.class);//按自己需求拼接即可
        return this.addSelectMappedStatementForTable(mapperClass, "mySelectById", sqlSource, tableInfo);
    }
}
```

**2. 方法注入**

```java
import com.baomidou.mybatisplus.core.injector.AbstractMethod;
import com.baomidou.mybatisplus.core.injector.DefaultSqlInjector;
import com.baomidou.mybatisplus.core.metadata.TableInfo;

import java.util.List;

public class MySqlInjector extends DefaultSqlInjector {

    @Override
    public List<AbstractMethod> getMethodList(Class<?> mapperClass, TableInfo tableInfo) {
        // 获取默认方法列表
        List<AbstractMethod> methodList = super.getMethodList(mapperClass, tableInfo);
        // 注入自定义方法
        methodList.add(new MySelectById());
        return methodList;
    }
}
```

**3. 将方法引用到 baseMapper**

**实现 1：**（无需手动注入对应方法）

```java
public interface MyBaseMapper<T> extends BaseMapper<T> {
    T mySelectById(Serializable id);
}
```

**mapper 引入：**

```java
import org.apache.ibatis.annotations.Mapper;

@Mapper
public interface Mapper_AllMessage extends MyBaseMapper<DO_AllMessage>{}
```

**实现 2：**（手动注入对应 mapper）

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
    List<User> selectWithPermission(@Param("currentUserId") Long currentUserId);
}
```

**4. 注册到 spring**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MybatisPlusConfig {

    @Bean
    public MySqlInjector mySqlInjector() {
        return new MySqlInjector();
    }
}
```


### 9.二级缓存
一级缓存是 mybatis 默认自带的，
实际执行流程是在同一个 sqlSession 中执行同一个查询时（同方法，同参数），首次查询会缓存结果，在次执行会直接在缓存中取结果
缓存清空时机：
 1. 当对应 mapper执行 update/delete 方法时，对应sqlSession 中的缓存清空
 2. sqlSession生命周期结束被销毁
 3. commit/rollback 事务结束时

 注意问题：
 1. sqlSession 不等同于事务。可以简单理解为在同一个事务内sqlSession 声明周期贯穿始终，
    简单理解：“同一个事务内通常使用同一个 SqlSession”，但不是必然关系。
 2. 跨 mapper 更新数据时，缓存不会被清空，容易造成脏读（不是每次跨 Mapper 都会发生）
 3. 同时刻多方法执行时，缓存不会被共享也不会被更新

 验证：
    public List<User> list() {
        for (int i = 0; i < 30; i++){
            baseMapper.selectById(1L);
            baseMapper.selectById(2L);
        }
        return null;
    }
现象：不增加事务，每次执行后自动提交，没有缓存，每次都会 Creating a new SqlSession，执行查询


    @Transactional
    public List<User> list() {
        for (int i = 0; i < 30; i++){
            baseMapper.selectById(1L);
            baseMapper.selectById(2L);
        }
        return null;
    }
现象：增加事务，关闭自动提交，执行一次 Creating a new SqlSession，执行两次查询，后续查询从缓存中取



@Transactional
    public List<User> list1() {
        for (int i = 0; i < 30; i++){
            baseMapper.selectById(1L);
            userMapper01.selectById(1L);
        }
        return null;
    }

现象：增执行一次 Creating a new SqlSession，执行一次Fetched SqlSession ，两个 mapper 共用一个 sqlSession, 实际执行两次查询

    @Transactional
    public List<User> list1() {
        for (int i = 0; i < 30; i++){
            baseMapper.selectById(1L);
            User user = userMapper01.selectById(1L);
            userMapper01.updateById( user);
        }
        return null;
    }
现象：因为共用同一个 sqlSeession, 执行更新时清空缓存，所以期待的baseMapper.selectById(1L); 走缓存没有实现

    @Transactional
    public void selectInTx1() {
        baseMapper.selectById(1L); // 一级缓存生效
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void updateInTx2() {
        User user = userMapper01.selectById(1L);
        userMapper01.updateById(user); // 清空自己的缓存
    }

    @Transactional
    public void test() {
        selectInTx1();
        SpringUtil.getBean(UserService.class).updateInTx2();
        baseMapper.selectById(1L); 
    }

现象：selectInTx1 = 》 Creating a new SqlSession  ;updateInTx2  => Creating a new SqlSession ;  最后执行 baseMapper.selectById(1L) = 》 命中缓存，缓存隔离导致更新没有影响另一个事务的缓存

二级缓存：
二级缓存可以跨 SqlSession 共享缓存， Mapper 级别，多个 SqlSession 可以共享
MyBatis 的 二级缓存默认是针对整个 Mapper 的，无法直接只针对 Mapper 中的单个方法生效。
一般在项目使用时，大多数情况直接跨过二级缓存，利用 redis 实现三级缓存实现，不常见
注意： 对应 POJO 必须 可序列化（实现 Serializable）。
否则报错：Error serializing object.  Cause: java.io.NotSerializableException: com.demo.entity.User

基础实现：
xml:
<cache 
    eviction="LRU"          <!-- 缓存回收策略 -->
    flushInterval="60000"   <!-- 缓存刷新时间，毫秒 -->
    size="512"              <!-- 缓存对象数量 -->
    readOnly="false"/>      <!-- 是否只读 -->

注解：
@CacheNamespace(
        eviction = FifoCache.class,
        flushInterval = 60000,
        size = 512,
        readWrite = true
)

清空时机：
对应 Mapper 执行 DML（insert/update/delete）时，该 Mapper 的二级缓存会被清空。
缓存时间过期
例子：
    public List<User> list1() {
        for (int i = 0; i < 30; i++){
            User user = baseMapper.selectById(1L);
        }
        return null;
    }
现象：不加事务执行一次查询，后续命中缓存输出 Cache Hit Ratio [com.demo.mapper.UserMapper]: 0.9565217391304348


    public List<User> list1() {
        for (int i = 0; i < 30; i++){
            User user = baseMapper.selectById(1L);
            baseMapper.updateById(user);
        }
        return null;
    }

现象：不加事务执行一次查询，更新后清空缓存，后续重新查询

SQL拦截器
    分页插件
