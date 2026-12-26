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
# Structural Induction
-->

# 结构归纳

<!--
So far we've proved the correctness of recursive functions on natural numbers.
We can do correctness proofs about recursive functions on variant types, too.
That requires us to figure out how induction works on variants. We'll do that,
next, starting with a variant type for representing natural numbers, then
generalizing to lists, trees, and other variants. This inductive proof technique
is sometimes known as *structural induction* instead of *mathematical
induction*. But that's just a piece of vocabulary; don't get hung up on it. The
core idea is completely the same.
-->

到目前为止，我们已经证明了自然数上递归函数的正确性。我们也可以对变体类型上的递归
函数进行正确性证明。这需要我们弄清楚归纳在变体上是如何工作的。接下来我们将做到
这一点，先从表示自然数的变体类型开始，然后推广到列表、树和其他变体。这种归纳证明
技术有时被称为【结构归纳|Structural Induction】而非【数学归纳|Mathematical Induction】。
但这只是个词汇差异；不要纠结于此。核心思想完全相同。

<!--
## Induction on Naturals
-->

## 自然数上的归纳

{{ video_embed | replace("%%VID%%", "Lkb-eTUrHTs")}}

<!--
We used OCaml's `int` type as a representation of the naturals. Of course, that
type is somewhat of a mismatch: negative `int` values don't represent naturals,
and there is an upper bound to what natural numbers we can represent with `int`.
-->

我们使用 OCaml 的 `int` 类型作为自然数的表示。当然，这种类型有点不太匹配：负的
`int` 值不表示自然数，而且我们能用 `int` 表示的自然数有一个上限。

<!--
Let's fix those problems by defining our own variant to represent natural
numbers:
-->

让我们通过定义自己的变体来表示自然数，从而解决这些问题：

```{code-cell} ocaml
type nat = Z | S of nat
```

<!--
The constructor `Z` represents zero; and the constructor `S` represents the
successor of another natural number. So,
-->

构造子 `Z` 表示零；构造子 `S` 表示另一个自然数的后继。因此：

<!--
- 0 is represented by `Z`,
- 1 by `S Z`,
- 2 by `S (S Z)`,
- 3 by `S (S (S Z))`,
-->

- 0 由 `Z` 表示，
- 1 由 `S Z` 表示，
- 2 由 `S (S Z)` 表示，
- 3 由 `S (S (S Z))` 表示，

<!--
and so forth. This variant is thus a *unary* (as opposed to binary or decimal)
representation of the natural numbers: the number of times `S` occurs in a value
`n : nat` is the natural number that `n` represents.
-->

以此类推。因此，这个变体是自然数的【一元|Unary】（与二进制或十进制相对）表示：在值
`n : nat` 中 `S` 出现的次数就是 `n` 所表示的自然数。

<!--
We can define addition on natural numbers with the following function:
-->

我们可以用下面的函数定义自然数上的加法：

```{code-cell} ocaml
let rec plus a b =
  match a with
  | Z -> b
  | S k -> S (plus k b)
```

<!--
Immediately we can prove the following rather trivial claim:
-->

我们立即可以证明以下相当平凡的断言：

```text
Claim:  plus Z n = n

Proof:

  plus Z n
=   { evaluation }
  n

QED
```

<!--
But suppose we want to prove this also trivial-seeming claim:
-->

但假设我们想证明下面这个看起来同样平凡的断言：

```text
Claim:  plus n Z = n

Proof:

  plus n Z
=
  ???
```

<!--
We can't just evaluate `plus n Z`, because `plus` matches against its first
argument, not second. One possibility would be to do a case analysis: what if
`n` is `Z`, vs. `S k` for some `k`? Let's attempt that.
-->

我们不能直接求值 `plus n Z`，因为 `plus` 匹配的是它的第一个参数而非第二个。一种
可能性是进行情况分析：如果 `n` 是 `Z`，或者对于某个 `k` 它是 `S k`，会怎样？让我们
试一下。

```text
Proof:

By case analysis on n, which must be either Z or S k.

Case:  n = Z

  plus Z Z
=   { evaluation }
  Z

Case:  n = S k

  plus (S k) Z
=   { evaluation }
  S (plus k Z)
=
  ???
```

<!--
We are again stuck, and for the same reason: once more `plus` can't be evaluated
any further.
-->

我们又卡住了，原因相同：`plus` 再次无法进一步求值。

