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
# Functional Data Structures
-->

# 函数式数据结构

{{ video_embed | replace("%%VID%%", "CLeXXZDkkCI")}}

<!--
A *functional data structure* is one that does not make use of mutability.
It's possible to build functional data structures both in functional languages
and in imperative languages. For example, you could build
a Java equivalent to OCaml's `list` type by creating a `Node`
class whose fields are immutable by virtue of using
the `final` keyword.
-->

【函数式数据结构|Functional Data Structure】是指不使用可变性的数据结构。
无论是在函数式语言还是命令式语言中，都可以构建函数式数据结构。
例如，你可以在 Java 中创建一个使用 `final` 关键字使字段不可变的 `Node` 类，
从而构建出与 OCaml 的 `list` 类型等价的结构。

<!--
Functional data structures have the property of being *persistent*: updating the
data structure with one of its operations does not change the existing version
of the data structure but instead produces a new version. Both exist and both
can still be accessed. A good language implementation will ensure that any parts
of the data structure that are not changed by an operation will be *shared*
between the old version and the new version. Any parts that do change will be
*copied* so that the old version may persist. The opposite of a persistent data
structure is an *ephemeral* data structure: changes are destructive, so that
only one version exists at any time. Both persistent and ephemeral data
structures can be built in both functional and imperative languages.
-->

函数式数据结构具有【持久化|Persistent】的性质：
使用数据结构的某个操作对其进行更新时，并不会改变数据结构的现有版本，
而是生成一个新版本。两个版本同时存在且都可以继续访问。
优秀的语言实现会确保数据结构中未被操作改变的任何部分在旧版本与新版本之间【共享|Share】。
任何发生变化的部分则会被【复制|Copy】，以使旧版本得以留存。
与持久化数据结构相对的是【短暂|Ephemeral】数据结构：
修改是破坏性的，因此在任何时刻都只存在一个版本。
持久化和短暂数据结构都可以在函数式语言和命令式语言中构建。

<!--
## Lists
-->

## 列表

<!--
The built-in singly-linked `list` data structure in OCaml is functional. We know
that, because we've seen how to implement it with algebraic data types. It's
also persistent, which we can demonstrate:
-->

OCaml 内置的单链表 `list` 数据结构是函数式的。我们知道这一点，
因为我们已经见识过如何用代数数据类型实现它。它也是持久化的，我们可以演示如下：

```{code-cell} ocaml
let lst = [1; 2];;
let lst' = List.tl lst;;
lst;;
```

<!--
Taking the tail of `lst` does not change the list. Both `lst` and `lst'`
coexist without affecting one another.
-->

取 `lst` 的尾部并不会改变该列表。`lst` 和 `lst'` 共存且互不影响。

<!--
## Stacks
-->

## 栈

{{ video_embed | replace("%%VID%%", "LWmGzSCpvVY")}}

<!--
We implemented stacks earlier in this chapter. Here's a terse variant of one of
those implementations, in which we add a `to_list` operation to make it easier to
view the contents of the stack in examples:
-->

我们在本章前面实现过栈。下面是其中一个实现的精简变体，
我们添加了一个 `to_list` 操作，以便在示例中更轻松地查看栈的内容：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Stack = sig
  type 'a t
  exception Empty
  val empty : 'a t
  val is_empty : 'a t -> bool
  val push : 'a -> 'a t -> 'a t
  val peek : 'a t -> 'a
  val pop : 'a t -> 'a t
  val size : 'a t -> int
  val to_list : 'a t -> 'a list
end

module ListStack : Stack = struct
  type 'a t = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push = List.cons
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
  let size = List.length
  let to_list = Fun.id
end
```

<!--
That implementation is functional, as can be seen above, and also persistent:
-->

如上所示，该实现是函数式的，同时也是持久化的：

```{code-cell} ocaml
open ListStack;;
let s = empty |> push 1 |> push 2;;
let s' = pop s;;
to_list s;;
to_list s';;
```

<!--
The value `s` is unchanged by the `pop` operation that creates `s'`. Both
versions of the stack coexist.
-->

创建 `s'` 的 `pop` 操作并没有改变值 `s`。栈的两个版本共存。

