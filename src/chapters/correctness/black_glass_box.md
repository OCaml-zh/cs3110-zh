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
# Black-box and Glass-box Testing
-->

# 黑盒测试与白盒测试

{{ video_embed | replace("%%VID%%", "W8FEhZIpYCg")}}

<!--
We would like to know that a program works on all possible inputs. The problem
with testing is that it is usually infeasible to try all the possible inputs.
For example, suppose that we are implementing a module that provides an abstract
data type for rational numbers. One of its operations might be an addition
function `plus`, e.g.:
-->

我们希望知道一个程序在所有可能的输入上都能正常工作。测试的问题在于，尝试所有可能的
输入通常是不可行的。例如，假设我们正在实现一个为有理数提供抽象数据类型的模块。它的
操作之一可能是加法函数 `plus`，例如：

```{code-cell} ocaml
:tags: ["hide-output"]
module type RATIONAL = sig
  (** A [t] is a rational. *)
  type t

  (** [create p q] is the rational number [p/q].
      Raises: [Invalid_argument "0"] if [q] is 0. *)
  val create : int -> int -> t

  (** [plus r1 r2] is [r1 + r2]. *)
  val plus : t -> t -> t
end

module Rational : RATIONAL = struct
  (** AF: [(p, q)] represents the rational number [p/q].
      RI: [q] is not 0. *)
  type t = int * int

  let create p q =
    if q = 0 then invalid_arg "0" else (p, q)

  let plus (p1, q1) (p2, q2) =
    (p1 * q2 + p2 * q1, q1 * q2)
end
```

<!--
What would it take to exhaustively test just this one function? We'd want to try
all possible rationals as both the `r1` and `r2` arguments. A rational is formed
from two ints, and there are $2^{63}$ ints on a modern OCaml implementation.
Therefore there are approximately $(2^{63})^4 = 2^{252}$ possible inputs to the
`plus` function. Even if we test one addition every nanosecond, it will take
about $10^{59}$ years to finish testing this one function.
-->

要详尽测试仅这一个函数需要什么呢？我们需要将所有可能的有理数分别作为 `r1` 和 `r2`
参数进行尝试。一个有理数由两个整数组成，而在现代 OCaml 实现上有 $2^{63}$ 个整数。
因此，`plus` 函数大约有 $(2^{63})^4 = 2^{252}$ 个可能的输入。即使我们每纳秒测试一次
加法，完成对这一个函数的测试也需要大约 $10^{59}$ 年。

<!--
Clearly we can't test software exhaustively. But that doesn't mean we should
give up on testing. It just means that we need to think carefully about what our
test cases should be so that they are as effective as possible at convincing us
that the code works.
-->

显然，我们无法对软件进行穷尽测试。但这并不意味着我们应该放弃测试。这只是意味着我们
需要仔细思考测试用例应该是什么，以便它们尽可能有效地使我们确信代码能够正常工作。

<!--
Consider our `create` function, above. It takes in two integers `p` and `q` as
arguments. How should we go about selecting a relatively small number of test
cases that will convince us that the function works correctly on all possible
inputs? We can visualize the space of all possible inputs as a large square:
-->

考虑上面我们的 `create` 函数。它接受两个整数 `p` 和 `q` 作为参数。我们应该如何选择
相对少量的测试用例，使我们确信该函数在所有可能的输入上都能正确工作呢？我们可以将
所有可能输入的空间可视化为一个大正方形：

![](create_inputs.png)

<!--
There are about $2^{126}$ points in this square, so we can't afford to test them
all. And testing them all is going to mostly be a waste of time&mdash;most of
the possible inputs provide nothing new. We need a way to find a set of points
in this space to test that are interesting and will give a good sense of the
behavior of the program across the whole space.
-->

这个正方形中大约有 $2^{126}$ 个点，所以我们无法承担全部测试的代价。而且全部测试在
很大程度上也是浪费时间——大多数可能的输入并没有提供任何新信息。我们需要一种方法，在
这个空间中找到一组值得测试且有趣的点，以便很好地了解程序在整个空间中的行为。

<!--
Input spaces generally comprise a number of subsets in which the behavior of the
code is similar in some essential fashion across the entire subset. We don't get
any additional information by testing more than one input from each such subset.
-->

