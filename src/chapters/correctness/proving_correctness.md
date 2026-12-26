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
# Proving Correctness
-->

# 证明正确性

{{ video_embed | replace("%%VID%%", "48GBq4koKPs")}}

<!--
Testing provides evidence of correctness, but not full assurance. Even after
extensive black-box and glass-box testing, maybe there's still some test case
the programmer failed to invent, and that test case would reveal a fault in the
program.
-->

测试提供了正确性的证据，但不能提供完全的保证。即使经过了广泛的黑盒和白盒测试，也许
仍然存在某个程序员未能想出来的测试用例，而该测试用例会暴露出程序中的缺陷。

```{epigraph}
程序测试可以用来展示 bug 的存在，但永远不能用来展示它们的不存在。

-- Edsger W. Dijkstra
```

<!--
The point is not that testing is useless! It can be quite effective. But it is a
kind of *inductive reasoning*, in which evidence (i.e., passing tests)
accumulates in support of a conclusion (i.e., correctness of the program)
without absolutely guaranteeing the validity of that conclusion. (Note that the
word "inductive" here is being used in a different sense than the proof
technique known as induction.) To get that guarantee, we turn to *deductive
reasoning*, in which we proceed from premises and rules about logic to a valid
conclusion. In other words, we prove the correctness of the program. Our goal,
next, is to learn some techniques for such correctness proofs. These techniques
are known as *formal methods* because of their use of logical formalism.
-->

重点并不是说测试没有用！它可以非常有效。但它是一种【归纳推理|Inductive Reasoning】，
其中证据（即通过的测试）不断积累以支持某个结论（即程序的正确性），但并不能绝对保证
该结论的有效性。（请注意，这里的「归纳」一词的含义与被称为归纳法的证明技术不同。）
为了获得这种保证，我们转向【演绎推理|Deductive Reasoning】，即从前提出发，依据逻辑
规则推导出有效的结论。换句话说，我们证明程序的正确性。我们接下来的目标是学习一些
此类正确性证明的技术。这些技术因使用逻辑形式化方法而被称为【形式化方法|Formal Methods】。

<!--
*Correctness* here means that the program produces the right output
according to a *specification*. Specifications are usually provided in the
documentation of a function (hence the name "specification comment"): they
describe the program's precondition and postcondition. Postconditions, as we
have been writing them, have the form `[f x] is "...a description of the output
in terms of the input [x]..."`. For example, the specification of a factorial
function could be:
-->

这里的【正确性|Correctness】意味着程序根据【规约|Specification】产生正确的输出。
规约通常在函数的文档中提供（因此称为「规约注释」）：它们描述了程序的前置条件和
后置条件。我们一直在编写的后置条件具有 `[f x] is "...a description of the output
in terms of the input [x]..."` 的形式。例如，阶乘函数的规约可以是：

```ocaml
(** [fact n] is [n!]. Requires: [n >= 0]. *)
let rec fact n = ...
```

<!--
The postcondition is asserting an equality between the output of the function
and some English description of a computation on the input. *Formal
verification* is the task for proving that the implementation of the function
satisfies its specification.
-->

后置条件断言函数的输出与对输入进行某种计算的文字描述之间相等。
【形式化验证|Formal Verification】是证明函数实现满足其规约的任务。

<!--
Equalities are one of the fundamental ways we think about correctness of
functional programs. The absence of mutable state makes it possible to reason
straightforwardly about whether two expressions are equal. It's difficult to do
that in an imperative language, because those expressions might have side
effects that change the state.
-->

等式是我们思考函数式程序正确性的基本方式之一。没有可变状态使得我们可以直接推理
两个表达式是否相等。在命令式语言中很难做到这一点，因为这些表达式可能会有改变状态
的副作用。

<!--
## Equality
-->

## 等式

{{ video_embed | replace("%%VID%%", "zjDUrMdVC5U")}}

<!--
When are two expressions equal?  Two possible answers are:
-->

两个表达式在什么时候相等？两个可能的答案是：

<!--
- When they are syntactically identical.
-->

- 当它们在句法上相同时。

<!--
- When they are semantically equivalent: they produce the same value.
-->

