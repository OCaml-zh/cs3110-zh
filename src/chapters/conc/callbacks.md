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
# Callbacks
-->

# 回调

<!--
For a program to benefit from the concurrency provided by asynchronous
I/O and promises, there needs to be a way for the program to make use of
resolved promises.  For example, if a web server is asynchronously
reading and serving multiple files to multiple clients, the server needs
a way to (i) become aware that a read has completed, and (ii) then do a
new asynchronous write with the result of the read. In other words,
programs need a mechanism for managing the dependencies among promises.
-->

为了让程序受益于异步 I/O 和期约提供的并发性，程序需要一种方法来使用已解决的期约。例如，
如果一个 Web 服务器正在异步读取多个文件并提供给多个客户端，服务器需要一种方法来
（i）得知某次读取已完成，以及（ii）随后用读取结果执行新的异步写入。换句话说，程序需要一种
管理期约之间依赖关系的机制。

<!--
The mechanism provided in Lwt is named *callbacks.*
A callback is a function that, when "registered" with a promise, will be
run sometime after that promise has been fulfilled.
The callback will receive as input the contents of the fulfilled promise.
Think of it like asking your friend to do some math for you: they
promise to do it, and to call you back on the phone with the answer sometime after they've finished.
You can do other things while you wait for them to call you back, and when they do, you can use the answer they give you.
-->

Lwt 中提供的机制名为【回调|Callback】。回调是一个函数，当它被「注册」到某个期约上时，
会在该期约被兑现之后的某个时刻运行。回调将接收已兑现期约的内容作为输入。可以把它想象成
请你的朋友帮你做一道数学题：他们承诺去做，并在完成后打电话把答案告诉你。在等他们回电话的
期间，你可以做其他事情；等他们打来时，你就可以使用他们给你的答案。

<!--
## Registering a Callback
-->

## 注册回调

<!--
Here is a function that prints a string using Lwt's
version of the `printf` function:
-->

下面是一个使用 Lwt 版本的 `printf` 函数来打印字符串的函数：

```ocaml
let print_the_string str = Lwt_io.printf "The string is: %S\n" str
```

<!--
And here, repeated from the previous section, is our code that returns a promise
for a string read from standard input:
-->

下面重复上一节的代码，它返回一个从标准输入读取字符串的期约：

```ocaml
let p = read_line stdin
```

<!--
To register the printing function as a callback for the promise `p`, we use the
function `Lwt.bind`, which *binds* the callback to the promise:
-->

要将打印函数注册为期约 `p` 的回调，我们使用 `Lwt.bind` 函数，它将回调【绑定|Bind】到期约上：

```ocaml
Lwt.bind p print_the_string
```

<!--
Sometime after `p` is fulfilled, hence contains a string, the callback
will be run with that string as its input. That will cause the string to be printed.
-->

在 `p` 被兑现并因而包含一个字符串之后的某个时刻，回调将以该字符串作为输入运行，从而导致
该字符串被打印出来。

<!--
Here's a complete utop transcript as an example of that:
-->

下面是一个完整的 utop 交互记录作为示例：

```text
# let print_the_string str = Lwt_io.printf "The string is: %S\n" str;;
val print_the_string : string -> unit Lwt.t = <fun>
# let p = read_line stdin in Lwt.bind p print_the_string;;
- : unit Lwt.t = <abstr>
  <type Camels are bae followed by Enter>
# The string is: "Camels are bae"
```

<!--
## Bind
-->

## 绑定

<!--
The type of `Lwt.bind` is important to understand:
-->

理解 `Lwt.bind` 的类型很重要：

```ocaml
'a Lwt.t -> ('a -> 'b Lwt.t) -> 'b Lwt.t
```

<!--
The `bind` function takes a promise as its first argument. It doesn't matter
whether that promise has been resolved yet. As its second argument,
`bind` takes a callback. Recall that a callback is a function: indeed, this callback takes an input which is the same
type `'a` as the contents of the promise. It's not an accident that they have
the same type: the whole idea is to eventually run the callback on the fulfilled
promise, so the type that the promise contains needs to be the same as the type that the
callback expects as input.
-->

