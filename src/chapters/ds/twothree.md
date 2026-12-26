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
# Two-Three Trees
-->

# 2-3 树

<!--
A *two-three tree*, or *2-3 tree*, is another balanced tree data structure that can be used to implement sets and maps.
Like red-black trees, the 2-3 tree achieves logarithmic time performance while avoiding mutability.
John Hopcroft is credited with the invention of 2-3 trees by Cormen et al. in *Introduction to Algorithms*, 1990, p. 280.
-->

【2-3 树|Two-Three Tree】是另一种可用于实现集合和映射的平衡树【数据结构|Data Structure】。
与红黑树一样，2-3 树在避免可变性的同时实现了对数时间性能。
Cormen 等人在 *Introduction to Algorithms*（1990，第 280 页）中将 2-3 树的发明归功于 John Hopcroft。

<!--
## Representation Type
-->

## 表示类型

<!--
The 2-3 tree generalizes the binary tree, in that every node in a 2-3 tree either has two children or three children.
Those are called *2-nodes* and *3-nodes*, respectively.
A 2-node contains one value, and a 3-node contains two values:
-->

2-3 树推广了【二叉树|Binary Tree】，因为 2-3 树中的每个节点要么有两个子节点，要么有三个子节点。
它们分别称为【2-节点|2-Node】和【3-节点|3-Node】。
一个 2-节点包含一个值，一个 3-节点包含两个值：

```{code-cell} ocaml
type 'a t =
  | Leaf
  | Two of {
      lt : 'a t; (* left subtree *)
      v : 'a;    (* value *)
      rt : 'a t  (* right subtree *)
    }
  | Three of {
      lt : 'a t; (* left subtree *)
      vl : 'a;   (* left value *)
      mt : 'a t; (* middle subtree *)
      vr : 'a;   (* right value *)
      rt : 'a t  (* right subtree *)
    }

let empty = Leaf
```

<!--
When used to represent a set, the abstraction function is that the elements in the set are values (of type `'a`) stored in the nodes.
-->

当用于表示集合时，抽象函数为：集合中的元素就是存储在节点中的值（类型为 `'a`）。

<!--
The representation invariant for a 2-3 tree has two pieces.
The first piece is the *ordering invariant*, which generalizes the BST invariant.
The ordering invariant says:

- For any two-node `{lt; v; rt}`, the values are ordered `lt < v < rt`, where by `lt < v` we mean that all the values in `lt` are less than `v`, and symmetrically for `v < rt`.

- For any three-node `{lt; vl; mt; vr; rt}`, the values are ordered `lt < vl < mt < vr < rt`.
-->

2-3 树的表示不变式包含两部分。
第一部分是【有序性不变式|Ordering Invariant】，它推广了【BST 不变式|BST Invariant】。
有序性不变式指出：

- 对于任意 2-节点 `{lt; v; rt}`，值的顺序为 `lt < v < rt`，其中 `lt < v` 表示 `lt` 中的所有值都小于 `v`，`v < rt` 对称定义。

- 对于任意 3-节点 `{lt; vl; mt; vr; rt}`，值的顺序为 `lt < vl < mt < vr < rt`。

<!--
The second piece of the representation invariant is the *balance invariant*, which can be stated in three equivalent ways:

1. Every leaf in the tree is at the same depth.
2. Every sibling in the tree is at the same height.
3. Every full path (that is, from the root to a leaf) in the tree has the same length.
-->

表示不变式的第二部分是【平衡不变式|Balance Invariant】，它可以用三种等价的方式表述：

1. 树中的每个叶子都位于相同的深度。
2. 树中的每个兄弟节点都具有相同的高度。
3. 树中的每条完整路径（即从根到叶子的路径）都具有相同的长度。

<!--
The latter is perhaps the most useful way to state the balance invariant if we want to compare to red-black trees.
Recall that red-black trees permitted path lengths to differ by up to a factor of two.
Thus, 2-3 trees are more strict about balance than red-black trees.
-->

如果想与红黑树比较，最后一种表述或许是最有用的。
回想一下，红黑树允许路径长度最多相差两倍。
因此，2-3 树对平衡性的要求比红黑树更严格。

