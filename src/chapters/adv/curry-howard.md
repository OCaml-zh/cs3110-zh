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
# The Curry-Howard Correspondence
-->

# 柯里-霍华德对应

```{note}
<!--
A *lagniappe* is a small and unexpected gift &mdash; a little "something extra".
Please enjoy this little chapter, which contains one of the most beautiful
results in the entire book. It is based on the paper
[Propositions as Types][pat] by Philip Wadler. You can watch an entertaining
[recorded lecture][pat-lambda-days] by Prof. Wadler on it, in addition
to our lecture below.
-->

【额外赠礼|Lagniappe】是一份意外的小礼物——一点「额外的惊喜」。请尽情享受
这个小章节，它包含了全书中最优美的结果之一。本章基于 Philip Wadler 的论文
[Propositions as Types][pat]。除了下面的课程视频外，你还可以观看 Wadler 教授
关于这一主题的有趣[讲座录像][pat-lambda-days]。
```

{{ video_embed | replace("%%VID%%", "GdcOy6zVFC4")}}

<!--
As we observed long ago, OCaml is a language in the ML family, and ML was
originally designed as the <u>m</u>eta <u>l</u>anguage for a theorem
prover&mdash;that is, a computer program designed to help prove and check the
proofs of logical formulas. When constructing proofs, it's desirable to make
sure that you can only prove true formulas, to make sure that you don't make
incorrect arguments, etc.
-->

正如我们很久以前注意到的，OCaml 是 ML 家族中的一种语言，而 ML 最初被设计为
定理证明器的<u>元语言</u>（<u>m</u>eta <u>l</u>anguage）——即一种旨在帮助证明
和检查逻辑公式证明的计算机程序。在构造证明时，我们希望确保自己只能证明真公式，
确保不会做出错误的论证，等等。

<!--
The dream would be to have a computer program that can determine the truth or
falsity of any logical formula. For some formulas, that is possible. But, one of
the groundbreaking results in the early 20th century was that it is *not*
possible, in general, for a computer program to do this. Alonzo Church and Alan
Turing independently showed this in 1936. Church used the *lambda calculus* as a
model for computers; Turing used what we now call *Turing machines*. The
*Church-Turing thesis* is a hypothesis that says the lambda calculus and Turing
machines both formalize what "computation" informally means.
-->

理想的情况是拥有一个能判定任意逻辑公式真假的计算机程序。对于某些公式，这是
可能的。但是，20 世纪初的一项开创性成果表明，在一般情况下，计算机程序**不**
可能做到这一点。Alonzo Church 和 Alan Turing 在 1936 年分别独立证明了这一点。
Church 使用【Lambda 演算|Lambda Calculus】作为计算机模型；Turing 使用了我们
现在所说的【图灵机|Turing Machine】。
【丘奇-图灵论题|Church-Turing Thesis】是一个假说，它指出 Lambda 演算和图灵机
都形式化了「计算」在非形式意义上的含义。

<!--
Instead of focusing on that impossible task, we're going to focus on the
relationship between proofs and programs. It turns out the two are deeply
connected in a surprising way.
-->

我们不打算纠结于那个不可能完成的任务，而是要关注证明与程序之间的关系。事实
证明，这两者以一种令人惊讶的方式紧密相连。

<!--
## Computing with Evidence
-->

## 用证据进行计算

<!--
We're accustomed to OCaml programs that manipulate data, such as integers and
variants and functions. Those data values are always typed: at compile time,
OCaml infers (or the programmer annotates) the types of expressions. For
example, `3110 : int`, and `[] : 'a list`. We long ago learned to read those as
"`3110` has type `int`", and "`[]` has type `'a list`".
-->

我们已经习惯了 OCaml 程序操作整数、变体和函数等数据。这些数据值总是有类型的：
在编译时，OCaml 会推断（或由程序员标注）表达式的类型。例如，`3110 : int` 和
`[] : 'a list`。我们很久以前就学会了将它们读作「`3110` 的类型是 `int`」和
「`[]` 的类型是 `'a list`」。

<!--
Let's try a different reading now. Instead of "has type", let's read "is
evidence for". So, `3110` is evidence for `int`. What does that mean? Think of a
type as a set of values. So, `3110` is evidence that type `int` is not empty.
Likewise, `[]` is evidence that the type `'a list` is not empty. We say that the
type is *inhabited* if it is not empty.
-->

现在让我们换一种读法。我们不再读作「的类型是」，而是读作「是……的证据」。因此，
`3110` 是 `int` 的证据。这是什么意思呢？把类型看作值的集合。那么，`3110` 就是
类型 `int` 非空的证据。同样，`[]` 是类型 `'a list` 非空的证据。如果一个类型
非空，我们就说这个类型是【有居民的|Inhabited】。

<!--
Are there empty types? There actually is one in OCaml, though we've never had
reason to mention it before. It's possible to define a variant type that has no
constructors:
-->

存在空类型吗？OCaml 中确实有一个，尽管我们之前从未有必要提到过它。我们可以
定义一个没有任何构造子的变体类型：

```{code-cell} ocaml
type empty = |
```

