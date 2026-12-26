<!--
# Amortized Analysis
-->

# 摊还分析

{{ video_embed | replace("%%VID%%", "1fPx0hcXlRg")}}

<!--
Our analysis of the efficiency of hash table operations concluded that `find`
runs in expected constant time, where the modifier "expected" is needed to
express the fact the performance is on average and depends on the hash function
satisfying certain properties.
-->

我们对哈希表操作效率的分析得出结论：`find` 在期望常数时间内运行，
其中修饰词「期望」用于表达这一性能是平均意义上的，并且依赖于【哈希函数|Hash Function】满足某些性质。

<!--
We also concluded that `insert` would usually run in expected constant time, but
that in the worst case it would require linear time because of needing to rehash
the entire table. That kind of defeats the goal of a hash table, which is to
offer constant-time performance, or at least as close to it as we can get.
-->

我们还得出结论：`insert` 通常也在期望常数时间内运行，但在最坏情况下，由于需要重新哈希整张表，它需要线性时间。
这在某种程度上违背了哈希表的目标——提供常数时间性能，或者至少尽可能接近常数时间。

<!--
It turns out there is another way of looking at this analysis that allows us to
conclude that `insert` does have "amortized" expected constant time
performance&mdash;that is, for excusing the occasional worst-case linear
performance. Right away, we have to acknowledge this technique is just a change
in perspective. We're not going to change the underlying algorithms. The
`insert` algorithm will still have worst-case linear performance. That's a fact.
-->

事实证明，还有另一种看待这种分析的方式，使我们能够得出结论：`insert` 确实具有「摊还」期望常数时间性能——
也就是说，它为偶尔出现的最坏情况线性性能提供了合理的解释。
我们必须立即承认，这项技术只是视角上的转变。我们并不会改变底层算法。
`insert` 算法在最坏情况下仍然具有线性性能，这是一个事实。

<!--
But the change in perspective we now undertake is to recognize that if it's very
rare for `insert` to require linear time, then maybe we can "spread out" that
cost over all the other calls to `insert`. It's a creative accounting trick!
-->

但我们现在采取的视角转变是认识到：如果 `insert` 极少需要线性时间，
那么也许我们可以把这一代价「分摊」到对 `insert` 的所有其他调用上。这是一个巧妙的记账技巧！

<!--
**Sushi vs. Ramen.** Let's amuse ourselves with a real-world example for a
moment. Suppose that you have $20 to spend on lunches for the week. You like to
eat sushi, but you can't afford to have sushi every day. So instead you eat as
follows:

- Monday: $1 ramen
- Tuesday: $1 ramen
- Wednesday: $1 ramen
- Thursday: $1 ramen
- Friday: $16 sushi
-->

**寿司与拉面** 让我们先用一个现实生活中的例子轻松一下。
假设你这一周有 20 美元的午餐预算。你喜欢吃寿司，但买不起每天吃。于是你这样安排：

- 周一：1 美元拉面
- 周二：1 美元拉面
- 周三：1 美元拉面
- 周四：1 美元拉面
- 周五：16 美元寿司

<!--
Most of the time, your lunch was cheap. On a rare occasion, it was expensive. So
you could look at it in one of two ways:

- My worst-case lunch cost was $16.
- My average lunch cost was $4.
-->

大多数时候，你的午餐都很便宜；在极少数情况下，它很昂贵。所以你可以从两个角度来看待这件事：

- 我最坏情况下的午餐花费是 16 美元。
- 我的平均午餐花费是 4 美元。

<!--
Both are true statements, but maybe the latter is more helpful in understanding
your spending habits.
-->

这两种说法都是真的，但后者可能更有助于理解你的消费习惯。

<!--
**Back to Hash Tables.** It's the same with hash tables. Even though `insert` is
occasionally expensive, it's so rarely expensive that the average cost of an
operation is actually constant time! But, we need to do more complicated math
(or more complicated than our lunch budgeting anyway) to actually demonstrate
that's true.
-->

**回到哈希表** 哈希表也是如此。尽管 `insert` 偶尔很昂贵，但它昂贵的频率如此之低，
以至于单次操作的平均代价实际上是常数时间！
不过，我们需要做一些更复杂的数学推导（至少比计算午餐预算更复杂）来真正证明这一点。

