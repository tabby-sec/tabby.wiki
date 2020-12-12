# #1 soot基础对象
### SootMethod、SootClass、SootField

这三个分别描述类、类函数、类属性，我们的分析也主要围绕这三个对象展开

### Body

每个SootMethod都有一个Body，这里我用到的比较多的是JimpleBody。

Body包含三种chains，`Units chain`、`Locals chain`、`Traps chain`

`Units`包含stmt语句，Jimple类型大概有14种类型stmt的实现

`Locals`表示当前Body中的变量，一般`Local`对象指代一个变量

`Traps`表示函数中的异常处理块

一般获取Body的方法

```java
JimpleBody body = (JimpleBody) sootMethod.retrieveActiveBody();
```

### Value

soot中的data表示，包括

- `Local`s：指代变量
- `Constant`s ：指代常量，有intConstant、StringConstant等
- Expressions（`Expr`）：表达式，可能会有运算表达式、也可能是函数调用表达式
- `ParameterRef`s, `CaughtExceptionRef`s and `ThisRef`s：这些都会在函数前面几行申明，当前的r0变量是this，r1变量是入参等

### Boxes

指代指针，比如`ValueBox`为某个`Value`对象的指针，`UnitBox`为某个Unit的指针 

针对一个Unit对象，我们可以获取其当前Boxes

```java
public List getUseBoxes(); // 获取当前Unit中使用的box
public List getDefBoxes(); // 获取当前Unit中定义的box
public List getUseAndDefBoxes();
```

这里的UseBoxes包括

- `ImmediateBox`表示函数调用中的入参，如`a.func(b)`，此时的ImmediateBox就指向b
- `LocalBox`表示变量的指针
- `Expr`当前的表达式也是UseBoxes里的一种

这里的DefBoxes，一般出现在AssignStmt语句中，表示左边的参数指向

# #2 Soot基础配置
## Soot的配置方式

Soot的配置方法有两种

### 1. 参数方式

```java
soot.Main.main(new String[]{
                    "-v",
                    "-keep-line-number",
                    "-src-prec", "J", // 优先处理Jimple 格式
                    "-soot-classpath", String.join(File.pathSeparator, jdkDependencies),
                    "-prepend-classpath", // 优先载入soot classpath
                    "-w",
                    "-p", "bb", "off",
                    "-p", "jj.ls", "on",
                    "-p", "wjtp.classTransformer", "on",
                    "-p", "jtp.callGraphTransformer", "off",
                    "-output-dir", output,
                    "-output-format", "J",
                    "-process-dir", target,
            });
```

以命令行指定的这种方式来嵌入Soot的基本配置

### 2. 函数调用方式

```java
				G.reset();
        log.info(Scene.v().defaultClassPath());
        Options.v().set_verbose(true); // 打印详细信息

        Options.v().set_prepend_classpath(true); // 优先载入soot classpath
        Options.v().set_keep_line_number(true); // 记录文件行数
        Options.v().set_src_prec(Options.src_prec_J); // 优先处理Jimple 格式
        Options.v().set_output_dir(output); // 设置IR Jimple的输出目录
        Options.v().set_output_format(Options.output_format_jimple); // 输出Jimple格式
        Options.v().set_validate(true);
        Options.v().set_whole_program(true);// 开启 过程间分析
        Options.v().set_no_writeout_body_releasing(true);
```

Options对象来设置Soot的配置

## 基础配置

介绍一下我用到的一些Soot配置，以函数调用的方式来解释

```java
Options.v().set_verbose(true); // 打印详细信息 对应 -v
Options.v().set_prepend_classpath(true); // 优先载入soot classpath -prepend-classpath
Options.v().set_keep_line_number(true); // 记录文件行数 -keep-line-number
Options.v().set_src_prec(Options.src_prec_J); // 优先处理Jimple 格式  -src-prec J
Options.v().set_output_dir(output); // 设置IR Jimple的输出目录 -output-dir
Options.v().set_output_format(Options.output_format_jimple); // 输出Jimple格式 -output-format
Options.v().set_validate(true);
Options.v().set_whole_program(true);// 开启 过程间分析 -w
Options.v().set_no_writeout_body_releasing(true);// 生成中间文件后不释放Method的body

// soot的分析是分阶段的，你可以单独设置哪些阶段开启，比如开启我们自己的transformer
PackManager.v() // 设置自己的transformer，来进行分析
      .getPack("wjtp")
      .add(new Transform("wjtp.classTransformer", new ClassInfoTransformer()));
PhaseOptions.v().setPhaseOption("jj", "on"); //
PhaseOptions.v().setPhaseOption("wjtp.classTransformer", "on");
```

更多的配置看[https://www.sable.mcgill.ca/soot/tutorial/usage/](https://www.sable.mcgill.ca/soot/tutorial/usage/)

# #3 Soot数据流分析
## 怎么使用Soot框架进行分析？

这里我总结出了两种方式：

### 1. 使用Transformer

Soot支持使用扩展Transformer的方式，嵌入IR生成的过程

我们只需继承`BodyTransformer`和`SceneTransformer`，并实现`internalTransform`函数

这里的`BodyTransformer`面向每个待分析的Method Body，而`SceneTransformer`面向每个待分析的Class。所以根据需要，扩展两个Transformer，实现自己的分析代码，从而实现Java代码的分析，这里的缺点是我们不能控制哪些Class来进行分析，可能存在遗漏

### 2. 针对SootMethod进行分析

这个方法也是Tabby实现的方式，首先获取需要分析的SootMethod，然后通过获取Body对象进行分析

第一步，通过classloader的方式，获取所有的class对象名

第二步，使用soot获取到SootClass对象，`Scene.v().getSootClass(classname);`

第三步，通过SootClass对象获取SootMethod对象`SootClass.getMethods()`

第四步，从SootMethod对象中，获取Body对象`SootMethod.retrieveActiveBody();`

获取到Body对象后，我们就能对当前函数进行分析了

## Soot的数据流分析

这部分参见[https://github.com/soot-oss/soot/wiki/Implementing-an-intra-procedural-data-flow-analysis-in-Soot](https://github.com/soot-oss/soot/wiki/Implementing-an-intra-procedural-data-flow-analysis-in-Soot)

Soot的教程里的这个例子已经讲的比较清楚了，如果还是对分析有所疑问，可以扩展看看Soot的分析实现，位于`soot.jimple.toolkits`下，比如域不敏感的指针分析`LocalMayAliasAnalysis`实现