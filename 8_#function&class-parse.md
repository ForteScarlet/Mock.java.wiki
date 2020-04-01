# #function & class parse | #函数与Class解析
In v1.7.0, I added #function and Class parsing<br>
在v1.7.0版本中，我增加了#function和Class解析

## \#function | #函数
#Functions are similar to @functions, and are filled as strings in Map values.<br>
#函数类似于@函数，都是作为字符串填在Map的value中的。<br>
E.g:<br>
例如：
```java
        // a map
        Map<String, Object> map = new HashMap<>();
        // put a name -> @name
        map.put("name", "@name");
        // set 'name_map'
        Mock.set("name_map", map);

        // a userMap
        Map<String, Object> userMap = new HashMap<>();
        // put a mapList -> name_map
        userMap.put("mapList", "#name_map");

        //set 'user_map'
        Mock.set("user_map", userMap);
        // get 'user_map'
        MockObject<Map> userMapMock = Mock.get("user_map");

        // show
        System.out.println(userMapMock.getOne());
```
In simple terms, the # function can map fields to MockMapObject objects with corresponding names. `'#xxx'` is similar to using `Mock.get ("xxx") for field` <br>
简单来说，#函数可以将字段映射给对应名称的MockMapObject对象。`'#xxx'`类似于给字段使用了`Mock.get("xxx")`

## Class parse | 类解析
Class parsing is similar to #function. #Function is obtained based on the string name, such as `Mock.get ('xxx')`, and class parsing can be understood as using classes to obtain, such as `Mock.set (Xxx. class) `<br>
类解析跟#函数类似，#函数是根据字符串名称取获取的，例如`Mock.get('xxx')`, 而类解析大概可以理解为使用类去获取，例如`Mock.set(Xxx.class)`
```java
Map<String, Object> userMap = new HashMap<>();
        userMap.put("name", "@cname");
        userMap.put("age|20-40", 0);
        userMap.put("email", "@email");
        userMap.put("password", "@word");
        // put Teacher.class
        userMap.put("teachers|1.10", Teacher.class);

        // set user
        Mock.set(User.class, userMap);

        // use emptyMap, just for test
        Mock.set(Teacher.class, Collections.emptyMap());

        // get user
        final MockObject<User> userMockObject = Mock.get(User.class);

        // get and show
        for (User user : userMockObject.getList(3)) {
            System.out.println(user);
            System.out.println("teacher length: " + user.getTeachers().size());
            System.out.println();
        }

```