输入空间通常由若干子集组成，在每个子集中，代码的行为在某种本质方式上是相似的。从
每个这样的子集中测试超过一个输入，我们不会获得任何额外的信息。

<!--
If we test all the interesting regions of the input space, we have achieved good
*coverage*. We want tests that in some useful sense cover the space of possible
program inputs.
-->

如果我们测试了输入空间中所有值得关注的区域，我们就实现了良好的【覆盖率|Coverage】。
我们希望测试能在某种有用的意义上覆盖可能的程序输入空间。

<!--
Two good ways of achieving coverage are *black-box testing* and *glass-box
testing*. We discuss those, next.
-->

实现覆盖率的两种好方法是【黑盒测试|Black-Box Testing】和【白盒测试|Glass-Box Testing】。
我们接下来讨论它们。

{{ video_embed | replace("%%VID%%", "PmfQ9xS2YhQ")}}

<!--
## Black-box Testing
-->

## 黑盒测试

{{ video_embed | replace("%%VID%%", "2GjVqe9IKEk")}}

<!--
In selecting our test cases for good coverage, we might want to consider both
the specification and the implementation of the program or module being tested.
It turns out that we can often do a pretty good job of picking test cases by
just looking at the specification and ignoring the implementation. This is known
as **black-box testing**. The idea is that we think of the code as a black box
about which all we can see is its surface: its specification. We pick test cases
by looking at how the specification implicitly introduces boundaries that divide
the space of possible inputs into different regions.
-->

在选择测试用例以获得良好覆盖率时，我们可能希望同时考虑被测程序或模块的规约和实现。
事实证明，我们通常只需查看规约而忽略实现，就能很好地选择测试用例。这被称为
【黑盒测试|Black-Box Testing】。其思想是，我们将代码看作一个黑盒，我们所能看到的
只是它的表面：它的规约。我们通过观察规约如何隐式地引入将可能输入空间划分为不同
区域的边界来选择测试用例。

<!--
When writing black-box test cases, we ask ourselves what set of test cases that
will produce distinctive behavior as predicted by the specification. It is
important to try out both *typical inputs* and inputs that are *boundary cases*
aka *corner cases* or *edge cases*. A common error is to only test typical
inputs, with the result that the program usually works but fails in less
frequent situations. It's also important to identify ways in which the
specification creates classes of inputs that should elicit similar behavior from
the function, and to test on those *paths through the specification*. Here are
some examples.
-->

在编写黑盒测试用例时，我们问自己哪些测试用例会产生规约所预测的独特行为。尝试
【典型输入|Typical Inputs】和作为【边界情况|Boundary Cases】（又称
【极端情况|Corner Cases】或【边缘情况|Edge Cases】）的输入都很重要。一个常见的错误
是只测试典型输入，结果导致程序通常能够工作，但在不太常见的情况中失败。同样重要的
是，识别规约如何创建应该引起函数类似行为的输入类别，并在这些
【规约路径|Paths Through the Specification】上进行测试。下面是一些示例。

<!--
**Example 1.**
-->

**示例 1**

<!--
Here are some ideas for how to test the `create` function:
-->

以下是测试 `create` 函数的一些想法：

<!--
- Looking at the square above, we see that it has boundaries at `min_int` and
  `max_int`. We want to try to construct rationals at the corners and along the
  sides of the square, e.g., `create min_int min_int`, `create max_int 2`, etc.
-->

- 观察上面的正方形，我们看到它在 `min_int` 和 `max_int` 处有边界。我们希望尝试在
  正方形的角落和边缘构造有理数，例如 `create min_int min_int`、`create max_int 2` 等。

<!--
- The line `p=0` is important because `p/q` is zero all along it. We should try
  `(0, q)` for various values of `q`.
-->

- 直线 `p=0` 很重要，因为沿此直线的 `p/q` 均为零。我们应该对不同的 `q` 值尝试 `(0, q)`。

<!--
- We should try some typical `(p, q)` pairs in all four quadrants of the space.
-->

- 我们应该在空间的所有四个象限中尝试一些典型的 `(p, q)` 偶对。

<!--
- We should try both `(p, q)` pairs in which `q` divides evenly into `p`, and
  pairs in which `q` does not divide into `p`.