<!--
## Amortized Analysis of Hash Tables
-->

## 哈希表的摊还分析

{{ video_embed | replace("%%VID%%", "GwnYcPmn8PQ")}}

<!--
"Amortization" is a financial term. One of its meanings is to pay off a debt
over time. In algorithmic analysis, we use it to refer to paying off the cost of
an expensive operation by inflating the cost of inexpensive operations. In
effect, we pre-pay the cost of a later expensive operation by adding some
additional cost to earlier cheap operations.
-->

「摊还（Amortization）」是一个金融术语，其含义之一是随时间逐步偿还债务。
在算法分析中，我们用它来指通过提高廉价操作的代价，来抵消昂贵操作的代价。
实际上，我们是通过给早期廉价操作增加一些额外代价，来「预付」后期昂贵操作的代价。

<!--
The *amortized complexity* or *amortized running time* of a sequence of
operations that each have cost $T_1, T_2, \ldots, T_n$, is just the average cost
of each operation:
-->

一系列代价分别为 $T_1, T_2, \ldots, T_n$ 的操作，其【摊还复杂度|Amortized Complexity】或【摊还运行时间|Amortized Running Time】就是每次操作的平均代价：

$$
\frac{T_1 + T_2 + \dotsb + T_n}{n}.
$$

<!--
Thus, even if one operation is especially expensive, we could average that out
over a bunch of inexpensive operations.
-->

因此，即使某一次操作特别昂贵，我们也可以将其平均分摊到一大批廉价操作上。

{{ video_embed | replace("%%VID%%", "eKzgddLniSw")}}

<!--
Applying that idea to a hash table, let's analyze what happens when an insert
operation causes an expensive resize. Assume the table resizes when the load
factor reaches 2. (That is more proactive than OCaml's `Hashtbl`, which resizes
when the load factor *exceeds* 2. It doesn't really matter which choice we make,
but resize-on-reaching will simplify our analysis a little.)
-->

将这个想法应用到哈希表上，我们来分析当一次插入操作引发昂贵的【调整大小|Resizing】时会发生什么。
假设表在【负载因子|Load Factor】达到 2 时调整大小。
（这比 OCaml 的 `Hashtbl` 更积极，后者是在负载因子**超过** 2 时调整大小。选哪种方式其实无关紧要，但在达到时调整大小会让我们的分析稍微简单一些。）

<!--
Suppose the table has 8 bindings and 8 buckets. Then 8 more inserts are made.
The first 7 are (expected) constant-time, but the 8th insert is linear time: it
increases the load factor to 2, causing a resize, thus causing rehashing of all
16 bindings into a new table. The total cost over that series of operations is
therefore: the cost of 8 inserts into the old table, plus the cost of allocating 
a new 16-element table, plus the cost of 16 inserts into the new table.
That is, a total cost of 40.
So the average cost of each operation in the sequence is 40/8 = 5 inserts.
-->

假设该表有 8 个绑定和 8 个桶，随后又执行了 8 次插入。
前 7 次是（期望）常数时间的，但第 8 次插入是线性时间的：
它将负载因子提高到 2，触发调整大小，从而导致所有 16 个绑定被重新哈希到一张新表中。
因此，这一系列操作的总代价为：向旧表执行 8 次插入的代价，加上分配一张新的 16 元素表的代价，再加上向新表执行 16 次插入的代价。
总代价为 40。
所以该序列中每次操作的平均代价为 40/8 = 5 次插入。

<!--
In other words, if we just pretended each insert cost five times its normal
price, the final operation in the sequence would have been "pre-paid" by the
extra price we paid for earlier inserts. And all of them would be constant-time,
since five times a constant is still a constant.
-->

换句话说，如果我们假装每次插入的代价是其正常价格的五倍，
那么序列中的最后一次操作就已经被前面插入时多付的代价「预付」过了。
而且它们全都是常数时间的，因为常数的五倍仍然是常数。

<!--
Generalizing from the example above, let's suppose that the number of buckets
currently in a hash table is $2^n$, and that the load factor is currently 1.
Therefore, there are currently $2^n$ bindings in the table. Next:

