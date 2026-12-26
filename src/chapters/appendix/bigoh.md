<!--
# Big-Oh Notation
-->

# 大 O 记法

<!--
What does it mean to be *efficient*? Cornell professors Jon Kleinberg and Eva
Tardos have a wonderful explanation in chapter 2 of their textbook, *Algorithm
Design* (2006). This appendix is a summary and reinterpretation of that
explanation from a functional programming perspective. The ultimate answer will
be that an algorithm is *efficient* if its worst-case running time on input size
$n$ is $O(n^d)$ for some constant $d$. But it will take us several steps to
build up to that definition.
-->

什么叫做**高效**？康奈尔大学的 Jon Kleinberg 教授和 Eva Tardos 教授在他们的
教材《算法设计》（*Algorithm Design*，2006）第 2 章中给出了精彩的解释。本附录
从函数式编程的视角对该解释进行了总结和重新诠释。最终答案是：如果一个算法在
规模为 $n$ 的输入上的最坏情况运行时间为 $O(n^d)$（其中 $d$ 为某个常数），那么
这个算法就是【高效|Efficient】的。不过，我们需要分几步来逐步构建这个定义。

<!--
## Algorithms and Efficiency, Attempt 1
-->

## 算法与效率，尝试 1

<!--
A naive attempt at defining efficiency might proceed as follows:
-->

对效率的一种朴素定义尝试可能如下：

<!--
**Attempt 1:** An algorithm is efficient if, when implemented, it runs in a
small amount of time on particular input instances.
-->

**尝试 1：** 如果一个算法在实现后，在特定输入实例上只花费很短的时间运行，那么
它就是高效的。

<!--
But there are many problems with that definition, such as:
-->

但这个定义有很多问题，例如：

<!--
- Inefficient algorithms can run quickly on small test cases.
-->

- 低效的算法在小型测试用例上也可能运行得很快。

<!--
- Fast processors and optimizing compilers can make inefficient algorithms run
  quickly.
-->

- 快速的处理器和优化编译器可以让低效的算法运行得很快。

<!--
- Efficient algorithms can run slowly when coded sloppily.
-->

- 高效的算法如果编码草率，也可能运行得很慢。

<!--
- Some input instances are harder than others.
-->

- 某些输入实例比其他输入实例更难处理。

<!--
- Efficiency on small inputs doesn't imply efficiency on large inputs.
-->

- 在小输入上高效并不意味着在大输入上高效。

<!--
- Some clients can afford to be more patient than others; quick for me might be
  slow for you.
-->

- 有些客户端比其他客户端更有耐心；对我来说很快，对你来说可能很慢。

<!--
**Lesson 1:** One lesson learned from that attempt is: time measured by a clock
is not the right metric for algorithm efficiency. We need a metric that is
reasonably independent of the hardware, compiler, other software that is
running, etc. Perhaps a good metric would be to give up on time and instead
count the number of *steps* taken during evaluation.
-->

**教训 1：** 从这次尝试中学到的一个教训是：用时钟测量的时间并不是衡量算法效率
的正确指标。我们需要一个在合理程度上独立于硬件、编译器以及正在运行的其他软件
等的指标。也许一个好指标是放弃时间，转而计算求值过程中执行的【步骤|Step】数量。

<!--
But, now we have a new problem: how should we define a "step"? It needs to be
something machine independent. It ought to somehow represent a primitive unit of
computation. There's a lot of flexibility. Here are some common choices:
-->

但是，现在我们又遇到了一个新问题：该如何定义「步骤」？它必须是与机器无关的
东西，应当在某种程度上代表计算的一个基本单位。这有很大的灵活性。以下是一些
常见的选择：

<!--
- In pseudocode, we might think of a step as being a single line.
-->

- 在伪代码中，我们可以把一行代码看作一个步骤。

<!--
- In imperative languages, we might count assignments, array indexes, pointer
  dereferences, and arithmetic operations as steps.
-->

- 在命令式语言中，我们可以把赋值、数组索引、指针解引用和算术运算算作步骤。

<!--
- In OCaml, we could count function or operator application, let bindings, and
  choosing a branch of an `if` or `match` as steps.
-->

- 在 OCaml 中，我们可以把函数或运算符应用、let 绑定以及选择 `if` 或 `match` 的
  分支算作步骤。