-->

- 我们应该同时尝试 `q` 能整除 `p` 的 `(p, q)` 偶对，以及 `q` 不能整除 `p` 的偶对。

<!--
- Pairs of the form `(1, q)`, `(-1, q)`, `(p, 1)`, `(p, -1)` for various `p` and
  `q` also may be interesting given the properties of rational numbers.
-->

- 鉴于有理数的性质，对于各种 `p` 和 `q`，形式为 `(1, q)`、`(-1, q)`、`(p, 1)`、
  `(p, -1)` 的偶对可能也很值得测试。

<!--
The specification also says that the code will check that `q` is not zero. We
should construct some test cases to ensure this checking is done as advertised.
Trying `(1, 0)`, `(max_int, 0)`, `(min_int, 0)`, `(-1, 0)`, `(0, 0)` to see that
they all raise the specified exception would probably be an adequate set of
black-box tests.
-->

规约还说明代码将检查 `q` 不为零。我们应该构造一些测试用例来确保这种检查确实如所
宣称的那样执行。尝试 `(1, 0)`、`(max_int, 0)`、`(min_int, 0)`、`(-1, 0)`、`(0, 0)`
以查看它们是否都引发了指定的异常，这可能是一组足够的黑盒测试。

<!--
**Example 2.**
-->

**示例 2**

<!--
Consider a function `list_max`:
-->

考虑函数 `list_max`：

```ocaml
(** Return the maximum element in the list. *)
val list_max: int list -> int
```

<!--
What is a good set of black-box test cases? Here the input space is the set of
all possible lists of ints. We need to try some typical inputs and also consider
boundary cases. Based on this spec, boundary cases include the following:
-->

什么是一组好的黑盒测试用例呢？这里的输入空间是所有可能的整数列表的集合。我们需要
尝试一些典型输入，同时也要考虑边界情况。根据这份规约，边界情况包括以下几种：

<!--
- A list containing one element. In fact, an empty list is probably the first
  boundary case we think of. Looking at the spec above, we realize that it
  doesn't specify what happens in the case of an empty list. Thus, thinking
  about boundary cases is also useful in identifying errors in the
  specification.
-->

- 包含一个元素的列表。事实上，空列表可能是我们首先想到的边界情况。查看上面的规约，
  我们意识到它没有指定空列表情况下会发生什么。因此，思考边界情况对于发现规约中的
  错误也非常有用。

<!--
- A list containing two elements.
-->

- 包含两个元素的列表。

<!--
- A list in which the maximum is the first element. Or the last element. Or
  somewhere in the middle of the list.
-->

- 最大值是第一个元素的列表，或者是最后一个元素，或者在列表中间的某个位置。

<!--
- A list in which every element is equal.
-->

- 每个元素都相等的列表。

<!--
- A list in which the elements are arranged in ascending sorted order, and one
  in which they are arranged in descending sorted order.
-->

- 元素按升序排列的列表，以及元素按降序排列的列表。

<!--
- A list in which the maximum element is `max_int`, and a list in which the
  maximum element is `min_int`.
-->

- 最大元素为 `max_int` 的列表，以及最大元素为 `min_int` 的列表。

<!--
**Example 3.**
-->

**示例 3**

<!--
Consider the function `sqrt`:
-->

考虑函数 `sqrt`：

```ocaml
(** [sqrt x n] is the square root of [x] computed to an accuracy of [n]
    significant digits.
    Requires: [x >= 0] and [n >= 1]. *)
val sqrt : float -> int -> float
```

<!--
The precondition identifies two possibilities for `x` (either it is 0 or
greater) and two possibilities for `n` (either it is 1 or greater). That leads
to four "paths through the specification", i.e., representative and boundary
cases for satisfying the precondition, which we should test:
-->

前置条件确定了 `x` 的两种可能性（等于 0 或大于 0）和 `n` 的两种可能性（等于 1 或
大于 1）。这导致了四条「规约路径」，即满足前置条件的代表性和边界情况，我们应该对
它们进行测试：

<!--
- `x` is 0 and `n` is 1
-->

- `x` 为 0 且 `n` 为 1

<!--
- `x` is greater than 0 and `n` is 1
-->

- `x` 大于 0 且 `n` 为 1

