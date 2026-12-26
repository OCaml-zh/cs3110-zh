<!--
# Summary
-->

# 总结

<!--
The OCaml module system provides mechanisms for modularity that provide the
similar capabilities as mechanisms you will have seen in other languages. But
seeing those mechanisms appear in different ways is hopefully helping you
understand them better. OCaml abstract types and signatures, for example,
provide a mechanism for abstraction that resembles Java visibility modifiers and
interfaces. Seeing the same idea embodied in two different languages, but
expressed in rather different ways, will hopefully help you recognize that idea
when you encounter it in other languages in the future.
-->

OCaml 模块系统提供的模块化机制与你在其他语言中见过的机制具有类似的能力。
但看到这些机制以不同的方式呈现，希望能帮助你更好地理解它们。
例如，OCaml 的抽象类型和签名提供了一种类似于 Java 可见性修饰符和接口的抽象机制。
看到相同的思想体现在两种不同的语言中，却以截然不同的方式表达出来，
希望能帮助你在将来学习其他语言时认出这一思想。

<!--
Moreover, the idea that a type could be abstract is a foundational notion in
programming language design. The OCaml module system makes that idea brutally
apparent. Other languages like Java obscure it a bit by coupling it together
with many other features all at once. There's a sense in which every Java class
implicitly defines an abstract type (actually, four abstract types that are
related by subtyping, one for each visibility modifier [`public`, `protected`,
`private`, and `default`]), and all the methods of the class are functions on
that abstract type.
-->

此外，类型可以是抽象的这一理念是编程语言设计中的基础概念。
OCaml 模块系统将这一理念极其鲜明地展现出来。
而 Java 等其他语言将它与许多其他特性一次性耦合在一起，从而在一定程度上掩盖了它。
从某种意义上说，每个 Java 类都隐式地定义了一个抽象类型（实际上，是四个通过子类型关系关联的抽象类型，
分别对应四个可见性修饰符 `public`、`protected`、`private` 和 `default`），
而类的所有方法都是作用于该抽象类型上的函数。

<!--
Functors are an advanced language feature in OCaml that might seem mysterious at
first. If so, keep in mind: they're really just a kind of function that takes a
structure as input and returns a structure as output. The reason they don't
behave quite like normal OCaml functions is that structures are not first-class
values in OCaml: you can't write regular functions that take a structure as
input or return a structure as output. But functors can do just that.
-->

函子是 OCaml 中的一项高级语言特性，乍一看可能显得有些神秘。
如果真是如此，请记住：它们其实只是一种接收结构作为输入并返回结构作为输出的函数。
它们之所以表现得不太像普通的 OCaml 函数，是因为结构在 OCaml 中不是一等值：
你不能编写普通函数来接收结构作为输入或返回结构作为输出。但函子恰好可以做到这一点。

<!--
Functors and includes enable code reuse. The kinds of code reuse that
object-oriented features enable can also be achieved with functors and include.
That's not to say that functors and includes are exactly equivalent to those
object-oriented features: some kinds of code reuse might be easier to achieve
with one set of features than the other.
-->

函子和包含实现了代码复用。面向对象特性所能实现的代码复用，
同样可以通过函子和包含来实现。这并不是说函子和包含完全等价于那些面向对象特性：
某些类型的代码复用使用其中一套特性可能会比使用另一套更容易实现。

<!--
One way to think about this might be that class extension is a very limited, but
very useful, combination of functors and includes. Extending a class is like
writing a functor that takes the base class as input, includes it, then adds new
functions. But functors provide more general capability than class extension,
because they can compute arbitrary functions of their input structure, rather
than being limited to just certain kinds of extension.
-->

理解这一点的一种方式是，把类扩展看作函子和包含的一种非常受限但却非常有用的组合。
扩展一个类就像编写一个函子，它以基类为输入，包含它，然后添加新函数。
但函子提供了比类扩展更通用的能力，因为它们可以对输入结构计算任意函数，
而非局限于特定种类的扩展。

<!--
Perhaps the most important idea to get out of studying the OCaml module system
is an appreciation for the aspects of modularity that transcend any given
language: namespaces, abstraction, and code reuse. Having seen those ideas in a
couple very different languages, you're equipped to recognize them more clearly
in the next language you learn.
-->

学习 OCaml 模块系统所带来的最重要的收获，也许是对超越任何特定语言的模块化要素的深刻理解：
命名空间、抽象和代码复用。在几种截然不同的语言中见识过这些思想之后，
你将在学习下一门语言时能够更清晰地识别出它们。

<!--
## Terms and Concepts
-->

## 术语与概念

| 中文           | 英语                      |
| -------------- | ------------------------- |
| 抽象类型       | Abstract Type             |
| 抽象           | Abstraction               |
| 客户端         | Client                    |
| 代码复用       | Code Reuse                |
| 编译单元       | Compilation Unit          |
| 声明           | Declaration               |
| 定义           | Definition                |
| 封装           | Encapsulation             |
| 短暂数据结构   | Ephemeral Data Structure  |
| 函数式数据结构 | Functional Data Structure |
| 函子           | Functor                   |
| 实现           | Implementation            |
| 实现者         | Implementer               |
| 包含           | Include                   |
| 信息隐藏       | Information Hiding        |
| 接口           | Interface                 |
| 局部推理       | Local Reasoning           |
| 可维护性       | Maintainability           |
| 映射           | Map                       |
| 模块化编程     | Modular Programming       |
| 模块化         | Modularity                |
| 模块           | Module                    |
| 模块类型       | Module Type               |
| 命名空间       | Namespace                 |
| 打开           | Open                      |
| 参数化结构     | Parameterized Structure   |
| 持久化数据结构 | Persistent Data Structure |
| 表示类型       | Representation Type       |
| 作用域         | Scope                     |
| 密封           | Sealed                    |
| 集合表示       | Set Representation        |
| 共享约束       | Sharing Constraint        |
| 签名           | Signature                 |
| 签名匹配       | Signature Matching        |
| 规约           | Specification             |
| 结构           | Structure                 |

<!--
## Further Reading
-->

## 扩展阅读

* *Introduction to Objective Caml*，第 11、12 和 13 章
* *OCaml from the Very Beginning*，第 16 章
* *Real World OCaml*，第 4、9 和 10 章
* *Purely Functional Data Structures*，第 1 和 2 章，Chris Okasaki 著。
* 「Design Considerations for ML-Style Module Systems」，Robert Harper 和
  Benjamin C. Pierce 著，载于 *Advanced Topics in Types and Programming
  Languages* 第 8 章，Benjamin C. Pierce 编，MIT Press，2005。
  对模块静态语义的深入论述。
