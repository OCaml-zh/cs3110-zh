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
# Monads
-->

# 单子

<!--
A *monad* is more of a design pattern than a data structure. That is, there are
many data structures that, if you look at them in the right way, turn out to be
monads.
-->

【单子|Monad】与其说是一种数据结构，不如说是一种设计模式。也就是说，有许多数据结构，
如果你以正确的方式去看待它们，它们其实就是单子。

<!--
The name "monad" comes from the mathematical field of *category theory*, which
studies abstractions of mathematical structures. If you ever take a PhD level
class on programming language theory, you will likely encounter that idea in
more detail. Here, though, we will omit most of the mathematical theory and
concentrate on code.
-->

「单子」这个名称来自数学中的【范畴论|Category Theory】领域，该领域研究数学结构的抽象。
如果你以后修读博士级别的编程语言理论课程，很可能会更详细地接触到这个概念。不过在这里，
我们将省略大部分数学理论，专注于代码。

<!--
Monads became popular in the programming world through their use in Haskell, a
functional programming language that is even more pure than OCaml&mdash;that is,
Haskell avoids side effects and imperative features even more than OCaml. But no
practical language can do without side effects. After all, printing to the
screen is a side effect. So Haskell set out to control the use of side effects
through the monad design pattern. Since then, monads have become recognized as
useful in other functional programming languages, and are even starting to
appear in imperative languages.
-->

单子是通过在 Haskell 中的使用而在编程界流行起来的。Haskell 是一种比 OCaml 更纯的函数式
编程语言——也就是说，Haskell 比 OCaml 更避免副作用和命令式特性。但没有哪种实用语言能
完全没有副作用。毕竟，打印到屏幕就是一个副作用。因此，Haskell 着手通过单子设计模式来控制
副作用的使用。从那时起，单子在其他函数式编程语言中也被认为很有用，甚至开始出现在命令式
语言中。

<!--
Monads are used to model *computations*. Think of a computation as being like a
function, which maps an input to an output, but as also doing "something more."
The something more is an effect that the function has as a result of being
computed. For example, the effect might involve printing to the screen. Monads
provide an abstraction of effects, and help to make sure that effects happen in
a controlled order.
-->

单子用于对【计算|Computation】进行建模。可以把计算想象成一个函数，它将输入映射到输出，
同时还会做「更多的事情」。这「更多的事情」就是函数在被计算时产生的【效应|Effect】。
例如，这种效应可能涉及打印到屏幕。单子提供了对效应的抽象，并有助于确保效应以受控的顺序发生。

<!--
## The Monad Signature
-->

## 单子签名

<!--
For our purposes, a monad is a structure that satisfies two properties. First,
it must match the following signature:
-->

就我们的目的而言，单子是一个满足两个性质的结构。首先，它必须匹配以下签名：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Monad = sig
  type 'a t
  val return : 'a -> 'a t
  val bind : 'a t -> ('a -> 'b t) -> 'b t
end
```

<!--
Second, a monad must obey what are called the *monad laws*. We will return to
those much later, after we have studied the `return` and `bind` operations.
-->

其次，单子必须遵守所谓的【单子律|Monad Laws】。我们将在稍后学习了 `return` 和 `bind`
操作之后再回到单子律。

<!--
Think of a monad as being like a box that contains some value. The value has
type `'a`, and the box that contains it is of type `'a t`. We have previously
used a similar box metaphor for both options and promises. That was no accident:
options and promises are both examples of monads, as we will see in detail,
below.
-->

可以把单子想象成一个装着某个值的盒子。这个值的类型是 `'a`，装它的盒子的类型是 `'a t`。
我们之前对选项和期约都使用过类似的盒子比喻。这并非巧合：选项和期约都是单子的例子，
我们将在下面详细介绍。

<!--
**Return.** The `return` operation metaphorically puts a value into a box. You
can see that in its type: the input is of type `'a`, and the output is of type
`'a t`.
-->

**返回（Return）。** `return` 操作比喻性地将一个值放进盒子里。你可以从它的类型中看到
这一点：输入的类型是 `'a`，输出的类型是 `'a t`。

<!--
In terms of computations, `return` is intended to have some kind of trivial
effect. For example, if the monad represents computations whose side effect is
printing to the screen, the trivial effect would be to not print anything.
-->

就计算而言，`return` 旨在产生某种平凡的效应。例如，如果单子表示副作用是打印到屏幕的计算，
那么平凡的效应就是什么也不打印。

<!--
**Bind.** The `bind` operation metaphorically takes as input:
-->

**绑定（Bind）。** `bind` 操作比喻性地接受以下输入：

<!--
* a boxed value, which has type `'a t`, and
-->

* 一个装箱的值，其类型为 `'a t`，以及

<!--
* a function that itself takes an *unboxed* value of type `'a` as input and
  returns a *boxed* value of type `'b t` as output.
-->

* 一个函数，它本身接受一个类型为 `'a` 的**未装箱**值作为输入，并返回一个类型为 `'b t`
  的**装箱**值作为输出。

<!--
The `bind` applies its second argument to the first. That requires taking the
`'a` value out of its box, applying the function to it, and returning the
result.
-->

`bind` 将其第二个参数应用于第一个参数。这需要从盒子中取出 `'a` 值，将函数应用于它，
并返回结果。

<!--
In terms of computations, `bind` is intended to sequence effects one after
another. Continuing the running example of printing, sequencing would mean first
printing one string, then another, and `bind` would be making sure that the
printing happens in the correct order.
-->

就计算而言，`bind` 旨在将效应一个接一个地排序。继续打印的示例，排序意味着先打印一个字符串，
再打印另一个字符串，而 `bind` 确保打印按正确的顺序发生。

<!--
The usual notation for `bind` is as an infix operator written `>>=` and still
pronounced "bind". So let's revise our signature for monads:
-->

`bind` 的常用记法是一个写作 `>>=` 的中缀运算符，仍读作「bind」。因此让我们修改单子的签名：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Monad = sig
  type 'a t
  val return : 'a -> 'a t
  val ( >>= ) : 'a t -> ('a -> 'b t) -> 'b t