`bind` 函数接受一个期约作为其第一个参数，无论该期约是否已经被解决。作为第二个参数，
`bind` 接受一个回调。回想一下，回调是一个函数：事实上，这个回调接受的输入类型与期约内容
的类型 `'a` 相同。它们类型相同并非巧合：其核心思想是最终在已兑现的期约上运行回调，因此
期约包含的类型必须与回调期望的输入类型相同。

<!--
After being invoked on a promise and callback, e.g., `bind p c`, the `bind`
function does one of three things, depending on the state of `p`:
-->

在期约和回调上被调用后（例如 `bind p c`），`bind` 函数会根据 `p` 的状态执行以下三件事之一：

<!--
* If `p` is already fulfilled, then `c` is run immediately on the contents of
  `p`. The promise that is returned might or might not be pending, depending on
  what `c` does.
-->

* 如果 `p` 已经兑现，那么 `c` 会立即在 `p` 的内容上运行。返回的期约可能处于待定状态，
  也可能不是，这取决于 `c` 的行为。

<!--
* If `p` is already rejected, then `c` does not run. The promise that is
  returned is also rejected, with the same exception as `p`.
-->

* 如果 `p` 已经被拒绝，那么 `c` 不会运行。返回的期约也会被拒绝，并带有与 `p` 相同的异常。

<!--
* If `p` is pending, then `bind` does not wait for `p` to be resolved, nor for
  `c` to be run. Rather, `bind` just registers the callback to eventually be run
  when (or if) the promise is fulfilled. Therefore, the `bind` function returns a
  new promise. That promise may become resolved when (or if) the callback
  completes running, sometime in the future. Its contents will be whatever
  contents are contained within the promise that the callback itself returns.
-->

* 如果 `p` 处于待定状态，那么 `bind` 既不等待 `p` 被解决，也不等待 `c` 运行。相反，
  `bind` 只是注册该回调，以便在期约被兑现时（如果会的话）最终运行。因此，`bind` 函数返回
  一个新的期约。当回调在未来的某个时刻运行完成时（如果会的话），该期约可能会变为已解决状态。
  它的内容将是回调本身返回的期约所包含的内容。

```{note}
<!--
For the first case above: The Lwt source code claims that this behavior might
change: under high load, `c` might be registered to run
later. But as of [v5.5.0][lwt-bind-src] that behavior has not yet been activated. So, don't
worry about it&mdash;this paragraph is just here to future-proof this
discussion.
-->

对于上面的第一种情况：Lwt 源代码声称这种行为可能会改变：在高负载下，`c` 可能会被注册为
稍后运行。但截至 [v5.5.0][lwt-bind-src]，该行为尚未启用。所以不必担心——这一段只是为了
让本讨论面向未来。
```

[lwt-bind-src]: https://github.com/ocsigen/lwt/blob/73f1a0f0acd5540f25e58bc410e1f63271189c6c/src/core/lwt.ml#L1820

<!--
Let's consider that final case in more detail. We have one promise of type
`'a Lwt.t` and two promises of type `'b Lwt.t`:
-->

让我们更详细地考虑最后一种情况。我们有一个类型为 `'a Lwt.t` 的期约和两个类型为
`'b Lwt.t` 的期约：

<!--
* The promise of type `'a Lwt.t`, call it promise X, is an input to `bind`. It
  was pending when `bind` was called, and when `bind` returns.
-->

* 类型为 `'a Lwt.t` 的期约（称之为期约 X）是 `bind` 的输入。在调用 `bind` 时以及
  `bind` 返回时，它都处于待定状态。

<!--
* The first promise of type `'b Lwt.t`, call it promise Y, is created by `bind`
  and immediately returned to the user. It is pending at that point.
-->

* 第一个类型为 `'b Lwt.t` 的期约（称之为期约 Y）由 `bind` 创建并立即返回给用户。
  此时它处于待定状态。

<!--
* The second promise of type `'b Lwt.t`, call it promise Z, has not yet been
  created. It may be created later: if promise X is fulfilled, the
  callback will run on the contents of X, and the callback will return promise
  Z. There is no guarantee about the state of Z; it might well still be pending
  when returned by the callback.
-->

* 第二个类型为 `'b Lwt.t` 的期约（称之为期约 Z）尚未创建。它可能会在稍后创建：如果期约 X
  被兑现，回调将在 X 的内容上运行，并返回期约 Z。对于 Z 的状态没有任何保证；当回调返回它时，
  它很可能仍处于待定状态。