<!--
- `x` is 0 and `n` is greater than 1
-->

- `x` 为 0 且 `n` 大于 1

<!--
- `x` is greater than 0 and `n` is greater than 1.
-->

- `x` 大于 0 且 `n` 大于 1。

<!--
## Black-box Testing of Data Abstractions
-->

## 数据抽象的黑盒测试

<!--
So far we've been thinking about testing just one function at a time. But data
abstractions usually have many operations, and we need to test how those
operations interact with one another. It's useful to distinguish *consumer* and
*producers* of the data abstraction:
-->

到目前为止，我们一直只考虑一次测试一个函数。但数据抽象通常有许多操作，我们需要
测试这些操作如何相互交互。区分数据抽象的【消费者|Consumer】和【生产者|Producer】
是很有用的：

<!--
- A consumer is an operation that takes a value of the data abstraction as
  input.
-->

- 消费者是以数据抽象的值作为输入的操作。

<!--
- A producer is an operation that returns a value of the data abstraction
  as output.
-->

- 生产者是以数据抽象的值作为输出的操作。

<!--
For example, consider this set abstraction:
-->

例如，考虑这个集合抽象：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Set = sig

  (** ['a t] is the type of a set whose elements have type ['a]. *)
  type 'a t

  (** [empty] is the empty set. *)
  val empty : 'a t

  (** [size s] is the number of elements in [s]. *
      [size empty] is [0]. *)
  val size : 'a t -> int

  (** [add x s] is a set containing all the elements of
      [s] as well as element [x]. *)
  val add : 'a -> 'a t -> 'a t

  (** [mem x s] is [true] iff [x] is an element of [s]. *)
  val mem : 'a -> 'a t -> bool

end
```

<!--
The `empty` and `add` functions are producers; and the `size`, `add` and `mem`
functions are consumers.
-->

`empty` 和 `add` 函数是生产者；`size`、`add` 和 `mem` 函数是消费者。

<!--
When black-box testing a data abstraction, we should test how each consumer of
the data abstraction handles every path through each producer of it. In the
`Set` example, that means testing the following:
-->

对数据抽象进行黑盒测试时，我们应该测试数据抽象的每个消费者如何处理每个生产者的
每一条路径。在 `Set` 示例中，这意味着测试以下内容：

<!--
* how `size` handles the `empty` set;
-->

* `size` 如何处理 `empty` 集合；

<!--
* how `size` handles a set produced by `add`, both when `add` leaves the set
  unchanged as well as when it increases the set;
-->

* `size` 如何处理由 `add` 生成的集合，既包括 `add` 保持集合不变的情况，也包括它增大
  集合的情况；

<!--
* how `add` handles sets produced by `empty` as well as `add` itself;
-->

* `add` 如何处理由 `empty` 以及 `add` 自身生成的集合；

<!--
* how `mem` handles sets produced by `empty` as well as `add`, including paths
  where `mem` is invoked on elements that have been added as well as elements
  that have not.
-->

* `mem` 如何处理由 `empty` 以及 `add` 生成的集合，包括对已添加元素和未添加元素调用
  `mem` 的路径。

<!--
## Glass-box Testing
-->

## 白盒测试

{{ video_embed | replace("%%VID%%", "128hYUobA_g")}}

<!--
Black-box testing is a good place to start when writing test cases, but
ultimately it is not enough. In particular, it's not possible to determine how
much coverage of the implementation a black-box test suite actually
achieves&mdash;we actually need to know the implementation source code. Testing
based on that code is known as *glass box* or *white box* testing. Glass-box
testing can improve on black-box by testing *execution paths* through the
implementation code: the series of expressions that is conditionally evaluated
based on if-expressions, match-expressions, and function applications. Test
cases that collectively exercise all paths are said to be *path-complete*. At a
minimum, path-completeness requires that for every line of code, and even for
every expression in the program, there should be a test case that causes it to
be executed. Any unexecuted code could contain a bug if it has never been
tested.
-->

编写测试用例时，黑盒测试是一个很好的起点，但归根结底它是不够的。特别是，我们无法
确定黑盒测试套件实际实现了多少实现覆盖率——我们实际上需要知道实现源代码。基于该代码
进行的测试被称为【白盒测试|Glass Box】（或【白盒|White Box】测试）。白盒测试可以
通过测试实现代码中的【执行路径|Execution Paths】来改进黑盒测试：即根据 `if` 表达式、
`match` 表达式和函数应用而有条件地求值的一系列表达式。共同覆盖所有路径的测试用例被
称为【路径完备的|Path-Complete】。路径完备性至少要求对于程序的每一行代码，甚至每一
个表达式，都应该有一个导致其被执行的测试用例。任何从未被执行过的代码，如果从未测试，
都可能包含 bug。

<!--
For true path completeness we must consider all possible execution paths from
start to finish of each function, and try to exercise every distinct path. In
general this is infeasible, because there are too many paths. A good approach is
to think of the set of paths as the space that we are trying to explore, and to
identify boundary cases within this space that are worth testing.
-->

为了实现真正的路径完备性，我们必须考虑每个函数从头到尾的所有可能执行路径，并尝试
覆盖每条不同的路径。通常这是不可行的，因为路径太多了。一个好方法是将路径集合看作
我们试图探索的空间，并识别该空间中值得测试的边界情况。

<!--
For example, consider the following implementation of a function that finds the
maximum of its three arguments:
-->

例如，考虑以下查找三个参数中最大值的函数实现：

```{code-cell} ocaml
let max3 x y z =
  if x > y then
    if x > z then x else z
  else
    if y > z then y else z