<!--
The `Stack` module type gives us a strong hint that the data structure is
persistent in the types it provides for `push` and `pop`:
-->

`Stack` 模块类型在它为 `push` 和 `pop` 提供的类型中强烈暗示了该数据结构是持久化的：

```ocaml
val push : 'a -> 'a t -> 'a t
val pop : 'a t -> 'a t
```

<!--
Both of those take a stack as an argument and return a new stack as a result. An
ephemeral data structure usually would not bother to return a stack. In Java,
for example, similar methods might have a `void` return type; the equivalent in
OCaml would be returning `unit`.
-->

这两个函数都接收一个栈作为参数并返回一个新栈作为结果。
短暂数据结构通常不会费事去返回一个栈。
例如，在 Java 中类似的方法可能会有 `void` 返回类型；在 OCaml 中等价的做法则是返回 `unit`。

<!--
## Options vs Exceptions
-->

## 选项与异常的对比

{{ video_embed | replace("%%VID%%", "tbMU_pv0p9o")}}

<!--
All of our stack implementations so far have raised an exception whenever `peek`
or `pop` is applied to the empty stack. Another possibility would be to use an
`option` for the return value. If the input stack is empty, then `peek` and
`pop` return `None`; otherwise, they return `Some`.
-->

到目前为止，我们所有的栈实现在对空栈应用 `peek` 或 `pop` 时都会引发异常。
另一种可能是使用 `option` 作为返回值。如果输入栈为空，
那么 `peek` 和 `pop` 返回 `None`；否则返回 `Some`。

```{code-cell} ocaml
:tags: ["hide-output"]
module type Stack = sig
  type 'a t
  val empty : 'a t
  val is_empty : 'a t -> bool
  val push : 'a -> 'a t -> 'a t
  val peek : 'a t -> 'a option
  val pop : 'a t -> 'a t option
  val size : 'a t -> int
  val to_list : 'a t -> 'a list
end

module ListStack : Stack = struct
  type 'a t = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push = List.cons
  let peek = function [] -> None | x :: _ -> Some x
  let pop = function [] -> None | _ :: s -> Some s
  let size = List.length
  let to_list = Fun.id
end
```

<!--
But that makes it harder to pipeline:
-->

但这会让管道化变得更困难：

```{code-cell} ocaml
:tags: ["raises-exception"]
ListStack.(empty |> push 1 |> pop |> peek)
```

<!--
The types break down for the pipeline right after the `pop`, because that
now returns an `'a t option`, but `peek` expects an input that is merely
an `'a t`.
-->

在 `pop` 之后管道的类型就出错了，因为 `pop` 现在返回的是 `'a t option`，
而 `peek` 期望的输入仅仅是 `'a t`。

<!--
It is possible to define some additional operators to help restore the ability
to pipeline. In fact, these functions are already defined in the `Option` module
in the standard library, though not as infix operators:
-->

我们可以定义一些额外的运算符来帮助恢复管道化的能力。
事实上，标准库的 `Option` 模块中已经定义了这些函数，只是没有定义为中缀运算符：

```{code-cell} ocaml
(* Option.map aka fmap *)
let ( >>| ) opt f =
  match opt with
  | None -> None
  | Some x -> Some (f x)

(* Option.bind *)
let ( >>= ) opt f =
  match opt with
  | None -> None
  | Some x -> f x
```

<!--
We can use those as needed for pipelining:
-->

我们可以按需使用这些运算符进行管道化：

```{code-cell} ocaml
ListStack.(empty |> push 1 |> pop >>| push 2 >>= pop >>| push 3 >>| to_list)
```

<!--
But it's not so pleasant to figure out which of the three operators to use
where.
-->

但要琢磨在何处使用这三个运算符中的哪一个，并不怎么令人愉快。

<!--
There is therefore a tradeoff in the interface design:

* Using options ensures that surprising exceptions regarding empty stacks never
  occur at run-time. The program is therefore more robust. But the convenient
  pipeline operator is lost.

* Using exceptions means that programmers don't have to write as much code. If
  they are sure that an exception can't occur, they can omit the code for
  handling it. The program is less robust, but writing it is more convenient.
