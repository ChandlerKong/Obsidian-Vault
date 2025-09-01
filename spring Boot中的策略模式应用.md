# **应用场景**

常说的比如：
- 调用不同的支付平台：微信、支付宝
- 不同登录身份获取不同内容
- 也就是相同的操作需要不同的实现

# **具体在项目中实际应用到的、见到的实现方式**

## **1. 最初级的 if else 包括 switch case**

```java
public class PayService {
    public void pay(String type) {
        if ("ali".equals(type)) {
            new AliPayStrategy().pay();
        } else if ("wechat".equals(type)) {
            new WeChatPayStrategy().pay();
        }
    }
}
```

## **2. 函数式编程 + 策略模式**

**轻量 简单 ==》 适用于简单的业务分发 不需要太复杂，也不用太设计**

### **a. 钉钉审核回调处理**

我这里主要是钉钉审核回调，对应不同业务的不同处理（这种写法让具体的实现嵌入每个业务代码中了）
利用 Consumer<T> 函数式接口 （有空复习一下 四大核心函数式接口 还是蛮有用的）

```java
private final Map<String, Consumer<DO_BidToDirDispatchAppLog>> passStrategies = new HashMap<>();

static {
    App_BidToDirApply appBidToDirApply = SpringUtil.getBean(App_BidToDirApply.class);
    passStrategies.put(BID_TO_DIR_APPLY_CODE, appBidToDirApply::doDispatchBidToDir);

    App_PriceLock_Service appPriceLockService = SpringUtil.getBean(App_PriceLock_Service.class);
    passStrategies.put(PRICE_LOCK_TO_DIR_APPLY_CODE, appBidToDirApply::doDispatchPriceLockToDir);
}

Consumer<DO_BidToDirDispatchAppLog> strategy = passStrategies.get(type);
strategy.accept(doBidToDirDispatchAppLog);
```

### **b. 属性值填充**

```java
@FunctionalInterface
public interface MyFunction {
    String getValue(Integer code);
}

private static Map<String, MyFunction> filedCode = new HashMap<>();

static {
    filedCode.put("jkck", x -> {
        return CodeEnum.JkckCode.getNameByCode(x);
    });
    filedCode.put("khzt", x -> {
        return CodeEnum.KhztCode.getNameByCode(x);
    });
    filedCode.put("spkx", x -> {
        return CodeEnum.WhetherCode.getNameByCode(x);
    });
    filedCode.put("tsyq", x -> {
        return CodeEnum.TSYQCode.getNameByCode(x);
    });
    filedCode.put("mdFakeFlag", x -> {
        return CodeEnum.mdFakeFlag.getNameByCode(x);
    });
}

String str = filedCode.get(detail.getFieldName());
```

## **3. 基于BeanName实现的策略模式1**

**通过配置beanName 在运行时指定直接实现，并且灵活制定入参出参 ==》 适合于需要运行时灵活指定行为的场景(灰常强大)**

使用时可以根据 实际情况 固定入参出参 或者增加相关注解扩展

**特点：**
1. 不用关心具体怎么执行任务，只传入 beanName 和数据（解耦执行逻辑）
2. 新增策略无需修改调用代码，只需新增实现类并 @Component(beanName)（策略动态注入）
3. 每种策略类处理一种具体业务（如导出、审批等）（支持多种处理任务）
4. 所有策略实现统一接口 DM_IAsyncTaskExcutor<T, R>（统一调用入口）

### **抽象策略接口 DM_IAsyncTaskExcutor<T, R>**

```java
public interface DM_IAsyncTaskExcutor<T, R> {

    /**
     * 将 JSON 字符串反序列化为具体业务对象
     * @param jsonData 待处理 JSON
     * @return 业务数据对象
     */
    T getProcessData(String jsonData);

    /**
     * 执行任务逻辑
     * @param data 反序列化后的业务数据
     * @param taskId 任务ID或唯一标识（可选）
     * @return 返回结果
     */
    R executeTask(T data, Long taskId);
}
```

