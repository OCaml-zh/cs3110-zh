<!--
# Exercises
-->

# 练习

{{ solutions }}

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "promise and resolve")}}

<!--
Use the finished version of the `Promise` module we developed to do the
following: create an integer promise and resolver, bind a function on the
promise to print the contents of the promise, then resolve the promise. Only
after the promise is resolved should the printing occur.
-->

使用我们开发的 `Promise` 模块的完成版执行以下操作：创建一个整数期约和解决器，在期约上绑定
一个函数以打印期约的内容，然后解决该期约。只有在期约被解决之后，打印才应该发生。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "promise and resolve lwt")}}

<!--
Repeat the above exercise, but use the Lwt library instead of our own Promise
library. Make sure to use Lwt's I/O functions (e.g., `Lwt_io.printf`).
-->

重复上述练习，但使用 Lwt 库而非我们自己的 `Promise` 库。请确保使用 Lwt 的 I/O 函数
（例如 `Lwt_io.printf`）。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "map via bind")}}

<!--
Use the finished version of the `Promise` module we developed to also implement the `map` operator. Review the text for a description of the behavior of `map p f`. You may call `bind` in your implementation of `map`. Hint: use `return`.
-->

使用我们开发的 `Promise` 模块的完成版来实现 `map` 运算符。请回顾正文关于 `map p f` 行为的
描述。你可以在 `map` 的实现中调用 `bind`。提示：使用 `return`。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "map anew")}}

<!--
Use the finished version of the `Promise` module we developed to also implement the `map` operator. Review the text for a description of the behavior of `map p f`. You may use the code we developed for `bind` as a template, but you may not call `bind` in your implementation of `map`.
-->

使用我们开发的 `Promise` 模块的完成版来实现 `map` 运算符。请回顾正文关于 `map p f` 行为的
描述。你可以将我们为 `bind` 编写的代码作为模板，但不能在 `map` 的实现中调用 `bind`。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "timing challenge 1")}}

<!--
Here is a function that produces a time delay.  We can use it
to simulate an I/O call that takes a long time to complete.
-->

下面是一个产生时间延迟的函数。我们可以用它来模拟一个需要很长时间才能完成的 I/O 调用。

```ocaml
(** [delay s] is a promise that resolves after about [s] seconds. *)
let delay (sec : float) : unit Lwt.t =
  Lwt_unix.sleep sec
```

<!--
Write a function `delay_then_print : unit -> unit Lwt.t` that delays for three
seconds then prints `"done"`.
-->

编写一个函数 `delay_then_print : unit -> unit Lwt.t`，延迟三秒后打印 `"done"`。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "timing challenge 2")}}

<!--
What happens when `timing2 ()` is run? How long does it take to run? Make a
prediction, then run the code to find out.
-->

当运行 `timing2 ()` 时会发生什么？它需要多长时间才能运行完？先做个预测，然后运行代码看看。

```ocaml
let delay n = Lwt_unix.sleep n

let timing2 () =
  let%lwt () = delay 1. in
  let%lwt () = Lwt_io.printl "1" in
  let%lwt () = delay 10. in
  let%lwt () = Lwt_io.printl "2" in
  let%lwt () = delay 20. in
  let%lwt () = Lwt_io.printl "3" in
  Lwt_io.printl "all done"

let _ = timing2 ()
let _ = Lwt_main.run (delay 35.)
```

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "timing challenge 3")}}

<!--
What happens when `timing3 ()` is run? How long does it take to run? Make a
prediction, then run the code to find out.
-->

当运行 `timing3 ()` 时会发生什么？它需要多长时间才能运行完？先做个预测，然后运行代码看看。

```ocaml
open Lwt.Infix

let delay n = Lwt_unix.sleep n

let timing3 () =
  let _t1 = let%lwt () = delay 1. in Lwt_io.printl "1" in
  let _t2 = let%lwt () = delay 10. in Lwt_io.printl "2" in
  let _t3 = let%lwt () = delay 20. in Lwt_io.printl "3" in
  Lwt_io.printl "all done"

let _ = timing3 ()
let _ = Lwt_main.run (delay 35.)
```

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "timing challenge 4")}}