<!--
The length of every full path in a 2-3 tree is logarithmic in the number of nodes in the tree, which will yield logarithmic time operations.
-->

2-3 树中每条完整路径的长度都与树中节点数成对数关系，这将带来对数时间的操作。

<!--
## Membership
-->

## 成员检查

<!--
To check for membership in a 2-3 tree, we use a generalization of the algorithm for BST membership.
The ordering invariant tells us, at each branch, which direction to go to look for an element.
-->

为了检查 2-3 树中的成员资格，我们使用 BST 成员检查算法的推广版本。
有序性不变式会在每个分支处告诉我们应该往哪个方向寻找元素。

```{code-cell} ocaml
let rec mem x = function
 | Leaf -> false
 | Two { lt; v; rt } ->
     if x < v then mem x lt else if x > v then mem x rt else true
 | Three { lt; vl; mt; vr; rt } ->
     if x < vl then mem x lt
     else if x > vr then mem x rt
     else if x > vl && x < vr then mem x mt
     else true
```

<!--
## Insertion: Appel's Algorithm
-->

## 插入：Appel 算法

<!--
To insert an element, as usual we use the same search procedure as in `mem` to find where the element ought to be.
If the element is already in the tree, no change is made.
If the element is not already in the tree, the search ends at a leaf.
But how can we insert the new element at that leaf while maintaining the balance invariant?
The following algorithm for accomplishing that task may be folklore; if any readers know a solid citation for it, please let us know.
But for now, since Michael Clarkson learned it from Andrew Appel, we will call it Appel's algorithm.
-->

要插入一个元素，我们照常使用与 `mem` 相同的搜索过程来找到该元素应该所在的位置。
如果元素已经在树中，则不做任何修改。
如果元素不在树中，搜索会在一个叶子处结束。
但是，我们如何在保持平衡不变式的前提下，在该叶子处插入新元素呢？
完成这一任务的以下算法可能是民间流传的技巧；如果读者知道它的确切文献出处，请告知我们。
但就目前而言，由于 Michael Clarkson 是从 Andrew Appel 那里学到的，我们将它称为 Appel 算法。

<!--
With Appel's algorithm, we transform the leaf at which the search ends into a new 2-node with no children that contains the inserted value.
That maintains the ordering invariant, but in general violates the balance invariant, because the new 2-node causes the length of the search path to grow by one.
Another way to put that is: the height of the tree grows by one.
-->

在 Appel 算法中，我们将搜索结束处的叶子转换成一个新的、没有非叶子节点且包含待插入值的 2-节点。
这维持了有序性不变式，但通常违反了平衡不变式，因为新的 2-节点使搜索路径的长度增加了 1。
换句话说：树的高度增加了 1。

<!--
So, we recurse back up the tree to restore the balance invariant and ensure that all paths have the same length.
The goal is to find a place to *absorb* the change in height, if possible.
Since we just created a new 2-node, as we recurse up, there are two cases to consider:
the parent of the new node is a 2-node, in which case we perform a *merge* operation; or it is a 3-node, in which case we perform a *split* operation.
Those operations work as described below.
-->

因此，我们沿树向上递归以恢复平衡不变式，确保所有路径长度相同。
目标是如果可能的话，找到一个地方来【吸收|Absorb】高度的变化。
由于我们刚刚创建了一个新的 2-节点，在向上递归时，有两种情况需要考虑：
新节点的父节点是一个 2-节点，此时我们执行【合并|Merge】操作；或者它是一个 3-节点，此时我们执行【分裂|Split】操作。
这些操作的工作方式如下所述。

<!--
### Merge
-->

### 合并

<!--
Recall that the problem we're trying to solve is that a 2-node may have become too tall &mdash; its height might be one greater than that of its siblings.
Let's call such a 2-node a *tall* node.
Below, the nodes marked with asterisks are tall nodes.
If a tall 2-node has a 2-node parent, then the parent can absorb the change in height by itself becoming a 3-node.
This is shown in the diagram below:
-->

