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
# Red-Black Trees
-->

# 红黑树

{{ video_embed | replace("%%VID%%", "uOKHuYloCsI")}}

<!--
As we've now seen, hash tables are an efficient data structure for implementing
a map ADT. They offer amortized, expected constant-time performance&mdash;which
is a subtle guarantee because of those "amortized" and "expected" qualifiers we
have to add. Hash tables also require mutability to implement.  As functional
programmers, we prefer to avoid mutability when possible.
-->

正如我们现在所看到的，哈希表是实现【映射|Map】抽象数据类型的一种高效【数据结构|Data Structure】。
它们提供了摊还的、期望常数时间的性能——由于必须加上「摊还」和「期望」这两个限定词，这是一个微妙的保证。
此外，哈希表的实现还需要【可变|Mutable】性。作为函数式程序员，我们尽可能倾向于避免可变性。

<!--
So, let's investigate how to implement functional maps. One of the best data
structures for that is the *red-black tree*, which is a kind of balanced binary
search tree that offers worst-case logarithmic performance. So on one hand the
performance is somewhat worse than hash tables (logarithmic vs. constant), but
on the other hand we don't have to qualify the performance with words like
"amortized" and "expected". Logarithmic is actually still plenty efficient for
even very large workloads. And, we get to avoid mutability!
-->

因此，让我们探讨如何实现函数式【映射|Map】。
其中最好的数据结构之一是【红黑树|Red-Black Tree】，它是一种平衡二叉搜索树，提供最坏情况下的对数时间性能。
一方面，它的性能略逊于哈希表（对数级 vs. 常数级）；但另一方面，我们不必用「摊还」和「期望」之类的词来限定它的性能。
即使对于非常庞大的工作负载，对数时间实际上也已经足够高效了。而且，我们还能避免可变性！

<!--
## Binary Search Trees
-->

## 二叉搜索树

{{ video_embed | replace("%%VID%%", "Xx9V5vrkjJA")}}

<!--
A **binary search tree** (BST) is a binary tree with the following
representation invariant:

> For any node *n*, every node in the left subtree of *n* has a value less than
> *n*'s value, and every node in the right subtree of *n* has a value greater
> than *n*'s value.

We call that the *BST Invariant*.
-->

【二叉搜索树|Binary Search Tree】（BST）是一种满足以下表示不变式的【二叉树|Binary Tree】：

> 对于任意【节点|Node】`n`，`n` 的左【子树|Subtree】中的每个节点的值都小于 `n` 的值，
> 而 `n` 的右子树中的每个节点的值都大于 `n` 的值。

我们称之为【BST 不变式|BST Invariant】。

<!--
Here is code that implements a couple of operations on a BST:
-->

下面是在 BST 上实现几个操作的代码：

```{code-cell} ocaml
type 'a tree = Node of 'a * 'a tree * 'a tree | Leaf

(** [mem x t] is [true] iff [x] is a member of [t]. *)
let rec mem x = function
  | Leaf -> false
  | Node (y, l, r) ->
    if x < y then mem x l
    else if x > y then mem x r
    else true

(** [insert x t] is [t] with [x] inserted as a member. *)
let rec insert x = function
  | Leaf -> Node (x, Leaf, Leaf)
  | Node (y, l, r) as t ->
    if x < y then Node (y, insert x l, r)
    else if x > y then Node (y, l, insert x r)
    else t
```

<!--
What is the running time of those operations? Since `insert` is just a `mem`
with an extra constant-time node creation, we focus on the `mem` operation.
-->

这些操作的运行时间是多少？由于 `insert` 只是在 `mem` 的基础上多了一次常数时间的节点创建，因此我们重点关注 `mem` 操作。

{{ video_embed | replace("%%VID%%", "pFUJgaYUH6o")}}

<!--
The running time of `mem` is $O(h)$, where $h$ is the height of the tree,
because every recursive call descends one level in the tree. What's the
worst-case height of a tree? It occurs with a tree of $n$ nodes all in a single
long branch&mdash;imagine adding the numbers 1,2,3,4,5,6,7 in order into the
tree. So the worst-case running time of `mem` is still $O(n)$, where $n$ is the
number of nodes in the tree.
-->