- A series of $2^n - 1$ inserts occurs. There are now $2^n + 2^n - 1$ bindings
  in the table.

- One more insert occurs. That brings the number of bindings up to $2^n + 2^n$,
  which is $2^{n+1}$. But the number of buckets is $2^n$, so the load factor
  just reached 2. A resize is necessary.

- The resize occurs. It costs $2^{n+1}$ to allocate memory for the new table.
  That doubles the number of buckets. All $2^{n+1}$ bindings
  have to be reinserted into the new table, which is of size $2^{n+1}$. The load
  factor is back down to 1.
-->

将上述例子推广，假设哈希表当前的桶数为 $2^n$，且当前负载因子为 1。
因此，表中当前有 $2^n$ 个绑定。接下来：

- 执行了一系列 $2^n - 1$ 次插入。现在表中有 $2^n + 2^n - 1$ 个绑定。

- 再执行一次插入。这使得绑定总数达到 $2^n + 2^n$，即 $2^{n+1}$。但桶数仍为 $2^n$，因此负载因子刚好达到 2，需要调整大小。

- 执行调整大小。为新表分配内存的代价为 $2^{n+1}$，这使桶数翻倍。
  所有 $2^{n+1}$ 个绑定都必须重新插入到大小为 $2^{n+1}$ 的新表中。负载因子重新降回 1。

<!--
So in total we did $2^n + 2^{n+1}$ inserts, which included $2^n$ inserts of
bindings and $2^{n+1}$ re-insertions after the resize. We also incurred the 
cost of allocating a new table of size $2^{n+1}$ in memory, and that cost is $2^{n+1}$.
-->

因此我们总共执行了 $2^n + 2^{n+1}$ 次插入，其中包括 $2^n$ 次绑定插入以及调整大小后的 $2^{n+1}$ 次重新插入。
此外我们还承担了在内存中分配大小为 $2^{n+1}$ 的新表的代价，该代价为 $2^{n+1}$。

<!--
Over a series of $2^n$ insert operations, that's
an average cost of $\frac{2^n + 2^{n+1} + 2^{n+1}}{2^n}$, which equals 5. 
So if we just pretend each insert costs five times its normal price, 
every operation in the sequence is amortized (and expected) constant time.
-->

在 $2^n$ 次插入操作组成的序列上，平均代价为 $\frac{2^n + 2^{n+1} + 2^{n+1}}{2^n}$，等于 5。
所以如果我们假装每次插入的代价是其正常价格的五倍，序列中的每次操作都是摊还（且期望）常数时间的。

<!--
**Doubling vs. Constant-size Increasing.** Notice that it is crucial that the
array size grows by doubling (or at least geometrically). A bad mistake would be
to instead grow the array by a fixed increment&mdash;for example, 100 buckets at
time. Then we'd be in real trouble as the number of bindings continued to grow:
-->

**翻倍与定长增长** 请注意，数组大小按翻倍（或至少按几何级数）增长是至关重要的。
一个糟糕的错误是每次按固定增量增长数组——例如每次增加 100 个桶。
随着绑定数量不断增长，我们就会陷入真正的麻烦：

<!--
- Start with 100 buckets and 100 bindings.  The load factor is 1.

- **Round 1.** Insert 100 bindings. There are now 200 bindings and 100 buckets.
  The load factor is 2.

- Increase the number of buckets by 100 and rehash. That's 200 more insertions.
  The load factor is back down to 1.

- The average cost of each insert is so far just 3x the cost of an actual insert
  (100+200 insertions / 100 bindings inserted). So far so good.

- **Round 2.** Insert 200 more bindings. There are now 400 bindings and 200
  buckets. The load factor is 2.

- Increase the number of buckets **by 100** and rehash. That's 400 more
  insertions. There are now 400 bindings and 300 buckets. The load factor is
  400/300 = 4/3, not 1.

- The average cost of each insert is now (100+200+200+400) / 300 = 3. That's
  still okay.

- **Round 3.** Insert 200 more bindings. There are now 600 bindings and 300
  buckets. The load factor is 2.