<!--
In reality, all of those "steps" could really take a different amount of time.
But in practice, that doesn't really matter much.
-->

实际上，所有这些「步骤」耗费的时间可能各不相同。但在实践中，这并没有太大关系。

<!--
**Lesson 2:** Another lesson we learned from attempt 1 was: running time on a
particular input instance is not the right metric. We need a metric that can
predict running time on any input instance. So instead of using the particular
input (e.g., a number, or a matrix, or a text document), it might be better to
use the *size* of the input (e.g., the number of bits it takes to represent the
number, or the number of rows and columns in the matrix, or the number of bytes
in the document) as the metric.
-->

**教训 2：** 从尝试 1 中学到的另一个教训是：特定输入实例上的运行时间不是正确
的指标。我们需要一个能够预测任意输入实例运行时间的指标。因此，与其使用特定
输入（例如一个数字、一个矩阵或一份文本文档），不如使用输入的【规模|Size】（例如
表示该数字所需的位数、矩阵的行数和列数，或文档的字节数）作为指标。

<!--
But again we have a new problem: how to define "size"? As in the examples we
just gave, size should be some measure of how big an input is compared to other
inputs. Perhaps the most common representation of size in the context of data
structures is just the number of elements maintained by the data structure: the
number of nodes in a list, or the number of nodes and edges in a graph, etc.
-->

但我们又遇到了一个新问题：如何定义「规模」？就像我们刚才举的例子一样，规模
应该是衡量一个输入相对于其他输入有多大的某种度量。在数据结构的语境下，规模
最常见的表示方式可能就是数据结构所维护的元素数量：列表中的节点数，或图中的
节点数和边数，等等。

<!--
Could an algorithm run in a different amount of time on two inputs of the same
"size"? Sure. For example, multiplying a matrix by all zeros might be faster
than multiplying by arbitrary numbers. But in practice, size matters more than
exact inputs.
-->

同一个算法在两个「规模」相同的输入上运行时间可能不同吗？当然。例如，将一个
矩阵与全零矩阵相乘可能比与任意数字相乘更快。但在实践中，规模比确切的输入
更重要。

<!--
**Lesson 3:** A third lesson we learned from attempt 1 was that "small amount of
time" is too relative a term. We want a metric that is reasonably objective,
rather than relying on subjective notions of what constitutes "small".
-->

**教训 3：** 从尝试 1 中学到的第三个教训是，「很短的时间」是一个太相对的词。
我们想要一个相对客观的指标，而非依赖关于什么是「短」的主观概念。

<!--
One sort-of-okay idea would be that an efficient algorithm needs to beat
*brute-force search*. That means enumerating all answers one-by-one, checking
each to see whether it's right. For example, a brute-force sorting algorithm
would enumerate every possible permutation of a list, checking to see whether
it's a sorted version of the input list. That's a terrible sorting algorithm!
Certainly quicksort beats it.
-->

一个勉强还行的想法是，高效的算法需要击败【暴力搜索|Brute-Force Search】。
这意味着逐一枚举所有答案，检查每一个是否正确。例如，暴力排序算法会枚举列表
的每一种可能排列，检查它是否是输入列表的已排序版本。那是一个糟糕的排序算法！
快速排序当然能击败它。

<!--
Brute-force search is the simple, dumb solution to nearly any algorithmic
problem. But it requires enumeration of a huge space. In fact, an
exponentially-sized space. So a better idea would be doing less than exponential
work. What's less than exponential (e.g., $2^n$)? One possibility is polynomial
(e.g., $n^2$).
-->

暴力搜索几乎是任何算法问题的简单、笨拙的解法。但它需要枚举一个巨大的空间。
事实上，是一个指数级规模的空间。因此，一个更好的想法是做少于指数级的工作。
什么比指数级（例如 $2^n$）更小？一种可能是多项式级（例如 $n^2$）。

<!--
An immediate objection might be that polynomials come in all sizes. For example,
$n^{100}$ is way bigger than $n^2$. And some non-polynomials, such as
$n^{1 +.02 (\log n)}$, might do an adequate job of beating exponentials.
But in practice, polynomials do seem to work fine.
-->

一个立即可见的反对意见可能是，多项式的大小各不相同。例如，$n^{100}$ 远大于
$n^2$。而且某些非多项式，例如 $n^{1 +.02 (\log n)}$，在击败指数级方面可能也
做得不错。但在实践中，多项式似乎确实很好用。

