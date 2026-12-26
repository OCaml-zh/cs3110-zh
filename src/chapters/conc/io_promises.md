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
# Asynchronous Input and Output
-->

# 异步输入输出

<!--
Now that we understand promises as a data abstraction, let's turn to how they
can be used for concurrency. The typical way they're used with Lwt is for
concurrent input and output (I/O).
-->

既然我们已经将期约理解为一种数据抽象，下面来看看如何将其用于并发。在 Lwt 中，期约最典型的
用途是并发输入输出（I/O）。

<!--
The I/O functions that are part of the OCaml standard library are *synchronous*
aka *blocking*: when you call such a function, it does not return until the I/O
has been completed. "Synchronous" here refers to the synchronization between
your code and the I/O function: your code does not get to execute again until
the I/O code is done. "Blocking" refers to the fact that your code has to
wait&mdash;it is blocked&mdash;until the I/O completes.
-->

OCaml 标准库中的 I/O 函数是【同步|Synchronous】的，也称为【阻塞|Blocking】的：当你调用
此类函数时，直到 I/O 完成它才会返回。这里的「同步」指的是你的代码与 I/O 函数之间的同步：
在 I/O 代码完成之前，你的代码不会再次执行。「阻塞」指的是你的代码必须等待——即被阻塞——直到
I/O 完成。

<!--
For example, the `Stdlib.input_line : in_channel -> string` function reads
characters from an *input channel* until it reaches a newline character, then
returns the characters it read. The type `in_channel` is abstract; it represents
a source of data that can be read, such as a file, or the network, or the
keyboard. The value `Stdlib.stdin : in_channel` represents the *standard input*
channel, which is the channel which usually, by default, provides keyboard
input.
-->

例如，`Stdlib.input_line : in_channel -> string` 函数从【输入通道|Input Channel】
读取字符，直到遇到换行符，然后返回它所读取的字符。类型 `in_channel` 是抽象的；它表示
一个可以读取的数据源，例如文件、网络或键盘。值 `Stdlib.stdin : in_channel` 表示
【标准输入|Standard Input】通道，它通常是默认提供键盘输入的通道。

<!--
If you run the following code in utop, you will observe the blocking behavior:
-->

如果你在 utop 中运行以下代码，将会观察到阻塞行为：

```text
# ignore(input_line stdin); print_endline "done";;
<type your own input here>
done
- : unit = ()
```

<!--
The string `"done"` is not printed until after the input operation completes,
which happens after you type Enter.
-->

直到输入操作完成（即在你按下回车键之后），字符串 `"done"` 才会被打印出来。

<!--
Synchronous I/O makes it impossible for a program to carry on other computations
while it is waiting for the I/O operation to complete. For some programs that's
just fine. A text adventure game, for example, doesn't have any background
computations it needs to perform. But other programs, like spreadsheets or
servers, would be improved by being able to carry on computations in the
background rather than having to completely block while waiting for input.
-->

同步 I/O 使程序无法在等待 I/O 操作完成的同时继续进行其他计算。对于某些程序来说，这完全
没有问题。例如，文字冒险游戏没有任何需要执行的后台计算。但对于其他程序，如电子表格或
服务器，如果能在等待输入时继续在后台进行计算，而非完全阻塞，就会有所改善。

<!--
*Asynchronous* aka *non-blocking* I/O is the opposite style of I/O. Asynchronous
I/O operations return immediately, regardless of whether the input or output has
been completed. That enables a program to launch an I/O operation, carry on
doing other computations, and later come back to make use of the completed
operation.
-->

【异步|Asynchronous】即【非阻塞|Non-Blocking】I/O 是相反的 I/O 风格。异步 I/O 操作会
立即返回，无论输入或输出是否已经完成。这使得程序能够启动一个 I/O 操作，继续进行其他计算，
稍后再回来使用已完成的操作结果。

