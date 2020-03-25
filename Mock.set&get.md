# How to register a mockObject | 如何注册一个MockObject实例
I will introduce Mock.set and Mock.get.<br>
我会介绍Mock.set和Mock.get。

# Mock.set
## Mapping
In `Mock.js`, for the mapping of fields, the Json format is used. In Java, I specified the use of the `Map<String, Object>` type for field mapping.<br>
在`Mock.js`中, 对于字段的映射，使用的是Json格式。而在Java中，我规定使用`Map<String, Object>`类型作为字段映射。

So, first create a `Map<String, Object>`.<br>
首先创建一个`Map<String, Object>`对象。
```java
// The type of key is String
// The type of value is Object
Map<String, Object> mapping = new HashMap<>();
```

The key represents the name of the field, and the value represents some syntax in `Mock.java` or a placeholder default value.<br>
key代表了字段的名称，value代表了`Mock.java`中的一些语法或者一个占位用的默认值。


Then, add the mapping of the fields.<br>
然后，添加字段的映射。

```java
map.put("age","@age");
map.put("list|2-3","@title");
map.put("user","@name");  
// ...
```


## Field interval parameter (key parameter) | 字段区间参数 (key参数)

The key has three formats, for example: <br>
key有三种格式，例如：

```java
// 假设 moneyx 为一个Double类型
// Assuming moneyx is of type Double
map.put("money1" , 0);
map.put("money2|10" , 0); // map.put("money2|10-10" , 0);
map.put("money3|10-40" , 0);
map.put("money4|10-40.1" , 0); //map.put("money4|10-40.1-1" , 0);
map.put("money5|10-40.1-2" , 0); 
```

As you can see, the three formats are summarized as follows: <br>
可以看到，总结下来三个格式就是：
```
field_name
field_name|a1[-a2]
field_name|a1[-a2].b1[-b2]
// summary(总结格式) -> field_name[|a1[-a2][.b1[-b2]]]
```

First of all, the field name must exist, and if there is a Java bean, it needs to correspond to it. <br>
首先，字段名称必须存在，如果有Javabean则需要与之对应。<br>

### Integer position parameter | 整数位参数
a1 and a2 in the above can be called: Integer position parameter (Hereinafter referred to as IPP) <br>
上述中的a1和a2可以称之为：整数位参数(下文简称IPP)

The IPP can be one or two, representing a range of random values (the field type is a numeric type) or a number range (the field type is an array or a collection).<br>
IPP可以是一个或者两个，代表整数位置的随机值区间（字段类型为数字类型），或者数量区间（字段类型为数组或者集合）。

### floating-point number parameter | 小数位参数
B1 and b2 in the above can be called: floating-point number parameter (hereinafter referred to as FPP)<br>
上述中的b1和b2可以称之为：小数位参数(下文简称FPP)

The FPP can be one or two, which generally represents the length interval after the decimal point when the field is a floating point number.<br>
FPP可以是一个或者两个，一般代表了当字段为浮点数的情况下，小数点之后的长度区间。

> Generally, when using field interval parameters, the field type is a numeric type or an array or collection type.<br>
一般使用字段区间参数的时候，都是在字段类型是数字类型或者数组、集合类型的时候。

Take another look at the money example and see what values they might get:<br>
再来看一遍money示例，看看他们可能会得到什么值：
```java
// 假设 moneyx 为一个Double类型
// Assuming moneyx is of type Double
map.put("money1" , 0);            // => always 0
map.put("money2|10" , 0);         // => always 10
map.put("money3|10-40" , 0);      // => Between 10 and 40
map.put("money4|10-40.1" , 0);    // => Between 10.x and 40.x, x is of length 1. such as 16.2 or 28.5
map.put("money5|10-40.1-2" , 0);  // => Between 10.y and 40.y, The length of y is between 1 and 2. such as 15.2 or 14.65
```

## value parameter | value参数

The key parameter is finished, let's talk about the parameters in value. The type of value is an Object type, so with the key parameter, there are many possibilities.<br>
key参数说完了，来讲讲value中的参数。value的类型是个Object类型，所以在配合了key参数的情况下，存在很多可能。

### - key parameter only field name | key参数只有字段名称

