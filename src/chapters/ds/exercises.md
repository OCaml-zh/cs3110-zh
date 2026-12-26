<!--
# Exercises
-->

# 练习

{{ solutions }}

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "hash insert")}}

<!--
Suppose we have a hash table on integer keys. The table currently has 7
empty buckets, and the hash function is simply `let hash k = k mod 7`.
Draw the hash table that results from inserting the keys 4, 8, 15, 16,
23, and 42 (with whatever values you like).
-->

假设我们有一个键为整数的哈希表。该表当前有 7 个空桶，哈希函数非常简单：`let hash k = k mod 7`。
请画出依次插入键 4、8、15、16、23 和 42（值可任选）后得到的哈希表。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "relax bucket RI")}}

<!--
We required that hash table buckets must not contain duplicates. What would
happen if we relaxed this RI to allow duplicates? Would the efficiency of any
operations (insert, find, or remove) change?
-->

我们曾要求哈希表的桶中不能包含重复键。如果放宽这个表示不变式以允许重复，会发生什么？
任何操作（`insert`、`find` 或 `remove`）的效率会发生变化吗？

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "strengthen bucket RI")}}

<!--
What would happen if we strengthened the bucket RI to require each bucket to be
sorted by the key? Would the efficiency of any operations (insert, find, or
remove) change?
-->

如果加强桶的表示不变式，要求每个桶都按键排序，会发生什么？
任何操作（`insert`、`find` 或 `remove`）的效率会发生变化吗？

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "hash values")}}

<!--
Use `Hashtbl.hash : 'a -> int` to hash several values of different types. Make
sure to try at least `()`, `false`, `true`, `0`, `1`, `""`, and `[]`, as well as
several "larger" values of each type. We saw that lists quickly can create
collisions. Try creating binary trees and finding a collision.
-->

使用 `Hashtbl.hash : 'a -> int` 对几种不同类型的若干值进行哈希。
请确保至少尝试 `()`、`false`、`true`、`0`、`1`、`""` 和 `[]`，以及每种类型的几个「更大」的值。
我们看到列表很容易产生冲突。请尝试创建二叉树并找出一个冲突。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "hashtbl usage")}}

<!--
Create a hash table `tab` with `Hashtbl.create` whose initial size is 16. Add 31
bindings to it with `Hashtbl.add`. For example, you could add the numbers 1..31
as keys and the strings "1".."31" as their values. Use `Hashtbl.find` to look
for keys that are in `tab`, as well as keys that are not.
-->

使用 `Hashtbl.create` 创建一个初始大小为 16 的哈希表 `tab`。
使用 `Hashtbl.add` 向其中添加 31 个绑定。例如，可以将数字 1..31 作为键，字符串 "1".."31" 作为它们的值。
使用 `Hashtbl.find` 查找在 `tab` 中的键以及不在其中的键。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "hashtbl stats")}}

<!--
Use the `Hashtbl.stats` function to find out the statistics of `tab` (from an
exercise above). How many buckets are in the table? How many buckets have a
single binding in them?
-->

使用 `Hashtbl.stats` 函数查看 `tab`（来自上述练习）的统计信息。
表中有多少个桶？有多少个桶中只包含一个绑定？

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "hashtbl bindings")}}

<!--
Define a function `bindings : ('a,'b) Hashtbl.t -> ('a*'b) list`, such that
`bindings h` returns a list of all bindings in `h`. Use your function to see all
the bindings in `tab` (from an exercise above). *Hint: fold.*
-->

定义一个函数 `bindings : ('a,'b) Hashtbl.t -> ('a*'b) list`，使得 `bindings h` 返回 `h` 中所有绑定的列表。
使用你的函数查看 `tab`（来自上述练习）中的所有绑定。**提示：fold。**

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "hashtbl load factor")}}

<!--
Define a function `load_factor : ('a,'b) Hashtbl.t -> float`, such that
`load_factor h` is the load factor of `h`. What is the load factor of `tab`?
*Hint: stats.*
-->

