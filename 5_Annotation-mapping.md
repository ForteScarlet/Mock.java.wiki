# mapping a mock javabean by annotation | 注解映射

After version 1.4 I have provided two annotations that can be used on fields: `@ MockValue` and` @ MockArray`. <br>
1.4版本之后我提供了两个可以使用在字段上的注解：`@MockValue` 和 `@MockArray`。

## @MockValue
Used on fields, parameters: <br>
使用在字段上，参数：
```java
    /**
     * 映射值，即map中的value值。如果为空则视为无效，会被忽略。
     * The map value, that is, the value in the Map<..>. If it is empty, it is considered invalid and will be ignored.
     */
    String value();

    /* --- after 1.6.0 | 1.6.0后增加 --- */

    /**
     * 区间参数。如果有值，则代表了字段的区间参数。默认没有值。
     * 例如当字段{@code age} 的注解参数为 {@code param = "10-20"} 的时候, 相当于字段值为 {@code "age|10-20"}。
     * Interval parameter. If there is a value, it represents the interval parameter of the field. No value by default.
     * For example, when the annotation parameter of the field {@code age} is {@code param = "10-20"}, it is equivalent to the field value of {@code "age | 10-20"}.
     * @since  1.6.0
     */
    String param() default "";

    /**
     * 参数value的最终类型，在转化的时候会使用beanutils中的工具类 {@link org.apache.commons.beanutils.ConvertUtils} 进行类型转化, 默认为String类型。  
     * The final type of the parameter value will be converted using the utility class {@link org.apache.commons.beanutils.ConvertUtils} in beanutils during conversion. The default is String.
     * @return
     */
    Class<?> valueType() default String.class;
```
E.g: <br>
例如：
```java
@MockValue(value = "0", param="10-20", valueType = Integer.class)
private Integer age; // same => put("age|10-20", 0);

@MockValue(value = "@title")
private String title; // same => put("title", "@title");
```

## @MockArray
Used on fields, parameters: <br>
使用在字段上，参数：
```java
    /**
     * 数组参数, 必填参数
     * Array parameter, required parameter
     */
    String[] value();

    /**
     * 类型转化器实现类，需要存在无参构造。1.7之后如果存在public static ${ThisType} getInstance()的方法的话会优先使用此方法。
     * 默认转化为字符串，即默认不变
     * Array type converter, the implementation class needs to exist without parameters. After 1.7, if there is a: [public static ${ThisType} getInstance()] method, this method will be used in preference.
     * Convert to string by default, that is, unchanged by default.
     */
    Class<? extends ArrayMapper> mapper() default ArrayMapperType.ToString.class;

    /* --- after 1.6.0 | 1.6.0后增加 --- */

    /**
     * 区间参数。如果有值，则代表了字段的区间参数。默认没有值。
     * 例如当字段{@code age} 的注解参数为 {@code param = "10-20"} 的时候, 相当于字段值为 {@code "age|10-20"}。
     * Interval parameter. If there is a value, it represents the interval parameter of the field. No value by default.
     * For example, when the annotation parameter of the field {@code age} is {@code param = "10-20"}, it is equivalent to the field value of {@code "age | 10-20"}.
     * @since  1.6.0
     */
    String param() default "";
```

Among them, the `mapper ()` parameter is optional and its type is the implementation class of the `ArrayMapper` interface, which is used to specify the rules for converting the string array, that is, the type of the value in` value () `. This parameter is converted to string type by default, that is, no conversion is performed. <br>
其中，`mapper()`参数可选，其类型为`ArrayMapper`接口的的实现类，用于指定将字符串数组，也就是`value()`中的值的类型进行转化的规则。此参数默认转化为字符串类型，即为不进行转化。

Abstract methods in the `ArrayMapper` interface: <br>
`ArrayMapper`接口中的抽象方法：
```java
    /**
     * Gives you an array length and returns an array instance.
     * 给你一个数组长度，返回一个数组实例。
     * @return 数组实例获取函数，例如：Integer[]::new; 或者 size -> new Integer[size];
     */
    IntFunction<T[]> getArrayParseFunction();

    /**
     * 将字符串转化为指定类型。
     * Converts a string to a specified type.
     */
    T apply(String t);
```


For some of the more common type conversions, I have provided several implementation classes that have already been implemented. These implementation classes exist in the `ArrayMapperType` interface as inner classes. <br>
对于一些比较常见的类型转化，我提供了几个已经实现好的实现类。这些实现类以内部类的形式存在于`ArrayMapperType`接口中。

- `ArrayMapperType.ToString.class` 

  转化为字符串类型 | to String

- `ArrayMapperType.ToInt.class`

  转化为Integer类型 | to Integer

- `ArrayMapperType.ToLong.class`

  转化为Long类型 | to Long

- `ArrayMapperType.ToDouble.class`

  转化为Double类型 | to Double

E.g: <br>
例如：

```java
public class User {
    @MockArray(value = {"1", "2", "3"}, mapper = ArrayMapperType.ToInt.class)
    private int age;

   // 省略 getter & setter
}
```

## Use | 使用
It is also very simple to use. I added 4 methods to the `Mock`, 2` set` methods and 2 `reset` methods. <br>
使用也很简单，我在`Mock`中增加了4个方法，2个`set`方法 2个`reset`方法。
```java
    /* --- 1.4版本之后增加 --- */	

    /**
     * 通过注解来获取映射 
     * register mockbean by annotation
     */
    public static <T> void set(Class<T> objClass);


    /**
     * 通过注解来获取映射, 并提供额外的映射参数
     * register mockbean by annotation, and provide additional mapping parameters
     */
    public static <T> void setWithOther(Class<T> objClass, Map<String, Object> other);	

    /**
     * 通过注解来获取映射
     * re-register mockbean by annotation
     */
    public static <T> void reset(Class<T> objClass);

    /**
     * 通过注解来获取映射, 并提供额外的映射参数
     * re-register mockbean by annotation, and provide additional mapping parameters
     */
    public static <T> void resetWithOther(Class<T> objClass, Map<String, Object> other);
```

## Precautions | 注意事项
### Annotation priority | 注解优先级
If you use both annotations on the same field, `@ MockValue` will be used first.<br>
假如你在同一个字段上同时使用了两个注解，则会优先使用`@MockValue`。

### Extra mapping | 额外映射
The extra mapping overrides the conflict mapping resolved in the annotation.<br>
额外映射会覆盖注解中解析出来的冲突映射。