<!--
When you find yourself needing to solve the same subproblem in programming, you
use recursion. When it happens in a proof, you use induction!
-->

当你在编程中发现自己需要解决相同的子问题时，你使用递归。当这发生在证明中时，你使用
归纳！

<!--
We'll need an induction principle for `nat`. Here it is:
-->

我们需要 `nat` 的归纳原理。如下：

```text
forall properties P,
  if P(Z),
  and if forall k, P(k) implies P(S k),
  then forall n, P(n)
```

<!--
Compare that to the induction principle we used for natural numbers before,
when we were using `int` in place of natural numbers:
-->

将其与我们之前用 `int` 代替自然数时使用的自然数归纳原理进行比较：

```text
forall properties P,
  if P(0),
  and if forall k, P(k) implies P(k + 1),
  then forall n, P(n)
```

<!--
There's no essential difference between the two: we just use `Z` in place of
`0`, and `S k` in place of `k + 1`.
-->

两者之间没有本质区别：我们只是用 `Z` 代替了 `0`，用 `S k` 代替了 `k + 1`。

<!--
Using that induction principle, we can carry out the proof:
-->

使用该归纳原理，我们可以完成证明：

```text
Claim:  plus n Z = n

Proof: by induction on n.
P(n) = plus n Z = n

Base case: n = Z
Show: plus Z Z = Z

  plus Z Z
=   { evaluation }
  Z

Inductive case: n = S k
IH: plus k Z = k
Show: plus (S k) Z = S k

  plus (S k) Z
=   { evaluation }
  S (plus k Z)
=   { IH }
  S k

QED
```

<!--
## Induction on Lists
-->

## 列表上的归纳

{{ video_embed | replace("%%VID%%", "Xo3rW_dTqEg")}}

<!--
It turns out that natural numbers and lists are quite similar, when viewed
as data types.  Here are the definitions of both, aligned for comparison:
-->

事实证明，当作为数据类型来看待时，自然数和列表非常相似。以下是两者的定义，对齐以便
比较：

```ocaml
type    nat  = Z  | S      of nat
type 'a list = [] | ( :: ) of 'a * 'a list
```

<!--
Both types have a constructor representing a concept of "nothing". Both types
also have a constructor representing "one more" than another value of the type:
`S n` is one more than `n`, and `h :: t` is a list with one more element than
`t`.
-->

两种类型都有一个表示「无」这一概念的构造子。两种类型也都有一个表示比该类型的另一个
值「多一个」的构造子：`S n` 比 `n` 多一，而 `h :: t` 是比 `t` 多一个元素的列表。

<!--
The induction principle for lists is likewise quite similar to the induction
principle for natural numbers. Here is the principle for lists:
-->

列表的归纳原理与自然数的归纳原理同样非常相似。下面是列表的归纳原理：

```text
forall properties P,
  if P([]),
  and if forall h t, P(t) implies P(h :: t),
  then forall lst, P(lst)
```

<!--
An inductive proof for lists therefore has the following structure:
-->

因此，列表的归纳证明具有以下结构：

```text
Proof: by induction on lst.
P(lst) = ...

Base case: lst = []
Show: P([])

Inductive case: lst = h :: t
IH: P(t)
Show: P(h :: t)
```

<!--
Let's try an example of this kind of proof. Recall the definition of the append
operator:
-->

让我们试一个这种证明的例子。回想一下追加运算符的定义：

```{code-cell} ocaml
let rec append lst1 lst2 =
  match lst1 with
  | [] -> lst2
  | h :: t -> h :: append t lst2

let ( @ ) = append
```

<!--
We'll prove that append is associative.
-->

我们将证明追加操作满足结合律。

```text
Theorem: forall xs ys zs, xs @ (ys @ zs) = (xs @ ys) @ zs

Proof: by induction on xs.
P(xs) = forall ys zs, xs @ (ys @ zs) = (xs @ ys) @ zs

Base case: xs = []
Show: forall ys zs, [] @ (ys @ zs) = ([] @ ys) @ zs

  [] @ (ys @ zs)
=   { evaluation }
  ys @ zs
=   { evaluation }
  ([] @ ys) @ zs

Inductive case: xs = h :: t
IH: forall ys zs, t @ (ys @ zs) = (t @ ys) @ zs
Show: forall ys zs, (h :: t) @ (ys @ zs) = ((h :: t) @ ys) @ zs

  (h :: t) @ (ys @ zs)
=   { evaluation }
  h :: (t @ (ys @ zs))
=   { IH }
  h :: ((t @ ys) @ zs)

  ((h :: t) @ ys) @ zs
=   { evaluation of inner @ }
  (h :: (t @ ys)) @ zs
=   { evaluation of outer @ }
  h :: ((t @ ys) @ zs)

QED
```