定义一个函数 `load_factor : ('a,'b) Hashtbl.t -> float`，使得 `load_factor h` 是 `h` 的负载因子。
`tab` 的负载因子是多少？**提示：stats。**

<!--
Add one more binding to `tab`. Do the stats or load factor change? Now add yet
another binding. Now do the stats or load factor change? *Hint: `Hashtbl`
resizes when the load factor goes strictly above 2.*
-->

再向 `tab` 添加一个绑定。统计信息或负载因子发生变化了吗？现在再添加另一个绑定。现在统计信息或负载因子发生变化了吗？
**提示：`Hashtbl` 在负载因子严格大于 2 时调整大小。**

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "functorial interface")}}

<!--
Use the functorial interface (i.e., `Hashtbl.Make`) to create a hash table whose
keys are strings that are case-insensitive. Be careful to obey the specification
of `Hashtbl.HashedType.hash`:

> If two keys are equal according to `equal`, then they have identical hash
> values as computed by `hash`.
-->

使用函子接口（即 `Hashtbl.Make`）创建一个键为【大小写不敏感字符串|Case-Insensitive String】的哈希表。
请注意遵守 `Hashtbl.HashedType.hash` 的规约：

> 如果两个键按 `equal` 判定相等，那么它们由 `hash` 计算得到的哈希值必须相同。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "equals and hash")}}

<!--
The previous exercise quoted the specification of `Hashtbl.HashedType.hash`.
Compare that to Java's `Object.hashCode()` [specification][hashCode]. Why do
they both have this similar requirement?
-->

上一道练习引用了 `Hashtbl.HashedType.hash` 的规约。
将其与 Java 的 `Object.hashCode()` [规约][hashCode]进行比较。为什么两者都有类似的这一要求？

[hashCode]: https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode--

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "bad hash")}}

<!--
Use the functorial interface to create a hash table with a really bad hash
function (e.g., a constant function). Use the `stats` function to see how bad
the bucket distribution becomes.
-->

使用函子接口创建一个使用极差哈希函数（例如常数函数）的哈希表。
使用 `stats` 函数查看桶分布变得有多糟糕。

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "linear probing")}}

<!--
We briefly mentioned *probing* as an alternative to *chaining*. Probing can be
effectively used in hardware implementations of hash tables, as well as in
databases. With probing, every bucket contains exactly one binding. In case of a
collision, we search forward through the array, as described below.
-->

我们曾简要提到【探测法|Probing】作为【拉链法|Chaining】的替代方案。
探测法可以有效地用于哈希表的硬件实现以及数据库中。
使用探测法时，每个桶恰好包含一个绑定。发生冲突时，我们按如下方式在数组中向前搜索。

<!--
**Your task:** Implement a hash table that uses linear probing. The details are
below.
-->

**你的任务：** 实现一个使用线性探测法的哈希表。细节如下。

<!--
**Find.** Suppose we are trying to find a binding in the table. We hash the
binding's key and look in the appropriate bucket. If there is already a
different key in that bucket, we start searching forward through the array at
the next bucket, then the next bucket, and so forth, wrapping back around to the
beginning of the array if necessary. Eventually we will either

* find an empty bucket, in which case the key we're searching for is not bound
  in the table;

* find the key before we reach an empty bucket, in which case we can return the
  value; or

* never find the key or an empty bucket, instead wrapping back around to the
  original bucket, in which case all buckets are full and the key is not bound
  in the table. This case actually should never occur, because we won't allow
  the load factor to get high enough for all buckets to be filled.
-->

**查找** 假设我们试图在表中查找一个绑定。我们对绑定的键进行哈希并查看对应的桶。
如果该桶中已经有一个不同的键，我们就从下一个桶开始在数组中向前搜索，再下一个桶，依此类推，必要时回绕到数组开头。最终我们要么：

* 找到一个空桶，此时我们要查找的键在表中没有绑定；

* 在到达空桶之前找到该键，此时可以返回对应的值；或者

* 既未找到该键也未找到空桶，而是回绕到了最初的桶，此时所有桶都已满且该键在表中没有绑定。
  这种情况实际上不应发生，因为我们不会让负载因子高到填满所有桶。

