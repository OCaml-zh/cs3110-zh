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
# Sequences
-->

# 序列

<!--
A *sequence* is an infinite list. For example, the infinite list of all natural
numbers would be a sequence. So would the list of all primes, or all Fibonacci
numbers. How can we efficiently represent infinite lists? Obviously we can't
store the whole list in memory.
-->

【序列|Sequence】是一个无限列表。例如，所有自然数组成的无限列表就是一个序列；所有质数或所有斐波那契数组成的列表也是如此。
我们如何高效地表示无限列表呢？显然，我们无法将整个列表存储在内存中。

<!--
We already know that OCaml allows us to create recursive functions&mdash;that
is, functions defined in terms of themselves. It turns out we can define other
values in terms of themselves, too.
-->

我们已经知道 OCaml 允许我们创建【递归函数|Recursive Function】——即用自身定义的函数。
事实证明，我们也可以用自身来定义其他值。

```{code-cell} ocaml
let rec ones = 1 :: ones
```

```{code-cell} ocaml
let rec a = 0 :: b and b = 1 :: a
```

<!--
The expressions above create *recursive values*. The list `ones` contains an
infinite sequence of `1`, and the lists `a` and `b` alternate infinitely between
`0` and `1`. As the lists are infinite, the toplevel cannot print them in their
entirety. Instead, it indicates a *cycle*: the list cycles back to its
beginning. Even though these lists represent an infinite sequence of values,
their representation in memory is finite: they are linked lists with back
pointers that create those cycles.
-->

上面的表达式创建了【递归值|Recursive Values】。列表 `ones` 包含无限个 `1`，而列表 `a` 和 `b` 在 `0` 和 `1` 之间无限交替。
由于这些列表是无限的，【顶层环境|Toplevel】无法完整打印它们。相反，它会指示一个【循环|Cycle】：列表循环回到其开头。
尽管这些列表表示无限的值序列，但它们在内存中的表示是有限的：它们是带有反向指针从而形成这些循环的链表。

<!--
Beyond sequences of numbers, there are other kinds of infinite mathematical
objects we might want to represent with finite data structures:

* A stream of inputs read from a file, a network socket, or a user. All of these
  are unbounded in length, hence we can think of them as being infinite in
  length. In fact, many I/O libraries treat reaching the end of an I/O stream as
  an unexpected situation and raise an exception.

* A *game tree* is a tree in which the positions of a game (e.g., chess or
  tic-tac-toe)_ are the nodes and the edges are possible moves. For some games
  this tree is in fact infinite (imagine, e.g., that the pieces on the board
  could chase each other around forever), and for other games, it's so deep that
  we would never want to manifest the entire tree, hence it is effectively
  infinite.
-->

除了数字序列之外，还有其他类型的无限数学对象，我们可能希望用有限的数据结构来表示它们：

* 从文件、网络套接字或用户处读取的输入流。所有这些输入的长度都是无界的，因此我们可以认为它们的长度是无限的。
  事实上，许多 I/O 库都将到达 I/O 流末尾视为意外情况并引发异常。

* 【博弈树|Game Tree】是一种树，其中游戏的局面（例如国际象棋或井字棋）是节点，边是可能的走法。
  对于某些游戏，这棵树实际上是无限的（例如想象棋盘上的棋子可以永远互相追逐）；
  对于另一些游戏，它太深以至于我们永远不想展开整棵树，因此它实质上也是无限的。

<!--
## How Not to Define a Sequence
-->

## 定义序列的错误方式

<!--
Suppose we wanted to represent the first of those examples: the sequence of all
natural numbers. Some of the obvious things we might try simply don't work:
-->

假设我们想要表示上述第一个例子：所有自然数组成的序列。我们可能尝试的一些显而易见的方法根本行不通：

```{code-cell} ocaml
(** [from n] is the infinite list [[n; n + 1; n + 2; ...]]. *)
let rec from n = n :: from (n + 1)
```

```ocaml
(** [nats] is the infinite list of natural numbers [[0; 1; ...]]. *)
let nats = from 0
```

```text
Stack overflow during evaluation (looping recursion?).
```