{{ video_embed | replace("%%VID%%", "4B2jF2zHSCs")}}

<!--
## A Theorem about Folding
-->

## 关于折叠的定理

<!--
When we studied `List.fold_left` and `List.fold_right`, we discussed how they
sometimes compute the same function, but in general do not. For example,
-->

在学习 `List.fold_left` 和 `List.fold_right` 时，我们讨论了它们有时会计算相同的
函数，但通常不会。例如：

```
  List.fold_left ( + ) 0 [1; 2; 3]
= (((0 + 1) + 2) + 3
= 6
= 1 + (2 + (3 + 0))
= List.fold_right ( + ) [1; 2; 3] 0
```

<!--
but
-->

但是

```
  List.fold_left ( - ) 0 [1; 2; 3]
= (((0 - 1) - 2) - 3
= -6
<> 2
= 1 - (2 - (3 - 0))
= List.fold_right ( - ) [1; 2; 3] 0
```

<!--
Based on the equations above, it looks like the fact that `+` is commutative and
associative, whereas `-` is not, explains this difference between when the two
fold functions get the same answer. Let's prove it!
-->

根据上面的等式，看起来 `+` 满足交换律和结合律而 `-` 不满足这一事实，解释了这两个
折叠函数何时得到相同答案的差异。让我们来证明它！

<!--
First, recall the definitions of the fold functions:
-->

首先，回想一下折叠函数的定义：

```{code-cell} ocaml
let rec fold_left f acc lst =
  match lst with
  | [] -> acc
  | h :: t -> fold_left f (f acc h) t

let rec fold_right f lst acc =
  match lst with
  | [] -> acc
  | h :: t -> f h (fold_right f t acc)
```

<!--
Second, recall what it means for a function `f : 'a -> 'a` to be commutative and
associative:
-->

其次，回想一下函数 `f : 'a -> 'a` 满足交换律和结合律是什么意思：

```text
Commutative:  forall x y, f x y = f y x
Associative:  forall x y z, f x (f y z) = f (f x y) z
```

<!--
Those might look a little different than the normal formulations of those
properties, because we are using `f` as a prefix operator. If we were to write
`f` instead as an infix operator `op`, they would look more familiar:
-->

这些看起来可能与这些性质的常见表述略有不同，因为我们把 `f` 当作前缀运算符使用。
如果我们把 `f` 写成中缀运算符 `op`，它们看起来会更熟悉：

```text
Commutative:  forall x y, x op y = y op x
Associative:  forall x y z, x op (y op z) = (x op y) op z
```

<!--
When `f` is both commutative and associative we have this little interchange
lemma that lets us swap two arguments around:
-->

当 `f` 同时满足交换律和结合律时，我们有这个小交换引理，可以让我们交换两个参数：

```
Lemma (interchange): f x (f y z) = f y (f x z)

Proof:

  f x (f y z)
=   { associativity }
  f (f x y) z
=   { commutativity }
  f (f y x) z
=   { associativity }
  f y (f x z)

QED
```

<!--
Now we're ready to state and prove the theorem.
-->

现在我们准备好陈述并证明该定理了。

```text
Theorem: If f is commutative and associative, then
  forall lst acc,
    fold_left f acc lst = fold_right f lst acc.

Proof: by induction on lst.
P(lst) = forall acc,
  fold_left f acc lst = fold_right f lst acc

Base case: lst = []
Show: forall acc,
  fold_left f acc [] = fold_right f [] acc

  fold_left f acc []
=   { evaluation }
  acc
=   { evaluation }
  fold_right f [] acc

Inductive case: lst = h :: t
IH: forall acc,
  fold_left f acc t = fold_right f t acc
Show: forall acc,
  fold_left f acc (h :: t) = fold_right f (h :: t) acc

  fold_left f acc (h :: t)
=   { evaluation }
  fold_left f (f acc h) t
=   { IH with acc := f acc h }
  fold_right f t (f acc h)

  fold_right f (h :: t) acc
=   { evaluation }
  f h (fold_right f t acc)
```

