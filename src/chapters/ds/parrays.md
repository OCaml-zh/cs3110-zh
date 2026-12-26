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
# Persistent Arrays
-->

# 持久化数组

<!--
OCaml's built-in `array` type offers constant-time get and set operations. But it is an ephemeral data structure. That leads to the question: could we have persistent arrays, and if so, how good of performance could we get?
-->

OCaml 内置的 `array` 【类型|Type】提供了常数时间的获取和设置操作，但它是一种【短暂数据结构|Ephemeral Data Structure】。
这就引出了一个问题：我们能否拥有【持久化数组|Persistent Array】？如果可以，我们能获得多好的性能？

<!--
Here is the interface we would like to implement:
-->

下面是我们想要实现的【接口|Interface】：

```{code-cell} ocaml
module type PersistentArray = sig
  type 'a t
  (** The type of persistent arrays whose elements have type ['a]. The
      array indexing is zero based, meaning that the first element is at
      index [0], and the last element is at index [n - 1], where [n] is 
      the length of the array. Any index less than [0] or greater
      than [n - 1] is out of bounds. *)

  val make : int -> 'a -> 'a t
  (** [make n x] is a persistent array of length [n], with each element
      initialized to [x]. Raises [Invalid_argument] if [n] is negative
      or too large for the system. *)

  val length : 'a t -> int
  (** [length a] is the number of elements in [a]. *)

  val get : 'a t -> int -> 'a
  (** [get a i] is the element at index [i] in [a]. Raises [Invalid_argument]
      if [i] is out of bounds. *)

  val set : 'a t -> int -> 'a -> 'a t
  (** [set a i x] is an array that stores [x] at index [i] and otherwise is
      the same as [a]. Raises: [Invalid_argument] if [i] is out of bounds. *)
end
```

<!--
That interface essentially the same as OCaml's `Array` module, but reduced to just four essential functions.
-->

这个【接口|Interface】本质上与 OCaml 的 `Array` 【模块|Module】相同，只是精简到了四个基本函数。

<!--
We'll next see three implementations of that interface. Each will achieve progressively better performance. Our final implementation is based on Conchon and Filliâtre (2007); see the end of this section for citations.
-->

接下来我们将看到该【接口|Interface】的三种实现，每一种的性能都会逐步提升。
我们的最终实现基于 Conchon 和 Filliâtre（2007）；参考文献见本节末尾。

<!--
## Copy-On-Set Arrays
-->

## 写入时复制数组

<!--
The easiest implementation of persistent arrays is to just make a copy of the entire array on each `set` operation. That way, old copies of the array persist—they are not changed by later `set` operations. Here is the implementation:
-->

【持久化数组|Persistent Array】最简单的实现是在每次 `set` 操作时复制整个数组。
这样，数组的旧副本就会保留下来——它们不会被后续的 `set` 操作改变。实现如下：

```{code-cell} ocaml
module CopyOnSetArray : PersistentArray = struct
  type 'a t = 'a array

  (** Efficiency: O(n). *)
  let make = Array.make

  (** Efficiency: O(1). *)
  let length = Array.length

  (** Efficiency: O(1). *)
  let get = Array.get
  
  (** Efficiency: O(n). *)
  let set a i x =
    let a' = Array.copy a in (* copy the array *)
    a'.(i) <- x; (* mutate one element *)
    a'
end
```

<!--
We pay a large price for `set` in this implementation: instead of $O(1)$ like `array`, it is $O(n)$. We'll improve on that in our next implementation.
-->

在这个实现中，我们为 `set` 付出了沉重的代价：它不像 `array` 那样是 $O(1)$，而是 $O(n)$。
我们将在下一个实现中对此进行改进。