end
```

<!--
All of the above is likely to feel very abstract upon first reading. It will
help to see some concrete examples of monads. Once you understand several `>>=`
and `return` operations, the design pattern itself should make more sense.
-->

以上所有内容在初读时可能会感觉非常抽象。看一些单子的具体例子会有所帮助。一旦你理解了几个
`>>=` 和 `return` 操作，这个设计模式本身就会变得更容易理解。

<!--
So the next few sections look at several different examples of code in which
monads can be discovered. Because monads are a design pattern, they aren't
always obvious; it can take some study to tease out where the monad operations
are being used.
-->

因此，接下来的几节将考察几个可以发现单子的不同代码示例。因为单子是一种设计模式，它们并不
总是显而易见的；可能需要一些研究才能梳理出单子操作在何处被使用。

<!--
## The Maybe Monad
-->

## Maybe 单子

<!--
As we've seen before, sometimes functions are partial: there is no good output
they can produce for some inputs. For example, the function
`max_list : int list -> int` doesn't necessarily have a good output value to
return for the empty list. One possibility is to raise an exception. Another
possibility is to change the return type to be `int option`, and use `None` to
represent the function's inability to produce an output. In other words, *maybe*
the function produces an output, or *maybe* it is unable to do so hence returns
`None`.
-->

正如我们之前看到的，有时函数是偏函数：对于某些输入，它们无法产生好的输出。例如，函数
`max_list : int list -> int` 对于空列表不一定有合适的输出值可返回。一种可能性是引发异常。
另一种可能性是将返回类型改为 `int option`，并使用 `None` 来表示函数无法产生输出。换句话说，
**也许（maybe）**函数会产生一个输出，**也许**它无法做到从而返回 `None`。

<!--
As another example, consider the built-in OCaml integer division function
`( / ) : int -> int -> int`. If its second argument is zero, it raises an
exception. Another possibility, though, would be to change its type to be
`( / ) : int -> int -> int option`, and return `None` whenever the divisor is
zero.
-->

再举一个例子，考虑内置的 OCaml 整数除法函数 `( / ) : int -> int -> int`。如果它的第二个
参数为零，它会引发异常。不过，另一种可能性是将其类型改为 `( / ) : int -> int -> int option`，
每当除数为零时就返回 `None`。

<!--
Both of those examples involved changing the output type of a partial function
to be an option, thus making the function total. That's a nice way to program,
until you start trying to combine many functions together. For example, because
all the integer operations&mdash;addition, subtraction, division,
multiplication, negation, etc.&mdash;expect an `int` (or two) as input, you can
form large expressions out of them. But as soon as you change the output type of
division to be an option, you lose that *compositionality*.
-->

这两个例子都涉及将偏函数的输出类型改为选项，从而使函数成为全函数。这是一种很好的编程方式，
直到你开始尝试将许多函数组合在一起。例如，因为所有的整数运算——加、减、除、乘、取负等——
都期望一个（或两个）`int` 作为输入，所以你可以用它们组成大表达式。但一旦你将除法的输出类型
改为选项，你就失去了那种【可组合性|Compositionality】。

<!--
Here's some code to make that idea concrete:
-->

下面是一些使这个想法具体化的代码：

```{code-cell} ocaml
(* works fine *)
let x = 1 + (4 / 2)
```

```{code-cell} ocaml
:tags: ["raises-exception"]
let div (x:int) (y:int) : int option =
  if y = 0 then None else Some (x / y)

let ( / ) = div