When the type of value is:<br>
当value参数的数据类型为：
> **Next page will explain what is @function.<br> 下一页将会说明什么是@函数。**
- #### **String :** 
If there are one or more @functions, parse the @function and take the value. (If there are multiple @functions, it will try to add js to the value of @function); if there is no @function or the @function cannot be found, it will be treated as a normal string. <br> 如果存在一个或多个@函数，解析@函数并取值。（如果有多个@函数则会尝试对@函数的取值进行js加法处理）；如果不存在@函数或找不到标记的@函数，则将其会视为普通字符串。

- #### **Number :**
If the value parameter is of type Integer or Double, the field value fetcher directly assigns this value as the default value to the field. <br> 如果参数为Integer或Double类型，则字段值获取器会直接将此值作为默认值赋给字段。

- #### **array or collections :**
If the value parameter is an array or collection type, the field value fetcher will randomly get a value from the given field. <br> 如果参数是数组或集合类型，字段值获取器会从其中随机获取一个值赋予字段。

- #### **Map :**
If the parameter is a Map collection type, the type of the field will be judged if:<br>
如果参数是Map集合类型，则会对字段的类型进行判断，如果：
  - If the field is a Map type, this Map is directly assigned to the field without processing. <br> 字段为Map类型，则直接将此Map赋值给字段，不做处理。
  - The fields are of type List <Map>, this Map collection will be encapsulated into a List collection and returned. <br> 字段为List<Map>类型，则会将将此Map集合封装至List集合中并返回。
  - (This paragraph may be inaccurate translation, it is recommended to try it directly.) If the field is any other type, this Map will be regarded as the field mapping collection of this field type to parse and obtain an instance object to assign a value to the field. (※ Note: This field mapping will also be Mock.set (). That is, nested field mapping does not need to be set separately.) <br> 字段为其他任意类型，则会将此Map视为此字段类型的字段映射集合进行解析并获取一个实例对象为字段赋值。(※注：此字段映射同样会被Mock.set()。即嵌套的字段映射不需要单独再进行set了。)
- #### **Any other type (其他任意类型) :**
If the value parameter is not of any of the above types, the parameter will be assigned as-is without processing.<br>
如果参数不是上面的任何类型，则会将此参数原样赋值，不做处理。

E.g:<br>
例如：
```java
//假设以下字段映射的是User类
Map<String, Object> map = new HashMap<>();
 map.put("age1" , "@age");
 map.put("age2" , 15);
 map.put("age3" , new Integer(){1,2,3,4});
 map.put("name1" , "@name");
 map.put("name2" , "@title(2)");
 map.put("name3" , "这是一个名字");
 
 //下面三个email字段的参数，如果是中文，必须放在单引号或双引号中才会生效，英文不受限制
 //The parameters of the following three email fields, if they are in Chinese, must be enclosed in single or double quotes to take effect. English is not restricted.
 map.put("email1" , "@email('这是中文')");
 map.put("email2" , "@email('this is english')");
 map.put("email3" , "@email(this is english)");
 
 //下面的friend字段的字段类型是一个Friend类，friendMap是对friend字段的映射，也就是嵌套映射
 //此friendMap的映射无需单独进行记录
 // The field type of the friend field below is a Friend class, and friendMap is a mapping to the friend field, that is, a nested mapping
 // The mapping of this friendMap does not need to be recorded separately
 map.put("friend" , friendMap);
 
 // 记录映射 mock set
 Mock.set(User.class, map);
 // User类的映射被直接记录，可以获取
 MockObject<User> userMockObject = Mock.get(User.class);
 // Friend类的映射以嵌套的形式被记录过了，可以直接获取 
 // The mapping of the Friend class has been recorded in a nested form and can be directly obtained
 MockObject<Friend> friendMockObject = Mock.get(Friend.class);
```

### - The key parameter has field names and IPP | key参数有字段名称和整数位参数
When the type of value is: <br>
当value参数的数据类型为：
- #### **String :**
Same as when the key parameter has only the field name. <br>
与key参数只有字段名称的时候一样。<br><br>
**※ After `v1.4.2 and v1.4.3`, when the field type is Object type (commonly used to create Map type objects), a List collection with a size in the range will be created according to the interval function. (See `v1.4.2 and v1.4.3` for details) <br>
※ 从`v1.4.2与v1.4.3`之后，当字段类型为Object类型（常见于创建Map类型对象）则会根据区间函数创建范围内大小的List集合。（详细见`v1.4.2与v1.4.3`更新日志）** <br><br>
If the @function does not exist or cannot be found, it will be treated as a normal string, and then a random numeric value will be obtained based on the integer parameter interval and the string will be repeatedly output. <br> 如果不存在@函数或找不到这个@函数，则将其会视为普通字符串，然后根据整数参数区间获取一个随机数值并对此字符串进行重复输出。

