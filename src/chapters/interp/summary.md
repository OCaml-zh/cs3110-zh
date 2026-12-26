<!--
# Summary
-->

# 总结

<!--
At first, it might seem mysterious how a programming language could be
implemented. But, after this chapter, hopefully some of that mystery has been
revealed. Implementation of a programming language is just a matter of the same
studious application of syntax, dynamic semantics, and static semantics that
we've studied throughout this book. It also relies heavily on CS theory of the
kind studied in discrete mathematics or theory of computation courses.
-->

起初，编程语言是如何实现的，听起来可能很神秘。但读完本章后，希望这层神秘感已经被揭开了一些。
编程语言的实现不过是对语法、动态语义和静态语义的认真应用，这些正是我们贯穿全书一直在学习的内容。
它也高度依赖离散数学或计算理论课程中讲授的计算机科学理论。

<!--
## Terms and Concepts
-->

## 术语与概念

| 中文 | 英语 |
| ---- | ---- |
| 抽象语法 | Abstract Syntax |
| 抽象语法树 | Abstract Syntax Tree |
| 结合性 | Associativity |
| 后端 | Back End |
| 巴科斯-诺尔范式 | Backus-Naur Form (BNF) |
| 大步 | Big Step |
| 字节码 | Bytecode |
| 传名调用 | Call By Name |
| 传值调用 | Call By Value |
| 避免捕获的替换 | Capture-Avoiding Substitution |
| 闭包 | Closure |
| 编译器 | Compiler |
| 具体语法 | Concrete Syntax |
| 约束 | Constraint |
| 上下文无关文法 | Context-Free Grammar |
| 上下文无关语言 | Context-Free Language |
| 脱糖 | Desugaring |
| 动态环境 | Dynamic Environment |
| 动态作用域 | Dynamic Scope |
| 环境模型 | Environment Model |
| 求值 | Evaluation |
| 新鲜 | Fresh |
| 前端 | Front End |
| 泛化 | Generalization |
| Hindley–Milner (HM) 类型推断算法 | Hindley&ndash;Milner (HM) Type Inference Algorithm |
| 隐式类型 | Implicit Typing |
| 实例化 | Instantiation |
| 中间表示 | Intermediate Representation |
| 解释器 | Interpreter |
| Lambda 演算 | Lambda Calculus |
| Let 多态 | Let Polymorphism |
| 词法分析器 | Lexer |
| 机器配置 | Machine Configuration |
| 元变量 | Metavariable |
| 非终结符 | Nonterminal |
| 操作语义 | Operational Semantics |
| 优化编译器 | Optimizing Compiler |
| 语法分析器 | Parser |
| 优先级 | Precedence |
| 预备类型变量 | Preliminary Type Variable |
| 保持性 | Preservation |
| 原语操作 | Primitive Operation |
| 进展性 | Progress |
| 下推自动机 | Pushdown Automata |
| 正则表达式 | Regular Expression |
| 正则语言 | Regular Language |
| 关系 | Relation |
| 语义分析 | Semantic Analysis |
| 短路 | Short Circuit |
| 小步 | Small Step |
| 源程序 | Source Program |
| 静态作用域 | Static Scope |
| 静态类型 | Static Typing |
| 卡住 | Stuck |
| 替换 | Substitution |
| 替换模型 | Substitution Model |
| 子类型多态 | Subtype Polymorphism |
| 符号 | Symbol |
| 符号表 | Symbol Table |
| 目标程序 | Target Program |
| 终结符 | Terminal |
| 记号 | Token |
| 类型标注 | Type Annotation |
| 类型检查 | Type Checking |
| 类型推断 | Type Inference |
| 类型重建 | Type Reconstruction |
| 类型安全 | Type Safety |
| 类型方案 | Type Scheme |
| 类型系统 | Type System |
| 类型变量 | Type Variable |
| 类型上下文 | Typing Context |
| 合一 | Unification |
| 合一子 | Unifier |
| 值 | Value |
| 值限制 | Value Restriction |
| 虚拟机 | Virtual Machine |
| 弱类型变量 | Weak Type Variable |
| 良类型 | Well-Typed |

<!--
## Further Reading
-->

## 延伸阅读

<!--
* *Types and Programming Languages* by Benjamin C. Pierce, chapters 1-14, 22.
* *Modern Compiler Implementation* (in Java or ML) by Andrew W. Appel, chapters
  1-5.
* *Automata and Computability* by Dexter C. Kozen, chapters 1-27.
* *Real World OCaml* has a
  [chapter on the OCaml frontend](https://dev.realworldocaml.org/compiler-frontend.html).
* This [webpage](http://okmij.org/ftp/ML/generalization.html) documents some
  of the internals of the OCaml type checker and inferencer.
* The OCaml VM aka the Zinc Machine is described in these papers:
  [1](http://cadmium.x9c.fr/distrib/caml-instructions.pdf),
  [2](https://hal.inria.fr/inria-00070049/document).
-->

* Benjamin C. Pierce 著《Types and Programming Languages》，第 1-14 章、第 22 章。
* Andrew W. Appel 著《Modern Compiler Implementation》（Java 或 ML 版），第 1-5 章。
* Dexter C. Kozen 著《Automata and Computability》，第 1-27 章。
* 《Real World OCaml》中有一个[关于 OCaml 前端的章节](https://dev.realworldocaml.org/compiler-frontend.html)。
* 这个[网页](http://okmij.org/ftp/ML/generalization.html)记录了 OCaml 类型检查器和推断器的一些内部细节。
* OCaml 虚拟机（又称 Zinc Machine）在以下论文中有描述：[1](http://cadmium.x9c.fr/distrib/caml-instructions.pdf)、[2](https://hal.inria.fr/inria-00070049/document)。

<!--
## Acknowledgment
-->

## 致谢

<!--
Our treatment of type inference is based on Pierce.
-->

我们对类型推断的阐述基于 Pierce 的著作。
