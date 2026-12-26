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
# Function Documentation
-->

# 函数文档

<!--
*This section continues the discussion of
[documentation](../basics/documentation), which we began in chapter 2.*
-->

**本节继续第 2 章开始的关于[文档](../basics/documentation)的讨论。**

{{ video_embed | replace("%%VID%%", "ggm5rjAyjhw")}}

<!--
A specification is written for humans to read, not machines. "Specs" can take
time to write well, and it is time well spent. The main goal is clarity. It is
also important to be concise, because client programmers will not always take
the effort to read a long spec. As with anything we write, we need to be aware
of our audience when writing specifications. Some readers may need a more
verbose specification than others.
-->

规约是写给人读的，而非写给机器读的。写好「规约」可能需要时间，但这些时间花得很值。
主要目标是清晰。简洁也很重要，因为客户端程序员并不总会费力去阅读一份冗长的规约。
就像我们写的任何东西一样，在编写规约时，我们需要意识到我们的受众。有些读者可能比
其他读者需要更详细的规约。

<!--
A well-written specification usually has several parts communicating different
kinds of information about the thing specified. If we know what the usual
ingredients of a specification are, we are less likely to forget to write down
something important. Let's now look at a recipe for writing specifications.
-->

一份写得好的规约通常包含几个部分，传达关于被规约事物的不同种类信息。如果我们知道
规约通常由哪些要素组成，就不太可能忘记写下某些重要的内容。现在让我们来看看编写规约
的配方。

{{ video_embed | replace("%%VID%%", "p5OTwjNTQIs")}}

<!--
## Returns Clause
-->

## 返回子句

<!--
How might we specify `sqr`, a square-root function? First, we need to describe
its result. We will call this description the *returns clause* because it is a
part of the specification that describes the result of a function call. It is
also known as a *postcondition*: it describes a condition that holds after the
function is called. Here is an example of a returns clause:
-->

我们该如何规约平方根函数 `sqr` 呢？首先，我们需要描述它的结果。我们将这种描述称为
【返回子句|Returns Clause】，因为它是规约中描述函数调用结果的部分。它也被称为
【后置条件|Postcondition】：它描述了函数调用后成立的条件。下面是一个返回子句的示例：

```ocaml
(** Returns: [sqr x] is the square root of [x]. *)
```

<!--
But we would typically leave out the `returns:`, and simply write the returns
clause as the first sentence of the comment:
-->

但我们通常会省略 `returns:`，直接将返回子句作为注释的第一句话来写：

```ocaml
(** [sqr x] is the square root of [x]. *)
```

<!--
For numerical programming, we should probably add some information about how
accurate it is.
-->

对于数值编程，我们可能应该添加一些关于其精确度的信息。

```ocaml
(** [sqr x] is the square root of [x]. Its relative accuracy is no worse than
    [1.0e-6]. *)
```

<!--
Similarly, here's how we might write a returns clause for a `find` function:
-->

类似地，下面展示了我们如何为 `find` 函数编写返回子句：

```ocaml
(** [find lst x] is the index of [x] in [lst], starting from zero. *)
```

<!--
A good specification is concise but clear&mdash;it should say enough that the
reader understands what the function does, but without extra verbiage to plow
through and possibly cause the reader to miss the point. Sometimes there is a
balance to be struck between brevity and clarity.
-->

好的规约简洁而清晰——它应该说得足够清楚，让读者理解函数的功能，但又没有多余的废话
需要费力阅读，以免读者抓不住重点。有时需要在简洁和清晰之间取得平衡。

<!--
These two specifications use a useful trick to make them more concise: they talk
about the result of applying the function being specified to some arbitrary
arguments. Implicitly we understand that the stated postcondition holds for all
possible values of any unbound variables (the argument variables).
-->

这两个规约使用了一个有用的技巧来使它们更加简洁：它们讨论的是将所规约的函数应用于
某些任意参数的结果。我们隐含地理解，所陈述的后置条件对任何未绑定变量（即参数变量）
的所有可能值都成立。

<!--
## Requires Clause
-->

## 前置子句

<!--
The specification for `sqr` doesn't completely make sense because the square
root does not exist for some `x` of type `real`. The mathematical square root
function is a *partial* function that is defined over only part of its domain. A
good function specification is complete with respect to the possible inputs; it
provides the client with an understanding of what inputs are allowed and what
the results will be for allowed inputs.
-->

