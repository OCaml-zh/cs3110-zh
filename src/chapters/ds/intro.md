<!--
# Data Structures
-->

# 数据结构

<!--
Efficient data structures are important building blocks for large programs.
In this chapter, we'll discuss what it means to be efficient, how to
implement some efficient data structures using both imperative and
functional programming, and learn about the technique of *amortized analysis*.
-->

高效的数据结构是构建大型程序的重要基石。
在本章中，我们将探讨什么是高效、如何同时使用命令式编程和【函数式编程|Functional Programming】来实现一些高效的【数据结构|Data Structure】，
并学习【摊还分析|Amortized Analysis】这一技术。

<!--
Of course, we've already covered quite a few simple data structures, especially
in the [modules chapter][fds], where we used lists to implement stacks, queues,
maps, and sets. For stacks and (batched) queues, those implementations were
already efficient. But we can do much better for maps (and sets). In this
chapter we'll see efficient implementations of maps using hash tables and
red-black trees.
-->

当然，我们已经介绍过不少简单的【数据结构|Data Structure】，特别是在[模块一章][fds]中，我们用列表实现了栈、队列、【映射|Map】和【集合|Set】。
对于栈和（批处理）队列，这些实现已经很高效了。
但对于【映射|Map】（以及【集合|Set】），我们还可以做得更好。
在本章中，我们将看到使用哈希表和红黑树来实现【映射|Map】的高效方法。

[fds]: ../modules/functional_data_structures

<!--
We'll also take a look at some cool functional data structures that appear less often in imperative languages: *sequences*, which are infinite lists implemented with functions called *thunks*; *lazy lists*, which are implemented with a language feature (aptly called "laziness") that suspends evaluation; and *persistent arrays*, which offer performance that can often be constant time while being persistent.
-->

我们还将了解一些在命令式语言中较少出现的精巧【函数式数据结构|Functional Data Structure】：
【序列|Sequence】，即用称为【形实转换函数|Thunk】的函数实现的无限列表；
【惰性列表|Lazy List】，即用暂停求值的语言特性（恰如其分地称为「惰性」）实现的列表；
以及【持久化数组|Persistent Array】，它在保持持久化的同时，往往能够提供常数时间的性能。
