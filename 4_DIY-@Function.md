# register new @Function | 注册自定义@函数

Sometimes, the method in MockUtil I provided may not meet your needs, then at this time, you need a window that can be extended and strengthened by @function. In v1.1, I added this feature. (This feature has a small number of tests, there may be many bugs). <br>
有时候，我提供的MockUtil中的方法可能无法满足您的需求，那么这时候，就需要一个可以对@函数进行扩展、加强的窗口。在v1.1版本中，我添加了这个功能。(这个功能测数量很少，可能会存在很多bug)


### 1· Get custom @function loader | 获取自定义@函数加载器

```java
//获取@函数加载器 // get custom @function laoder
MethodLoader methodLoader = Mock.mockMethodLoader();
```

Function loader supports chain loading and one-time loading. <br>
函数加载器支持链式加载，也支持一次性加载。<br>

chain: <br>
链式：

```java
LoadResults loadResults = methodLoader
		// 添加指定类中的指定方法名的方法 
                // The method of the specified method name in the specified class
                .append(Demo1.class, "testMethod")
    		// 添加指定类中的多个指定方法名的方法 
                // A method with multiple specified method names in the specified class
                .appendByNames(Demo2.class, new String[]{"method1" , "method2"})
    		// 添加指定类中的多个符合指定正则规则的方法
                // Multiple methods in the specified class that match the specified regular rule
                .appendByRegex(Demo3.class, "[a-zA-Z]+")
    		// 还有很多...敬请查阅API文档
                // And more... check out the API documentation or view the source code
                
                // 不要忘了加载
                // do not forget .load()
                .load();
```

> 使用链式加载的时候，请务必记住在结尾使用load()进行加载，否则方法集将无法被加载，而是一直留存在等待区。

one-time: <br>
非链式：

```java
methodLoader.add(Demo1.class, "testMethod");
```

通过以上代码可以发现，加载完成后都会有一个` LoadResults` 类作为返回值，这个类是在方法加载后的一个加载报告封装类，通过`LoadResults` 可以获取到刚刚加载的方法谁成功了，谁失败了，失败了的方法为什么失败等信息：

```java
 		
Map<Boolean, Set<Method>> map = loadResults.loadResults();     // 加载的方法集根据成功与否分组
Set<Method> successMethods = loadResults.loadSuccessResults(); // 加载成功的方法集
Map<Method, Exception> whyFailMap = loadResults.whyFail();     // 加载失败的方法以及抛出的异常
int successNum = loadResults.successNums(); // 成功的个数
int failNum = loadResults.failNums();       // 失败的个数
```

If the loading is successful, this method can be used directly in the mapping with @ at the beginning as the use of the @ function~ <br>
假若加载成功后，则此方法便可以直接在映射中直接用@开头作为使用@函数使用了~