- Increase the number of buckets **by 100** and rehash. That's 600 more
  insertions. There are now 600 bindings and 400 buckets. The load factor is
  3/2, not 1.

- The average cost of each insert is now (100+200+200+400+200+600) / 500 = 3.4.
  It's going up.

- **Round 4.** Insert 200 more bindings. There are now 800 bindings and 400
  buckets. The load factor is 2.

- Increase the number of buckets **by 100** and rehash. That's 800 more
  insertions. There are now 800 bindings and 500 buckets. The load factor is
  8/5, not 1.

- The average cost of each insert is now (100+200+200+400+200+600+200+800) / 700
  = 3.9. It's continuing to go up, not staying constant.
-->

- 初始有 100 个桶和 100 个绑定，负载因子为 1。

- **第 1 轮。** 插入 100 个绑定。现在有 200 个绑定和 100 个桶，负载因子为 2。

- 将桶数增加 100 并重新哈希。这需要额外 200 次插入。负载因子降回 1。

- 到目前为止，每次插入的平均代价仅为实际插入代价的 3 倍（(100+200) / 100）。目前看起来还不错。

- **第 2 轮。** 再插入 200 个绑定。现在有 400 个绑定和 200 个桶，负载因子为 2。

- 将桶数**增加 100** 并重新哈希。这需要额外 400 次插入。现在有 400 个绑定和 300 个桶。负载因子是 400/300 = 4/3，而非 1。

- 现在每次插入的平均代价为 (100+200+200+400) / 300 = 3。还算可以。

- **第 3 轮。** 再插入 200 个绑定。现在有 600 个绑定和 300 个桶，负载因子为 2。

- 将桶数**增加 100** 并重新哈希。这需要额外 600 次插入。现在有 600 个绑定和 400 个桶。负载因子是 3/2，而非 1。

- 现在每次插入的平均代价为 (100+200+200+400+200+600) / 500 = 3.4。它在上升。

- **第 4 轮。** 再插入 200 个绑定。现在有 800 个绑定和 400 个桶，负载因子为 2。

- 将桶数**增加 100** 并重新哈希。这需要额外 800 次插入。现在有 800 个绑定和 500 个桶。负载因子是 8/5，而非 1。

- 现在每次插入的平均代价为 (100+200+200+400+200+600+200+800) / 700 = 3.9。它在持续上升，并未保持常数。

<!--
After $k$ rounds we have $200k$ bindings and $100(k+1)$ buckets. We have called
`insert` to insert $100+200(k-1)$ bindings, but all the rehashing has caused us to
do $100+200(k-1)+\sum_{i=1}^{k} 200i$ actual insertions. That last term is the
real problem. It's quadratic:
-->

经过 $k$ 轮后，我们有 $200k$ 个绑定和 $100(k+1)$ 个桶。
我们调用 `insert` 插入了 $100+200(k-1)$ 个绑定，但所有重新哈希总共导致我们执行了 $100+200(k-1)+\sum_{i=1}^{k} 200i$ 次实际插入。
最后一项才是真正的问题，它是二次方的：

$$
\sum_{i=1}^{k} 200i \quad = \quad 200 \sum_{i=1}^k i = \quad 200 \frac{k(k+1)}{2} \quad = \quad 100 (k^2 + k) .
$$

<!--
So over a series of $n$ calls to `insert`, we do $O(n^2)$ actual inserts. That
makes the amortized cost of `insert` be $O(n)$, which is linear! Not constant.
-->

因此，在 $n$ 次 `insert` 调用组成的序列上，我们执行了 $O(n^2)$ 次实际插入。
这使得 `insert` 的摊还代价成为 $O(n)$，即线性的！而非常数。

<!--
That's why it's so important to double the size of the array at each rehash.
It's what gives us the amortized constant-time performance.
-->

这就是为什么每次重新哈希时将数组大小翻倍如此重要——正是它给了我们摊还常数时间的性能。

<!--
## Amortized Analysis of Batched Queues
-->

## 批处理队列的摊还分析

{{ video_embed | replace("%%VID%%", "7OV9iKT0Huw")}}