<!--
We could have called that type anything we wanted instead of `empty`; the
special syntax there is just writing `|` instead of actual constructors. (Note,
that syntax might give some editors some trouble. You might need to put
double-semicolon after it to get the formatting right.) It is impossible to
construct a value of type `empty`, exactly because it has no constructors. So,
`empty` is not inhabited.
-->

我们可以给这个类型起任何名字，而不必叫 `empty`；这里的特殊语法只是写一个 `|`
来代替实际的构造子。（注意，这种语法可能会给某些编辑器带来麻烦。你可能需要
在它后面加上双分号才能让格式化正常工作。）我们不可能构造出 `empty` 类型的值，
正是因为它没有构造子。因此，`empty` 不是有居民的。

<!--
Under our new reading based on evidence, we could think about functions as ways
to manipulate and transform evidence&mdash;just as we are already accustomed to
thinking about functions as ways to manipulate and transform data. For example,
the following functions construct and destruct pairs:
-->

在我们基于证据的新读法下，我们可以把函数看作操作和转换证据的方式——正如我们
已经习惯了把函数看作操作和转换数据的方式一样。例如，以下函数用于构造和解构
偶对：

```{code-cell} ocaml
let pair x y = (x, y)
let fst (x, y) = x
let snd (x, y) = y
```

<!--
We could think of `pair` as a function that takes in evidence for `'a` and
evidence for `'b`, and gives us back evidence for `'a * 'b`. That latter piece
of evidence is the pair `(x, y)` containing the individual pieces of evidence,
`x` and `y`. Similarly, `fst` and `snd` extract the individual pieces of
evidence from the pair. Thus,
-->

我们可以把 `pair` 看作这样一个函数：它接收 `'a` 的证据和 `'b` 的证据，并返回
`'a * 'b` 的证据。后一份证据就是包含各自证据 `x` 和 `y` 的偶对 `(x, y)`。类似
地，`fst` 和 `snd` 从偶对中提取出各自的证据。因此：

<!--
- If you have evidence for `'a` and evidence for `'b`, you can produce evidence
  for `'a` and `'b`.
- If you have evidence for `'a` and `'b`, then you can produce evidence for
  `'a`.
- If you have evidence for `'a` and `'b`, then you can produce evidence for
  `'b`.
-->

- 如果你有 `'a` 的证据和 `'b` 的证据，你就可以生成 `'a` 和 `'b` 的证据。
- 如果你有 `'a` 和 `'b` 的证据，那么你就可以生成 `'a` 的证据。
- 如果你有 `'a` 和 `'b` 的证据，那么你就可以生成 `'b` 的证据。