<!--
**Insert.** Insertion follows the same algorithm as finding a key, except that
whenever we first find an empty bucket, we can insert the binding there.
-->

**插入** 插入遵循与查找键相同的算法，只是每当我们首次找到一个空桶时，就可以将绑定插入到那里。

<!--
**Remove.** Removal is more difficult. Once the key is found, we can't just make
the bucket empty, because that would affect future searches by causing them to
stop early. Instead, we can introduce a special "deleted" value into that bucket
to indicate that the bucket does not contain a binding but the searches should
not stop at it.
-->

**删除** 删除则更困难一些。找到键后，我们不能直接将桶置空，因为那会导致未来的搜索提前停止。
相反，我们可以在该桶中引入一个特殊的「已删除」值，表明该桶不包含绑定，但搜索不应在此停止。

<!--
**Resizing.** Since we never want the array to become completely full, we can
keep the load factor near 1/4. When the load factor exceeds 1/2, we can double
the array, bringing the load factor back to 1/4. When the load factor goes below
1/8, we can half the array, again bringing the load factor back to 1/4.
"Deleted" bindings complicate the definition of load factor:

* When determining whether to double the table size, we calculate the load
  factor as (# of bindings + # of deleted bindings) / (# of buckets). That is,
  deleted bindings contribute toward increasing the load factor.

* When determining whether the half the table size, we calculate the load factor
  as (# of bindings) / (# buckets). That is, deleted bindings do not count
  toward increasing the load factor.

When rehashing the table, deleted bindings are of course not re-inserted into
the new table.
-->

**调整大小** 由于我们绝不希望数组被完全填满，可以将负载因子保持在 1/4 附近。
当负载因子超过 1/2 时，将数组翻倍，使负载因子回到 1/4。
当负载因子低于 1/8 时，将数组减半，同样使负载因子回到 1/4。
「已删除」的绑定会使负载因子的定义变得复杂：

* 在决定是否将表大小翻倍时，按（绑定数 + 已删除绑定数）/（桶数）计算负载因子。也就是说，已删除绑定会计入增大的负载因子。

* 在决定是否将表大小减半时，按（绑定数）/（桶数）计算负载因子。也就是说，已删除绑定不计入增大的负载因子。

重新哈希表时，已删除的绑定当然不会被重新插入到新表中。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "functorized BST")}}

<!--
Our implementation of BSTs assumed that it was okay to compare values using the
built-in comparison operators `<`, `=`, and `>`. But what if the client wanted
to use their own comparison operators? (e.g., to ignore case in strings, or to
have sets of records where only a single field of the record was used for
ordering.) Implement a `BstSet` abstraction as a functor parameterized on a
structure that enables client-provided comparison operator(s), much like the
[standard library `Set`][stdlib-set].
-->

我们对 BST 的实现假设可以直接使用内置的比较运算符 `<`、`=` 和 `>` 来比较值。
但如果客户端想使用自己的比较运算符呢？（例如忽略字符串大小写，或者构建仅按记录体中单个字段排序的记录体集合。）
请实现一个 `BstSet` 抽象，将其实现为一个以支持客户端自定义比较运算符的结构为参数的函子，类似[标准库 `Set`][stdlib-set]。

[stdlib-set]: https://ocaml.org/api/Set.html

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "efficient traversal")}}

<!--
Suppose you wanted to convert a tree to a list. You'd have to put the values
stored in the tree in some order. Here are three ways of doing that:

* *preorder*: each node's value appears in the list before the values of its
  left then right subtrees.

* *inorder*: the values of the left subtree appear, then the value at the node,
  then the values of the right subtree.

* *postorder*: the values of a node's left then right subtrees appear, followed
  by the value at the node.
-->

假设你想把一棵树转换为列表，就必须按某种顺序排列树中存储的值。有三种方式可以做到这一点：

* 【前序|Preorder】：每个节点的值出现在其左子树和右子树的值之前。