```

<!--
Black-box testing might lead us to invent many tests, but looking at the
implementation reveals that there are only four paths through the code&mdash;the
paths that return `x`, `z`, `y`, or `z` (again). We could test each of those
paths with representative inputs such as: `max3 3 2 1`, `max3 3 2 4`,
`max3 1 2 1`, `max3 1 2 3`.
-->

黑盒测试可能会让我们发明许多测试，但查看实现就会发现代码中只有四条路径——即返回
`x`、`z`、`y` 或（再次返回）`z` 的路径。我们可以用如下代表性输入来测试这些路径：
`max3 3 2 1`、`max3 3 2 4`、`max3 1 2 1`、`max3 1 2 3`。

<!--
When doing glass box testing, we should include test cases for each branch of
each (nested) if expression, and each branch of each (nested) pattern match. If
there are recursive functions, we should include test cases for the base cases
as well as each recursive call. Also, we should include test cases to trigger
each place where an exception might be raised.
-->

在进行白盒测试时，我们应该为每个（嵌套的）`if` 表达式的每个分支以及每个（嵌套的）
模式匹配的每个分支编写测试用例。如果有递归函数，我们应该为基本情况以及每个递归调用
编写测试用例。此外，我们还应该编写测试用例来触发每个可能引发异常的地方。

<!--
Of course, path complete testing does not guarantee an absence of errors. We
still need to test against the specification, i.e., do black-box testing. For
example, here is a broken implementation of `max3`:
-->

当然，路径完备测试并不能保证没有错误。我们仍然需要根据规约进行测试，即进行黑盒
测试。例如，下面是 `max3` 的一个残破实现：

```ocaml
let max3 x y z = x
```

<!--
The test `max3 2 1 1` is path complete, but doesn't reveal the error.
-->

测试 `max3 2 1 1` 是路径完备的，但它并没有暴露出这个错误。

<!--
## Glass-box Testing of Data Abstractions
-->

## 数据抽象的白盒测试

<!--
Look at the abstraction function and representation invariant for hints about
what boundaries may exist in the space of values manipulated by a data
abstraction. The rep invariant is a particularly effective tool for constructing
useful test cases. Looking at the rep invariant of the `Rational` data
abstraction above, we see that it requires that `q` is non-zero. Therefore, we
should construct test cases to see whether it's possible to cause that invariant
to be violated.
-->

查看抽象函数和表示不变式，以获取关于数据抽象所操作的值空间中可能存在哪些边界的
线索。表示不变式是构造有用测试用例的一个特别有效的工具。查看上面 `Rational` 数据
抽象的表示不变式，我们看到它要求 `q` 非零。因此，我们应该构造测试用例，以查看是否
有可能导致该不变式被违反。

<!--
## Black-box vs. Glass-box
-->

## 黑盒与白盒对比

<!--
Black-box testing has some important advantages:
-->

黑盒测试具有一些重要的优点：

<!--
-   It doesn't require that we see the code we are testing. Sometimes
    code will not be available in source code form, yet we can still
    construct useful test cases without it. The person writing the test
    cases does not need to understand the implementation.
-->

- 它不需要我们看到正在测试的代码。有时代码不会以源代码形式提供，但没有它我们仍然
  可以构造出有用的测试用例。编写测试用例的人不需要理解实现。

<!--
-   The test cases do not depend on the implementation. They can be
    written in parallel with or before the implementation. Further, good
    black-box test cases do not need to be changed, even if the
    implementation is completely rewritten.
-->

- 测试用例不依赖于实现。它们可以与实现并行编写，甚至在实现之前编写。此外，即使
  实现被完全重写，好的黑盒测试用例也不需要更改。

<!--
-   Constructing black-box test cases causes the programmer to think
    carefully about the specification and its implications. Many
    specification errors are caught this way.
-->

- 构造黑盒测试用例会促使程序员仔细思考规约及其含义。许多规约错误都是通过这种方式
  被捕获的。

<!--
The disadvantage of black box testing is that its coverage may not be as
high as we'd like, because it has to work without the implementation.
-->

黑盒测试的缺点是它的覆盖率可能不如我们期望的那么高，因为它必须在没有实现的情况下
工作。

<!--
## Bisect
-->

## Bisect

{{ video_embed | replace("%%VID%%", "efAvB6KuHLY")}}

<!--
Glass-box testing can be aided by *code-coverage tools* that assess how much of
the code has been exercised by a test suite. The [bisect_ppx][] tool for OCaml
can tell you which expressions in your program have been tested, and which have
not. Here's how it works:
-->

白盒测试可以借助【代码覆盖率工具|Code-Coverage Tools】来辅助，这些工具评估测试套件
执行了多少代码。OCaml 的 [bisect_ppx][] 工具可以告诉你程序中的哪些表达式已经被测试，
哪些还没有。它的工作原理如下：

[bisect_ppx]: https://github.com/aantron/bisect_ppx

<!--
- You compile your code using Bisect\_ppx (henceforth, just Bisect for short) as
  part of the compilation process. It *instruments* your code, mainly by
  inserting additional expressions to be evaluated.
-->

- 你在编译过程中使用 Bisect\_ppx（此后简称为 Bisect）来编译代码。它会对你的代码
  进行【插桩|Instrument】，主要是通过插入额外的待求值表达式。

<!--
- You run your code. The instrumentation that Bisect inserted causes your
  program to do something in addition to whatever functionality you programmed
  yourself: the program will now record which expressions from the source code
  actually get executed at run time, and which do not. Also, the program will
  now produce an output file that contains that information.
-->

- 你运行你的代码。Bisect 插入的插桩会导致你的程序除了执行你自己编写的功能之外，
  还做一些额外的事情：程序现在会记录源代码中的哪些表达式在运行时实际得到了执行，
  哪些没有。此外，程序还会生成一个包含该信息的输出文件。

<!--
- You run a tool called `bisect-ppx-report` on that output file. It produces
  HTML showing you which parts of your code got executed, and which did not.
-->

- 你在该输出文件上运行一个名为 `bisect-ppx-report` 的工具。它会生成 HTML，向你
  展示代码的哪些部分得到了执行，哪些没有。

<!--
How does that help with computing coverage of a test suite? If you run your
OUnit test suite, the test cases in it will cause the code in whatever functions
they test to be executed. If you don't have enough test cases, some code in your
functions will never be executed. The report produced by Bisect will show you
exactly what code that is. You can then design new glass-box test cases to cause
that code to execute, add them to your OUnit suite, and create a new Bisect
report to confirm that the code really did get executed.
-->

这对计算测试套件的覆盖率有什么帮助呢？如果你运行你的 OUnit 测试套件，其中的测试
用例会导致它们所测试的函数中的代码被执行。如果你没有足够的测试用例，函数中的某些
代码将永远不会被执行。Bisect 生成的报告会准确地告诉你那是哪些代码。然后你可以设计
新的白盒测试用例来让那些代码执行，将它们添加到你的 OUnit 套件中，并创建一个新的
Bisect 报告来确认代码确实被执行了。

<!--
**Bisect Tutorial.**
-->

**Bisect 教程**

<!--
1. Download the file {{ code_link | replace("%%NAME%%", "sorts.ml") }}. You will
   find an implementation of insertion sort and merge sort.
-->

1. 下载文件 {{ code_link | replace("%%NAME%%", "sorts.ml") }}。你会找到插入排序和归并
   排序的实现。

<!--
2. Download the file {{ code_link | replace("%%NAME%%", "test_sorts.ml") }}. It
   has the skeleton for an OUnit test suite.
-->

2. 下载文件 {{ code_link | replace("%%NAME%%", "test_sorts.ml") }}。它包含一个 OUnit
   测试套件的骨架。

<!--
3. Create a `dune` file to execute `test_sorts`:
-->

3. 创建一个 `dune` 文件来执行 `test_sorts`：
   ```text
   (executable
    (name test_sorts)
    (libraries ounit2)
    (instrumentation
     (backend bisect_ppx)))
   ```

<!--
4. Run:
-->

4. 运行：
   ```console
   $ dune exec --instrument-with bisect_ppx ./test_sorts.exe
   ```
   <!--
   That will execute the test suite with Bisect coverage enabled, causing some
   files named `bisectNNNN.coverage` to be produced.
   -->

   这将启用 Bisect 覆盖率来执行测试套件，从而生成一些名为 `bisectNNNN.coverage` 的
   文件。

<!--
5. Run:
-->

5. 运行：
   ```console
   $ bisect-ppx-report html
   ```
   <!--
   to generate the Bisect report from your test suite execution.  The report
   is in a newly-created directory named `_coverage`.
   -->

   以根据你的测试套件执行情况生成 Bisect 报告。报告位于新创建的名为 `_coverage` 的
   目录中。

<!--
6. Open the file `_coverage/index.html` in a web browser. Look at the per-file
   coverage; you'll see we've managed to test a few percent of `sorts.ml` with
   our test suite so far. Click on the link in that report for `sorts.ml`.
   You'll see that we've managed to cover only one line of the source code.
   -->

6. 在浏览器中打开文件 `_coverage/index.html`。查看按文件统计的覆盖率；你会看到到目前
   为止我们的测试套件只设法测试了 `sorts.ml` 的百分之几。点击报告中 `sorts.ml` 的
   链接。你会看到我们只设法覆盖了源代码中的一行。

<!--
7. There are some additional tests in the test file. Try uncommenting those, as
   documented in the test file, and increasing your code coverage. Between each
   run, you will need to delete the `bisectNNNN.coverage` files, otherwise
   the report will contain information from those previous runs:
   -->

7. 测试文件中有一些额外的测试。尝试按照测试文件中的说明取消它们的注释，以提高代码
   覆盖率。在每次运行之间，你需要删除 `bisectNNNN.coverage` 文件，否则报告将包含
   之前运行的信息：
   ```console
   $ rm bisect*.coverage
   ```
   <!--
  By the time you're done uncommenting the provided tests, you should be at 25%
  coverage, including all of the insertion sort implementation. For fun, try
  adding more tests to get 100% coverage of merge sort.
  -->

   当你取消完所提供的测试的注释时，覆盖率应该达到 25%，包括整个插入排序实现。为了
   好玩，尝试添加更多测试以获得归并排序 100% 的覆盖率。

<!--
**Parallelism.** OUnit will by default attempt to run some of the tests in
parallel, which reduces the time it takes to run a large test suite, at the
tradeoff of making it nondeterministic in what order the tests run. It's
possible for that to affect coverage if you are testing imperative code. To make
the tests run one at a time, in order, you can pass the flag
`-runner sequential` to the executable. OUnit will see that flag and cease
parallelization:
-->

**并行性** OUnit 默认会尝试并行运行部分测试，这减少了运行大型测试套件所需的时间，
代价是测试运行的顺序变得不确定。如果你正在测试命令式代码，这可能会影响覆盖率。要让
测试按顺序一次运行一个，你可以向可执行文件传递 `-runner sequential` 标志。OUnit
会识别该标志并停止并行化：

```console
$ dune exec --instrument-with bisect_ppx ./test_sorts.exe -- -runner sequential
```