<!--
In learning to do proofs (say, in a discrete mathematics class), you will
have learned that in order to prove two statements hold, you individually
have to prove that each holds.  That is, to prove the conjunction of A and B,
you must prove A as well as prove B.  Likewise, if you have a proof of the
conjunction of A and B, then you can conclude A holds, and you can conclude B
holds.  We can write those patterns of reasoning as logical formulas, using
`/\` to denote conjunction and `->` to denote implication:
-->

在学习做证明时（比如在离散数学课上），你肯定学过：为了证明两个陈述都成立，
你必须分别证明它们各自成立。也就是说，要证明 A 和 B 的合取，你必须既证明 A
又证明 B。同样，如果你有 A 和 B 的合取的证明，那么你可以得出 A 成立的结论，
也可以得出 B 成立的结论。我们可以用逻辑公式写出这些推理模式，使用 `/\` 表示
合取，使用 `->` 表示蕴含：

```text
A -> B -> A /\ B
A /\ B -> A
A /\ B -> B
```

<!--
Proofs are a form of evidence:  they are logical arguments about the truth
of a statement.  So another reading of those formulas would be:
-->

证明是证据的一种形式：它们是关于陈述真值的逻辑论证。因此，这些公式的另一种
读法是：

<!--
- If you have evidence for A and evidence for B, you can produce evidence
  for A and B.
- If you have evidence for A and B, then you can produce evidence for A.
- If you have evidence for A and B, then you can produce evidence for B.
-->

- 如果你有 A 的证据和 B 的证据，你就可以生成 A 和 B 的证据。
- 如果你有 A 和 B 的证据，那么你就可以生成 A 的证据。
- 如果你有 A 和 B 的证据，那么你就可以生成 B 的证据。

<!--
Notice how we now have given the same reading for programs and for proofs. They
are both ways of manipulating and transforming evidence. In fact, take a close
look at the types for `pair`, `fst`, and `snd` compared to the logical formulas
that describe valid patterns of reasoning:
-->

注意，我们现在已经为程序和证明赋予了相同的读法。它们都是操作和转换证据的
方式。事实上，仔细对比 `pair`、`fst` 和 `snd` 的类型与描述有效推理模式的逻辑
公式：

```text
val pair : 'a -> 'b -> 'a * 'b         A -> B -> A /\ B
val fst : 'a * 'b -> 'a                A /\ B -> A
val snd : 'a * 'b -> 'b                A /\ B -> B
```

<!--
If you replace `'a` with A, and `'b` with B, and `*` with `/\`, **the types of
the programs are identical to the formulas!**
-->

如果你把 `'a` 替换为 A，`'b` 替换为 B，`*` 替换为 `/\`，**程序的类型与这些
公式完全相同！**

<!--
## The Correspondence
-->

## 对应关系

<!--
What we have just discovered is that computing with evidence corresponds to
constructing valid logical proofs. This correspondence is not just an accident
that occurs with these three specific programs. Rather, it is a deep phenomenon
that links the fields of programming and logic. Aspects of it have been
discovered by many people working in many areas. So, it goes by many names. One
common name is *the Curry-Howard correspondence*, named for logicians Haskell
Curry (for whom the functional programming language Haskell is named) and
William Howard. This correspondence links ideas from programming to ideas from
logic:
-->

我们刚刚发现的是：用证据进行计算对应于构造有效的逻辑证明。这种对应关系并不
只是在这三个特定程序中偶然出现的巧合。相反，它是一个将编程和逻辑两个领域
联系起来的深刻现象。它的各个方面已被许多领域的研究者先后发现，因此它有很多
名字。一个常见的名字是【柯里-霍华德对应|Curry-Howard Correspondence】，以
逻辑学家 Haskell Curry（函数式编程语言 Haskell 也是以他命名的）和
William Howard 命名。这种对应关系将编程中的概念与逻辑中的概念联系起来：

<!--
- Types correspond to logical formulas (aka *propositions*).
- Programs correspond to logical proofs.
- Evaluation corresponds to simplification of proofs.
-->

- 类型对应于逻辑公式（亦称【命题|Proposition】）。
- 程序对应于逻辑证明。
- 求值对应于证明的化简。

<!--
We've already seen the first two of those correspondences. The types of our
three little programs corresponded to formulas, and the programs themselves
corresponded to the reasoning done in proofs involving conjunctions. We haven't
seen the third yet; we will later.
-->

我们已经看到了前两种对应关系。我们那三个小程序的类型对应于公式，而程序本身
对应于涉及合取的证明中的推理。第三种我们还没有看到，稍后会介绍。

<!--
Let's dig into each of the correspondences to appreciate them more fully.
-->

让我们深入探究每一种对应关系，以便更充分地领会它们。

<!--
## Types Correspond to Propositions
-->

## 类型对应于命题

<!--
In *propositional logic*, formulas are created with atomic propositions,
negation, conjunction, disjunction, and implication. The following BNF describes
propositional logic formulas:
-->

在【命题逻辑|Propositional Logic】中，公式由原子命题、否定、合取、析取和
蕴含构造而成。下面的 BNF 描述了命题逻辑公式：

```text
p ::= atom
    | ~ p      (* negation *)
    | p /\ p   (* conjunction *)
    | p \/ p   (* disjunction *)
    | p -> p   (* implication *)