<!--
The problem with that attempt is that `nats` attempts to compute the entire
infinite sequence of natural numbers. Because the function isn't tail recursive,
it quickly overflows the stack. If it were tail recursive, it would go into an
infinite loop.
-->

这种尝试的问题在于，`nats` 试图计算整个无限自然数序列。
由于该函数不是【尾递归|Tail Recursive】的，它很快就会栈溢出。即使它是尾递归的，也会陷入无限循环。

<!--
Here's another attempt, using what we discovered above about recursive values:
-->

这是另一种尝试，利用了我们上面发现的关于递归值的特性：

```{code-cell} ocaml
:tags: ["raises-exception"]
let rec nats = 0 :: List.map (fun x -> x + 1) nats
```

<!--
That attempt doesn't work for a more subtle reason. In the definition of a
recursive value, we are not permitted to use a value before it is finished being
defined. The problem is that `List.map` is applied to `nats`, and therefore
pattern matches to extract the head and tail of `nats`. But we are in the middle
of defining `nats`, so that use of `nats` is not permitted.
-->

这种尝试失败的原因更加微妙。在递归值的定义中，不允许在某个值完成定义之前使用它。
问题在于 `List.map` 被应用到了 `nats` 上，因此会进行模式匹配以提取 `nats` 的头部和尾部。
但我们正处于定义 `nats` 的过程中，所以这种对 `nats` 的使用是不被允许的。

<!--
## How to Correctly Define a Sequence
-->

## 如何正确地定义序列

<!--
We can try to define a sequence by analogy to how we can define (finite) lists.
Recall that definition:
-->

我们可以类比（有限）列表的定义方式来尝试定义序列。回想一下那个定义：

```{code-cell} ocaml
type 'a mylist = Nil | Cons of 'a * 'a mylist
```

<!--
We could try to convert that into a definition for sequences:
-->

我们可以尝试把它转换成序列的定义：

```{code-cell} ocaml
type 'a sequence = Cons of 'a * 'a sequence
```

<!--
Note that we got rid of the `Nil` constructor, because the empty list is finite,
but we want only infinite lists.
-->

请注意，我们去掉了 `Nil` 构造子，因为空列表是有限的，而我们只想要无限列表。

<!--
The problem with that definition is that it's really no better than the built-in
list in OCaml, in that we still can't define `nats`:
-->

这个定义的问题在于，它并不比 OCaml 的内置列表好多少，因为我们仍然无法定义 `nats`：

```{code-cell} ocaml
let rec from n = Cons (n, from (n + 1))
```

```ocaml
let nats = from 0
```

```text
Stack overflow during evaluation (looping recursion?).
```

<!--
As before, that definition attempts to go off and compute the entire infinite
sequence of naturals.
-->

和之前一样，这个定义试图去计算整个无限自然数序列。

<!--
What we need is a way to *pause* evaluation, so that at any point in time, only
a finite approximation to the infinite sequence has been computed. Fortunately,
we already know how to do that!
-->

我们需要的是一种【暂停|Pause】求值的方法，使得在任何时刻，只计算了无限序列的一个有限近似。
幸运的是，我们已经知道该怎么做了！

<!--
Consider the following definitions:
-->

考虑以下定义：

```{code-cell} ocaml
:tags: ["raises-exception"]
let f1 = failwith "oops"
```

```{code-cell} ocaml
let f2 = fun x -> failwith "oops"
```

```{code-cell} ocaml
:tags: ["raises-exception"]
f2 ();;
```

<!--
The definition of `f1` immediately raises an exception, whereas the definition
of `f2` does not. Why? Because `f2` wraps the `failwith` inside an anonymous
function. Recall that, according to the dynamic semantics of OCaml, **functions
are already values**. So no computation is done inside the body of the function
until it is applied. That's why `f2 ()` raises an exception.
-->

`f1` 的定义会立即引发异常，而 `f2` 的定义不会。为什么？
因为 `f2` 将 `failwith` 包装在了一个【匿名函数|Anonymous Function】中。
回想一下，根据 OCaml 的【动态语义|Dynamic Semantics】，**函数本身就已经是值了**。
因此，在函数被应用之前，函数体内部不会执行任何计算。这就是为什么 `f2 ()` 会引发异常。