-->

因此，在接口设计中存在一种权衡：

* 使用选项可以确保运行时绝不会出现关于空栈的意外异常。
  因此程序更加健壮。但失去了便捷的管道运算符。

* 使用异常意味着程序员不必编写那么多代码。
  如果他们确信异常不可能发生，就可以省去处理异常的代码。
  程序健壮性稍差，但编写起来更方便。

<!--
There is thus a tradeoff between writing more code early (with options) or doing
more debugging later (with exceptions). The OCaml standard library has recently
begun providing both versions of the interface in a data structure, so that the
client can make the choice of how they want to use it.  For example, we could
provide both `peek` and `peek_opt`, and the same for `pop`, for clients of
our stack module:
-->

因此，这本质上是在前期多写代码（使用选项）和后期多做调试（使用异常）之间的权衡。
OCaml 标准库近来已开始在数据结构中同时提供这两种版本的接口，
以便客户端自行选择使用方式。例如，我们可以为栈模块的客户端同时提供 `peek` 和 `peek_opt`，
对 `pop` 也同样处理：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Stack = sig
  type 'a t
  exception Empty
  val empty : 'a t
  val is_empty : 'a t -> bool
  val push : 'a -> 'a t -> 'a t
  val peek : 'a t -> 'a
  val peek_opt : 'a t -> 'a option
  val pop : 'a t -> 'a t
  val pop_opt : 'a t -> 'a t option
  val size : 'a t -> int
  val to_list : 'a t -> 'a list
end

module ListStack : Stack = struct
  type 'a t = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push = List.cons
  let peek = function [] -> raise Empty | x :: _ -> x
  let peek_opt = function [] -> None | x :: _ -> Some x
  let pop = function [] -> raise Empty | _ :: s -> s
  let pop_opt = function [] -> None | _ :: s -> Some s
  let size = List.length
  let to_list = Fun.id
end
```

<!--
One nice thing about this implementation is that it is efficient. All the
operations except for `size` are constant time. We saw earlier in the chapter
that `size` could be made constant time as well, at the cost of some extra space
&mdash; though just a constant factor more &mdash; by caching the size of the
stack at each node in the list.
-->

这个实现的一个优点是高效。除 `size` 之外的所有操作都是常数时间。
我们在本章前面看到，通过在列表的每个节点缓存栈的大小，
也可以以一些额外空间（不过只是常数倍的增长）为代价，使 `size` 也达到常数时间。

<!--
## Queues
-->

## 队列

{{ video_embed | replace("%%VID%%", "rCiBfZO67A4")}}

<!--
Queues and stacks are fairly similar interfaces.  We'll stick with exceptions
instead of options for now.
-->

队列和栈的接口相当相似。目前我们仍坚持使用异常而非选项。

```{code-cell} ocaml
:tags: ["hide-output"]
module type Queue = sig
  (** An ['a t] is a queue whose elements have type ['a]. *)
  type 'a t

  (** Raised if [front] or [dequeue] is applied to the empty queue. *)
  exception Empty

  (** [empty] is the empty queue. *)
  val empty : 'a t

  (** [is_empty q] is whether [q] is empty. *)
  val is_empty : 'a t -> bool

  (** [enqueue x q] is the queue [q] with [x] added to the end. *)
  val enqueue : 'a -> 'a t -> 'a t

  (** [front q] is the element at the front of the queue. Raises [Empty]
      if [q] is empty. *)
  val front : 'a t -> 'a

  (** [dequeue q] is the queue containing all the elements of [q] except the
      front of [q]. Raises [Empty] if [q] is empty. *)
  val dequeue : 'a t -> 'a t

  (** [size q] is the number of elements in [q]. *)
  val size : 'a t -> int

  (** [to_list q] is a list containing the elements of [q] in order from
      front to back. *)
  val to_list : 'a t -> 'a list
end
```

```{important}
<!--
Similarly to `peek` and `pop`, note how `front` and `dequeue` divide the
responsibility of getting the first element vs. getting all the rest of the
elements.
-->