atom ::= <identifiers>
```

<!--
For example, `raining /\ snowing /\ cold` is a proposition stating that it is
simultaneously raining and snowing and cold (a weather condition known as
[*Ithacating*][ithacating]). An atomic proposition might hold of the world, or
not. There are two distinguished atomic propositions, written `true` and
`false`, which are always hold and never hold, respectively.
-->

例如，`raining /\ snowing /\ cold` 是一个命题，表示同时下雨、下雪并且寒冷
（一种被称为[伊萨卡式天气][ithacating]的天气状况）。一个原子命题在现实世界中
可能成立，也可能不成立。有两个特殊的原子命题，写作 `true` 和 `false`，它们
分别总是成立和从不成立。

[ithacating]: https://www.urbandictionary.com/define.php?term=Ithacating

<!--
All these *connectives* (so-called because they connect formulas together) have
correspondences in the types of functional programs.
-->

所有这些【连接词|Connective】（之所以这样称呼，是因为它们将公式连接在一起）
在函数式程序的类型中都有对应物。

<!--
**Conjunction.** We have already seen that the `/\` connective corresponds to
the `*` type constructor. Proposition `A /\ B` asserts the truth of both `A` and
`B`. An OCaml value of type `a * b` contains values both of type `a` and `b`.
Both `/\` and `*` thus correspond to the idea of pairing or products.
-->

**合取。** 我们已经看到，`/\` 连接词对应于 `*` 类型构造子。命题 `A /\ B`
断言 `A` 和 `B` 同时为真。一个类型为 `a * b` 的 OCaml 值同时包含类型为 `a`
和 `b` 的值。因此，`/\` 和 `*` 都对应于配对或积的概念。

<!--
**Implication.** The implication connective `->` corresponds to the function
type constructor `->`. Proposition `A -> B` asserts that if you can show that
`A` holds, then you can show that `B` holds. In other words, by assuming `A`,
you can conclude `B`. In a sense, that means you can transform `A` into `B`. An
OCaml value of type `a -> b` expresses that idea even more clearly. Such a value
is a function that transforms a value of type `a` into a value of type `b`.
Thus, if you can show that `a` is inhabited (by exhibiting a value of that
type), you can show that `b` is inhabited (by applying the function of type
`a -> b` to it). So, `->` corresponds to the idea of transformation.
-->

**蕴含。** 蕴含连接词 `->` 对应于函数类型构造子 `->`。命题 `A -> B` 断言：
如果你能证明 `A` 成立，那么你就能证明 `B` 成立。换句话说，通过假设 `A`，你可以
得出 `B` 的结论。从某种意义上说，这意味着你可以把 `A` 转换为 `B`。类型为
`a -> b` 的 OCaml 值更清楚地表达了这一想法。这样的值是一个将类型为 `a` 的值
转换为类型为 `b` 的值的函数。因此，如果你能证明 `a` 是有居民的（通过展示该类型
的一个值），你就能证明 `b` 是有居民的（通过将类型为 `a -> b` 的函数应用于它）。
所以，`->` 对应于转换的概念。

<!--
**Disjunction.** The disjunction connective `\/` corresponds to something a
little more difficult to express concisely in OCaml. Proposition `A \/ B`
asserts that either you can show `A` holds or `B` holds. Let's strengthen that
to further assert that in addition to showing *one* of them holds, you have to
specify *which one* you are showing. Why would that matter?
-->

**析取。** 析取连接词 `\/` 在 OCaml 中对应的东西稍微难以简明地表达。命题
`A \/ B` 断言你要么能证明 `A` 成立，要么能证明 `B` 成立。让我们强化这一说法，
进一步断言除了证明其中**一个**成立外，你还必须指明你证明的是**哪一个**。
为什么这很重要呢？

<!--
Suppose we were working on a proof of the *twin prime conjecture*, an unsolved
problem that states there are infinitely many twin primes (primes of the form
$n$ and $n+2$, such as 3 and 5, or 5 and 7). Let the atomic proposition `TP`
denote that there are infinitely many twin primes. Then the proposition
`TP \/ ~ TP` seems reasonable: either there are infinitely many twin primes, or
there aren't. We wouldn't even have to figure out how to prove the conjecture!
But if we strengthen the meaning of `\/` to be that we have to state *which one*
of the sides, left or right, holds, then we would either have to give a proof or
disproof of the conjecture. No one knows how to do that currently. So we could
not prove `TP \/ ~ TP`.
-->

假设我们正在尝试证明【孪生素数猜想|Twin Prime Conjecture】，这是一个尚未解决
的问题，它声称存在无穷多对孪生素数（形如 $n$ 和 $n+2$ 的素数，例如 3 和 5，
或者 5 和 7）。让原子命题 `TP` 表示存在无穷多对孪生素数。那么命题 `TP \/ ~ TP`
看起来很合理：要么存在无穷多对孪生素数，要么不存在。我们甚至不必搞清楚如何
证明这个猜想！但是，如果我们强化 `\/` 的含义，要求我们必须指明左边还是右边
**哪一个**成立，那么我们就必须要么给出该猜想的证明，要么给出反证。目前没有
人知道如何做到这一点。因此我们无法证明 `TP \/ ~ TP`。

<!--
Henceforth we will use `\/` in that stronger sense of having to identify whether
we are giving a proof of the left or the right side proposition. Thus, we can't
necessarily conclude `p \/ ~ p` for any proposition `p`: it will matter whether
we can prove `p` or `~ p` on their own. Technically, this makes our
propositional logic *constructive* rather than *classical*. In constructive
logic we must construct the proof of the individual propositions. Classical
logic (the traditional way `\/` is understood) does not require that.
-->

从今以后，我们将在这种更强的意义上使用 `\/`，即必须指明我们给出的是左边还是
右边命题的证明。因此，对于任意命题 `p`，我们不一定能得出 `p \/ ~ p`：关键
在于我们是否能单独证明 `p` 或 `~ p`。从技术上讲，这使得我们的命题逻辑成为
【构造性|Constructive】的而非【经典|Classical】的。在构造性逻辑中，我们必须
构造出各个命题的证明。经典逻辑（对 `\/` 的传统理解方式）则不要求这一点。

<!--
Returning to the correspondence between disjunction and variants, consider this
variant type:
-->

回到析取与变体之间的对应关系，考虑下面这个变体类型：

```{code-cell} ocaml
type ('a, 'b) disj = Left of 'a | Right of 'b
```

<!--
A value `v` of that type is either `Left a`, where `a : 'a`; or `Right b`, where
`b : 'b`. That is, `v` identifies (i) whether it is tagged with the left
constructor or the right constructor, and (ii) carries within it exactly one
sub-value of type either `'a` or `'b`&mdash;not two subvalues of both types,
which is what `'a * 'b` would be.
-->

该类型的值 `v` 要么是 `Left a`（其中 `a : 'a`），要么是 `Right b`（其中
`b : 'b`）。也就是说，`v`（i）指明了它是用左构造子还是右构造子标记的，并且
（ii）内部恰好携带一个类型为 `'a` 或 `'b` 的子值——而非同时携带两个类型的
子值（那是 `'a * 'b` 的情况）。

<!--
Thus, the (constructive) disjunction connective `\/` corresponds to the `disj`
type constructor. Proposition `A \/ B` asserts that either `A` or `B` holds as
well as which one, left or right, it is. An OCaml value of type `('a, 'b) disj`
similarly contains a value of type either `'a` or `'b` as well as identifying
(with the `Left` or `Right` constructor) which one it is. Both `\/` and `disj`
therefore correspond to the idea of unions.
-->

