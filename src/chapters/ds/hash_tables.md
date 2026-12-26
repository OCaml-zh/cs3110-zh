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
# Hash Tables
-->

# 哈希表

<!--
The *hash table* is a widely used data structure whose performance relies upon
mutability. The implementation of a hash table is quite involved compared to
other data structures we've implemented so far. We'll build it up slowly, so
that the need for and use of each piece can be appreciated.
-->

【哈希表|Hash Table】是一种广泛使用的【数据结构|Data Structure】，其性能依赖于可变性。
与我们目前为止实现过的其他数据结构相比，哈希表的实现相当复杂。
我们将循序渐进地构建它，以便体会每个部分的必要性与用途。

<!--
## Maps
-->

## 映射

{{ video_embed | replace("%%VID%%", "hr8SmQK8ld8")}}

{{ video_embed | replace("%%VID%%", "I5E_BPkE_fE")}}

<!--
Hash tables implement the *map* data abstraction. A map binds *keys* to
*values*. This abstraction is so useful that it goes by many other names, among
them *associative array*, *dictionary*, and *symbol table*. We'll write maps
abstractly (i.e, mathematically; not actually OCaml syntax) as { $k_1 : v_1,
k_2: v_2, \ldots, k_n : v_n$ }. Each $k : v$ is a *binding* of key $k$ to value
$v$. Here are a couple of examples:

* A map binding a course number to something about it: {3110 : "Fun", 2110 :
  "OO"}.

* A map binding a university name to the year it was chartered: {"Harvard" :
  1636, "Princeton" : 1746, "Penn": 1740, "Cornell" : 1865}.
-->

哈希表实现了【映射|Map】这一数据抽象。映射将【键|Key】绑定到【值|Value】。
这一抽象如此有用，以至于它还有许多其他名字，包括【关联数组|Associative Array】、【字典|Dictionary】和【符号表|Symbol Table】。
我们抽象地（即以数学方式，而非实际的 OCaml 语法）将映射写作 { $k_1 : v_1, k_2: v_2, \ldots, k_n : v_n$ }。
每个 $k : v$ 都是键 $k$ 到值 $v$ 的一个【绑定|Binding】。下面是几个例子：

* 将课程编号映射到其描述的映射：{3110 : "Fun", 2110 : "OO"}。

* 将大学名称映射到其建校年份的映射：{"Harvard" : 1636, "Princeton" : 1746, "Penn": 1740, "Cornell" : 1865}。

<!--
The order in which the bindings are abstractly written does not matter, so the
first example might also be written {2110 : "OO", 3110 : "Fun"}. That's why we
use set braces&mdash;they suggest that the bindings are a set, with no ordering
implied.
-->

抽象表示中各个绑定的书写顺序无关紧要，因此第一个例子也可以写作 {2110 : "OO", 3110 : "Fun"}。
这就是为什么我们使用集合花括号——它们表明这些绑定构成一个集合，不隐含任何顺序。

```{note}
<!--
As that notation suggests, maps and sets are very similar. Data structures that
can implement a set can also implement a map, and vice-versa:

* Given a map data structure, we can treat the keys as elements of a set, and
  simply ignore the values which the keys are bound to. This admittedly wastes a
  little space, because we never need the values.

* Given a set data structure, we can store key&ndash;value pairs as the
  elements. Searching for elements (hence insertion and removal) might become
  more expensive, because the set abstraction is unlikely to support searching
  for keys by themselves.
-->

正如这种记法所暗示的，映射和集合非常相似。能够实现集合的数据结构也可以实现映射，反之亦然：

* 给定一个映射数据结构，我们可以将键视为集合的元素，并简单地忽略键所绑定的值。不可否认，这会浪费一点空间，因为我们从不需要这些值。

* 给定一个集合数据结构，我们可以将键值对作为元素存储。搜索元素（以及由此带来的插入和删除）可能会变得更加昂贵，因为集合抽象不太可能支持单独按键搜索。
```

<!--
Here is an interface for maps:
-->

下面是映射的【接口|Interface】：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Map = sig

  (** [('k, 'v) t] is the type of maps that bind keys of type
      ['k] to values of type ['v]. *)
  type ('k, 'v) t

  (** [insert k v m] is the same map as [m], but with an additional
      binding from [k] to [v].  If [k] was already bound in [m],
      that binding is replaced by the binding to [v] in the new map. *)
  val insert : 'k -> 'v -> ('k, 'v) t -> ('k, 'v) t

  (** [find k m] is [Some v] if [k] is bound to [v] in [m],
      and [None] if not. *)
  val find : 'k -> ('k, 'v) t -> 'v option

  (** [remove k m] is the same map as [m], but without any binding of [k].
      If [k] was not bound in [m], then the map is unchanged. *)
  val remove : 'k -> ('k, 'v) t -> ('k, 'v) t

  (** [empty] is the empty map. *)
  val empty : ('k, 'v) t

  (** [of_list lst] is a map containing the same bindings as
      association list [lst].
      Requires: [lst] does not contain any duplicate keys. *)
  val of_list : ('k * 'v) list -> ('k, 'v) t

  (** [bindings m] is an association list containing the same
      bindings as [m]. There are no duplicates in the list. *)
  val bindings : ('k, 'v) t -> ('k * 'v) list