与 `peek` 和 `pop` 类似，请注意 `front` 和 `dequeue` 如何划分获取第一个元素与获取其余所有元素的职责。
```

<!--
It's easy to implement queues with lists, just as it was for implementing
stacks:
-->

就像实现栈一样，用列表实现队列也很容易：

```{code-cell} ocaml
module ListQueue : Queue = struct
  (** The list [x1; x2; ...; xn] represents the queue with [x1] at its front,
      followed by [x2], ..., followed by [xn]. *)
  type 'a t = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let enqueue x q = q @ [x]
  let front = function [] -> raise Empty | x :: _ -> x
  let dequeue = function [] -> raise Empty | _ :: q -> q
  let size = List.length
  let to_list = Fun.id
end
```

<!--
But despite being as easy, this implementation is not as efficient as our
list-based stacks. Dequeueing is a constant-time operation with this
representation, but enqueueing is a linear-time operation. That's because
`dequeue` does a single pattern match, whereas `enqueue` must traverse the
entire list to append the new element at the end.
-->

但尽管同样简单，这个实现并不像我们基于列表的栈那样高效。
在这种表示下，出队是常数时间操作，但入队是线性时间操作。
这是因为 `dequeue` 只做一次模式匹配，而 `enqueue` 必须遍历整个列表才能将新元素追加到末尾。

<!--
There's a very clever way to do better on efficiency. We can use two lists to
represent a single queue. This representation was invented by Robert Melville as
part of his PhD dissertation at Cornell (*Asymptotic Complexity of Iterative
Computations*, Jan 1981), which was advised by Prof. David Gries. Chris Okasaki
(*Purely Functional Data Structures*, Cambridge University Press, 1988) calls
these *batched queues*. Sometimes you will see this same implementation referred
to as "implementing a queue with two stacks". That's because stacks and lists
are so similar (as we've already seen) that you could rewrite `pop` as
`List.tl`, and so forth.
-->

有一种非常巧妙的方法可以提高效率：我们可以用两个列表来表示单个队列。
这种表示法由 Robert Melville 在康奈尔大学的博士论文
（*Asymptotic Complexity of Iterative Computations*，1981 年 1 月，导师为 David Gries 教授）中发明。
Chris Okasaki（*Purely Functional Data Structures*，剑桥大学出版社，1988）
将其称为【批处理队列|Batched Queue】。
有时你会看到同样的实现被称为「用两个栈实现一个队列」。
这是因为（正如我们已经看到的）栈和列表如此相似，以至于你可以把 `pop` 改写为 `List.tl`，依此类推。

<!--
The core idea has a Part A and a Part B. Part A is: we use the two lists to
split the queue into two pieces, the *inbox* and *outbox*. When new elements are
enqueued, we put them in the inbox. Eventually (we'll soon come to how) elements
are transferred from the inbox to the outbox. When a dequeue is requested, that
element is removed from the outbox; or when the front element is requested, we
check the outbox for it. For example, if the inbox currently had `[3; 4; 5]` and
the outbox had `[1; 2]`, then the front element would be `1`, which is the head
of the outbox. Dequeuing would remove that element and leave the outbox with
just `[2]`. Likewise, enqueuing `6` would make the inbox become `[3; 4; 5; 6]`.
-->

其核心思想分为 A、B 两部分。A 部分是：我们用两个列表将队列分成两部分，
即【收件箱|Inbox】和【发件箱|Outbox】。当新元素入队时，我们将其放入收件箱。
最终（我们很快就会讲到具体方式），元素会从收件箱转移到发件箱。
当请求出队时，从发件箱中移除该元素；当请求队首元素时，我们在发件箱中查找它。
例如，如果收件箱当前是 `[3; 4; 5]` 而发件箱是 `[1; 2]`，
那么队首元素就是 `1`，即发件箱的头部。出队会移除该元素，使发件箱只剩下 `[2]`。
同样，将 `6` 入队会使收件箱变为 `[3; 4; 5; 6]`。

<!--
The efficiency of `front` and `dequeue` is very good so far. We just have to
take the head or tail of the outbox, respectively, assuming it is non-empty.
Those are constant-time operations. But the efficiency of `enqueue` is still
bad. It's linear time, because we have to append the new element to the end of
the list. It's too bad we have to use the append operator, which is inherently
linear time. It would be much better if we could use cons, which is constant
time.
-->

到目前为止，`front` 和 `dequeue` 的效率非常高。假设发件箱非空，
我们只需分别取发件箱的头部或尾部即可。这些都是常数时间操作。
但 `enqueue` 的效率仍然很差，它是线性时间的，因为我们必须把新元素追加到列表末尾。
不得不使用天生就是线性时间的追加运算符实在太遗憾了。
如果我们能使用常数时间的 cons 运算符，那就好多了。

<!--
So here's Part B of the core idea: let's keep the inbox in reverse order.  For
example, if we enqueued `3` then `4` then `5`, the inbox would actually
be `[5; 4; 3]`, not `[3; 4; 5]`.  Then if `6` were enqueued next, we could
cons it onto the beginning of the inbox, which becomes `[6; 5; 4; 3]`.  The
queue represented by inbox `i` and outbox `o` is therefore `o @ List.rev i`.
So `enqueue` can now always be a constant-time operation.
-->

因此，核心思想的 B 部分来了：让收件箱保持逆序。
例如，如果我们依次入队 `3`、`4`、`5`，收件箱实际上是 `[5; 4; 3]` 而非 `[3; 4; 5]`。
那么接下来入队 `6` 时，我们就可以用 cons 将它前置到收件箱开头，使其变为 `[6; 5; 4; 3]`。
因此，由收件箱 `i` 和发件箱 `o` 表示的队列就是 `o @ List.rev i`。
这样 `enqueue` 现在就始终是常数时间操作了。

<!--
But what about `dequeue` (and `front`)? They're constant time too, **as long as
the outbox is not empty.** If it's empty, we have a problem. We need to transfer
whatever is in the inbox to the outbox at that point.  For example, if the
outbox is empty, and the inbox is `[6; 5; 4; 3]`, then we need to switch them
around, making the outbox be `[3; 4; 5; 6]` and the inbox be empty.  That's
actually easy:  we just have to reverse the list.
-->

那 `dequeue`（以及 `front`）呢？**只要发件箱非空**，它们也是常数时间的。
如果发件箱为空，就遇到问题了。此时我们需要将收件箱中的所有元素转移到发件箱。
例如，如果发件箱为空而收件箱是 `[6; 5; 4; 3]`，我们就需要把它们调换过来，
让发件箱变成 `[3; 4; 5; 6]`，收件箱变为空。这其实很简单：我们只需反转列表即可。

<!--
Unfortunately, we just re-introduced a linear-time operation. But with one
crucial difference: we don't have to do that linear-time reverse on every
`dequeue`, whereas with `ListQueue` above we had to do the linear-time append on
every `enqueue`. Instead, we only have to do the reverse on those rare occasions
when the outbox becomes empty.
-->

不幸的是，我们又重新引入了一个线性时间操作。但有一个关键区别：
我们不必在每次 `dequeue` 时都执行线性时间的反转，
而在上面的 `ListQueue` 中，我们必须在每次 `enqueue` 时都执行线性时间的追加。
相反，我们只需在发件箱变空的少数情况下执行反转。

<!--
So even though in the worst case `dequeue` (and `front`) will be linear time,
most of the time they will not be. In fact, later in this book when we study
*amortized analysis* we will show that in the long run they can be understood as
constant-time operations. For now, here's a piece of intuition to support that
claim: every individual element enters the inbox once (with a cons), moves to
the outbox once (with a pattern match then cons), and leaves the outbox once (with
a pattern match). Each of those is constant time. So each element only ever
experiences constant-time operations from its own perspective.
-->

因此，尽管在最坏情况下 `dequeue`（和 `front`）是线性时间的，
但在绝大多数时候并非如此。事实上，在本书后面学习【摊还分析|Amortized Analysis】时，
我们将证明从长远来看它们可以被视为常数时间操作。
现在，这里有一个直观的理由来支持这一论断：
每个元素进入收件箱一次（通过一次 cons），移入发件箱一次（通过一次模式匹配和一次 cons），
最后离开发件箱一次（通过一次模式匹配）。每一步都是常数时间。
因此，从每个元素自身的视角来看，它一生中只经历了常数时间的操作。

<!--
For now, let's move on to implementing these ideas. In the implementation, we'll
add one more idea: the outbox always has to have an element in it, unless the
queue is empty. In other words, if the outbox is empty, we're guaranteed the
inbox is too. That requirement isn't necessary for batched queues, but it does
keep the code simpler by reducing the number of times we have to check whether a
list is empty. The tiny tradeoff is that if the queue is empty, `enqueue` now
has to directly put an element into the outbox. No matter, that's still a
constant-time operation.
-->

现在，让我们继续实现这些想法。在实现中，我们再加入一个设计：
除非队列为空，否则发件箱中必须始终至少有一个元素。
换句话说，如果发件箱为空，我们保证收件箱也为空。
这个要求对于批处理队列并非必需，但它确实通过减少检查列表是否为空的次数使代码更简洁。
小小的代价是，如果队列为空，`enqueue` 现在必须直接将元素放入发件箱。
没关系，这仍然是常数时间操作。

```{code-cell} ocaml
module BatchedQueue : Queue = struct
  (** [{o; i}] represents the queue [o @ List.rev i]. For example,
      [{o = [1; 2]; i = [5; 4; 3]}] represents the queue [1, 2, 3, 4, 5],
      where [1] is the front element. To avoid ambiguity about emptiness,
      whenever only one of the lists is empty, it must be [i]. For example,
      [{o = [1]; i = []}] is a legal representation, but [{o = []; i = [1]}]
      is not. This implies that if [o] is empty, [i] must also be empty. *)
  type 'a t = {o : 'a list; i : 'a list}

  exception Empty

  let empty = {o = []; i = []}

  let is_empty = function
    | {o = []} -> true
    | _ -> false

  let enqueue x = function
    | {o = []} -> {o = [x]; i = []}
    | {o; i} -> {o; i = x :: i}

  let front = function
    | {o = []} -> raise Empty
    | {o = h :: _} -> h

  let dequeue = function
    | {o = []} -> raise Empty
    | {o = [_]; i} -> {o = List.rev i; i = []}
    | {o = _ :: t; i} -> {o = t; i}

  let size {o; i} = List.(length o + length i)

  let to_list {o; i} = o @ List.rev i