<!--
The Lwt library provides its own I/O functions in the `Lwt_io` module, which is
in the `lwt.unix` package. The function
`Lwt_io.read_line : Lwt_io.input_channel -> string Lwt.t` is the asynchronous
equivalent of `Stdlib.input_line`. Similarly, `Lwt_io.input_channel` is the
equivalent of the OCaml standard library's `in_channel`, and `Lwt_io.stdin`
represents the standard input channel.
-->

Lwt 库在 `lwt.unix` 包的 `Lwt_io` 模块中提供了自己的 I/O 函数。函数
`Lwt_io.read_line : Lwt_io.input_channel -> string Lwt.t` 是 `Stdlib.input_line`
的异步等价版本。类似地，`Lwt_io.input_channel` 等价于 OCaml 标准库的 `in_channel`，
而 `Lwt_io.stdin` 表示标准输入通道。

<!--
Run this code in utop to observe the non-blocking behavior:
-->

在 utop 中运行以下代码以观察非阻塞行为：

```text
# #require "lwt.unix";;
# open Lwt_io;;
# ignore(read_line stdin); printl "done";;
done
- : unit = ()
# <type your own input here>
```

<!--
The string `"done"` is printed immediately by `Lwt_io.printl`, which is Lwt's
equivalent of `Stdlib.print_endline`, before you even type. Note that it's best
to use just one library's I/O functions, rather than mix them together.
-->

字符串 `"done"` 会由 `Lwt_io.printl`（Lwt 中等价于 `Stdlib.print_endline` 的函数）
在你开始输入之前就立即打印出来。注意，最好只使用一个库的 I/O 函数，而非将它们混合在一起。

<!--
When you do type your input, you don't see it echoed to the screen, because it's
happening in the background. Utop is still executing&mdash;it is not
blocked&mdash;but your input is being sent to that `read_line` function instead
of to utop. When you finally type Enter, the input operation completes, and you
are back to interacting with utop.
-->

当你输入内容时，不会看到它回显到屏幕上，因为这是在后台进行的。utop 仍在执行——它没有被
阻塞——但你的输入被发送到了那个 `read_line` 函数，而非 utop。当你最终按下回车键时，
输入操作完成，你又回到了与 utop 交互的状态。

<!--
Now imagine that instead of reading a line asynchronously, the program was a web
server reading a file to be served to a client. And instead of printing a
string, the server was delivering the contents of a different file that had
completed reading to a different client. That's why asynchronous I/O can be so
useful: it helps to *hide latency*. Here, "latency" means waiting for data to be
transferred from one place to another, e.g., from disk to memory. Latency hiding
is an excellent use for concurrency.
-->

现在想象一下，如果程序不是在异步读取一行，而是一个 Web 服务器在读取一个文件以提供给
客户端；并且它不是在打印字符串，而是在将另一个已完成读取的文件内容发送给另一个客户端。
这就是异步 I/O 如此有用的原因：它有助于【延迟隐藏|Latency Hiding】。在这里，「延迟」指的是
等待数据从一个地方传输到另一个地方（例如，从磁盘到内存）。延迟隐藏是并发的绝佳用途。

<!--
Note that all the concurrency here is really coming from the operating system,
which is what provides the underlying asynchronous I/O infrastructure. Lwt is
just exposing that infrastructure to you through a library.
-->

请注意，这里所有的并发性实际上都来自操作系统，是操作系统提供了底层的异步 I/O 基础设施。
Lwt 只是通过一个库将该基础设施暴露给你。

<!--
## Promises and Asynchronous I/O
-->

## 期约与异步输入输出

<!--
The output type of `Lwt_io.read_line` is `string Lwt.t`, meaning that the
function returns a `string` promise. Let's investigate how the state of that
promise evolves.
-->

`Lwt_io.read_line` 的输出类型是 `string Lwt.t`，这意味着该函数返回一个 `string`
期约。让我们研究一下该期约的状态是如何演变的。

<!--
When the promise is returned from `read_line`, it is pending:
-->

当期约从 `read_line` 返回时，它处于待定状态：

```text
# let p = read_line stdin in Lwt.state p;;
- : string Lwt.state = Lwt.Sleep
# <now you have to type input and Enter to regain control of utop>
```

