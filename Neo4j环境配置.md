## #1 下载最新版Neo4j

可以从官网下载相应的包，[Download](https://neo4j.com/download/)

也可以尝试使用docker，Neo4j官方提供相应的docker，但根据实际测试，在性能上没有上面那种好。

## #2 下载APOC插件

下载Neo4j的APOC插件[apoc-4.2.0.0-all.jar](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases/download/4.2.0.0/apoc-4.2.0.0-all.jar). 当前已测试4.2.0.0版本，其他版本未测。

## #3 新建Neo4j图数据库

新建图数据库并设置密码为password，请勿修改为其他密码！
![set database](https://github.com/wh1t3p1g/tabby/blob/master/doc/Xnip2021-01-19_17-51-42.jpg)

## #4 配置新建的图数据库
打开配置文件，添加以下配置
```
apoc.import.file.enabled=true
apoc.import.file.use_neo4j_config=false
```
修改配置文件中的以下配置，这里的配置可以根据实际使用的机器内存进行修改，以下配置是我16g内存下的配置
```
dbms.memory.heap.initial_size=1G
dbms.memory.heap.max_size=4G
dbms.memory.pagecache.size=4G
dbms.security.procedures.unrestricted=jwt.security.*,apoc.*
```
另外，也可以通过官方的neo4j-admin来推荐配置内存大小，https://neo4j.com/docs/operations-manual/current/tools/neo4j-admin/neo4j-admin-memrec/
![set settings](https://github.com/wh1t3p1g/tabby/blob/master/doc/Xnip2021-01-19_17-59-04.jpg)

打开插件的目录，把下载的apoc插件的jar文件复制到该目录下

![set plugin](https://github.com/wh1t3p1g/tabby/blob/master/doc/Xnip2021-01-19_17-59-25.jpg)

![set plugin1](https://github.com/wh1t3p1g/tabby/blob/master/doc/Xnip2021-01-19_18-00-31.jpg)

## #5 检查配置是否完成
启动图数据库并打开Neo4j Brower

查询`CALL apoc.help('all')`
![check](https://github.com/wh1t3p1g/tabby/blob/master/doc/Xnip2021-01-19_18-05-41.jpg)

## #6 图数据库索引配置

为了加快导入/删除的速度，这里提前对节点进行索引建立
```
CREATE CONSTRAINT c1 IF NOT EXISTS ON (c:Class) ASSERT c.ID IS UNIQUE;
CREATE CONSTRAINT c2 IF NOT EXISTS ON (c:Class) ASSERT c.NAME IS UNIQUE;
CREATE CONSTRAINT c3 IF NOT EXISTS ON (m:Method) ASSERT m.ID IS UNIQUE;
CREATE CONSTRAINT c4 IF NOT EXISTS ON (m:Method) ASSERT m.SIGNATURE IS UNIQUE;
CREATE INDEX index1 IF NOT EXISTS FOR (m:Method) ON (m.NAME);
CREATE INDEX index2 IF NOT EXISTS FOR (m:Method) ON (m.CLASSNAME);
CREATE INDEX index3 IF NOT EXISTS FOR (m:Method) ON (m.NAME, m.CLASSNAME);
CREATE INDEX index4 IF NOT EXISTS FOR (m:Method) ON (m.NAME, m.NAME0);
CREATE INDEX index5 IF NOT EXISTS FOR (m:Method) ON (m.SIGNATURE);
CREATE INDEX index6 IF NOT EXISTS FOR (m:Method) ON (m.NAME0);
CREATE INDEX index7 IF NOT EXISTS FOR (m:Method) ON (m.NAME0, m.CLASSNAME);
:schema //查看表库
:sysinfo //查看数据库信息
```
如果经过很多的导入/删除操作，图数据库占用了很多的硬盘存储，那么可以将原有的图数据库删除，重新按照上面的步骤新建图数据库。
删除所有约束
```
DROP CONSTRAINT c1;
DROP CONSTRAINT c2;
DROP CONSTRAINT c3;
DROP CONSTRAINT c4;
DROP INDEX index1;
DROP INDEX index2;
DROP INDEX index3;
DROP INDEX index4;
DROP INDEX index5;
DROP INDEX index6;
DROP INDEX index7;
```


