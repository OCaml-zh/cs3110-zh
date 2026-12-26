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
# Memoization
-->

# 记忆化

<!--
In the previous section, we saw that the `Lazy` module memoizes the results of
computations, so that no time has to be wasted on recomputing them. Memoization
is a powerful technique for asymptotically speeding up simple recursive
algorithms, without having to change the way the algorithm works.
-->

在上一节中，我们看到 `Lazy` 【模块|Module】会对计算结果进行记忆化，从而无需浪费时间重复计算。
【记忆化|Memoization】是一项强大的技术，它可以在不改变简单递归算法工作方式的情况下，渐近地加速这些算法。

<!--
Let's see apply the Abstraction Principle and invent a way to memoize *any*
function, so that the function only had to be evaluated once on any given input.
We'll end up using imperative data structures (arrays and hash tables) as part
of our solution.
-->

让我们应用【抽象原则|Abstraction Principle】，设计一种能对**任意**函数进行记忆化的方法，
使得该函数在任何给定输入上只需计算一次。
作为解决方案的一部分，我们最终将使用命令式【数据结构|Data Structure】（数组和哈希表）。

<!--
## Fibonacci
-->

## 斐波那契

<!--
Let's again consider the problem of computing the nth Fibonacci number.
The naive recursive implementation takes exponential time, because of the
recomputation of the same Fibonacci numbers over and over again:
-->

让我们再次考虑计算第 n 个斐波那契数的问题。
朴素的递归实现需要【指数时间|Exponential Time】，因为它会反复计算相同的斐波那契数：

```{code-cell} ocaml
let rec fib n = if n < 2 then 1 else fib (n - 1) + fib (n - 2)
```

```{note}
<!--
To be precise, its running time turns out to be $O(\phi^n)$, where $\phi$ is the
golden ratio, $\frac{1 + \sqrt{5}}{2}$.
-->

准确地说，它的运行时间为 $O(\phi^n)$，其中 $\phi$ 是黄金比例 $\frac{1 + \sqrt{5}}{2}$。
```

<!--
If we record Fibonacci numbers as they are computed, we can avoid this redundant
work. The idea is that whenever we compute `f n`, we store it in a table indexed
by `n`. In this case the indexing keys are integers, so we can implement this
table using an array:
-->

如果我们边计算边记录斐波那契数，就可以避免这些冗余工作。
其思想是每当计算 `f n` 时，就把它存入一个以 `n` 为索引的表中。
在这种情况下，索引键是整数，因此我们可以用数组来实现这张表：

```{code-cell} ocaml
let fibm n =
  let memo : int option array = Array.make (n + 1) None in
  let rec f_mem n =
    match memo.(n) with
    | Some result -> (* computed already *) result
    | None ->
        let result =
          if n < 2 then 1 else f_mem (n - 1) + f_mem (n - 2)
        in
        (* record in table *)
        memo.(n) <- Some result;
        result
  in
  f_mem n
```

<!--
The function `f_mem` defined inside `fibm` contains the original recursive
algorithm, except before doing that calculation it first checks if the result
has already been computed and stored in the table in which case it simply
returns the result.
-->

在 `fibm` 内部定义的 `f_mem` 函数包含原始的递归算法，
只是在执行计算之前，它会先检查结果是否已经计算并存储在表中；如果是，就直接返回该结果。

<!--
How do we analyze the running time of this function? The time spent in a single
call to `f_mem` is $O(1)$ if we exclude the time spent in any recursive calls
that it happens to make. Now we look for a way to bound the total number of
recursive calls by finding some measure of the progress that is being made.
-->

我们如何分析这个函数的运行时间？
如果不计入它所发起的任何递归调用所花费的时间，单次调用 `f_mem` 的时间为 $O(1)$。
现在，我们寻找某种衡量进度的指标，以限制递归调用的总次数。

