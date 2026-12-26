<!--
# Interpreters
-->

# 解释器

{{ video_embed | replace("%%VID%%", "OKcCiMV2dQA")}}

<!--
A skilled artisan must understand the tools with which they work. A carpenter
needs to understand saws and planes. A chef needs to understand knives and pots.
A programmer, among other tools, needs to understand the compilers that
implement the programming languages they use.
-->

技艺精湛的工匠必须了解自己所使用的工具。木匠需要了解锯子和刨子，厨师需要了解刀具和锅具。
程序员除了其他工具之外，也需要了解实现自己所用编程语言的编译器。

<!--
A full understanding of compilation requires a full course or two. So here,
we're going to take a necessarily brief look at how to implement programming
languages. The goal is to understand some of the basic implementation
techniques, so as to demystify the tools you're using. Although you might never
need to implement a full general-purpose programming language, it's highly
likely that at some point in your career you will want to design and implement
some small, special-purpose language. Sometimes those are called
*domain-specific languages* (DSLs). What we cover here should help you with that
task.
-->

全面理解编译原理需要一到两门完整的课程。因此在这里，我们只能简要地看一看如何实现编程语言。
目标是理解一些基本的实现技术，从而揭开你所使用工具的神秘面纱。
虽然你可能永远不需要实现一门完整的通用编程语言，但在职业生涯的某个时刻，
你很可能会想要设计和实现某种小型的专用语言。这类语言有时被称为【领域特定语言|Domain-Specific Language】（DSL）。
我们在这里介绍的内容应该能帮助你完成这项任务。

<!--
A *compiler* is a program that implements a programming language. So is an
*interpreter*. But they differ in their implementation strategy.
-->

【编译器|Compiler】是实现编程语言的程序，【解释器|Interpreter】也是。
但它们的实现策略不同。

<!--
A compiler's primary task is *translation*. It takes as input a *source program*
and produces as output a *target program*. The source program is typically
expressed in a high-level language, such as Java or OCaml. The target program is
typically expressed in a low-level language, such as MIPS or x86 assembly. Then
the compiler's job is done, and it is no longer needed. Later the OS helps to
load and execute the target program. Typically, a compiler results in
higher-performance implementations.
-->

编译器的主要任务是【翻译|Translation】。它以【源程序|Source Program】作为输入，
生成【目标程序|Target Program】作为输出。源程序通常用高级语言编写，例如 Java 或 OCaml。
目标程序通常用低级语言编写，例如 MIPS 或 x86 汇编。随后编译器的工作就结束了，不再需要它。
之后操作系统会负责加载并执行目标程序。通常，编译器能带来性能更高的实现。

<!--
An interpreter's primary task is *execution*. It takes as input a source program
and directly executes that program without producing any target program. The OS
actually loads and executes the interpreter, and the interpreter is then
responsible for executing the program. Typically, an interpreter is easier to
implement than a compiler.
-->

解释器的主要任务是【执行|Execution】。它以源程序作为输入，并直接执行该程序，而不生成任何目标程序。
实际上是操作系统加载并执行解释器，然后由解释器负责执行源程序。
通常，解释器比编译器更容易实现。

<!--
It's also possible to implement a language using a mixture of compilation and
interpretation. The most common example of that involves *virtual machines* that
execute *bytecode*, such as the Java Virtual Machine (JVM) or the OCaml virtual
machine (which used to be called the Zinc Machine). With this strategy, a
compiler translates the source language into bytecode, and the virtual machine
interprets the bytecode.
-->

也可以混合使用编译和解释来实现一门语言。最常见的例子是执行【字节码|Bytecode】的【虚拟机|Virtual Machine】，
例如 Java 虚拟机（JVM）或 OCaml 虚拟机（过去称为 Zinc Machine）。
采用这种策略时，编译器先将源语言翻译为字节码，再由虚拟机解释执行这些字节码。

<!--
High-performance virtual machines, such as Java's HotSpot, take this a step
further and embed a compiler inside the virtual machine. When the machine
notices that a piece of bytecode is being interpreted frequently, it uses the
compiler to translate that bytecode into the language of the machine (e.g., x86)
on which the machine is running. This is called *just-in-time compilation*
(JIT), because code is being compiled just before it is executed.
-->

高性能虚拟机（例如 Java 的 HotSpot）更进一步，在虚拟机内部嵌入了一个编译器。
当虚拟机发现某段字节码被频繁解释执行时，就会用编译器将该字节码翻译成当前运行机器的本地语言（例如 x86）。
这被称为【即时编译|Just-In-Time Compilation】（JIT），因为代码是在即将执行之前才被编译的。