- #### **Number :**
If the parameter is of type Integer or Double, IPP is used as the method parameter, and a random function is used to obtain the corresponding random value according to the type of the field. <br>
如果参数为Integer或Double类型，则会将IPP作为方法参数，根据字段的类型使用随机函数获取对应的随机值。
<br>
**E.g:<br>
例如：**
```java
// age is a field of type Integer, which is equivalent to using the @integer (2,4) function
// age为一个Integer类型的字段，等同于使用了@integer(2,4)函数
map.put("age|2-4" , 0);  ==> maybe 2, 3, 4
// money is a Double type field, which is equivalent to using the @doubles (2,4) function 
// money为一个Double类型的字段，等同于使用了@doubles(2,4)函数
map.put("money|2-4" , 0); ==> maybe 2.0, 3.0, 4.0
```

- #### **array or collections :**
If the parameter is an array or collection type, it will determine the type of the field for parsing: <br>
如果参数是数组或集合类型，会判断字段的类型进行解析：
  - If the field type is integer or double <br> 字段类型为整数或浮点数 

    IPP will be ignored, and a random element is directly obtained from the parameter and assigned. <br>
    则IPP将会被忽略，直接从参数中获取一个随机元素并赋值。
    *The values for the three cases are exactly the same as shown below:*<br>
    *如下所示三种情况的取值是完全相同的：*
    ```java
       //age为一个Integer类型的字段 age is integer type
       map.put("age|2-4" , new Integer[]{1,2,3});
       map.put("age|2" , new Integer[]{1,2,3});
       map.put("age" , new Integer[]{1,2,3});
    ```
  - When the field type is an array or a collection, a random number is obtained according to the IPP, and this number of random elements is obtained from the value parameter passed in. <br> 字段类型为数组或集合的时候，会根据IPP获取一个随机数量，并从传入的value参数中获取此数量的随机元素。

- #### **Map :**
If the parameter is a Map collection type, the type of the field will be judged if:<br>
如果参数是Map集合类型，则会对字段的类型进行判断，如果：
  - value is a Map type, then this Map is directly assigned to the field and the interval parameter is ignored.<br> value为Map类型，则直接将此Map赋值给字段且忽略区间参数。
  - The field is of type List <Map>, this Map collection will be encapsulated into the List collection and a random quantity will be repeated according to IPP and returned.<br>字段为List<Map>类型，则会将将此Map集合封装至List集合并根据IPP重复一个随机数量并返回。
  - The field is of type List <? extends Object>, Will resolve the generic type and pass the value value to mock.set as a mapping of this generic class, return <br> 字段为List<? extends Object> 类型，即一个任意泛型的List类型的时候，任务分配器会将此Map视为此泛型类型的字段映射集合进行解析，再根据区间参数获取指定范围内数量的实例对象，并封装为List类型为字段赋值。**(※注：上文提到过，内嵌字段映射同样会被记录。)**
  >  ※ After the `v1.4.3` version, the Map mapping mechanism with integer intervals has been changed (mainly when the result object is a Map type). See the` v1.4.3` version log for details.<br>
  >  ※ 在`v1.4.3`版本之后，存在整数区间的Map映射机制存在改动（主要为结果对象为Map类型的时候）详见`v1.4.3`版本日志。

- #### **Any other type 其他任意类型 :**
  - If field is of type array or list, It will repeat a certain number according to the IPP and assign it as a field.<br> 会根据IPP重复一定数量并作为字段赋值。
  - If the field type is other type, The interval parameter will be ignored.<br>如果字段类型为其他未知类型，则会忽略区间参数并使用参数值作为默认值赋值。
<br>
**E.g:<br>
例如：**
```java
map.put("list|2-6" , "@title"); => @function: title's value , maybe: 'sgmesgmesgmesgme' 
map.put("age|10-40" , 2);       => between 10 and 40, maybe: 34
```

### - The key parameter has field names, IPP, FPP | key参数有字段名称、整数位参数、和小数位参数。
> It is the complete field and interval parameters. <br> 就是完整的字段与区间参数。