<!--
## Algorithms and Efficiency, Attempt 2
-->

## 算法与效率，尝试 2

<!--
Combining lessons 1 through 3 from Attempt 1, we have a second attempt at
defining efficiency:
-->

结合尝试 1 中的教训 1 到教训 3，我们有了定义效率的第二次尝试：

<!--
**Attempt 2:** An algorithm is efficient if its maximum number of execution
steps is polynomial in the size of its input.
-->

**尝试 2：** 如果一个算法的最大执行步数是其输入规模的多项式，那么它就是高效
的。

<!--
Note how all three ideas come together there: steps, size, polynomial.
-->

注意这三个概念是如何结合在一起的：步骤、规模、多项式。

<!--
But if we try to put that definition to use, it still isn't perfect. Coming up
with an exact formula for the maximum number of execution steps can be insanely
tedious. For example, in one other algorithm textbook, the authors develop this
following polynomial for the number of execution steps taken by a pseudocode
implementation of insertion sort:
-->

但如果我们尝试将这个定义付诸使用，它仍然不够完美。为最大执行步数找出一个
精确的公式可能会极其繁琐。例如，在另一本算法教材中，作者为插入排序的伪代码
实现所需的执行步数推导出了以下多项式：

$$
c_1 n + c_2 (n - 1) + c_4 (n - 1) + c_5 \sum_{j=2}^{n} t_j + c_6 \sum_{j=2}^{n} (t_j - 1) + c_7 \sum_{j=2}^{n} (t_j - 1) + c_8 (n - 1)
$$

<!--
No need for us to explain what all the variables mean. It's too complicated. Our
hearts go out to the poor grad student who had to work out that one!
-->

我们不需要解释所有变量的含义。这太复杂了。我们真同情那个不得不算出这个公式
的可怜研究生！

```{note}
<!--
That formula for running time of insertion sort is from *Introduction to
Algorithms*, 3rd edition, 2009, by Cormen, Leiserson, Rivest, and Stein. We
aren't making fun of them. They would also tell you that such formulas are too
complicated.
-->

这个插入排序运行时间的公式来自 Cormen、Leiserson、Rivest 和 Stein 所著的
《算法导论》（*Introduction to Algorithms*，第 3 版，2009）。我们并不是在
嘲笑他们。他们自己也会告诉你这样的公式太复杂了。
```

<!--
Precise execution bounds like that are exhausting to find and somewhat
meaningless. If it takes 25 steps in Java pseudocode, but compiled down to
RISC-V would take 250 steps, is the precision useful?
-->

像那样精确的执行上界找起来精疲力竭，而且有点毫无意义。如果它在 Java 伪代码
中需要 25 步，但编译到 RISC-V 后需要 250 步，这种精确度有用吗？

<!--
In some cases, yes. If you're building code that flies an airplane or controls a
nuclear reactor, you might actually care about precise, real-time guarantees.
-->

在某些情况下，有用。如果你在编写驾驶飞机或控制核反应堆的代码，你可能真的会
关心精确的实时保证。

<!--
But otherwise, it would be better for us to identify broad classes of algorithms
with similar performance. Instead of saying that an algorithm runs in
-->

但除此之外，识别具有相似性能的大类算法对我们来说会更好。与其说一个算法的运行
时间是

$$1.62 n^2 + 3.5 n + 8$$

<!--
steps, how about just saying it runs in $n^2$ steps? That is, we could ignore
the *low-order terms* and the *constant factor* of the highest-order term.
-->

步，不如干脆说它运行 $n^2$ 步？也就是说，我们可以忽略【低阶项|Low-Order Term】
和最高阶项的【常数因子|Constant Factor】。

<!--
We ignore low-order terms because we want to THINK BIG. Algorithm efficiency is
all about explaining the performance of algorithms when inputs get really big.
We don't care so much about small inputs. And low-order terms don't matter when
we think big. The following table shows the number of steps as a function of
input size N, assuming each step takes 1 microsecond. "Very long" means more
than the estimated number of atoms in the universe.
-->