<!--
What happens when `timing4 ()` is run? How long does it take to run? Make a
prediction, then run the code to find out.
-->

当运行 `timing4 ()` 时会发生什么？它需要多长时间才能运行完？先做个预测，然后运行代码看看。

```ocaml
open Lwt.Infix

let delay n = Lwt_unix.sleep n

let timing4 () =
  let t1 = let%lwt () = delay 1. in Lwt_io.printl "1" in
  let t2 = let%lwt () = delay 10. in Lwt_io.printl "2" in
  let t3 = let%lwt () = delay 20. in Lwt_io.printl "3" in
  let%lwt () = Lwt.join [t1; t2; t3] in
  Lwt_io.printl "all done"

let _ = timing4 ()
let _ = Lwt_main.run (delay 35.)
```

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "file monitor")}}

<!--
Write an Lwt program that monitors the contents of a file named "log".
Specifically, your program should open the file, continually read a line from
the file, and as each line becomes available, print the line to stdout. When you
reach the end of the file (EOF), your program should terminate cleanly without
any exceptions.
-->

编写一个监视名为「log」的文件内容的 Lwt 程序。具体来说，你的程序应该打开该文件，持续从
文件中读取一行，并在每一行可用时将其打印到 stdout。当到达文件末尾（EOF）时，程序应该干净地
终止，不引发任何异常。

<!--
Here is starter code:
-->

以下是起始代码：

```ocaml
open Lwt_io
open Lwt_unix

(** [log ()] is a promise for an [input_channel] that reads from
    the file named "log". *)
let log () : input_channel Lwt.t =
  let%lwt fd = openfile "log" [O_RDONLY] 0 in
  Lwt.return (of_fd ~mode:input fd)

(** [loop ic] reads one line from [ic], prints it to stdout,
    then calls itself recursively. It is an infinite loop. *)
let rec loop (ic : input_channel) =
  failwith "TODO"
  (* hint: use [Lwt_io.read_line] and [Lwt_io.printlf] *)

(** [monitor ()] monitors the file named "log". *)
let monitor () : unit Lwt.t =
  Lwt.bind (log ()) loop

(** [handler] is a helper function for [main]. If its input is
    [End_of_file], it handles cleanly exiting the program by
    returning the unit promise. Any other input is re-raised
    with [Lwt.fail]. *)
let handler : exn -> unit Lwt.t =
  failwith "TODO"

let main () : unit Lwt.t =
  Lwt.catch monitor handler

let _ = Lwt_main.run (main ())
```

<!--
Complete `loop` and `handler`. You might find the
[Lwt manual](https://ocsigen.org/lwt/) to be useful.
-->

完成 `loop` 和 `handler`。你可能会发现 [Lwt 手册](https://ocsigen.org/lwt/) 很有用。

<!--
To compile your code, put it in a file named `monitor.ml`. Create a dune file
for it:
-->

要编译你的代码，将其放入名为 `monitor.ml` 的文件中。为它创建一个 dune 文件：

```text
(executable
 (name monitor)
 (libraries lwt.unix))
```

<!--
And run it as usual:
-->

然后像往常一样运行它：

```console
$ dune exec ./monitor.exe
```

<!--
To simulate a file to which lines are being added over time, open a new terminal
window and enter the following commands:
-->

为了模拟一个随着时间推移不断添加新行的文件，打开一个新的终端窗口并输入以下命令：

```console
$ mkfifo log
$ cat >log
```

<!--
Now anything you type into the terminal window (after pressing return) will be
added to the file named `log`. That will enable you to interactively test your
program.
-->

现在你在终端窗口中输入的任何内容（按回车键后）都会被添加到名为 `log` 的文件中。这将使你
能够以交互方式测试你的程序。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "add opt")}}

<!--
Here are the definitions for the maybe monad:
-->

以下是 Maybe 单子的定义：

```ocaml
module type Monad = sig
  type 'a t
  val return : 'a -> 'a t
  val ( >>= ) : 'a t -> ('a -> 'b t) -> 'b t
end

module Maybe : Monad =
struct
  type 'a t = 'a option

  let return x = Some x

  let ( >>= ) m f =
    match m with
    | Some x -> f x
    | None -> None

end
```