<!--
* If Z is finally fulfilled, the contents of Y are updated to be the same as
  the contents of Z. If Z is rejected, then Y is also rejected with the same
  exception. If Z remains pending, then Y remains pending as well.
  Recall that Y has already been returned to the user.
  "Relaying" the contents of Z to Y ensures that the user can eventually benefit
  from the chain of operations that started with promise X.
-->

* 如果 Z 最终被兑现，Y 的内容将被更新为与 Z 的内容相同。如果 Z 被拒绝，Y 也会被相同的
  异常拒绝。如果 Z 保持待定，Y 也会保持待定。请记住，Y 已经返回给了用户。将 Z 的内容
  「中继」给 Y，确保了用户最终能受益于从期约 X 开始的操作链。

<!--
The reason why `bind` is designed with this type is so that programmers can set
up a *sequential chain* of callbacks. For example, the following code
asynchronously reads one string; then when that string has been read, proceeds
to asynchronously read a second string; then prints the concatenation of both
strings:
-->

`bind` 被设计成这种类型的原因是为了让程序员可以建立回调的【顺序链|Sequential Chain】。
例如，以下代码异步读取一个字符串；然后当该字符串读取完成后，继续异步读取第二个字符串；
最后打印两个字符串的拼接结果：

```ocaml
Lwt.bind (read_line stdin) (fun s1 ->
  Lwt.bind (read_line stdin) (fun s2 ->
    Lwt_io.printf "%s\n" (s1^s2)));;
```

<!--
If you run that in utop, something slightly confusing will happen again: after
you press Enter at the end of the first string, Lwt will allow utop to read one
character. The problem is that we're mixing Lwt input operations with utop input
operations. It would be better to just create a program and run it from the
command line.
-->

如果你在 utop 中运行该代码，又会发生一些略微令人困惑的事情：在你输入完第一个字符串并按下
回车后，Lwt 会允许 utop 读取一个字符。问题在于我们把 Lwt 输入操作与 utop 输入操作混合在
了一起。更好的做法是直接创建一个程序并从命令行运行它。

<!--
To do that, put the following code in a file called `read2.ml`:
-->

为此，将以下代码放入名为 `read2.ml` 的文件中：

```ocaml
open Lwt_io

let p =
  Lwt.bind (read_line stdin) (fun s1 ->
    Lwt.bind (read_line stdin) (fun s2 ->
      Lwt_io.printf "%s\n" (s1^s2)))

let _ = Lwt_main.run p
```

<!--
We've added one new function: `Lwt_main.run : 'a Lwt.t -> 'a`. It waits for its
input promise to be fulfilled, then returns the contents. This function
is called only once in an entire program, near the end of the main file; and the
input to it is typically a promise whose resolution indicates that all execution
is finished.
-->

我们添加了一个新函数：`Lwt_main.run : 'a Lwt.t -> 'a`。它等待其输入期约被兑现，然后返回
其中的内容。该函数在整个程序中通常只在主文件末尾附近调用一次；其输入通常是一个期约，它的
解决标志着所有执行已经结束。

<!--
Create a dune file:
-->

创建一个 dune 文件：

```text
(executable
 (name read2)
 (libraries lwt.unix))
```

<!--
And run the program, entering a couple strings:
-->

然后运行该程序，输入两个字符串：

```console
dune exec ./read2.exe
My first string
My second string
My first stringMy second string
```

<!--
Now try removing the last line of `read2.ml`.  You'll see that the program
exits immediately, without waiting for you to type.
-->

现在试着删除 `read2.ml` 的最后一行。你会看到程序立即退出，而不会等待你输入。

<!--
## Bind as an Operator
-->

## 作为运算符的绑定

<!--
The `Lwt.Infix` module defines an
infix operator written `>>=` that is the same as `bind`. That is, instead of
writing `bind p c` you write `p >>= c`. This operator makes it much easier to
write code without all the extra parentheses and indentations that our previous
example had:
-->

`Lwt.Infix` 模块定义了一个写作 `>>=` 的中缀运算符，它与 `bind` 相同。也就是说，你可以
写 `p >>= c`，而非 `bind p c`。这个运算符让编写代码变得容易得多，不必像我们之前的示例
那样带有那么多额外的括号和缩进：