我们忽略低阶项，是因为我们想要「着眼大处」。算法效率的核心在于解释当输入
变得非常大时算法的性能。我们不太关心小输入。而当我们着眼大处时，低阶项根本
不重要。下表假设每一步耗时 1 微秒，展示了步数作为输入规模 N 的函数。「非常长」
意味着超过了估计的宇宙原子总数。

 |           |  $N$  |  $N^2$  |  $N^3$  |  $2^N$   |
 |:----------|:-----:|:-------:|:-------:|:--------:| 
 |N=10       |< 1 sec|< 1 sec  |< 1 sec  | < 1 sec  |
 |N=100      |< 1 sec|< 1 sec  |  1 sec  |1017 years|
 |N=1,000    |< 1 sec|  1 sec  | 18 min  | very long|
 |N=10,000   |< 1 sec|  2 min  | 12 days | very long|
 |N=100,000  |< 1 sec|  3 hours| 32 years| very long|
 |N=1,000,000|  1 sec| 12 days |104 years| very long|

<!--
As you can see, when inputs get big, there's a serious difference between each
column of the table. We might as well ignore low-order terms, because they are
completely dominated by the highest-order term when we think big.
-->

正如你所看到的，当输入变大时，表格的每一列之间都存在巨大的差异。我们不妨忽略
低阶项，因为当我们着眼大处时，它们完全被最高阶项所主导。

<!--
What about constant factors? My current laptop might be 2x faster (that is, a
constant factor of 2) than the one I bought several years ago, but that's not an
interesting property of the algorithm. Likewise, $1.62 n^2$ steps in pseduocode
might be $1620 n^2$ steps in assembly (that is, a constant factor of 1000), but
it's again not an interesting property of the algorithm. So, should we really
care if one algorithm takes 2x or 1000x longer than another, if it's just a
constant factor?
-->

常数因子呢？我现在的笔记本电脑可能比几年前买的那台快 2 倍（即常数因子为 2），
但这并不是算法本身有趣的性质。同样，伪代码中的 $1.62 n^2$ 步在汇编中可能是
$1620 n^2$ 步（即常数因子为 1000），但这同样不是算法本身有趣的性质。那么，
如果仅仅是一个常数因子，我们真的应该在意一个算法比另一个算法多花 2 倍还是
1000 倍的时间吗？

<!--
The answer is: maybe. Performance tuning in real-world code is about getting the
constants to be small. Your employer might be really happy if you make something
run twice as fast! But that's not about the **algorithm.** When we're measuring
algorithm efficiency, in practice the constant factors just don't matter much.
-->

答案是：也许吧。现实代码中的性能调优就是让常数变小。如果你让某个东西运行速度
快一倍，你的雇主可能会非常高兴！但这不是关于**算法**本身的。在衡量算法效率时，
在实践中常数因子并不怎么重要。

<!--
So all that argues for having an **imprecise abstraction** to measure running
time. Instead of $1.62 n^2 + 3.5 n + 8$, we can just write $n^2$. Imprecise
abstractions are nothing new to you. You might write $\pm 1$ to imprecisely
abstract a quantity within 1. In computer science, you already know that we use
Big-Oh notation as an imprecise abstraction: $1.62 n^2 + 3.5 n + 8$ is $O(n^2)$.
-->

所以，所有这些都说明我们需要一个**不精确的抽象**来衡量运行时间。与其写
$1.62 n^2 + 3.5 n + 8$，我们不如直接写 $n^2$。不精确的抽象对你来说并不陌生。
你可能会写 $\pm 1$ 来不精确地抽象误差在 1 以内的量。在计算机科学中，你已经
知道我们使用大 O 记法作为不精确的抽象：$1.62 n^2 + 3.5 n + 8$ 是 $O(n^2)$。

<!--
## Big-Ell Notation
-->

## 大 L 记法

<!--
Before reviewing Big-Oh notation, let's start with something simpler that you
might not have seen before: Big-Ell notation.
-->

在回顾大 O 记法之前，让我们先从一个你可能没见过但更简单的东西开始：大 L 记法。

<!--
Big-Ell is an imprecise abstraction of natural numbers <u>l</u>ess than or equal
to another number, hence the L. It's defined as follows:
-->

大 L 是小于或等于（<u>l</u>ess than or equal to）另一个数的自然数的不精确抽象，
因此叫 L。它的定义如下：

$$
L(n) = \{ m \mid 0 \leq m \leq n\}
$$