### **上下文/调度器 DM_iAsyncTaskService.startTask(...) 方法**

```java
public interface DM_iAsyncTaskService<T, R> {
    /**
     * 启动任务处理，根据传入 beanName 获取具体策略并执行
     * @param reqAsyncTask 请求体，包含beanName和处理数据
     * @return 返回任务结果
     */
    default R startTask(Req_AsyncTask reqAsyncTask) {
        // 1. 从Spring容器获取对应策略
        Object bean = SpringUtil.getBean(reqAsyncTask.getBeanName());
        if(ObjectUtils.isEmpty(bean) && !(bean instanceof DM_IAsyncTaskExcutor)){
            // 未找到匹配的执行器实例
            throw new ApplicationException("未找到匹配的执行器实例");
        }
        DM_IAsyncTaskExcutor<T, R> executor = (DM_IAsyncTaskExcutor<T, R>) bean;

        // 2. 反序列化数据
        T processData = executor.getProcessData(reqAsyncTask.getProcessData());

        // 3. 执行策略任务
        return executor.executeTask(processData, reqAsyncTask.getTaskId());
    }
}
```

### **定义请求体模型**

```java
public class Req_AsyncTask {
    private String beanName;       // 策略 Bean 名称
    private String processData;    // 待处理的数据，JSON 格式
    private Long taskId;           // 可选任务ID
}
```

### **定义一个具体策略类（某个任务的实现）**

```java
@Component("appointCalibrationDownload")
public class AppointCalibrationDownload
        implements DM_IAsyncTaskExcutor<ViewReq_DispatchBookByAppoint, String> {

    @Override
    public ViewReq_DispatchBookByAppoint getProcessData(String jsonData) {
        return JSONUtil.toBean(jsonData, ViewReq_DispatchBookByAppoint.class);
    }

    @Override
    public String executeTask(ViewReq_DispatchBookByAppoint data, Long id) {
        // 实际业务逻辑处理（示例）
        System.out.println("执行任务 appointCalibrationDownload, ID: " + id);
        return "任务执行完成";
    }
}
```

### **Controller 使用示例**

```java
@RestController
public class AsyncTaskController {

    @Autowired
    private DM_iAsyncTaskService dmIAsyncTaskService;

    @PostMapping("/startTask")
    public ResponseEntity<String> startTask(@RequestBody ViewReq_DispatchBookByAppoint appointData) {
        Req_AsyncTask req = new Req_AsyncTask();
        req.setBeanName("appointCalibrationDownload");
        req.setProcessData(JSONUtil.toJsonStr(appointData));
        req.setTaskId(System.currentTimeMillis()); // 示例ID
        String result = dmIAsyncTaskService.startTask(req);
        return ResponseEntity.ok(result);
    }
}
```

## **4. 基于BeanName实现的策略模式2**

**最常用 定义接口类固定功能，统一注入 Map, 在执行过程中根据参数调用**

### **策略接口定义**

```java
/**
 * 单据详情查询策略
 */
public interface DocumentDetailStrategy<T extends DocumentDetail> {

    /**
     * 获取支持的单据类型
     *
     * @return 单据类型
     */
    DocumentType getSupportedType();

    /**
     * 根据源单据ID查询单据详情
     *
     * @return 单据详情列表
     */
    List<T> queryBySource(List<String> sourceDocIds);

}
```

### **参数 entity**

```java
/**
 * 单据类型枚举（Document Type）
 *
 * <p>用于标识流程图中各类业务单据的类型，适用于文档节点构建与查询。</p>
 */
public enum DocumentType {
    /**
     * 销售报价单
     */
    SALES_OFFER_ORDER,
    /**
     * 销售订单
     */
    SALES_ORDER
}

/**
 * 单据详情基类（所有单据详情都继承这个）
 */
public abstract class DocumentDetail {

    /**
     * 单据ID
     */
    @Getter
    @Setter
    private String documentId;

}
```