回想一下，我们试图解决的问题是某个 2-节点可能变得过高——它的高度可能比它的兄弟节点大 1。
我们将这样的 2-节点称为【过高|Tall】节点。
下图中用星号标记的节点就是过高节点。
如果一个过高的 2-节点有一个 2-节点作为父节点，那么父节点就可以通过自身变成一个 3-节点来吸收高度变化。如图所示：

```text
    y              x,y              x
   / \           /  |  \           / \
 *x*  c   ==>   a   b   c  <==    a  *y*
 / \                                 / \
a   b                               b   c
```

<!--
In that diagram, `a`, `b`, and `c` represent subtrees.
There are two cases: merging a tall node `*x*` from the left, and merging a tall node `*y*` from the right.
In either case, the tall node's value is merged into its parent, which transforms the parent from a 2-node into a 3-node.
The extra height is absorbed, thus restoring the balance invariant.
-->

在该图中，`a`、`b` 和 `c` 表示子树。
有两种情况：从左侧合并过高节点 `*x*`，以及从右侧合并过高节点 `*y*`。
无论哪种情况，过高节点的值都会合并到其父节点中，使父节点从 2-节点变成 3-节点。
额外的高度被吸收，从而恢复了平衡不变式。

<!--
After a merge occurs, we're done with the insertion operation and can recurse all the way back up to the root without making further changes.
-->

合并发生后，插入操作就完成了，我们可以一路递归返回到根节点而无需再做任何修改。

<!--
### Split
-->

### 分裂

<!--
What if a tall 2-node has a 3-node parent?
Then we can't merge, because that would create a 4-node.
-->

如果一个过高的 2-节点有一个 3-节点作为父节点怎么办？
那么我们就不能合并，因为那样会产生一个 4-节点。

```{Note}
<!--
There are such things as *2-3-4 trees*, and perhaps surprisingly they are closely related to red-black trees.
But here we will stick with 2-3 trees.
-->

确实存在【2-3-4 树|2-3-4 Tree】这种东西，而且也许令人惊讶的是，它们与红黑树密切相关。
但在这里我们将只讨论 2-3 树。
```

<!--
Instead, we *split* the 3-node parent into two 2-nodes.
Together with the already existing tall 2-node, that changes a tree with two 2-nodes and one 3-node into a tree with three 2-nodes, as shown below:
-->

相反，我们将 3-节点父节点【分裂|Split】成两个 2-节点。
结合已有的过高 2-节点，这就把一棵包含两个 2-节点和一个 3-节点的树变成了包含三个 2-节点的树，如下图所示：

```text
    y,z             *y*              x,y
   / | \           /   \            / | \
 *x* c  d  ==>    x     z    <==   a  b *z*
 / \             / \   / \              / \
a   b           a   b c   d            c   d

                     ⇑

                    x,z
                   / | \
                  a *y* d
                    / \
                   b   c
```

<!--
There are three cases to consider: splitting to accomodate a tall node from the left (`*x*`), the middle (`*y*`), or the right (`*z*`).
In all cases, after the split, we have made progress.
All of the children of the tree rooted at `*y*` now have the same height, so balance has been restored within the subtree rooted at `*y*`.
However, node `*y*` has become *tall*.
If `*y*` is the root of the entire tree, that is not a problem: the invariants still hold.
But if `*y*` is not the root, then `*y*` has some sibling node, and `*y*` has become taller than that sibling.
To fix that, we need to recurse upwards.
Either `*y*`'s parent node will perform a merge and absorb the difference in height; or, the parent will perform a split, itself become tall, and propagate the difference in height further upwards.
-->

有三种情况需要考虑：分裂以容纳来自左侧（`*x*`）、中间（`*y*`）或右侧（`*z*`）的过高节点。
在所有情况下，分裂之后我们都取得了进展。
以 `*y*` 为根的树的所有子节点现在都具有相同的高度，因此以 `*y*` 为根的子树内部已经恢复了平衡。
然而，节点 `*y*` 变成了**过高**节点。
如果 `*y*` 是整棵树的根，那就不是问题：不变式依然成立。
但如果 `*y*` 不是根，那么 `*y*` 就有某个兄弟节点，且 `*y*` 变得比那个兄弟节点更高了。
要修复这一点，我们需要向上递归。
`*y*` 的父节点要么执行合并并吸收高度差；要么执行分裂，使自身变为过高节点，并将高度差继续向上传播。