<!--
where $m$ and $n$ are natural numbers. That is, $L(n)$ represents all the
natural numbers less than or equal to $n$. For example, $L(5) = \{0, 1, 2, 3, 4,
5\}$.
-->

其中 $m$ 和 $n$ 是自然数。也就是说，$L(n)$ 表示所有小于或等于 $n$ 的自然数。
例如，$L(5) = \{0, 1, 2, 3, 4, 5\}$。

<!--
Could you do arithmetic with Big-Ell? For example, what would $1 + L(5)$ be?
It's not a well-posed question, to be honest: addition is an operation we think
of being defined on integers, not sets of integers. But a reasonable
interpretation of $1 + \{0, 1, 2, 3, 4, 5\}$ could be doing the addition for
each element in the set, yielding $\{1, 2, 3, 4, 5, 6\}$. Note that $\{1, 2, 3,
4, 5, 6\}$ is a proper subset of $\{0, 1, 2, 3, 4, 5, 6\}$, and the latter is
$L(6)$. So we could say that $1 + L(5) \subseteq L(6)$. We could even say that
$1 + L(5) \subseteq L(7)$, but it's not *tight*: the former subset relation
included the fewest possible extra elements, whereas the latter was *loose* by
needlessly including extra.
-->

你能用大 L 做算术吗？例如，$1 + L(5)$ 会是什么？老实说，这不是一个良定的问题：
我们认为加法是定义在整数上而非整数集合上的运算。但对 $1 + \{0, 1, 2, 3, 4, 5\}$
的一个合理解释是：对集合中的每个元素做加法，得到 $\{1, 2, 3, 4, 5, 6\}$。注意，
$\{1, 2, 3, 4, 5, 6\}$ 是 $\{0, 1, 2, 3, 4, 5, 6\}$ 的真子集，而后者就是
$L(6)$。所以我们可以说 $1 + L(5) \subseteq L(6)$。我们甚至可以说
$1 + L(5) \subseteq L(7)$，但它不够【紧致|Tight】：前一个子集关系包含了尽可能
少的额外元素，而后一个则因为不必要地包含了多余元素而显得【宽松|Loose】。

<!--
For more about Big Ell, see *Concrete Mathematics*, chapter 9, 1989, by Graham,
Knuth, and Patashnik.
-->

关于大 L 的更多信息，请参阅 Graham、Knuth 和 Patashnik 所著的《具体数学》
（*Concrete Mathematics*，1989）第 9 章。

<!--
## Big-Oh Notation
-->

## 大 O 记法

<!--
If you understand Big-Ell, and you understand functional programming, here's
some good news: you can easily understand Big-Oh.
-->

如果你理解了大 L，并且理解函数式编程，这里有个好消息：你可以轻松理解大 O。

<!--
Let's build up the definition of Big-Oh in a few steps. We'll start with version
1, which we'll write as $O_1$. It's based on $L$:
-->

让我们分几步构建大 O 的定义。我们从版本 1 开始，记作 $O_1$。它基于 $L$：

<!--
- $L(n)$ represents any **natural number** that is less than or equal to a
  **natural number** $n$.
-->

- $L(n)$ 表示任何小于或等于**自然数** $n$ 的**自然数**。

<!--
- $O_1(g)$ represents any **natural function** that is less than or equal
  to a **natural function** $g$.
-->

- $O_1(g)$ 表示任何小于或等于**自然函数** $g$ 的**自然函数**。

<!--
A *natural function* is just a function on natural numbers; that is, its type is
$\mathbb{N} \rightarrow \mathbb{N}$.
-->

【自然函数|Natural Function】就是自然数上的函数；也就是说，它的类型是
$\mathbb{N} \rightarrow \mathbb{N}$。

<!--
All we do with $O_1$ is upgrade from **natural numbers** to **natural
functions**. So Big-Oh version 1 is just the *higher-order* version of Big-Ell.
How about that!
-->

我们在 $O_1$ 中所做的全部事情，就是从**自然数**升级到**自然函数**。因此，
大 O 版本 1 就是大 L 的【高阶|Higher Order】版本。怎么样！

<!--
Of course, we need to work out what it means for a function to be less than
another function. Here's a reasonable formalization:
-->

当然，我们需要搞清楚一个函数小于另一个函数是什么意思。下面是一个合理的形式化：