- 当它们在语义上等价时：它们产生相同的值。

<!--
For example, are `42` and `41+1` equal? The syntactic answer would say they are
not, because they involve different tokens. The semantic answer would say they
are: they both produce the value `42`.
-->

例如，`42` 和 `41+1` 相等吗？句法上的答案会说它们不相等，因为它们包含不同的记号。
语义上的答案会说它们相等：它们都产生值 `42`。

<!--
What about functions: are `fun x -> x` and `fun y -> y` equal? Syntactically
they are different. But semantically, they both produce a value that is the
identity function: when they are applied to an input, they will both produce the
same output. That is, `(fun x -> x) z = z`, and `(fun y -> y) z = z`. If it is
the case that for all inputs two functions produce the same output, we will
consider the functions to be equal:
-->

那函数呢：`fun x -> x` 和 `fun y -> y` 相等吗？在句法上它们是不同的。但在语义上，
它们都产生一个表示恒等函数的值：当它们被应用于某个输入时，它们都会产生相同的输出。
也就是说，`(fun x -> x) z = z` 且 `(fun y -> y) z = z`。如果对于所有输入，两个函数
都产生相同的输出，我们就认为这两个函数相等：

```text
if (forall x, f x = g x), then f = g.
```

<!--
That definition of equality for functions is known as the *Axiom of
Extensionality* in some branches of mathematics; henceforth we'll refer to it
simply as "extensionality".
-->

函数的这种相等定义在数学的某些分支中被称为【外延性公理|Axiom of Extensionality】；
今后我们将简称为「外延性」。

<!--
Here we will adopt the semantic approach. If `e1` and `e2` evaluate to the same
value `v`, then we write `e1 = e2`. We are using `=` here in a mathematical
sense of equality, not as the OCaml polymorphic equality operator. For example,
we allow `(fun x -> x) = (fun y -> y)`, even though OCaml's operator would raise
an exception and refuse to compare functions.
-->

在这里，我们将采用语义方法。如果 `e1` 和 `e2` 求值为相同的值 `v`，那么我们写作
`e1 = e2`。我们在这里是在数学意义上的相等来使用 `=`，而非 OCaml 的多态相等运算符。
例如，我们允许 `(fun x -> x) = (fun y -> y)`，尽管 OCaml 的运算符会引发异常并拒绝
比较函数。

<!--
We're also going to restrict ourselves to expressions that are well-typed, pure
(meaning they have no side effects), and total (meaning they don't have
exceptions or infinite loops).
-->

我们还将把自己限制在良类型、纯（意味着没有副作用）且全（意味着没有异常或死循环）
的表达式上。

<!--
## Equational Reasoning
-->

## 等式推理

{{ video_embed | replace("%%VID%%", "MjpZJA1jIqU")}}

<!--
Consider these functions:
-->

考虑这些函数：

```{code-cell} ocaml
let twice f x = f (f x)
let compose f g x = f (g x)
```

<!--
We know from the rules of OCaml evaluation that `twice h x = h (h x)`, and
likewise, `compose h h x = h (h x)`. Thus we have:
-->

从 OCaml 的求值规则我们知道 `twice h x = h (h x)`，同理，`compose h h x = h (h x)`。
因此我们有：

```ocaml
twice h x = h (h x) = compose h h x
```

<!--
Therefore, we can conclude that `twice h x = compose h h x`. And by
extensionality we can simplify that equality: Since `twice h x = compose h h x`
holds for all `x`, we can conclude `twice h = compose h h`.
-->

因此，我们可以得出结论 `twice h x = compose h h x`。通过外延性，我们可以简化该等式：
由于 `twice h x = compose h h x` 对所有 `x` 都成立，我们可以得出结论
`twice h = compose h h`。

<!--
As another example, suppose we define an infix operator for function
composition:
-->

再举一个例子，假设我们为函数组合定义一个中缀运算符：

```ocaml
let ( << ) = compose
```

<!--
Then we can prove that composition is associative, using equational reasoning:
-->

然后我们可以使用等式推理证明组合满足结合律：