{{ video_embed | replace("%%VID%%", "ei5hwusIV-8")}}

<!--
A compiler goes through several phases as it translates a program:
-->

编译器在翻译程序时会经历若干阶段：

<!--
**Lexing.** During lexing, the compiler transforms the original source code of
the program from a sequence of characters to a sequence of *tokens*. Tokens are
adjacent characters that have some meaning when grouped together. You might
think of them analogously to words in a natural language. Indeed, keywords such
as `if` and `match` would be tokens in OCaml. So would constants such as `42`
and `"hello"`, variable names such as `x` and `lst`, and punctuation such as
`(`, `)`, and `->`. Lexing typically removes whitespace, because it is no longer
needed once the tokens have been identified. (Though in a whitespace-sensitive
language like Python, it would need to be preserved.)
-->

**词法分析。** 在词法分析阶段，编译器将程序的原始源代码从字符序列转换为【记号|Token】序列。
记号是组合在一起具有某种含义的相邻字符。你可以把它们类比为自然语言中的单词。
实际上，`if` 和 `match` 这样的关键字在 OCaml 中就是记号；`42` 和 `"hello"` 这样的常量、
`x` 和 `lst` 这样的变量名，以及 `(`、`)` 和 `->` 这样的标点符号也是记号。
词法分析通常会移除空白字符，因为一旦识别出记号就不再需要它们了。（不过在像 Python 这样对空白敏感的语言中，
空白字符需要保留。）

<!--
**Parsing.** During parsing, the compiler transforms the sequence of tokens into
a tree called the *abstract syntax tree* (AST). As the name suggests, this tree
abstracts from the *concrete syntax* of the language. Recall that abstraction
can mean "forgetting about details." The AST typically forgets about concrete
details. For example:
-->

**语法分析。** 在语法分析阶段，编译器将记号序列转换为一棵称为【抽象语法树|Abstract Syntax Tree】（AST）的树。
顾名思义，这棵树从语言的【具体语法|Concrete Syntax】中抽象而来。
回想一下，抽象可以理解为「忽略细节」。AST 通常会忽略具体的语法细节。例如：

<!--
* In `1 + (2 + 3)` the parentheses group the right-hand addition operation,
  indicating it should be evaluated first. A tree can represent that as follows:
  ```
     +
    / \
   1   +
      / \
     2   3
  ```
  Parentheses are no longer needed, because the structure of the tree encodes
  them.
-->

* 在 `1 + (2 + 3)` 中，括号将右侧的加法运算分组，表示它应当先求值。一棵树可以这样表示它：
  ```
     +
    / \
   1   +
      / \
     2   3
  ```
  括号不再需要了，因为树的结构已经编码了这一信息。

<!--
* In `[1; 2; 3]`, the square brackets delineate the beginning and end of the
  list, and the semicolons separate the list elements. A tree could represent
  that as a node with several children:
  ```
     list
    /  |  \
   1   2   3
  ```
  The brackets and semicolons are no longer needed.
-->

* 在 `[1; 2; 3]` 中，方括号界定了列表的开始与结束，分号分隔了列表元素。一棵树可以将其表示为带有多个子节点的节点：
  ```
     list
    /  |  \
   1   2   3
  ```
  方括号和分号不再需要了。

<!--
* In `fun x -> 42`, the `fun` keyword and `->` punctuation mark separate the
  arguments and body of the function from the surrounding code. A tree can
  represent that as a node with two children:
  ```
    function
    /     \
   x       42
  ```
  The keyword and punctuation are no longer needed.
-->

* 在 `fun x -> 42` 中，`fun` 关键字和 `->` 标点将函数的参数与函数体同周围代码分隔开。
  一棵树可以将其表示为带有两个子节点的节点：
  ```
    function
    /     \
   x       42
  ```
  关键字和标点符号不再需要了。

<!--
An AST thus represents the structure of a program at a level that is easier for
the compiler writer to manipulate.
-->

因此，AST 在一个更便于编译器编写者操作的层次上表示了程序的结构。

<!--
**Semantic analysis.** During semantic analysis, the compiler checks to see
whether the program is meaningful according to the rules of the language that
the compiler is implementing. The most common kind of semantic analysis is type
checking: the compiler analyzes the types of all the expressions that appear in
the program to see whether there is a type error or not. Type checking typically
requires producing a data structure called a *symbol table* that maps
identifiers (e.g., variable names) to their types. As a new scope is entered,
the symbol table is extended with new bindings that might shadow old bindings;
and as the scope is exited, the new bindings are removed, thus restoring the old
bindings. So a symbol table blends features of a dictionary and a stack data
structure.
-->