```{note}
<!--
Before moving on, let's pause and consider one aspect of `CopyOnSetArray` that is different than any data structure we've seen before. The interface it satisfies is written in the functional style, but the implementation uses imperative features. Note that the `set` operation does not return `unit`; instead, it produces a new array out of an old array. Underneath the hood, it achieves that persistence despite using an ephemeral data structure, the `array`. A lesson we can learn is that it is possible to build persistent data structures in imperative languages using the features they provide. 
-->

在继续之前，让我们停下来思考一下 `CopyOnSetArray` 与我们之前见过的任何【数据结构|Data Structure】都不同的一个方面。
它所满足的【接口|Interface】是以函数式风格编写的，但【实现|Implementation】却使用了命令式特性。
请注意，`set` 操作并不返回 `unit`；相反，它从旧数组生成一个新数组。
在底层，尽管使用了【短暂数据结构|Ephemeral Data Structure】`array`，它仍然实现了【持久化|Persistent】。
我们可以从中得到的启示是：在命令式语言中，也可以利用其提供的特性来构建【持久化数据结构|Persistent Data Structure】。
```

<!--
## Version-Tree Arrays
-->

## 版本树数组

<!--
The expensive `set` operation in copy-on-set is doing way too much work. Even though only one array element is being changed, all of the array elements are copied. To achieve better performance, we could eliminate the copying and instead keep a little log of all the `set` operations that have occurred. Each entry in the log would need to record just one change that has been made. For example, suppose we had the following sequence of operations:
-->

写入时复制中昂贵的 `set` 操作做了太多无用功。即使只修改了一个数组元素，所有数组元素也都会被复制。
为了获得更好的性能，我们可以消除复制，转而保留一个记录所有已发生 `set` 操作的小日志。
日志中的每一条记录只需保存一次修改即可。例如，假设我们有以下操作序列：

```
let a0 = make 3 0
let a1 = set a0 1 7
let a2 = set a1 2 8
let a3 = set a1 2 9
```

<!--
Our log would say:

- `a0` is `[|0; 0; 0|]`. That takes linear space to store.
- `a1` is the same as `a0` except that index `1` is `7`. That takes only constant space to store.
- `a2` is the same as `a1` except that index `2` is `8`. Again, constant space.
- `a3` is the same as `a1` except that index `2` is `9`. Again, constant space.
-->

我们的日志会这样记录：

- `a0` 是 `[|0; 0; 0|]`。这需要线性空间来存储。
- `a1` 与 `a0` 相同，只是索引 `1` 处为 `7`。这只需要常数空间来存储。
- `a2` 与 `a1` 相同，只是索引 `2` 处为 `8`。同样，只需常数空间。
- `a3` 与 `a1` 相同，只是索引 `2` 处为 `9`。同样，只需常数空间。

<!--
Note how both `a2` and `a3` share the same base array `a1`, but diverge in different ways by setting index `2` to either `8` or `9`. So the structure of this log is best represented not as a list, but as a tree:
-->

请注意，`a2` 和 `a3` 共享同一个基础数组 `a1`，但分别通过将索引 `2` 设为 `8` 或 `9` 而向不同方向分叉。
因此，这份日志的结构最好不要表示为列表，而是表示为树：

```text
       (entry for a0)
             |
       (entry for a1)
       /            \
(entry for a2)     (entry for a3)
```

<!--
Each of the nodes in that tree tell us what different _versions_ of the array should be. That idea leads us to introduce the following tree type:
-->

该树中的每个节点都告诉我们数组的不同 **版本** 应该是什么样子。
这个想法促使我们引入以下树【类型|Type】：

```{code-cell} ocaml
type 'a version_tree =
  | Base of 'a array
  | Diff of int * 'a * 'a version_tree
```

<!--
A `Base` node contains the base version of the array; in our example above, that would be `a0`. A `Diff` node records a difference that is created by a `set` operation. The version tree for our example above would look like this:
-->

`Base` 【节点|Node】包含数组的基础版本；在上面的例子中，那就是 `a0`。
`Diff` 【节点|Node】记录由 `set` 操作创建的一处差异。上述例子的版本树如下所示：

