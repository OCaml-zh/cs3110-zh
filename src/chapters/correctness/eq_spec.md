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
# Equational Specification
-->

# 等式规约

<!--
Next let's tackle a bigger challenge: proving the correctness of a data
structure, such as a stack, queue, or set.
-->

接下来，让我们迎接一个更大的挑战：证明栈、队列或集合等数据结构的正确性。

<!--
Correctness proofs always need specifications. In proving the correctness of
iterative factorial, we used recursive factorial as a specification. By analogy,
we could provide two implementations of a data structure---one simple, the other
complex and efficient---and prove that the two are equivalent. That would
require us to introduce ways to translate between the two implementations. For
example, we could prove the correctness of a map implemented with an efficient
balanced binary search tree relative to an implementation as an inefficient
association list, by defining functions to convert trees to lists. Such an
approach is certainly valid, but it doesn't lead to new ideas about verification
for us to study.
-->

正确性证明总是需要规约。在证明迭代阶乘的正确性时，我们使用了递归阶乘作为规约。类似
地，我们可以提供一个数据结构的两种实现——一种简单，另一种复杂且高效——并证明两者等价。
这将要求我们引入在两种实现之间进行转换的方法。例如，通过定义将树转换为列表的函数，
我们可以证明用高效平衡二叉搜索树实现的映射相对于低效关联列表实现的正确性。这种方法
当然有效，但它并没有带来新的验证思路供我们学习。

<!--
Instead, we will pursue a different approach based on *equational
specifications*, aka *algebraic specifications*. The idea with these is to
-->

相反，我们将采用基于【等式规约|Equational Specification】（又称
【代数规约|Algebraic Specification】）的另一种方法。其思想是：

<!--
- define the types of the data structure operations, and
-->

- 定义数据结构操作的类型，以及

<!--
- to write a set of equations that define how the operations interact with one
  another.
-->

- 编写一组等式来定义这些操作之间如何交互。

<!--
The reason the word "algebra" shows up here is (in part) that this
type-and-equation based approach is something we learned in high-school algebra.
For example, here is a specification for some operators:
-->

「代数」一词之所以出现在这里，（部分原因）在于这种基于类型和等式的方法是我们在高中
代数中学过的。例如，下面是一些运算符的规约：

```ocaml
0 : int
1 : int
- : int -> int
+ : int -> int -> int
* : int -> int -> int

(a + b) + c = a + (b + c)
a + b = b + a
a + 0 = a
a + (-a) = 0
(a * b) * c = a * (b * c)
a * b = b * a
a * 1 = a
a * 0 = 0
a * (b + c) = a * b + a * c
```

<!--
The types of those operators, and the associated equations, are facts learned
when studying algebra.
-->

这些运算符的类型以及相关的等式，都是学习代数时学到的事实。

<!--
Our goal is now to write similar specifications for data structures, and use
them to reason about the correctness of implementations.
-->

我们现在的目标是为数据结构编写类似的规约，并用它们来推理实现的正确性。

<!--
## Example: Stacks
-->

## 示例：栈

{{ video_embed | replace("%%VID%%", "Pyz2xEzD2cY")}}

<!--
Here are a few familiar operations on stacks along with their types.
-->

以下是一些熟悉的栈操作及其类型。

```{code-cell} ocaml
:tags: ["hide-output"]
module type Stack = sig
  type 'a t
  val empty : 'a t
  val is_empty : 'a t -> bool
  val peek : 'a t -> 'a
  val push : 'a -> 'a t -> 'a t
  val pop : 'a t -> 'a t
end
```

<!--
As usual, there is a design choice to be made with `peek` etc. about what to do
with empty stacks. Here we have not used `option`, which suggests that `peek`
will raise an exception on the empty stack. So we are cautiously relaxing our
prohibition on exceptions.
-->

像往常一样，对于 `peek` 等操作如何处理空栈存在一个设计选择。这里我们没有使用
`option`，这表明 `peek` 将在空栈上引发异常。因此我们正在谨慎地放宽对异常的禁止。