**语义分析。** 在语义分析阶段，编译器检查程序按照其所实现语言的规则是否具有意义。
最常见的语义分析是类型检查：编译器分析程序中出现的所有表达式的类型，以判断是否存在类型错误。
类型检查通常需要生成一个名为【符号表|Symbol Table】的数据结构，用于将标识符（例如变量名）映射到它们的类型。
进入新作用域时，符号表会扩展新的绑定（这些绑定可能会遮蔽旧的绑定）；
退出作用域时，新绑定会被移除，从而恢复旧的绑定。因此，符号表融合了字典和栈两种数据结构的特点。

<!--
Besides type checking, there are other kinds of semantic analysis. Examples
include the following:
-->

除了类型检查之外，还有其他种类的语义分析。例如：

<!--
* checking whether the branches of an OCaml pattern match are exhaustive,
* checking whether a C `break` keyword occurs within the body of a loop, and
* checking whether a Java field marked `final` has been initialized by the end
  of a constructor.
-->

* 检查 OCaml 模式匹配的分支是否穷尽，
* 检查 C 语言的 `break` 关键字是否出现在循环体内部，以及
* 检查 Java 中标记为 `final` 的字段是否在构造函数结束前完成了初始化。

<!--
You can think of parsing as "checking to see whether a program is
meaningful"&mdash;which is how we just defined semantic analysis. So the
distinction between parsing and semantic analysis is more about convenience:
parsing does enough work to implement the production of an AST, and semantic
analysis does the rest of the work.
-->

你也可以把语法分析理解为「检查程序是否具有意义」——这正是我们刚才对语义分析的定义。
因此，语法分析与语义分析之间的界限更多是出于方便：语法分析完成足以生成 AST 的工作，
而语义分析完成其余的工作。

<!--
Sometimes semantic analysis is even necessary to fully determine what the AST
should be! Consider, for example, the expression `(foo) - bar` in a C-like
language. It might be:
-->

有时，甚至需要语义分析才能完全确定 AST 应该是什么样！例如，考虑类 C 语言中的表达式 `(foo) - bar`。
它可能是：

<!--
* the unary negation of a variable `bar`, cast to the type `foo`, or
* the binary subtraction operation with operands `foo` and `bar`, where the
  parentheses were gratuitous.
-->

* 对变量 `bar` 取一元负号后再强制转换为类型 `foo`，或者
* 以 `foo` 和 `bar` 为操作数的二元减法运算，其中的括号是多余的。

<!--
Until enough semantic analysis has been done to figure out whether `foo` is a
variable name or a type name, the compiler doesn't know which AST to generate.
In such situations, the parser typically produces an AST in which some tree
nodes represent the ambiguous syntax, then the semantic analysis phase rewrites
the tree to be unambiguous.
-->

在完成足够的语义分析、弄清 `foo` 是变量名还是类型名之前，编译器不知道应该生成哪一棵 AST。
在这种情况下，语法分析器通常会生成一棵部分节点表示二义性语法的 AST，
然后由语义分析阶段将这棵树重写为无二义性的形式。

<!--
**Translation to intermediate representation.** After semantic analysis, a
compiler *could* immediately translate the AST (augmented with symbol tables)
into the target language. But if the same compiler wanted to produce output for
multiple targets (e.g., for x86 and ARM and MIPS), that would require defining a
translation from the AST to each of the targets. In practice, compilers
typically don't do that. Instead, they first translate the AST to an
intermediate representation (IR). Think of the IR as a kind of abstraction of
many assembly languages. Many source languages (e.g., C, Java, OCaml) could be
translated to the same IR, and from that IR, many target language outputs (e.g.,
x86, ARM, MIPS) could be produced.
-->

**翻译为中间表示。** 在语义分析之后，编译器**可以**立即将 AST（附带符号表）翻译为目标语言。
但如果同一个编译器想要为多个目标平台（例如 x86、ARM 和 MIPS）生成输出，
那就需要为每个目标定义从 AST 到该目标的翻译。实践中，编译器通常不这样做。
相反，它们会先将 AST 翻译为【中间表示|Intermediate Representation】（IR）。
你可以把 IR 看作对多种汇编语言的一种抽象。多种源语言（例如 C、Java、OCaml）可以翻译为同一个 IR，
而从这个 IR 又可以生成多种目标语言输出（例如 x86、ARM、MIPS）。