```text
              (Base [|0; 0; 0|])      <---- a0
                      |
                  (Diff 1 7)          <---- a1
                 /          \
a2 ----> (Diff 2 8)        (Diff 2 9) <---- a3
```

<!--
The tree itself is shown in the middle of that diagram. The pointers for `a0` through `a3` are to individual nodes of that tree and capture each of the persistent versions of the array.
-->

树本身显示在图的中央。`a0` 到 `a3` 的指针分别指向该树的各个【节点|Node】，捕获了数组的每一个【持久化|Persistent】版本。

```{tip}
<!--
In understanding this version tree type, there is a possibly helpful analogy to association lists. Each of the `Diff` nodes is like a cons cell in an association list: both contain a pair of a key (the array index) and a value (the element at that index). Moreover each cons cell then continues onto another cons cell until eventually reaching the the base case of nil, just like a version tree eventually reaches the base case of a `Base` node. The `Base` node is a little more interesting than the empty list though, because it contains an entire array.
-->

在理解这种版本树【类型|Type】时，将其类比为【关联列表|Association List】可能会有所帮助。
每个 `Diff` 【节点|Node】都像关联列表中的一个 cons 单元：两者都包含一个【键|Key】（数组索引）和一个【值|Value】（该索引处的元素）组成的偶对。
此外，每个 cons 单元都会继续指向下一个 cons 单元，直到最终到达空列表这一【基本情况|Base Case】，
正如版本树最终会到达 `Base` 【节点|Node】这一【基本情况|Base Case】。
不过，`Base` 【节点|Node】比空列表更有趣一些，因为它包含了一整个数组。
```

<!--
**Set.** To implement `set a i x`, all we have to do is create a new `Diff` node:
-->

**设置** 要实现 `set a i x`，我们只需创建一个新的 `Diff` 【节点|Node】：

```{code-cell} ocaml
let set a i x = Diff (i, x, a)
```

<!--
The efficiency of that is merely $O(1)$, which is a great improvement over copy-on-set arrays.
-->

其效率仅为 $O(1)$，相比写入时复制数组是一个巨大的改进。

<!--
**Get.** To implement `get a i`, we just have to walk a path in the tree starting at `a` to find the first `Diff` that records a change in index `i`. If there never is such a change found, we can return the value at that index in the `Base` node:
-->

**获取** 要实现 `get a i`，我们只需从 `a` 开始沿树中的路径行进，寻找第一个记录了索引 `i` 变化的 `Diff`。
如果始终没有找到这样的变化，我们就可以返回 `Base` 【节点|Node】中该索引处的值：

```{code-cell} ocaml
let rec get a i =
  match a with
  | Base b -> b.(i)
  | Diff (j, v, a') ->
      if i = j then v else get a' i
```

<!--
The efficiency of that implementation is $O(k)$, where $k$ is the number of `set` operations that have been performed on the persistent array. In the worst case, all of those `set` operations were performed on a different index than we want to `get`, and they were all performed without creating any branches in the tree — for example, `make 2 0 |> set 0 1 |> set 0 2 |> ... |> set 0 k |> get 1`. Then the tree degenerates to a linked list, and `get` is forced to walk down the entire list to the `Base` node to find the original value.
-->

该实现的效率为 $O(k)$，其中 $k$ 是在该【持久化数组|Persistent Array】上已执行的 `set` 操作次数。
在最坏情况下，所有这些 `set` 操作都是针对与我们想要 `get` 的索引不同的位置进行的，并且它们都没有在树中产生分支——例如，
`make 2 0 |> set 0 1 |> set 0 2 |> ... |> set 0 k |> get 1`。
此时树退化为链表，`get` 被迫走完整个链表到达 `Base` 【节点|Node】才能找到原始值。

<!--
Note that $k$ might be much bigger or much smaller than $n$, the size of the array. So in improving the performance of `set`, we potentially worsened the performance of `get`. In our next implementation, we'll return to this issue and improve the performance of `get`.
-->