```text
Theorem: (f << g) << h  =  f << (g << h)

Proof: By extensionality, we need to show
  ((f << g) << h) x  =  (f << (g << h)) x
for an arbitrary x.

  ((f << g) << h) x
= (f << g) (h x)
= f (g (h x))

and

  (f << (g << h)) x
= f ((g << h) x)
= f (g (h x))

So ((f << g) << h) x = f (g (h x)) = (f << (g << h)) x.

QED
```

<!--
All of the steps in the equational proof above follow from evaluation.
Another format for writing the proof would provide hints as to why
each step is valid:
-->

上述等式证明中的所有步骤都来自求值。编写证明的另一种格式会提供提示，说明为什么
每一步都是有效的：

```text
  ((f << g) << h) x
=   { evaluation of << }
  (f << g) (h x)
=   { evaluation of << }
  f (g (h x))

and

  (f << (g << h)) x
=   { evaluation of << }
  f ((g << h) x)
=   { evaluation of << }
  f (g (h x))
```

<!--
## Induction on Natural Numbers
-->

## 自然数上的归纳

{{ video_embed | replace("%%VID%%", "By4VSmpzuHw")}}

<!--
The following function sums the non-negative integers up to `n`:
-->

下面的函数计算直到 `n` 的非负整数之和：

```{code-cell} ocaml
let rec sumto n =
  if n = 0 then 0 else n + sumto (n - 1)
```

<!--
You might recall that the same summation can be expressed in closed form as
`n * (n + 1) / 2`. To prove that `forall n >= 0, sumto n = n * (n + 1) / 2`, we
will need *mathematical induction*.
-->

你可能还记得，同一个求和可以用闭式表达为 `n * (n + 1) / 2`。要证明
`forall n >= 0, sumto n = n * (n + 1) / 2`，我们将需要【数学归纳法|Mathematical Induction】。

<!--
Recall that induction on the natural numbers (i.e., the non-negative integers)
is formulated as follows:
-->

回想一下，自然数（即非负整数）上的归纳表述如下：

```text
forall properties P,
  if P(0),
  and if forall k, P(k) implies P(k + 1),
  then forall n, P(n)
```

<!--
That is called the *induction principle* for natural numbers. The *base case* is
to prove `P(0)`, and the *inductive case* is to prove that `P(k + 1)` holds
under the assumption of the *inductive hypothesis* `P(k)`.
-->

这被称为自然数的【归纳原理|Induction Principle】。【基本情况|Base Case】是证明
`P(0)`，而【归纳情况|Inductive Case】是在【归纳假设|Inductive Hypothesis】`P(k)`
成立的前提下证明 `P(k + 1)` 成立。

{{ video_embed | replace("%%VID%%", "JRNxlQYOLyw")}}

<!--
Let's use induction to prove the correctness of `sumto`.
-->

让我们用归纳法来证明 `sumto` 的正确性。

```text
Claim: sumto n = n * (n + 1) / 2

Proof: by induction on n.
P(n) = sumto n = n * (n + 1) / 2

Base case: n = 0
Show: sumto 0 = 0 * (0 + 1) / 2

  sumto 0
=   { evaluation }
  0
=   { algebra }
  0 * (0 + 1) / 2

Inductive case: n = k + 1
Show: sumto (k + 1) = (k + 1) * ((k + 1) + 1) / 2
IH: sumto k = k * (k + 1) / 2

  sumto (k + 1)
=   { evaluation }
  k + 1 + sumto k
=   { IH }
  k + 1 + k * (k + 1) / 2
=   { algebra }
  (k + 1) * (k + 2) / 2

QED
```

<!--
Note that we have been careful in each of the cases to write out what we need to
show, as well as to write down the inductive hypothesis. It is important to show
all this work.
-->

请注意，在每种情况下，我们都仔细地写出了我们需要证明的内容，并写下了归纳假设。展示
所有这些步骤非常重要。

<!--
Suppose we now define:
-->

假设我们现在定义：

```{code-cell} ocaml
let sumto_closed n = n * (n + 1) / 2
```

<!--
Then as a corollary to our previous claim, by extensionality we can conclude
-->

那么作为前一个断言的推论，通过外延性我们可以得出结论：

```text
sumto_closed = sumto
```