`sqr` 的规约并不完全合理，因为对于 `real` 类型的某些 `x`，平方根并不存在。数学上
的平方根函数是一个【部分函数|Partial Function】，它只在其定义域的一部分上有定义。
好的函数规约对于可能的输入是完整的；它让客户端了解允许哪些输入，以及允许的输入会
得到什么结果。

<!--
We have several ways to deal with partial functions. A straightforward approach
is to restrict the domain so that it is clear the function cannot be
legitimately used on some inputs. The specification rules out bad inputs with a
*requires clause* establishing when the function may be called. This clause is
also called a *precondition* because it describes a condition that must hold
before the function is called. Here is a requires clause for `sqr`:
-->

我们有几种处理部分函数的方法。一种直接的方法是限制定义域，以便明确函数不能合法地
用于某些输入。规约通过【前置子句|Requires Clause】来排除不良输入，从而确定何时可以
调用该函数。该子句也被称为【前置条件|Precondition】，因为它描述了在调用函数之前
必须成立的条件。下面是 `sqr` 的一个前置子句：

```ocaml
(** [sqr x] is the square root of [x]. Its relative accuracy is no worse
    than [1.0e-6].  Requires: [x >= 0]. *)
```

<!--
This specification doesn't say what happens when `x < 0`, nor does it have to.
Remember that the specification is a contract. This contract happens to push the
burden of showing that the square root exists onto the client. If the requires
clause is not satisfied, the implementation is permitted to do anything it
likes: for example, go into an infinite loop or throw an exception. The
advantage of this approach is that the implementer is free to design an
algorithm without the constraint of having to check for invalid input
parameters, which can be tedious and slow down the program. The disadvantage is
that it may be difficult to debug if the function is called improperly, because
the function can misbehave and the client has no understanding of how it might
misbehave.
-->

这份规约没有说明当 `x < 0` 时会发生什么，也不必说明。记住，规约是一份契约。这份契约
恰好将证明平方根存在的负担推给了客户端。如果不满足前置子句，实现可以做任何它想做的
事情：例如，进入死循环或抛出异常。这种方法的优点是，实现者可以自由设计算法，而不受
必须检查无效输入参数的约束——这种检查可能既繁琐又会拖慢程序。缺点是，如果函数被不当
调用，可能会很难调试，因为函数可能会表现异常，而客户端不知道它可能会如何异常。

<!--
## Raises Clause
-->

## 异常子句

<!--
Another way to deal with partial functions is to convert them into total
functions (functions defined over their entire domain). This approach is
arguably easier for the client to deal with because the function's behavior is
always defined; it has no precondition. However, it pushes work onto the
implementer and may lead to a slower implementation.
-->

处理部分函数的另一种方法是将它们转换为【全函数|Total Function】（在整个定义域上
都有定义的函数）。可以说，这种方法对客户端来说更容易处理，因为函数的行为总是有定义
的；它没有前置条件。然而，它将工作推给了实现者，并可能导致实现变慢。

<!--
How can we convert `sqr` into a total function? One approach that is (too) often
followed is to define some value that is returned in the cases that the requires
clause would have ruled out; for example:
-->

我们如何将 `sqr` 转换为全函数呢？一种（过于）常用的方法是在前置子句本会排除的情况
下定义某个返回值；例如：

```ocaml
(** [sqr x] is the square root of [x] if [x >= 0],
    with relative accuracy no worse than 1.0e-6.
    Otherwise, a negative number is returned. *)
```

<!--
This practice is not recommended because it tends to encourage broken,
hard-to-read client code. Almost any correct client of this abstraction will
write code like this if the precondition cannot be argued to hold:
-->

不推荐这种做法，因为它往往会鼓励写出残破、难以阅读的客户端代码。如果无法论证前置
条件成立，该抽象的几乎任何正确客户端都会写出像这样的代码：

```ocaml
if sqr(a) < 0.0 then ... else ...
```

<!--
The error must still be handled in the `if` expression, so the job of the client
of this abstraction isn't any easier than with a requires clause: the client
still needs to wrap an explicit test around the call in cases where it might
fail. If the test is omitted, the compiler won't complain, and the negative
number result will be silently treated as if it were a valid square root, likely
causing errors later during program execution. This coding style has been the
source of innumerable bugs and security problems in the Unix operating systems
and its descendents (e.g., Linux).
-->