`mem` 的运行时间是 $O(h)$，其中 $h$ 是树的高度，因为每次递归调用都会在树中下降一层。
树在最坏情况下的高度是多少？当一棵树的 $n$ 个节点全都在一条长分支上时就会出现最坏情况——想象一下按顺序将数字 1,2,3,4,5,6,7 插入树中。
因此，`mem` 的最坏情况运行时间仍然是 $O(n)$，其中 $n$ 是树中的节点数。

<!--
What is a good shape for a tree that would allow for fast lookup?
A *perfect binary tree*, in which every leaf is at the bottom level, has the smallest possible height for the number of nodes in it.
Consider this perfect tree:
-->

什么样的树形才能实现快速查找呢？
【满二叉树|Perfect Binary Tree】（每个【叶子|Leaf】都在最底层）在给定节点数的情况下具有最小可能的高度。
考虑这棵满二叉树：

```ocaml
Node (2, Node (1, Leaf, Leaf), Node (3, Leaf, Leaf))
```

<!--
We can draw it like this, where `.` indicates a `Leaf`, and where we depict the height of each level of the tree:
-->

我们可以把它画成下面这样，其中 `.` 表示 `Leaf`，并在右侧标出树每一层的高度：

```
                     Height
        2              2
       / \
     1     3           1
    / \   / \
   .   . .   .         0
```

<!--
The number of nodes $n$ in a perfect binary tree is exponential in the tree's height $h$.
(Note that by "node" here we specifically mean `Node` not `Leaf`.)
In particular, $n = 2^h - 1$ (which is a fact that we could prove by induction).
Therefore $h = \log_2(n+1)$, which is $O(\log n)$.
Lookup operations on a perfect binary search tree would therefore run in logarithmic time.
-->

满二叉树中的节点数 $n$ 是树高 $h$ 的指数函数。
（注意，这里的「节点」特指 `Node` 而非 `Leaf`。）
具体而言，$n = 2^h - 1$（我们可以通过【归纳|Induction】证明这一事实）。
因此 $h = \log_2(n+1)$，即 $O(\log n)$。
所以满二叉搜索树上的查找操作将在对数时间内运行。

{{ video_embed | replace("%%VID%%", "BGkipOJdH3U")}}

<!--
Of course, not every tree is perfect.
But if we could keep all paths in the tree close to logarithmic in length, then we could still get good performance.
A *balanced* tree data structure does that: when an element is added or removed, the tree shape may be changed to ensure that the path lengths do not grow too long.
Some examples of balanced binary search tree data structures, in order from strongest to weakest constraints on path lengths, include:

- 2-3 trees (Hopcroft, 1970): all paths have the same length.
- AVL trees (Adelson-Velsky and Landis, 1962): the length of the shortest and longest path differ by at most one.
- Red-black trees (Guibas and Sedgewick, 1978): the length of the shortest and longest path differ by at most a factor of two.
-->

当然，并非每棵树都是满二叉树。
但如果我们能让树中所有路径的长度都接近对数级，就依然能够获得良好的性能。
【平衡|Balanced】树数据结构正是为此而设计的：在添加或删除元素时，可能会调整树的形状，以确保路径长度不会变得过长。
按对路径长度约束从强到弱排列，平衡二叉搜索树数据结构的几个例子包括：

- 2-3 树（Hopcroft，1970）：所有路径具有相同的长度。
- AVL 树（Adelson-Velsky 和 Landis，1962）：最短路径和最长路径的长度相差至多为 1。
- 红黑树（Guibas 和 Sedgewick，1978）：最短路径和最长路径的长度相差至多为 2 倍。

<!--
Each of those data structures ensures $O(\log n)$ running time.
Next we will study red-black trees, which have a particularly nice implementation based on algebraic data types and pattern matching.
-->

这些数据结构都保证了 $O(\log n)$ 的运行时间。
接下来我们将学习红黑树，它基于【代数数据类型|Algebraic Data Type】和【模式匹配|Pattern Matching】有一个非常优雅的实现。

<!--
## Red-Black Trees
-->

## 红黑树

{{ video_embed | replace("%%VID%%", "JzhG0jDxGqg")}}