<!--
**Big-Oh Version 1:** $O_1(g) = \{ f \mid \forall n \mathrel{.} f(n) \leq g(n)\}$
-->

**大 O 版本 1：** $O_1(g) = \{ f \mid \forall n \mathrel{.} f(n) \leq g(n)\}$

<!--
For example, consider the function that doubles its input. In math textbooks,
that function might be written as $g(n) = 2n$. In OCaml we would write
`let g n = 2 * n` or `let g = fun n -> 2 * n` or just anonymously as
`fun n -> 2 * n`. In math that same anonymous function would be written with
lambda notation as $\lambda n . 2n$. Proceeding with lambda notation, we have:
-->

例如，考虑将输入翻倍的函数。在数学教材中，这个函数可能写作 $g(n) = 2n$。在
OCaml 中，我们会写作 `let g n = 2 * n` 或 `let g = fun n -> 2 * n`，或者直接写成
匿名函数 `fun n -> 2 * n`。在数学中，同一个匿名函数会用 lambda 记法写作
$\lambda n . 2n$。继续使用 lambda 记法，我们有：

$$
O_1(\lambda n . 2n) = \{ f \mid \forall n \mathrel{.} f(n) \leq 2n \}
$$

<!--
and therefore
-->

因此

<!--
- $(\lambda n . n) \in O_1(\lambda n . 2n)$,
-->

- $(\lambda n . n) \in O_1(\lambda n . 2n)$，

<!--
- $(\lambda n . \frac{n}{2}) \in O_1(\lambda n . 2n)$, but
-->

- $(\lambda n . \frac{n}{2}) \in O_1(\lambda n . 2n)$，但

<!--
- $(\lambda n . 3n) \notin O_1(\lambda n . 2n)$.
-->

- $(\lambda n . 3n) \notin O_1(\lambda n . 2n)$。

<!--
Next, recall that in defining algorithmic efficiency, we wanted to ignore
constant factors. $O_1$ does not help us with that. We'd really like for all
these functions:
-->

接下来，回想一下在定义算法效率时，我们希望忽略常数因子。$O_1$ 在这方面帮不了
我们。我们真的希望以下所有函数：

- $(\lambda n . n)$

- $(\lambda n . 2n)$

- $(\lambda n . 3n)$

<!--
to be in $O(\lambda n . n)$.
-->

都在 $O(\lambda n . n)$ 中。

<!--
Toward that end, let's define $O_2$ to ignore constant factors:
-->

为此，让我们定义 $O_2$ 以忽略常数因子：

<!--
**Big-Oh Version 2:** $O_2(g) = \{ f \mid \exists c \gt 0 \forall n
\mathrel{.} f(n) \leq c g(n)\}$
-->

**大 O 版本 2：** $O_2(g) = \{ f \mid \exists c \gt 0 \forall n \mathrel{.} f(n) \leq c g(n)\}$

<!--
That existentially-quantified positive constant $c$ lets us "bump up" the
function $g$ to whatever constant factor we need. For example,
-->

那个存在量化的正常数 $c$ 让我们能够把函数 $g$ 「抬高」到我们需要的任何常数
倍数。例如，

$$
O_2(\lambda n . n^3) = \{ f \mid \exists c \gt 0 \forall n \mathrel{.} f(n) \leq c n^3 \}
$$

<!--
and therefore $(\lambda n . 3n^3) \in O_2(\lambda n . n^3)$, because $3 n^3 \leq
c n^3$ if we take $c = 3$, or $c = 4$, or any larger $c$.
-->

因此 $(\lambda n . 3n^3) \in O_2(\lambda n . n^3)$，因为如果我们取 $c = 3$、
$c = 4$ 或任何更大的 $c$，都有 $3 n^3 \leq c n^3$。

<!--
Finally, recall that we don't care about small inputs: we want to THINK BIG when
we analyze algorithmic efficiency. It doesn't matter whether the running time of
an algorithm happens to be a little faster or a little slower for small inputs.
In fact, we could just hardcode a lookup table for those small inputs if the
algorithm is too slow on them! What matters really is the performance on
big-sized inputs.
-->

最后，回想一下我们不关心小输入：在分析算法效率时，我们想要「着眼大处」。算法
在小输入上碰巧快一点还是慢一点并不重要。事实上，如果算法在小输入上太慢，我们
完全可以直接硬编码一张查找表！真正重要的是在大规模输入上的性能。