<!--
Now, it might seem as though we are stuck: the left and right sides of the
equality we want to show have failed to "meet in the middle." But we're actually
in a similar situation to when we proved the correctness of `facti` earlier:
there's something (applying `f` to `h` and another argument) that we want to
push into the accumulator of that last line (so that we have `f acc h`).
-->

现在，我们似乎卡住了：我们要证明的等式的左侧和右侧未能「在中间汇合」。但实际上我们
处于与之前证明 `facti` 正确性时类似的境地：我们想把某些东西（将 `f` 应用于 `h` 和
另一个参数）推入最后一行的累加器中（以便得到 `f acc h`）。

<!--
Let's try proving that with its own lemma:
-->

让我们尝试用它自己的引理来证明这一点：

```text
Lemma: forall lst acc x,
  f x (fold_right f lst acc) = fold_right f lst (f acc x)

Proof: by induction on lst.
P(lst) = forall acc x,
  f x (fold_right f lst acc) = fold_right f lst (f acc x)

Base case: lst = []
Show: forall acc x,
  f x (fold_right f [] acc) = fold_right f [] (f acc x)

  f x (fold_right f [] acc)
=   { evaluation }
  f x acc

  fold_right f [] (f acc x)
=   { evaluation }
  f acc x
=   { commutativity of f }
  f x acc

Inductive case: lst = h :: t
IH: forall acc x,
  f x (fold_right f t acc) = fold_right f t (f acc x)
Show: forall acc x,
  f x (fold_right f (h :: t) acc) = fold_right f (h :: t) (f acc x)

  f x (fold_right f (h :: t) acc)
=  { evaluation }
  f x (f h (fold_right f t acc))
=  { interchange lemma }
  f h (f x (fold_right f t acc))
=  { IH }
  f h (fold_right f t (f acc x))

  fold_right f (h :: t) (f acc x)
=   { evaluation }
  f h (fold_right f t (f acc x))

QED
```

<!--
Now that the lemma is completed, we can resume the proof of the theorem. We'll
restart at the beginning of the inductive case:
-->

既然引理已经完成，我们可以继续定理的证明。我们从归纳情况的开头重新开始：

```text
Inductive case: lst = h :: t
IH: forall acc,
  fold_left f acc t = fold_right f t acc
Show: forall acc,
  fold_left f acc (h :: t) = fold_right f (h :: t) acc

  fold_left f acc (h :: t)
=   { evaluation }
  fold_left f (f acc h) t
=   { IH with acc := f acc h }
  fold_right f t (f acc h)

  fold_right f (h :: t) acc
=   { evaluation }
  f h (fold_right f t acc)
=   { lemma with x := h and lst := t }
  fold_right f t (f acc h)

QED
```

<!--
It took two inductions to prove the theorem, but we succeeded! Now we know that
the behavior we observed with `+` wasn't a fluke: any commutative and
associative operator causes `fold_left` and `fold_right` to get the same answer.
-->

虽然用了两次归纳才证明这个定理，但我们成功了！现在我们知道用 `+` 观察到的行为并非
侥幸：任何满足交换律和结合律的运算符都会使 `fold_left` 和 `fold_right` 得到相同的
答案。

<!--
## Induction on Trees
-->

## 树上的归纳

{{ video_embed | replace("%%VID%%", "UJyE8ylHFA0")}}

<!--
Lists and binary trees are similar when viewed as data types.  Here are the
definitions of both, aligned for comparison:
-->

作为数据类型来看待时，列表和二叉树非常相似。以下是两者的定义，对齐以便比较：

```{code-cell} ocaml
type 'a list = []   | ( :: ) of           'a * 'a list
type 'a tree = Leaf | Node   of 'a tree * 'a * 'a tree
```

<!--
Both have a constructor that represents "empty", and both have a constructor
that combines a value of type `'a` together with another instance of the
data type.  The only real difference is that `( :: )` takes just *one* list,
whereas `Node` takes *two* trees.
-->

两者都有一个表示「空」的构造子，并且都有一个将类型为 `'a` 的值与该数据类型的另一个
实例组合起来的构造子。唯一真正的区别是 `( :: )` 只接受**一个**列表，而 `Node` 接受
**两棵**树。

<!--
The induction principle for binary trees is therefore very similar to the
induction principle for lists, except that with binary trees we get
*two* inductive hypotheses, one for each subtree:
-->

