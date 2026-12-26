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
# Concurrency
-->

# 并发

<!--
Concurrent programs enable computations to overlap in duration, instead of being
forced to happen sequentially.
-->

并发程序使计算能够在时间上重叠，而非被迫按顺序依次发生。

<!--
* *Graphical user interfaces* (GUIs), for example, rely on concurrency to keep
  the interface responsive while computation continues in the background.
  Without concurrency, a GUI would "lock up" until the current action is
  completed. Sometimes, because of concurrency bugs, that happens
  anyway&mdash;and it's frustrating for the user!
-->

* 例如，【图形用户界面|Graphical User Interface】（GUI）依赖并发性，在后台计算
  持续进行的同时保持界面响应。没有并发性，GUI 就会「卡死」，直到当前操作完成。有时，
  由于并发错误，这种情况仍然会发生——这会让用户非常沮丧！

<!--
* A spreadsheet needs concurrency to re-compute all the cells while still
  keeping the menus and editing capabilities available for the user.
-->

* 电子表格需要并发性，以便在重新计算所有单元格的同时，仍然保持菜单和编辑功能对用户可用。

<!--
* A web browser needs concurrency to read and render web pages incrementally as
  new data comes in over the network, to run JavaScript programs embedded in the
  web page, and to enable the user to navigate through the page and click on
  hyperlinks.
-->

* Web 浏览器需要并发性，以便在新数据通过网络到达时增量地读取和渲染网页，运行嵌入在网页中的
  JavaScript 程序，并允许用户浏览页面和点击超链接。

<!--
*Servers* are another example of applications that need concurrency. A web
server needs to respond to many requests from clients, and clients would prefer
not to wait. If an assignment is released in CMS, for example, you would prefer
to be able to view that assignment at the same time as everyone else in the
class, rather than having to "take a number" and wait for your number to be
called&mdash;as at the Department of Motor Vehicles, or at an old-fashioned
deli, etc.
-->

【服务器|Server】是需要并发性的另一个应用示例。Web 服务器需要响应来自客户端的大量请求，
而客户端不希望等待。例如，如果 CMS 上发布了一项作业，你会希望能够与班上的其他所有人同时
查看该作业，而非像在车管所或老式熟食店那样必须「取号」并等待叫号。

<!--
One of the primary jobs of an *operating system* (OS) is to provide concurrency.
The OS makes it possible for many applications to be executing concurrently: a
music player, a web browser, a code editor, etc. How does it do that? There are
two fundamental, complementary approaches:
-->

【操作系统|Operating System】（OS）的主要工作之一就是提供并发性。操作系统使许多
应用程序能够并发执行：音乐播放器、Web 浏览器、代码编辑器等等。它是如何做到的呢？有两种
基本的、互补的方法：

<!--
* **Interleaving:** rapidly switch back and forth between computations. For
  example, execute the music player for 100 milliseconds, then the browser, then
  the editor, then repeat. That makes it appear as though multiple computations
  are occurring simultaneously, but in reality, only one is ever occurring at
  the same time.
-->

* 【交错执行|Interleaving】：在计算之间快速地来回切换。例如，先执行音乐播放器 100 毫秒，
  然后执行浏览器，再执行编辑器，然后重复。这让多个计算看起来像是同时发生的，但实际上，
  同一时刻永远只有一个计算在进行。

<!--
* **Parallelism:** use hardware that is capable of performing two or more
  computations literally at the same time. Many processors these days are
  *multicore*, meaning that they have multiple central processing units (CPUs),
  each of which can be executing a program simultaneously.
-->

* 【并行|Parallelism】：使用能够在字面意义上同时执行两个或多个计算的硬件。如今的许多
  处理器都是【多核|Multicore】的，这意味着它们有多个中央处理单元（CPU），每个 CPU 都
  可以同时执行一个程序。

<!--
Regardless of the approaches being used, concurrent programming is challenging.
Even if there are multiple cores available for simultaneous use, there are still
many other resources that must be shared: memory, the screen, the network
interface, etc. Managing that sharing, especially without introducing bugs, is
quite difficult. For example, if two programs want to communicate by using the
computer's memory, there needs to be some agreement on when each program is
allowed to read and write from the memory. Otherwise, for example, both programs
might attempt to write to the same location in memory, leading to corrupted
data. Those kinds of *race conditions*, where a program races to complete its
operations before another program, are notoriously difficult to avoid.
-->