<!--
In the past we've given these operations specifications in English, e.g.,
-->

过去我们用英语给这些操作编写了规约，例如：

```ocaml
  (** [push x s] is the stack [s] with [x] pushed on the top. *)
  val push : 'a -> 'a stack -> 'a stack
```

<!--
But now, we'll write some equations to describe how the operations work:
-->

但现在，我们将编写一些等式来描述这些操作的工作原理：

```text
1. is_empty empty = true
2. is_empty (push x s) = false
3. peek (push x s) = x
4. pop (push x s) = s
```

<!--
(Later we'll return to the question of *how* to design such equations.) The
variables appearing in these equations are implicitly universally quantified.
Here's how to read each equation:
-->

（稍后我们会回到**如何**设计这类等式的问题。）出现在这些等式中的变量隐含地被全称
量化。以下是每个等式的解读：

<!--
1. `is_empty empty = true`.  The empty stack is empty.
-->

1. `is_empty empty = true`。空栈是空的。

<!--
2. `is_empty (push x s) = false`.  A stack that has just been pushed is
   non-empty.
-->

2. `is_empty (push x s) = false`。刚执行过入栈操作的栈是非空的。

<!--
3. `peek (push x s) = x`.  Pushing then immediately peeking yields whatever
   value was pushed.
-->

3. `peek (push x s) = x`。入栈后立即查看栈顶将得到刚刚入栈的值。

<!--
4. `pop (push x s) = s`.  Pushing then immediately popping yields the original
   stack.
-->

4. `pop (push x s) = s`。入栈后立即出栈将得到原始栈。

<!--
Just with these equations alone, we already can deduce a lot about how any
sequence of stack operations must work. For example,
-->

仅凭这些等式，我们就可以推导出许多关于任何栈操作序列如何工作的信息。例如：

```text
  peek (pop (push 1 (push 2 empty)))
=   { equation 4 }
  peek (push 2 empty)
=   { equation 3 }
  2
```

<!--
And `peek empty` doesn't equal any value according to the equations, since there
is no equation of the form `peek empty = ...`. All that is true regardless of
the stack implementation that is chosen: any correct implementation must cause
the equations to hold.
-->

而根据这些等式，`peek empty` 不等于任何值，因为没有形如 `peek empty = ...` 的等式。
无论选择哪种栈实现，所有这些都是正确的：任何正确的实现都必须使这些等式成立。

<!--
Suppose we implemented stacks as lists, as follows:
-->

假设我们将栈实现为列表，如下所示：

```{code-cell} ocaml
:tags: ["hide-output"]
module ListStack = struct
  type 'a t = 'a list
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let peek = List.hd
  let push = List.cons
  let pop = List.tl
end
```

<!--
Next we could *prove* that each equation holds of the implementation. All these
proofs are quite easy by now, and proceed entirely by evaluation. For example,
here's a proof of equation 3:
-->

接下来，我们可以**证明**每个等式对该实现都成立。到目前为止，所有这些证明都非常简单，
完全通过求值进行。例如，以下是等式 3 的证明：

```text
  peek (push x s)
=   { evaluation }
  peek (x :: s)
=   { evaluation }
  x
```

<!--
## Example: Queues
-->

## 示例：队列

{{ video_embed | replace("%%VID%%", "lAJz6ZnsbNI")}}

<!--
Stacks were easy.  How about queues?  Here is the specification:
-->

栈很简单。那队列呢？下面是规约：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Queue = sig
  type 'a t
  val empty : 'a t
  val is_empty : 'a t -> bool
  val front : 'a t -> 'a
  val enq : 'a -> 'a t -> 'a t
  val deq : 'a t -> 'a t
end
```

```text
1.  is_empty empty = true
2.  is_empty (enq x q) = false
3a. front (enq x q) = x            if is_empty q = true
3b. front (enq x q) = front q      if is_empty q = false
4a. deq (enq x q) = empty          if is_empty q = true
4b. deq (enq x q) = enq x (deq q)  if is_empty q = false
```

<!--
The types of the queue operations are actually identical to the types
of the stack operations.  Here they are, side-by-side for comparison:
-->

队列操作的类型实际上与栈操作的类型完全相同。下面是它们并排比较：

```ocaml
module type Stack = sig            module type Queue = sig
  type 'a t                          type 'a t
  val empty : 'a t                   val empty : 'a t
  val is_empty : 'a t -> bool        val is_empty : 'a t -> bool
  val peek : 'a t -> 'a              val front : 'a t -> 'a
  val push : 'a -> 'a t -> 'a t      val enq : 'a -> 'a t -> 'a t
  val pop : 'a t -> 'a t             val deq : 'a t -> 'a t
end                                end
```

<!--
Look at each line:  though the operation may have a different name, its type
is the same.  Obviously, the types alone don't tell us enough about the
operations.  But the equations do!  Here's how to read each equation:
-->

看每一行：尽管操作可能有不同的名称，但它的类型是相同的。显然，仅凭类型并不能告诉我
们关于这些操作的足够信息。但等式可以！以下是每个等式的解读：

<!--
1. The empty queue is empty.
-->

1. 空队列是空的。

<!--
2. Enqueueing makes a queue non-empty.
-->

2. 入队使队列变成非空。

<!--
3. Enqueueing `x` on an empty queue makes `x` the front element.
   But if the queue isn't empty, enqueueing doesn't change the front element.
-->

3. 将 `x` 入队到空队列中会使 `x` 成为队首元素。但如果队列非空，入队不会改变队首元素。

<!--
4. Enqueueing then dequeueing on an empty queue leaves the queue empty.
   But if the queue isn't empty, the enqueue and dequeue operations can
   be swapped.
-->

4. 在空队列上入队然后出队会使队列为空。但如果队列非空，入队和出队操作可以交换顺序。

<!--
For example,
-->

例如：

```text
  front (deq (enq 1 (enq 2 empty)))
=   { equations 4b and 2 }
  front (enq 1 (deq (enq 2 empty)))
=   { equations 4a and 1 }
  front (enq 1 empty)
=   { equations 3a and 1 }
  1
```

<!--
And `front empty` doesn't equal any value according to the equations.
-->

而根据这些等式，`front empty` 不等于任何值。

<!--
Implementing a queue as a list results in an implementation that is easy to
verify just with evaluation.
-->

将队列实现为列表，得到的实现很容易仅通过求值来验证。

```{code-cell} ocaml
module ListQueue : Queue = struct
  type 'a t = 'a list
  let empty = []
  let is_empty q = q = []
  let front = List.hd
  let enq x q = q @ [x]
  let deq = List.tl
end
```

<!--
For example, 4a can be verified as follows:
-->

例如，4a 可以验证如下：

```text
  deq (enq x empty)
=   { evaluation of empty and enq}
  deq ([] @ [x])
=   { evaluation of @ }
  deq [x]
=   { evaluation of deq }
  []
=   { evaluation of empty }
  empty
```

<!--
And 4b, as follows:
-->

而 4b 验证如下：

```text
  deq (enq x q)
=  { evaluation of enq and deq }
  List.tl (q @ [x])
=  { lemma, below, and q <> [] }
  (List.tl q) @ [x]

  enq x (deq q)
=  { evaluation }
  (List.tl q) @ [x]
```

<!--
Here is the lemma:
-->

下面是引理：

```text
Lemma: if xs <> [], then List.tl (xs @ ys) = (List.tl xs) @ ys.
Proof: if xs <> [], then xs = h :: t for some h and t.

  List.tl ((h :: t) @ ys)
=   { evaluation of @ }
  List.tl (h :: (t @ ys))
=   { evaluation of tl }
  t @ ys

  (List.tl (h :: t)) @ ys
=   { evaluation of tl }
  t @ ys

QED
```

<!--
Note how the precondition in 3b and 4b of `q` not being empty ensures that we
never have to deal with an exception being raised in the equational proofs.
-->

请注意 3b 和 4b 中 `q` 非空的前置条件如何确保我们在等式证明中永远不必处理异常引发
的问题。

<!--
## Example: Batched Queues
-->

## 示例：批处理队列

<!--
Recall that batched queues represent a queue with two lists:
-->

回想一下，批处理队列用两个列表来表示一个队列：

```{code-cell} ocaml
:tags: ["hide-output"]
module BatchedQueue = struct
  (* AF: [(o, i)] represents the queue [o @ (List.rev i)].
     RI: if [o] is empty then [i] is empty. *)
  type 'a t = 'a list * 'a list

  let empty = ([], [])

  let is_empty (o, i) = if o = [] then true else false

  let enq x (o, i) = if o = [] then ([x], []) else (o, x :: i)

  let front (o, _) = List.hd o

  let deq (o, i) =
    match List.tl o with
    | [] -> (List.rev i, [])
    | t -> (t, i)
end
```

<!--
This implementation is superficially different from the earlier implementation
we gave, in that it uses pairs instead of records, and it raises the built-in
exception `Failure` instead of a custom exception `Empty`.
-->

这个实现在表面上不同于我们之前给出的实现：它使用偶对而非记录体，并且它引发内置异常
`Failure` 而非自定义异常 `Empty`。

<!--
Is this implementation correct?  We need only verify the equations to find out.
-->

这个实现正确吗？我们只需验证这些等式即可得知。

<!--
First, a lemma:
-->

首先，一个引理：

```text
Lemma:  if is_empty q = true, then q = empty.
Proof:  Since is_empty q = true, it must be that q = (f, b) and f = [].
By the RI, it must also be that b = [].  Thus q = ([], []) = empty.
QED
```

<!--
Verifying equation 1:
-->

验证等式 1：

```text
  is_empty empty
=   { eval empty }
  is_empty ([], [])
=   { eval is_empty }
  [] = []
=   { eval = }
  true
```

<!--
Verifying equation 2:
-->

验证等式 2：

```text
  is_empty (enq x q) = false
=   { eval enq }
  is_empty (if f = [] then [x], [] else f, x :: b)

case analysis: f = []

  is_empty (if f = [] then [x], [] else f, x :: b)
=   { eval if, f = [] }
  is_empty ([x], [])
=   { eval is_empty }
  [x] = []
=   { eval = }
  false

case analysis: f = h :: t

  is_empty (if f = [] then [x], [] else f, x :: b)
=   { eval if, f = h :: t }
  is_empty (h :: t, x :: b)
=   { eval is_empty }
  h :: t = []
=   { eval = }
  false
```

<!--
Verifying equation 3a:
-->

验证等式 3a：

```text
  front (enq x q) = x
=   { emptiness lemma }
  front (enq x ([], []))
=   { eval enq }
  front ([x], [])
=   { eval front }
  x
```

<!--
Verifying equation 3b:
-->

验证等式 3b：

```text
  front (enq x q)
=   { rewrite q as (h :: t, b), because q is not empty }
  front (enq x (h :: t, b))
=   { eval enq }
  front (h :: t, x :: b)
=   { eval front }
  h

  front q
=   { rewrite q as (h :: t, b), because q is not empty }
  front (h :: t, b)
=   { eval front }
  h
```

<!--
Verifying equation 4a:
-->

验证等式 4a：

```text
  deq (enq x q)
=   { emptiness lemma }
  deq (enq x ([], []))
=   { eval enq }
  deq ([x], [])
=   { eval deq }
  List.rev [], []
=   { eval rev }
  [], []
=   { eval empty }
  empty
```

<!--
Verifying equation 4b:
-->

验证等式 4b：

```text
Show: deq (enq x q) = enq x (deq q)  assuming is_empty q = false.
Proof: Since is_empty q = false, q must be (h :: t, b).

Case analysis:  t = [], b = []

  deq (enq x q)
=   { rewriting q as ([h], []) }
  deq (enq x ([h], []))
=   { eval enq }
  deq ([h], [x])
=   { eval deq }
  List.rev [x], []
=   { eval rev }
  [x], []

  enq x (deq q)
=   { rewriting q as ([h], []) }
  enq x (deq ([h], []))
=   { eval deq }
  enq x (List.rev [], [])
=   { eval rev }
  enq x ([], [])
=   { eval enq }
  [x], []

Case analysis:  t = [], b = h' :: t'

  deq (enq x q)
=   { rewriting q as ([h], h' :: t') }
  deq (enq x ([h], h' :: t'))
=   { eval enq }
  deq ([h], x :: h' :: t')
=   { eval deq }
  (List.rev (x :: h' :: t'), [])

  enq x (deq q)
=   { rewriting q as ([h], h' :: t') }
  enq x (deq ([h], h' :: t'))
=   { eval deq }
  enq x (List.rev (h' :: t'), [])
=   { eval enq }
  (List.rev (h' :: t'), [x])

STUCK
```

<!--
Wait, we just got stuck! `(List.rev (x :: h' :: t'), [])` and
`(List.rev (h' :: t'), [x])` are different. But, abstractly, they do
represent the same queue: `(List.rev t') @ [h'; x]`.
-->

等等，我们刚刚卡住了！`(List.rev (x :: h' :: t'), [])` 和
`(List.rev (h' :: t'), [x])` 是不同的。但是从抽象角度看，它们确实表示同一个队列：
`(List.rev t') @ [h'; x]`。

<!--
To solve this problem, we will adopt the following equation for representation
types:
-->

为了解决这个问题，我们将为表示类型采用以下等式：

```text
e = e'   if  AF(e) = AF(e')
```

<!--
That equation allows us to conclude that the two differing expressions are
equal:
-->

这个等式允许我们得出两个不同表达式相等的结论：

```text
  AF((List.rev (h' :: t'), [x]))