<!--
### Finishing Insertion
-->

### 完成插入

<!--
To review, we decided to create a tall 2-node any time we inserted a new value.
We saw that a tall 2-node could be merged into a 2-node parent, thus restoring balance; or, a 3-node parent could be split, thus creating a new tall 2-node whose height we continue to try to absorb higher in the tree.
Note that we have never produced a tall 3-node as a result of any of these insert, merge, or split operations.
Therefore, we do not have to consider any cases for merging or splitting with a tall 3-node.
That means we've finished designing the algorithm.
-->

回顾一下，我们决定在每次插入新值时都创建一个过高的 2-节点。
我们看到，过高的 2-节点可以合并到 2-节点父节点中，从而恢复平衡；
或者可以将 3-节点父节点分裂，从而产生一个新的过高 2-节点，然后我们继续尝试在树的更高处吸收其高度。
请注意，这些插入、合并或分裂操作从未产生过一个过高的 3-节点。
因此，我们不必考虑与过高 3-节点进行合并或分裂的任何情况。
这意味着我们已经完成了该算法的设计。

<!--
We can implement insertion as shown below.
Each helper function returns a pair of a tree and a boolean, where the boolean indicates whether the tree has grown or not &mdash; that is, whether the root of the returned tree is tall.
(Another way to implement that would be to introduce a custom variant type to track whether the tree grows.)
-->

我们可以按如下方式实现插入。
每个辅助函数返回一棵树和一个布尔值组成的偶对，其中布尔值表示树是否长高了——即返回树的根节点是否是过高的。
（另一种实现方式是引入一个自定义变体类型来跟踪树是否长高。）

<!--
The code is considerably longer than red-black tree insertion.
In part that's because of all the comments we've added to explain it.
But also, having two different node shapes (2-node vs. 3-node) inherently makes the code more complicated, and using records instead of tuples for the data carried by the nodes makes the code more verbose.
Considerably more succinct implementations are possible.
-->

这段代码比红黑树插入长得多。
部分原因在于我们添加了很多注释来解释它。
此外，拥有两种不同的节点形状（2-节点 vs. 3-节点）本身就让代码更复杂，而且用记录体而非元组来表示节点携带的数据也让代码更冗长。
其实完全可以写出简洁得多的实现。