错误仍然必须在 `if` 表达式中处理，因此该抽象的客户端的工作并不比使用前置子句时更
轻松：在可能失败的情况下，客户端仍然需要在调用周围包裹一个显式测试。如果省略了这个
测试，编译器不会报错，负数结果将被静默地当作有效的平方根对待，很可能会在程序执行
后期引发错误。这种编码风格一直是 Unix 操作系统及其衍生系统（例如 Linux）中无数 bug
和安全问题的根源。

<!--
A better way to make functions total is to have them raise an exception when the
expected input condition is not met. Exceptions avoid the necessity of
distracting error-handling logic in the client's code. If the function is to be
total, the specification must say what exception is raised and when. For
example, we might make our square root function total as follows:
-->

使函数成为全函数的更好方法是，当预期的输入条件不满足时，让它们引发异常。异常避免了
在客户端代码中编写分散注意力的错误处理逻辑。如果函数要成为全函数，规约必须说明何时
引发什么异常。例如，我们可以这样使平方根函数成为全函数：

```ocaml
(** [sqr x] is the square root of [x], with relative accuracy no worse
    than 1.0e-6. Raises: [Negative] if [x < 0]. *)
```

<!--
Note that the implementation of this `sqr` function must check whether `x >= 0`,
even in the production version of the code, because some client may be relying
on the exception to be raised.
-->

请注意，即使在生产版本的代码中，这个 `sqr` 函数的实现也必须检查 `x >= 0`，因为有些
客户端可能会依赖该异常被引发。

<!--
## Examples Clause
-->

## 示例子句

<!--
It can be useful to provide an illustrative example as part of a specification.
No matter how clear and well written the specification is, an example is often
useful to clients.
-->

作为规约的一部分，提供一个说明性示例会很有用。无论规约写得多么清晰和出色，示例通常
都对客户端很有帮助。

```ocaml
(** [find lst x] is the index of [x] in [lst], starting from zero.
    Example: [find ["b","a","c"] "a" = 1]. *)
```

<!--
## The Specification Game
-->

## 规约博弈

<!--
When evaluating specifications, it can be useful to imagine that a game is being
played between two people: a *specifier* and a *devious programmer.*
-->

在评估规约时，想象两个人之间正在进行一场游戏会很有用：一位【规约制定者|Specifier】
和一位【狡猾的程序员|Devious Programmer】。

<!--
Suppose that the specifier writes the following specification:
-->

假设规约制定者写了如下规约：

```ocaml
(** Returns a list. *)
val reverse : 'a list -> 'a list
```

<!--
This spec is clearly incomplete.  For example, a devious programmer could meet
the spec with an implementation that gives the following output:
-->

这份规约显然是不完整的。例如，狡猾的程序员可以用一个产生以下输出的实现来满足该
规约：

```ocaml
# reverse [1; 2; 3];;
- : int list = []
```

<!--
The specifier, upon realizing this, refines the spec as follows:
-->

规约制定者意识到这一点后，将规约完善如下：

```ocaml
(** [reverse lst] returns a list that is the same length as [lst]. *)
val reverse : 'a list -> 'a list
```

<!--
But the devious programmer discovers that the spec still allows broken
implementations:
-->

但是狡猾的程序员发现，该规约仍然允许残破的实现：

```ocaml
# reverse [1; 2; 3];;
- : int list = [0; 0; 0]
```

<!--
Finally, the specifier settles on a third spec:
-->

最后，规约制定者确定了第三份规约：

```ocaml
(** [reverse lst] returns a list [m] satisfying the following conditions:
    - [length lst = length m],
    - for all [i], [nth m i = nth lst (n - i - 1)],
      where [n] is the length of [lst].
    For example, [reverse [1; 2; 3]] is [[3; 2; 1]], and [reverse []] is [[]]. *)
val reverse : 'a list -> 'a list
```

<!--
With this spec, the devious programmer is forced to provide a working
implementation to meet the spec, so the specifier has successfully written her
spec.
-->

有了这份规约，狡猾的程序员被迫提供一个有效的实现来满足规约，因此规约制定者成功地
编写了她的规约。

<!--
The point of playing this game is to improve your ability to write
specifications. Obviously we're not advocating that you deliberately try to
violate the intent of a specification and get away with it. When reading someone
else's specification, read as generously as possible. But be ruthless about
improving your own specifications.
-->

玩这个游戏的目的是提高你编写规约的能力。显然，我们并不是提倡你故意试图违背规约的
意图并蒙混过关。在阅读别人的规约时，要尽可能宽容地理解。但对于改进你自己的规约，
要毫不留情。

<!--
## Comments
-->

