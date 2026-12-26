<!--
# Module Systems
-->

# 模块系统

<!--
A programming language's *module system* is the set of features it provides in
support of modular programming. Below are some common concerns of module
systems. We focus on Java and OCaml in this discussion, mentioning some of the
most related features in the two languages.
-->

编程语言的【模块系统|Module System】是指它为支持模块化编程而提供的一组特性。
以下是模块系统关注的一些常见问题。在本次讨论中，我们重点关注 Java 和 OCaml，
并提及这两种语言中最相关的特性。

<!--
**Namespaces.** A *namespace* provides a set of names that are grouped together,
are usually logically related, and are distinct from other namespaces. That
enables a name `foo` in one namespace to have a distinct meaning from `foo` in
another namespace. A namespace is thus a scoping mechanism. Namespaces are
essential for modularity. Without them, the names that one programmer chooses
could collide with the names another programmer chooses. In Java, classes (and
packages) group names. In OCaml, *structures* (which we will soon study) are
similar to classes in that they group names &mdash; but without any of the added
complexity of object-oriented programming that usually accompanies classes
(constructors, static vs. instance members, inheritance, overriding, `this`,
etc.) Structures are the core of the OCaml module system; in fact, we've been
using them all along without thinking too much about them.
-->

**命名空间。** 【命名空间|Namespace】提供了一组归集在一起的名称，
它们通常在逻辑上相关，并与其他命名空间相互独立。
这使得一个命名空间中的名称 `foo` 可以与另一个命名空间中的 `foo` 具有不同的含义。
因此，命名空间是一种作用域机制。命名空间对于模块化至关重要。
没有它们，一个程序员选择的名称就可能与另一个程序员选择的名称发生冲突。
在 Java 中，类（和包）用来对名称分组。在 OCaml 中，
我们即将学习的【结构|Structure】在分组名称方面类似于类——
但没有通常伴随类的面向对象编程的额外复杂性
（构造函数、静态成员与实例成员、继承、重写、`this` 等）。
结构是 OCaml 模块系统的核心；事实上，我们一直在使用它们，只是没有过多思考而已。

<!--
**Abstraction.** An *abstraction* hides some information while revealing other
information. Abstraction thus enables *encapsulation*, aka *information hiding*.
Usually, abstraction mechanisms for modules allow revealing some names that
exist inside the module, but hiding some others. Abstractions therefore describe
relationships among modules: there might be many modules that could be considered
to satisfy a given abstraction. Abstraction is essential for modularity, because
it enables implementers of a module to hide the details of the implementation
from clients, thus preventing the clients from abusing those details. In a large
team, the modules one programmer designs are thereby protected from abuse by
another programmer. It also enables clients to be blissfully unaware of those
details. So, in a large team, no programmer has to be aware of all the details
of all the modules. In Java, interfaces and abstract classes provide
abstraction. In OCaml, *signatures* are used to abstract structures by hiding
some of the structure's names and definitions. Signatures are essentially the
types of structures.
-->

**抽象。** 【抽象|Abstraction】隐藏某些信息，同时公开另一些信息。
因此，抽象实现了【封装|Encapsulation】，也称为【信息隐藏|Information Hiding】。
通常，模块的抽象机制允许公开模块内部存在的某些名称，同时隐藏其他一些名称。
因此，抽象描述了模块之间的关系：可能有许多模块被认为满足某个给定的抽象。
抽象对于模块化至关重要，因为它使模块的实现者能够对客户端隐藏实现细节，
从而防止客户端滥用这些细节。在大型团队中，
一个程序员设计的模块因此受到保护，免受另一名程序员的滥用。
它还使客户端可以完全不必理会这些细节。因此，在大型团队中，
没有任何程序员需要了解所有模块的全部细节。在 Java 中，接口和抽象类提供抽象。
在 OCaml 中，【签名|Signature】用于通过隐藏结构的部分名称和定义来抽象结构。
签名本质上就是结构的类型。

<!--
**Code reuse.** A module system enables *code reuse* by providing features that
enable code from one module to be used as part of another module without having
to copy that code. Code reuse thereby enables programmers to build on the work
of others in a way that is maintainable: when the implementer of one module
makes an improvement in that module, all the programmers who are reusing that
code automatically get the benefit of that improvement. Code reuse is essential
for modularity, because it enables "building blocks" that can be assembled and
reassembled to form complex pieces of software. In Java, subtyping and
inheritance provide code reuse. In OCaml, *functors* and *includes* enable code
reuse. Functors are like functions, in that they produce new modules out of old
modules. Includes are like an intelligent form of copy-paste: they include code
from one part of a program in another.
-->

**代码复用。** 模块系统通过提供各种特性来实现【代码复用|Code Reuse】，
使一个模块中的代码无需复制即可作为另一个模块的一部分使用。
代码复用从而使程序员能够以可维护的方式在他人工作的基础上进行构建：
当一个模块的实现者对该模块做出改进时，
所有复用该代码的程序员都会自动受益于这一改进。
代码复用对于模块化至关重要，因为它提供了可以组装和重新组装的「积木」，
从而构建出复杂的软件。在 Java 中，子类型化和继承提供了代码复用。
在 OCaml 中，【函子|Functor】和【包含|Include】实现了代码复用。
函子就像函数一样，可以从旧模块生成新模块。
包含则像一种智能形式的复制粘贴：它们将程序某一部分的代码包含到另一部分中。

```{warning}
<!--
These analogies between Java and OCaml are necessarily imperfect. You might
naturally come away from the above discussion thinking either of the following:

- "Structures are like Java classes, and signatures are like interfaces."

- "Structures are like Java objects, and signatures are like classes."

Both are helpful to a degree, yet both are ultimately wrong. So it might be best
to let go of object-oriented programming at this point and come to terms with
the OCaml module system in and of itself. Compared to Java, it's just built
different.
-->

这些 Java 与 OCaml 之间的类比必然是不完美的。
读完上面的讨论后，你很可能会自然而然地产生以下两种想法之一：

- 「结构就像 Java 的类，而签名就像接口。」

- 「结构就像 Java 的对象，而签名就像类。」

两者在一定程度上都有帮助，但最终都是错误的。
因此，此时最好放下面向对象编程的思维，就 OCaml 模块系统本身来理解它。
与 Java 相比，它的构造方式就是截然不同的。
```
