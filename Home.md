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
// 模拟创建数据，将创建UserInfo对象并对其成员变量针对其配置的规则注解进行数据模拟并设置
UserInfo info = DataSupport.create().mock(UserInfo.class);
// 对数据进行有效性检查
boolean success = DataSupport.create().check(info);
```

#### 进阶

- 指定throwable。是否允许进行数据模拟或有效性检测时，抛出异常。 ***(默认为false。不抛出异常)***

```java
DataSupport.throwable(throwable)
```

- 检查器、模拟器开关配置：

```java
DataSupport.enableMock(enable)
DataSupport.enableCheck(enable)
```

- 支持创建多个support实例。可根据不同场景创建不同的support实例进行使用。互不影响：

```java
// 指定使用默认的support实例。此为框架默认提供。全局一份
DataSupport default = DataSupport.getDefault();
// 创建在debug环境启动模拟规则且允许抛出异常。release环境关闭模拟且不允许抛出异常
DataSupport network = DataSupport.create()
		.throwable(BuildConfig.DEBUG)
		.enableMock(BuildConfig.DEBUG)
// 更多场景配置
...
```

- 自定义规则：定义自己的规则进行使用: 如添加一个用于模拟、检测姓名的规则：

```java
// 模拟器和检查器。至少需要指定其中一种。
// 需注意:指定的模拟器与检查器,泛型指定的类型需要与此注解与注解所作用于的字段类型进行匹配。
@Checker(ChineseName.ChineseNameSupport.class)// 指定检测器(检测器可以添加多个,在执行检测的时候将依次触发检测)
@Mocker(ChineseName.ChineseNameSupport.class)// 指定模拟器
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface ChineseName {

	/* 
	 * 一定注意实现的IMock与ICheck的泛型定义。
	 * first : 指定可作用于什么类型的字段之上
	 * second: 指定可被什么类型的泛型所使用。
	 */
	class ChineseNameSupport implements IMock<String, ChineseName>, ICheck<String, ChineseName>{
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
}// 定义注解
```

然后即可使用：
```java
@ChineseName
String username;
```

也有的时候，我们可能需要对一个字段添加多个不同的规则注解进行使用：

```java
@RangeSize(3)
@ChineseName
String username;
```

对于这种情况。强烈建议对其指定Target注解：

```java
@Target(
	mock = ChineseName.class,
	checks = {RangeSize.class, ChineseName.class}
)
@RangeSize(3)
@ChineseName
String username;
```

以上两种用法的区别在于：

1. 当没有配置Target注解明确指定所需使用的规则注解时：
	- 模拟器：当含有多个模拟规则注解时。则忽略所有的模拟器，当只有一个模拟规则注解存在时。则使用此模拟规则注解
	- 检查器：所使用的检查器注解为所有的配置的检查规则注解。被触发的先后顺序不受控制（因为Android平台每个字段上所配置的注解顺序不定导致）
    
2. 当配置使用Target注解明确指定所需使用的规则注解时：
	- 模拟器：使用Target所指定的mock模拟器注解进行使用
	- 检查器：使用Target所指定的checks检查器注解进行使用，根据被指定的先后顺序进行触发检查操作。
	- PS:所有被Target所直接指定的规则注解均需要为已配置到此字段之上，否则无效





