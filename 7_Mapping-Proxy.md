After 1.6.0, I updated the **Mapping Scan** and **Mapping Proxy** functions. Thank you friends for your suggestions.<br>
1.6.0版本后，我更新了**映射扫描**与**映射代理**功能。感谢提出建议的朋友。<br>
[gitee Issue#I1CCMT](https://gitee.com/ForteScarlet/Mock.java/issues/I1CCMT)

First look at the simulation scenario proposed on Issue: <br>
首先看一下Issue上提出的模拟场景：
```java
// interface 
public interface ServiceA{
    VoA methodA();
}
// bean, can with @MockBean
public class VoA{
    @MockValue("@cname")
    private String p1;
}
```
So, I want a proxy class for the interface to use the methods defined by the interface to get fake javabeans. <br>
所以，我想要一个接口的代理类，来直接使用接口定义的方法得到假javabean。<br>
<br>

## @MockProxy

ok, so I added the method `Mock.proxy (...)` and its overload. The method is defined as follows: <br>
ok，因此我添加了方法`Mock.proxy(...)`及其重载。方法定义如下：
```java
    /**
     * <pre> 为一个接口提供一个代理对象。此接口中，所有的 抽象方法 都会被扫描，假如他的返回值存在与Mock中，则为其创建代理。
     * <pre> 此方法默认不会为使用者保存单例，每次代理都会代理一个新的对象，因此如果有需要，请保存一个单例对象而不是频繁代理。
     * @param type    要代理的接口类型。 interface type
     * @param factory 接口代理处理器的获取工厂。可自行实现。 a MockProxyHandlerFactory
     * @param <T> 接口类型
     * @return 代理结果
     */
    public static <T> T proxy(Class<T> type, MockProxyHandlerFactory factory);
    
    /** override method 重载方法 */
    public static <T> T proxy(Class<T> type);
```

This method passes an interface type `Class <T> type` and a dynamic proxy handler` MockProxyHandlerFactory factory` to get a proxy object.<br>
此方法传入一个接口类型`Class<T> type` 和一个动态代理处理器`MockProxyHandlerFactory factory`，来获取一个代理对象。<br>
<br>
`MockProxyHandlerFactory` is an interface: <br>
`MockProxyHandlerFactory`是一个接口类型：<br>
```java
    /**
     * 获取代理处理接口{@link InvocationHandler}实例 get an InvocationHandler
     * @param mockObjectFunction 传入一个类型和一个可能为null的name字符串，获取一个mockObject对象。如果存在name，则会尝试先用name获取
                                 BiFunction: (a type Class<?>, a name String(nullable) -> return a mockObject(nullable) )
     * @return JDK动态代理所需要的代理处理器示例。
     * @see InvocationHandler
     */
    InvocationHandler getHandler(BiFunction<Class<?>, String, MockObject<?>> mockObjectFunction);
```
This interface defines how to create a proxy class. `InvocationHandler` is an interface provided by the JDK for the creation of dynamic proxies, and anyone who knows dynamic proxies should be familiar with him.<br>
此接口定义了如何创建一个代理类。`InvocationHandler`是JDK为动态代理的创建所提供的一个接口，知道动态代理的人对他应该不会很陌生。<br>
<br>
But it doesn't matter if you are not familiar with it, I provide a default implementation `MockProxyHandlerFactoryImpl` internally, and also provide an overloaded method for` Mock.proxy (...) `: <br>
但是如果不熟悉也没关系，我在内部提供了一个默认的实现`MockProxyHandlerFactoryImpl`，同时也为`Mock.proxy(...)`提供了一个重载方法：
```java
    /** 
     * sry, Too lazy to translate.. (Although using Google Translate)
     * <pre> 为一个接口提供一个代理对象。此接口中，所有的 抽象方法 都会被扫描，假如他的返回值存在与Mock中，则为其创建代理。
     * <pre> 此方法默认不会为使用者保存单例，每次代理都会代理一个新的对象，因此如果有需要，请保存一个单例对象而不是频繁代理。
     * <pre> 使用默认的接口代理处理器工厂{@link MockProxyHandlerFactoryImpl}。
     * <pre> 默认处理工厂中，代理接口时，被代理的方法需要：
     * <pre> 不是default方法。default方法会根据其自己的逻辑执行。
     * <pre> 没有参数
     * <pre> 没有标注{@code @MockProxy(ignore=true) ignore=true的时候代表忽略}
     * <pre>
     * @see MockProxyHandlerFactoryImpl
     * @param type    要代理的接口类型。
     * @return 接口代理
     */
    public static <T> T proxy(Class<T> type);
```

Therefore, in general, you can use this directly: <br>
因此，一般情况下，你可以直接这么使用：
```java
MockTestInterface proxy = Mock.proxy(MockInterface.class);
```
Let's create an example interface to see: <br>
让我们来创建一个示例接口来看看：
```java
public interface MockTestInterface {

    /**
     * 指定List的泛型类型为User类型，且长度为2-4之间
     * Specifies that the generic type of the List is User and the length is between 2-4.
     */
    @MockProxy(size = {2, 4}, genericType = User.class)
    List<User> list();

    /**
     * 默认情况下，长度为1
     * By default, the length is 1
     */
    Teacher[] array();

    /**
     * 直接获取，不用注解。
     * Get it directly without annotations.
     */
    Admin admin();
    
    /**
     * 获取name为{@code mock_map}的mockObject, 基本上返回值都是Map类型。
     * Get the mockObject whose name is {@code mock_map}, and the return value is basically a Map type.
     */
    @MockProxy(name = "mock_map")
    Map<String, String> map();

    /**
     * 忽略, 返回值会默认为null
     * Ignored, the return value will default to null.
     * @return null
     */
    @MockProxy(ignore = true)
    Admin justNullAdmin();
}
```

As you can see, some of the above abstract methods are marked with the annotation @MockProxy. The parameters of this annotation are as follows: <br>
可以看到，上面的这些抽象方法中，有一部分方法标注了注解`@MockProxy`。此注解参数如下：
```java
    /**
     * <pre> 是否忽略此方法。如果为是，则接口的最终代理结果为返回一个null。
             Whether to ignore this method. If yes, the interface's final proxy result is to return a null.
     * 
     * <pre> 当然，如果获取不到对应的Mock类型，无论是否忽略都会返回null或者默认值。
             Of course, if the corresponding Mock type cannot be obtained, it will return null or the default value whether it is ignored or not.
     *
     * <pre> 如果是基础数据类型相关，数字类型，返回{@code 0 或 0.0}。  basic number type, return {@code 0 or 0.0}.
     * <pre> 如果是基础数据类型相关，char类型，返回{@code ' '}。      char type, return {@code ' '}.
     * <pre> 如果是基础数据类型相关，boolean类型，返回{@code false}。 boolean type, return {@code false}.
     */
    boolean ignore() default false;

    /**
     * 如果此参数存在值，则会优先尝试通过name获取MockObject对象。一般应用在返回值为Map类型的时候。
     * If there is a value for this parameter, it will first try to get the MockObject object by name. Generally applied when the return value is Map type.
     */
    String name() default "";

    /**
     * <pre> 当接口返回值为数组或者集合的时候，此方法标记其返回值数量大小区间{@link [min, max], 即 max >= size >= min}。是数学上的闭区间。
     * When the interface returns an array or a collection, this method marks the interval between the number and size of the returned values {@link [min, max], ie max> = size> = min}. Is a mathematically closed interval.
     * <pre> 如果此参数长度为0，则返回值为1。       length = 0, return 1
     * <pre> 如果参数长度为1，则相当于不是随机长度。 length = 1, not random
     * <pre> 如果参数长度大于2，只取前两位。        length > 2, only size[0] and size[1]
     */
    int[] size() default {1,1};

    /**
     * <pre> 指定返回值类型，三种可能类型：list类型，array类型，Object其他任意类型。默认值为Unknown类型。当为Unknown类型的时候，会根据返回值类型自动判断。
     * Specify the return value type. There are three possible types: list type, array type, and any other type of Object. The default value is Unknown. When it is of Unknown type, it will be judged automatically based on the return value type.
     * <pre> 当类型为List类型的时候，需要通过{@link #genericType()}方法指定泛型的类型，获取mockObject的时候将会通过此方法得到的类型来获取。 
     * When the type is List type, you need to specify the generic type through the {@link #genericType ()} method. When you obtain the mockObject, you will get the type obtained by this method.
     */
    MockProxyType proxyType() default MockProxyType.UNKNOWN;


    /**
     * 假如类型为List，此处代表泛型的实际类型。
     * If the type is List, here represents the actual type of the generic.
     */
    Class<?> genericType() default Object.class;
```
`@MockProxy` is not necessary, but it is not possible to omit it completely. It needs to be based on the actual situation. In general, if the return value is an arbitrary bean type, it can be basically omitted, and the array type can be omitted if there is no length requirement, but for example, the list and map types basically need to configure some parameters. <br>
`@MockProxy`并不是必须的，但也不是可能完全省略的，需要根据实际情况来。一般来讲，如果返回值是一个任意的bean类型，则基本上可以省略，而数组类型如果没有长度要求的话也可以省略，但是例如list、map类型基本上是需要配置部分参数的。

## Use
Then the `MockTestInterface` above looks like this when used: <br>
接着上面的`MockTestInterface`，在使用的时候就是这个样子的：
```java
public static void main(String[] args) throws Exception {
        // 扫描包 | scan
        Mock.scan("com.test");

        // 注册一个map类型的mockbean | register a Map mockbean
        Mock.set("mock_map", new HashMap<String, Object>(){{
            put("name_map", "@cname");
        }});

        // 获取接口代理 | get proxy
        final MockTestInterface proxy = Mock.proxy(MockTestInterface.class);

        // 输出测试 | test
        System.out.println("proxy.admin(): " + proxy.admin());
        System.out.println("proxy.justNullAdmin(): " + proxy.justNullAdmin());
        System.out.println("proxy.list(): " + proxy.list());
        System.out.println("proxy.array(): " + Arrays.toString(proxy.array()));
        System.out.println("proxy.map(): " + proxy.map());
}
```

## Precautions | 注意事项
- Whenever possible, don't use uncertain generics, such as <T>. <br>
 尽可能别用不确定泛型，例如<T>。
- Each time you use `Mock.proxy (...)`, it will generate dynamic proxy objects, which will affect performance, so save it as a singleton whenever possible. <br> 
每次使用`Mock.proxy(...)`都会去生成动态代理对象，会影响性能，所以尽可能保存成一个单例使用。