```ocaml
open Lwt_io
open Lwt.Infix

let p =
  read_line stdin >>= fun s1 ->
  read_line stdin >>= fun s2 ->
  Lwt_io.printf "%s\n" (s1^s2)

let _ = Lwt_main.run p
```

<!--
The way to visually parse the definition of `p` is to look at each line as
computing some promised value. The first line, `read_line stdin >>= fun s1 ->`
means that a promise is created, fulfilled, and its contents extracted under the
name `s1`. The second line means the same, except that its contents are named
`s2`. The third line creates a final promise whose contents are eventually
extracted by `Lwt_main.run`, at which point the program may terminate.
-->

直观解析 `p` 的定义的方法是把每一行看作是在计算某个期约值。第一行
`read_line stdin >>= fun s1 ->` 意味着创建了一个期约，被兑现，并将其内容提取出来命名为
`s1`。第二行的意思相同，只是其内容被命名为 `s2`。第三行创建了最后一个期约，其内容最终由
`Lwt_main.run` 提取，此时程序可能终止。

<!--
The `>>=` operator is perhaps most famous from the functional language Haskell,
which uses it extensively for monads. We'll cover monads in a later section.
-->

`>>=` 运算符或许因函数式语言 Haskell 而最为著名，Haskell 在单子中广泛使用它。我们将在
后面的章节中介绍单子。

<!--
## Bind as Let Syntax
-->

## 作为 Let 语法的绑定

<!--
There is a *syntax extension* for OCaml that makes using
bind even simpler than the infix operator `>>=`. To install the syntax
extension, run the following command:
-->

OCaml 有一个【语法扩展|Syntax Extension】，使得使用绑定比中缀运算符 `>>=` 还要简单。
要安装该语法扩展，请运行以下命令：

`$ opam install lwt_ppx`

<!--
With that extension, you can use a specialized `let` expression written
`let%lwt x = e1 in e2`, which is equivalent to `bind e1 (fun x -> e2)` or
`e1 >>= fun x -> e2`. We can rewrite our running example as follows:
-->

有了该扩展，你可以使用一种写作 `let%lwt x = e1 in e2` 的专用 `let` 表达式，它等价于
`bind e1 (fun x -> e2)` 或 `e1 >>= fun x -> e2`。我们可以将示例重写如下：

```ocaml
open Lwt_io

let p =
  let%lwt s1 = read_line stdin in
  let%lwt s2 = read_line stdin in
  Lwt_io.printf "%s\n" (s1^s2)

let _ = Lwt_main.run p
```

````{note}
<!--
To compile that code as part of a Dune project, use a `dune` file like this:
-->

要将该代码作为 Dune 项目的一部分进行编译，请使用如下的 `dune` 文件：

```
(executable
 (public_name ...)
 (name ...)
 (libraries lwt.unix ...)
 (preprocess (pps lwt_ppx)))
```

<!--
The `libraries` stanza loads `lwt.unix` so that we can use `Lwt_io`, and the `preprocess` stanza makes `let%lwt` available through `lwt_ppx`.
-->

`libraries` 子句加载 `lwt.unix` 以便我们可以使用 `Lwt_io`，`preprocess` 子句通过
`lwt_ppx` 使 `let%lwt` 可用。
````

<!--
Now the code looks pretty much exactly like what its equivalent synchronous
version would be. But don't be fooled: all the asynchronous I/O, the promises,
and the callbacks are still there. Thus, the evaluation of `p` first registers a
callback with a promise, then moves on to the evaluation of `Lwt_main.run`
without waiting for the first string to finish being read. To prove that to
yourself, run the following code:
-->

现在代码看起来几乎和它等价的同步版本一模一样。但不要被迷惑：所有的异步 I/O、期约和回调
依然都在。因此，对 `p` 的求值会先向一个期约注册回调，然后直接继续求值 `Lwt_main.run`，
而不会等待第一个字符串读取完成。为了向自己证明这一点，请运行以下代码：

```ocaml
open Lwt_io

let p =
  let%lwt s1 = read_line stdin in
  let%lwt s2 = read_line stdin in
  Lwt_io.printf "%s\n" (s1 ^ s2)

let _ = Lwt_io.printf "Got here first\n"

let _ = Lwt_main.run p
```

<!--
You'll see that "Got here first" prints before you get a chance to enter any
input.
-->

你会看到在你还没有机会输入任何内容之前，「Got here first」就已经打印出来了。

