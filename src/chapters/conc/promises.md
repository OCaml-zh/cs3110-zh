---
jupytext:
  cell_metadata_filter: -all
  formats: md:myst
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.10.3
kernelspec:
  display_name: OCaml
  language: OCaml
  name: ocaml-jupyter
---

<!--
# Promises
-->

# 期约

<!--
In the functional programming paradigm, one of the best known abstractions for
concurrency is *promises*. Other names for this idea include *futures*,
*deferreds*, and *delayeds*. All those names refer to the idea of a computation
that is not yet finished: it has promised to eventually produce a value in the
future, but the completion of the computation has been deferred or delayed.
There may be many such values being computed concurrently, and when the value is
finally available, there may be computations ready to execute that depend on the
value.
-->

在函数式编程范式中，最著名的并发抽象之一是【期约|Promise】。这个概念的其他名称包括
【未来|Future】、【延迟项|Deferred】和【延缓项|Delayed】。所有这些名称都指尚未完成的
计算：它承诺最终在未来产生一个值，但计算的完成被推迟或延迟了。可能有许多这样的值正在并发
计算中，当该值最终可用时，可能有一些依赖于该值的计算已准备好执行。

<!--
This idea has been widely adopted in many languages and libraries, including
Java, JavaScript, and .NET. Indeed, modern JavaScript adds an `async` keyword
that causes a function to return a promise, and an `await` keyword that waits
for a promise to finish computing. There are two widely-used libraries in OCaml
that implement promises: Async and Lwt. Async is developed by Jane Street. Lwt
is part of the Ocsigen project, which is a web framework for OCaml.
-->

这个想法已被许多语言和库广泛采用，包括 Java、JavaScript 和 .NET。事实上，现代
JavaScript 添加了 `async` 关键字（使函数返回一个期约）和 `await` 关键字（等待期约
完成计算）。在 OCaml 中有两个广泛使用的实现期约的库：Async 和 Lwt。Async 由
Jane Street 开发。Lwt 是 Ocsigen 项目的一部分，Ocsigen 是 OCaml 的一个 Web 框架。

<!--
We now take a deeper look at promises in Lwt. The name of the library was an
acronym for "light-weight threads." But that was a misnomer, as the
[GitHub page][lwt-github] admits (as of 10/22/18):
-->

我们现在更深入地了解 Lwt 中的期约。该库的名称曾是「light-weight threads」（轻量级线程）
的缩写。但正如其 [GitHub 页面][lwt-github] 所承认的那样（截至 2018 年 10 月 22 日），
这是一个用词不当：

<!--
> Much of the current manual refers to ... "lightweight threads" or
just "threads." This will be fixed in the new manual. [Lwt implements] promises,
and has nothing to do with system or preemptive threads.
-->

> 当前手册的大部分内容都将……称为「轻量级线程」或简称为「线程」。这将在新手册中修复。
> [Lwt 实现的是] 期约，与系统线程或抢占式线程无关。

<!--
So don't think of Lwt as having anything to do with threads: it really is a
library for promises.
-->

所以不要认为 Lwt 与线程有任何关系：它实际上是一个期约库。

[lwt-github]: https://github.com/ocsigen/lwt

<!--
In Lwt, a *promise* is a
reference: a value that is permitted to
mutate at most once. When created, it is like an empty box that contains
nothing. We say that the promise is *pending*. Eventually the promise can be
*fulfilled*, which is like putting something inside the box. Instead of being
fulfilled, the promise can instead be *rejected*, in which case the box is filled
with an exception. In either case, fulfilled or rejected, we say that the promise
is *resolved*. Regardless of whether the promise is resolved or rejected,
once the box is filled, its contents may never change.
-->

在 Lwt 中，期约是一个引用：一个最多允许变更一次的值。创建时，它就像一个什么都不包含的
空盒子。我们说这个期约是【待定|Pending】的。最终，期约可以被【兑现|Fulfilled】，这就像
把东西放进盒子里。期约也可能不被兑现，而是被【拒绝|Rejected】，在这种情况下，盒子里装的是
一个异常。无论是兑现还是拒绝，我们都说这个期约已经【解决|Resolved】。无论期约是已兑现还是
已拒绝，一旦盒子被填满，它的内容就再也不能改变。

<!--
For now, we will mostly forget about concurrency. Later we'll come back and
incorporate it. But there is one part of the design for concurrency that we need
to address now. When we later start using functions for OS-provided concurrency,
such as concurrent reads and writes from files, there will need to be a division
of responsibilities:
-->

目前，我们将暂时忽略并发性。稍后我们会回来将其纳入。但在并发设计中有一部分是我们需要现在
解决的。当我们稍后开始使用操作系统提供的并发函数（例如并发读写文件）时，需要有职责划分：

<!--
* The client code that wants to make use of concurrency will need to *access*
  promises: query whether they are resolved or pending, and make use of the
  resolved values.
-->

* 想要利用并发性的【客户端|Client】代码需要**访问**期约：查询它们是已解决还是待定，
  并使用已解决的值。

<!--
* The library and OS code that implements concurrency will need to *mutate* the
  promise&mdash;that is, to actually fulfill or reject it. Client code does not
  need that ability.
-->

* 实现并发性的库和操作系统代码需要**修改**期约——也就是说，实际去兑现或拒绝它。客户端代码
  不需要这种能力。

<!--
We therefore will introduce one additional abstraction called a *resolver*.
There will be a one-to-one association between promises and resolvers. The
resolver for a promise will be used internally by the concurrency library but
not revealed to clients. The clients will only get access to the promise.
-->

因此，我们将引入一个额外的抽象，称为【解决器|Resolver】。期约和解决器之间将有一对一的
关联。期约的解决器将由并发库在内部使用，而不会向客户端公开。客户端只能访问期约。

<!--
For example, suppose the concurrency library supported an operation to
concurrently read a string from the network. The library would implement that
operation as follows:
-->

例如，假设并发库支持一个从网络并发读取字符串的操作。该库将按如下方式实现该操作：

<!--
* Create a new promise and its associated resolver. The promise is pending.
-->

* 创建一个新的期约及其关联的解决器。该期约处于待定状态。

<!--
* Call an OS function that will concurrently read the string then invoke the
  resolver on that string.
-->

* 调用一个操作系统函数，该函数将并发读取字符串，然后在该字符串上调用解决器。

<!--
* Return the promise (but not resolver) to the client. The OS meanwhile
  continues to work on reading the string.
-->

* 将期约（而非解决器）返回给客户端。与此同时，操作系统继续执行读取字符串的工作。

<!--
You might think of the resolver as being a "private and writeable" value used
primarily by the library and the promise as being a "public and read-only" value
used primarily by the client.
-->

你可以将解决器视为主要由库使用的「私有且可写」的值，将期约视为主要由客户端使用的「公开且只读」
的值。