=   { apply AF }
  List.rev (h' :: t') @ List.rev [x]
=   { rev distributes over @, an exercise in the previous lecture }
  List.rev ([x] @ (h' :: t'))
=   { eval @ }
  List.rev (x :: h' :: t')

  AF((List.rev (x :: h' :: t'), []))
=   { apply AF }
  List.rev (x :: h' :: t') @ List.rev []
=   { eval rev }
  List.rev (x :: h' :: t') @ []
=   { eval @ }
  List.rev (x :: h' :: t')
```

<!--
Now we are unstuck:
-->

现在我们解开困境了：

```text
  (List.rev (h' :: t'), [x])
=   { AF equation }
  (List.rev (x :: h' :: t'), [])
```

<!--
There is one more case analysis remaining to finish the proof:
-->

还有最后一种情况分析需要完成以结束证明：

```text
Case analysis:  t = h' :: t'

  deq (enq x q)
=   { rewriting q as (h :: h' :: t', b) }
  deq (enq x (h :: h' :: t', b))
=   { eval enq }
  deq (h :: h' :: t, x :: b)
=   { eval deq }
  h' :: t, x :: b

  enq x (deq q)
=   { rewriting q as (h :: h' :: t', b) }
  enq x (deq (h :: h' :: t', b))
=   { eval deq }
  enq x (h' :: t', b)
=   { eval enq }
  h' :: t', x :: b

QED
```

<!--
That concludes our verification of the batched queue. Note that we had to add
the extra equation involving the abstraction function to get the proofs to go
through:
-->

这就结束了我们对批处理队列的验证。请注意，为了使证明得以通过，我们不得不添加了涉及
抽象函数的额外等式：

```text
e = e'   if  AF(e) = AF(e')
```

<!--
and that we made use of the RI during the proof. The AF and RI really are
important!
-->

而且我们在证明过程中使用了 RI。AF 和 RI 确实很重要！

<!--
## Designing Equational Specifications
-->

## 设计等式规约

{{ video_embed | replace("%%VID%%", "8uJmKmsiF2I")}}

<!--
For both stacks and queues we provided some equations as the specification.
Designing those equations is, in part, a matter of thinking hard about the data
structure. But there's more to it than that.
-->

对于栈和队列，我们都提供了一些等式作为规约。设计这些等式在某种程度上需要仔细思考
数据结构，但远不止于此。

<!--
Every value of the data structure is constructed with some operations. For a
stack, those operations are `empty` and `push`. There might be some `pop`
operations involved, but those can be eliminated. For example, `pop (push 1
(push 2 empty))` is really the same stack as `push 2 empty`. The latter is the
*canonical form* of that stack: there are many other ways to construct it, but
that is the simplest. Indeed, every possible stack value can be constructed just
with `empty` and `push`. Similarly, every possible queue value can be
constructed just with `empty` and `enq`: if there are `deq` operations involved,
those can be eliminated.
-->

数据结构的每个值都是通过某些操作构造的。对于栈来说，这些操作是 `empty` 和 `push`。
其中可能涉及一些 `pop` 操作，但这些操作可以被消除。例如，`pop (push 1 (push 2 empty))`
实际上与 `push 2 empty` 是同一个栈。后者是该栈的【规范形式|Canonical Form】：还有
许多其他方法可以构造它，但这是最简单的。事实上，每个可能的栈值都可以只用 `empty`
和 `push` 构造。类似地，每个可能的队列值都可以只用 `empty` 和 `enq` 构造：如果涉及
`deq` 操作，它们可以被消除。

<!--
Let's categorize the operations of a data structure as follows:
-->

让我们将数据结构的各种操作分类如下：

<!--
- **Generators** are those operations involved in creating a canonical form.
  They return a value of the data structure type. For example, `empty`, `push`,
  `enq`.
-->

- 【生成器|Generators】是参与创建规范形式的操作。它们返回数据结构类型的值。例如，
  `empty`、`push`、`enq`。

<!--
- **Manipulators** are operations that create a value of the data structure
  type, but are not needed to create canonical forms. For example, `pop`, `deq`.
-->

- 【操作器|Manipulators】是创建数据结构类型的值但不是创建规范形式所必需的操作。
  例如，`pop`、`deq`。

<!--
- **Queries** do not return a value of the data structure type. For example,
  `is_empty`, `peek`, `front`.
-->

- 【查询器|Queries】不返回数据结构类型的值。例如，`is_empty`、`peek`、`front`。

<!--
Given such a categorization, we can design the equational specification of a
data structure by applying non-generators to generators. For example: What does
`is_empty` return on `empty`? on `push`? What does `front` return on `enq`? What
does `deq` return on `enq`? Etc.
-->

有了这样的分类，我们可以通过将非生成器应用于生成器来设计数据结构的等式规约。例如：
`is_empty` 在 `empty` 上返回什么？在 `push` 上返回什么？`front` 在 `enq` 上返回
什么？`deq` 在 `enq` 上返回什么？等等。

<!--
So if there are `n` generators and `m` non-generators of a data structure, we
would begin by trying to create `n*m` equations, one for each pair of a
generator and non-generator. Each equation would show how to simplify an
expression. In some cases we might need a couple equations, depending on the
result of some comparison. For example, in the queue specification, we have the
following equations:
-->

因此，如果一个数据结构有 `n` 个生成器和 `m` 个非生成器，我们将首先尝试创建 `n*m`
个等式，每对生成器和非生成器一个。每个等式都将展示如何化简表达式。在某些情况下，
取决于某些比较的结果，我们可能需要几个等式。例如，在队列规约中，我们有以下等式：

<!--
1. `is_empty empty = true`: this is a non-generator `is_empty` applied to a
   generator `empty`. It reduces just to a Boolean value, which doesn't involve
   the data structure type (queues) at all.
-->

1. `is_empty empty = true`：这是非生成器 `is_empty` 应用于生成器 `empty`。它直接
   化简为一个布尔值，完全不涉及数据结构类型（队列）。

<!--
2. `is_empty (enq x q) = false`: a non-generator `is_empty` applied to a
   generator `enq`. Again it reduces simply to a Boolean value.
-->

2. `is_empty (enq x q) = false`：非生成器 `is_empty` 应用于生成器 `enq`。同样，它
   直接化简为一个布尔值。

<!--
3. There are two subcases.
-->

3. 有两种子情况。

   <!--
   - `front (enq x q) = x`, if `is_empty q = true`. A non-generator `front`
     applied to a generator `enq`. It reduces to `x`, which is a smaller
     expression than the original `front (enq x q)`.
   -->

   - `front (enq x q) = x`，如果 `is_empty q = true`。非生成器 `front` 应用于生成器
     `enq`。它化简为 `x`，这是一个比原始 `front (enq x q)` 更小的表达式。

   <!--
   - `front (enq x q) = front q`, `if is_empty q = false`. This similarly
     reduces to a smaller expression.
   -->

   - `front (enq x q) = front q`，如果 `is_empty q = false`。这同样化简为一个更小的
     表达式。

<!--
4. Again, there are two subcases.
-->

4. 同样，有两种子情况。

   <!--
   - `deq (enq x q) = empty`, if `is_empty q = true`. This simplifies the
     original expression by reducing it to `empty`.
   -->

   - `deq (enq x q) = empty`，如果 `is_empty q = true`。这通过将原始表达式化简为
     `empty` 来简化它。

   <!--
   - `deq (enq x q) = enq x (deq q)`, if `is_empty q = false`. This simplifies
     the original expression by reducing it to a generator applied to a smaller
     argument, `deq q` instead of `deq (enq x q)`.
   -->

   - `deq (enq x q) = enq x (deq q)`，如果 `is_empty q = false`。这通过将原始表达式
     化简为应用于更小参数的生成器（`deq q` 而非 `deq (enq x q)`）来简化它。

<!--
We don't usually design equations involving pairs of non-generators. Sometimes
pairs of generators are needed, though, as we will see in the next example.
-->

我们通常不设计涉及一对非生成器的等式。不过，有时需要涉及一对生成器的等式，正如我们
将在下一个示例中看到的那样。

<!--
**Example: Sets.**  Here is a small interface for sets:
-->

**示例：集合** 下面是一个集合的小接口：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Set = sig
  type 'a t
  val empty : 'a t
  val is_empty : 'a t -> bool
  val add : 'a -> 'a t -> 'a t
  val mem : 'a -> 'a t -> bool
  val remove : 'a -> 'a t -> 'a t
end
```