<!--
We can use this property of evaluation&mdash;that functions delay
evaluation&mdash;to our advantage in defining sequences: let's wrap the tail of
a sequence inside a function. Since it doesn't really matter what argument that
function takes, we might as well let it be unit. A function that is used just to
delay computation, and in particular one that takes unit as input, is called a
*thunk*.
-->

我们可以利用求值的这一性质——函数能延迟求值——来定义序列：将序列的尾部包装在一个函数里面。
由于该函数接收什么参数其实并不重要，我们不妨让它接收 `unit`。
一个仅用于延迟计算的函数，尤其是接收 `unit` 作为输入的函数，称为【形实转换函数|Thunk】。

```{code-cell} ocaml
(** An ['a sequence] is an infinite list of values of type ['a].
    AF: [Cons (x, f)] is the sequence whose head is [x] and tail is [f ()].
    RI: none. *)
type 'a sequence = Cons of 'a * (unit -> 'a sequence)
```

<!--
This definition turns out to work quite well.  We can define `nats`, at last:
-->

事实证明这个定义非常好用。我们终于可以定义 `nats` 了：

```{code-cell} ocaml
let rec from n = Cons (n, fun () -> from (n + 1))
let nats = from 0
```

<!--
We do not get an infinite loop or a stack overflow. The evaluation of `nats` has
paused. Only the first element of it, `0`, has been computed. The remaining
elements will not be computed until they are requested. To do that, we can
define functions to access parts of a sequence, similarly to how we can access
parts of a list:
-->

我们没有遇到无限循环或栈溢出。`nats` 的求值暂停了。只有它的第一个元素 `0` 被计算了出来，其余元素在被请求之前不会被计算。
为此，我们可以像访问列表的各部分一样，定义函数来访问序列的各部分：

```{code-cell} ocaml
(** [hd s] is the head of [s]. *)
let hd (Cons (h, _)) = h
```

```{code-cell} ocaml
(** [tl s] is the tail of [s]. *)
let tl (Cons (_, t)) = t ()
```

<!--
Note how, in the definition of `tl`, we must apply the function `t` to `()` to
obtain the tail of the sequence. That is, we must *force* the thunk to evaluate
at that point, rather than continue to delay its computation.
-->

请注意，在 `tl` 的定义中，我们必须将函数 `t` 应用到 `()` 上以获得序列的尾部。
也就是说，我们必须在此处【强制求值|Force】该形实转换函数，而非继续延迟其计算。

<!--
For convenience, we can write functions that apply `hd` or `tl` multiple times
to take or drop some finite prefix of a sequence:
-->

为了方便，我们可以编写多次应用 `hd` 或 `tl` 的函数，以取出或丢弃序列的某个有限前缀：

```{code-cell} ocaml
(** [take n s] is the list of the first [n] elements of [s]. *)
let rec take n s =
  if n = 0 then [] else hd s :: take (n - 1) (tl s)

(** [drop n s] is all but the first [n] elements of [s]. *)
let rec drop n s =
  if n = 0 then s else drop (n - 1) (tl s)
```

<!--
For example:
-->

例如：

```{code-cell} ocaml
take 10 nats
```

<!--
## Programming with Sequences
-->

## 使用序列编程

<!--
Let's write some functions that manipulate sequences. It will help to have a
notation for sequences to use as part of documentation. Let's use
`<a; b; c; ...>` to denote the sequence that has elements `a`, `b`, and `c` at
its head, followed by infinitely many other elements.
-->

让我们编写一些操作序列的函数。在文档中使用一种序列记法会很有帮助。
我们用 `<a; b; c; ...>` 表示头部依次为元素 `a`、`b`、`c`，后面跟着无限多个其他元素的序列。

<!--
Here are functions to square a sequence, and to sum two sequences:
-->

下面是对序列求平方以及将两个序列相加的函数：