When the type of value is: <br>
当value参数的数据类型为：

- #### **String :**
Same as `The key parameter has field names and IPP`. FPP will be ignored.<br>
与上述仅有整数的情况下相同。小数位参数会被忽略。

- #### **Number :**
If the field type is integer, FPP will be ignored. Same as `The key parameter has field names and IPP`.<br>
如果字段类型为整数，则会无视小数部分区间参数，与整数区间参数时的情况相同
If the field type is double, Will generate a random decimal based on the interval parameter. <br>
如果字段类型为小数，则会根据区间参数生成一个随机小数。
```java
   // money为一个Double类型的字段，此映射等同于使用了@doubles(2,4,2,4)函数
   // money's type is double, same as "@doubles(2,4,2,4)"
   map.put("money|2-4.2-4" , 0); // => Before the decimal point: between 2 and 4, After the decimal point: length between 2 and 4. so, maybe: 2.123 , 3.2, 4.1234
   // money为一个Double类型的字段，此映射等同于使用了@doubles(2,4,2)函数
   // money's type is double, same as "@doubles(2,4,2)"
   map.put("money|2-4.2" , 0);   // => Before the decimal point: between 2 and 4, After the decimal point: length is 2. so, maybe: 2.12 , 3.22, 4.67
```
- #### **array or list :**
Same as `The key parameter has field names and IPP`. FPP will be ignored.<br>
与上述仅有整数的情况下相同。小数位参数会被忽略。

- #### **Map :**
Same as `The key parameter has field names and IPP`. FPP will be ignored.<br>
与上述仅有整数的情况下相同。小数位参数会被忽略。

- #### **other :**
Same as `The key parameter has field names and IPP`. FPP will be ignored.<br>
与上述仅有整数的情况下相同。小数位参数会被忽略。

## Register mapping
like this:
```java
// 映射表 map for mapping
Map<String, Object> map = new HashMap<>();
// Add a field mapping : age between 10 and 40
// 添加一个映射，年龄在10-40之间。
map.put("age|10-40" , 0);
// 记录类的映射
//方式1、使用javaBean封装
//Way 1、use javabean 
Mock.set(User.class , map);
//Way 2、use a mapping name. 
Mock.set("userMap", map);
```

# Mock.get
Let's talk about how to use Mock.get.<br>
来讲讲怎么使用Mock.get。

```java
//Way 1: if you set mock mapping by javabean type: Mock.set(Class, Map),  then you also need to use javabean type to get.
//Way 1: 如果是使用的javaBean记录的，使用javaBean获取
MockObject<User> mockObject = Mock.get(User.class);

//Way 1: if you set mock mapping by mapping name: Mock.set(String, Map),  then you also need to use mapping name to get
//Way 1: 或者你之前是使用map记录的，使用记录时保存的映射名获取
// ※ MockMapObject 对象实现了MockObject接口
// ※ MockMapObject extends MockObject<Map>
MockMapObject mockMapObject = Mock.get("userMap");
```

Then, get value by `MockObject`.<br>
接下来，通过`MockObject`获取你想得到的结果。


```java
// 获取一个结果，并使用Optional类进行封装。
Optional<T> get();
```

```java   
// 获取一个结果
T getOne();
```

```java
// 获取指定数量的多个结果，返回List集合
List<T> getList(int num);
```

```java
// 获取指定数量的多个结果，并根据给定规则进行转化，返回List集合
List<R> getList(int num , Function<T, R> mapper);
```

```java
// 获取指定数量的多个结果，返回Set集合
Set<T> getSet(int num);
```

```java
// 获取指定数量的多个结果，并根据给定规则进行转化，返回Set集合
Set<R> getSet(int num , Function<T, R> mapper);
```

```java
// 获取指定数量的多个结果，并根据给定规则转化为Map集合
Map<K,V> getMap(int num , Function<T,K> keyMapper, Function<T,V> valueMapper);
```
**※ *Since version 1.3, I have optimized the internal structure of the `MockObject` interface and added some parallel methods and collect methods based on Stream. You can now use Stream to perform some more flexible operations in version 1.3.*<br>
**※ 自1.3版本之后，我优化了`MockObject`接口内部结构，并增加了一些基于Stream的parallel方法、collect方法，您现在可以在1.3版本中使用Stream来执行一些更灵活的操作了。**