<!--
The implementation of [batched queues][bq] with two lists was in a way more
efficient than the implementation with just one list, because it managed to
achieve a constant time `enqueue` operation. But, that came at the tradeoff of
making the `dequeue` operation sometimes take more than constant time: whenever
the outbox became empty, the inbox had to be reversed, which required an
additional linear-time operation.
-->

用两个列表实现的[批处理队列][bq]在某种程度上比仅用一个列表的实现更高效，因为它设法实现了常数时间的 `enqueue` 操作。
但这带来了一个【权衡|Tradeoff】：`dequeue` 操作有时需要超过常数的时间；
每当【发件箱|Outbox】变空时，必须反转【收件箱|Inbox】，这需要一次额外的线性时间操作。

[bq]: ../modules/functional_data_structures

<!--
As we observed then, the reversal is relatively rare. It happens only when the
outbox gets exhausted. Amortized analysis gives us a way to account for that. We
can actually show that the `dequeue` operation is amortized constant time.
-->

正如我们当时观察到的，这种反转相对罕见，它只在发件箱耗尽时发生。
【摊还分析|Amortized Analysis】为我们提供了一种解释方法：我们实际上可以证明 `dequeue` 操作是摊还常数时间的。

<!--
To keep the analysis simple at first, let's assume the queue starts off with
exactly one element `1` already enqueued, and that we do three `enqueue`
operations of `2`, `3`, then `4`, followed by a single `dequeue`. The single
initial element would end up in the outbox. All three `enqueue` operations would
cons an element onto the inbox. So just before the `dequeue`, the queue looks
like:
-->

为了最初保持分析简单，假设队列一开始已经入队了一个元素 `1`，
然后我们对 `2`、`3`、`4` 执行三次 `enqueue` 操作，再执行一次 `dequeue`。
唯一的初始元素会进入发件箱，三次 `enqueue` 操作都会将一个元素 cons 到收件箱上。
因此在 `dequeue` 之前，队列看起来像这样：

```ocaml
{o = [1]; i = [4; 3; 2]}
```

<!--
and after the `dequeue`:
-->

在 `dequeue` 之后：

```ocaml
{o = [2; 3; 4]; i = []}
```

<!--
It required

- 3 cons operations to do the 3 enqueues, and

- another 3 cons operations to finish the dequeue by reversing the list.
-->

这需要：

- 3 次 cons 操作来完成 3 次入队，以及

- 另外 3 次 cons 操作通过反转列表来完成出队。

<!--
That's a total of 6 cons operations to do the 4 `enqueue` and `dequeue`
operations. The average cost is therefore 1.5 cons operations per queue
operation. There were other pattern matching operations and record
constructions, but those all took only constant time, so we'll ignore them.
-->

完成这 4 次 `enqueue` 和 `dequeue` 操作总共需要 6 次 cons 操作。
因此每次队列操作的平均代价为 1.5 次 cons 操作。
虽然还有其他【模式匹配|Pattern Matching】操作和【记录体|Record】构造，但它们都只需常数时间，因此我们忽略它们。

<!--
What about a more complicated situation, where there are `enqueues` and
`dequeues` interspersed with one another? Trying to take averages over the
series is going to be tricky to analyze. But, inspired by our analysis of hash
tables, suppose we pretend that the cost of each `enqueue` is twice its actual
cost, as measured in cons operations? Then at the time an element is enqueued,
we could "prepay" the later cost that will be incurred when that element is
cons'd onto the reversed list.
-->

那么对于更复杂的情况——`enqueue` 和 `dequeue` 相互交错——又该如何分析呢？
直接对操作序列求平均会很棘手。
但受哈希表分析的启发，假设我们假装每次 `enqueue` 的代价（以 cons 操作衡量）是其实际代价的两倍？
那么在元素入队时，我们就可以「预付」该元素日后被 cons 到反转列表上时所需的代价。

<!--
The `enqueue` operation is still constant time, because even though we're now
pretending its cost is 2 instead of 1, it's still the case that 2 is a constant.
And the `dequeue` operation is amortized constant time:

- If `dequeue` doesn't need to reverse the inbox, it really does just constant
  work, and