```{code-cell} ocaml
(** [square <a; b; c; ...>] is [<a * a; b * b; c * c; ...]. *)
let rec square (Cons (h, t)) =
  Cons (h * h, fun () -> square (t ()))

(** [sum <a1; a2; a3; ...> <b1; b2; b3; ...>] is
    [<a1 + b1; a2 + b2; a3 + b3; ...>]. *)
let rec sum (Cons (h1, t1)) (Cons (h2, t2)) =
  Cons (h1 + h2, fun () -> sum (t1 ()) (t2 ()))
```

<!--
Note how the basic template for defining both functions is the same:

* Pattern match against the input sequence(s), which must be `Cons`
  of a head and a tail function (a thunk).

* Construct a sequence as the output, which must be `Cons` of a new head and a
  new tail function (a thunk).

* In constructing the new tail function, delay the evaluation of the tail by
  immediately starting with `fun () -> ...`.

* Inside the body of that thunk, recursively apply the function being defined
  (square or sum) to the result of forcing a thunk (or thunks) to evaluate.
-->

请注意，定义这两个函数的基本模板是相同的：

* 对输入序列进行【模式匹配|Pattern Matching】，它必然是一个头部和一个尾部函数（即 thunk）组成的 `Cons`。

* 构造一个序列作为输出，它必然是一个新头部和一个新尾部函数（即 thunk）组成的 `Cons`。

* 在构造新尾部函数时，立即以 `fun () -> ...` 开头以延迟尾部的求值。

* 在该 thunk 的函数体内部，将正在定义的函数（`square` 或 `sum`）递归地应用到强制求值 thunk 后得到的结果上。

<!--
Of course, squaring and summing are just two possible ways of mapping a function
across a sequence or sequences. That suggests we could write a higher-order map
function, much like for lists:
-->

当然，求平方和相加只是将函数映射到序列上的两种可能方式。
这启发我们可以像处理列表一样，编写高阶的 `map` 函数：

```{code-cell} ocaml
(** [map f <a; b; c; ...>] is [<f a; f b; f c; ...>]. *)
let rec map f (Cons (h, t)) =
  Cons (f h, fun () -> map f (t ()))

(** [map2 f <a1; b1; c1;...> <a2; b2; c2; ...>] is
    [<f a1 b1; f a2 b2; f a3 b3; ...>]. *)
let rec map2 f (Cons (h1, t1)) (Cons (h2, t2)) =
  Cons (f h1 h2, fun () -> map2 f (t1 ()) (t2 ()))

let square' = map (fun n -> n * n)
let sum' = map2 ( + )
```

<!--
Now that we have a map function for sequences, we can successfully define `nats`
in one of the clever ways we originally attempted:
-->

既然我们有了序列的 `map` 函数，就可以用最初尝试过的那种巧妙方式成功定义 `nats` 了：

```{code-cell} ocaml
let rec nats = Cons (0, fun () -> map (fun x -> x + 1) nats)
```

```{code-cell} ocaml
take 10 nats
```

<!--
Why does this work? Intuitively, `nats` is `<0; 1; 2; 3; ...>`, so mapping the
increment function over `nats` is `<1; 2; 3; 4; ...>`. If we cons `0` onto the
beginning of `<1; 2; 3; 4; ...>`, we get `<0; 1; 2; 3; ...>`, as desired. The
recursive value definition is permitted, because we never attempt to use `nats`
until after its definition is finished. In particular, the thunk delays `nats`
from being evaluated on the right-hand side of the definition.
-->

为什么这能行得通？直观地说，`nats` 是 `<0; 1; 2; 3; ...>`，所以把自增函数映射到 `nats` 上就得到 `<1; 2; 3; 4; ...>`。
如果我们在 `<1; 2; 3; 4; ...>` 开头 cons 一个 `0`，就得到了期望的 `<0; 1; 2; 3; ...>`。
这个递归值定义是被允许的，因为在 `nats` 定义完成之前我们从未试图使用它。
具体而言，thunk 延迟了定义右侧 `nats` 的求值。

