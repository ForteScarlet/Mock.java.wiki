# Mapping scan | 映射扫描
After 1.6.0, I updated the **Mapping Scan** and **Mapping Agent** functions. Thank you friends for your suggestions.<br>
1.6.0版本后，我更新了**映射扫描**与**映射代理**功能。感谢提出建议的朋友。<br>
[gitee Issue#I1CCMT](https://gitee.com/ForteScarlet/Mock.java/issues/I1CCMT)

## @MockBean & scan

When you use annotation form mapping, do you feel that it is troublesome to set each class with `Mock.set (...)`? Want to be able to batch set through package scanning? Now I added a note: `@ MockBean`, mark it on your javabean, and then use the` Mock.scan (...) `method to scan all of the specified package paths JavaBeans marked with @MockBean.<br>
在您使用注解形式映射的时候，是否有感觉到每个类都需要使用`Mock.set(...)`进行设置很麻烦？希望能够通过包扫描批量set？现在我增加了一个注解：`@MockBean`，将其标注在您的javabean上，此时再配合使用`Mock.scan(...)`方法即可扫描指定的一个或多个包路径中所有标注了`@MockBean`的javaBean。
<br>
The method for `Mock.scan (...)` is defined as follows: <br>
对于`Mock.scan(...)`的方法定义如下：
```java
   /**
     * 扫描包路径，加载标记了{@link com.forte.util.mapper.MockBean}注解的类。
     * Scan the package path and load the classes annotated with {@link com.forte.util.mapper.MockBean}. 
     * @param classLoader nullable, 类加载器, null则默认为当前类加载器
                                    Class loader, null defaults to the current class loader
     * 
     * @param withOther   nullable, 假如扫描的类中存在某些类，你想要为它提供一些额外的参数，此函数用于获取对应class所需要添加的额外参数。可以为null
                                    If there are some classes in the scanned class, and you want to provide some additional parameters to it, this function is used to obtain the additional parameters that need to be added for the corresponding class. Can be null
     *
     * @param reset       加载注解映射的时候, 如果已经被加载过了，是否使用reset
     *                    When loading annotation mapping, whether to use reset if it has already been loaded
     * 
     * @param packages    emptyable, 要扫描的包路径列表, 为空则直接返回空set 
                                     List of package paths to scan. If empty, return empty set directly.
     *
     * @return 扫描并加载成功的类
               Scan and load successful classes
     */
    public static Set<Class<?>> scan(ClassLoader classLoader, Function<Class<?>, Map<String, Object>> withOther, boolean reset, String... packages) throws Exception;
```
So many parameters? Don't worry, I also provide some overloaded methods: <br>
这么多参数？先别怕，我还提供了一些重载方法：
```java
    /**
     * {@link #scan(ClassLoader, Function, boolean, String...)}的重载方法
     *  @see #scan(ClassLoader, Function, boolean, String...)
     */
    public static Set<Class<?>> scan(Function<Class<?>, Map<String, Object>> withOther, boolean reset, String... packages) throws Exception;

    /**
     * {@link #scan(ClassLoader, Function, boolean, String...)}的重载方法
     *  @see #scan(ClassLoader, Function, boolean, String...)
     */
    public static Set<Class<?>> scan(boolean reset, String... packages) throws Exception;

    /**
     * {@link #scan(ClassLoader, Function, boolean, String...)}的重载方法, reset默认为false
     *  @see #scan(ClassLoader, Function, boolean, String...)
     */
    public static Set<Class<?>> scan(String... packages) throws Exception;
```

## Use
In general, you can use this directly: <br>
一般情况下，你可以直接这么使用：
```java
// 扫描 scan
Mock.scan("forte.test2.beans", "forte.test1.beans", ...);
// 获取 get
Mock.get(Xxxx.class);
// 使用 use
```

