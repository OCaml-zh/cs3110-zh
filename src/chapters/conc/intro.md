<!--
# Concurrency
-->

# 并发

<!--
So far we have only considered *sequential* programs.
Execution of a sequential program proceeds one step at a time, with no choice about which step to take next.
Sequential programs are limited in that they are not very good at dealing with multiple sources of simultaneous input, and they can only execute on a single processor.
Many modern applications are instead *concurrent*.
-->

到目前为止，我们只考虑了【顺序|Sequential】程序。顺序程序的执行一次只进行一步，
对于下一步要执行哪一步没有任何选择。顺序程序的局限性在于，它们不太擅长处理来自多个来源的
同时输入，而且它们只能在单个处理器上执行。许多现代应用程序则是【并发|Concurrent】的。

<!--
In this chapter, we will learn about *promises*, which are a way of organizing concurrent computations that has recently become popular in imperative web programming.
We'll see an OCaml library called Lwt that implements promises.
That library is based in part on the concept of *monads*, which are a way of organizing any kind of computation that has (side) effects, so we'll finish the chapter by examining monads.
-->

在本章中，我们将学习【期约|Promise】，它是一种组织并发计算的方式，近年来在命令式 Web
编程中变得非常流行。我们将看到一个名为 Lwt 的 OCaml 库，它实现了期约。该库部分基于
【单子|Monad】的概念，单子是一种组织任何具有（副）作用的计算的方式，因此我们将在本章
最后探讨单子。