<!--
Here's another clever definition. Consider the Fibonacci sequence
`<1; 1; 2; 3; 5; 8; ...>`. If we take the tail of it, we get
`<1; 2; 3; 5; 8; 13; ...>`. If we sum those two sequences, we get
`<2; 3; 5; 8; 13; 21; ...>`. That's nothing other than the tail of the tail of
the Fibonacci sequence. So if we were to prepend `[1; 1]` to it, we'd have the
actual Fibonacci sequence. That's the intuition behind this definition:
-->

这是另一个巧妙的定义。考虑斐波那契序列 `<1; 1; 2; 3; 5; 8; ...>`。
如果取它的尾部，我们得到 `<1; 2; 3; 5; 8; 13; ...>`。
如果将这两个序列相加，我们得到 `<2; 3; 5; 8; 13; 21; ...>`。
这正是斐波那契序列尾部的尾部。因此，如果在它前面前置 `[1; 1]`，我们就得到了真正的斐波那契序列。
这就是下面这个定义背后的直觉：

```{code-cell} ocaml
let rec fibs =
  Cons (1, fun () ->
    Cons (1, fun () ->
      sum fibs (tl fibs)))
```

<!--
And it works!
-->

而且它真的能工作！

```{code-cell} ocaml
take 10 fibs
```

<!--
Unfortunately, it's highly inefficient. Every time we force the computation of
the next element, it required recomputing all the previous elements, twice: once
for `fibs` and once for `tl fibs` in the last line of the definition. Try
running the code yourself. By the time we get up to the 30th number, the
computation is noticeably slow; by the time of the 100th, it seems to last
forever.
-->

不幸的是，它的效率非常低下。每当我们强制计算下一个元素时，它都需要把前面所有的元素重新计算两遍：
定义最后一行中的 `fibs` 一遍，`tl fibs` 又一遍。
你可以自己试着运行这段代码：算到第 30 个数时，计算就会明显变慢；算到第 100 个时，它看起来就像永远算不完一样。

<!--
Could we do better? Yes, with a little help from a new language feature:
laziness. We discuss it, next.
-->

我们能做得更好吗？可以，借助一点新语言特性：【惰性|Lazy】。我们接下来就讨论它。

<!--
## Laziness
-->

## 惰性

<!--
The example with the Fibonacci sequence demonstrates that it would be useful if
the computation of a thunk happened only once: when it is forced, the resulting
value could be remembered, and if the thunk is ever forced again, that value
could immediately be returned instead of recomputing it. That's the idea behind
the OCaml `Lazy` module:
-->

斐波那契序列的例子表明，如果一个 thunk 的计算只发生一次会很有用：
当它被强制求值时，结果值可以被记住；如果这个 thunk 以后再次被强制求值，就可以直接返回该值而无需重新计算。
这就是 OCaml `Lazy` 【模块|Module】背后的思想：

```ocaml
module Lazy :
  sig
    type 'a t = 'a lazy_t
    val force : 'a t -> 'a
    ...
  end
```

<!--
A value of type `'a Lazy.t` is a value of type `'a` whose computation has been
delayed. Intuitively, the language is being *lazy* about evaluating it: it won't
be computed until specifically demanded. The way that demand is expressed with
by *forcing* the evaluation with `Lazy.force`, which takes the `'a Lazy.t` and
causes the `'a` inside it to finally be produced. The first time a lazy value is
forced, the computation might take a long time. But the result is *cached* aka
*memoized*, and any subsequent time that lazy value is forced, the memoized
result will be returned immediately without recomputing it.
-->

类型为 `'a Lazy.t` 的值是一个计算被延迟了的 `'a` 类型的值。
直观地说，语言对它的求值是【惰性|Lazy】的：在被明确要求之前不会进行计算。
表达这种要求的方式是通过 `Lazy.force` 【强制求值|Force】，它接收 `'a Lazy.t` 并促使内部的 `'a` 最终被生成出来。
惰性值第一次被强制求值时，计算可能需要很长时间。
但结果会被【缓存|Caching】也即【记忆化|Memoized】，此后每次再次强制求值该惰性值时，都会立即返回已记忆化的结果而无需重新计算。

```{note}
<!--
"Memoized" really is the correct spelling of this term. We didn't misspell
"memorized", though it might look that way.
-->

「Memoized」确实是这个术语的正确拼写。虽然看起来很像，但我们没有把「memorized」拼错。
```