```{code-cell} ocaml
let impossible () = failwith "impossible: grow returns Two"

(** [ins x t] inserts [x] into [t] using Appel's algorithm. Returns:
    [new_t, grew], where [new_t] is the new tree (including [x]) and [grew] is
    whether the tree height grew. *)
let rec ins (x : 'a) (t : 'a t) : 'a t * bool =
  match t with
  | Leaf ->
      (* Insertion into a leaf creates a new 2-node, which grows the
          height. *)
      (Two { lt = Leaf; v = x; rt = Leaf }, true)
  | Two { lt; v; rt } ->
      if x = v then
        (* If [x] is already in the tree, no change is needed. *)
        (t, false)
      else
        (* Otherwise, insert [x] into the left or right subtree, and
            incorporate the current 2-node into the result *)
        ins_sub2 x lt v rt
  | Three { lt; vl; mt; vr; rt } ->
      if x = vl || x = vr then
        (* If [x] is already in the tree, no change is needed. *)
        (t, false)
      else
        (* Otherwise, insert [x] into the left, middle, or right subtree, and
            incorporate the current 3-node into the result*)
        ins_sub3 x lt vl mt vr rt

(** [ins_sub2 x lt v rt] inserts [x] into one of the subtrees of a 2-node,
    where that two-node is [Two {lt; v; rt}]. Returns [new_t, grew], where
    [new_t] is the new tree (including [lt], [v], and [rt]) and [grew] is
    whether the tree height grew as a result of the insert. Requires:
    [x <> v]. *)
and ins_sub2 (x : 'a) (lt : 'a t) (v : 'a) (rt : 'a t) : 'a t * bool =
  if x < v then
    (* [x] belongs in [lt]. *)
    ins_sub2_left x lt v rt
  else if x > v then (* [x] belongs in [rt]. *)
    ins_sub2_right x lt v rt
  else
    (* [x] belongs in neither [lt] nor [rt], but then we should never have
        called [ins_sub2] on it. *)
    failwith "precondition violated"

(** [ins_sub2_left x lt v rt] inserts [x] into the left subtree of a 2-node,
    where that two-node is [Two {lt; v; rt}]. Returns [new_t, grew], where
    [new_t] is the new tree (including [lt], [v], and [rt]) and [grew] is
    whether the tree height grew as a result of the insert. *)
and ins_sub2_left (x : 'a) (lt : 'a t) (v : 'a) (rt : 'a t) : 'a t * bool =
  match ins x lt with
  | new_lt, false ->
      (* [x] was inserted into [lt] without growing the height, so we can
          safely reattach the resulting subtree without doing any more work to
          rebalance. *)
      (Two { lt = new_lt; v; rt }, false)
  | Two { lt = child_lt; v = child_v; rt = child_rt }, true ->
      (* [x] was inserted into [lt], and that caused [lt] to grow in height
          and have a 2-node at its root. We can merge that 2-node into the
          current 2-node to form a 3-node, which absorbs the change in
          height. *)
      (Three { lt = child_lt; vl = child_v; mt = child_rt; vr = v; rt }, false)
  | _, true ->
      (* Growth must produce a 2-node at the root, which would have been
          handled by the previous branch. *)
      impossible ()

(** [ins_sub2_right x lt v rt] inserts [x] into the right subtree of a 2-node,
    where that two-node is [Two {lt; v; rt}]. Returns [new_t, grew], where
    [new_t] is the new tree (including [lt], [v], and [rt]) and [grew] is
    whether the tree height grew as a result of the insert. *)
and ins_sub2_right (x : 'a) (lt : 'a t) (v : 'a) (rt : 'a t) : 'a t * bool =
  match ins x rt with
  | new_rt, false ->
      (* [x] was inserted into [rt] without growing the height, so we can
          safely reattach the resulting subtree without doing any more work to
          rebalance. *)
      (Two { lt; v; rt = new_rt }, false)
  | Two { lt = child_lt; v = child_v; rt = child_rt }, true ->
      (* [x] was inserted into [rt], and that caused [rt] to grow in height
          and have a 2-node at its root. We can merge that 2-node into the
          current 2-node to form a 3-node, which absorbs the change in
          height. *)
      (Three { lt; vl = v; mt = child_lt; vr = child_v; rt = child_rt }, false)
  | _, true -> impossible ()

(** [ins_sub3 x lt vl mt vr rt] inserts [x] into one of the subtrees of a
    3-node, where that 3-node is [Three {lt; vl; mt; vr; rt}]. Returns
    [new_t, grew], where [new_t] is the new tree (including [lt], [vl], [mt],
    [vr], and [rt]) and [grew] is whether the tree height grew as a result of
    the insert. Requires: [x <> vl && x <> vr]. *)
and ins_sub3 (x : 'a) (lt : 'a t) (vl : 'a) (mt : 'a t) (vr : 'a) (rt : 'a t)
    : 'a t * bool =
  if x < vl then
    (* [x] belongs in [lt]. *)
    ins_sub3_left x lt vl mt vr rt
  else if x > vr then
    (* [x] belongs in [rt]. *)
    ins_sub3_right x lt vl mt vr rt
  else if x > vl && x < vr then
    (* [x] belongs in [mt]. *)
    ins_sub3_middle x lt vl mt vr rt
  else
    (* [x] belongs in neither [lt] nor [mt] nor [rt], but then we should never
        have called [ins_sub3] on it. *)
    failwith "precondition violated"

(** [ins_sub3_left x lt vl mt vr rt] inserts [x] into the left subtree of a
    3-node, where that 3-node is [Three {lt; vl; mt; vr; rt}]. Returns
    [new_t, grew], where [new_t] is the new tree (including [lt], [vl], [mt],
    [vr], and [rt]) and [grew] is whether the tree height grew as a result of
    the insert. *)
and ins_sub3_left
    (x : 'a)
    (lt : 'a t)
    (vl : 'a)
    (mt : 'a t)
    (vr : 'a)
    (rt : 'a t) : 'a t * bool =
  match ins x lt with
  | new_lt, false ->
      (* [x] was inserted into [lt] without growing the height, so we can
          safely reattach the resulting subtree without doing any more work to
          rebalance. *)
      (Three { lt = new_lt; vl; mt; vr; rt }, false)
  | Two { lt = child_lt; v = child_v; rt = child_rt }, true ->
      (* [x] was inserted into [lt], and that caused [lt] to grow in height
          and have a 2-node at its root. We cannot merge that 2-node into the
          current 3-node. Instead, we split the 3-node into 2-nodes, which
          causes the growth to continue upward in the tree. *)
      ( Two
          {
            lt = Two { lt = child_lt; v = child_v; rt = child_rt };
            v = vl;
            rt = Two { lt = mt; v = vr; rt };
          },
        true )
  | _, true ->
      (* Growth must produce a 2-node at the root, which would have been
          handled by the previous branch. *)
      impossible ()

(** [ins_sub3_right x lt vl mt vr rt] inserts [x] into the right subtree of a
    3-node, where that 3-node is [Three {lt; vl; mt; vr; rt}]. Returns
    [new_t, grew], where [new_t] is the new tree (including [lt], [vl], [mt],
    [vr], and [rt]) and [grew] is whether the tree height grew as a result of
    the insert. *)
and ins_sub3_right
    (x : 'a)
    (lt : 'a t)
    (vl : 'a)
    (mt : 'a t)
    (vr : 'a)
    (rt : 'a t) : 'a t * bool =
  match ins x rt with
  | new_rt, false ->
      (* [x] was inserted into [rt] without growing the height, so we can
          safely reattach the resulting subtree without doing any more work to
          rebalance. *)
      (Three { lt; vl; mt; vr; rt = new_rt }, false)
  | Two { lt = child_lt; v = child_v; rt = child_rt }, true ->
      (* [x] was inserted into [rt], and that caused [rt] to grow in height
          and have a 2-node at its root. We cannot merge that 2-node into the
          current 3-node. Instead, we split the 3-node into 2-nodes, which
          causes the growth to continue upward in the tree. *)
      ( Two
          {
            lt = Two { lt; v = vl; rt = mt };
            v = vr;
            rt = Two { lt = child_lt; v = child_v; rt = child_rt };
          },
        true )
  | _, true ->
      (* Growth must produce a 2-node at the root, which would have been
          handled by the previous branch. *)
      impossible ()

(** [ins_sub3_middle x lt vl mt vr rt] inserts [x] into the middle subtree of
    a 3-node, where that 3-node is [Three {lt; vl; mt; vr; rt}]. Returns
    [new_t, grew], where [new_t] is the new tree (including [lt], [vl], [mt],
    [vr], and [rt]) and [grew] is whether the tree height grew as a result of
    the insert. *)
and ins_sub3_middle
    (x : 'a)
    (lt : 'a t)
    (vl : 'a)
    (mt : 'a t)
    (vr : 'a)
    (rt : 'a t) : 'a t * bool =
  match ins x mt with
  | new_mt, false ->
      (* [x] was inserted into [mt] without growing the height, so we can
          safely reattach the resulting subtree without doing any more work to
          rebalance. *)
      (Three { lt; vl; mt = new_mt; vr; rt }, false)
  | Two { lt = child_lt; v = child_v; rt = child_rt }, true ->
      (* [x] was inserted into [mt], and that caused [mt] to grow in height
          and have a 2-node at its root. We cannot merge that 2-node into the
          current 3-node. Instead, we split the 3-node into 2-nodes, which
          causes the growth to continue upward in the tree. *)
      ( Two
          {
            lt = Two { lt; v = vl; rt = child_lt };
            v = child_v;
            rt = Two { lt = child_rt; v = vr; rt };
          },
        true )
  | _, true ->
      (* Growth must produce a 2-node at the root, which would have been
          handled by the previous branch. *)
      impossible ()

let insert x s =
  let new_tree, _grew = ins x s in
  new_tree
```