* 【中序|Inorder】：先出现左子树的值，然后是当前节点的值，最后是右子树的值。

* 【后序|Postorder】：先出现节点左子树和右子树的值，最后是当前节点的值。

<!--
Here is code that implements those *traversals*, along with some example
applications:
-->

下面是实现这些【遍历|Traversal】的代码以及一些示例应用：

```ocaml
type 'a tree = Leaf | Node of 'a tree * 'a * 'a tree

let rec preorder = function
  | Leaf -> []
  | Node (l,v,r) -> [v] @ preorder l @ preorder r

let rec inorder = function
  | Leaf -> []
  | Node (l,v,r) ->  inorder l @ [v] @ inorder r

let rec postorder = function
  | Leaf -> []
  | Node (l,v,r) ->  postorder l @ postorder r @ [v]

let t =
  Node(Node(Node(Leaf, 1, Leaf), 2, Node(Leaf, 3, Leaf)),
       4,
       Node(Node(Leaf, 5, Leaf), 6, Node(Leaf, 7, Leaf)))

(*
  t is
        4
      /   \
     2     6
    / \   / \
   1   3 5   7
*)

let () = assert (preorder t  = [4;2;1;3;6;5;7])
let () = assert (inorder t   = [1;2;3;4;5;6;7])
let () = assert (postorder t = [1;3;2;5;7;6;4])
```

<!--
On unbalanced trees, the traversal functions above require quadratic worst-case
time (in the number of nodes), because of the `@` operator. Re-implement the
functions without `@`, and instead using `::`, such that they perform exactly
one cons per `Node` in the tree. Thus, the worst-case execution time will be
linear. You will need to add an additional accumulator argument to each
function, much like with tail recursion. (But your implementations won't
actually be tail recursive.)
-->

在不平衡树上，由于使用了 `@` 运算符，上述遍历函数在最坏情况下需要（关于节点数的）二次时间。
请不使用 `@`，而是改用 `::` 重新实现这些函数，使它们对树中的每个 `Node` 恰好执行一次 cons。
这样最坏情况下的执行时间就将是线性的。你需要为每个函数添加一个额外的【累加器|Accumulator】参数，类似尾递归的做法。
（但你的实现实际上并不会是尾递归的。）

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "RB draw complete")}}

<!--
Draw the perfect binary tree on the values 1, 2, ..., 15. Color the nodes in
three different ways such that (i) each way is a red-black tree (i.e., satisfies
the red-black invariants), and (ii) the three ways create trees with black
heights of 2, 3, and 4, respectively. Recall that the *black height* of a tree
is the maximum number of black nodes along any path from its root to a leaf.
-->

画出包含值 1, 2, ..., 15 的满二叉树。用三种不同的方式给节点染色，使得：
(i) 每种方式都是一棵红黑树（即满足红黑不变式）；
(ii) 这三种方式分别得到【黑高|Black Height】为 2、3 和 4 的树。
回想一下，树的黑高是从根到叶子的任意路径上黑色节点的最大数量。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "RB draw insert")}}

<!--
Draw the red-black tree that results from inserting the characters D A T A S T R
U C T U R E into an empty tree. Carry out the insertion algorithm yourself by
hand, then check your work with the implementation provided in the book.
-->

画出向空树中依次插入字符 D A T A S T R U C T U R E 后得到的红黑树。
请先自己手动执行插入算法，然后用书中的实现核对你的结果。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "pow2")}}

<!--
Using this type:
-->

使用以下类型：

```ocaml
type 'a sequence = Cons of 'a * (unit -> 'a sequence)
```

<!--
Define a value `pow2 : int sequence` whose elements are the powers of two:
`<1; 2; 4; 8; 16, ...>`.
-->

定义一个值 `pow2 : int sequence`，其元素为 2 的幂：`<1; 2; 4; 8; 16, ...>`。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "more sequences")}}

<!--
Define the following sequences:

  - the even naturals

  - the lower-case alphabet on endless repeat:  a, b, c, ..., z, a, b, ...

  - unending pseudorandom coin flips (e.g., booleans or a variant with `Heads`
    and `Tails` constructors)