<!--
Technically that equality holds only inputs that are natural numbers. But since
all our examples henceforth will be for naturals, not integers per se, we will
elide stating any preconditions or restrictions regarding natural numbers.
-->

从技术上讲，该等式仅对自然数输入成立。但由于此后我们所有的示例都是针对自然数而非
一般整数，因此我们将省略说明有关自然数的任何前置条件或限制。

<!--
## Programs as Specifications
-->

## 将程序作为规约

<!--
We have just proved the correctness of an efficient implementation relative to
an inefficient implementation. The inefficient implementation, `sumto`, serves
as a specification for the efficient implementation, `sumto_closed`.
-->

我们刚刚证明了一个高效实现相对于一个低效实现的正确性。低效实现 `sumto` 充当了高效
实现 `sumto_closed` 的规约。

<!--
That technique is common in verifying functional programs: write an obviously
correct implementation that is lacking in some desired property, such as
efficiency, then prove that a better implementation is equal to the original.
-->

这种技术在验证函数式程序中很常见：编写一个明显正确但在某些期望属性（如效率）上有所
欠缺的实现，然后证明一个更好的实现等于原始实现。

<!--
Let's do another example of this kind of verification. This time, well use the
factorial function.
-->

让我们再看一个这类验证的示例。这一次，我们将使用阶乘函数。

{{ video_embed | replace("%%VID%%", "htMNllWnLzg")}}

<!--
The simple, obviously correct implementation of factorial would be:
-->

阶乘的简单、明显正确的实现是：

```{code-cell} ocaml
let rec fact n =
  if n = 0 then 1 else n * fact (n - 1)
```

<!--
A tail-recursive implementation would be more efficient about stack space:
-->

尾递归实现在栈空间上会更高效：

```{code-cell} ocaml
let rec facti acc n =
  if n = 0 then acc else facti (acc * n) (n - 1)

let fact_tr n = facti 1 n
```

<!--
The `i` in the name `facti` stands for *iterative*. We call this an iterative
implementation because it strongly resembles how the same computation would be
expressed using a loop (that is, an iteration construct) in an imperative
language. For example, in Java we might write:
-->

名称 `facti` 中的 `i` 代表【迭代|Iterative】。我们称其为迭代实现，因为它非常类似于
在命令式语言中使用循环（即迭代构造）来表达相同计算的方式。例如，在 Java 中我们可能
会这样写：

```java
int facti (int n) {
  int acc = 1;
  while (n != 0) {
    acc *= n;
    n--;
  }
  return acc;
}
```

<!--
Both the OCaml and Java implementation of `facti` share these features:
-->

`facti` 的 OCaml 和 Java 实现都具有以下特征：

<!--
- they start `acc` at `1`
- they check whether `n` is `0`
- they multiply `acc` by `n`
- they decrement `n`
- they return the accumulator, `acc`
-->

- 它们都将 `acc` 初始化为 `1`
- 它们都检查 `n` 是否为 `0`
- 它们都将 `acc` 乘以 `n`
- 它们都将 `n` 减一
- 它们都返回累加器 `acc`

<!--
Let's try to prove that `fact_tr` correctly implements the same computation as
`fact`.
-->

让我们尝试证明 `fact_tr` 正确地实现了与 `fact` 相同的计算。

```text
Claim: forall n, fact n = fact_tr n

Since fact_tr n = facti 1 n, it suffices to show fact n = facti 1 n.

Proof: by induction on n.
P(n) = fact n = facti 1 n

Base case: n = 0
Show: fact 0 = facti 1 0

  fact 0
=   { evaluation }
  1
=   { evaluation }
  facti 1 0

Inductive case: n = k + 1
Show: fact (k + 1) = facti 1 (k + 1)
IH: fact k = facti 1 k

  fact (k + 1)
=   { evaluation }
  (k + 1) * fact k
=   { IH }
  (k + 1) * facti 1 k

  facti 1 (k + 1)
=   { evaluation }
  facti (1 * (k + 1)) k
=   { evaluation }
  facti (k + 1) k

Unfortunately, we're stuck.  Neither side of what we want to show
can be manipulated any further.

ABORT
```

