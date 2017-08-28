欢迎使用DataSupport框架！

DataSupport是一款。用于提供模拟创建数据与进行数据有效性检测的简单、易用、轻量级的框架。

### 特性
1. 易扩展:框架本身对规则创建提供了充分的可扩展性。
2. 直观:采用注解的方式进行配置。可直接通过注解查看每个属性分别对应注册的模拟器与检查器。使更容易理解
3. 易定制:框架提供强大的可定制性。框架内部只提供少数几个可用的规则。用户可以根据需要很简单的对各种场景定制各种不一样的规则进行使用
4. 模拟、检测接口分离:为后续如果有更多的功能提供便利。避免若添加新功能时导致api变动。

## 用法

上面说了那么多。下面来说说用法：

#### 简单用法
分为两步进行使用：
1. 直接对类属性进行规则定义：

```java
public class UserInfo {
    //指定年龄在0-100岁
    @RangeInt(min = 0, max = 100)
    int age;
    //...
}
```

然后模拟创建数据或者进行数据检查：

```java
// 模拟创建数据
UserInfo info = DataSupport.create().mock(UserInfo.class);
// 对数据进行有效性检查
boolean success = DataSupport.create().check(info);
```

#### 进阶

1. 指定throwable。是否允许进行数据模拟或有效性检测时，抛出异常。 ***(默认为false。不抛出异常)***

```java
DataSupport.create().throwable(throwable).[check/mock]
```

2. 自定义规则：定义自己的规则进行使用: 如添加一个用于模拟、检测姓名的规则：

```java
// 模拟器和检查器。至少需要指定其中一种。
// 需注意:指定的模拟器与检查器,泛型指定的类型需要与此注解与注解所作用于的字段类型进行匹配。
@Checker(ChineseNameSupport.class)// 指定检测器(检测器可以添加多个,在执行检测的时候将依次触发检测)
@Mocker(ChineseNameSupport.class)// 指定模拟器
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface ChineseName {}// 定义注解
```

```java
/* 
 * 一定注意实现的IMock与ICheck的泛型定义。
 * first : 指定可作用于什么类型的字段之上
 * second: 指定可被什么类型的泛型所使用。
 */
public class ChineseNameSupport implements IMock<String, ChineseName>, ICheck<String, ChineseName>{
    private Random random = new Random();
    private final String[] XING = {"张", "孙", "李", "王", "刘"};
    private final String[] MING = {"一","二","三","四","五","六", "麻子"};

    // 实现IMock接口。做模拟数据规则定制
    @Override
    public String mock(ChineseName rule, Field field) throws Exception {
        return XING[random.nextInt(XING.length)] +
                MING[random.nextInt(MING.length)];
    }

    // 实现ICheck接口。做检测数据规则定制
    @Override
    public boolean check(String s, ChineseName rule) throws Exception {
        // 中文名最长为4
        return s.length() <= 4;
    }
}
```

然后即可使用：
```java
@ChineseName
String username;
```

也有的时候，我们可能需要对某条规则。需要重设其的模拟器或者检查器：

```java
@Mocker(CustomMocker.class)// 重新指定模拟器
@Checker(CustomChecker.class)// 重新指定检查器
@ChineseName
String username;
```