<!--
When the Enter key is pressed and input is completed, the promise returned from
`read_line` should become fulfilled. For example, suppose you enter "Camels are
bae":
-->

当按下回车键且输入完成时，从 `read_line` 返回的期约应该变为已兑现状态。例如，假设你输入
「Camels are bae」：

```text
# let p = read_line stdin;;
val p : string Lwt.t = <abstr>
<now you type Camels are bae followed by Enter>
# p;;
- : string = "Camels are bae"
```

<!--
But, if you study that output carefully, you'll notice something very strange
just happened! After the `let` statement, `p` had type `string Lwt.t`, as
expected. But when we evaluated `p`, it came back as type `string`. It's as if
the promise disappeared.
-->

但是，如果你仔细研究这个输出，你会注意到发生了一件非常奇怪的事情！在 `let` 语句之后，
`p` 的类型是 `string Lwt.t`，这符合预期。但是当我们对 `p` 求值时，它返回的类型却是
`string`。就好像期约消失了一样。

<!--
What's actually happening is that utop has some special&mdash;and potentially
confusing&mdash;functionality built into it that is related to Lwt.
Specifically, whenever you try to directly evaluate a promise at the top level,
*utop will give you the contents of the promise, rather than the promise itself,
and if the promise is not yet resolved, utop will block until the promise
becomes resolved so that the contents can be returned.*
-->

实际上发生的情况是，utop 内置了一些与 Lwt 相关的特殊——而且可能令人困惑——的功能。
具体来说，每当你尝试在顶层直接对期约求值时，**utop 会给你期约的内容，而非期约本身；
如果期约尚未解决，utop 会阻塞直到期约被解决，以便返回其内容。**

<!--
So the output `- : string = "Camels are bae"` really means that `p` contains a
fulfilled `string` whose value is `"Camels are bae"`, not that `p` itself is a
`string`. Indeed, the `#show_val` directive will show us that `p` is a promise:
-->

因此，输出 `- : string = "Camels are bae"` 实际上意味着 `p` 包含一个已兑现的 `string`，
其值为 `"Camels are bae"`，而非 `p` 本身是一个 `string`。事实上，`#show_val` 指令会
向我们表明 `p` 是一个期约：

```text
# #show_val p;;
val p : string Lwt.t
```

<!--
To disable that feature of utop, or to re-enable it, call the function
`UTop.set_auto_run_lwt : bool -> unit`, which changes how utop evaluates Lwt
promises at the top level. You can see the behavior change in the following
code:
-->

要禁用或重新启用 utop 的该功能，请调用函数 `UTop.set_auto_run_lwt : bool -> unit`，
它将改变 utop 在顶层对 Lwt 期约的求值方式。你可以在以下代码中看到行为的变化：

```text
# UTop.set_auto_run_lwt false;;
- : unit = ()
<now you type Camels are bae followed by Enter>
# p;;
- : string Lwt.state = <abstr>
# Lwt.state p;;
- : string Lwt.state = Lwt.Return "Camels are bae"
```

<!--
If you re-enable this "auto run" feature, and directly try to evaluate the
promise returned by `read_line`, you'll see that it behaves exactly like
synchronous I/O, i.e., `Stdlib.input_line`:
-->

如果你重新启用这个「自动运行」功能，并直接尝试对 `read_line` 返回的期约求值，你会看到它的
行为与同步 I/O（即 `Stdlib.input_line`）完全一样：

```text
# UTop.set_auto_run_lwt true;;
- : unit = ()
# read_line stdin;;
Camels are bae
- : string = "Camels are bae"
```

<!--
Because of the potential confusion, we will henceforth assume that auto running
is disabled. A good way to make that happen is to put the following line in your
`.ocamlinit` file:
-->

由于可能造成混淆，此后我们将假设已禁用自动运行。做到这一点的一个好方法是在你的 `.ocamlinit`
文件中添加以下行：

```text
UTop.set_auto_run_lwt false;;
```