- If `dequeue` does need to reverse an inbox with $n$ elements, it already
  has $n$ units of work "saved up" from each of the enqueues of those $n$
  elements.
-->

`enqueue` 操作仍然是常数时间的，因为尽管我们现在假装它的代价是 2 而非 1，但 2 依然是个常数。
而 `dequeue` 操作是摊还常数时间的：

- 如果 `dequeue` 不需要反转收件箱，它实际上只做了常数工作；

- 如果 `dequeue` 需要反转一个包含 $n$ 个元素的收件箱，它已经从这 $n$ 个元素各自的入队操作中「存下」了 $n$ 个单位的工作。

<!--
So if we just pretend each enqueue costs twice its normal price, every operation
in a sequence is amortized constant time. Is this just a bookkeeping trick?
Absolutely. But it also reveals the deeper truth that on average we get
constant-time performance, even though some operations might rarely have
worst-case linear-time performance.
-->

因此，只要我们假装每次入队的代价是其正常价格的两倍，序列中的每次操作都是摊还常数时间的。
这只是一个记账技巧吗？绝对是。
但它也揭示了一个更深层的事实：尽管某些操作极少会出现最坏情况下的线性时间性能，但在平均意义上我们获得了常数时间性能。

<!--
## Bankers and Physicists
-->

## 银行家与物理学家

{{ video_embed | replace("%%VID%%", "-846PptyO7Q")}}

<!--
Conceptually, amortized analysis can be understood in three ways:

1. Taking the average cost over a series of operations. This is what we've done
   so far.

2. Keeping a "bank account" at each individual element of a data structure. Some
   operations deposit credits, and others withdraw them. The goal is for account
   totals to never be negative. The amortized cost of any operation is the
   actual cost, plus any credits deposited, minus any credits spent. So if an
   operation actually costs $n$ but spends $n-1$ credits, then its amortized
   cost is just $1$. This is called the *banker's method* of amortized analysis.

3. Regarding the entire data structure as having an amount of "potential energy"
   stored up. Some operations increase the energy, some decrease it. The energy
   should never be negative. The amortized cost of any operation is its actual
   cost, plus the change in potential energy. So if an operation actually costs
   $n$, and before the operation the potential energy is $n$, and after the
   operation the potential energy is $0$, then the amortized cost is $n + (0 -
   n)$, which is just $0$. This is called the *physicist's method* of amortized
   analysis.
-->

从概念上讲，【摊还分析|Amortized Analysis】可以从三种方式理解：

1. 计算一系列操作的平均代价。这就是我们目前为止所做的。

2. 在数据结构的每个个体元素上维护一个「银行账户」。有些操作存入【信用点|Credits】，有些操作支取它们。
   目标是账户总额永远不为负。任意操作的摊还代价等于其实际代价加上存入的信用点，再减去花费的信用点。
   因此，如果某次操作实际代价为 $n$ 但花费了 $n-1$ 个信用点，那么它的摊还代价就只是 $1$。
   这被称为摊还分析的【银行家法|Banker's Method】。

3. 将整个数据结构视为存储了一定的【势能|Potential Energy】。有些操作增加能量，有些操作减少能量，能量永远不应为负。
   任意操作的摊还代价等于其实际代价加上势能的变化量。
   因此，如果某次操作实际代价为 $n$，操作前势能为 $n$，操作后势能为 $0$，那么摊还代价就是 $n + (0 - n)$，即 $0$。
   这被称为摊还分析的【物理学家法|Physicist's Method】。

{{ video_embed | replace("%%VID%%", "ICT_TfQUa8w")}}

<!--
The banker's and physicist's methods can be easier to use in many situations
than a complicated analysis of a series of operations. Let's revisit our
examples so far to illustrate their use:
-->

在许多情况下，银行家法和物理学家法比复杂地分析操作序列更容易使用。
让我们回顾一下目前为止的例子来说明它们的用法：