请注意，$k$ 可能比数组大小 $n$ 大得多，也可能小得多。
因此在提升 `set` 性能的同时，我们可能恶化了 `get` 的性能。
在下一个实现中，我们将回头解决这个问题并提升 `get` 的性能。

<!--
**Version-tree implementation.** Pulling it all together, here is an implementation of persistent arrays using version trees:
-->

**版本树实现** 将所有部分整合在一起，下面是使用版本树实现【持久化数组|Persistent Array】的代码：

```{code-cell} ocaml
module VersionTreeArray : PersistentArray = struct
  (** AF: A rep such as [Diff (i, x, Diff (j, y, Base a))] represents the 
      array [a] except element [j] is [y] and element [i] is [x]. If there 
      are multiple diffs for an index, the outermost wins. E.g.,
      [Diff (i, x, Diff (i, y, Base a))] represents an array whose 
      element [i] is [x], not [y]. *)
  type 'a t =
    | Base of 'a array
    | Diff of int * 'a * 'a t

  (** Efficiency: O(n). *)
  let make n x = Base (Array.make n x)

  (** Efficiency: O(k), where k is the number of [set] operations that have
      been performed on the array. *)
  let rec length = function
    | Base b -> Array.length b
    | Diff (_, _, a) -> length a

  (** Efficiency: O(k). *)
  let rec get a i =
    match a with
    | Base b -> b.(i)
    | Diff (j, x, a') ->
        if i = j then x else get a' i

  (** Efficiency: O(1). *)
  let set a i x = Diff (i, x, a)
end
```

<!--
## Rebasing Version-Tree Arrays
-->

## 重定基版本树数组

<!--
With version trees, we achieved constant-time `set` operations for a persistent array, but `get` operations were no longer constant time — they were $O(k)$ where $k$ was the number of `set` operations that had been performed. Is there a way to make both operations constant time while still being persistent? The answer is: almost! 
-->

借助版本树，我们为【持久化数组|Persistent Array】实现了常数时间的 `set` 操作，
但 `get` 操作不再是常数时间——它们变成了 $O(k)$，其中 $k$ 是已执行的 `set` 操作次数。
有没有办法在保持【持久化|Persistent】的同时让两个操作都是常数时间？答案是：几乎可以！

<!--
Right now, the original version of the array as stored in the `Base` node is _primary_ and always has constant-time access with `get`. We are going to introduce a new _rebasing_ operation that can make any other version of the array become primary. Then that version will have constant-time access with `get`, even though other versions will still be $O(k)$. When a version $v$ of an array is accessed (either with `length` or `set`), we will mutate the version tree to make $v$ primary. That means changing the `Base` node to store the contents according to $v$, and adjusting `Diff` nodes as needed to compensate for that change in the base.
-->

目前，存储在 `Base` 【节点|Node】中的原始版本数组是**主版本**，使用 `get` 访问始终是常数时间。
我们将引入一个新的**重定基**操作，使数组的任何其他版本都可以成为主版本。
这样，该版本使用 `get` 访问就是常数时间，尽管其他版本仍然是 $O(k)$。
当数组的某个版本 $v$ 被访问时（无论是通过 `length` 还是 `set`），我们将修改版本树以使 $v$ 成为主版本。
这意味着修改 `Base` 【节点|Node】以按 $v$ 存储内容，并根据需要调整 `Diff` 【节点|Node】以补偿基础版本的这一变化。

<!--
Since we will now be mutating trees, the representation type needs to change to add a level of indirection:
-->

由于现在我们将要修改树，【表示类型|Representation Type】需要更改以增加一层间接引用：

```{code-cell} ocaml
type 'a rebasing_tree = 'a node ref
and 'a node =
  | Base of 'a array
  | Diff of int * 'a * 'a rebasing_tree
```

