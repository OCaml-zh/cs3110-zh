<!--
# Summary
-->

# 总结

<!--
Documentation and testing are crucial to establishing the truth of what a
correct program does. Documentation communicates to other humans the intent of
the programmer. Testing communicates evidence about the success of the
programmer.
-->

文档和测试对于确立正确程序实际行为的真相至关重要。文档向其他人传达程序员的意图。
测试传达关于程序员是否成功的证据。

<!--
Good documentation provides several pieces:  a summary, preconditions,
postconditions (including errors), and examples.  Documentation is written
for two different audiences, clients and maintainers.  The latter needs
to know about abstraction functions and representation invariants.
-->

好的文档提供几个部分：摘要、前置条件、后置条件（包括错误）和示例。文档是写给两类
不同受众的：客户端和维护者。后者需要了解抽象函数和表示不变式。

<!--
Testing methodologies include black-box, glass-box, and randomized tests. These
are complementary, not orthogonal, approaches to developing correct code.
-->

测试方法包括黑盒测试、白盒测试和随机测试。这些是开发正确代码的互补而非正交的方法。

<!--
Formal methods is an important link between mathematics and computer science. We
can use techniques from discrete math, such as induction, to prove the
correctness of functional programs. Equational reasoning makes the proofs
relatively pleasant.
-->

形式化方法是数学与计算机科学之间的重要纽带。我们可以使用离散数学中的技术（例如
归纳法）来证明函数式程序的正确性。等式推理使这些证明相对轻松愉快。

<!--
Proving the correctness of imperative programs can be more challenging, because
of the need to reason about mutable state. That can break equational reasoning.
Instead, _Hoare logic_, named for Tony Hoare, is a common formal method for
imperative programs. Dijkstra's _weakest precondition_ calculus is another.
-->

证明命令式程序的正确性可能更具挑战性，因为需要对可变状态进行推理。这可能会破坏等式
推理。相反，以 Tony Hoare 命名的【霍尔逻辑|Hoare Logic】是命令式程序常用的一种形式化
方法。Dijkstra 的【最弱前置条件|Weakest Precondition】演算是另一种方法。

<!--
## Terms and Concepts
-->

## 术语和概念

| 中文 | 英语 |
| ---- | ---- |
| 抽象值 | Abstract Value |
| 通过规约实现抽象 | Abstraction By Specification |
| 抽象函数 | Abstraction Function |
| 代数规约 | Algebraic Specification |
| 断言 | Asserting |
| 结合律 | Associative |
| 基本情况 | Base Case |
| 黑盒 | Black Box |
| 边界情况 | Boundary Case |
| 错误 | Bug |
| 规范形式 | Canonical Form |
| 客户端 | Client |
| 代码审查 | Code Inspection |
| 代码评审 | Code Review |
| 代码走查 | Code Walkthrough |
| 注释 | Comments |
| 交换律 | Commutative |
| 交换图 | Commutative Diagram |
| 具体值 | Concrete Value |
| 条件编译 | Conditional Compilation |
| 消费者 | Consumer |
| 正确性 | Correctness |
| 数据抽象 | Data Abstraction |
| 通过科学方法调试 | Debugging By Scientific Method |
| 防御性编程 | Defensive Programming |
| 等式 | Equation |
| 等式推理 | Equational Reasoning |
| 示例子句 | Example Clause |
| 外延性 | Extensionality |
| 失效 | Failure |
| 缺陷 | Fault |
| 形式化方法 | Formal Methods |
| 生成器 | Generator |
| 白盒 | Glass Box |
| 单位元 | Identity |
| 实现者 | Implementer |
| 归纳 | Induction |
| 归纳假设 | Induction Hypothesis |
| 归纳原理 | Induction Principle |
| 归纳情况 | Inductive Case |
| 针对输出类别的输入 | Inputs For Classes Of Output |
| 满足前置条件的输入 | Inputs That Satisfy Precondition |
| 触发异常的输入 | Inputs That Trigger Exceptions |
| 迭代 | Iterative |
| 局部性 | Locality |
| 操作器 | Manipulator |
| 多对一 | Many To One |
| 最小测试用例 | Minimal Test Case |
| 可修改性 | Modifiability |
| 自然数 | Natural Numbers |
| 结对编程 | Pair Programming |
| 部分 | Partial |
| 部分正确性 | Partial Correctness |
| 部分函数 | Partial Function |
| 路径覆盖 | Path Coverage |
| 实现路径 | Paths Through Implementation |
| 规约路径 | Paths Through Specification |
| 后置条件 | Postcondition |
| 前置条件 | Precondition |
| 生产者 | Producer |
| 查询器 | Query |
| 异常子句 | Raises Clause |
| 随机测试 | Randomized Testing |
| 回归测试 | Regression Testing |
| 依赖 | Rely |
| 表示检查 | Rep Ok |
| 表示不变式 | Representation Invariant |
| 表示类型 | Representation Type |
| 代表性输入 | Representative Inputs |
| 前置子句 | Requires Clause |
| 返回子句 | Returns Clause |
| 满足 | Satisfaction |
| 社交方法 | Social Methods |
| 规约 | Specification |
| 测试 | Testing |
| 完全正确性 | Total Correctness |
| 全函数 | Total Function |
| 典型输入 | Typical Input |
| 确认 | Validation |
| 验证 | Verification |
| 良基 | Well-Founded |