### **实现类**

```java
@Component
@RequiredArgsConstructor
public class CompletionConfirmDocumentDetailStrategy implements DocumentDetailStrategy<CompletionConfirm> {
    
    @Override
    public DocumentType getSupportedType() {
        return DocumentType.COMPLETION_CONFIRM;
    }

    @Override
    public List<CompletionConfirm> queryBySource(List<String> sourceDocIds) {
        return null;
    }

}
```

### **服务实现**

```java
@Service
public class DocumentQueryServiceImpl implements DocumentQueryService {

    private final Map<DocumentType, DocumentDetailStrategy> strategyMap = new HashMap<>();

    // 自动注入所有实现类
    public DocumentQueryServiceImpl(List<DocumentDetailStrategy> strategies) {
        strategies.forEach(strategy ->
                strategyMap.put(strategy.getSupportedType(), strategy)
        );
    }

    @Override
    public List<DocumentDetail> queryDocuments(DocumentType type, List<String> sourceDocIds) {
        try {
        DocumentDetailStrategy strategy = strategyMap.get(type);
        if (strategy == null) return Collections.emptyList();
            return strategy.queryBySource( sourceDocIds);
        } catch (Exception e) {
            log.error("查询 {} 单据详情失败", type, e);
            throw new BusinessException("QUERY_FAILED", "查询单据详情失败");
        }
    }
}
```

# **AI补充其他实现（没用过）**

## **1. 枚举注册策略实现**

```java
public enum PayTypeEnum {
    ALIPAY(() -> System.out.println("支付宝支付")),
    WECHAT(() -> System.out.println("微信支付"));

    private final Runnable strategy;
    PayTypeEnum(Runnable strategy) {
        this.strategy = strategy;
    }

    public void execute() {
        strategy.run();
    }
}
```

**使用：**
```java
PayTypeEnum.valueOf(type.toUpperCase()).execute();
```

## **2. SPI + 策略（JDK原生 + Spring Boot）**

通过约定的配置文件（非 XML，而是纯文本 .properties 风格）+ 接口 + 实现类，实现运行时动态加载不同的实现类，并进行策略分发。

```java
public interface PayStrategy {
    String getType(); // "wechat", "ali"
    void pay();
}
```

**SPI 配置：** `resources/META-INF/services/PayStrategy`

```
com.xxx.impl.WechatPayStrategy
com.xxx.impl.AliPayStrategy
```

```java
ServiceLoader<PayStrategy> loader = ServiceLoader.load(PayStrategy.class);
for (PayStrategy strategy : loader) {
    strategyMap.put(strategy.getType(), strategy);
}
```

## **3. 组合策略**

**（这个例子 可能导致递归陷阱==》进去就出不来 需要完善设计）**

```java
public interface ValidateStrategy {
    boolean validate(User user);
}

public class CombinedStrategy implements ValidateStrategy {
    private final List<ValidateStrategy> strategies;
    
    public CombinedStrategy(List<ValidateStrategy> strategies) {
        this.strategies = strategies;
    }

    @Override
    public boolean validate(User user) {
        return strategies.stream().allMatch(s -> s.validate(user));
    }
}
```

## **4. 注解驱动的策略分发（结合AOP或HandlerMapping）**

**==》与上边的 注入 Map<Key, Strategy> 一个实现原理**

使用自定义注解标记策略类 + 自动收集注册：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface PayHandler {
    String type();
}
```

**结合 ApplicationContextAware + 注解扫描：**

```java
@PayHandler(type = "ali")
@Component
public class AliPayHandler implements IPayStrategy { ... }

Map<String, IPayStrategy> payMap = applicationContext.getBeansOfType(IPayStrategy.class)
    .values().stream()
    .filter(bean -> bean.getClass().isAnnotationPresent(PayHandler.class))
    .collect(Collectors.toMap(
        b -> b.getClass().getAnnotation(PayHandler.class).type(),
        Function.identity()
    ));
```