<!--
**Another `let` syntax.**
Instead of loading the additional library `lwt_ppx` to make `let%lwt` available, we can use a similar `let*` syntax provided by `Lwt.Syntax`:
-->

**另一种 `let` 语法。**
除了加载额外的库 `lwt_ppx` 来使用 `let%lwt`，我们还可以使用 `Lwt.Syntax` 提供的类似
`let*` 语法：

```ocaml
open Lwt_io
open Lwt.Syntax

let p =
  let* s1 = read_line stdin in
  let* s2 = read_line stdin in
  Lwt_io.printf "%s\n" (s1 ^ s2)
```

<!--
But we generally prefer to use `lwt_ppx`, because it also makes some other useful syntax available.
For example, `lwt_ppx` also makes `try%lwt` available, and that is useful for exception handling that involves promises.
-->

但我们通常更喜欢使用 `lwt_ppx`，因为它还提供了一些其他有用的语法。例如，`lwt_ppx` 还提供了
`try%lwt`，这在涉及期约的异常处理中非常有用。

<!--
## Concurrent Composition
-->

## 并发组合

<!--
The `Lwt.bind` function provides a way to
sequentially compose callbacks: first one callback is run, then another, then
another, and so forth. There are other functions in the library for composition
of many callbacks as a set. For example,
-->

`Lwt.bind` 函数提供了一种【顺序组合|Sequential Composition】回调的方式：先运行一个回调，
再运行另一个，然后再运行另一个，以此类推。库中还有其他用于将多个回调作为一个集合进行组合
的函数。例如：

<!--
* `Lwt.map : 'a Lwt.t -> ('a -> 'b) -> 'b Lwt.t` is a lot like `Lwt.bind`,
  but its callback immediately returns a *value* of type `'b`, not the
  *promise* of a value of type `'b`. `Lwt.map p f` returns a promise that is
  pending until `p` is resolved. If `p` is resolved via rejection, the callback is
  never called and the pending promise is rejected with the same exception. If
  `p` is resolved via fulfilment (say with value `v`), then the pending promise
  is resolved with `f v`. Note that `f` may itself raise an exception, in which
  case the pending promise is rejected with that exception.
-->

* `Lwt.map : 'a Lwt.t -> ('a -> 'b) -> 'b Lwt.t` 与 `Lwt.bind` 非常相似，但它的回调
  立即返回一个类型为 `'b` 的**值**，而非类型为 `'b` 的值的**期约**。`Lwt.map p f` 返回一个
  待定期约，直到 `p` 被解决。如果 `p` 是通过拒绝解决的，回调永远不会被调用，该待定期约也会
  以相同的异常被拒绝。如果 `p` 是通过兑现解决的（比如值为 `v`），那么该待定期约就会以 `f v`
  被解决。请注意，`f` 本身可能会引发异常，在这种情况下，该待定期约会以该异常被拒绝。

<!--
* `Lwt.join : unit Lwt.t list -> unit Lwt.t` enables waiting upon multiple
  promises. `Lwt.join ps` returns a promise that is pending until all the
  promises in `ps` become resolved. You might register a callback on the return
  promise from the `join` to take care of some computation that needs **all** of
  a set of promises to be finished.
-->

* `Lwt.join : unit Lwt.t list -> unit Lwt.t` 可以等待多个期约。`Lwt.join ps` 返回一个
  待定期约，直到 `ps` 中的所有期约都变为已解决。你可以在 `join` 返回的期约上注册回调，
  以处理需要一组期约**全部**完成才能进行的计算。

<!--
* `Lwt.pick : 'a Lwt.t list -> 'a Lwt.t` also enables waiting upon multiple
  promises, but `Lwt.pick ps` returns a promise that is pending until at least
  one promise in `ps` becomes resolved. You might register a callback on the
  return promise from the `pick` to take care of some computation that needs
  just one of a set of promises to be finished, but doesn't care which one.
-->

* `Lwt.pick : 'a Lwt.t list -> 'a Lwt.t` 也支持等待多个期约，但 `Lwt.pick ps` 返回一个
  待定期约，直到 `ps` 中至少有一个期约变为已解决。你可以在 `pick` 返回的期约上注册回调，
  以处理只需要一组期约中任意一个完成即可（而不关心具体是哪一个）的计算。