<!--
The `Lazy` module doesn't contain a function that produces a `'a Lazy.t`.
Instead, there is a keyword built-in to the OCaml syntax that does it: `lazy e`.
-->

`Lazy` 【模块|Module】本身并不包含生成 `'a Lazy.t` 的函数。相反，OCaml 语法中有一个内置的关键字来完成这件事：`lazy e`。

<!--
* **Syntax:**  `lazy e`

* **Static semantics:**  If `e : u`, then `lazy e : u Lazy.t`.

* **Dynamic semantics:** `lazy e` does not evaluate `e` to a value. Instead, it
  produces a *suspension* that, when later forced, will evaluate `e` to a value
  `v` and return `v`. Moreover, that suspension remembers that `v` is its forced
  value. And if the suspension is ever forced again, it immediately returns `v`
  instead of recomputing it.
-->

* **语法：** `lazy e`

* **静态语义：** 如果 `e : u`，那么 `lazy e : u Lazy.t`。

* **动态语义：** `lazy e` 不会将 `e` 求值为一个值。相反，它生成一个【挂起对象|Suspension】，
  当稍后被强制求值时，会将 `e` 求值为值 `v` 并返回 `v`。
  此外，该挂起对象会记住 `v` 是其强制求值后的结果；如果以后再次强制求值该挂起对象，它会立即返回 `v` 而非重新计算。

```{note}
<!--
OCaml's usual evaluation strategy is *eager* aka *strict*: it always evaluate an
argument before function application. If you want a value to be computed lazily,
you must specifically request that with the `lazy` keyword. Other function
languages, notably Haskell, are lazy by default. Laziness can be pleasant when
programming with infinite data structures. But lazy evaluation makes it harder
to reason about space and time, and it has unpleasant interactions with side
effects.
-->

OCaml 通常的求值策略是【急切|Eager】的，又称【严格|Strict】求值：它在函数应用之前总是先对参数求值。
如果你希望某个值被惰性计算，必须使用 `lazy` 关键字明确指定。
其他函数式语言（最著名的是 Haskell）默认是惰性的。在使用无限数据结构编程时，惰性会很令人愉悦；
但惰性求值使得推理空间和时间复杂度变得更困难，并且它与【副作用|Side Effects】之间存在令人不快的交互。
```

<!--
To illustrate the use of lazy values, let's try computing the 30th Fibonacci
number using this definition of `fibs`:
-->

为了说明惰性值的用法，让我们试着用下面这个 `fibs` 定义来计算第 30 个斐波那契数：

```{code-cell} ocaml
let rec fibs =
  Cons (1, fun () ->
    Cons (1, fun () ->
      sum fibs (tl fibs)))
```

```{tip}
<!--
These next few examples will make much more sense if you run them interactively,
rather than just reading this page.
-->

接下来的几个例子，如果你能交互式地运行它们，而非仅仅阅读本页，理解起来会清楚得多。
```

<!--
If we try to get the 30th Fibonacci number, it will take a long time to compute:
-->

如果我们尝试获取第 30 个斐波那契数，它将需要很长时间来计算：

```{code-cell} ocaml
let fib30long = take 30 fibs |> List.rev |> List.hd
```

<!--
But if we wrap evaluation of that with `lazy`, it will return immediately,
because the evaluation of that number has been suspended:
-->

但如果我们用 `lazy` 将其求值包装起来，它会立即返回，因为该数字的求值已经被挂起了：

```{code-cell} ocaml
let fib30lazy = lazy (take 30 fibs |> List.rev |> List.hd)
```

<!--
Later on we could force the evaluation of that lazy value, and that will take a
long time to compute, as did `fib30long`:
-->

稍后我们可以强制求值这个惰性值，它就会像 `fib30long` 一样花费很长时间来计算：

```{code-cell} ocaml
let fib30 = Lazy.force fib30lazy
```

<!--
But if we ever try to recompute that same lazy value, it will return
immediately, because the result has been memoized:
-->

但如果我们之后试图再次计算同一个惰性值，它会立即返回，因为结果已经被记忆化了：

