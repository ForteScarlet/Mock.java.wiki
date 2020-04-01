# List interval parameters | List区间参数
> v1.7.0 update | v1.7.0 更新

## In old version | 旧版本中
E.g:<br>
例如：
```java
        Map<String, Object> userMap = new HashMap<>();
        userMap.put("name", "@cname");
        userMap.put("teachers|1-5.10-20", Teacher.class);
```
It can be seen that the teachers field needs to obtain a list of class `Teacher`. At this time, the length of the list is between` 1-5`, and `10-20` will be ignored.<br>
可以看到，teachers字段要获取一个`Teacher`类的list，这时候，list的长度在`1-5`之间，而`10-20`将会被忽略掉。

## In v1.7.0 version | v1.7.0更新后
Still the example above, the final length interval of the teachers field is either between `1-5` or` 10-20`. A range will be randomly selected to use.<br>
还是上面的那个例子，teachers字段最终的长度区间，要么在`1-5`之间，要么在`10-20`之间，会随机挑选一个区间去使用。<br>
利用这一点，你可以创造出一个“自我嵌套”的Mock类，例如：
```java
        Map<String, Object> userMap = new HashMap<>();
        userMap.put("name", "@cname");
        // put itself
        userMap.put("users|1-2.0", User.class);
```
In the result at this time, each time a User object is generated, he has a 50% probability to generate a User object with a length of 1-2 for the field `users`.<br>
此时的结果中，每次生成一个User对象, 他都有50%的概率为字段`users`生成一个长度为`1-2`的User对象。

> Note, however, that self-nesting always has the risk of stack overflow similar to recursion, and the larger the number interval, the higher the probability. (Basically larger than 3-5 is inevitable.)<br>但是请注意，无论如何，自我嵌套永远有类似于递归的堆栈溢出风险，且数量区间越大，概率越高。（基本上大于个3-5就是必然了。）