<!--
A good choice of progress measure, not only here but also for many uses of
memoization, is the number of non-empty entries in the table (i.e., entries that
contain `Some n` rather than `None`). Each time `f_mem` makes the two recursive
calls it also increases the number of non-empty entries by one (filling in a
formerly empty entry in the table with a new value). Since the table has only
`n` entries, there can thus only be a total of $O(n)$ calls to `f_mem`, for a
total running time of $O(n)$ (because we established above that each call takes
$O(1)$ time). This speedup from memoization thus reduces the running time from
exponential to linear, a huge change---e.g., for $n=4$ the speedup from
memoization is more than a factor of a million!
-->

一个很好的进度度量（不仅在此处，在许多记忆化场景中也是如此）是表中的非空条目数（即包含 `Some n` 而非 `None` 的条目）。
每次 `f_mem` 发起两次递归调用时，它也会将非空条目数加一（用新值填满表中先前为空的条目）。
由于表中只有 `n` 个条目，因此总共最多只有 $O(n)$ 次对 `f_mem` 的调用，总运行时间为 $O(n)$（因为我们上面已经确定每次调用耗时 $O(1)$）。
记忆化带来的这种加速将运行时间从指数级降低到了线性级，这是一个巨大的飞跃——例如，当 $n=4$ 时，记忆化带来的加速超过一百万倍！（译注：原文此处数字疑为笔误，通常指较大 $n$ 如 $n=40$。）

<!--
The key to being able to apply memoization is that there are common sub-problems
which are being solved repeatedly. Thus we are able to use some extra storage to
save on repeated computation.
-->

能够应用记忆化的关键在于存在被重复求解的公共子问题。
因此，我们可以利用一些额外的存储空间来节省重复计算。

<!--
Although this code uses imperative constructs (specifically, array update), the
side effects are not visible outside the function `fibm`. So from a client's
perspective, `fibm` is functional. There's no need to mention the imperative
implementation (i.e., the benign side effects) that are used internally.
-->

尽管这段代码使用了命令式构造（具体来说是数组更新），但【副作用|Side Effects】在函数 `fibm` 外部是不可见的。
因此从【客户端|Client】的角度来看，`fibm` 是函数式的。
没有必要提及内部使用的命令式实现（即良性副作用）。

<!--
## Memoization Using Higher-order Functions
-->

## 使用高阶函数实现记忆化

<!--
Now that we've seen an example of memoizing one function, let's use higher-order
functions to memoize any function. First, consider the case of memoizing a
non-recursive function `f`. In that case we simply need to create a hash table
that stores the corresponding value for each argument that `f` is called with
(and to memoize multi-argument functions we can use currying and uncurrying to
convert to a single argument function).
-->

既然我们已经看了一个对单个函数进行记忆化的例子，接下来让我们使用【高阶函数|Higher-Order Function】来对任意函数进行记忆化。
首先，考虑对非递归函数 `f` 进行记忆化的情况。
在这种情况下，我们只需创建一个哈希表，为调用 `f` 时传入的每个参数存储对应的值（而要对多参数函数进行记忆化，我们可以使用【柯里化|Currying】和【反柯里化|Uncurried】将其转换为单参数函数）。

```{code-cell} ocaml
let memo f =
  let h = Hashtbl.create 11 in
  fun x ->
    try Hashtbl.find h x
    with Not_found ->
      let y = f x in
      Hashtbl.add h x y;
      y
```

<!--
For recursive functions, however, the recursive call structure needs to be
modified. This can be abstracted out independent of the function that is being
memoized:
-->

然而，对于【递归函数|Recursive Function】，需要修改其递归调用结构。
这一点可以独立于待记忆化的函数而被抽象出来：

```{code-cell} ocaml
let memo_rec f =
  let h = Hashtbl.create 16 in
  let rec g x =
    try Hashtbl.find h x
    with Not_found ->
      let y = f g x in
      Hashtbl.add h x y;
      y
  in
  g
```

<!--
Now we can slightly rewrite the original `fib` function above using this general
memoization technique:
-->