<!--
- **Banker's method, hash tables:** The table starts off empty. When a binding
  is added to the table, save up 1 credit in its account. When a rehash becomes
  necessary, every binding is guaranteed to have 1 credit. Use that credit to
  pay for the rehash. Now all bindings have 0 credits. From now on, when a
  binding is added to the table, save up 1 credit in its account and 1 credit in
  the account of any one of the bindings that has 0 credits. At the time the
  next rehash becomes necessary, the number of bindings has doubled. But since
  we've saved 2 credits at each insertion, every binding now has 1 credit in its
  account again. So we can pay for the rehash. The accounts never go negative,
  because they always have either 0 or 1 credit.
-->

- **银行家法，哈希表：** 表初始为空。每当向表中添加一个绑定时，在其账户中存入 1 个信用点。
  当需要重新哈希时，每个绑定都保证拥有 1 个信用点。用该信用点支付重新哈希的代价。
  现在所有绑定的信用点都为 0。此后，每当向表中添加一个绑定时，在其账户中存入 1 个信用点，并在任意一个信用点为 0 的绑定的账户中也存入 1 个信用点。
  当下次需要重新哈希时，绑定数量已经翻倍；但由于我们每次插入存下了 2 个信用点，此时每个绑定的账户中又都有了 1 个信用点，于是可以支付重新哈希的代价。
  账户永远不会变为负数，因为它们始终只有 0 或 1 个信用点。

<!--
- **Banker's method, batched queues:** When an element is added to the queue,
  save up 1 credit in its account. When the inbox must be reversed, use the
  credit in each element to pay for the cons onto the outbox. Since elements
  enter at the inbox and transition at most once to the outbox, every element
  will have 0 or 1 credits. So the accounts never go negative.
-->

- **银行家法，批处理队列：** 每当向队列添加一个元素时，在其账户中存入 1 个信用点。
  当必须反转收件箱时，用每个元素中的信用点支付将其 cons 到发件箱上的代价。
  由于元素从收件箱进入且最多转移到发件箱一次，每个元素都将拥有 0 或 1 个信用点，因此账户永远不会变为负数。

<!--
- **Physicist's method, hash tables:** At first, define the potential energy of
  the table to be the number of bindings inserted. That energy will therefore
  never be negative. Each insertion increases the energy by 1 unit. When the
  first rehash is needed after inserting $n$ bindings, the potential energy is
  $n$. The potential goes back down to $0$ at the rehash. So the actual cost is
  $n$, but the change in potential is $n$, which makes the amortized cost $0$,
  or constant. From now on, define the potential energy to be twice the number
  of bindings inserted since the last rehash. Again, the energy will never be
  negative. Each insertion increases the energy by 2 units. When the next rehash
  is needed after inserting $n$ bindings, there will be $2n$ bindings that need
  to be rehashed. Again, the amortized cost will be constant, because the actual
  cost of $2n$ re-insertions is offset by the $2n$ change in potential.
-->

- **物理学家法，哈希表：** 最初，将表的势能定义为已插入的绑定数量。因此该能量永远不会为负。
  每次插入使能量增加 1 个单位。在插入 $n$ 个绑定后需要第一次重新哈希时，势能为 $n$；重新哈希时势能降回 $0$。
  因此实际代价为 $n$，而势能变化也为 $n$，这使得摊还代价为 $0$，即常数。
  此后，将势能定义为自上次重新哈希以来插入的绑定数量的两倍。同样，能量永远不会为负。
  每次插入使能量增加 2 个单位。在再插入 $n$ 个绑定后需要下次重新哈希时，将有 $2n$ 个绑定需要重新哈希。
  同样，摊还代价将是常数，因为 $2n$ 次重新插入的实际代价被 $2n$ 的势能变化所抵消。

<!--
- **Physicist's method, batched queues:** Define the potential energy of the
  queue to be the length of the inbox. It therefore will never be negative. When
  a `dequeue` has to reverse an inbox of length $n$, there is an actual cost of
  $n$ but a change in potential of $n$ too, which offsets the cost and makes it
  constant.
-->

- **物理学家法，批处理队列：** 将队列的势能定义为收件箱的长度。因此它永远不会为负。
  当 `dequeue` 必须反转一个长度为 $n$ 的收件箱时，实际代价为 $n$，但势能变化也是 $n$，两者相互抵消，使其成为常数。

<!--
The two methods are equivalent in their analytical power:

- To convert a banker's analysis into a physicist's, just make the potential be
  the sum of all the credits in the individual accounts.

- To convert a physicist's analysis into a banker's, just designate one
  distinguished element of the data structure to be the only one that will ever
  hold any credits, and have each operation deposit or withdraw the change in
  potential into that element's account.
-->

这两种方法在分析能力上是等价的：

- 要将银行家法分析转换为物理学家法，只需将势能定义为所有个体账户中信用点的总和即可。

- 要将物理学家法分析转换为银行家法，只需指定数据结构中的一个特殊元素作为唯一持有信用点的元素，并让每次操作都将势能的变化量存入或支取自该元素的账户即可。

<!--
So, the choice of which to use really just depends on which is easier for the
data structure being analyzed, or which is easier for you to wrap your head
around. You might find one or the other of the methods easier to understand for
the data structures above, and your friend might have a different opinion.
-->

因此，选择使用哪一种方法完全取决于对于待分析的数据结构来说哪种更简单，或者你觉得哪种更容易理解。
对于上述数据结构，你可能觉得其中一种更容易理解，而你的朋友可能有不同的看法。

<!--
## Amortized Analysis and Persistence
-->

## 摊还分析与持久化

<!--
Amortized analysis breaks down as a technique when data structures are used
persistently. For example, suppose we have a batched queue `q` into which we've
inserted $n+1$ elements. One element will be in the outbox, and the other $n$
will be in the inbox. Now we do the following:
-->

当数据结构以【持久化|Persistent】方式使用时，摊还分析作为一项技术就会失效。
例如，假设我们有一个批处理队列 `q`，其中插入了 $n+1$ 个元素。一个元素在发件箱中，其余 $n$ 个在收件箱中。现在我们执行以下操作：

```ocaml
# let q1 = dequeue q
# let q2 = dequeue q
...
# let qn = dequeue q
```

<!--
Each one of those $n$ `dequeue` operations requires an actual cost of $O(n)$ to
reverse the inbox. So the entire series has an actual cost of $O(n^2)$. But
the amortized analysis techniques only apply to the first `dequeue`. After that,
all the accounts are empty (banker's method), or the potential is zero
(physicist's), which means the remaining operations can't use them to pay for
the expensive list reversal. The total cost of the series is therefore $O(n^2 -
n)$, which is $O(n^2)$.
-->

这 $n$ 次 `dequeue` 操作中的每一次都需要 $O(n)$ 的实际代价来反转收件箱，因此整个序列的实际代价为 $O(n^2)$。
但是摊还分析技术仅适用于第一次 `dequeue`。在此之后，所有账户都空了（银行家法），或者势能为零（物理学家法），
这意味着剩余的操作无法使用它们来支付昂贵的列表反转代价。因此该序列的总代价为 $O(n^2 - n)$，即 $O(n^2)$。

<!--
The problem with persistence is that it violates the assumption built-in to
amortized analysis that credits (or energy units) are spent only once. Every
persistent copy of the data structure instead tries to spend them itself, not
being aware of all the other copies.
-->

持久化的问题在于它违背了摊还分析中内置的假设：信用点（或能量单位）只能花费一次。
相反，数据结构的每一个持久化副本都会在不知道其他副本存在的情况下，试图自己花费这些信用点。

<!--
There are more advanced techniques for amortized analysis that can account for
persistence. Those techniques are based on the idea of accumulating *debt* that
is later paid off, rather than accumulating savings that are later spent. The
reason that debt ends up working as an analysis technique can be summed up as:
although our banks would never (financially speaking) allow us to spend money
twice, they would be fine with us paying off our debt multiple times. Consult
Okasaki's *Purely Functional Data Structures* to learn more.
-->

存在更高级的摊还分析技术可以处理持久化问题。
这些技术基于积累日后偿还的【债务|Debt】这一思想，而非积累日后花费的储蓄。
债务之所以最终能作为一种分析技术奏效，可以总结为：虽然我们的银行（从财务上讲）绝不允许我们把同一笔钱花两次，
但它们却非常乐意让我们把同一笔债务还多次。欲了解更多信息，请参阅 Okasaki 的 *Purely Functional Data Structures*。