end
```

<!--
The efficiency of batched queues comes at a price in readability. If we compare
`ListQueue` and `BatchedQueue`, it's hopefully clear that `ListQueue` is a
simple and correct implementation of a queue data structure. It's probably far
less clear that `BatchedQueue` is a correct implementation. Just look at how
many paragraphs of writing it took to explain it above!
-->

批处理队列的效率是以可读性为代价的。如果我们比较 `ListQueue` 和 `BatchedQueue`，
显然 `ListQueue` 是队列数据结构一个简单且正确的实现。
而 `BatchedQueue` 是否正确则远没有那么一目了然。
看看上面我们用了多少段文字才把它解释清楚就知道了！

<!--
## Maps
-->

## 映射

<!--
Recall that a *map* (aka *dictionary*) binds keys to values. Here is a module
type for maps. There are many other operations a map might support, but
these will suffice for now.
-->

回想一下，【映射|Map】（又称【字典|Dictionary】）将键绑定到值。
下面是映射的一个模块类型。映射还可以支持许多其他操作，但目前这些已经足够了。

```{code-cell} ocaml
module type Map = sig
  (** [('k, 'v) t] is the type of maps that bind keys of type ['k] to
      values of type ['v]. *)
  type ('k, 'v) t

  (** [empty] does not bind any keys. *)
  val empty  : ('k, 'v) t

  (** [insert k v m] is the map that binds [k] to [v], and also contains
      all the bindings of [m].  If [k] was already bound in [m], that old
      binding is superseded by the binding to [v] in the returned map. *)
  val insert : 'k -> 'v -> ('k, 'v) t -> ('k, 'v) t

  (** [lookup k m] is the value bound to [k] in [m]. Raises: [Not_found] if [k]
      is not bound in [m]. *)
  val lookup : 'k -> ('k, 'v) t -> 'v

  (** [bindings m] is an association list containing the same bindings as [m].
      The keys in the list are guaranteed to be unique. *)
  val bindings : ('k, 'v) t -> ('k * 'v) list
end
```

<!--
Note how `Map.t` is parameterized on two types, `'k` and `'v`, which are written
in parentheses and separated by commas. Although `('k, 'v)` might look like a
pair of values, it is not: it is a syntax for writing multiple type variables.
-->

请注意 `Map.t` 是由两个类型 `'k` 和 `'v` 参数化的，它们写在括号中并用逗号分隔。
尽管 `('k, 'v)` 看起来可能像一对值，但它不是：这是书写多个类型变量的语法。

<!--
Recall that association lists are lists of pairs, where the first element of
each pair is a key, and the second element is the value it binds. For example,
here is an association list that maps some well-known names to an approximation
of their numeric value:
-->

回想一下，关联列表是偶对的列表，其中每个偶对的第一个元素是键，第二个元素是它绑定的值。
例如，下面是一个关联列表，将一些众所周知的名称映射到其数值的近似值：

```
[("pi", 3.14); ("e", 2.718); ("phi", 1.618)]
```

<!--
Naturally we can implement the `Map` module type with association lists:
-->

很自然地，我们可以用关联列表来实现 `Map` 模块类型：

```{code-cell} ocaml
module AssocListMap : Map = struct
  (** The list [(k1, v1); ...; (kn, vn)] binds key [ki] to value [vi].
      If a key appears more than once in the list, it is bound to the
      the left-most occurrence in the list. *)
  type ('k, 'v) t = ('k * 'v) list
  let empty = []
  let insert k v m = (k, v) :: m
  let lookup k m = List.assoc k m
  let keys m = List.(m |> map fst |> sort_uniq Stdlib.compare)
  let bindings m = m |> keys |> List.map (fun k -> (k, lookup k m))
end
```

<!--
This implementation of maps is persistent.  For example, adding a new
binding to the map `m` below does not change `m` itself:
-->

映射的这个实现是持久化的。例如，下面向映射 `m` 添加一个新的绑定并不会改变 `m` 本身：

```{code-cell} ocaml
open AssocListMap
let m = empty |> insert "pi" 3.14 |> insert "e" 2.718
let m' = m |> insert "phi" 1.618
let b = bindings m
let b' = bindings m'
```

<!--
The `insert` operation is constant time, which is great. But the `lookup`
operation is linear time. It's possible to do much better than that. In a later
chapter, we'll see how to do better. Logarithmic-time performance is achievable
with balanced binary trees, and something like constant-time performance with
hash tables. Neither of those, however, achieves the simplicity of the code
above.
-->

`insert` 操作是常数时间的，这很好。但 `lookup` 操作是线性时间的。
我们可以做得比这好得多。在后面的章节中，我们将看到如何改进。
使用平衡二叉树可以实现对数时间性能，而使用哈希表可以实现接近常数时间的性能。
然而，这两者都无法达到上面代码的简洁程度。

<!--
The `bindings` operation is complicated by potential duplicate keys in the list.
It uses a `keys` helper function to extract the unique list of keys with the
help of library function `List.sort_uniq`. That function sorts an input list and
in the process discards duplicates. It requires a comparison function as input.
-->

由于列表中可能存在重复的键，`bindings` 操作变得复杂起来。
它使用一个辅助函数 `keys`，借助库函数 `List.sort_uniq` 提取唯一的键列表。
该函数对输入列表进行排序，并在此过程中丢弃重复项。它需要一个比较函数作为输入。

```{note}
<!--
A comparison function must return 0 if its arguments compare as equal, a
positive integer if the first is greater, and a negative integer if the first is
smaller.
-->

比较函数在两个参数相等时必须返回 0，在第一个参数较大时返回正整数，
在第一个参数较小时返回负整数。
```

<!--
Here we use the standard library's comparison function `Stdlib.compare`, which
behaves essentially the same as the built-in comparison operators `=`, `<`, `>`,
etc. Custom comparison functions are useful if you want to have a relaxed notion
of what being a duplicate means. For example, maybe you'd like to ignore the
case of strings, or the sign of a number, etc.
-->

这里我们使用标准库的比较函数 `Stdlib.compare`，其行为基本上与内置比较运算符
`=`、`<`、`>` 等相同。如果你想对「什么是重复」有一个更宽松的定义，
自定义比较函数就很有用。例如，你可能希望忽略字符串的大小写，或者忽略数字的正负号，等等。

<!--
The running time of `List.sort_uniq` is linearithmic, and it produces a linear
number of keys as output.  For each of those keys, we do a linear-time lookup
operation.  So the total running time of `bindings` is $O(n \log n) + O(n) \cdot
O(n)$, which is $O(n^2)$.  We can definitely do better than that with
more advanced data structures.
-->

`List.sort_uniq` 的运行时间是线性对数级的，并且会输出线性数量的键。
对于每一个键，我们都执行一次线性时间的查找操作。
因此 `bindings` 的总运行时间是 $O(n \log n) + O(n) \cdot O(n)$，即 $O(n^2)$。
使用更高级的数据结构，我们肯定可以做得更好。

<!--
Actually we can have a constant-time `bindings` operation even with association
lists, if we are willing to pay for a linear-time `insert` operation:
-->

实际上，如果我们愿意接受线性时间的 `insert` 操作，即使使用关联列表，
也可以拥有常数时间的 `bindings` 操作：

```{code-cell} ocaml
module UniqAssocListMap : Map = struct
  (** The list [(k1, v1); ...; (kn, vn)] binds key [ki] to value [vi].
      No duplicate keys may occur. *)
  type ('k, 'v) t = ('k * 'v) list
  let empty = []
  let insert k v m = (k, v) :: List.remove_assoc k m
  let lookup k m = List.assoc k m
  let bindings m = m
end
```

<!--
That implementation removes any duplicate binding of `k` before inserting
a new binding.
-->

该实现在插入新绑定之前会移除 `k` 的任何重复绑定。

<!--
## Sets
-->

## 集合

<!--
Here is a module type for sets. There are many other operations a set data
structure might be expected to support, but these will suffice for now.
-->

下面是集合的一个模块类型。集合数据结构通常还可能支持许多其他操作，
但目前这些已经足够了。

```{code-cell} ocaml
module type Set = sig
  (** ['a t] is the type of sets whose elements are of type ['a]. *)
  type 'a t

  (** [empty] is the empty set. *)
  val empty : 'a t

  (** [mem x s] is whether [x] is an element of [s]. *)
  val mem : 'a -> 'a t -> bool

  (** [add x s] is the set that contains [x] and all the elements of [s]. *)
  val add : 'a -> 'a t -> 'a t

  (** [elements s] is a list containing the elements of [s].  No guarantee
      is made about the ordering of that list, but each element is guaranteed
      to be unique. *)
  val elements : 'a t -> 'a list
end
```

<!--
Here's an implementation of that interface using a list to represent the set.
This implementation ensures that the list never contains any duplicate elements,
since sets themselves do not:
-->

下面是使用列表表示集合来对该接口进行的实现。
该实现确保列表永远不会包含任何重复元素，因为集合本身不包含重复元素：

```{code-cell} ocaml
module UniqListSet : Set = struct
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add x s = if mem x s then s else x :: s
  let elements = Fun.id
end
```

<!--
Note how `add` ensures that the representation never contains any duplicates, so
the implementation of `elements` is easy. Of course, that comes with the
tradeoff of `add` being linear time.
-->

请注意 `add` 如何确保表示中永远不包含重复元素，因此 `elements` 的实现非常简单。
当然，这带来的权衡是 `add` 变成了线性时间。

<!--
Here's a second implementation, which permits duplicates in the list:
-->

下面是第二种实现，它允许列表中存在重复元素：

```{code-cell} ocaml
module ListSet : Set = struct
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add = List.cons
  let elements s = List.sort_uniq Stdlib.compare s
end
```

<!--
In that implementation, the `add` operation is now constant time, and the
`elements` operation is linearithmic time.
-->

在这个实现中，`add` 操作现在是常数时间，而 `elements` 操作是线性对数时间。