<!--
We know that `facti (k + 1) k` and `(k + 1) * facti 1 k` should yield the same
value. But the IH allows us only to use `1` as the second argument to `facti`,
instead of a bigger argument like `k + 1`. So our proof went astray the moment
we used the IH. We need a stronger inductive hypothesis!
-->

我们知道 `facti (k + 1) k` 和 `(k + 1) * facti 1 k` 应该产生相同的值。但归纳假设只
允许我们将 `1` 用作 `facti` 的第一个参数（原文如此，实际指累加器参数），而非像
`k + 1` 这样更大的参数。因此，我们的证明在使用归纳假设的那一刻就走偏了。我们需要一个
更强的归纳假设！

<!--
So let's strengthen the claim we are making. Instead of showing that
`fact n = facti 1 n`, we'll try to show `forall p, p * fact n = facti p n`. That
generalizes the `k + 1` we were stuck on to an arbitrary quantity `p`.
-->

因此，让我们加强我们要证明的断言。我们不再尝试证明 `fact n = facti 1 n`，而是尝试
证明 `forall p, p * fact n = facti p n`。这将我们卡住的 `k + 1` 推广到了任意量 `p`。

```text
Claim: forall n, forall p . p * fact n = facti p n

Proof: by induction on n.
P(n) = forall p, p * fact n = facti p n

Base case:  n = 0
Show: forall p,  p * fact 0 = facti p 0

  p * fact 0
=   { evaluation and algebra }
  p
=   { evaluation }
  facti p 0

Inductive case: n = k + 1
Show: forall p,  p * fact (k + 1) = facti p (k + 1)
IH: forall p,  p * fact k = facti p k

  p * fact (k + 1)
=   { evaluation }
  p * (k + 1) * fact k
=   { IH, instantiating its p as p * (k + 1) }
  facti (p * (k + 1)) k

  facti p (k + 1)
=   { evaluation }
  facti (p * (k + 1)) k

QED

Claim: forall n, fact n = fact_tr n

Proof:

  fact n
=   { algebra }
  1 * fact n
=   { previous claim }
  facti 1 n
=   { evaluation }
  fact_tr n

QED
```

<!--
That finishes our proof that the efficient, tail-recursive function `fact_tr` is
equivalent to the simple, recursive function `fact`. In essence, we have proved
the correctness of `fact_tr` using `fact` as its specification.
-->

这就完成了关于高效尾递归函数 `fact_tr` 等价于简单递归函数 `fact` 的证明。本质上，
我们已经使用 `fact` 作为规约证明了 `fact_tr` 的正确性。

<!--
## Recursion vs. Iteration
-->

## 递归与迭代

<!--
We added an accumulator as an extra argument to make the factorial function be
tail recursive. That's a trick we've seen before. Let's abstract and see how to
do it in general.
-->

我们添加了一个累加器作为额外参数，以使阶乘函数成为尾递归。这是我们以前见过的技巧。
让我们将其抽象出来，看看一般情况下如何做到这一点。

<!--
Suppose we have a recursive function over integers:
-->

假设我们有一个整数上的递归函数：

```ocaml
let rec f_r n =
  if n = 0 then i else op n (f_r (n - 1))
```

<!--
Here, the `r` in `f_r` is meant to suggest that `f_r` is a recursive function.
The `i` and `op` are pieces of the function that are meant to be replaced by
some concrete value `i` and operator `op`. For example, with the factorial
function, we have:
-->

这里，`f_r` 中的 `r` 旨在提示 `f_r` 是一个递归函数。`i` 和 `op` 是函数中旨在被某些
具体值 `i` 和运算符 `op` 替换的部分。例如，对于阶乘函数，我们有：

```ocaml
f_r = fact
i = 1
op = ( * )
```

<!--
Such a function can be made tail recursive by rewriting it as follows:
-->

这样的函数可以通过如下重写使其成为尾递归：

```ocaml
let rec f_i acc n =
  if n = 0 then acc
  else f_i (op acc n) (n - 1)

let f_tr = f_i i
```

<!--
Here, the `i` in `f_i` is meant to suggest that `f_i` is an iterative function,
and `i` and `op` are the same as in the recursive version of the function. For
example, with factorial we have:
-->