<!--
## Further Reading
-->

## 延伸阅读

- *Program Development in Java: Abstraction, Specification, and
  Object-Oriented Design*, chapters 3, 5, and 9, by Barbara
  Liskov with John Guttag.

- *The Functional Approach to Programming*, section 3.4.  Guy Cousineau and
  Michel Mauny. Cambridge, 1998.

- *ML for the Working Programmer*, second edition, chapter 6.  L.C. Paulson.
  Cambridge, 1996.

- *Thinking Functionally with Haskell*, chapter 6.  Richard Bird.  Cambridge,
  2015.

- *Software Foundations*, volume 1, chapters Basic, Induction, Lists, Poly.
  Benjamin Pierce et al. https://softwarefoundations.cis.upenn.edu/

- "Algebraic Specifications", Robert McCloskey,
  https://www.cs.scranton.edu/~mccloske/courses/se507/alg_specs_lec.html.

- *Software Engineering: Theory and Practice*, third edition, section 4.5.
  Shari Lawrence Pfleeger and Joanne M. Atlee.  Prentice Hall, 2006.

- "Algebraic Semantics", chapter 12 of *Formal Syntax and Semantics of
  Programming Languages*, Kenneth Slonneger and Barry L. Kurtz, Addison-Wesley,
  1995.

- "Algebraic Semantics", Muffy Thomas.  Chapter 6 in *Programming Language
  Syntax and Semantics*, David Watt, Prentice Hall, 1991.

- *Fundamentals of Algebraic Specification 1: Equations and Initial Semantics*.
  H. Ehrig and B. Mahr.  Springer-Verlag, 1985.

<!--
## Acknowledgments
-->

## 致谢

<!--
Our treatment of formal methods is inspired by and indebted to course materials
for Princeton COS 326 by David Walker et al.
-->

我们对形式化方法的阐述受到了普林斯顿大学 David Walker 等人的 COS 326 课程材料的
启发，并对此深表感谢。

<!--
Our example algebraic specifications are based on McCloskey's. The terminology
of "generator", "manipulator", and "query" is based on Pfleeger and Atlee.
-->

我们的代数规约示例基于 McCloskey 的材料。「生成器」、「操作器」和「查询器」等术语
基于 Pfleeger 和 Atlee 的著作。

<!--
Many of our exercises on formal methods are inspired by *Software Foundations*,
volume 1.
-->

我们在形式化方法方面的许多练习受到了 **Software Foundations** 第一卷的启发。