现在我们可以使用这一通用的记忆化技术稍微重写上面原始的 `fib` 函数：

```{code-cell} ocaml
let fib_memo =
  let fib self n =
    if n < 2 then 1 else self (n - 1) + self (n - 2)
  in
  memo_rec fib
```

<!--
## Just for Fun: Party Optimization
-->

## 趣味示例：派对优化

<!--
Suppose we want to throw a party for a company whose org chart is a binary tree.
Each employee has an associated “fun value” and we want the set of invited
employees to have a maximum total fun value. However, no employee is fun if his
superior is invited, so we never invite two employees who are connected in the
org chart. (The less fun name for this problem is the maximum weight independent
set in a tree.) For an org chart with $n$ employees, there are $2^{n}$ possible 
invitation lists, so the naive algorithm that compares the fun of every valid 
invitation list takes exponential time.
-->

假设我们要为一家组织架构为【二叉树|Binary Tree】的公司举办派对。
每位员工都有一个关联的「趣味值」，我们希望受邀员工集合的总趣味值最大。
然而，如果某位员工的上级被邀请了，那么这位员工就不再有趣，因此我们绝不邀请组织架构中直接相连的两名员工。
（这个问题不那么有趣的学名叫做「树的最大权独立集」。）
对于一家有 $n$ 名员工的公司，有 $2^{n}$ 种可能的邀请名单，因此比较每种有效邀请名单趣味值的朴素算法需要指数时间。

<!--
We can use memoization to turn this into a linear-time algorithm. We start by
defining a variant type to represent the employees. The `int` at each node is
the fun.
-->

我们可以使用【记忆化|Memoization】将其转化为线性时间算法。
我们首先定义一个【变体|Variant】类型来表示员工，每个节点上的 `int` 表示趣味值。

```ocaml
type tree = Empty | Node of int * tree * tree
```

<!--
Now, how can we solve this recursively? One important observation is that in any
tree, the optimal invitation list that doesn't include the root node will be the
union of optimal invitation lists for the left and right subtrees. And the
optimal invitation list that does include the root node will be the union of
optimal invitation lists for the left and right children that do not include
their respective root nodes. So it seems useful to have functions that optimize
the invite lists for the case where the root node is required to be invited, and
for the case where the root node is excluded. We'll call these two functions
`party_in` and `party_out`. Then the result of party is just the maximum of
these two functions:
-->

那么，我们该如何递归地求解呢？
一个重要的观察是：在任意一棵树中，不包含根节点的最优邀请名单，等于左子树和右子树各自最优邀请名单的【并集|Union】。
而包含根节点的最优邀请名单，等于左孩子和右孩子各自不包含其根节点的最优邀请名单的并集。
因此，分别针对「必须邀请根节点」和「排除根节点」这两种情况编写优化邀请名单的函数似乎很有用。
我们将这两个函数称为 `party_in` 和 `party_out`。那么 `party` 的结果就是这两个函数的最大值：

```{code-cell} ocaml
module Unmemoized = struct
  type tree =
    | Empty
    | Node of int * tree * tree

  (* Returns optimum fun for t. *)
  let rec party t = max (party_in t) (party_out t)

  (* Returns optimum fun for t assuming the root node of t
   * is included. *)
  and party_in t =
    match t with
    | Empty -> 0
    | Node (v, left, right) -> v + party_out left + party_out right

  (* Returns optimum fun for t assuming the root node of t
   * is excluded. *)
  and party_out t =
    match t with
    | Empty -> 0
    | Node (v, left, right) -> party left + party right
end
```

<!--
This code has exponential running time. But notice that there are only $n$
possible distinct calls to party. If we change the code to memoize the results
of these calls, the performance will be linear in $n$. Here is a version that
memoizes the result of party and also computes the actual invitation lists.
Notice that this code memoizes results directly in the tree.
-->