这里，`f_i` 中的 `i` 旨在提示 `f_i` 是一个迭代函数，而 `i` 和 `op` 与函数的递归
版本中的相同。例如，对于阶乘，我们有：

```ocaml
f_i = fact_i
i = 1
op = ( * )
f_tr = fact_tr
```

<!--
We can prove that `f_r` and `f_tr` compute the same function. During the proof,
next, we will discover certain conditions that must hold of `i` and `op` to make
the transformation to tail recursion be correct.
-->

我们可以证明 `f_r` 和 `f_tr` 计算的是同一个函数。在接下来的证明过程中，我们将发现
`i` 和 `op` 必须满足的某些条件，以使转换为尾递归是正确的。

```text
Theorem: f_r = f_tr

Proof:  By extensionality, it suffices to show that forall n, f_r n = f_tr n.

As in the previous proof for fact, we will need a strengthened induction
hypothesis. So we first prove this lemma, which quantifies over all accumulators
that could be input to f_i, rather than only i:

  Lemma: forall n, forall acc, op acc (f_r n) = f_i acc n

  Proof of Lemma: by induction on n.
  P(n) = forall acc, op acc (f_r n) = f_i acc n

  Base: n = 0
  Show: forall acc, op acc (f_r 0) = f_i acc 0

    op acc (f_r 0)
  =   { evaluation }
    op acc i
  =   { if we assume forall x, op x i = x }
    acc

    f_i acc 0
  =   { evaluation }
    acc

  Inductive case: n = k + 1
  Show: forall acc, op acc (f_r (k + 1)) = f_i acc (k + 1)
  IH: forall acc, op acc (f_r k) = f_i acc k

    op acc (f_r (k + 1))
  =   { evaluation }
    op acc (op (k + 1) (f_r k))
  =   { if we assume forall x y z, op x (op y z) = op (op x y) z }
    op (op acc (k + 1)) (f_r k)

    f_i acc (k + 1)
  =   { evaluation }
    f_i (op acc (k + 1)) k
  =   { IH, instantiating acc as op acc (k + 1)}
    op (op acc (k + 1)) (f_r k)

  QED

The proof then follows almost immediately from the lemma:

  f_r n
=   { if we assume forall x, op i x = x }
  op i (f_r n)
=   { lemma, instantiating acc as i }
  f_i i n
=   { evaluation }
  f_tr n

QED
```

<!--
Along the way we made three assumptions about i and op:
-->

在此过程中，我们对 `i` 和 `op` 做出了三个假设：

<!--
1. `forall x, op x i = x`
2. `op x (op y z) = op (op x y) z`
3. `forall x, op i x = x`
-->

1. `forall x, op x i = x`
2. `op x (op y z) = op (op x y) z`
3. `forall x, op i x = x`

<!--
The first and third say that `i` is an *identity* of `op`: using it on the left
or right side leaves the other argument `x` unchanged. The second says that `op`
is *associative*. Both those assumptions held for the values we used in the
factorial functions:
-->

第一个和第三个表明 `i` 是 `op` 的【单位元|Identity】：在左侧或右侧使用它都不会改变
另一个参数 `x`。第二个表明 `op` 满足【结合律|Associative】。这两个假设对于我们在
阶乘函数中使用的这些值都成立：

<!--
- `op` is multiplication, which is associative.
- `i` is `1`, which is an identity of multiplication: multiplication by 1 leaves
  the other argument unchanged.
-->

- `op` 是乘法，它满足结合律。
- `i` 是 `1`，它是乘法的单位元：乘以 1 会使另一个参数保持不变。

<!--
So our transformation from a recursive to a tail-recursive function is valid as
long as the operator applied in the recursive call is associative, and the value
returned in the base case is an identity of that operator.
-->

因此，只要递归调用中应用的运算符满足结合律，并且基本情况返回的值是该运算符的单位元，
我们从递归函数到尾递归函数的转换就是有效的。

<!--
Returning to the `sumto` function, we can apply the theorem we just proved to
immediately get a tail-recursive version:
-->