```{code-cell} ocaml
let fib30fast = Lazy.force fib30lazy
```

<!--
Nonetheless, we still haven't totally succeeded. That particular computation of
the 30th Fibonacci number has been memoized, but if we later define some other
computation of another it won't be sped up the first time it's computed:
-->

尽管如此，我们仍然没有完全成功。第 30 个斐波那契数的那次特定计算确实被记忆化了，
但如果我们稍后定义另一个计算，它在首次计算时并不会被加速：

```{code-cell} ocaml
let fib29 = take 29 fibs |> List.rev |> List.hd
```

<!--
What we really want is to change the representation of sequences itself to make
use of lazy values.
-->

我们真正想要的是改变序列本身的表示方式，以利用惰性值。

<!--
### Lazy Sequences
-->

### 惰性序列

<!--
Here's a representation for infinite lists using lazy values:
-->

下面是使用惰性值表示无限列表的方式：

```{code-cell} ocaml
type 'a lazysequence = Cons of 'a * 'a lazysequence Lazy.t
```

<!--
We've gotten rid of the thunk, and instead are using a lazy value as the tail of
the lazy sequence. If we ever want that tail to be computed, we force it.
-->

我们去掉了 thunk，转而使用一个惰性值作为惰性序列的尾部。只要我们想计算该尾部，就强制求值它。

<!--
For sake of comparison, the following two modules implement the Fibonacci
sequence with sequences, then with lazy sequences. Try computing the 30th
Fibonacci number with both modules, and you'll see that the lazy-sequence
implementation is much faster than the standard-sequence implementation.
-->

为了便于比较，下面两个模块分别用普通序列和惰性序列实现了斐波那契序列。
试着用这两个模块计算第 30 个斐波那契数，你会发现惰性序列的实现比标准序列的实现快得多。

```{code-cell} ocaml
module SequenceFibs = struct
  type 'a sequence = Cons of 'a * (unit -> 'a sequence)

  let hd : 'a sequence -> 'a =
    fun (Cons (h, _)) -> h

  let tl : 'a sequence -> 'a sequence =
    fun (Cons (_, t)) -> t ()

  let rec take_aux n (Cons (h, t)) lst =
    if n = 0 then lst
    else take_aux (n - 1) (t ()) (h :: lst)

  let take : int -> 'a sequence -> 'a list =
    fun n s -> List.rev (take_aux n s [])

  let nth : int -> 'a sequence -> 'a =
    fun n s -> List.hd (take_aux (n + 1) s [])

  let rec sum : int sequence -> int sequence -> int sequence =
    fun (Cons (h_a, t_a)) (Cons (h_b, t_b)) ->
      Cons (h_a + h_b, fun () -> sum (t_a ()) (t_b ()))

  let rec fibs =
    Cons(1, fun () ->
      Cons(1, fun () ->
        sum (tl fibs) fibs))

  let nth_fib n =
    nth n fibs

end

module LazyFibs = struct

  type 'a lazysequence = Cons of 'a * 'a lazysequence Lazy.t

  let hd : 'a lazysequence -> 'a =
    fun (Cons (h, _)) -> h

  let tl : 'a lazysequence -> 'a lazysequence =
    fun (Cons (_, t)) -> Lazy.force t

  let rec take_aux n (Cons (h, t)) lst =
    if n = 0 then lst else
      take_aux (n - 1) (Lazy.force t) (h :: lst)

  let take : int -> 'a lazysequence -> 'a list =
    fun n s -> List.rev (take_aux n s [])

  let nth : int -> 'a lazysequence -> 'a =
    fun n s -> List.hd (take_aux (n + 1) s [])

  let rec sum : int lazysequence -> int lazysequence -> int lazysequence =
    fun (Cons (h_a, t_a)) (Cons (h_b, t_b)) ->
      Cons (h_a + h_b, lazy (sum (Lazy.force t_a) (Lazy.force t_b)))

  let rec fibs =
    Cons(1, lazy (
      Cons(1, lazy (
        sum (tl fibs) fibs))))

  let nth_fib n =
    nth n fibs
end
```