这段代码的运行时间是指数级的。但请注意，对 `party` 的不同调用总共只有 $n$ 种可能。
如果我们修改代码以记忆化这些调用的结果，性能就会与 $n$ 成线性关系。
下面是一个既记忆化 `party` 结果、又计算实际邀请名单的版本。
请注意，这段代码直接将结果记忆化在树中。

```{code-cell} ocaml
module Memoized = struct
  (* This version memoizes the optimal fun value for each tree node. It
     also remembers the best invite list. Each tree node has the name of
     the employee as a string. *)
  type tree =
    | Empty
    | Node of
        int * string * tree * tree * (int * string list) option ref

  let rec party t : int * string list =
    match t with
    | Empty -> (0, [])
    | Node (_, name, left, right, memo) -> (
        match !memo with
        | Some result -> result
        | None ->
            let infun, innames = party_in t in
            let outfun, outnames = party_out t in
            let result =
              if infun > outfun then (infun, innames)
              else (outfun, outnames)
            in
            memo := Some result;
            result)

  and party_in t =
    match t with
    | Empty -> (0, [])
    | Node (v, name, l, r, _) ->
        let lfun, lnames = party_out l and rfun, rnames = party_out r in
        (v + lfun + rfun, name :: lnames @ rnames)

  and party_out t =
    match t with
    | Empty -> (0, [])
    | Node (_, _, l, r, _) ->
        let lfun, lnames = party l and rfun, rnames = party r in
        (lfun + rfun, lnames @ rnames)
end
```

<!--
Why was memoization so effective for solving this problem? As with the Fibonacci
algorithm, we had the overlapping sub-problems property, in which the naive
recursive implementation called the function party many times with the same
arguments. Memoization saves all those calls. Further, the party optimization
problem has the property of optimal substructure, meaning that the optimal
answer to a problem is computed from optimal answers to sub-problems. Not all
optimization problems have this property. The key to using memoization
effectively for optimization problems is to figure out how to write a recursive
function that implements the algorithm and has two properties. Sometimes this
requires thinking carefully.
-->

为什么记忆化在解决这个问题上如此有效？
与斐波那契算法一样，这里存在重叠子问题性质，朴素的递归实现会用相同的参数多次调用 `party` 函数，而记忆化省去了所有这些调用。
此外，派对优化问题还具有最优子结构性质，也就是说，问题的最优解是由子问题的最优解计算得出的。
并非所有优化问题都具有这一性质。
有效利用记忆化解决优化问题的关键，在于弄清楚如何编写一个实现该算法并具备这两个性质的递归函数。有时这需要仔细思考。

<!--
*****
MRC 7/22/21: the section below needs a lot more explanation. Also the value
`big` was undefined in the original notes, so the code didn't compile.
I added a definition of `target + 1` but IDK whether that's "big enough".
*****

## Optimal Line Breaking

Here is a more involved example. Suppose that we have some text that we want to
format as a paragraph within a certain column width. For example, we might have
to do this if we were writing a web browser. For simplicity we will assume that
all characters have the same width. A formatting of the text consists of
choosing certain pairs of words to put line breaks in between. For example, when
applied to the list of words in this paragraph, with width 60, we want output
like the following:

```ocaml
let it =
  ["Here is a more involved example of memoization. Suppose that",
   "we have some text that we want to format as a paragraph",
   ...
   "applied to the list of words in this paragraph, with width",
   "60, we want output like the following:"] : string list
```

A good formatting uses up a lot of each column, and also gives each line similar
widths. The greedy approach would be to just fill each line as much as possible,
but this can result in lines with very different lengths. For example, if we
format the string “this may be a difficult example” at a width of 13 characters,
we get a formatting that could be improved:

```text
this may be a
difficult
example
```

Note that the optimal splitting is:
```text
this may be
a difficult
example
```