-->

定义以下序列：

  - 偶自然数

  - 无限重复的小写字母表：a, b, c, ..., z, a, b, ...

  - 无限的伪随机抛硬币结果（例如布尔值或带有 `Heads` 和 `Tails` 构造子的变体）

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "nth")}}

<!--
Define a function `nth : 'a sequence -> int -> 'a`, such that
`nth s n` the element at zero-based position `n` in sequence `s`.
For example, `nth pow2 0 = 1`, and `nth pow2 4 = 16`.
-->

定义一个函数 `nth : 'a sequence -> int -> 'a`，使得 `nth s n` 返回序列 `s` 中从零开始索引为 `n` 的元素。
例如，`nth pow2 0 = 1`，`nth pow2 4 = 16`。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "hd tl")}}

<!--
Explain how each of the following sequence expressions is evaluated:

- `hd nats`
- `tl nats`
- `hd (tl nats)`
- `tl (tl nats)`
- `hd (tl (tl nats))`
-->

解释以下每个序列表达式是如何求值的：

- `hd nats`
- `tl nats`
- `hd (tl nats)`
- `tl (tl nats)`
- `hd (tl (tl nats))`

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "filter")}}

<!--
Define a function `filter : ('a -> bool) -> 'a sequence -> 'a sequence`, such
that `filter p s` is the sub-sequence of `s` whose elements satisfy the
predicate `p`. For example, `filter (fun n -> n mod 2 = 0) nats` would be the
sequence `<0; 2; 4; 6; 8; 10; ...>`. If there is no element of `s` that
satisfies `p`, then `filter p s` does not terminate.
-->

定义一个函数 `filter : ('a -> bool) -> 'a sequence -> 'a sequence`，使得 `filter p s` 是 `s` 中满足【谓词|Predicate】 `p` 的元素组成的子序列。
例如，`filter (fun n -> n mod 2 = 0) nats` 为序列 `<0; 2; 4; 6; 8; 10; ...>`。
如果 `s` 中没有满足 `p` 的元素，那么 `filter p s` 不会终止。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "interleave")}}

<!--
Define a function `interleave : 'a sequence -> 'a sequence -> 'a sequence`, such
that `interleave <a1; a2; a3; ...> <b1; b2; b3; ...>` is the sequence
`<a1; b1; a2; b2; a3; b3; ...>`. For example, `interleave nats pow2` would be
`<0; 1; 1; 2; 2; 4; 3; 8; ...>`.
-->

定义一个函数 `interleave : 'a sequence -> 'a sequence -> 'a sequence`，
使得 `interleave <a1; a2; a3; ...> <b1; b2; b3; ...>` 为序列 `<a1; b1; a2; b2; a3; b3; ...>`。
例如，`interleave nats pow2` 为 `<0; 1; 1; 2; 2; 4; 3; 8; ...>`。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "sift")}}

<!--
The *Sieve of Eratosthenes* is a way of computing the prime numbers.

* Start with the sequence `<2; 3; 4; 5; 6; ...>`.

* Take 2 as prime.  Delete all multiples of 2, since they cannot be prime.
  That leaves `<3; 5; 7; 9; 11; ...>`.

* Take 3 as prime and delete its multiples.
  That leaves `<5; 7; 11; 13; 17; ...>`.

* Take 5 as prime, etc.

Define a function `sift : int -> int sequence -> int sequence`, such that
`sift n s` removes all multiples of `n` from `s`. *Hint: filter.*
-->

【埃拉托斯特尼筛法|Sieve of Eratosthenes】是一种计算质数的方法：

* 从序列 `<2; 3; 4; 5; 6; ...>` 开始。

* 取 2 为质数，删除所有 2 的倍数，因为它们不可能是质数。剩下 `<3; 5; 7; 9; 11; ...>`。

* 取 3 为质数并删除它的倍数。剩下 `<5; 7; 11; 13; 17; ...>`。

* 取 5 为质数，以此类推。