<!--
Implement `add : int Maybe.t -> int Maybe.t -> int Maybe.t`. If either of the
inputs is `None`, then the output should be `None`. Otherwise, if the inputs are
`Some a` and `Some b` then the output should be `Some (a+b)`. The definition of
`add` must be located outside of `Maybe`, as shown above, which means that your
solution may not use the constructors `None` or `Some` in its code.
-->

实现 `add : int Maybe.t -> int Maybe.t -> int Maybe.t`。如果任一输入为 `None`，则输出应为
`None`。否则，如果输入为 `Some a` 和 `Some b`，则输出应为 `Some (a+b)`。`add` 的定义必须
位于 `Maybe` 之外，如上所示，这意味着你的解答不能在代码中使用构造子 `None` 或 `Some`。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "fmap and join")}}

<!--
Here is an extended signature for monads that adds two new operations:
-->

下面是一个增加了两个新操作的单子扩展签名：

```ocaml
module type ExtMonad = sig
  type 'a t
  val return : 'a -> 'a t
  val ( >>= ) : 'a t -> ('a -> 'b t) -> 'b t
  val ( >>| ) : 'a t -> ('a -> 'b) -> 'b t
  val join : 'a t t -> 'a t
end
```

<!--
Just as the infix operator `>>=` is known as `bind`, the infix operator `>>|` is
known as `fmap`. The two operators differ only in the return type of their
function argument.
-->

正如中缀运算符 `>>=` 被称为 `bind` 一样，中缀运算符 `>>|` 被称为 `fmap`。这两个运算符仅在
其函数参数的返回类型上有所不同。

<!--
Using the box metaphor, `>>|` takes a boxed value, and a function that only
knows how to work on unboxed values, extracts the value from the box, runs the
function on it, and boxes up that output as its own return value.
-->

使用盒子比喻，`>>|` 接受一个装箱的值和一个只知道如何处理未装箱值的函数，从盒子里取出该值，
在其上运行函数，然后将该输出装箱作为自己的返回值。

<!--
Also using the box metaphor, `join` takes a value that is wrapped in two boxes
and removes one of the boxes.
-->

同样使用盒子比喻，`join` 接受一个被两层盒子包装的值，并移除其中一层盒子。

<!--
It's possible to implement `>>|` and `join` directly with pattern matching (as
we already implemented `>>=`). It's also possible to implement them without
pattern matching.
-->

可以直接使用模式匹配来实现 `>>|` 和 `join`（就像我们已经实现了 `>>=` 一样）。也可以不使用
模式匹配来实现它们。

<!--
For this exercise, do the former: implement `>>|` and `join` as part of the
`Maybe` monad, and do not use `>>=` or `return` in the body of `>>|` or `join`.
-->

在本练习中，请采用前者：将 `>>|` 和 `join` 实现为 `Maybe` 单子的一部分，并且不要在 `>>|`
或 `join` 的函数体中使用 `>>=` 或 `return`。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "fmap and join again")}}

<!--
Solve the previous exercise again.  This time, you must use `>>=` and `return`
to implement `>>|` and `join`, and you may not use `Some` or `None` in the body
of `>>|` and `join`.
-->

再次解决上一个练习。这一次，你必须使用 `>>=` 和 `return` 来实现 `>>|` 和 `join`，并且不能
在 `>>|` 或 `join` 的函数体中使用 `Some` 或 `None`。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "bind from fmap+join")}}

<!--
The previous exercise demonstrates that `>>|` and `join` can be implemented
entirely in terms of `>>=` (and `return`), without needing to know anything
about the representation type `'a t` of the monad.
-->

上一个练习表明，`>>|` 和 `join` 可以完全用 `>>=`（和 `return`）来实现，而无需了解单子的
表示类型 `'a t` 的任何信息。

<!--
It's actually possible to go the other direction. That is, `>>=` can be
implemented using just `>>|` and `join`, without needing to know anything about
the representation type `'a t`.
-->