<!--
The generators are `empty` and `add`. The only manipulator is `remove`. Finally,
`is_empty` and `mem` are queries. So we should expect at least 2 * 3 = 6
equations, one for each pair of generator and non-generator. Here is an
equational specification:
-->

生成器是 `empty` 和 `add`。唯一的操作器是 `remove`。最后，`is_empty` 和 `mem` 是
查询器。因此，我们应该预期至少有 2 * 3 = 6 个等式，每对生成器和非生成器一个。下面
是一个等式规约：

```text
1.  is_empty empty = true
2.  is_empty (add x s) = false
3.  mem x empty = false
4a. mem y (add x s) = true                    if x = y
4b. mem y (add x s) = mem y s                 if x <> y
5.  remove x empty = empty
6a. remove y (add x s) = remove y s           if x = y
6b. remove y (add x s) = add x (remove y s)   if x <> y
```

<!--
Consider, though, these two sets:
-->

不过，考虑这两个集合：

<!--
- `add 0 (add 1 empty)`
- `add 1 (add 0 empty)`
-->

- `add 0 (add 1 empty)`
- `add 1 (add 0 empty)`

<!--
They both intuitively represent the set {0,1}. Yet, we cannot prove that those
two sets are equal using the above specification. We are missing an equation
involving two generators:
-->

它们在直观上都表示集合 `{0, 1}`。然而，我们无法使用上述规约证明这两个集合相等。我们
缺少一个涉及两个生成器的等式：

```
7.  add x (add y s) = add y (add x s)
```