<!--
Red-black trees are relatively simple balanced binary tree data structure.
We color each node of the tree either *red* or *black*.
-->

红黑树是一种相对简单的平衡二叉树数据结构。
我们将树中的每个节点染成【红色|Red】或【黑色|Black】。

```{code-cell} ocaml
type color = Red | Black
type 'a rbtree = Leaf | Node of color * 'a * 'a rbtree * 'a rbtree
```

<!--
Note that when we write "node" in this discussion we mean the `Node` constructor; **a `Leaf` is not a node.**
We require the root node of a non-empty tree to be colored black.
-->

请注意，在本讨论中当我们写「节点」时，指的是 `Node` 构造子；**`Leaf` 不是节点。**
我们要求非空树的根节点必须染成黑色。

<!--
In addition to the binary search tree representation invariant, red-black trees must also satisfy these invariants:

1. **Local Invariant:** There are no two adjacent red nodes along any path.

2. **Global Invariant:** Every *full path* (a path from the root to a leaf) has the same number of black nodes. This number is called the *black height* of the tree.
-->

除了二叉搜索树的表示不变式之外，红黑树还必须满足以下不变式：

1. **局部不变式：** 沿任何路径都不存在两个相邻的红色节点。

2. **全局不变式：** 每条【完整路径|Full Path】（从根节点到叶子的路径）都包含相同数量的黑色节点。这个数量称为树的【黑高|Black Height】。

<!--
If a tree satisfies these two conditions, it must also be the case that every subtree of the tree also satisfies the conditions.
If a subtree violated either of the conditions, the whole tree would also.
-->

如果一棵树满足这两个条件，那么它的每棵子树也必然满足这两个条件。
如果某棵子树违反了其中任何一个条件，整棵树也会违反该条件。

<!--
### Balance
-->

### 平衡性

<!--
The red-black tree invariants ensure that the tree stays balanced.
The balance is not necessarily perfect — some full paths can be longer than other full paths — but as the following theorem states, the imbalance cannot be too bad.
-->

红黑树不变式确保树保持平衡。
这种平衡未必是完美的——某些完整路径可能比其他完整路径更长——但正如以下定理所述，这种不平衡不会过于严重。

<!--
**Theorem.** The length of the longest full path in a red-black tree is at most twice the length of the shortest full path.
-->

**定理** 红黑树中最长完整路径的长度至多是最短完整路径长度的两倍。

