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

### 特殊实际场景举例

#1 仅生成 jdk 的代码属性图

```
tabby.build.isJDKProcess              = false
tabby.build.withAllJDK                = false
tabby.build.excludeJDK                = false
tabby.build.isJDKOnly                 = true
```

#2 生成图时加入部分 jdk 依赖

```
tabby.build.isJDKProcess              = true
tabby.build.withAllJDK                = false
tabby.build.excludeJDK                = false
tabby.build.isJDKOnly                 = false
```

默认加入3个基础 jdk 依赖，如需加入所有 jdk 依赖，则置 `tabby.build.withAllJDK` 为 true

#3 生成图时选择特殊的 jdk 依赖

有些情况，我们并不想使用当前运行的 jdk 版本的依赖，而想直接分析特定版本的 jdk 依赖。

```
tabby.build.isJDKProcess              = false
tabby.build.withAllJDK                = false
tabby.build.excludeJDK                = true
tabby.build.isJDKOnly                 = false
```
并且在 target 目录放入指定要分析的 jdk 依赖即可。


## #4 使用案例分享

- [现有利用链覆盖](https://github.com/wh1t3p1g/tabby/wiki/%E7%8E%B0%E6%9C%89%E5%88%A9%E7%94%A8%E9%93%BE%E8%A6%86%E7%9B%96)
- [如何高效的挖掘Java反序列化利用链？](https://blog.0kami.cn/2021/03/14/java-how-to-find-gadget-chains/)