回到 `sumto` 函数，我们可以应用刚刚证明的定理，立即得到一个尾递归版本：

```{code-cell} ocaml
let rec sumto_r n =
  if n = 0 then 0 else n + sumto_r (n - 1)
```

<!--
Here, the operator is addition, which is associative; and the base case is zero,
which is an identity of addition. Therefore our theorem applies, and we can use
it to produce the tail-recursive version without even having to think about it:
-->

在这里，运算符是加法，它满足结合律；基本情况是零，它是加法的单位元。因此我们的定理
适用，我们可以用它来生成尾递归版本，甚至不需要动脑思考：

```{code-cell} ocaml
let rec sumto_i acc n =
  if n = 0 then acc else sumto_i (acc + n) (n - 1)

let sumto_tr = sumto_i 0
```

<!--
We already know that `sumto_tr` is correct, thanks to our theorem.
-->

多亏了我们的定理，我们已经知道 `sumto_tr` 是正确的。

<!--
## Termination
-->

## 终止性

{{ video_embed | replace("%%VID%%", "Xy7GTfEfIK4")}}

<!--
Sometimes correctness of programs is further divided into:
-->

有时程序的正确性进一步分为：

<!--
- **partial correctness**: meaning that *if* a program terminates, then its
  output is correct; and
-->

- 【部分正确性|Partial Correctness】：意味着**如果**程序终止，那么它的输出是正确的；
  以及

<!--
- **total correctness**: meaning that a program *does* terminate, *and* its
  output is correct.
-->

- 【完全正确性|Total Correctness】：意味着程序**确实**终止，**并且**它的输出是正确的。

<!--
Total correctness is therefore the conjunction of partial correctness and
termination. Thus far, we have been proving partial correctness.
-->

因此，完全正确性是部分正确性和终止性的合取。到目前为止，我们一直在证明部分正确性。

<!--
To prove that a program terminates is difficult. Indeed, it is impossible in
general for an algorithm to do so: a computer can't precisely decide whether a
program will terminate. (Look up the "halting problem" for more details.) But, a
smart human sometimes can do so.
-->

证明程序终止是困难的。事实上，对于算法来说，通常不可能做到这一点：计算机无法精确
判定一个程序是否会终止。（有关详细信息，请查阅「停机问题」。）但是，聪明的人类有时
可以做到。

<!--
There is a simple heuristic that can be used to show that a recursive function
terminates:
-->

有一个简单的启发式方法可以用来表明递归函数会终止：

<!--
- All recursive calls are on a "smaller" input, and
- all base cases are terminating.
-->

- 所有递归调用都在「更小」的输入上进行，并且
- 所有基本情况都会终止。

<!--
For example, consider the factorial function:
-->

例如，考虑阶乘函数：

```{code-cell} ocaml
let rec fact n =
  if n = 0 then 1
  else n * fact (n - 1)
```

<!--
The base case, `1`, obviously terminates. The recursive call is on `n - 1`,
which is a smaller input than the original `n`. So `fact` always terminates (as
long as its input is a natural number).
-->

基本情况 `1` 显然会终止。递归调用在 `n - 1` 上进行，它是比原始 `n` 更小的输入。
因此 `fact` 总是会终止（只要它的输入是自然数）。

<!--
The same reasoning applies to all the other functions we've discussed above.
-->

同样的推理适用于我们上面讨论过的所有其他函数。

<!--
To make this more precise, we need a notion of what it means to be smaller.
Suppose we have a binary relation `<` on inputs. Despite the notation, this
relation need not be the less-than relation on integers---although that will
work for `fact`. Also suppose that it is never possible to create an infinite
sequence `x0 > x1 > x2 > x3 ...` of elements using this relation. (Where of
course `a > b` if and only if `b < a`.) That is, there are no infinite
descending chains of elements: once you pick a starting element `x0`, there can
be only a finite number of "descents" according to the `<` relation before you
bottom out and hit a base case. This property of `<` makes it a *well-founded
relation*.
-->