因此，二叉树的归纳原理与列表的归纳原理非常相似，只不过对于二叉树，我们会得到**两个**
归纳假设，每棵子树一个：

```text
forall properties P,
  if P(Leaf),
  and if forall l v r, (P(l) and P(r)) implies P(Node (l, v, r)),
  then forall t, P(t)
```

<!--
An inductive proof for binary trees therefore has the following structure:
-->

因此，二叉树的归纳证明具有以下结构：

```text
Proof: by induction on t.
P(t) = ...

Base case: t = Leaf
Show: P(Leaf)

Inductive case: t = Node (l, v, r)
IH1: P(l)
IH2: P(r)
Show: P(Node (l, v, r))
```

<!--
Let's try an example of this kind of proof. Here is a function that creates the
mirror image of a tree, swapping its left and right subtrees at all levels:
-->

让我们试一个这类证明的示例。下面是一个创建树的镜像的函数，它在所有层级上交换左子树
和右子树：

```{code-cell} ocaml
let rec reflect = function
  | Leaf -> Leaf
  | Node (l, v, r) -> Node (reflect r, v, reflect l)
```

<!--
For example, these two trees are reflections of each other:
-->

例如，这两棵树互为镜像：

```text
     1               1
   /   \           /   \
  2     3         3     2
 / \   / \       / \   / \
4   5 6   7     7   6 5   4
```

<!--
If you take the mirror image of a mirror image, you should get the original
back. That means reflection is an *involution*, which is any function `f` such
that `f (f x) = x`. Another example of an involution is multiplication by
negative one on the integers.
-->

如果你取镜像的镜像，你应该得到原来的树。这意味着反射是一个【对合|Involution】，
即任何满足 `f (f x) = x` 的函数 `f`。对合的另一个例子是整数上的乘以负一。

<!--
Let's prove that `reflect` is an involution.
-->

让我们证明 `reflect` 是一个对合。

```text
Claim: forall t, reflect (reflect t) = t

Proof: by induction on t.
P(t) = reflect (reflect t) = t

Base case: t = Leaf
Show: reflect (reflect Leaf) = Leaf

  reflect (reflect Leaf)
=   { evaluation }
  reflect Leaf
=   { evaluation }
  Leaf

Inductive case: t = Node (l, v, r)
IH1: reflect (reflect l) = l
IH2: reflect (reflect r) = r
Show: reflect (reflect (Node (l, v, r))) = Node (l, v, r)

  reflect (reflect (Node (l, v, r)))
=   { evaluation }
  reflect (Node (reflect r, v, reflect l))
=   { evaluation }
  Node (reflect (reflect l), v, reflect (reflect r))
=   { IH1 }
  Node (l, v, reflect (reflect r))
=   { IH2 }
  Node (l, v, r)

QED
```

<!--
Induction on trees is really no more difficult than induction on lists or
natural numbers. Just keep track of the inductive hypotheses, using our stylized
proof notation, and it isn't hard at all.
-->

树上的归纳实际上并不比列表或自然数上的归纳更难。只需使用我们风格化的证明记法记录
归纳假设，这一点都不难。

{{ video_embed | replace("%%VID%%", "aiJDQeWL2G0")}}

<!--
## Induction Principles for All Variants
-->

## 所有变体的归纳原理

<!--
We've now seen induction principles for `nat`, `list`, and `tree`. Generalizing
from what we've seen, each constructor of a variant either generates a base case
for the inductive proof, or an inductive case. And, if a constructor itself
carries values of that data type, each of those values generates an inductive
hypothesis. For example:
-->

我们现在已经看到了 `nat`、`list` 和 `tree` 的归纳原理。从我们所看到的进行推广，
变体的每个构造子要么为归纳证明生成一个基本情况，要么生成一个归纳情况。而且，如果
构造子本身携带该数据类型的值，那么这些值中的每一个都会生成一个归纳假设。例如：

<!--
- `Z`, `[]`, and `Leaf` all generated base cases.
-->

- `Z`、`[]` 和 `Leaf` 都生成了基本情况。

<!--
- `S`, `::`, and `Node` all generated inductive cases.
-->

- `S`、`::` 和 `Node` 都生成了归纳情况。

<!--
- `S` and `::` each generated one IH, because each carries one value of the
  data type.
-->

- `S` 和 `::` 各生成了一个归纳假设，因为每个都携带一个该数据类型的值。