无论采用哪种方法，并发编程都充满挑战。即使有多个核心可供同时使用，仍有许多其他资源必须
【共享|Share】：内存、屏幕、网络接口等等。管理这种共享，尤其是在不引入错误的情况下，
是非常困难的。例如，如果两个程序想通过使用计算机的内存进行通信，就需要对每个程序何时可以
读写内存达成某种协议。否则，例如，两个程序可能试图写入内存中的同一位置，导致数据损坏。
这类【竞态条件|Race Condition】（一个程序抢在另一个程序之前完成其操作）是出了名地
难以避免。

<!--
The most fundamental challenge is that concurrency makes the execution of a
program become *nondeterministic:* the order in which operations occur cannot
necessarily be known ahead of time. Race conditions are an example of
nondeterminism. To program correctly in the face of nondeterminism, the
programmer is forced to think about *all* possible orders in which operations
might execute, and ensure that in *all* of them the program works correctly.
-->

最根本的挑战在于，并发使程序的执行变得【非确定性|Nondeterministic】：操作发生的顺序
不一定能提前知道。竞态条件就是非确定性的一个例子。为了在面对非确定性时编写正确的程序，
程序员被迫思考操作可能执行的**所有**可能顺序，并确保程序在**所有**这些顺序下都能正常工作。

<!--
Purely functional programs make nondeterminism easier to reason about, because
evaluation of an expression always returns the same value no matter what. For
example, in the expression `(2 * 4) + (3 * 5)`, the operations can be executed
concurrently (e.g., with the left and right products evaluated simultaneously)
without changing the answer. Imperative programming is more problematic. For
example, the expressions `!x` and `incr x; !x`, if executed concurrently, could
give different results depending on which executes first.
-->

纯函数式程序使非确定性更容易【推理|Reason About】，因为无论发生什么，表达式的求值总是
返回相同的【值|Value】。例如，在表达式 `(2 * 4) + (3 * 5)` 中，这些操作可以并发执行
（例如，同时求值左右两个乘积）而不会改变答案。命令式编程则更成问题。例如，如果并发执行
表达式 `!x` 和 `incr x; !x`，可能会根据哪个先执行而给出不同的结果。

<!--
## Threads
-->

## 线程

<!--
To make concurrent programming easier, computer scientists have invented many
abstractions. One of the best known is *threads*. Abstractly, a thread is a
single sequential computation. There can be many threads running at a time,
either interleaved or in parallel depending on the hardware, and a *scheduler*
handles choosing which threads are running at any given time. Scheduling can
either be *preemptive*, meaning that the scheduler is permitted to stop a thread
and restart it later without the thread getting a choice in the matter, or
*cooperative*, meaning that the thread must choose to relinquish control back to
the scheduler. The former can lead to race conditions, and the latter can lead
to unresponsive applications.
-->

为了使并发编程更容易，计算机科学家发明了许多【抽象|Abstraction】。最著名的之一是
【线程|Thread】。抽象地说，线程是单个顺序计算。同一时间可以运行许多线程，取决于硬件，
它们可以是交错执行的，也可以是并行的，由【调度器|Scheduler】负责选择在任何给定时间运行
哪些线程。调度可以是【抢占式|Preemptive】的，意味着允许调度器停止一个线程并在稍后重启它，
而线程对此没有选择权；也可以是【协作式|Cooperative】的，意味着线程必须主动选择将控制权
交还给调度器。前者可能导致竞态条件，而后者可能导致应用程序无响应。

<!--
Concretely, a thread is a set of values that are loaded into the
registers of a processor.  Those values tell the processor where to find
the next instruction to execute, where its stack and heap are located in
memory, etc.  To implement preemption, a scheduler sets a timer in the
hardware; when the timer goes off, the current thread is interrupted and
the scheduler gets to run. Courses on systems programming and operating systems
will typically cover these concepts in detail.
-->

具体地说，线程是一组加载到处理器寄存器中的值。这些值告诉处理器在哪里找到下一条要执行的
指令，它的栈和堆在内存中的位置，等等。为了实现抢占，调度器会在硬件中设置一个定时器；当
定时器触发时，当前线程被中断，调度器得以运行。关于系统编程和操作系统的课程通常会详细介绍
这些概念。
