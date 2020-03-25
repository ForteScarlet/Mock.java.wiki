# What is @Function | 什么是@函数
First look at an example: <br>
首先看一个示例:
```java
Map<String, Object> map = new HashMap<>();
map.put("name", "@cname");  // => A Chinese name, maybev: 谷梁懊.
map.put("title1", "@title"); // => Some English capital letters, maybe: Etdnjlhger
map.put("title2", "\"@title\".toUpperCase()"); // => Some English letters, and to upper case. maybe: HQVXUIK
```
The @title and @cname appearing above are one of the @ functions.<br>
上面出现的@title和@cname就是@函数的其中之一。

@Functions are all **public static** methods that appear in `MockUtil`. They will be dynamically loaded into the Mock for use.<br>
@函数是所有在`MockUtil`中出现的**公共静态**方法。他们会被动态的加载进Mock中以供使用。

So if you want to know what @functions are, you can take a look at the MockUtil class.<br> 
所以如果你想知道@函数都有哪些，你可以去看看MockUtil类。

like:
- `@name`, same as title(min, max) + " " + title(min, max)
- `@cname`, a Chinese name
- `@age`, number between 12 and 80
- `@integer`, number between 0 and 9
- `@integer(Integer len)`, number, length is parameter: len