<!--
- `Node` generated two IHs, because it carries two values of the data type.
-->

- `Node` 生成了两个归纳假设，因为它携带两个该数据类型的值。

<!--
As an example of an induction principle for a more complicated type, let's
consider a type that represents the syntax of a mathematical expression. You
might recall from an earlier data structures course that trees can be used for
that purpose.
-->

作为更复杂类型的归纳原理示例，让我们考虑一个表示数学表达式语法的类型。你可能记得
在之前的数据结构课程中，树可以用于此目的。

<!--
Suppose we have the following `expr` type, which is a kind of tree, to represent
expressions with integers, Booleans, unary operators, and binary operators:
-->

假设我们有以下 `expr` 类型（它是一种树），用于表示包含整数、布尔值、一元运算符和
二元运算符的表达式：

```{code-cell} ocaml
:tags: ["hide-output"]
type uop =
  | UMinus

type bop =
  | BPlus
  | BMinus
  | BLeq

type expr =
  | Int of int
  | Bool of bool
  | Unop of uop * expr
  | Binop of expr * bop * expr
```

<!--
For example, the expression `5 < 6` would be represented as
`Binop (Int 5, BLeq, Int 6)`. We'll see more examples of this kind of
representation later in the book when we study interpreters.
-->

例如，表达式 `5 < 6` 将表示为 `Binop (Int 5, BLeq, Int 6)`。稍后在本书中学习解释器
时，我们将看到更多这类表示的示例。

<!--
The induction principle for `expr` is:
-->

`expr` 的归纳原理是：

```text
forall properties P,
  if forall i, P(Int i)
  and forall b, P(Bool b)
  and forall u e, P(e) implies P(Unop (u, e))
  and forall b e1 e2, (P(e1) and P(e2)) implies P(Binop (e1, b, e2))
  then forall e, P(e)
```

<!--
There are two base cases, corresponding to the two constructors that don't carry
an `expr`. There are two inductive cases, corresponding to the two constructors
that do carry `expr`s. `Unop` gets one IH, whereas `Binop` gets two IHs, because
of the number of `expr`s that each carries.
-->

有两个基本情况，对应于不携带 `expr` 的两个构造子。有两个归纳情况，对应于携带
`expr` 的两个构造子。`Unop` 得到一个归纳假设，而 `Binop` 得到两个归纳假设，这取决
于各自携带的 `expr` 数量。

<!--
## Induction and Recursion
-->

## 归纳与递归

{{ video_embed | replace("%%VID%%", "J-x9hcNqRhY")}}

<!--
Inductive proofs and recursive programs bear a striking similarity. In a sense,
an inductive proof *is* a recursive program that shows how to construct evidence
for a theorem involving an algebraic data type (ADT). The **structure** of an ADT determines the structure of proofs and programs:
-->

归纳证明和递归程序有着惊人的相似之处。从某种意义上说，归纳证明**就是**一个递归
程序，它展示了如何为涉及代数数据类型（ADT）的定理构造证据。ADT 的**结构**决定了
证明和程序的结构：

<!--
- The **constructors** of an ADT are the organizational principle of both proofs
  and programs. In a proof, we have a base or inductive case for each
  constructor. In a program, we have a pattern-matching case for each
  constructor.
-->

- ADT 的**构造子**是证明和程序共同的组织原则。在证明中，我们为每个构造子提供一个
  基本情况或归纳情况。在程序中，我们为每个构造子提供一个模式匹配情况。

<!--
- The use of **recursive types** in an ADT determine where recursion occurs in
  both proofs and programs. By "recursive type", we mean the occurrence of the
  type in its own definition, such as the second `'a list` in
  `type 'a list = [] | ( :: ) 'a * 'a list`. Such occurrences lead to "smaller"
  values of a type occurring inside larger values. In a proof, we apply the
  inductive hypothesis upon reaching such a smaller value. In a program, we
  recurse on the smaller value.
-->

- ADT 中**递归类型**的使用决定了递归在证明和程序中出现的位置。所谓「递归类型」，
  是指类型在其自身定义中出现，例如 `type 'a list = [] | ( :: ) 'a * 'a list` 中的
  第二个 `'a list`。此类出现会导致类型的「更小」值出现在更大值内部。在证明中，我们
  在到达这样的更小值时应用归纳假设。在程序中，我们对更小的值进行递归。