定义一个函数 `sift : int -> int sequence -> int sequence`，使得 `sift n s` 从 `s` 中移除所有 `n` 的倍数。**提示：filter。**

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "primes")}}

<!--
Define a sequence `prime : int sequence`, containing all the prime numbers
starting with 2.
-->

定义一个序列 `prime : int sequence`，包含从 2 开始的所有质数。

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "approximately e")}}

<!--
The exponential function $e^x$ can be computed by the following
infinite sum:
-->

指数函数 $e^x$ 可以通过以下无穷级数计算：

$$
e^x = \frac{x^0}{0!} + \frac{x^1}{1!} + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots + \frac{x^k}{k!} + \cdots
$$

<!--
Define a function `e_terms : float -> float sequence`. Element `k` of the
sequence should be term `k` from the infinite sum. For example, `e_terms 1.0` is
the sequence `<1.0; 1.0; 0.5; 0.1666...; 0.041666...; ...>`. The easy way to
compute that involves a function that computes $f(k) = \frac{x^k}{k!}$.
-->

定义一个函数 `e_terms : float -> float sequence`。序列的第 `k` 个元素应为上述无穷级数的第 `k` 项。
例如，`e_terms 1.0` 是序列 `<1.0; 1.0; 0.5; 0.1666...; 0.041666...; ...>`。
最简单的计算方式是使用一个计算 $f(k) = \frac{x^k}{k!}$ 的函数。

<!--
Define a function `total : float sequence -> float sequence`, such that
`total <a; b; c; ...>` is a running total of the input elements, i.e.,
`<a; a+.b; a+.b+.c; ...>`.
-->

定义一个函数 `total : float sequence -> float sequence`，使得 `total <a; b; c; ...>` 是输入元素的累加和，即 `<a; a+.b; a+.b+.c; ...>`。

<!--
By using `e_terms` and `total` together, you will be able to compute successive
approximations of $e^x$ that correspond to finite prefixes of the infinite
summation. For example, you could compute the stream
`<1.; 2.; 2.5; 2.66666666666666652; 2.70833333333333304; ...>`. It contains
successive approximations of $e^1$, such that element $n$ of the stream is
$\sum_{k=0}^{n} \frac{1^k}{k!}$.
-->

将 `e_terms` 和 `total` 结合使用，你就能计算 $e^x$ 对应于无穷级数有限前缀的逐次逼近值。
例如，你可以计算出流 `<1.; 2.; 2.5; 2.66666666666666652; 2.70833333333333304; ...>`。
它包含了 $e^1$ 的逐次逼近值，使得流的第 $n$ 个元素为 $\sum_{k=0}^{n} \frac{1^k}{k!}$。

<!--
Define a function `within : float -> float sequence -> float`, such that
`within eps s` is the first element of `s` for which the absolute difference
between that element and the element before it is strictly less than `eps`. If
there is no such element, `within` is permitted not to terminate (i.e., go into
an "infinite loop"). As a precondition, the *tolerance* `eps` must be strictly
positive. For example,
`within 0.1 <1.0; 2.0; 2.5; 2.75; 2.875; 2.9375; 2.96875; ...>` is `2.9375`.
-->

定义一个函数 `within : float -> float sequence -> float`，使得 `within eps s` 是 `s` 中第一个与其前一个元素之差的绝对值严格小于 `eps` 的元素。
如果不存在这样的元素，允许 `within` 不终止（即进入「无限循环」）。
作为【前置条件|Precondition】，【容差|Tolerance】`eps` 必须严格为正。
例如，`within 0.1 <1.0; 2.0; 2.5; 2.75; 2.875; 2.9375; 2.96875; ...>` 为 `2.9375`。

<!--
Finally, define a function `e : float -> float -> float` such that `e x eps` is
$e^x$ computed using a finite prefix of the infinite summation above. The
computation should halt when the absolute difference between successive
approximations is below `eps`, which must be strictly positive. For
example, `e 1. 0.01` would be `2.71666666666666634`.
-->

