## #1 前置基础

Tabby减少了在代码层面的人工检索，但仍然需要你有以下基础：

- Java语言的基础，知道你目的是什么！譬如知道该将什么函数作为sink函数
- 相关漏洞的基础，比如Java反序列化利用链的原理
- Neo4j的[查询语法基础](https://neo4j.com/docs/cypher-manual/current/clauses/)

## #2 功能介绍

Tabby实现了将Jar/War/Class文件转化为代码属性图的功能（类似codeql），你可以在生成的代码属性图中去寻找你想要的利用路径。

这里可以用Tabby来完成：

- Java反序列化利用链的查找
- 符合特定条件的函数查找
- 其他，开动你的小脑瓜子，在源码层面探索未知问题！

## #3 基础使用方法

### update
1.1.1版本后采用配置文件的方式, 位于config/settings.properties
```
# 是否开启图数据生成
tabby.build.enable                    = true
# jdk settings 同之前的解释一样
tabby.build.isJDKProcess              = true
tabby.build.withAllJDK                = false
tabby.build.excludeJDK                = false
tabby.build.isJDKOnly                 = false

# dealing fatjar
tabby.build.checkFatJar               = true

# 默认是应用语义分析的方式，这里改成true之后不进行语义分析，仅生成全量调用图
tabby.build.isFullCallGraphCreate     = true

# targets to analyse
tabby.build.target                    = path/to/target
# 有些情况需要某些依赖，但是又不想分析这些依赖，此时可以放到lib目录下
tabby.build.libraries                 = path/to/lib

# load to neo4j 是否开启图数据导入neo4j
tabby.load.enable                     = false

# debug
tabby.debug.details                   = false
tabby.debug.inner.details             = false
```
运行方式
```bash
java -Xmx6g -jar tabby.jar
```

内存大小根据实际情况进行调整

### old 已废弃

Tabby有以下几个参数配置：
- --isJDKOnly 仅对当前运行的jre环境进行分析
- --isJDKProcess 在处理目标jar文件时，同时添加当前jre环境进行分析，当前仅添加3个jar文件，如果需要分析全量的jdk依赖，则再添加--withAllJDK参数
- --excludeJDK 对于分析不依赖当前jre环境的jar文件时，排除当前jre环境的依赖
- --isSaveOnly 仅做cache数据导入Neo4j数据库的操作
- --checkFatJar 针对类似springboot打包后的fatjar进行相应的classes/jar载入

Java运行jar时的内存最大值配置，当前测试过的环境下6g可以完成4w多类的分析
- -Xmx6g JVM配置最大内存6g

Tabby支持增量的方式进行分析，每次分析完，下一次出现同样的Jar包名将不重新分析。如果想重新分析，可以删除以下两个文件
- rules/ignores.json
- cache/graphdb.mv.db

举几个例子：
#### 代码属性图生成

1. 对cases/jars目录下的所有jar包进行分析，同时分析过程中添加当前运行jre环境
```bash
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar cases/jars --isJDKProcess
# 全量JDK依赖分析
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar cases/jars --isJDKProcess --withAllJDK
```
2. 对cases/jars目录下的所有jar包进行分析，但不分析当前的jre环境
```bash
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar cases/jars
```
3. 对cases/jars目录下的所有jar包进行分析，并且不使用当前的jre环境。这种情况仅适用于分析其他版本的jre依赖，所以需要在当前目标目录下添加目标jre环境rt.jar和jce.jar文件
```bash
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar cases/jars --excludeJDK
```
3. 仅分析当前的jre环境
```bash
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar --isJDKOnly
```
4. 针对fatjar进行分析

```bash
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar target.jar --checkFatJar
# 连同JDK依赖进行分析
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar target.jar --checkFatJar --isJDKProcess
```
#### 代码属性图导入
将当前生成的graphdb文件中的内容，导入到neo4j图数据库中
```bash
java -Xmx6g -jar target/tabby-0.0.1-SNAPSHOT.jar --isSaveOnly
```

## #4 使用案例分享

- [现有利用链覆盖](https://github.com/wh1t3p1g/tabby/wiki/%E7%8E%B0%E6%9C%89%E5%88%A9%E7%94%A8%E9%93%BE%E8%A6%86%E7%9B%96)
- [如何高效的挖掘Java反序列化利用链？](https://blog.0kami.cn/2021/03/14/java-how-to-find-gadget-chains/)