<!--
**Make and set.** The `make` and `set` operations require just the insertion of a call to `ref` to adapt to the new representation type:
-->

**创建与设置** `make` 和 `set` 操作只需插入对 `ref` 的调用以适应新的【表示类型|Representation Type】：

```{code-cell} ocaml
let make n x = ref (Base (Array.make n x))
let set a i x = ref (Diff (i, x, a))
```

<!--
Their efficiency is unchanged: $O(n)$ for `make`, and $O(1)$ for `set`.
-->

它们的效率不变：`make` 为 $O(n)$，`set` 为 $O(1)$。

<!--
**Rebase.** To rebase a tree we introduce a new recursive helper function `rebase : 'a rebasing_tree -> 'a rebasing tree` such that `rebase t` mutates tree `t` to make the version of the array represented by `t` be primary. Therefore, when `rebase` returns `t` is guaranteed to be a ref to a `Base` node. 
-->

**重定基** 为了对树进行重定基，我们引入一个新的递归辅助函数 `rebase : 'a rebasing_tree -> 'a rebasing tree`，
使得 `rebase t` 修改树 `t`，将 `t` 所表示的数组版本设为主版本。
因此，当 `rebase` 返回时，`t` 保证是指向 `Base` 【节点|Node】的引用。

<!--
There are two cases to consider. First, if `t` is a ref to a `Base` node, then our work is already done. That version is already primary.
-->

有两种情况需要考虑。首先，如果 `t` 是指向 `Base` 【节点|Node】的引用，那么我们的工作已经完成了。该版本已经是主版本。

<!--
Second, if `t` is a ref to a `Diff` node, then we have work to do. That node has the form `Diff(i, x, t')` where `t'` represents another version of the array. We call `rebase` on `t'` to make it primary; after that, `t'` must be a ref to a `Base` node. That means we have the following situation, where `a` is an array:
-->

其次，如果 `t` 是指向 `Diff` 【节点|Node】的引用，那么我们就需要做一些工作。
该节点的形式为 `Diff(i, x, t')`，其中 `t'` 表示数组的另一个版本。
我们对 `t'` 调用 `rebase` 使其成为主版本；此后，`t'` 必然是指向 `Base` 【节点|Node】的引用。
这意味着我们有如下情况，其中 `a` 是一个数组：

```text
t  ---> Diff (i, x, t')
t' ---> Base a
```

<!--
To make `t` primary, we just need to swap those nodes around, as well as swap the values found at index `i`. Suppose that in the `Base` node `a.(i)` is `y`. We mutate `a.(i)` to be `x`; let's call that array `a'`. And we create a new `Diff` node with `y`:
-->

要使 `t` 成为主版本，我们只需交换这两个节点，并交换索引 `i` 处的值。
假设在 `Base` 【节点|Node】中 `a.(i)` 是 `y`。我们将 `a.(i)` 修改为 `x`；称该数组为 `a'`。
然后我们用 `y` 创建一个新的 `Diff` 【节点|Node】：

```text
t  ---> Base a'
t' ---> Diff (i, y, t)
```

<!--
Now `t` is primary and represents the same version of the array as it did before the rebase.
-->

现在 `t` 是主版本，并且表示与重定基之前相同的数组版本。

<!--
Here is the code that implements rebasing:
-->

下面是实现重定基的代码：

```{code-cell} ocaml
let rec rebase a =
  match !a with
  | Base b -> b
  | Diff (i, x, a') ->
      let b = rebase a' in
      let old_x = b.(i) in
      b.(i) <- x;
      a := Base b;
      a' := Diff (i, old_x, a);
      b
```

<!--
The efficiency of `rebase` is $O(k)$, because there could be up to $k$ `Diff` nodes between `t` and its original `Base`. Immediately after calling `rebase t`, any further calls to `rebase t` will be only $O(1)$, because `t` is now primary. 
-->