为了使这一点更精确，我们需要一个「更小」的定义。假设我们在输入上有一个二元关系
`<`。尽管使用了这个记法，该关系不必是整数上的小于关系——尽管这对 `fact` 是可行的。
还假设使用此关系永远不可能创建无限元素序列 `x0 > x1 > x2 > x3 ...`。（当然，这里
`a > b` 当且仅当 `b < a`。）也就是说，不存在无限递减链：一旦你选定一个起始元素
`x0`，在触底并到达基本情况之前，根据 `<` 关系只能有有限次「下降」。`<` 的这种性质
使其成为【良基关系|Well-Founded Relation】。

<!--
So, a recursive function terminates if all its recursive calls are on elements
that are smaller according to `<`. Why? Because there can be only a finite
number of calls before a base case is reached, and base cases must terminate.
-->

因此，如果递归函数的所有递归调用都在根据 `<` 更小的元素上进行，那么它就会终止。
为什么？因为在到达基本情况之前只能有有限次调用，并且基本情况必须终止。

<!--
The usual `<` relation is well-founded on the natural numbers, because
eventually any chain must reach the base case of 0. But it is not well-founded
on the integers, which can get just keep getting smaller: `-1 > -2 > -3 > ...`.
-->

通常的 `<` 关系在自然数上是良基的，因为最终任何链都必须到达基本情况 0。但它在整数
上不是良基的，因为整数可以不断变小：`-1 > -2 > -3 > ...`。

<!--
Here's an interesting function for which the usual `<` relation doesn't suffice
to prove termination:
-->

下面是一个有趣的函数，通常的 `<` 关系不足以证明其终止性：

```{code-cell} ocaml
let rec ack = function
  | (0, n) -> n + 1
  | (m, 0) -> ack (m - 1, 1)
  | (m, n) -> ack (m - 1, ack (m, n - 1))
```

<!--
This is known as *Ackermann's function*. It grows faster than any exponential
function. Try running `ack (1, 1)`, `ack (2, 1)`, `ack (3, 1)`, then `ack (4,
1)` to get a sense of that. It also is a famous example of a function that can
be implemented with `while` loops but not with `for` loops. Nonetheless, it does
terminate.
-->

这被称为【阿克曼函数|Ackermann's Function】。它的增长速度比任何指数函数都快。试着
运行 `ack (1, 1)`、`ack (2, 1)`、`ack (3, 1)`，然后是 `ack (4, 1)` 来感受一下。
它也是一个著名的例子：可以用 `while` 循环实现，但不能用 `for` 循环实现。尽管如此，
它确实会终止。

<!--
To show that, the base case is easy: when the input is `(0, _)`, the function
terminates. But in other cases, it makes a recursive call, and we need to define
an appropriate `<` relation. It turns out *lexicographic ordering* on pairs
works. Define `(a, b) < (c, d)` if:
-->

为了表明这一点，基本情况很简单：当输入是 `(0, _)` 时，函数终止。但在其他情况下，
它会进行递归调用，我们需要定义一个合适的 `<` 关系。事实证明，偶对上的
【字典序|Lexicographic Ordering】是可行的。定义 `(a, b) < (c, d)` 当：

<!--
- `a < c`, or
- `a = c` and `b < d`.
-->

- `a < c`，或者
- `a = c` 且 `b < d`。

<!--
The `<` order in those two cases is the usual `<` on natural numbers.
-->

这两种情况下的 `<` 顺序是自然数上通常的 `<`。

<!--
In the first recursive call, `(m - 1, 1) < (m, 0)` by the first case of the
definition of `<`, because `m - 1 < m`. In the nested recursive call
`ack (m - 1, ack (m, n - 1))`, both cases are needed:
-->

在第一个递归调用中，根据 `<` 定义的第一种情况，`(m - 1, 1) < (m, 0)`，因为
`m - 1 < m`。在嵌套递归调用 `ack (m - 1, ack (m, n - 1))` 中，两种情况都需要用到：

<!--
- `(m, n - 1) < (m, n)` because `m = m` and `n - 1 < n`
- `(m - 1, _) < (m, n)` because `m - 1 < m`.
-->

- `(m, n - 1) < (m, n)` 因为 `m = m` 且 `n - 1 < n`
- `(m - 1, _) < (m, n)` 因为 `m - 1 < m`。
