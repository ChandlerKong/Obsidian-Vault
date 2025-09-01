# Java 开发踩坑日记

---

## 踩坑点 1：使用 stream 转 map 有重复值报错

**表述：**

当使用 `stream().collect(Collectors.toMap())` 将 List 转为 Map 时，如果 key（如 ConfirmCostId）不唯一，会抛出异常。需要根据实际需求处理重复 key 的情况。

**错误示例：**

```java
Map<String, OmsApReconciliationDetailSaveDTO> confirmIdMap = details.stream()
    .collect(Collectors.toMap(OmsApReconciliationDetailSaveDTO::getConfirmCostId, a -> a));
// 若 list 中 ConfirmCostId 不唯一会报错
```

**正确写法：**

a. 保留最后一个/第一个

```java
// 保留后一个
Map<String, OmsApReconciliationDetailSaveDTO> confirmIdMap = details.stream()
    .collect(Collectors.toMap(
        OmsApReconciliationDetailSaveDTO::getConfirmCostId,
        Function.identity(),
        、、(existing, replacement) -> replacement // 如果重复，保留后一个
        (existing, replacement) -> existing // 如果重复，保留第一个
    ));
```
b. 多个合并为 List

```java
Map<String, List<OmsApReconciliationDetailSaveDTO>> confirmIdMap = details.stream()
    .collect(Collectors.groupingBy(OmsApReconciliationDetailSaveDTO::getConfirmCostId));
```
---

## 踩坑点 2：BeanUtil.copyToList（cn.hutool.core.bean.BeanUtil）浅拷贝问题

**表述：**

使用 `BeanUtil.copyToList(srcList, OrderCostDetailDTO.class)` 只会拷贝第一层的属性，属性为引用类型时不会递归深拷贝，导致新对象中的引用类型属性仍然指向原对象。

**示例：**

```java
class A {
    private String name;
    private B b;
}

class B {
    private String code;
}

A a = new A();
a.setName("abc");
a.setB(new B("code123"));

A copied = BeanUtil.copyProperties(a, A.class);

// copied.getName() 是拷贝后的值 ✅
// copied.getB() 指向的是同一个 B 实例，并不是深拷贝 ❌
```

**正确实现深拷贝：**

```java
OrderCostDetailDTO dto = JSONUtil.toBean(JSONUtil.toJsonStr(original), OrderCostDetailDTO.class);
```
--- 

## 踩坑点 3：stream处理 list 返回值问题

**表述：**

使用 stream 时对于返回值总是不放心返回的是 null 还是 List。

**总结：**

a. 当返回结果是 `List`/`Map`/`Set` 时不用担心返回结果，不会返回 null
b. 当过滤数据时返回单个对象时可能会返回 null

**示例：**

```java
String result = list.stream()
    .filter(item -> item.length() > 100)
    .findFirst(); 
```
--- 
## 踩坑点 4：mybatis 使用 selectOne

**表述：**

使用 selectOne 需要注意。

**注意事项：**

a. 结果不存在会返回 null
b. 存在多条记录会报错 ==> 抛出异常：TooManyResultsException

**使用方式：**

方式一：业务侧确保唯一性（允许报错，业务与代码逻辑冲突）

方式二：主动使用 selectList + get(0) 模拟 selectOne （目前使用最多场景）

方式三：在 XML 中使用 limit 1 避免多条结果（查询直接返回对象场景）

方式四：封装 BaseMapper 工具层统一处理