`rebase` 的效率为 $O(k)$，因为在 `t` 与其原始 `Base` 之间最多可能有 $k$ 个 `Diff` 【节点|Node】。
在调用 `rebase t` 之后，紧接着对 `rebase t` 的任何后续调用都只需 $O(1)$，因为 `t` 现在已经是主版本了。

<!--
**Get and length.** Now that we have `rebase`, there is only a small modification needed to `length` and `get` to call `rebase`:
-->

**获取与长度** 有了 `rebase` 之后，只需对 `length` 和 `get` 做少量修改以调用 `rebase`：

```{code-cell} ocaml
let length a = Array.length (rebase a)
let get a i = (rebase a).(i)
```

<!--
The efficiency of these is the same as `rebase`: $O(k)$ on the first call, then $O(1)$ on future calls as long as no other version of the array has been accessed in the mean time.
-->

它们的效率与 `rebase` 相同：首次调用为 $O(k)$，只要在此期间没有访问数组的其他版本，后续调用就都是 $O(1)$。

<!--
**Rebasing version-tree implementation:** Pulling it all together, here is an implementation of persistent arrays using rebasing version trees:
-->

**重定基版本树实现** 将所有部分整合在一起，下面是使用重定基版本树实现【持久化数组|Persistent Array】的代码：

```{code-cell} ocaml
module RebasingVersionTreeArray : PersistentArray = struct
  type 'a t = 'a node ref
  (** See [VersionTreeArray]. *)

  and 'a node =
    | Base of 'a array
    | Diff of int * 'a * 'a t

  (** Efficiency: O(n). *)
  let make n x = ref (Base (Array.make n x))

  (** Efficiency: O(k), where k is the number of diffs between this version
      of the array and its base. At most, that is the number of [set] 
      operations performed on all versions of the array. If there aren't 
      any diffs, O(1). After a [rebase], remains O(1) until a different 
      version of the array is accessed. Not tail recursive. *)
  let rec rebase a =
    match !a with
    | Base b -> b
    | Diff (i, x, a') ->
        let b = rebase a' in
        let old_x = b.(i) in
        b.(i) <- x;
        a := Base b;
        a' := Diff (i, old_x, a);
        b

  (** Efficiency: Same as [rebase]. *)
  let length a = Array.length (rebase a)

  (** Efficiency: Same as [rebase]. *)
  let get a i = (rebase a).(i)

  (** Efficiency: O(1). *)
  let set a i v = ref (Diff (i, v, a))
end
```

<!--
With rebasing we now have $O(1)$ `get` and `set` operations on the primary (most recently accessed version) of the array. We pay an $O(k)$ price to change to a new primary version, but after that, access to it remains $O(1)$ until another rebase occurs.
-->

通过重定基，我们现在在数组的主版本（最近访问的版本）上拥有了 $O(1)$ 的 `get` 和 `set` 操作。
切换到新的主版本需要付出 $O(k)$ 的代价，但在此之后，对它的访问保持 $O(1)$，直到另一次重定基发生。

<!--
## Citations
-->

## 参考文献

<!--
Our final implementation is most similar to that of Sylvain Conchon and Jean-Christophe Filliâtre (_A persistent union-find data structure_, ACM Workshop on ML, 2007). They credit Henry Baker for the idea of version trees (Shallow binding in LISP 1.5, _CACM_ 21:7, 1978) and rebasing (Shallow binding makes functional arrays fast, _SIGPLAN Not._, 26(8):145-147, 1991).
-->

我们的最终实现与 Sylvain Conchon 和 Jean-Christophe Filliâtre（*A persistent union-find data structure*，ACM Workshop on ML，2007）的实现最为相似。
他们将版本树的思想归功于 Henry Baker（Shallow binding in LISP 1.5，*CACM* 21:7，1978），也将重定基的思想归功于他（Shallow binding makes functional arrays fast，*SIGPLAN Not.*，26(8):145-147，1991）。