(* won't type check *)
let x = 1 + (4 / 2)
```

<!--
The problem is that we can't add an `int` to an `int option`:  the addition
operator expects its second input to be of type `int`, but the new division
operator returns a value of type `int option`.
-->

问题在于我们不能将一个 `int` 加到一个 `int option` 上：加法运算符期望其第二个输入的类型
是 `int`，但新的除法运算符返回的是类型为 `int option` 的值。

<!--
One possibility would be to re-code all the existing operators to
accept `int option` as input.  For example,
-->

一种可能性是重写所有现有的运算符，使其接受 `int option` 作为输入。例如：

```{code-cell} ocaml
:tags: ["hide-output"]
let plus_opt (x:int option) (y:int option) : int option =
  match x,y with
  | None, _ | _, None -> None
  | Some a, Some b -> Some (Stdlib.( + ) a b)

let ( + ) = plus_opt

let minus_opt (x:int option) (y:int option) : int option =
  match x,y with
  | None, _ | _, None -> None
  | Some a, Some b -> Some (Stdlib.( - ) a b)

let ( - ) = minus_opt

let mult_opt (x:int option) (y:int option) : int option =
  match x,y with
  | None, _ | _, None -> None
  | Some a, Some b -> Some (Stdlib.( * ) a b)

let ( * ) = mult_opt

let div_opt (x:int option) (y:int option) : int option =
  match x,y with
  | None, _ | _, None -> None
  | Some a, Some b ->
    if b=0 then None else Some (Stdlib.( / ) a b)

let ( / ) = div_opt
```

```{code-cell} ocaml
(* does type check *)
let x = Some 1 + (Some 4 / Some 2)
```

<!--
But that's a tremendous amount of code duplication. We ought to apply the
Abstraction Principle and deduplicate. Three of the four operators can be
handled by abstracting a function that just does some pattern matching to
propagate `None`:
-->

但这是大量的代码重复。我们应该应用抽象原则进行去重。四个运算符中的三个可以通过抽象出一个
只做模式匹配以传播 `None` 的函数来处理：

```{code-cell} ocaml
let propagate_none (op : int -> int -> int) (x : int option) (y : int option) =
  match x, y with
  | None, _ | _, None -> None
  | Some a, Some b -> Some (op a b)

let ( + ) = propagate_none Stdlib.( + )
let ( - ) = propagate_none Stdlib.( - )
let ( * ) = propagate_none Stdlib.( * )
```

<!--
Unfortunately, division is harder to deduplicate. We can't just pass
`Stdlib.( / )` to `propagate_none`, because neither of those functions will
check to see whether the divisor is zero. It would be nice if we could pass our
function `div : int -> int -> int option` to `propagate_none`, but the return
type of `div` makes that impossible.
-->

不幸的是，除法更难去重。我们不能直接将 `Stdlib.( / )` 传递给 `propagate_none`，因为这两
个函数都不会检查除数是否为零。如果能将我们的函数 `div : int -> int -> int option` 传递给
`propagate_none` 就好了，但 `div` 的返回类型使这不可能实现。

<!--
So, let's rewrite `propagate_none` to accept an operator of the same type as
`div`, which makes it easy to implement division:
-->

因此，让我们重写 `propagate_none`，使其接受与 `div` 类型相同的运算符，这使得实现除法变得
很容易：

```{code-cell} ocaml
let propagate_none
  (op : int -> int -> int option) (x : int option) (y : int option)
=
  match x, y with
  | None, _ | _, None -> None
  | Some a, Some b -> op a b

let ( / ) = propagate_none div
```

<!--
Implementing the other three operations requires a little more work, because
their return type is `int` not `int option`. We need to wrap their return value
with `Some`:
-->

实现另外三个操作需要多做一点工作，因为它们的返回类型是 `int` 而非 `int option`。我们需要
用 `Some` 包装它们的返回值：

```{code-cell} ocaml
let wrap_output (op : int -> int -> int) (x : int) (y : int) : int option =
  Some (op x y)

let ( + ) = propagate_none (wrap_output Stdlib.( + ))
let ( - ) = propagate_none (wrap_output Stdlib.( - ))
let ( * ) = propagate_none (wrap_output Stdlib.( * ))
```

<!--
Finally, we could re-implement `div` to use `wrap_output`:
-->

最后，我们可以重新实现 `div` 以使用 `wrap_output`：

```{code-cell} ocaml
let div (x : int) (y : int) : int option =
  if y = 0 then None else wrap_output Stdlib.( / ) x y

let ( / ) = propagate_none div
```

<!--
**Where's the Monad?** The work we just did was to take functions on integers
and transform them into functions on values that maybe are integers, but maybe
are not&mdash;that is, values that are either `Some i` where `i` is an integer,
or are `None`. We can think of these "upgraded" functions as computations that
*may have the effect of producing nothing*. They produce metaphorical boxes, and
those boxes may be full of something, or contain nothing.
-->

**单子在哪里？** 我们刚刚做的工作是把整数上的函数转换为「可能是整数，也可能不是整数」的值
上的函数——也就是说，值为 `Some i`（其中 `i` 是整数）或 `None`。我们可以将这些「升级后」
的函数视为**可能产生「无」这一效应**的计算。它们产生比喻性的盒子，这些盒子可能装有东西，
也可能什么也没有。

<!--
There were two fundamental ideas in the code we just wrote, which correspond to
the monad operations of `return` and `bind`.
-->

我们刚才编写的代码中有两个基本思想，它们对应于单子的 `return` 和 `bind` 操作。

<!--
The first (which admittedly seems trivial) was upgrading a value from `int` to
`int option` by wrapping it with `Some`. That's what the body of `wrap_output`
does. We could expose that idea even more clearly by defining the following
function:
-->

第一个（诚然看起来很平凡）是通过用 `Some` 包装一个值来将其从 `int` 升级为 `int option`。
这正是 `wrap_output` 函数体所做的事情。我们可以通过定义以下函数来更清晰地表达这个想法：

```{code-cell} ocaml
let return (x : int) : int option = Some x
```

<!--
This function has the *trivial effect* of putting a value into the metaphorical
box.
-->

这个函数具有将值放入比喻性盒子中的**平凡效应**。

<!--
The second idea was factoring out code to handle all the pattern matching
against `None`. We had to upgrade functions whose inputs were of type `int` to
instead accept inputs of type `int option`. Here's that idea expressed as its
own function:
-->

第二个思想是提取出处理所有针对 `None` 的模式匹配的代码。我们必须将输入类型为 `int` 的函数
升级为接受 `int option` 类型的输入。下面是将这个想法表达为独立函数的代码：

```{code-cell} ocaml
let bind (x : int option) (op : int -> int option) : int option =
  match x with
  | None -> None
  | Some a -> op a

let ( >>= ) = bind
```

<!--
The `bind` function can be understood as doing the core work of upgrading `op`
from a function that accepts an `int` as input to a function that accepts an
`int option` as input. In fact, we could even write a function that does that
upgrading for us using `bind`:
-->

`bind` 函数可以理解为完成了将 `op` 从接受 `int` 作为输入的函数升级为接受 `int option`
作为输入的函数的核心工作。事实上，我们甚至可以使用 `bind` 编写一个替我们完成这种升级的函数：

```{code-cell} ocaml
let upgrade : (int -> int option) -> (int option -> int option) =
  fun (op : int -> int option) (x : int option) -> (x >>= op)
```

<!--
All those type annotations are intended to help the reader understand
the function.  Of course, it could be written much more simply as:
-->

所有这些类型标注都是为了帮助读者理解该函数。当然，它也可以写得简单得多：

```{code-cell} ocaml
let upgrade op x = x >>= op
```

<!--
Using just the `return` and `>>=` functions, we could re-implement the
arithmetic operations from above:
-->

仅使用 `return` 和 `>>=` 函数，我们就可以重新实现上面的算术运算：

```{code-cell} ocaml
let ( + ) (x : int option) (y : int option) : int option =
  x >>= fun a ->
  y >>= fun b ->
  return (Stdlib.( + ) a b)

let ( - ) (x : int option) (y : int option) : int option =
  x >>= fun a ->
  y >>= fun b ->
  return (Stdlib.( - ) a b)

let ( * ) (x : int option) (y : int option) : int option =
  x >>= fun a ->
  y >>= fun b ->
  return (Stdlib.( * ) a b)

let ( / ) (x : int option) (y : int option) : int option =
  x >>= fun a ->
  y >>= fun b ->
  if b = 0 then None else return (Stdlib.( / ) a b)
```

<!--
Recall, from our discussion of the bind operator in Lwt, that the syntax above
should be parsed by your eye as
-->

回想一下我们在讨论 Lwt 中的绑定运算符时所说的，上面的语法应该用眼睛解析为：

<!--
* take `x` and extract from it the value `a`,
* then take `y` and extract from it `b`,
* then use `a` and `b` to construct a return value.
-->

* 取出 `x` 并从中提取值 `a`，
* 然后取出 `y` 并从中提取值 `b`，
* 然后使用 `a` 和 `b` 构造返回值。

<!--
Of course, there's still a fair amount of duplication going on there. We can
de-duplicate by using the same techniques as we did before:
-->

当然，那里仍然有相当多的重复代码。我们可以使用与之前相同的技术来去重：

```{code-cell} ocaml
let upgrade_binary op x y =
  x >>= fun a ->
  y >>= fun b ->
  op a b

let return_binary op x y = return (op x y)

let ( + ) = upgrade_binary (return_binary Stdlib.( + ))
let ( - ) = upgrade_binary (return_binary Stdlib.( - ))
let ( * ) = upgrade_binary (return_binary Stdlib.( * ))
let ( / ) = upgrade_binary div
```

<!--
**The Maybe Monad.** The monad we just discovered goes by several names: the
*maybe monad* (as in, "maybe there's a value, maybe not"), the *error monad* (as
in, "either there's a value or an error", and error is represented by
`None`&mdash;though some authors would want an error monad to be able to
represent multiple kinds of errors rather than just collapse them all to
`None`), and the *option monad* (which is obvious).
-->

**Maybe 单子。** 我们刚刚发现的单子有几个名称：【Maybe 单子|Maybe Monad】（意思是「也许
有值，也许没有」）、【错误单子|Error Monad】（意思是「要么有值，要么有错误」，而错误由
`None` 表示——尽管有些作者希望错误单子能表示多种错误而非将它们全部折叠为 `None`），以及
【选项单子|Option Monad】（这很明显）。

<!--
Here's an implementation of the monad signature for the maybe monad:
-->

下面是 Maybe 单子对单子签名的实现：

```{code-cell} ocaml
module Maybe : Monad = struct
  type 'a t = 'a option

  let return x = Some x

  let (>>=) m f =
    match m with
    | None -> None
    | Some x -> f x
end
```

<!--
These are the same implementations of `return` and `>>=` as we invented above,
but without the type annotations to force them to work only on integers. Indeed,
we never needed those annotations; they just helped make the code above a little
clearer.
-->

这些 `return` 和 `>>=` 的实现与我们上面发明的相同，只是去掉了强制它们只能用于整数的类型标注。
事实上，我们从来不需要这些标注；它们只是让上面的代码看起来更清晰一点。

<!--
In practice the `return` function here is quite trivial and not really
necessary. But the `>>=` operator can be used to replace a lot of boilerplate
pattern matching, as we saw in the final implementation of the arithmetic
operators above. There's just a single pattern match, which is inside of `>>=`.
Compare that to the original implementations of `plus_opt`, etc., which had many
pattern matches.
-->

在实践中，这里的 `return` 函数非常平凡，其实并不真正需要。但 `>>=` 运算符可以用来替代大量
样板式的模式匹配，正如我们在上面算术运算符的最终实现中看到的那样。那里只有一个模式匹配，就在
`>>=` 内部。将其与最初的 `plus_opt` 等实现相比，后者有很多模式匹配。

<!--
The result is we get code that (once you understand how to read the bind
operator) is easier to read and easier to maintain.
-->

结果是我们得到了（一旦你理解了如何阅读绑定运算符）更易读、更易维护的代码。

<!--
Now that we're done playing with integer operators, we should restore
their original meaning for the rest of this file:
-->

既然我们已经完成了整数运算符的演示，应该为本文件的其余部分恢复它们的原始含义：

```{code-cell} ocaml
let ( + ) = Stdlib.( + )
let ( - ) = Stdlib.( - )
let ( * ) = Stdlib.( * )
let ( / ) = Stdlib.( / )
```

<!--
## Example: The Writer Monad
-->

## 示例：Writer 单子

<!--
When trying to diagnose faults in a system, it's often the case that a *log* of
what functions have been called, as well as what their inputs and outputs were,
would be helpful.
-->

在尝试诊断系统故障时，一份记录哪些函数被调用以及它们的输入和输出是什么的【日志|Log】往往
很有帮助。

<!--
Imagine that we had two functions we wanted to debug, both of type `int -> int`.
For example:
-->

想象一下，我们有两个想要调试的函数，它们的类型都是 `int -> int`。例如：

```{code-cell} ocaml
let inc x = x + 1
let dec x = x - 1
```

<!--
(Ok, those are really simple functions; we probably don't need any help
debugging them. But imagine they compute something far more complicated, like
encryptions or decryptions of integers.)
-->

（好吧，这些函数真的很简单；我们可能不需要任何帮助来调试它们。但想象一下它们计算的是复杂
得多的东西，比如整数的加密或解密。）

<!--
One way to keep a log of function calls would be to augment each function to
return a pair: the integer value the function would normally return, as well as
a string containing a log message. For example:
-->

保留函数调用日志的一种方法是增强每个函数，使其返回一个偶对：函数通常返回的整数值，以及一个
包含日志消息的字符串。例如：

```{code-cell} ocaml
let inc_log x = (x + 1, Printf.sprintf "Called inc on %i; " x)
let dec_log x = (x - 1, Printf.sprintf "Called dec on %i; " x)
```

<!--
But that changes the return type of both functions, which makes it hard to
*compose* the functions. Previously, we could have written code such as
-->

但这改变了两个函数的返回类型，使得很难【组合|Compose】这些函数。以前，我们可以编写如下代码：

```{code-cell} ocaml
let id x = dec (inc x)
```

<!--
or even better
-->

或者更好：

```{code-cell} ocaml
let id x = x |> inc |> dec
```

<!--
or even better still, using the *composition operator* `>>`,
-->

或者更好，使用【组合运算符|Composition Operator】`>>`：

```{code-cell} ocaml
let ( >> ) f g x = x |> f |> g
let id = inc >> dec
```

<!--
and that would have worked just fine. But trying to do the same thing with the
loggable versions of the functions produces a type-checking error:
-->

这完全可以正常工作。但是尝试对可记录日志的函数版本做同样的事情会产生类型检查错误：

```{code-cell} ocaml
:tags: ["raises-exception"]
let id = inc_log >> dec_log
```

<!--
That's because `inc_log x` would be a pair, but `dec_log` expects simply an
integer as input.
-->

这是因为 `inc_log x` 是一个偶对，而 `dec_log` 期望的输入只是一个整数。

<!--
We could code up an upgraded version of `dec_log` that is able to take a pair as
input:
-->

我们可以编写一个升级版的 `dec_log`，使其能够接受偶对作为输入：

```{code-cell} ocaml
let dec_log_upgraded (x, s) =
  (x - 1, Printf.sprintf "%s; Called dec on %i; " s x)

let id x = x |> inc_log |> dec_log_upgraded
```

<!--
That works fine, but we also will need to code up a similar upgraded version of
`f_log` if we ever want to call them in reverse order, e.g.,
`let id = dec_log >> inc_log`. So we have to write:
-->

这能正常工作，但如果我们想按相反的顺序调用它们（例如 `let id = dec_log >> inc_log`），
我们还需要编写一个类似的 `inc_log` 升级版。所以我们不得不写：

```{code-cell} ocaml
let inc_log_upgraded (x, s) =
  (x + 1, Printf.sprintf "%s; Called inc on %i; " s x)

let id = dec_log >> inc_log_upgraded
```

<!--
And at this point we've duplicated far too much code. The implementations of
`inc` and `dec` are duplicated inside both `inc_log` and `dec_log`, as well as
inside both upgraded versions of the functions. And both the upgrades duplicate
the code for concatenating log messages together. The more functions we want to
make loggable, the worse this duplication is going to become!
-->

到这一步，我们已经重复了太多的代码。`inc` 和 `dec` 的实现在 `inc_log` 和 `dec_log` 中
都重复了，而且在两个升级版函数中也重复了。两个升级版函数还重复了将日志消息拼接在一起的代码。
我们想要支持日志记录的函数越多，这种重复就会越严重！

<!--
So, let's start over, and factor out a couple helper functions. The first helper
calls a function and produces a log message:
-->

因此，让我们重新开始，提取出几个辅助函数。第一个辅助函数调用一个函数并生成日志消息：

```{code-cell} ocaml
let log (name : string) (f : int -> int) : int -> int * string =
  fun x -> (f x, Printf.sprintf "Called %s on %i; " name x)
```

<!--
The second helper produces a logging function of type
`'a * string -> 'b * string` out of a non-loggable function:
-->

第二个辅助函数从一个非日志函数生成一个类型为 `'a * string -> 'b * string` 的日志函数：

```{code-cell} ocaml
let loggable (name : string) (f : int -> int) : int * string -> int * string =
  fun (x, s1) ->
    let (y, s2) = log name f x in
    (y, s1 ^ s2)
```

<!--
Using those helpers, we can implement the logging versions of our functions
without any duplication of code involving pairs or pattern matching or string
concatenation:
-->

使用这些辅助函数，我们可以实现函数的日志版本，而不会有任何涉及偶对、模式匹配或字符串拼接的
代码重复：

```{code-cell} ocaml
let inc' : int * string -> int * string =
  loggable "inc" inc

let dec' : int * string -> int * string =
  loggable "dec" dec

let id' : int * string -> int * string =
  inc' >> dec'
```

<!--
Here's an example usage:
-->

下面是一个使用示例：

```{code-cell} ocaml
id' (5, "")
```

<!--
Notice how it's inconvenient to call our loggable functions on integers, since
we have to pair the integer with a string. So let's write one more function to
help with that by pairing an integer with the *empty* log:
-->

注意，在整数上调用我们的可记录日志的函数有多么不便，因为我们必须将整数与字符串配对。因此，
让我们再写一个函数，通过将整数与**空**日志配对来提供帮助：

```{code-cell} ocaml
let e x = (x, "")
```

<!--
And now we can write `id' (e 5)` instead of `id' (5, "")`.
-->

现在我们可以写 `id' (e 5)`，而非 `id' (5, "")`。

<!--
**Where's the Monad?** The work we just did was to take functions on integers
and transform them into functions on integers paired with log messages. We can
think of these "upgraded" functions as computations that log. They produce
metaphorical boxes, and those boxes contain function outputs as well as log
messages.
-->

**单子在哪里？** 我们刚才做的工作是将整数上的函数转换为「整数与日志消息配对」上的函数。
我们可以将这些「升级后」的函数视为会记录日志的计算。它们产生比喻性的盒子，这些盒子包含
函数输出以及日志消息。

<!--
There were two fundamental ideas in the code we just wrote, which correspond to
the monad operations of `return` and `bind`.
-->

我们刚才编写的代码中有两个基本思想，它们对应于单子的 `return` 和 `bind` 操作。

<!--
The first was upgrading a value from `int` to `int * string` by pairing it with
the empty string. That's what `e` does. We could rename it `return`:
-->

第一个是通过与空字符串配对，将值从 `int` 升级为 `int * string`。这正是 `e` 所做的事情。
我们可以将其重命名为 `return`：

```{code-cell} ocaml
let return (x : int) : int * string = (x, "")
```

<!--
This function has the *trivial effect* of putting a value into the metaphorical
box along with the empty log message.
-->

这个函数具有将值连同空日志消息一起放入比喻性盒子中的**平凡效应**。

<!--
The second idea was factoring out code to handle pattern matching against pairs
and string concatenation. Here's that idea expressed as its own function:
-->

第二个思想是提取出处理针对偶对的模式匹配和字符串拼接的代码。下面是将这个想法表达为独立函数的
代码：

```{code-cell} ocaml
let ( >>= ) (m : int * string) (f : int -> int * string) : int * string =
  let (x, s1) = m in
  let (y, s2) = f x in
  (y, s1 ^ s2)
```

<!--
Using `>>=`, we can re-implement `loggable`, such that no pairs
or pattern matching are ever used in its body:
-->

使用 `>>=`，我们可以重新实现 `loggable`，使其函数体中不再使用任何偶对或模式匹配：

```{code-cell} ocaml
let loggable (name : string) (f : int -> int) : int * string -> int * string =
  fun m ->
    m >>= fun x ->
    log name f x
```

<!--
**The Writer Monad.** The monad we just discovered is usually called the *writer
monad* (as in, "additionally writing to a log or string"). Here's an
implementation of the monad signature for it:
-->

**Writer 单子。** 我们刚刚发现的单子通常称为【Writer 单子|Writer Monad】（意思是「额外
写入日志或字符串」）。下面是它对单子签名的实现：

```{code-cell} ocaml
module Writer : Monad = struct
  type 'a t = 'a * string

  let return x = (x, "")

  let ( >>= ) m f =
    let (x, s1) = m in
    let (y, s2) = f x in
    (y, s1 ^ s2)
end
```

<!--
As we saw with the maybe monad, these are the same implementations of `return`
and `>>=` as we invented above, but without the type annotations to force them
to work only on integers. Indeed, we never needed those annotations; they just
helped make the code above a little clearer.
-->

正如我们在 Maybe 单子中看到的，这些 `return` 和 `>>=` 的实现与我们上面发明的相同，只是去掉
了强制它们只能用于整数的类型标注。事实上，我们从来不需要这些标注；它们只是让上面的代码看
起来更清晰一点。

<!--
It's debatable which version of `loggable` is easier to read. Certainly you need
to be comfortable with the monadic style of programming to appreciate the
version of it that uses `>>=`. But if you were developing a much larger code
base (i.e., with more functions involving paired strings than just `loggable`),
using the `>>=` operator is likely to be a good choice: it means the code you
write can concentrate on the `'a` in the type `'a Writer.t` instead of on the
strings. In other words, the writer monad will take care of the strings for you,
as long as you use `return` and `>>=`.
-->

哪一个版本的 `loggable` 更易读是值得商榷的。当然，你需要习惯单子风格的编程，才能欣赏使用
`>>=` 的版本。但如果你正在开发一个大得多的代码库（即除了 `loggable` 之外还有更多涉及配对
字符串的函数），使用 `>>=` 运算符很可能是一个好选择：这意味着你编写的代码可以专注于类型
`'a Writer.t` 中的 `'a`，而非字符串。换句话说，只要你使用 `return` 和 `>>=`，Writer
单子就会替你处理好字符串。

<!--
## Example: The Lwt Monad
-->

## 示例：Lwt 单子

<!--
By now, it's probably obvious that the Lwt promises library that we discussed is
also a monad. The type `'a Lwt.t` of promises has a `return` and `bind`
operation of the right types to be a monad:
-->

到现在，我们讨论过的 Lwt 期约库显然也是一个单子。期约类型 `'a Lwt.t` 具有类型正确的
`return` 和 `bind` 操作，足以构成一个单子：

```ocaml
val return : 'a -> 'a t
val bind : 'a t -> ('a -> 'b t) -> 'b t
```

<!--
And `Lwt.Infix.( >>= )` is a synonym for `Lwt.bind`, so the library does provide
an infix bind operator.
-->

而且 `Lwt.Infix.( >>= )` 是 `Lwt.bind` 的同义词，因此该库确实提供了中缀绑定运算符。

<!--
Now we start to see some of the great power of the monad design pattern. The
implementation of `'a t` and `return` that we saw before involves creating
references, but those references are completely hidden behind the monadic
interface. Moreover, we know that `bind` involves registering callbacks, but
that functionality (which as you might imagine involves maintaining collections
of callbacks) is entirely encapsulated.
-->

现在我们开始看到单子设计模式的一些强大威力。我们之前看到的 `'a t` 和 `return` 的实现涉及
创建引用，但这些引用完全隐藏在单子接口背后。此外，我们知道 `bind` 涉及注册回调，但该功能
（你可以想象它涉及维护回调集合）被完全封装了起来。

<!--
Metaphorically, as we discussed before, the box involved here is one that starts
out empty but eventually will be filled with a value of type `'a`. The
"something more" in these computations is that values are being produced
asynchronously, rather than immediately.
-->

比喻地说，正如我们之前讨论的，这里的盒子一开始是空的，但最终会被填入一个类型为 `'a` 的值。
这些计算中的「更多事情」在于值是异步产生的，而非立即产生。

<!--
## Monad Laws
-->

## 单子律

<!--
Every data structure has not just a signature, but some expected behavior. For
example, a stack has a push and a pop operation, and we expect those operations
to behave in particular ways. For example, if we push an element onto a stack then
peek at the element on the top of the stack, we expect the to see the element that
we had just pushed.
-->

每个数据结构不仅有签名，还有一些预期的行为。例如，栈有入栈和出栈操作，我们期望这些操作以
特定方式运行。例如，如果我们将一个元素压入栈中，然后查看栈顶元素，我们期望看到刚刚压入的
元素。

<!--
A monad, though, is not just a single data structure. It's a design pattern for
data structures. So it's impossible to write specifications of `return` and
`>>=` for monads in general: the specifications would need to discuss the
particular monad, like the writer monad or the Lwt monad.
-->

然而，单子不仅仅是一个单一的数据结构。它是数据结构的设计模式。因此，无法为一般的单子编写
`return` 和 `>>=` 的规约：规约需要讨论特定的单子，例如 Writer 单子或 Lwt 单子。

<!--
On the other hand, it turns out that we can write down some laws that ought to
hold of any monad. The reason for that goes back to one of the intuitions we
gave about monads, namely, that they represent computations that have effects.
Consider Lwt, for example. We might register a callback C on promise X with
`bind`. That produces a new promise Y, on which we could register another
callback D. We expect a sequential ordering on those callbacks: C must run
before D, because Y cannot be resolved before X.
-->

另一方面，事实证明我们可以写下一些对任何单子都应当成立的定律。其原因可以追溯到我们关于单子
的一个直觉，即它们表示具有效应的计算。以 Lwt 为例。我们可能用 `bind` 在期约 X 上注册一个
回调 C。这会产生一个新期约 Y，我们可以在 Y 上注册另一个回调 D。我们期望这些回调具有顺序关系：
C 必须在 D 之前运行，因为 Y 不可能在 X 之前被解决。

<!--
That notion of *sequential order* is part of what the monad laws stipulate. We
will state those laws below. But first, let's pause to consider sequential order
in imperative languages.
-->

这种【顺序|Sequential Order】的概念是单子律所规定的一部分。我们将在下面陈述这些定律。
但首先，让我们停下来思考命令式语言中的顺序。

<!--
**Sequential Order.* In languages like Java and C, there is a semicolon that
imposes a sequential order on statements, e.g.:
-->

**顺序。** 在 Java 和 C 等语言中，分号对语句施加了顺序关系，例如：

```java
System.out.println(x);
x++;
System.out.println(x);
```

<!--
First `x` is printed, then incremented, then printed again. The effects that
those statements have must occur in that sequential order.
-->

首先打印 `x`，然后自增，然后再次打印。这些语句产生的效应必须按该顺序发生。

<!--
Let's imagine a hypothetical statement that causes no effect whatsoever. For
example, `assert true` causes nothing to happen in Java. (Some compilers will
completely ignore it and not even produce bytecode for it.) In most assembly
languages, there is likewise a "no op" instruction whose mnemonic is usually
`NOP` that also causes nothing to happen. (Technically, some clock cycles would
elapse. But there wouldn't be any changes to registers or memory.) In the theory
of programming languages, statements like this are usually called `skip`, as in,
"skip over me because I don't do anything interesting."
-->

让我们想象一条假设的、不产生任何效应的语句。例如，在 Java 中 `assert true` 不会导致任何
事情发生。（有些编译器会完全忽略它，甚至不为其生成字节码。）在大多数汇编语言中，同样有
一条「空操作」指令（助记符通常为 `NOP`），它也不会导致任何事情发生。（严格来说，会消耗一些
时钟周期。但寄存器或内存不会有任何变化。）在编程语言理论中，这类语句通常被称为 `skip`，
意思是「跳过我，因为我什么有趣的事也没做」。

<!--
Here are two laws that should hold of `skip` and semicolon:
-->

以下是 `skip` 和分号应当满足的两条定律：

<!--
* `skip; s;` should behave the same as just `s;`.
-->

* `skip; s;` 的行为应当与仅执行 `s;` 相同。

<!--
* `s; skip;` should behave the same as just `s;`.
-->

* `s; skip;` 的行为应当与仅执行 `s;` 相同。

<!--
In other words, you can remove any occurrences of `skip`, because it has no
effects. Mathematically, we say that `skip` is a *left identity* (the first law)
and a *right identity* (the second law) of semicolon.
-->

换句话说，你可以移除所有出现的 `skip`，因为它没有效应。在数学上，我们说 `skip` 是分号的
【左单位元|Left Identity】（第一条定律）和【右单位元|Right Identity】（第二条定律）。

<!--
Imperative languages also usually have a way of grouping statements together
into blocks. In Java and C, this is usually done with curly braces. Here is a
law that should hold of blocks and semicolon:
-->

命令式语言通常还有一种将语句分组到代码块中的方法。在 Java 和 C 中，这通常通过花括号实现。
以下是代码块和分号应当满足的一条定律：

<!--
* `{s1; s2;} s3;` should behave the same as `s1; {s2; s3;}`.
-->

* `{s1; s2;} s3;` 的行为应当与 `s1; {s2; s3;}` 相同。

<!--
In other words, the order is always `s1` then `s2` then `s3`, regardless of
whether you group the first two statements into a block or the second two into a
block. So you could even remove the braces and just write `s1; s2; s3;`, which
is what we normally do anyway. Mathematically, we say that semicolon is
*associative.*
-->

换句话说，顺序始终是先 `s1`、再 `s2`、再 `s3`，无论你是将前两条语句分为一个块还是将后两条
分为一个块。因此你甚至可以去掉花括号，直接写成 `s1; s2; s3;`，这也是我们通常的做法。
在数学上，我们说分号满足【结合律|Associative】。

<!--
**Sequential Order with the Monad Laws.** The three laws above embody exactly
the same intuition as the monad laws, which we will now state. The monad laws
are just a bit more abstract hence harder to understand at first.
-->

**单子律中的顺序。** 上述三条定律体现了与单子律完全相同的直觉，我们现在就来陈述单子律。
单子律只是稍微更抽象一些，因此初看时更难理解。

<!--
Suppose that we have any monad, which as usual must have the following
signature:
-->

假设我们有任意一个单子，像往常一样，它必须具有以下签名：

```{code-cell} ocaml
module type Monad = sig
  type 'a t
  val return : 'a -> 'a t
  val ( >>= ) : 'a t -> ('a -> 'b t) -> 'b t
end
```

<!--
The three monad laws are as follows:
-->

三条单子律如下：

<!--
* **Law 1:** `return x >>= f` behaves the same as `f x`.
-->

* **定律 1：** `return x >>= f` 的行为与 `f x` 相同。

<!--
* **Law 2:** `m >>= return` behaves the same as `m`.
-->

* **定律 2：** `m >>= return` 的行为与 `m` 相同。

<!--
* **Law 3:** `(m >>= f) >>= g` behaves the same as `m >>= (fun x -> f x >>= g)`.
-->

* **定律 3：** `(m >>= f) >>= g` 的行为与 `m >>= (fun x -> f x >>= g)` 相同。

<!--
Here, "behaves the same as" means that the two expressions will both evaluate to
the same value, or they will both go into an infinite loop, or they will both
raise the same exception.
-->

在这里，「行为与……相同」意味着两个表达式要么都求值为相同的值，要么都进入无限循环，要么都
引发相同的异常。

<!--
These laws are mathematically saying the same things as the laws for `skip`,
semicolon, and braces that we saw above: `return` is a left and right identity
of `>>=`, and `>>=` is associative. Let's look at each law in more detail.
-->

这些定律在数学上与我们上面看到的 `skip`、分号和花括号的定律表达的是同一件事：`return` 是
`>>=` 的左单位元和右单位元，且 `>>=` 满足结合律。让我们更详细地看每一条定律。

<!--
*Law 1* says that having the trivial effect on a value, then binding a function
on it, is the same as just calling the function on the value. Consider the maybe
monad: `return x` would be `Some x`, and `>>= f` would extract `x` and apply `f`
to it. Or consider the Lwt monad: `return x` would be a promise that is already
resolved with `x`, and `>>= f` would register `f` as a callback to run on `x`.
-->

**定律 1** 说的是，对一个值施加平凡效应，然后再在其上绑定一个函数，等同于直接在该值上调用
该函数。考虑 Maybe 单子：`return x` 就是 `Some x`，而 `>>= f` 会提取 `x` 并将 `f` 应用
于它。或者考虑 Lwt 单子：`return x` 是一个已经以 `x` 解决的期约，而 `>>= f` 会将 `f` 注册
为要在 `x` 上运行的回调。

<!--
*Law 2* says that binding on the trivial effect is the same as just not having
the effect. Consider the maybe monad: `m >>= return` would depend upon whether
`m` is `Some x` or `None`. In the former case, binding would extract `x`, and
`return` would just re-wrap it with `Some`. In the latter case, binding would
just return `None`. Similarly, with Lwt, binding on `m` would register `return`
as a callback to be run on the contents of `m` after it is resolved, and
`return` would just take those contents and put them back into an already
resolved promise.
-->

**定律 2** 说的是，绑定平凡效应等同于没有效应。考虑 Maybe 单子：`m >>= return` 取决于
`m` 是 `Some x` 还是 `None`。在前一种情况下，绑定会提取 `x`，而 `return` 只是用 `Some`
重新包装它。在后一种情况下，绑定只是返回 `None`。类似地，在 Lwt 中，在 `m` 上绑定会将
`return` 注册为在 `m` 解决后在其内容上运行的回调，而 `return` 只是把这些内容重新放回一个
已解决的期约中。

<!--
*Law 3* says that bind sequences effects correctly, but it's harder to see it in
this law than it was in the version above with semicolon and braces. Law 3 would
be clearer if we could rewrite it as
-->

**定律 3** 说的是，绑定正确地对效应进行排序，但在这条定律中比在上面分号和花括号的版本中更难
看出来。如果我们能将其重写为：

<!--
>`(m >>= f) >>= g` behaves the same as `m >>= (f >>= g)`.
-->

> `(m >>= f) >>= g` 的行为与 `m >>= (f >>= g)` 相同。

<!--
But the problem is that doesn't type check: `f >>= g` doesn't have the right
type to be on the right-hand side of `>>=`. So we have to insert an extra
anonymous function `fun x -> ...` to make the types correct.
-->

定律 3 就会清晰得多。但问题在于那样无法通过类型检查：`f >>= g` 没有正确的类型来放在 `>>=`
的右侧。所以我们必须插入一个额外的匿名函数 `fun x -> ...` 来使类型正确。

<!--
## Composition and Monad Laws
-->

## 组合与单子律

<!--
There is another monad operator called `compose` that can be used to compose
monadic functions. For example, suppose you have a monad with type `'a t`, and
two functions:
-->

还有另一个称为 `compose` 的单子运算符，可用于组合单子函数。例如，假设你有一个类型为 `'a t`
的单子，以及两个函数：

* `f : 'a -> 'b t`
* `g : 'b -> 'c t`

<!--
The composition of those functions would be
-->

这些函数的组合将是：

* `compose f g : 'a -> 'c t`

<!--
That is, the composition would take a value of type `'a`, apply `f` to it, extract
the `'b` out of the result, apply `g` to it, and return that value.
-->

也就是说，组合将接受一个类型为 `'a` 的值，对其应用 `f`，从结果中提取 `'b`，对其应用 `g`，
并返回该值。

<!--
We can code up `compose` using `>>=`; we don't need to know anything more about
the inner workings of the monad:
-->

我们可以使用 `>>=` 编写 `compose`；我们不需要了解有关单子内部工作原理的任何更多信息：

```{code-cell} ocaml
let compose f g x =
  f x >>= fun y ->
  g y

let ( >=> ) = compose
```

<!--
As the last line suggests, `compose` can be expressed as infix operator written
`>=>`.
-->

正如最后一行所示，`compose` 可以表示为写作 `>=>` 的中缀运算符。

<!--
Returning to our example of the maybe monad with a safe division operator,
imagine that we have increment and decrement functions:
-->

回到我们带有安全除法运算符的 Maybe 单子示例，想象我们有自增和自减函数：

```{code-cell} ocaml
let inc (x : int) : int option = Some (x + 1)
let dec (x : int) : int option = Some (x - 1)
let ( >>= ) x op =
  match x with
  | None -> None
  | Some a -> op a
```

<!--
The monadic compose operator would enable us to compose those two into
an identity function without having to write any additional code:
-->

单子组合运算符使我们能够将这两个函数组合成一个恒等函数，而无需编写任何额外的代码：

```{code-cell} ocaml
let ( >=> ) f g x =
  f x >>= fun y ->
  g y

let id : int -> int option = inc >=> dec
```

<!--
Using the compose operator, there is a much cleaner formulation of the monad
laws:
-->

使用组合运算符，单子律有了一个清晰得多的表述：

<!--
* **Law 1:** `return >=> f` behaves the same as `f`.
-->

* **定律 1：** `return >=> f` 的行为与 `f` 相同。

<!--
* **Law 2:** `f >=> return` behaves the same as `f`.
-->

* **定律 2：** `f >=> return` 的行为与 `f` 相同。

<!--
* **Law 3:** `(f >=> g) >=> h` behaves the same as `f >=> (g >=> h)`.
-->

* **定律 3：** `(f >=> g) >=> h` 的行为与 `f >=> (g >=> h)` 相同。

<!--
In that formulation, it becomes immediately clear that `return` is a left and
right identity, and that composition is associative.
-->

在这个表述中，`return` 是左单位元和右单位元，且组合满足结合律，这一点立刻变得一目了然。