最后，定义一个函数 `e : float -> float -> float`，使得 `e x eps` 是使用上述无穷级数的有限前缀计算得到的 $e^x$。
当连续逼近值之差的绝对值低于 `eps`（必须严格为正）时，计算应当停止。
例如，`e 1. 0.01` 为 `2.71666666666666634`。

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "better e")}}

<!--
Although the idea for computing $e^x$ above through the summation of an infinite
series is good, the exact algorithm suggested above could be improved. For
example, computing the 20th term in the sequence leads to a very large numerator
and denominator if $x$ is large. Investigate that behavior, comparing it to the
built-in function `exp : float -> float`. Find a better way to structure the
computation to improve the approximations you obtain. *Hint: what if when
computing term $k$ you already had term $k-1$? Then you could just do a single
multiplication and division.*
-->

尽管上面通过无穷级数求和计算 $e^x$ 的思路很好，但上述具体算法仍有改进空间。
例如，如果 $x$ 很大，计算序列的第 20 项会产生非常大的分子和分母。
请研究这一行为，并将其与内置函数 `exp : float -> float` 进行比较。
寻找一种更好的计算结构来改进你得到的逼近结果。
**提示：如果在计算第 $k$ 项时你已经有了第 $k-1$ 项会怎样？那样你只需做一次乘法和一次除法。**

<!--
Also, you could improve the test that `within` uses to determine whether two
values are close. A good one for determining whether $a$ and $b$ are close might
be [*relative distance*][boost-rel-dist]:
-->

此外，你还可以改进 `within` 用来判断两个值是否接近的测试。
判断 $a$ 和 $b$ 是否接近的一个好方法是【相对距离|Relative Distance】（详见 [relative distance][boost-rel-dist]）：

$$
\left|\frac{a - b}{\mathit{min}(a, b)}\right| < \epsilon.
$$

[boost-rel-dist]: https://www.boost.org/doc/libs/1_77_0/libs/math/doc/html/math_toolkit/float_comparison.html

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "different sequence rep")}}

<!--
Consider this alternative representation of sequences:
-->

考虑序列的以下替代表示：

```ocaml
type 'a sequence = Cons of (unit -> 'a * 'a sequence)
```

<!--
How would you code up `hd : 'a sequence -> 'a`,
`tl : 'a sequence -> 'a sequence`, `nats : int sequence`, and
`map : ('a -> 'b) -> 'a sequence -> 'b sequence` for it? Explain how this
representation is even lazier than our original representation.
-->

针对这种表示，你将如何编写 `hd : 'a sequence -> 'a`、`tl : 'a sequence -> 'a sequence`、`nats : int sequence` 和 `map : ('a -> 'b) -> 'a sequence -> 'b sequence`？
解释为什么这种表示比我们原来的表示更加惰性。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "lazy hello")}}

<!--
Define a value of type `unit Lazy.t` (which is synonymous with `unit lazy_t`),
such that forcing that value with `Lazy.force` causes `"Hello lazy world"` to be
printed. If you force it again, the string should not be printed.
-->

定义一个类型为 `unit Lazy.t`（与 `unit lazy_t` 同义）的值，使得使用 `Lazy.force` 强制求值该值时会打印 `"Hello lazy world"`。
如果再次强制求值，则不应再打印该字符串。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "lazy and")}}

<!--
Define a function `(&&&) : bool Lazy.t -> bool Lazy.t -> bool`. It should behave
like a short circuit Boolean AND. That is, `lb1 &&& lb2` should first force
`lb1`. If it is `false`, the function should return `false`. Otherwise, it
should force `lb2` and return its value.
-->

定义一个函数 `(&&&) : bool Lazy.t -> bool Lazy.t -> bool`。它应表现为短路布尔与运算。
也就是说，`lb1 &&& lb2` 应首先强制求值 `lb1`。如果它为 `false`，函数应返回 `false`。
否则，它应强制求值 `lb2` 并返回其值。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "lazy sequence")}}

<!--
Implement `map` and `filter` for the `'a lazysequence` type provided in the
section on laziness.
-->

为「惰性」一节中提供的 `'a lazysequence` 类型实现 `map` 和 `filter`。