实际上也可以反过来。也就是说，`>>=` 可以仅使用 `>>|` 和 `join` 来实现，而无需了解单子的
表示类型 `'a t` 的任何信息。

<!--
Prove that this is so by completing the following code:
-->

通过完成以下代码来证明这一点：

```ocaml
module type FmapJoinMonad = sig
  type 'a t
  val ( >>| ) : 'a t -> ('a -> 'b) -> 'b t
  val join : 'a t t -> 'a t
  val return : 'a -> 'a t
end

module type BindMonad = sig
  type 'a t
  val return : 'a -> 'a t
  val ( >>= ) : 'a t -> ('a -> 'b t) -> 'b t
end

module MakeMonad (M : FmapJoinMonad) : BindMonad = struct
  (* TODO *)
end
```

<!--
*Hint: let the types be your guide.*
-->

**提示：让类型引导你。**

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "list monad")}}

<!--
We've seen three examples of monads already; let's examine a fourth, the *list
monad*. The "something more" that it does is to upgrade functions to work on
lists instead of just single values. (Note, there is no notion of concurrency
intended here. It's not that the list monad runs functions concurrently on every
element of a list. The Lwt monad does, however, provide that kind of
functionality.)
-->

我们已经看过了三个单子的例子；让我们来考察第四个，【列表单子|List Monad】。它做的「更多事情」
是将函数升级为作用于列表，而非仅作用于单个值。（注意，这里没有任何并发的概念。列表单子并不是
在列表的每个元素上并发地运行函数。不过，Lwt 单子确实提供了那种功能。）

<!--
For example, suppose you have these functions:
-->

例如，假设你有以下函数：

```ocaml
let inc x = x + 1
let pm x = [x; -x]
```

<!--
Then the list monad could be used to apply those functions to every
element of a list and return the result as a list. For example,
-->

那么列表单子就可以用来将这些函数应用于列表的每个元素，并将结果作为列表返回。例如：

<!--
* `[1; 2; 3] >>| inc` is `[2; 3; 4]`.
* `[1; 2; 3] >>= pm` is `[1; -1; 2; -2; 3; -3]`.
* `[1; 2; 3] >>= pm >>| inc` is `[2; 0; 3; -1; 4; -2]`.
-->

* `[1; 2; 3] >>| inc` 是 `[2; 3; 4]`。
* `[1; 2; 3] >>= pm` 是 `[1; -1; 2; -2; 3; -3]`。
* `[1; 2; 3] >>= pm >>| inc` 是 `[2; 0; 3; -1; 4; -2]`。

<!--
One way to think about this is that the list monad operators take a list of
inputs to a function, run the function on all those inputs, and give you back
the combined list of outputs.
-->

理解这一点的一种方式是：列表单子运算符接受一个函数输入列表，在所有这些输入上运行该函数，
然后返回合并后的输出列表。

<!--
Complete the following definition of the list monad:
-->

完成以下列表单子的定义：

```ocaml
module type ExtMonad = sig
  type 'a t
  val return : 'a -> 'a t
  val ( >>= ) : 'a t -> ('a -> 'b t) -> 'b t
  val ( >>| ) : 'a t -> ('a -> 'b) -> 'b t
  val join : 'a t t -> 'a t
end

module ListMonad : ExtMonad = struct
  type 'a t = 'a list

  (* TODO *)
end
```

<!--
*Hints:* Leave `>>=` for last.  Let the types be your guide.  There are
two very useful list library functions that can help you.
-->

**提示：** 把 `>>=` 留到最后。让类型引导你。有两个非常有用的列表库函数可以帮助你。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "trivial monad laws")}}

<!--
Here is the world's most trivial monad. All it does is wrap a value inside a
constructor.
-->

这是世界上最平凡的单子。它所做的只是将一个值包装在一个构造子内部。

```ocaml
module Trivial : Monad = struct
  type 'a t = Wrap of 'a
  let return x = Wrap x
  let ( >>= ) (Wrap x) f = f x
end
```

<!--
Prove that the three monad laws, as formulated using `>>=` and `return`, hold
for the trivial monad.
-->

证明使用 `>>=` 和 `return` 表述的三条单子律对于这个平凡单子成立。