<!--
*Proof.*
By the Global Invariant, both the longest and shortest full paths must have the same number of black nodes, $b$, which is the black height of the tree.
(If there are ties for the longest full path or the shortest full path, it doesn't matter. Consider any path among those that are tied.)
If the shortest has no red nodes, then its length is just $b$.
By the Local Invariant, the longest could at most double that length by adding $b$ red nodes.
For example, suppose the shortest full path is B-B-B-B-Leaf, where "B" indicates a black node.
That has length four.
What is the longest full path the tree could potentially have given its black height?
It would be a path that adds one red node after each black node — that is, B-R-B-R-B-R-B-R-Leaf, where "R" indicates a red node.
The length of that is eight, which is double the length of the shortest. &#x25A1;
-->

**证明**
由全局不变式可知，最长和最短的完整路径必须具有相同数量的黑色节点 $b$，即树的黑高。
（如果最长或最短完整路径有并列情况，无关紧要；任取其中一条路径考虑即可。）
如果最短路径没有红色节点，那么它的长度就是 $b$。
由局部不变式可知，最长路径至多可以通过添加 $b$ 个红色节点使该长度翻倍。
例如，假设最短完整路径是 B-B-B-B-Leaf，其中「B」表示黑色节点。
其长度为 4。
给定该黑高，树中最长的完整路径可能是什么样子？
它是在每个黑色节点之后都添加一个红色节点的路径——即 B-R-B-R-B-R-B-R-Leaf，其中「R」表示红色节点。
其长度为 8，是最短路径长度的两倍。&#x25A1;

<!--
### Membership
-->

### 成员检查

{{ video_embed | replace("%%VID%%", "gDTCRj2-bCU")}}

<!--
We check for membership in red-black trees exactly the same way as for binary search trees:
-->

我们在红黑树中检查成员资格的方式与二叉搜索树完全相同：

```{code-cell} ocaml
let rec mem x = function
  | Leaf -> false
  | Node (_, y, l, r) ->
    if x < y then mem x l
    else if x > y then mem x r
    else true
```

<!--
What is the efficiency of `mem`?
In the worst case it recurses down to the lowest leaf in the tree and does not find the element `x` — that is, the running time is determined by the height of the tree.
The height of a red-black tree is logarithmic in the number of nodes, as the following theorem establishes.
-->

`mem` 的效率如何？
在最坏情况下，它会递归到树中最底层的叶子且未找到元素 `x`——也就是说，运行时间由树的高度决定。
正如以下定理所确立的，红黑树的高度与节点数成对数关系。

<!--
**Theorem.** A red-black tree with $n$ nodes has height $h$ that is at most $O(\log n)$.
-->

**定理** 一棵具有 $n$ 个节点的红黑树，其高度 $h$ 至多为 $O(\log n)$。

<!--
*Proof.*
Let $b$ be the black height of the tree — that is, the number of black nodes on every full path.
We will use $b$ to establish a relationship between $h$ and $n$ in the following two lemmas.
-->

**证明**
设 $b$ 为树的黑高——即每条完整路径上的黑色节点数。
我们将在以下两个引理中使用 $b$ 来建立 $h$ 与 $n$ 之间的关系。

<!--
Lemma 1: $h \leq 2b$. 
Consider any full path of nodes of length $h$.
There must be $b$ black nodes on the path.
If there are some red nodes, then as we argued above in the proof about balance, there can be at most $b$ of them.
The path therefore has length at most $2b$.
Thus, $h \leq 2b$.
-->

引理 1：$h \leq 2b$。
考虑任意一条长度为 $h$ 的节点完整路径。
路径上必然有 $b$ 个黑色节点。
如果存在红色节点，那么正如我们在上面关于平衡性的证明中所论证的，红色节点至多有 $b$ 个。
因此该路径的长度至多为 $2b$。
故 $h \leq 2b$。

<!--
Lemma 2: $n \geq 2^b - 1$.
Consider the black nodes in the tree.
Since every full path must have $b$ black nodes, we could form a perfect tree of height $b$ out of those nodes.
(Start at the root, which is black. Keep it. Recurse to each child. If the child is black, keep it. If it is red and has no children, throw it away. If it is red and has children those children must be black; arbitrarily pick one to replace the red node and throw away the other black child.)
That perfect tree would have at least $2^b - 1$ nodes, as discussed above.
Thus, $n \geq 2^b - 1$.
-->

引理 2：$n \geq 2^b - 1$。
考虑树中的黑色节点。
由于每条完整路径都必须有 $b$ 个黑色节点，我们可以用这些节点构成一棵高度为 $b$ 的满二叉树。
（从作为黑色的根节点开始，保留它，然后对每个子节点递归：如果子节点是黑色的，保留它；如果它是红色的且没有子节点，丢弃它；
如果它是红色的且有子节点，这些子节点必然是黑色的，任选其中一个替换该红色节点，并丢弃另一个黑色子节点。）
正如上文所讨论的，这棵满二叉树至少有 $2^b - 1$ 个节点。
故 $n \geq 2^b - 1$。

<!--
Finally: We can rewrite Lemma 2 as follows: 
-->

最后，我们可以将引理 2 改写如下：

$$
& n \geq 2^b - 1 \\
& \equiv 2^b \leq n + 1 \\
& \equiv b \leq \log_2(n + 1) \\
& \equiv 2b \leq 2 \log_2(n + 1)
$$

<!--
Then with Lemma 1 we can relax the lower bound of $2b$ on the left-hand side of that inequality to $h$, thus obtaining $h \leq 2 \log_2(n + 1)$.
Therefore $h$ is at most $O(\log n)$. &#x25A1;
-->

然后结合引理 1，我们可以将该不等式左边的 $2b$ 放宽为 $h$，从而得到 $h \leq 2 \log_2(n + 1)$。
因此 $h$ 至多为 $O(\log n)$。&#x25A1;

<!--
### Insertion: Okasaki's Algorithm
-->

### 插入：Okasaki 算法

<!--
More interesting is the `insert` operation. As with
standard binary trees, we add a node by replacing the leaf found by the search
procedure. But what can we color that node?

- Coloring it black could increase the black height of that path, violating the
  Global Invariant.

- Coloring it red could make it adjacent to another red node, violating the
  Local Invariant.
-->

更有趣的是 `insert` 操作。与标准二叉树一样，我们通过替换搜索过程找到的叶子来添加一个节点。
但是我们应该给这个节点染什么颜色呢？

- 将其染成黑色可能会增加该路径的黑高，从而违反全局不变式。

- 将其染成红色可能会使其与另一个红色节点相邻，从而违反局部不变式。

<!--
So neither choice is safe in general. Chris Okasaki (*Purely Functional Data
Structures*, 1999) gives an elegant algorithm that solves the problem by opting
to violate the Local Invariant, then walk up the tree to repair the violation.
Here's how it works.
-->

因此这两种选择在一般情况下都不安全。Chris Okasaki（*Purely Functional Data Structures*，1999）
给出了一种优雅的算法，它选择先违反局部不变式，然后沿树向上回溯以修复该违规。
以下是它的工作原理。

{{ video_embed | replace("%%VID%%", "dCBAhbIEoYM")}}

<!--
We always color the new node red to ensure that the Global Invariant is
preserved. If the new node's parent is already black, then the Local Invariant
has not been violated. In that case, we are done with the insertion: there has
been no violation, and no work is needed to repair the tree. One common case in
which this case occurs is when the new node's parent is the tree's root, which
will already be colored black.
-->

我们总是将新节点染成红色，以确保全局不变式得以维持。
如果新节点的父节点本来就是黑色的，那么局部不变式就没有被违反。
在这种情况下，插入操作就完成了：没有发生违规，也无需任何修复树的工作。
这种情况的一个常见例子是新节点的父节点是树根，而树根本来就是黑色的。

<!--
But if the new node's parent is red, then the Local Invariant has been violated.
In this case, the new node's parent cannot be the tree's root (which is black),
therefore the new node has a grandparent. That grandparent must be black,
because the Local Invariant held before we inserted the new node. Now we have
work to do to restore the Local Invariant.
-->

但是，如果新节点的父节点是红色的，那么局部不变式就被违反了。
在这种情况下，新节点的父节点不可能是树根（树根是黑色的），因此新节点必然有一个祖父节点。
该祖父节点必须是黑色的，因为在插入新节点之前局部不变式是成立的。
现在我们需要做一些工作来恢复局部不变式。

{{ video_embed | replace("%%VID%%", "igUOhpGICgA")}}

<!--
The next figure shows the four possible violations that can arise. In it,
`a`-`d` are possibly empty subtrees, and `x`-`z` are values stored at a node.
The nodes colors are indicated with `R` and `B`. We've marked the lower of the
two violating red nodes with square brackets. As we begin repairing the tree,
that marked node will be the new node we just inserted. Therefore it will have
no children&mdash;for example, in case 1, `a` and `b` would be leaves. (Later
on, though, as we walk up the tree to continue the repair, we can encounter
situations in which the marked node has non-empty subtrees.)
-->

下图展示了可能出现的四种违规情况。图中 `a`–`d` 是可能为空的子树，`x`–`z` 是节点上存储的值。
节点的颜色用 `R` 和 `B` 表示。我们用方括号标出了两个违规红色节点中较低的那个。
在开始修复树时，这个被标记的节点就是我们刚刚插入的新节点，因此它没有子节点——例如在情况 1 中，`a` 和 `b` 都是叶子。
（不过，随后随着我们沿树向上回溯继续修复时，可能会遇到被标记的节点具有非空子树的情况。）

```text
           1             2             3             4

           Bz            Bz            Bx            Bx
          / \           / \           / \           / \
         Ry  d         Rx  d         a   Rz        a   Ry
        /  \          / \               /  \          /  \
     [Rx]  c         a  [Ry]          [Ry]  d        b   [Rz]
     /  \               /  \          / \                /  \
    a    b             b    c        b   c              c    d
```

<!--
Notice that in each of these trees, we've carefully labeled the values and nodes
such that the BST Invariant ensures the following ordering:
-->

请注意，在这些树中的每一棵里，我们都仔细标记了值和节点，使得 BST 不变式保证以下顺序：

```text
all nodes in a
 <
  x
   <
    all nodes in b
     <
      y
       <
        all nodes in c
         <
          z
           <
            all nodes in d
```

<!--
Therefore, we can transform the tree to restore the Local Invariant by replacing
any of the above four cases with:
-->

因此，我们可以通过将上述四种情况中的任意一种替换为以下结构来变换树，从而恢复局部不变式：

```text
         Ry
        /  \
      Bx    Bz
     / \   / \
    a   b c   d
```

{{ video_embed | replace("%%VID%%", "D4FJMJUIMSw")}}

<!--
This transformation is called a *rotation* by some authors. Think of `y` as
being a kind of axis or center of the tree. All the other nodes and subtrees
move around it as part of the rotation. Okasaki calls the transformation a
*balance* operation. Think of it as improving the balance of the tree, as you
can see in the shape of the final tree above compared to the original four
cases. This balance function can be written simply and concisely using pattern
matching, where each of the four input cases is mapped to the same output case.
In addition, there is the case where the tree is left unchanged locally.
-->

这种变换被一些作者称为【旋转|Rotation】。可以把 `y` 想象成树的一种轴心或中心，所有其他节点和子树都在旋转过程中围绕它移动。
Okasaki 称这种变换为【平衡|Balance】操作。可以把它理解为改善了树的平衡性，对比上面最终树的形状和原始四种情况就能看出来。
这个平衡函数可以使用【模式匹配|Pattern Matching】简洁地编写出来，其中四种输入情况中的每一种都映射到同一个输出情况。
此外，还有局部保持树不变的情况。

```{code-cell} ocaml
let balance = function
  | Black, z, Node (Red, y, Node (Red, x, a, b), c), d
  | Black, z, Node (Red, x, a, Node (Red, y, b, c)), d
  | Black, x, a, Node (Red, z, Node (Red, y, b, c), d)
  | Black, x, a, Node (Red, y, b, Node (Red, z, c, d)) ->
    Node (Red, y, Node (Black, x, a, b), Node (Black, z, c, d))
  | a, b, c, d -> Node (a, b, c, d)
```

<!--
*Why does a rotation (i.e., the balance operation) preserve the BST Invariant?*
Inspect the figures above to convince yourself that the rotated tree ensures the
proper ordering of all the nodes and subtrees. The choice of which labels were
placed where in the first figure was clever, and is what guarantees that the
final tree has the same labels in all four cases.
-->

**为什么旋转（即平衡操作）能保持 BST 不变式？**
观察上面的图示，确信旋转后的树保证了所有节点和子树的正确顺序。
第一幅图中各个标签摆放位置的选择非常巧妙，这正是最终树在所有四种情况下都拥有相同标签的保证。

<!--
*Why does a rotation preserve the Global Invariant?* Before a rotation, the tree
satisfies the Global Invariant. That means the subtrees `a`-`d` below the
grandparent all have the same black height, and the grandparent adds one to that
height. In the rotated tree, the subtrees are all at the same level, but now `x`
and `z` add one to that height. The overall black height of the tree has not
changed, and each path continues to have the same black height.
-->

**为什么旋转能保持全局不变式？**
在旋转之前，树满足全局不变式。这意味着祖父节点下方的子树 `a`–`d` 都具有相同的黑高，而祖父节点使该高度加 1。
在旋转后的树中，这些子树都在同一层，但现在由 `x` 和 `z` 使该高度加 1。
树的整体黑高没有改变，每条路径继续拥有相同的黑高。

<!--
*Why does a rotation establish the Local Invariant?* The only Local Invariant
violation in the tree before the rotation involved the marked node. After the
rotation, that violation has been eliminated. Moreover, since `x` and `z` are
colored black after the rotation, they cannot be creating new Local Invariant
violations with the root (if any) of subtrees `a`-`d`. However, the root of the
rotated tree is now `y` and is colored red. If that node has a parent&mdash;that
is, if the grandparent in cases 1-4 was not the root of the entire
tree&mdash;then it's possible we just created a new Local Invariant violation
between `y` and its parent! 
-->

**为什么旋转能确立局部不变式？**
旋转前树中唯一的局部不变式违规涉及被标记的节点。旋转之后，该违规被消除了。
此外，由于 `x` 和 `z` 在旋转后被染成黑色，它们不可能与子树 `a`–`d` 的根节点（如果有）产生新的局部不变式违规。
然而，旋转后树的根节点现在是 `y`，且被染成红色。
如果该节点有父节点——也就是说，情况 1–4 中的祖父节点不是整棵树的根——那么我们可能刚刚在 `y` 和它的父节点之间制造了一个新的局部不变式违规！

<!--
To address that possible new violation, we need to continue walking up the tree
from `y` to the root, and fix further Local Invariant violations as we go. In
the worst case, the process cascades all the way up to the top of the tree and
results in two adjacent red nodes, one of which has just become the root. But if
this happens, we can just recolor this new root from red to black. That finishes
restoring the Local Invariant. It also preserves the Global Invariant while
increasing the total black height of the entire tree by one&mdash;and that is
the only way the black height increases from an insertion. The `insert` code
using `balance` is as follows:
-->

为了解决这种可能的新违规，我们需要继续从 `y` 沿树向上回溯到根节点，并在途中修复进一步的局部不变式违规。
在最坏情况下，这个过程会一直级联到树的顶部，导致出现两个相邻的红色节点，其中一个刚刚成为根节点。
但如果发生这种情况，我们只需将这个新根节点从红色重新染成黑色即可。这样就完成了局部不变式的恢复。
同时，它也在将整棵树的总黑高加 1 的情况下保持了全局不变式——而这也是插入操作导致黑高增加的唯一方式。
使用 `balance` 的 `insert` 代码如下：

```{code-cell} ocaml
let insert x s =
  let rec ins = function
    | Leaf -> Node (Red, x, Leaf, Leaf)
    | Node (color, y, a, b) as s ->
      if x < y then balance (color, y, ins a, b)
      else if x > y then balance (color, y, a, ins b)
      else s
  in
  match ins s with
  | Node (_, y, a, b) -> Node (Black, y, a, b)
  | Leaf -> (* guaranteed to be non-empty *)
    failwith "RBT insert failed with ins returning leaf"
```

<!--
The amount of work done by `insert` is $O(\log n)$. It recurses with `ins` down
the tree to a leaf, which is where the insert occurs, then calls `balance` at
each step on the way back up. The path to the leaf has length $O(\log n)$,
because the tree was already balanced. And, each call to `balance` is $O(1)$
work.
-->

`insert` 的工作量是 $O(\log n)$。它使用 `ins` 沿树递归到叶子（即插入发生的位置），然后在返回的每一步调用 `balance`。
由于树本来就是平衡的，到叶子的路径长度为 $O(\log n)$。而且，每次调用 `balance` 的工作量是 $O(1)$。

{{ video_embed | replace("%%VID%%", "giSzhfuTMMA")}}

<!--
### Removal
-->

### 删除

<!--
Removing an element from a red-black tree works
analogously. We start with a BST element removal and then do rebalancing. When
an interior (nonleaf) node is removed, we simply splice it out if it has fewer
than two nonleaf children; if it has two nonleaf children, we find the next
value in the tree, which must be found inside its right child.
-->

从红黑树中删除元素的原理类似。我们先执行 BST 元素删除，然后进行再平衡。
当删除一个内部（非叶子）节点时，如果它的非叶子子节点少于两个，我们只需将其摘除即可；
如果它有两个非叶子子节点，我们就找出树中的下一个值，它一定位于其右子树中。

<!--
But, balancing the trees during removal from red-black tree requires considering
more cases. Deleting a black element from the tree creates the possibility that
some path in the tree has too few black nodes, breaking the Global Invariant.
-->

但是，在红黑树删除过程中重新平衡树需要考虑更多情况。
从树中删除一个黑色元素可能会导致树中的某些路径黑色节点太少，从而破坏全局不变式。

<!--
Germane and Might invented an elegant algorithm to handle that rebalancing Their
solution is to create "doubly-black" nodes that count twice in determining the
black height. For more, read their paper: [*Deletion: The Curse of the Red-Black
Tree* *Journal of Functional Programming*][gm], volume 24, issue 4, July 2014.
-->

Germane 和 Might 发明了一种优雅的算法来处理这种再平衡。
他们的解决方案是创建「双黑」节点，在计算黑高时计为两次。
更多内容请阅读他们的论文：[*Deletion: The Curse of the Red-Black Tree*, *Journal of Functional Programming*][gm]，第 24 卷第 4 期，2014 年 7 月。

[gm]: https://doi.org/10.1017/S0956796814000227

<!--
## Maps and Sets from BSTs
-->

## 基于 BST 的映射与集合

{{ video_embed | replace("%%VID%%", "B_e8Qr4nl4A")}}

<!--
It's easy to use a BST to implement either a map or a set ADT:

- For a map, just store a binding at each node. The nodes are ordered by the
  keys. The values are irrelevant to the ordering.

- For a set, just store an element at each node. The nodes are ordered by the
  elements.
-->

用 BST 实现映射或集合抽象数据类型都很容易：

- 对于映射，只需在每个节点存储一个绑定。节点按键排序，值与排序无关。

- 对于集合，只需在每个节点存储一个元素。节点按元素排序。

<!--
The OCaml standard library does this for the `Map` and `Set` modules. It uses a
balanced BST that is a variant of an AVL tree. AVL trees are balanced BSTs in
which the height of paths is allowed to vary by at most 1. The OCaml standard
library modifies that to allow the height to vary by at most 2. Like red-black
trees, they achieve worst-case logarithmic performance.
-->

OCaml 【标准库|Standard Library】正是这样实现 `Map` 和 `Set` 模块的。
它使用了一种平衡 BST，是 AVL 树的变体。AVL 树是一种允许路径高度相差至多为 1 的平衡 BST。
OCaml 标准库对其做了修改，允许高度相差至多为 2。与红黑树一样，它们都实现了最坏情况下的对数时间性能。

<!--
Now that we have a functional map data structure, how does it compare to our
imperative version, the hash table?

- **Persistence:** Our red-black trees are persistent, but hash tables are
  ephemeral.

- **Performance:** We get guaranteed worst-case logarithmic performance with
  red-black trees, but amortized, expected constant-time with hash tables.
  That's somewhat hard to compare given all the modifiers involved. It's also an
  example of a general phenomenon that persistent data structures often have to
  pay an extra logarithmic cost over the equivalent ephemeral data structures.

- **Convenience:** We have to provide an ordering function for balanced binary
  trees, and a hash function for hash tables. Most libraries provide a default
  hash function for convenience. But the performance of the hash table does
  depend on that hash function truly distributing keys randomly over buckets. If
  it doesn't, the "expected" part of the performance guarantee for hash tables
  is violated. So the convenience is a double-edged sword.
-->

既然我们现在有了一种函数式映射数据结构，它与命令式版本——哈希表——相比如何呢？

- **持久化：** 我们的红黑树是【持久化|Persistent】的，而哈希表是【短暂|Ephemeral】的。

- **性能：** 红黑树保证最坏情况下的对数时间性能，而哈希表提供摊还的、期望常数时间性能。
  考虑到涉及的所有限定词，两者有些难以直接比较。这也是一个普遍现象的例证：持久化数据结构通常必须比等价的短暂数据结构多付出对数级的代价。

- **便利性：** 平衡二叉树需要提供排序函数，而哈希表需要提供哈希函数。
  大多数库为了方便会提供默认哈希函数。但哈希表的性能确实依赖于该哈希函数是否真正将键随机分布到各个桶中。
  如果不满足这一点，哈希表性能保证中的「期望」部分就会失效。所以这种便利性是一把双刃剑。

<!--
There isn't a clear winner here. Since the OCaml library provides both `Map` and
`Hashtbl`, you get to choose.
-->

这里没有绝对的赢家。由于 OCaml 标准库同时提供了 `Map` 和 `Hashtbl`，你可以根据需要自行选择。
