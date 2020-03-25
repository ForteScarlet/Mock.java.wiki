# Build a project 创建一个项目
## Use Maven 使用maven等自动项目构建方式
<p>You can use Maven or everything that supports `Maven` repositories, such as` Maven` or `Gradle`<br>
你可以使用Maven或者支持`Maven`仓库的一切构建方式，例如`Maven`或`Gradle`
<p>
Maven version reference 版本参考: ![[maven](https://search.maven.org/artifact/io.gitee.ForteScarlet/mock.java)](https://img.shields.io/maven-central/v/io.gitee.ForteScarlet/mock.java)

#### Maven
```xml
<dependency>
    <groupId>io.gitee.ForteScarlet</groupId>
    <artifactId>mock.java</artifactId>
    <version>${version}</version>
</dependency>
```
#### Gradle
```gradle
compile group: 'io.gitee.ForteScarlet', name: 'mock.java', version: '${version}'
```

## Use Jar 使用Jar
<p>You can import Jar packages directly. But note that this project depends on `commons-beanutils.commons-beanutils: 1.9.3`, you also need to download them at the same time. There are related jar packages in the [`dependencies`] (https://github.com/ForteScarlet/Mock.java/tree/idea-01/dependencies) folder in the repository.<br>
你可以直接导入Jar包。但是要注意，此项目依赖了`commons-beanutils.commons-beanutils:1.9.3`, 你同时需要下载他们。仓库中的 [`dependencies`](https://github.com/ForteScarlet/Mock.java/tree/idea-01/dependencies) 文件夹内有相关jar包。

## encoding 编码格式
<p>UTF-8 encoding is recommended.<br>
推荐使用utf-8的编码方式。