因此，（构造性）析取连接词 `\/` 对应于 `disj` 类型构造子。命题 `A \/ B`
断言 `A` 或 `B` 成立，并且指明是左边还是右边。类型为 `('a, 'b) disj` 的 OCaml
值同样包含一个类型为 `'a` 或 `'b` 的值，并且（通过 `Left` 或 `Right` 构造子）
指明是哪一个。因此，`\/` 和 `disj` 都对应于并集的概念。

<!--
**Truth and Falsity** The atomic proposition `true` is the only proposition that
is guaranteed to always hold. There are many types in OCaml that are always
inhabited, but the simplest of all of them is `unit`: there is one value `()` of
type `unit`. So the proposition `true` (best) corresponds to the type `unit`.
-->

**真与假。** 原子命题 `true` 是唯一保证总是成立的命题。OCaml 中有很多总是有
居民的类型，但其中最简单的是 `unit`：`unit` 类型只有一个值 `()`。因此，命题
`true`（最恰当地）对应于 `unit` 类型。

<!--
Likewise, the atomic proposition `false` is the only proposition that is
guaranteed to never hold. That corresponds to the `empty` type we introduced
earlier, which has no constructors. (Other names for that type could include
`zero` or `void`, but we'll stick with `empty`.)
-->

同样，原子命题 `false` 是唯一保证从不成立的命题。这对应于我们前面介绍的
`empty` 类型，它没有构造子。（该类型的其他名称可能包括 `zero` 或 `void`，但
我们还是坚持使用 `empty`。）

<!--
There is a subtlety with `empty` that we should address. The type has no
constructors, but it is nonetheless possible to write expressions that have type
`empty`. Here is one way:
-->

关于 `empty` 有一个微妙之处需要我们说明。这个类型没有构造子，但我们仍然可以
写出类型为 `empty` 的表达式。下面是一种方法：

```{code-cell} ocaml
let rec loop x = loop x
```

<!--
Now if you enter this code in utop you will get no response:
-->

现在，如果你在 utop 中输入这段代码，你将得不到任何响应：

```ocaml
let e : empty = loop ()
```

<!--
That expression type checks successfully, then enters an infinite loop. So,
there is never any value of type `empty` that is produced, even though the
expression has that type.
-->

这个表达式成功通过了类型检查，然后进入了死循环。因此，尽管该表达式具有
`empty` 类型，但它永远不会产生任何 `empty` 类型的值。

<!--
Here is another way:
-->

下面是另一种方法：

```{code-cell} ocaml
:tags: ["raises-exception"]
let e : empty = failwith ""
```

<!--
Again, the expression type checks, but it never produces an actual value of type
`empty`. Instead, this time an exception is produced.
-->

同样，这个表达式通过了类型检查，但它永远不会产生 `empty` 类型的实际值。相反，
这一次产生了一个异常。

<!--
So the type `empty` is not inhabited, even though there are some expressions of
that type. But, **if we require programs to be total**, we can rule out those
expressions. That means eliminating programs that raise exceptions or go into an
infinite loop. We did in fact make that requirement when we started discussing
formal methods, and we will continue to assume it.
-->

所以，尽管存在一些类型为 `empty` 的表达式，`empty` 类型仍然不是有居民的。
但是，**如果我们要求程序是全函数的**，我们就可以排除那些表达式。这意味着
消除引发异常或进入死循环的程序。事实上，当我们开始讨论形式化方法时就提出了
这一要求，并且我们将继续做这一假设。

<!--
**Negation.** This connective is the trickiest. Let's consider negation to
actually be syntactic sugar. In particular, let's say that the propositional
formula `~ p` actually means this formula instead: `p -> false`. Why? The
formula `~ p` should mean that `p` does not hold. So if `p` *did* hold, then it
would lead to a contradiction. Thus, given `p`, we could conclude `false`. This
is the standard way of understanding negation in constructive logic.
-->

**否定。** 这个连接词是最棘手的。让我们把否定实际上看作一种语法糖。具体来说，
假设命题公式 `~ p` 实际上表示 `p -> false`。为什么呢？公式 `~ p` 应该表示
`p` 不成立。因此，如果 `p` **确实**成立，那就会导致矛盾。于是，给定 `p`，我们
就能得出 `false`。这是构造性逻辑中理解否定的标准方式。

<!--
Given that syntactic sugar, `~ p` therefore corresponds to a function type whose
return type is `empty`. Such a function could never actually return. Given our
ongoing assumption that programs are total, that must mean it's impossible to
even call that function. So, it must be impossible to construct a value of the
function's input type. Negation therefore corresponds to the idea of
impossibility, or contradiction.
-->

有了这种语法糖，`~ p` 就对应于返回类型为 `empty` 的函数类型。这样的函数永远
不可能真正返回。基于我们一直假设程序是全函数的，这必然意味着我们甚至不可能
调用该函数。因此，不可能构造出该函数输入类型的值。所以，否定对应于不可能或
矛盾的概念。

<!--
**Propositions as types.** We have now created the following correspondence that
enables us to read propositions as types:
-->

**命题即类型。** 我们现在已经建立了以下对应关系，使我们能够把命题读作类型：

- `/\` and `*`
- `->` and `->`
- `\/` and `disj`
- `true` and `unit`
- `false` and `empty`
- `~` and `... -> false`

<!--
But that is only the first level of the Curry-Howard correspondence. It goes
deeper...
-->

但这仅仅是柯里-霍华德对应的第一层。它还有更深层的含义……

<!--
## Programs Correspond to Proofs
-->

## 程序对应于证明

<!--
We have seen that programs and proofs are both ways to manipulate and transform
evidence. In fact, every program **is** a proof that the type of the program is
inhabited, since the type checker must verify that the program is well-typed.
-->

我们已经看到，程序和证明都是操作和转换证据的方式。事实上，每个程序**就是**
其类型有居民的一个证明，因为类型检查器必须验证程序是良类型的。

<!--
The details of type checking, though, lead to an even more compelling
correspondence between programs and proofs. Let's restrict our attention to
programs and proofs involving just conjunction and implication, or equivalently,
pairs and functions. (The other propositional connectives could be included as
well, but require additional work.)
-->

不过，类型检查的细节揭示了程序与证明之间更加令人信服的对应关系。让我们将
注意力限制在仅涉及合取和蕴含（或等价地，偶对和函数）的程序和证明上。（其他
命题连接词也可以包含进来，但需要额外的工作。）

<!--
**Type checking rules.** For type checking, we gave many *rules* to define when
a program is well-typed. Here are rules for variables, functions, and pairs:
-->

**类型检查规则。** 对于类型检查，我们给出了许多【规则|Rule】来定义程序何时是
良类型的。以下是变量、函数和偶对的规则：

```text
{x : t, ...} |- x : t
```

<!--
A variable has whatever type the environment says it has.
-->

变量的类型就是环境所声明的类型。

```text
env |- fun x -> e : t -> t'
if env[x -> t] |- e : t'
```

<!--
An anonymous function `fun x -> e` has type `t -> t'` if `e` has type `t'` in a
static environment extended to bind `x` to type `t`.
-->

如果在扩展了 `x` 绑定到类型 `t` 的静态环境中 `e` 具有类型 `t'`，那么匿名函数
`fun x -> e` 具有类型 `t -> t'`。

```text
env |- e1 e2 : t'
if env |- e1 : t -> t'
and env |- e2 : t
```

<!--
An application `e1 e2` has type `t'` if `e1` has type `t -> t'` and `e2` has
type `t`.
-->

如果 `e1` 具有类型 `t -> t'` 且 `e2` 具有类型 `t`，那么函数应用 `e1 e2` 具有
类型 `t'`。

```text
env |- (e1, e2) : t1 * t2
if env |- e1 : t1
and env |- e2 : t2
```

<!--
The pair `(e1, e2)` has type `t1 * t2` if `e1` has type `t1` and `e2` has
type `t2`.
-->

如果 `e1` 具有类型 `t1` 且 `e2` 具有类型 `t2`，那么偶对 `(e1, e2)` 具有类型
`t1 * t2`。

```text
env |- fst e : t1
if env |- e : t1 * t2

env |- snd e : t2
if env |- e : t1 * t2
```

<!--
If `e` has type `t1 * t2`, then `fst e` has type `t1`, and `snd e` has type
`t2`.
-->

如果 `e` 具有类型 `t1 * t2`，那么 `fst e` 具有类型 `t1`，`snd e` 具有类型
`t2`。

<!--
**Proof trees.** Another way of expressing those rules would be to draw *proof
trees* that show the recursive application of rules. Here are those proof trees:
-->

**证明树。** 表达这些规则的另一种方法是画出展示规则递归应用的
【证明树|Proof Tree】。以下是这些证明树：

```text

---------------------
{x : t, ...} |- x : t


   env[x -> t1] |- e2 : t2
-----------------------------
env |- fun x -> e2 : t1 -> t2


env |- fun x -> e2 : t1 -> t2        env |- e1 : t1
---------------------------------------------------
          env |- (fun x -> e2) e1 : t2


env |- e1 : t1         env |- e2 : t2
-------------------------------------
     env |- (e1, e2) : t1 * t2


env |- e : t1 * t2
------------------
env |- fst e : t1


env |- e : t1 * t2
------------------
env |- snd e : t2
```

<!--
**Proof trees, logically.** Let's rewrite each of those proof trees to eliminate
the programs, leaving only the types. At the same time, let's use the
propositions-as-types correspondence to re-write the types as propositions:
-->

**逻辑视角下的证明树。** 让我们重写每一棵证明树，去掉程序，只保留类型。同时，
利用命题即类型的对应关系，把类型重写为命题：

```text

-----------
env, p |- p


 env, p1 |- p2
---------------
env |- p1 -> p2


env |- p1 -> p2     env |- p1
-----------------------------
        env |- p2


env |- p1      env |- p2
------------------------
    env |- p1 /\ p2


env |- p1 /\ p2
---------------
   env |- p1


env |- p1 /\ p2
---------------
   env |- p2
```

<!--
Each rule can now be read as a valid form of logical reasoning. Whenever we
write `env |- t`, it means that "from the assumptions in `env`, we can conclude
`p` holds". A rule, as usual, means that from all the premisses above the line,
the conclusion below the line holds.
-->

现在，每条规则都可以被读作一种有效的逻辑推理形式。每当我们写下 `env |- t`，
它的意思是「从 `env` 中的假设，我们可以得出 `p` 成立」。和往常一样，一条规则
意味着由横线上方的所有前提，可以得出横线下方的结论成立。

<!--
**Proofs and programs.** Now consider the following proof tree, showing the
derivation of the type of a program:
-->

**证明与程序。** 现在考虑下面这棵证明树，它展示了一个程序类型的推导过程：

```text
------------------------           ------------------------
{p : a * b} |- p : a * b           {p : a * b} |- p : a * b
------------------------           ------------------------
{p : a * b} |- snd p : b           {p : a * b} |- fst p : a
-----------------------------------------------------------
        {p : a * b} |- (snd p, fst p) : b * a
     ----------------------------------------------
     {} |- fun p -> (snd p, fst p) : a * b -> b * a
```

<!--
That program shows that you can swap the components of a pair, thus
swapping the types involved.
-->

这个程序表明你可以交换偶对的分量，从而交换所涉及的类型。

<!--
If we erase the program, leaving only the types, and re-write those
as propositions, we get this proof tree:
-->

如果我们擦除程序，只保留类型，并将它们重写为命题，我们就会得到这棵证明树：

```text
----------------           ----------------
a /\ b |- a /\ b           a /\ b |- a /\ b
----------------           ----------------
  a /\ b |- b                a /\ b |- a
-------------------------------------------
              a /\ b |- b /\ a
           ----------------------
           {} |- a /\ b -> b /\ a
```

<!--
And that is a valid proof tree for propositional logic. It shows that you can
swap the sides of a conjunction.
-->

这就是一棵有效的命题逻辑证明树。它表明你可以交换合取的两边。

<!--
What we see from those two proof trees is: **a program is a proof**. A
well-typed program corresponds to the proof of a logical proposition. It shows
how to compute with evidence, in this case transforming a proof of `a /\ b` into
a proof of `b /\ a`.
-->

我们从这两棵证明树中看到的是：**程序即证明**。一个良类型的程序对应于一个逻辑
命题的证明。它展示了如何用证据进行计算，在这个例子中，它将 `a /\ b` 的证明
转换为 `b /\ a` 的证明。

<!--
**Programs are proofs.** We have now created the following correspondence that
enables us to read programs as proofs:
-->

**程序即证明。** 我们现在已经建立了以下对应关系，使我们能够把程序读作证明：

<!--
- A program `e : t` corresponds to a proof of the logical formula to which `t`
  itself corresponds.
- The proof tree of `|- t` corresponds to the proof tree of `{} |- e : t`.
- The proof rules for typing a program correspond to the rules for proving a
  proposition.
-->

- 程序 `e : t` 对应于 `t` 所对应的那个逻辑公式的证明。
- `|- t` 的证明树对应于 `{} |- e : t` 的证明树。
- 为程序确定类型的证明规则对应于证明命题的规则。

<!--
But that is only the second level of the Curry-Howard correspondence. It goes
deeper...
-->

但这仅仅是柯里-霍华德对应的第二层。它还有更深层的含义……

<!--
## Evaluation Corresponds to Simplification
-->

## 求值对应于化简

<!--
We will treat this part of the correspondence only briefly. Consider the
following program:
-->

我们只简要讨论这一部分的对应关系。考虑以下程序：

```ocaml
fst (a, b)
```

<!--
That program would of course evaluate to `a`.
-->

这个程序当然会求值为 `a`。

<!--
Next, consider the typing derivation of that program.  The variables `a` and
`b` must be bound to some types in the static environment for the program
to type check.
-->

接下来，考虑该程序的类型推导。为了使程序通过类型检查，变量 `a` 和 `b` 必须
在静态环境中绑定到某些类型。

```text
------------------------         -------------------------
{a : t, b : t'} |- a : t         {a : t, b : t'} |- b : t'
----------------------------------------------------------
         {a : t, b : t'} |- (a, b) : t * t'
         ----------------------------------
         {a : t, b : t'} |- fst (a, b) : t
```

<!--
Erasing that proof tree to just the propositions, per the proofs-as-programs
correspondence, we get this proof tree:
-->

根据证明即程序的对应关系，将该证明树擦除为只剩命题，我们得到这棵证明树：

```text
-----------            -----------
t, t' |-  t            t, t' |- t'
----------------------------------
         t, t' |- t /\ t'
         ----------------
            t, t' |- t
```

<!--
However, there is a much simpler proof tree with the same conclusion:
-->

然而，有一棵结论相同但简单得多的证明树：

```text
----------
t, t' |- t
```

<!--
In other words, we don't need the detour through proving `t /\ t'` to prove `t`,
if `t` is already an assumption. We can instead just directly conclude `t`.
-->

换句话说，如果 `t` 已经是一个假设，我们就不需要绕道先证明 `t /\ t'` 再来证明
`t`。我们可以直接得出结论 `t`。

<!--
Likewise, there is a simpler typing derivation corresponding to that same
simpler proof:
-->

同样，对应于同一份更简单证明，也存在一个更简单的类型推导：

```text
------------------------
{a : t, b : t'} |- a : t
```

<!--
Note that typing derivation is for the program `a`, which is exactly what the
bigger program `fst (a, b)` evaluates to.
-->

注意，这个类型推导是针对程序 `a` 的，而这正是较大的程序 `fst (a, b)` 求值后
的结果。

<!--
Thus, evaluation of the program causes the proof tree to simplify, and the
simplified proof tree is actually (through the proofs-as programs
correspondence) a simpler proof of the same proposition. **Evaluation therefore
corresponds to proof simplification.** And that is the final level of the
Curry-Howard correspondence.
-->

因此，程序的求值会导致证明树化简，而化简后的证明树实际上（通过证明即程序的
对应关系）是同一命题的更简单证明。**因此，求值对应于证明化简。** 这就是
柯里-霍华德对应的最后一层。

<!--
## What It All Means
-->

## 这意味着什么

<!--
Logic is a fundamental aspect of human inquiry.  It guides us in reasoning about
the world, in drawing valid inferences, in deducing what must be true vs. what
must be false.  Training in logic and argumentation&mdash;in various fields and
disciplines&mdash;is one of the most important parts of a higher education.
-->

逻辑是人类探索的基本方面。它指导我们推理世界，做出有效推断，演绎什么是必然
为真、什么是必然为假。在各个领域和学科中，逻辑与论证的训练都是高等教育中
最重要的部分之一。

<!--
The Curry-Howard correspondence shows that logic and computation are
fundamentally linked in a deep and maybe even mysterious way. The basic building
blocks of logic (propositions, proofs) turn out to correspond to the basic
building blocks of computation (types, functional programs). Computation itself,
the evaluation or simplification of expressions, turns out to correspond to
simplification of proofs. The very task that computers do therefore is the same
task that humans do in trying to present a proof in the best possible way.
-->

柯里-霍华德对应表明，逻辑与计算在根本上以一种深刻甚至神秘的方式联系在一起。
逻辑的基本构建块（命题、证明）竟然对应于计算的基本构建块（类型、函数式程序）。
计算本身——表达式的求值或化简——竟然对应于证明的化简。因此，计算机所做的
任务，与人类试图以最佳方式呈现证明时所做的任务是完全相同的。

<!--
Computation is thus intrinsically linked to reasoning. And functional
programming is a fundamental part of human inquiry.
-->

因此，计算与推理有着内在的联系。而函数式编程是人类探索的基本组成部分。

<!--
Could there *be* a better reason to study functional programming?
-->

难道**还会有**比这更好的学习函数式编程的理由吗？

[pat]: http://homepages.inf.ed.ac.uk/wadler/papers/propositions-as-types/propositions-as-types.pdf
[pat-lambda-days]: https://www.youtube.com/watch?v=aeRVdYN6fE8

<!--
## Exercises
-->

## 练习

{{ solutions }}

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "propositions as types")}}