<!--
An IR language typically has *abstract machine instructions* that accomplish
conceptually simple tasks: loading from or storing to memory, performing binary
operations, calling and returning, and jumping to other instructions. The
abstract machine typically has an unbounded number of registers available for
use, much like a source program can have an unbounded number of variables. Real
machines, however, have a finite number of registers, which is one way in which
the IR is an abstraction.
-->

IR 语言通常包含【抽象机指令|Abstract Machine Instruction】，用于完成概念上很简单的任务：
从内存加载或向内存存储、执行二元运算、调用与返回，以及跳转到其他指令。
抽象机通常拥有无限数量的可用寄存器，就像源程序可以拥有无限数量的变量一样。
然而真实机器只有有限数量的寄存器，这也是 IR 作为一种抽象的体现之一。

<!--
**Target code generation.** The final phase of compilation is to generate target
code from the IR. This phase typically involves selecting concrete machine
instructions (such as x86 opcodes), and determining which variables will be
stored in memory (which is slow to access) vs. processor registers (which are
fast to access but limited in number). As part of code generation, a compiler
therefore attempts to *optimize* the performance of the target code. Some
examples of optimizations include:
-->

**目标代码生成。** 编译的最后一个阶段是从 IR 生成目标代码。
该阶段通常涉及选择具体的机器指令（例如 x86 操作码），以及决定哪些变量存放在内存（访问较慢）中，
哪些存放在处理器寄存器（访问较快但数量有限）中。因此，作为代码生成的一部分，
编译器会尝试【优化|Optimize】目标代码的性能。优化的一些例子包括：

<!--
* eliminating array bounds checks, if they are provably guaranteed to succeed;
* eliminating redundant computations;
* replacing a function call with the body of the function itself, suitably
  instantiated on the arguments, to eliminate the overhead of calling and
  returning; and
* re-ordering machine instructions so that (e.g.) slow reads from memory are
  begun before their results are needed, and doing other instructions in the
  meanwhile that do not need the result of the read.
-->

* 如果可以证明数组越界检查必定会成功，就消除它们；
* 消除冗余计算；
* 用函数体本身（在参数上适当实例化）替换函数调用，以消除调用和返回的开销；以及
* 重新排序机器指令，例如在需要结果之前就提前发起较慢的内存读取，同时执行其他不依赖该读取结果的指令。

<!--
**Groups of Phases.** The phases of compilation can be grouped into two or three
pieces:
-->

**阶段的分组。** 编译的各个阶段可以归为两到三个部分：

<!--
* The *front end* of the compiler does lexing, parsing, and semantic analysis.
  It produces an AST and associated symbol tables. It transforms the AST into an
  IR.
-->

* 编译器的【前端|Front End】负责词法分析、语法分析和语义分析。它生成 AST 及相关的符号表，
  并将 AST 转换为 IR。

<!--
* The *middle end* (if it exists) of the compiler operates on the IR. Usually
  this involves performing optimizations that are independent of the target
  language.
-->

* 编译器的【中端|Middle End】（如果存在）在 IR 上进行操作。通常这涉及执行与目标语言无关的优化。

<!--
* The *back end* of the compiler does code generation, including further
  optimization.
-->

* 编译器的【后端|Back End】负责代码生成，包括进一步的优化。

<!--
**Interpretation Phases.** An interpreter works like the front (and possibly
middle) end of a compiler. That is, an interpreter does lexing, parsing, and
semantic analysis. It might then immediately begin executing the AST, or it
might transform the AST into an IR and begin executing the IR.
-->

**解释阶段。** 解释器的工作方式类似于编译器的前端（可能还包括中端）。
也就是说，解释器执行词法分析、语法分析和语义分析。之后它可能立即开始执行 AST，
也可能将 AST 转换为 IR 再开始执行 IR。

<!--
In the rest of this book, we are going to focus on interpreters. We'll ignore
IRs and code generation, and instead study how to directly execute the AST.
-->

在本书的其余部分，我们将重点关注解释器。我们将忽略 IR 和代码生成，转而研究如何直接执行 AST。

```{note}
<!--
Because of the additional tooling required, the code in this chapter is not
runnable in a browser like previous chapters. But we do provide downloadable
code for each interpreter implemented here.
-->

由于需要额外的工具链，本章中的代码不像前面几章那样可以在浏览器中直接运行。
但我们为这里实现的每个解释器都提供了可下载的代码。
```