## 注释

<!--
In addition to specifying functions, programmers need to provide comments in the
body of the functions. In fact, programmers usually do not write enough comments
in their code. (For a classic example, check out the
[actual comment on line 561][quake3-wtf] of the Quake 3 Arena game engine.)
-->

除了为函数编写规约外，程序员还需要在函数体中提供注释。事实上，程序员通常在代码中
写的注释不够多。（有关经典示例，请查看 Quake 3 Arena 游戏引擎中
[第 561 行的实际注释][quake3-wtf]。）

[quake3-wtf]: https://archive.softwareheritage.org/swh:1:cnt:bb0faf6919fc60636b2696f32ec9b3c2adb247fe;origin=https://github.com/id-Software/Quake-III-Arena;visit=swh:1:snp:4ab9bcef131aaf449a7c01370aff8c91dcecbf5f;anchor=swh:1:rev:dbe4ddb10315479fc00086f08e25d968b4b43c49;path=/code/game/q_math.c;lines=558-564

<!--
But this doesn't mean that adding more comments is always better. The wrong
comments will simply obscure the code further. Shoveling as many comments into
code as possible usually makes the code worse! Both code and comments are
precise tools for communication (with the computer and with other programmers)
that should be wielded carefully.
-->

但这并不意味着添加更多注释总是更好的。错误的注释只会让代码更加晦涩难懂。往代码里
尽可能多地塞注释通常会让代码变得更糟！代码和注释都是用于（与计算机和其他程序员）
沟通的精确工具，应该谨慎使用。

<!--
It is particularly annoying to read code that contains many interspersed
comments (typically of questionable value), e.g.:
-->

阅读包含许多零散注释（通常价值可疑）的代码尤其令人恼火，例如：

```ocaml
let y = x + 1 (* make y one greater than x *)
```

<!--
For complex algorithms, some comments may be necessary to explain how the code
implementing the algorithm works. Programmers are often tempted to write
comments about the algorithm interspersed through the code. But someone reading
the code will often find these comments confusing because they don't have a
high-level picture of the algorithm. It is usually better to write a
paragraph-style comment at the beginning of the function explaining how its
implementation works. Explicit points in the code that need to be related to
that paragraph can then be marked with very brief comments, like `(* case 1 *)`.
-->

对于复杂的算法，可能需要一些注释来解释实现该算法的代码是如何工作的。程序员经常会
忍不住在代码中穿插关于算法的注释。但阅读代码的人往往会觉得这些注释令人困惑，因为
他们没有对算法的整体认识。通常更好的做法是在函数的开头写一段文字形式的注释，解释
其实现的工作原理。然后，代码中需要与该段落对应的明确位置可以用非常简短的注释来
标记，比如 `(* case 1 *)`。

<!--
Another common but well-intentioned mistake is giving variables long,
descriptive names, as in the following verbose code:
-->

另一个常见但出于好意的错误是给变量起又长又具描述性的名字，如下面这段冗长的代码
所示：

```{code-cell} ocaml
let number_of_zeros the_list =
  List.fold_left (fun (accumulator : int) (list_element : int) ->
    accumulator + (if list_element = 0 then 1 else 0)) 0 the_list
```

<!--
Code using such long names is verbose and hard to read. Instead of trying to
embed a complete description of a variable in its name, use a short and
suggestive name (e.g., `zeros`), and if necessary, add a comment at its
declaration explaining the purpose of the variable.
-->

使用如此长名称的代码既冗长又难以阅读。与其试图在变量名中嵌入对变量的完整描述，不如
使用简短且有提示性的名称（例如 `zeros`），并在必要时在其声明处添加注释以解释变量的
用途。

```{code-cell} ocaml
let zeros lst =
  let is0 = function 0 -> 1 | _ -> 0 in
  List.fold_left (fun zs x -> zs + is0 x) 0 lst
```

<!--
A similarly bad practice is to encode the type of the variable in its name,
e.g., naming a variable `i_count` to show that it's an integer. The type system
is going to guarantee that for you, and your editor can provide a hover-over to
show the type. If you really want to emphasize the type in the code, add a type
annotation at the point where the variable comes into scope.
-->

类似的不良做法是在变量名中编码变量的类型，例如将变量命名为 `i_count` 以表明它是
一个整数。类型系统会为你保证这一点，而且你的编辑器可以通过悬停提示来显示类型。如果
你确实想在代码中强调类型，可以在变量进入作用域的位置添加类型标注。