<!--
For each of the following propositions, write its corresponding type
in OCaml.
-->

对于以下每个命题，写出其在 OCaml 中对应的类型。

- `true -> p`
- `p /\ (q /\ r)`
- `(p \/ q) \/ r`
- `false -> p`

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "programs as proofs")}}

<!--
For each of the following propositions, determine its corresponding type in
OCaml, then write an OCaml `let` definition to give a program of that type. Your
program proves that the type is *inhabited*, which means there is a value of
that type. It also proves the proposition holds.
-->

对于以下每个命题，确定其在 OCaml 中对应的类型，然后编写一个 OCaml `let` 定义
来给出该类型的一个程序。你的程序证明了该类型是【有居民的|Inhabited】，这意味着
存在该类型的值。它同时也证明了该命题成立。

- `p /\ q -> q /\ p`
- `p \/ q -> q \/ p`

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "evaluation as simplification")}}

<!--
Consider the following OCaml program:
-->

考虑以下 OCaml 程序：

```ocaml
let f x = snd ((fun x -> x, x) (fst x))
```

<!--
- What is the type of that program?
- What is the proposition corresponding to that type?
- How would `f (1,2)` evaluate in the small-step semantics?
- What simplified implementation of `f` does that evaluation suggest? (or
  perhaps there are several, though one is probably the simplest?)
- Does your simplified `f` still have the same type as the original? (It
  should.)
-->

- 该程序的类型是什么？
- 对应于该类型的命题是什么？
- `f (1,2)` 在小步语义中会如何求值？
- 该求值过程提示了 `f` 的哪种简化实现？（或者可能有几种，但其中一种可能最简单？）
- 你简化后的 `f` 是否仍然与原始版本具有相同的类型？（它应该相同。）

<!--
Your simplified `f` and the original `f` are both proofs of the same
proposition, but evaluation has helped you to produce a simpler proof.
-->

你简化后的 `f` 和原始的 `f` 都是同一个命题的证明，但求值帮助你生成了一个更
简单的证明。