end
```

<!--
Next, we're going to examine three implementations of maps based on

- association lists,

- arrays, and

- a combination of the above known as a *hash table with chaining*.
-->

接下来，我们将研究映射的三种实现，分别基于：

- 【关联列表|Association List】，

- 数组，以及

- 两者的结合，即【拉链法哈希表|Hash Table with Chaining】。

<!--
Each implementation will need a slightly different interface, because of
constraints resulting from the underlying representation type. In each case
we'll pay close attention to the AF, RI, and efficiency of the operations.
-->

由于底层【表示类型|Representation Type】带来的约束，每种实现都需要略有不同的接口。
在每种情况下，我们都将密切关注抽象函数（AF）、表示不变式（RI）以及各操作的效率。

<!--
## Maps as Association Lists
-->

## 用关联列表表示映射

{{ video_embed | replace("%%VID%%", "6JUcwUgAHl8")}}

<!--
The simplest implementation of a map in OCaml is as an association list. We've
seen that representation twice so far [[1]][assoc-list] [[2]][map-module]. Here
is an implementation of `Map` using it:
-->

在 OCaml 中，映射最简单的实现是关联列表。目前为止我们已经见过两次这种表示 [[1]][assoc-list] [[2]][map-module]。
下面是使用关联列表实现的 `Map`：

[assoc-list]: ../data/assoc_list
[map-module]: ../modules/functional_data_structures

```{code-cell} ocaml
:tags: ["hide-output"]
module ListMap : Map = struct
  (** AF: [[(k1, v1); (k2, v2); ...; (kn, vn)]] is the map {k1 : v1, k2 : v2,
      ..., kn : vn}. If a key appears more than once in the list, then in the
      map it is bound to the left-most occurrence in the list. For example,
      [[(k, v1); (k, v2)]] represents {k : v1}. The empty list represents
      the empty map.
      RI: none. *)
  type ('k, 'v) t = ('k * 'v) list

  (** Efficiency: O(1). *)
  let insert k v m = (k, v) :: m

  (** Efficiency: O(n). *)
  let find = List.assoc_opt

  (** Efficiency: O(n). *)
  let remove k lst = List.filter (fun (k', _) -> k <> k') lst

  (** Efficiency: O(1). *)
  let empty = []

  (** Efficiency: O(1). *)
  let of_list lst = lst

  (** [keys m] is a list of the keys in [m], without
      any duplicates.
      Efficiency: O(n log n). *)
  let keys m = m |> List.map fst |> List.sort_uniq Stdlib.compare

  (** [binding m k] is [(k, v)], where [v] is the value that [k]
      binds in [m].
      Requires: [k] is a key in [m].
      Efficiency: O(n). *)
  let binding m k = (k, List.assoc k m)

  (** Efficiency: O(n log n) + O(n) * O(n), which is O(n^2). *)
  let bindings m = List.map (binding m) (keys m)
end
```

{{ video_embed | replace("%%VID%%", "yZkQhcIM0OA")}}

{{ video_embed | replace("%%VID%%", "5aZNbVTXmtE")}}

{{ video_embed | replace("%%VID%%", "bKFfD3oHKTE")}}

{{ video_embed | replace("%%VID%%", "ek2Obhfx064")}}

<!--
## Maps as Arrays
-->

## 用数组表示映射

{{ video_embed | replace("%%VID%%", "cUEN8sFVkS4")}}

<!--
*Mutable maps* are maps whose bindings may be mutated. The interface for a
mutable map therefore differs from an immutable map. Insertion and removal
operations for a mutable map therefore return `unit`, because they do not
produce a new map but instead mutate an existing map.
-->

【可变映射|Mutable Map】是其绑定可以被修改的映射。
因此，可变映射的接口与不可变映射有所不同：可变映射的插入和删除操作返回 `unit`，
因为它们不生成新映射，而是修改现有映射。

<!--
An array can be used to represent a mutable map whose keys are integers. A
binding from a key to a value is stored by using the key as an index into the
array, and storing the binding at that index. For example, we could use an array
to map office numbers to their occupants:
-->

数组可用于表示键为整数的可变映射。将键作为数组索引，并在该索引处存储绑定，即可保存从键到值的绑定。
例如，我们可以用数组将办公室编号映射到居住者：

|Office|Occupant|
|-|-|
|459|Fan|
|460|Gries|
|461|Clarkson|
|462|Muhlberger|
|463|*不存在*|

<!--
This kind of map is called a *direct address table*. Since arrays have a fixed
size, the implementer now needs to know the client's desire for the *capacity*
of the table (i.e., the number of bindings that can be stored in it) whenever an
empty table is created. That leads to the following interface:
-->

这种映射称为【直接寻址表|Direct Address Table】。
由于数组具有固定大小，每当创建空表时，【实现者|Implementer】现在需要知道【客户端|Client】对表的【容量|Capacity】（即表中可存储的绑定数量）的要求。
这就引出了以下接口：

```{code-cell} ocaml
:tags: ["hide-output"]
module type DirectAddressMap = sig
  (** [t] is the type of maps that bind keys of type int to values of
      type ['v]. *)
  type 'v t

  (** [insert k v m] mutates map [m] to bind [k] to [v]. If [k] was
      already bound in [m], that binding is replaced by the binding to
      [v] in the new map. Requires: [k] is in bounds for [m]. *)
  val insert : int -> 'v -> 'v t -> unit

  (** [find k m] is [Some v] if [k] is bound to [v] in [m], and [None]
      if not. Requires: [k] is in bounds for [m]. *)
  val find : int -> 'v t -> 'v option

  (** [remove k m] mutates [m] to remove any binding of [k]. If [k] was
      not bound in [m], then the map is unchanged. Requires: [k] is in
      bounds for [m]. *)
  val remove : int -> 'v t -> unit

  (** [create c] creates a map with capacity [c]. Keys [0] through [c-1]
      are _in bounds_ for the map. *)
  val create : int -> 'v t

  (** [of_list c lst] is a map containing the same bindings as
      association list [lst] and with capacity [c]. Requires: [lst] does
      not contain any duplicate keys, and every key in [lst] is in
      bounds for capacity [c]. *)
  val of_list : int -> (int * 'v) list -> 'v t

  (** [bindings m] is an association list containing the same bindings
      as [m]. There are no duplicate keys in the list. *)
  val bindings : 'v t -> (int * 'v) list
end
```

{{ video_embed | replace("%%VID%%", "eDd9i-imDYo")}}

<!--
Here is an implementation of that interface:
-->

下面是该接口的一个实现：

```{code-cell} ocaml
:tags: ["hide-output"]
module ArrayMap : DirectAddressMap = struct
  (** AF: [[|Some v0; Some v1; ... |]] represents {0 : v0, 1 : v1, ...}.
      If element [i] of the array is instead [None], then [i] is not
      bound in the map.
      RI: None. *)
  type 'v t = 'v option array

  (** Efficiency: O(1). *)
  let insert k v a = a.(k) <- Some v

  (** Efficiency: O(1). *)
  let find k a = a.(k)

  (** Efficiency: O(1). *)
  let remove k a = a.(k) <- None

  (** Efficiency: O(c). *)
  let create c = Array.make c None

  (** Efficiency: O(c). *)
  let of_list c lst =
    (* O(c) *)
    let a = create c in
    (* O(c) * O(1) = O(c) *)
    List.iter (fun (k, v) -> insert k v a) lst;
    a

  (** Efficiency: O(c). *)
  let bindings a =
    let bs = ref [] in
    (* O(1) *)
    let add_binding k v =
      match v with None -> () | Some v -> bs := (k, v) :: !bs
    in
    (* O(c) *)
    Array.iteri add_binding a;
    !bs
end
```

<!--
Its efficiency is great! The `insert`, `find`, and `remove` operations are
constant time. But that comes at the expense of forcing keys to be integers.
Moreover, they need to be small integers (or at least integers from a small
range), otherwise the arrays we use will need to be huge.
-->

它的效率非常高！`insert`、`find` 和 `remove` 操作都是常数时间的。
但代价是强制要求键必须是整数；而且它们必须是小整数（或者至少来自一个小范围），否则我们使用的数组将会非常庞大。

{{ video_embed | replace("%%VID%%", "mrpti_Guevs")}}

<!--
## Maps as Hash Tables
-->

## 用哈希表表示映射

{{ video_embed | replace("%%VID%%", "NyZ07rpq7tk")}}

<!--
Arrays offer constant time performance, but come with severe restrictions on
keys. Association lists don't place those restrictions on keys, but they also
don't offer constant time performance. Is there a way to get the best of both
worlds? Yes (more or less)! *Hash tables* are the solution.
-->

数组提供了常数时间性能，但对键有严格的限制。
关联列表对键没有这些限制，但也没有常数时间性能。
有没有办法兼得两者的优点？有（或多或少）！【哈希表|Hash Table】就是解决方案。

<!--
The key idea is that we assume the existence of a *hash function* `hash : 'a ->
int` that can convert any key to a non-negative integer. Then we can use that
function to index into an array, as we did with direct address tables. Of
course, we want the hash function itself to run in constant time, otherwise the
operations that use it would not be efficient.
-->

核心思想是假设存在一个【哈希函数|Hash Function】`hash : 'a -> int`，它可以将任意键转换为非负整数。
然后我们就可以像直接寻址表那样，用该函数的结果作为数组索引。
当然，我们希望哈希函数本身在常数时间内运行，否则使用它的操作就不会高效。

{{ video_embed | replace("%%VID%%", "8IJpySZ5iLM")}}

<!--
That leads to the following interface, in which the client of the hash table has
to pass in a hash function when a table is created:
-->

这就引出了以下接口，其中哈希表的客户端必须在创建表时传入一个哈希函数：

```{code-cell} ocaml
module type TableMap = sig
  (** [('k, 'v) t] is the type of mutable table-based maps that bind
      keys of type ['k] to values of type ['v]. *)
  type ('k, 'v) t

  (** [insert k v m] mutates map [m] to bind [k] to [v]. If [k] was
      already bound in [m], that binding is replaced by the binding to
      [v]. *)
  val insert : 'k -> 'v -> ('k, 'v) t -> unit

  (** [find k m] is [Some v] if [m] binds [k] to [v], and [None] if [m]
      does not bind [k]. *)
  val find : 'k -> ('k, 'v) t -> 'v option

  (** [remove k m] mutates [m] to remove any binding of [k]. If [k] was
      not bound in [m], the map is unchanged. *)
  val remove : 'k -> ('k, 'v) t -> unit

  (** [create hash c] creates a new table map with capacity [c] that
      will use [hash] as the function to convert keys to integers.
      Requires: The output of [hash] is always non-negative, and [hash]
      runs in constant time. *)
  val create : ('k -> int) -> int -> ('k, 'v) t

  (** [bindings m] is an association list containing the same bindings
      as [m]. *)
  val bindings : ('k, 'v) t -> ('k * 'v) list

  (** [of_list hash lst] creates a map with the same bindings as [lst],
      using [hash] as the hash function. Requires: [lst] does not
      contain any duplicate keys. *)
  val of_list : ('k -> int) -> ('k * 'v) list -> ('k, 'v) t
end
```

<!--
One immediate problem with this idea is what to do if the output of the hash is
not within the bounds of the array. It's easy to solve this: if `a` is the
length of the array then computing `(hash k) mod a` will return an index that is
within bounds.
-->

这个想法面临的一个直接问题是：如果哈希输出不在数组边界内怎么办？
这很容易解决：如果 `a` 是数组的长度，那么计算 `(hash k) mod a` 就会返回一个在边界内的索引。

<!--
Another problem is what to do if the hash function is not *injective*, meaning
that it is not one-to-one. Then multiple keys could *collide* and need to be
stored at the same index in the array. That's okay! We deliberately allow that.
But it does mean we need a strategy for what to do when keys collide.
-->

另一个问题是：如果哈希函数不是【单射|Injective】的（即不是一对一的）怎么办？
那样多个键就可能发生【冲突|Collision】，需要存储在数组的同一索引处。没关系！我们有意允许这种情况。
但这确实意味着我们需要一种策略来处理键冲突的情况。

<!--
There are two well-known strategies for dealing with collisions. One is to store
multiple bindings at each array index. The array elements are called *buckets*.
Typically, the bucket is implemented as a linked list. This strategy is known by
many names, including *chaining*, *closed addressing*, and *open hashing*. We'll
use **chaining** as the name. To check whether an element is in the hash table,
the key is first hashed to find the correct bucket to look in. Then, the linked
list is scanned to see if the desired element is present. If the linked list is
short, this scan is very quick. An element is added or removed by hashing it to
find the correct bucket. Then, the bucket is checked to see if the element is
there, and finally the element is added or removed appropriately from the bucket
in the usual way for linked lists.
-->

处理冲突有两种众所周知的策略。一种是在每个数组索引处存储多个绑定。这些数组元素称为【桶|Bucket】。
通常，桶实现为链表。这种策略有很多名称，包括【拉链法|Chaining】、【闭寻址法|Closed Addressing】和【开散列法|Open Hashing】。
我们将使用**拉链法**这一名称。要检查某个元素是否在哈希表中，首先对键进行哈希以找到要查找的正确桶，
然后扫描链表以查看目标元素是否存在。如果链表很短，这次扫描会非常快。
添加或删除元素时，同样先哈希以找到正确的桶，然后检查元素是否在桶中，最后按链表的常规方式从桶中适当地添加或删除该元素。

<!--
The other strategy is to store bindings at places other than their proper
location according to the hash. When adding a new binding to the hash table
would create a collision, the insert operation instead finds an empty location
in the array to put the binding. This strategy is (confusingly) known as
*probing*, *open addressing*, and *closed hashing*. We'll use **probing** as the
name. A simple way to find an empty location is to search ahead through the
array indices with a fixed stride (often 1), looking for an unused entry; this
*linear probing* strategy tends to produce a lot of clustering of elements in
the table, leading to bad performance. A better strategy is to use a second hash
function to compute the probing interval; this strategy is called *double
hashing*. Regardless of how probing is implemented, however, the time required
to search for or add an element grows rapidly as the hash table fills up.
-->

另一种策略是将绑定存储在与其哈希值所指示位置不同的其他位置。
当向哈希表添加新绑定会产生冲突时，插入操作会在数组中寻找一个空位置来放置该绑定。
这种策略（容易让人混淆地）被称为【探测法|Probing】、【开寻址法|Open Addressing】和【闭散列法|Closed Hashing】。
我们将使用**探测法**这一名称。寻找空位置的一种简单方法是以固定步长（通常为 1）沿数组索引向前搜索未使用的条目；
这种【线性探测|Linear Probing】策略容易在表中导致大量元素聚集，从而造成糟糕的性能。
更好的策略是使用第二个哈希函数来计算探测间隔；这种策略称为【双重哈希|Double Hashing】。
然而，无论如何实现探测法，随着哈希表逐渐填满，搜索或添加元素所需的时间都会迅速增长。

<!--
Chaining has often been preferred over probing in software implementations,
because it's easy to implement the linked lists in software. Hardware
implementations have often used probing, when the size of the table is fixed by
circuitry. But some modern software implementations are re-examining the
performance benefits of probing.
-->

在软件实现中，拉链法通常比探测法更受青睐，因为在软件中很容易实现链表。
硬件实现由于表大小由电路固定，通常使用探测法。但一些现代软件实现也在重新审视探测法的性能优势。

<!--
### Chaining Representation
-->

### 拉链法表示

{{ video_embed | replace("%%VID%%", "LOWAC3WOl6Q")}}

<!--
Here is a representation type for a hash table that uses chaining:
-->

下面是使用拉链法的哈希表的表示类型：

```ocaml
type ('k, 'v) t = {
  hash : 'k -> int;
  mutable size : int;
  mutable buckets : ('k * 'v) list array
}
```

<!--
The `buckets` array has elements that are association lists, which store the
bindings. The `hash` function is used to determine which bucket a key goes into.
The `size` is used to keep track of the number of bindings currently in the
table, since that would be expensive to compute by iterating over `buckets`.
-->

`buckets` 数组的元素是用来存储绑定的关联列表。`hash` 函数用于确定键应该放入哪个桶。
`size` 用于记录表中当前的绑定数量，因为通过遍历 `buckets` 来计算这个数量会非常昂贵。

<!--
Here are the AF and RI:
-->

下面是 AF 和 RI：

```
  (** AF:  If [buckets] is
        [| [(k11,v11); (k12,v12); ...];
           [(k21,v21); (k22,v22); ...];
           ... |]
      that represents the map
        {k11:v11, k12:v12, ...,
         k21:v21, k22:v22, ...,  ...}.
      RI: No key appears more than once in the array (so, no
        duplicate keys in association lists).  All keys are
        in the right buckets: if [k] is in [buckets] at index
        [b] then [hash(k) = b]. The output of [hash] must always
        be non-negative. [hash] must run in constant time. *)
```

<!--
What would the efficiency of `insert`, `find`, and `remove` be for this rep
type? All require

- hashing the key (constant time),
- indexing into the appropriate bucket (constant time), and
- finding out whether the key is already in the association list (linear in the
  number of elements in that list).
-->

对于这种表示类型，`insert`、`find` 和 `remove` 的效率如何？它们都需要：

- 对键进行哈希（常数时间），
- 索引到对应的桶（常数时间），以及
- 查找该键是否已经在关联列表中（与该列表中的元素数量成线性关系）。

<!--
So the efficiency of the hash table depends on the number of elements in each
bucket. That, in turn, is determined by how well the hash function distributes
keys across all the buckets.
-->

因此，哈希表的效率取决于每个桶中的元素数量。而这又取决于哈希函数将键分布到所有桶中的均匀程度。

<!--
A terrible hash function, such as the constant function `fun k -> 42`, would put
all keys into same bucket. Then every operation would be linear in the number
$n$ of bindings in the map&mdash;that is, $O(n)$. We definitely don't want
that.
-->

一个糟糕的哈希函数（例如常数函数 `fun k -> 42`）会把所有键都放进同一个桶里。
那样每次操作的时间都会与映射中的绑定数量 $n$ 成线性关系——即 $O(n)$。我们绝不希望这样。

<!--
Instead, we want hash functions that distribute keys more or less randomly
across the buckets. Then the expected length of every bucket will be about the
same. If we could arrange that, on average, the bucket length were a constant
$L$, then `insert`, `find`, and `remove` would all in expectation run in time
$O(L)$.
-->

相反，我们希望哈希函数能将键大致随机地分布在各个桶中。这样每个桶的期望长度就会大致相同。
如果我们能设法使桶的平均长度为常数 $L$，那么 `insert`、`find` 和 `remove` 在期望上都将以 $O(L)$ 时间运行。

<!--
### Resizing
-->

### 调整大小

{{ video_embed | replace("%%VID%%", "mn2pDfusFyY")}}

<!--
How could we arrange buckets to have expected constant length? To answer
that, let's think about the number of bindings and buckets in the table. Define
the *load factor* of the table to be
-->

我们如何让桶具有期望常数长度呢？为了回答这个问题，让我们考虑表中的绑定数和桶数。
将表的【负载因子|Load Factor】定义为：

$$
\frac{\mbox{number of bindings}}{\mbox{number of buckets}}
$$

<!--
So a table with 20 bindings and 10 buckets has a load factor of 2, and a table
with 10 bindings and 20 buckets has a load factor of 0.5. The load factor is
therefore the average number of bindings in a bucket. So if we could keep the
load factor constant, we could keep $L$ constant, thereby keeping the
performance to (expected) constant time.
-->

因此，一个包含 20 个绑定和 10 个桶的表，其负载因子为 2；一个包含 10 个绑定和 20 个桶的表，其负载因子为 0.5。
负载因子就是一个桶中绑定的平均数量。
所以如果我们能保持负载因子为常数，就能保持 $L$ 为常数，从而将性能维持在（期望）常数时间。

<!--
Toward that end, note that the number of bindings is not under the control of
the hash table implementer&mdash;but the number of buckets is. So by changing
the number of buckets, the implementer can change the load factor. A common
strategy is to keep the load factor from approximately 1/2 to 2. Then each
bucket contains only a couple bindings, and expected constant-time performance
is guaranteed.
-->

为此请注意，绑定数量并不受哈希表实现者的控制——但桶的数量是可控的。
因此，通过改变桶的数量，实现者可以改变负载因子。
一种常见策略是将负载因子保持在大约 1/2 到 2 之间。这样每个桶只包含几个绑定，期望常数时间性能便得到了保证。

<!--
There's no way for the implementer to know in advance, though, exactly how many
buckets will be needed. So instead, the implementer will have to *resize* the
bucket array whenever the load factor gets too high. Typically, the newly
allocated bucket will be of a size to restore the load factor to about 1.
-->

然而，实现者无法事先确切知道需要多少个桶。
因此，实现者必须在负载因子变得过高时【调整大小|Resizing】桶数组。
通常，新分配的桶数组大小会将负载因子恢复到大约 1。

<!--
Putting those two ideas together, if the load factor reaches 2, then there are
twice as many bindings as buckets in the table. So by doubling the size of the
array, we can restore the load factor to 1. Similarly, if the load factor
reaches 1/2, then there are twice as many buckets as bindings, and halving the
size of the array will restore the load factor to 1.
-->

将这两个想法结合起来：如果负载因子达到 2，说明表中的绑定数是桶数的两倍。
通过将数组大小翻倍，我们可以将负载因子恢复到 1。
同样地，如果负载因子达到 1/2，说明桶数是绑定数的两倍，将数组大小减半也能将负载因子恢复到 1。

{{ video_embed | replace("%%VID%%", "BzusuFH1tNw")}}

<!--
Resizing the bucket array to become larger is an essential technique for hash
tables. Resizing it to become smaller, though, is not essential. As long as the
load factor is bounded by a constant from above, we can achieve expected
constant bucket length. So not all implementations will reduce the size of the
array. Although doing so would recover some space, it might not be worth the
effort. That's especially true if the size of the hash table cycles over time:
although sometimes it becomes smaller, eventually it becomes bigger again.
-->

将桶数组调整得更大是哈希表的一项核心技术。不过，将其调整得更小却并非必需。
只要负载因子有一个常数上界，我们就能实现期望常数桶长。
因此并非所有实现都会缩小数组。虽然这样做能回收一些空间，但可能得不偿失。
如果哈希表的大小随时间周期性波动，这一点尤为明显：虽然它有时会变小，但最终又会变大。

<!--
Unfortunately, resizing would seem to ruin our expected constant-time
performance though. Insertion of a binding might cause the load factor to go
over 2, thus causing a resize. When the resize occurs, all the existing bindings
must be rehashed and added to the new bucket array. Thus, insertion has become a
worst-case linear time operation! The same is true for removal, if we resize the
array to become smaller when the load factor is too low.
-->

不幸的是，调整大小似乎会破坏我们的期望常数时间性能。
插入一个绑定可能会导致负载因子超过 2，从而触发调整大小。
当调整大小发生时，所有现有绑定都必须重新哈希并添加到新的桶数组中。
这样，插入就变成了一个最坏情况线性时间的操作！
如果我们在负载因子过低时将数组缩小，删除操作也是如此。

<!--
### Implementation
-->

### 实现

<!--
The implementation of a hash table, below, puts together all the pieces we
discussed above.
-->

下面哈希表的实现将我们上面讨论的所有部分组合在了一起。

```{code-cell} ocaml
:tags: ["hide-output"]
module HashMap : TableMap = struct

  (** AF and RI: above. *)
  type ('k, 'v) t = {
    hash : 'k -> int;
    mutable size : int;
    mutable buckets : ('k * 'v) list array
  }

  (** [capacity tab] is the number of buckets in [tab].
      Efficiency: O(1). *)
  let capacity {buckets} =
    Array.length buckets

  (** [load_factor tab] is the load factor of [tab], i.e., the number of
      bindings divided by the number of buckets. *)
  let load_factor tab =
    float_of_int tab.size /. float_of_int (capacity tab)

  (** Efficiency: O(n). *)
  let create hash n =
    {hash; size = 0; buckets = Array.make n []}

  (** [index k tab] is the index at which key [k] should be stored in the
      buckets of [tab].
      Efficiency: O(1). *)
  let index k tab =
    (tab.hash k) mod (capacity tab)

  (** [insert_no_resize k v tab] inserts a binding from [k] to [v] in [tab]
      and does not resize the table, regardless of what happens to the
      load factor.
      Efficiency: expected O(L). *)
  let insert_no_resize k v tab =
    let b = index k tab in (* O(1) *)
    let old_bucket = tab.buckets.(b) in
    tab.buckets.(b) <- (k,v) :: List.remove_assoc k old_bucket; (* O(L) *)
    if not (List.mem_assoc k old_bucket) then
      tab.size <- tab.size + 1;
    ()

  (** [rehash tab new_capacity] replaces the buckets array of [tab] with a new
      array of size [new_capacity], and re-inserts all the bindings of [tab]
      into the new array.  The keys are re-hashed, so the bindings will
      likely land in different buckets.
      Efficiency: O(n), where n is the number of bindings. *)
  let rehash tab new_capacity =
    (* insert [(k, v)] into [tab] *)
    let rehash_binding (k, v) =
      insert_no_resize k v tab
    in
    (* insert all bindings of bucket into [tab] *)
    let rehash_bucket bucket =
      List.iter rehash_binding bucket
    in
    let old_buckets = tab.buckets in
    tab.buckets <- Array.make new_capacity []; (* O(n) *)
    tab.size <- 0;
    (* [rehash_binding] is called by [rehash_bucket] once for every binding *)
    Array.iter rehash_bucket old_buckets (* expected O(n) *)

  (* [resize_if_needed tab] resizes and rehashes [tab] if the load factor
     is too big or too small.  Load factors are allowed to range from
     1/2 to 2. *)
  let resize_if_needed tab =
    let lf = load_factor tab in
    if lf > 2.0 then
      rehash tab (capacity tab * 2)
    else if lf < 0.5 then
      rehash tab (capacity tab / 2)
    else ()

  (** Efficiency: O(n). *)
  let insert k v tab =
    insert_no_resize k v tab; (* O(L) *)
    resize_if_needed tab (* O(n) *)

  (** Efficiency: expected O(L). *)
  let find k tab =
    List.assoc_opt k tab.buckets.(index k tab)

  (** [remove_no_resize k tab] removes [k] from [tab] and does not trigger
      a resize, regardless of what happens to the load factor.
      Efficiency: expected O(L). *)
  let remove_no_resize k tab =
    let b = index k tab in
    let old_bucket = tab.buckets.(b) in
    tab.buckets.(b) <- List.remove_assoc k tab.buckets.(b);
    if List.mem_assoc k old_bucket then
      tab.size <- tab.size - 1;
    ()

  (** Efficiency: O(n). *)
  let remove k tab =
    remove_no_resize k tab; (* O(L) *)
    resize_if_needed tab (* O(n) *)

  (** Efficiency: O(n). *)
  let bindings tab =
    Array.fold_left
      (fun acc bucket ->
         List.fold_left
           (* 1 cons for every binding, which is O(n) *)
           (fun acc (k,v) -> (k,v) :: acc)
           acc bucket)
      [] tab.buckets

  (** Efficiency: O(n^2). *)
  let of_list hash lst =
    let m = create hash (List.length lst) in  (* O(n) *)
    List.iter (fun (k, v) -> insert k v m) lst; (* n * O(n) is O(n^2) *)
    m
end
```

{{ video_embed | replace("%%VID%%", "FN-YyNaSkz8")}}

{{ video_embed | replace("%%VID%%", "Du4SxDJzS6g")}}

{{ video_embed | replace("%%VID%%", "GKtcy5AfPgc")}}

{{ video_embed | replace("%%VID%%", "YQUHqv-RXI8")}}

<!--
An optimization of `rehash` is possible. When it calls `insert_no_resize` to
re-insert a binding, extra work is being done: there's no need for that
insertion to call `remove_assoc` or `mem_assoc`, because we are guaranteed the
binding does not contain a duplicate key. We could omit that work. If the hash
function is good, it's only a constant amount of work that we save. But if the
hash function is bad and doesn't distribute keys uniformly, that could be an
important optimization.
-->

对 `rehash` 可以进行一项优化。当它调用 `insert_no_resize` 重新插入一个绑定时，做了一些多余的工作：
这次插入根本不需要调用 `remove_assoc` 或 `mem_assoc`，因为我们保证这些绑定不包含重复键。
我们可以省去这部分工作。如果哈希函数很好，这只节省了常数级的工作量；
但如果哈希函数很糟糕、无法均匀分布键，这可能会成为一项重要的优化。

<!--
## Hash Functions
-->

## 哈希函数

{{ video_embed | replace("%%VID%%", "tGktnJWmCy0")}}

<!--
Hash tables are one of the most useful data structures ever invented.
Unfortunately, they are also one of the most misused. Code built using hash
tables often falls far short of achievable performance. There are two reasons
for this:

- Clients choose poor hash functions that do not distribute keys randomly over
  buckets.

- Hash table abstractions do not adequately specify what is required of the hash
  function, or make it difficult to provide a good hash function.
-->

哈希表是有史以来最有用的数据结构之一。遗憾的是，它也是最常被误用的数据结构之一。
基于哈希表构建的代码往往远达不到应有的性能。这有两个原因：

- 客户端选择了糟糕的哈希函数，无法将键随机地分布到各个桶中。

- 哈希表抽象没有充分说明对哈希函数的要求，或者让提供好的哈希函数变得困难。

<!--
Clearly, a bad hash function can destroy our attempts at a constant running
time. A lot of obvious hash function choices are bad. For example, if we're
mapping names to phone numbers, then hashing each name to its length would be a
very poor function, as would a hash function that used only the first name, or
only the last name. We want our hash function to use all of the information in
the key. This is a bit of an art. While hash tables are extremely effective when
used well, all too often poor hash functions are used that sabotage performance.
-->

显然，糟糕的哈希函数会彻底破坏我们实现常数运行时间的努力。许多看似显而易见的哈希函数选择其实都很糟糕。
例如，如果我们要将姓名映射到电话号码，那么把每个姓名哈希成它的长度就是一个非常差的函数，只使用名字或只使用姓氏的哈希函数也是如此。
我们希望哈希函数使用键中的全部信息。这需要一定的技巧。虽然哈希表用好了极其高效，但人们常常使用糟糕的哈希函数而毁掉了性能。

<!--
Hash tables work well when the hash function looks random. If it is to look
random, this means that any change to a key, even a small one, should change the
bucket index in an apparently random way. If we imagine writing the bucket index
as a binary number, a small change to the key should randomly flip the bits in
the bucket index. This is called information *diffusion*. For example, a one-bit
change to the key should cause every bit in the index to flip with 1/2
probability.
-->

当哈希函数看起来随机时，哈希表就能很好地工作。
所谓看起来随机，意味着对键的任何微小改动都应以看似随机的方式改变桶索引。
如果我们把桶索引想象成一个二进制数，键的微小改动应当随机地翻转桶索引中的比特位。
这称为信息【扩散|Diffusion】。例如，键中一个比特的改变应使索引中的每个比特都以 1/2 的概率翻转。

<!--
**Client vs. implementer.** As we've described it, the hash function is a single
function that maps from the key type to a bucket index. In practice, the hash
function is the composition of *two* functions, one provided by the client and
one by the implementer. This is because the implementer doesn't understand the
element type, the client doesn't know how many buckets there are, and the
implementer probably doesn't trust the client to achieve diffusion.
-->

**客户端与实现者** 按照我们之前的描述，哈希函数是一个从键类型映射到桶索引的单一函数。
在实践中，哈希函数是由**两个**函数组合而成的：一个由客户端提供，另一个由实现者提供。
这是因为实现者不了解元素类型，客户端不知道有多少个桶，而且实现者大概也不信任客户端能做好扩散。

<!--
The client function `hash_c` first converts the key into an integer hash code,
and the implementation function `hash_i` converts the hash code into a bucket
index. The actual hash function is the composition of these two functions. As a
hash table designer, you need to figure out which of the client hash function
and the implementation hash function is going to provide diffusion. If clients
are sufficiently savvy, it makes sense to push the diffusion onto them, leaving
the hash table implementation as simple and fast as possible. The easy way to
accomplish this is to break the computation of the bucket index into three
steps.
-->

客户端函数 `hash_c` 首先将键转换为一个整数哈希码，实现函数 `hash_i` 再将哈希码转换为桶索引。
实际的哈希函数是这两个函数的组合。作为哈希表设计者，你需要决定由客户端哈希函数还是实现哈希函数来提供扩散。
如果客户端足够专业，把扩散交给他们是合理的，这样可以让哈希表实现尽可能简单快速。
实现这一点的一种简便方法是将桶索引的计算分为三个步骤：

<!--
1.  Serialization: Transform the key into a stream of bytes that contains all of
    the information in the original key. Two equal keys must result in the same
    byte stream. Two byte streams should be equal only if the keys are actually
    equal. How to do this depends on the form of the key. If the key is a
    string, then the stream of bytes would simply be the characters of the
    string.

2.  Diffusion: Map the stream of bytes into a large integer *x* in a way that
    causes every change in the stream to affect the bits of *x* apparently
    randomly. There is a tradeoff in performance versus randomness (and
    security) here.

3.  Compression: Reduce that large integer to be within the range of the
    buckets. For example, compute the hash bucket index as *x* mod *m*. This
    is particularly cheap if *m* is a power of two.
-->

1.  【序列化|Serialization】：将键转换为包含原始键全部信息的字节流。
    两个相等的键必须生成相同的字节流；两个字节流应当仅在对应的键实际相等时才相等。
    如何实现取决于键的形式。如果键是字符串，那么字节流就只是该字符串的字符序列。

2.  【扩散|Diffusion】：将字节流映射为一个大整数 `x`，使得流中的任何变化都看似随机地影响 `x` 的比特位。
    这里存在性能与随机性（及安全性）之间的权衡。

3.  【压缩|Compression】：将该大整数缩小到桶的范围之内。
    例如，计算哈希桶索引为 `x` mod `m`。如果 `m` 是 2 的幂，这一步会特别廉价。

<!--
Unfortunately, hash table implementations are rarely forthcoming about what they
assume of client hash functions. So it can be hard to know, as a client, how to
get good performance from a table. The more information the implementation can
provide to a client about how well distributed keys are in buckets, the better.
-->

不幸的是，哈希表实现很少坦诚地说明它们对客户端哈希函数的假设。
因此作为客户端，很难知道如何才能从哈希表中获得良好的性能。
实现能够向客户端提供越多关于键在桶中分布情况的信息，效果就越好。

<!--
## Standard Library `Hashtbl`
-->

## 标准库 `Hashtbl`

<!--
Although it's great to know how to implement a hash table, and to see how
mutability is used in doing so, it's also great *not* to have to implement a
data structure yourself in your own projects. Fortunately the OCaml standard
library does provide a module `Hashtbl` [sic] that implements hash tables. You
can think of this module as the imperative equivalent of the functional `Map`
module.
-->

虽然知道如何实现哈希表以及了解其中如何使用可变性非常棒，但在自己的项目中**不必**亲手实现数据结构同样很棒。
幸运的是，OCaml 【标准库|Standard Library】确实提供了一个实现哈希表的 `Hashtbl`（原文如此）模块。
你可以将这个模块视为函数式 `Map` 模块的命令式等价物。

<!--
**Hash function.** The function `Hashtbl.hash : 'a -> int` takes responsibility
for serialization and diffusion. It is capable of hashing any type of value.
That includes not just integers but strings, lists, trees, and so forth. So how
does it run in constant time, if the length of a tree or size of a tree can be
arbitrarily large? It looks only at a predetermined number of *meaningful nodes*
of the structure it is hashing. By default, that number is 10. A meaningful node
is an integer, floating-point number, string, character, booleans or constant
constructor.  You can see that as we hash these lists:
-->

**哈希函数** 函数 `Hashtbl.hash : 'a -> int` 负责序列化和扩散。
它能够对任何类型的值进行哈希，不仅包括整数，还包括字符串、列表、树等等。
那么，既然列表的长度或树的大小可以任意大，它是如何在常数时间内运行的呢？
它只查看待哈希结构中预定数量的【有效节点|Meaningful Node】。默认情况下，该数量为 10。
有效节点指整数、浮点数、字符串、字符、布尔值或常量构造子。在对下面这些列表进行哈希时，你可以看到这一点：

```{code-cell} ocaml
Hashtbl.hash [1; 2; 3; 4; 5; 6; 7; 8; 9];;
Hashtbl.hash [1; 2; 3; 4; 5; 6; 7; 8; 9; 10];;
Hashtbl.hash [1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11];;
Hashtbl.hash [1; 2; 3; 4; 5; 6; 7; 8; 9; 10; 11; 12];;
```

<!--
The hash values stop changing after the list goes beyond 10 elements. That has
implications for how we use this built-in hash function: it will not necessarily
provide good diffusion for large data structures, which means performance could
degrade as collisions become common. To support clients who want to hash such
structures, `Hashtbl` provides another function `hash_param` which can be
configured to examine more nodes.
-->

当列表超过 10 个元素后，哈希值就不再变化了。这对我们使用这一内置哈希函数有重要影响：
它未必能为大型数据结构提供良好的扩散，这意味着随着冲突变得频繁，性能可能会下降。
为了支持想要对此类结构进行哈希的客户端，`Hashtbl` 提供了另一个函数 `hash_param`，可以配置为检查更多节点。

<!--
**Hash table.** Here's an abstract of the hash table interface:
-->

**哈希表** 下面是哈希表接口的摘要：

```ocaml
module type Hashtbl = sig
  type ('a, 'b) t
  val create : int -> ('a, 'b) t
  val add : ('a, 'b) t -> 'a -> 'b -> unit
  val find : ('a, 'b) t -> 'a -> 'b
  val remove : ('a, 'b) t -> 'a -> unit
  ...
end
```

<!--
The representation type `('a, 'b) Hashtbl.t` maps keys of type `'a` to values of
type `'b`. The `create` function initializes a hash table to have a given
capacity, as our implementation above did. But rather than requiring the client
to provide a hash function, the module uses `Hashtbl.hash`.
-->

表示类型 `('a, 'b) Hashtbl.t` 将类型为 `'a` 的键映射到类型为 `'b` 的值。
与我们上面的实现一样，`create` 函数将哈希表初始化为给定容量。
但它不要求客户端提供哈希函数，而是使用 `Hashtbl.hash`。

<!--
Resizing occurs when the load factor exceeds 2. Let's see that happen. First,
we'll create a table and fill it up:
-->

当负载因子超过 2 时会触发调整大小。让我们来看看这个过程。首先，我们创建一张表并填满它：

```{code-cell} ocaml
open Hashtbl;;
let t = create 16;;
for i = 1 to 16 do
  add t i (string_of_int i)
done;;
```

<!--
We can query the hash table to find out how the bindings are distributed
over buckets with `Hashtbl.stats`:
-->

我们可以用 `Hashtbl.stats` 查询哈希表，以了解绑定在各个桶上的分布情况：

```{code-cell} ocaml
stats t
```

<!--
The number of bindings and number of buckets are equal, so the load factor is 1.
The bucket histogram is an array `a` in which `a.(i)` is the number of buckets whose size is `i`.
-->

绑定数和桶数相等，所以负载因子为 1。
桶直方图是一个数组 `a`，其中 `a.(i)` 是大小为 `i` 的桶的数量。

<!--
Let's pump up the load factor to 2:
-->

让我们把负载因子提高到 2：

```{code-cell} ocaml
for i = 17 to 32 do
  add t i (string_of_int i)
done;;
stats t;;
```

<!--
Now adding one more binding will trigger a resize, which doubles the number of
buckets:
-->

现在再添加一个绑定就会触发调整大小，使桶数翻倍：

```{code-cell} ocaml
add t 33 "33";;
stats t;;
```

<!--
But `Hashtbl` does not implement resize on removal:
-->

但是 `Hashtbl` 在删除时不会调整大小：

```{code-cell} ocaml
for i = 1 to 33 do
  remove t i
done;;
stats t;;
```

<!--
The number of buckets is still 32, even though all bindings have been removed.
-->

即使所有绑定都已被删除，桶数仍然是 32。

```{note}
<!--
Java's `HashMap` has a default constructor `HashMap()` that creates an empty
hash table with a capacity of 16 that resizes when the load factor exceeds 0.75
rather than 2. So Java hash tables would tend to have a shorter bucket length
than OCaml hash tables, but also would tend to take more space to store because
of empty buckets.
-->

Java 的 `HashMap` 有一个默认构造函数 `HashMap()`，它创建一个容量为 16 的空哈希表，
并在负载因子超过 0.75（而非 2）时调整大小。
因此，Java 哈希表的桶长往往比 OCaml 哈希表更短，但也会因为空桶而倾向于占用更多的存储空间。
```

<!--
**Client-provided hash functions.** What if a client of `Hashtbl` found that the
default hash function was leading to collisions, hence poor performance? Then
it would make sense to change to a different hash function.  To support that,
`Hashtbl` provides a functorial interface similar to `Map`.  The functor
is `Hashtbl.Make`, and it requires an input of the following module type:
-->

**客户端提供的哈希函数** 如果 `Hashtbl` 的客户端发现默认哈希函数导致了冲突，从而造成性能低下怎么办？
那么换用不同的哈希函数就是合理的。为了支持这一点，`Hashtbl` 提供了一个类似于 `Map` 的函子接口。
该函子是 `Hashtbl.Make`，它要求输入满足以下模块类型：

```ocaml
module type HashedType = sig
  type t
  val equal : t -> t -> bool
  val hash : t -> int
end
```

<!--
Type `t` is the key type for the table, and the two functions `equal` and `hash`
say how to compare keys for equality and how to hash them. If two keys are equal
according to `equal`, they must have the same hash value according to `hash`. If
that requirement were violated, the hash table would no longer operate
correctly. For example, suppose that `equal k1 k2` holds but
`hash k1 <> hash k2`. Then `k1` and `k2` would be stored in different buckets.
So if a client added a binding of `k1` to `v`, then looked up `k2`, they would
not get `v` back.
-->

类型 `t` 是表的键类型，`equal` 和 `hash` 这两个函数分别指明了如何比较键是否相等以及如何对它们进行哈希。
如果两个键按 `equal` 判定相等，那么它们按 `hash` 计算必须具有相同的哈希值。
如果违反了这一要求，哈希表将不再能正确工作。
例如，假设 `equal k1 k2` 成立，但 `hash k1 <> hash k2`，那么 `k1` 和 `k2` 就会被存储在不同的桶中。
于是如果客户端添加了 `k1` 到 `v` 的绑定，随后查找 `k2`，就无法取回 `v`。

```{note}
<!--
That final requirement might sound familiar from Java. There, if you override
`Object.equals()` and `Object.hashCode()` you must ensure the same
correspondence.
-->

最后这一要求对于学过 Java 的读者可能听起来很熟悉。在 Java 中，如果你重写了 `Object.equals()` 和 `Object.hashCode()`，也必须确保相同的对应关系。
```