The TeX formatting program does a good job of keeping line widths similar by
finding the formatting that minimizes the sum of the cube of the leftover space
in each line (except for the last). However, for $n$ words, there are
$\Omega(2^n)$ possible formattings, so the algorithm can't possibly check them
all for large text inputs. Remarkably, we can use memoization to find the
optimal formatting efficiently. In fact, memoization is useful for many
optimization problems.

We start by writing a simple recursive algorithm to walk down the list and try
either inserting a line break after each word, or not inserting a linebreak:

```{code-cell} ocaml
(** Result of formatting a string. A result [(lst, n)] means a string
    was formatted into the lines in [lst], with a total sum-of-cubes
    cost of [n]. Invariant: the list is never empty. *)
type break_result = string list * int

(** Result: format the words in [words] into a list of lines optimally,
    minimizing the sum of the cubes of differences between the line
    lengths and [target]. Performance: worst-case time is exponential in
    the number of words. *)
let linebreak1 (words : string list) (target : int) : string list =
  let rec lb (clen : int) (words : string list) : break_result =
    match words with
    | [] -> ([ "" ], 0) (* no charge for last line *)
    | word :: rest ->
        (* Try two ways of doing it: (1) insert a linebreak right after
           current word, or (2) continue the current line. Pick the
           better one. *)
        let wlen = String.length word in
        let contlen = if clen = 0 then wlen else clen + 1 + wlen in
        let l1, c1' = lb 0 rest in
        let cube x = x * x * x in
        let c1 = c1' + cube (target - contlen) in
        if contlen <= target then
          match lb contlen rest with
          | [], _ -> failwith "invariant violated"
          | h2 :: t2, c2 ->
              if c1 < c2 then (word :: l1, c1)
              else
                ((if h2 = "" then word else word ^ " " ^ h2) :: t2, c2)
        else
          let big = target + 1 in
          (word :: l1, big)
  in
  let result, cost = lb 0 words in
  result
```

This algorithm is exponential because it computes all possible formattings. It
is therefore much too slow to be practical.

The key observation is that in the optimal formatting of a paragraph of text,
the formatting of the text past any given point is the optimal formatting of
just that text, given that its first character starts at the column position
where the prior formatted text ends. Thus, the formatting problem has optimal
substructure when cast in this way.

So if we compute the best formatting after a particular line break position,
that formatting is the best for all possible formattings of the text before the
break.

We can make `linebreak` take linear time by memoizing the best formatting for
the calls where `clen = 0`. (We could memoize all calls, but that wouldn't
improve speed much.) This requires just introducing a function `lb_mem` that
looks up and records memoized formatting results:

```ocaml
(** Result of formatting a string. A result [(lst, n)] means a string
    was formatted into the lines in [lst], with a total sum-of-cubes
    cost of [n]. Invariant: the list is never empty. *)
type break_result = string list * int

(* Same spec as linebreak1. Performance: worst-case time is linear in
   the number of words. *)
let linebreak2 (words : string list) (target : int) : string list =
  let memo : break_result option array =
    Array.make (List.length words + 1) None
  in
  let rec lb_mem (words : string list) : break_result =
    let n = List.length words in
    match Array.get memo n with
    | Some br -> br
    | None ->
        let br = lb 0 words in
        Array.set memo n (Some br);
        br
  and lb (clen : int) (words : string list) : break_result =
    match words with
    | [] -> ([ "" ], 0) (* no charge for last line *)
    | word :: rest -> (
        let wlen = String.length word in
        let contlen = if clen = 0 then wlen else clen + 1 + wlen in
        let l1, c1' = lb_mem rest in
        let c1 = c1' + cube (target - contlen) in
        if contlen > target then
          let big = target + 1 in
          (word :: l1, big)
        else
          match lb contlen rest with
          | [], _ -> failwith "invariant violated"
          | h2 :: t2, c2 ->
              if c1 < c2 then (word :: l1, c1)
              else
                ((if h2 = "" then word else word ^ " " ^ h2) :: t2, c2))
  in
  let result, cost = lb 0 words in
  result
```
-->