<!--
Toward that end, let's define $O_3$ to ignore small inputs:
-->

为此，让我们定义 $O_3$ 以忽略小输入：

<!--
**Big-Oh Version 3:** $O_3(g) = \{ f \mid \exists c \gt 0 \exists n_0 \gt
0 \forall n \geq n_0 \mathrel{.} f(n) \leq c g(n)\}$
-->

**大 O 版本 3：** $O_3(g) = \{ f \mid \exists c \gt 0 \exists n_0 \gt 0 \forall n \geq n_0 \mathrel{.} f(n) \leq c g(n)\}$

<!--
That existentially quantified positive constant $n_0$ lets us "ignore" all
inputs of that size or smaller. For example,
-->

那个存在量化的正常数 $n_0$ 让我们能够「忽略」所有该规模及更小的输入。例如，

$$
O_3(\lambda n . n^2) = \{ f \mid \exists c \gt 0 \exists n_0 \gt 0 \forall n \geq n_0 \mathrel{.} f(n) \leq c n^2\}
$$

<!--
and therefore $(\lambda n . 2n) \in O_3(\lambda n . n^2)$, because $2n \leq c
n^2$ if we take $c = 2$ and $n_0 = 2$. Note how we get to ignore the fact that
$\lambda n . 2n$ is temporarily a little too big at $n = 1$ by picking $n_0 =
2$. That's the power of ignoring "small" inputs.
-->

因此 $(\lambda n . 2n) \in O_3(\lambda n . n^2)$，因为如果我们取 $c = 2$ 和
$n_0 = 2$，就有 $2n \leq c n^2$。注意，通过选取 $n_0 = 2$，我们可以忽略
$\lambda n . 2n$ 在 $n = 1$ 时暂时偏大的事实。这就是忽略「小」输入的威力。

<!--
## Big-Oh, Finished
-->

## 大 O，完成

<!--
Version 3 is the right definition of Big-Oh.  We repeat it here, for real:
-->

版本 3 是大 O 的正确定义。我们在这里郑重地重复一遍：

<!--
**Big-Oh:** $O(g) = \{ f \mid \exists c \gt 0 \exists n_0 \gt 0 \forall n \geq n_0 \mathrel{.} f(n) \leq c g(n)\}$
-->

**大 O：** $O(g) = \{ f \mid \exists c \gt 0 \exists n_0 \gt 0 \forall n \geq n_0 \mathrel{.} f(n) \leq c g(n)\}$

<!--
That's the final, important version you should know. But don't just memorize it.
If you understand the derivation we gave here, you'll be able to recreate it
from scratch anytime you need it.
-->

这就是你应该知道的最终、重要的版本。但不要只是死记硬背。如果你理解了我们这里
给出的推导过程，你在任何需要的时候都能从头重新推出来。

<!--
Big-Oh is called an *asymptotic upper bound*. If $f \in O(g)$, then $f$ is at
least as efficient as $g$, and might be more efficient.
-->

大 O 被称为【渐近上界|Asymptotic Upper Bound】。如果 $f \in O(g)$，那么 $f$
至少与 $g$ 一样高效，而且可能更高效。

<!--
## Big-Oh Notation Warnings
-->

## 大 O 记法警告

<!--
**Warning 1.** Because it's an upper bound, we can always inflate a Big-Oh
statement: for example, if $f \in O(n^2)$, then also $f \in O(n^3)$, and $f \in
O(2^n)$, etc. But our goal is always to give *tight* upper bounds, whether we
explicitly say that or not. So when asked what the running time of an algorithm
is, you must always give the tightest bound you can with Big-Oh.
-->

**警告 1。** 因为它是一个上界，我们总是可以夸大一个大 O 陈述：例如，如果
$f \in O(n^2)$，那么同样有 $f \in O(n^3)$、$f \in O(2^n)$ 等等。但无论我们是否
明确说明，我们的目标始终是给出【紧致|Tight】的上界。因此，当被问及算法的运行
时间时，你必须始终使用大 O 给出你能给出的最紧致上界。

<!--
**Warning 2.** Instead of $O(g) = \{ f \mid \ldots \}$, most authors
instead write $O(g(n)) = \{ f(n) \mid \ldots \}$. They don't really mean
$g$ applied to $n$. They mean a function $g$ parameterized on input $n$ but not
yet applied. This is badly misleading and generally a result of not
understanding anonymous functions. Moral of that story: more people need to
study functional programming.
-->

**警告 2。** 大多数作者不写 $O(g) = \{ f \mid \ldots \}$，而是写
$O(g(n)) = \{ f(n) \mid \ldots \}$。他们并不是真的指将 $g$ 应用于 $n$。他们指的
是以 $n$ 为参数但尚未应用的函数 $g$。这非常具有误导性，通常是由于不理解匿名
函数造成的。这个故事的寓意是：更多人需要学习函数式编程。

<!--
**Warning 3.** Instead of $\lambda n . 2n \in O(\lambda n . n^2)$ nearly all
authors write $2n = O(n^2)$. This is a hideous and inexcusable abuse of notation
that should never have been allowed and yet has permanently infected the
computer science consciousness. The standard defense is that $=$ here should be
read as "is" not as "equals". That is patently ridiculous, and even those who
make that defense usually have the good grace to admit it's nonsense. Sometimes
we become stuck with the mistakes of our ancestors. This is one of those times.
Be careful of this "one-directional equality" and, if you ever have a chance,
teach your (intellectual) children to do better.
-->

**警告 3。** 几乎所有作者都不写 $\lambda n . 2n \in O(\lambda n . n^2)$，而是写
$2n = O(n^2)$。这是一种丑陋且不可原谅的记法滥用，本不该被允许，但却永久地
污染了计算机科学的意识。标准的辩护理由是，这里的 $=$ 应该读作「是」而非「等于」。
这显然荒谬绝伦，就连做出这种辩护的人通常也会有风度地承认这是胡说八道。有时我们
会被前人的错误困住。这就是其中之一。要小心这种「单向等号」，如果将来有机会，
教导你的（学术）后代做得更好。

<!--
## Algorithms and Efficiency, Attempt 3
-->

## 算法与效率，尝试 3

<!--
Let's review.  Our first attempt at defining efficiency was:
-->

让我们回顾一下。我们对效率的第一次定义尝试是：

<!--
**Attempt 1:** An algorithm is efficient if, when implemented, it runs in a
small amount of time on particular input instances.
-->

**尝试 1：** 如果一个算法在实现后，在特定输入实例上只花费很短的时间运行，那么
它就是高效的。

<!--
By replacing time with steps, particular instances with input size, and small
with polynomial, we improved that to:
-->

通过将时间替换为步骤、特定实例替换为输入规模、很短替换为多项式，我们将其改进
为：

<!--
**Attempt 2:** An algorithm is efficient if its maximum number of execution
steps is polynomial in the size of its input.
-->

**尝试 2：** 如果一个算法的最大执行步数是其输入规模的多项式，那么它就是高效
的。

<!--
And that's really a pretty good definition.  But using Big-Oh notation to
make it a little more concrete, we can produce our third and final attempt:
-->

这确实是一个相当不错的定义。但使用大 O 记法使其更具体一些，我们可以得出我们
的第三次也是最后一次尝试：

<!--
**Attempt 3:** An algorithm is efficient if its worst-case running time on input
size $n$ is $O(n^d)$ for some constant $d$.
-->

**尝试 3：** 如果一个算法在规模为 $n$ 的输入上的最坏情况运行时间为 $O(n^d)$
（其中 $d$ 为某个常数），那么它就是高效的。

<!--
By "worst-case running time" we mean the same thing as "maximum number of
execution steps", just expressed in different and probably more common words.
The worst-case is when execution takes the longest. "Time" is a common euphemism
here for execution steps, and is used to emphasize we're thinking about how long
a computation takes.
-->

我们所说的「最坏情况运行时间」与「最大执行步数」意思相同，只是用了不同且可能
更常见的说法。最坏情况是指执行耗时最长的情况。「时间」在这里是执行步数的常见
委婉说法，用于强调我们在思考计算需要多长时间。

<!--
*Space* is the most common other feature of efficiency to consider. Algorithms
can be more or less efficient at requiring constant or linear space, for
example. You're already familiar with that from tail recursion and lists in
OCaml.
-->

【空间|Space】是考虑效率时最常见的另一个特征。例如，算法在需要常数空间或线性
空间方面可能效率更高或更低。从 OCaml 的尾递归和列表中，你已经对此非常熟悉了。
