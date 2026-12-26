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
# Module Documentation
-->

# 模块文档

{{ video_embed | replace("%%VID%%", "4OTspWNefn4")}}

<!--
The specification of functions provided by a module can be found in its
interface, which is what clients will consult. But what about *internal*
documentation, which is relevant to those who implement and maintain a module?
The purpose of such implementation comments is to explain to the reader how the
implementation correctly implements its interface.
-->

模块所提供函数的规约可以在其接口中找到，这也是客户端会查阅的内容。但是对于那些
实现和维护模块的人来说，**内部**文档又该如何编写呢？这类实现注释的目的是向读者
解释实现如何正确地实现其接口。

```{admonition} 提醒
<!--
It is inappropriate to copy the specifications of functions found in the module
interface into the module implementation. Copying runs the risk of introducing
inconsistency as the program evolves, because programmers don't keep the copies
in sync. Copying code and specifications is a major source (if not *the* major
source) of program bugs. In any case, implementers can always look at the
interface for the specification.
-->

将模块接口中的函数规约复制到模块实现中是不合适的。随着程序的演变，复制存在引入
不一致的风险，因为程序员不会让这些副本保持同步。复制代码和规约是程序 bug 的主要
来源（即使不是**最**主要的来源）。无论如何，实现者总是可以查看接口以获取规约。
```

<!--
Implementation comments fall into two categories. The first category arises
because a module implementation may define new types and functions that are
purely internal to the module. If their significance is not obvious, these types
and functions should be documented in much the same style that we have suggested
for documenting interfaces. Often, as the code is written, it becomes apparent
that the new types and functions defined in the module form an internal data
abstraction or at least a collection of functionality that makes sense as a
module in its own right. This is a signal that the internal data abstraction
might be moved to a separate module and manipulated only through its operations.
-->

实现注释分为两类。第一类产生的原因是模块实现可能会定义纯粹属于模块内部的新类型和
函数。如果它们的意义不够明显，这些类型和函数应该以与我们建议的接口文档非常相似的
风格来记录。通常，在编写代码的过程中，我们会发现模块中定义的新类型和函数形成了一个
内部数据抽象，或者至少形成了一个本身就有意义作为模块的功能集合。这是一个信号，表明
该内部数据抽象可能应该移到一个单独的模块中，并且只通过其操作来访问。

<!--
The second category of implementation comments is associated with the use of
*data abstraction*. Suppose we are implementing an abstraction for a set of
items of type `'a`. The interface might look something like this:
-->

第二类实现注释与【数据抽象|Data Abstraction】的使用有关。假设我们正在实现一个针对
类型为 `'a` 的元素的集合抽象。接口可能如下所示：

```{code-cell} ocaml
:tags: ["hide-output"]
(** A set is an unordered collection in which multiplicity is ignored. *)
module type Set = sig

  (** ['a t] represents a set whose elements are of type ['a]. *)
  type 'a t

  (** [empty] is the set containing no elements. *)
  val empty : 'a t

  (** [mem x s] is whether [x] is a member of set [s]. *)
  val mem : 'a -> 'a t -> bool

  (** [add x s] is the set containing all the elements of [s]
      as well as [x]. *)
  val add : 'a -> 'a t -> 'a t

  (** [rem x s] is the set containing all the elements of [s],
      minus [x]. *)
  val rem : 'a -> 'a t -> 'a t

  (** [size s] is the cardinality of [s]. *)
  val size: 'a t -> int

  (** [union s1 s2] is the set containing all the elements that
      are in either [s1] or [s2]. *)
  val union: 'a t -> 'a t -> 'a t

  (** [inter s1 s2] is the set containing all the elements that
      are in both [s1] and [s2]. *)
  val inter: 'a t -> 'a t -> 'a t
end
```

<!--
In a real signature for sets, we'd want operations such as `map` and `fold` as
well, but let's omit these for now for simplicity. There are many ways to
implement this abstraction.
-->

在真实的集合签名中，我们还会想要 `map` 和 `fold` 这样的操作，但为了简单起见，我们
暂时省略它们。实现这个抽象有很多种方式。

{{ video_embed | replace("%%VID%%", "abtrrowewaw")}}

<!--
As we've seen before, one easy way is as a list:
-->

正如我们之前看到的，一种简单的方法是使用列表：

```{code-cell} ocaml
(** Implementation of sets as lists with duplicates. *)
module ListSet : Set = struct
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add = List.cons
  let rem x = List.filter (( <> ) x)
  let size lst = List.(lst |> sort_uniq Stdlib.compare |> length)
  let union lst1 lst2 = lst1 @ lst2
  let inter lst1 lst2 = List.filter (fun h -> mem h lst2) lst1
end
```

<!--
This implementation has the advantage of simplicity. For small sets that tend
not to have duplicate elements, it will be a fine choice. Its performance will
be poor for large sets or applications with many duplicates but for some
applications that's not an issue.
-->

这种实现的优点是简单。对于通常没有重复元素的小集合，它将是一个不错的选择。对于大
集合或包含许多重复元素的应用，它的性能会很差，但对于某些应用来说这不是问题。

<!--
Notice that the types of the functions do not need to be written down in the
implementation. They aren't needed because they're already present in the
signature, just like the specifications that are also in the signature don't
need to be replicated in the structure.
-->

请注意，函数的类型不需要写在实现中。不需要它们是因为它们已经存在于签名中，就像同样
位于签名中的规约不需要在结构中重复一样。

{{ video_embed | replace("%%VID%%", "n8irzSGGVao")}}

<!--
Here is another implementation of `Set` that also uses `'a list` but requires
the lists to contain no duplicates. This implementation is also correct (and
also slow for large sets). Notice that we are using the same representation
type, yet some important aspects of the implementation (`add`, `size`,
`union`) are quite different.
-->

下面是 `Set` 的另一个实现，它也使用 `'a list`，但要求列表不包含重复元素。这个实现
也是正确的（对于大集合同样很慢）。请注意，我们使用了相同的表示类型，但实现中的一些
重要方面（`add`、`size`、`union`）却大不相同。

```{code-cell} ocaml
(** Implementation of sets as lists without duplicates. *)
module UniqListSet : Set = struct
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add x lst = if mem x lst then lst else x :: lst
  let rem x = List.filter (( <> ) x)
  let size = List.length
  let union lst1 lst2 = lst1 @ lst2 |> List.sort_uniq Stdlib.compare
  let inter lst1 lst2 = List.filter (fun h -> mem h lst2) lst1
end
```

<!--
An important reason why we introduced the writing of function specifications was
to enable *local reasoning*: once a function has a spec, we can judge whether
the function does what it is supposed to without looking at the rest of the
program. We can also judge whether the rest of the program works without looking
at the code of the function. However, we cannot reason locally about the
individual functions in the three module implementations just given. The problem
is that we don't have enough information about the relationship between the
concrete type (`int list`) and the corresponding abstract type (`set`). This
lack of information can be addressed by adding two new kinds of comments to the
implementation: the *abstraction function* and the *representation invariant*
for the abstract data type. We turn to discussion of those, next.
-->

我们引入函数规约编写的一个重要原因是为了实现【局部推理|Local Reasoning】：一旦函数
有了规约，我们就可以在不查看程序其余部分的情况下判断该函数是否完成了它应该做的
事情。我们也可以在不查看该函数代码的情况下判断程序的其余部分是否正常工作。然而，
我们无法对刚才给出的模块实现中的单个函数进行局部推理。问题在于，我们没有足够的信息
来了解具体类型（`int list`）和对应的抽象类型（`set`）之间的关系。这种信息缺失可以
通过向实现中添加两种新的注释来解决：抽象数据类型的【抽象函数|Abstraction Function】
和【表示不变式|Representation Invariant】。我们接下来讨论它们。

<!--
## Abstraction Functions
-->

## 抽象函数

{{ video_embed | replace("%%VID%%", "ZYYa66804Q4")}}

<!--
The client of any `Set` implementation should not be able to distinguish it from
any other implementation based on its functional behavior. As far as the client
can tell, the operations act like operations on the mathematical ideal of a set.
In the first implementation, the lists `[3; 1]`, `[1; 3]`, and `[1; 1; 3]` are
distinguishable to the implementer, but not to the client. To the client, they
all represent the abstract set {1, 3} and cannot be distinguished by any of the
operations of the `Set` signature. From the point of view of the client, the
abstract data type describes a set of abstract values and associated operations.
The implementer knows that these abstract values are represented by concrete
values that may contain additional information invisible from the client's view.
This loss of information is described by the *abstraction function*, which is a
mapping from the space of concrete values to the abstract space. The abstraction
function for the implementation `ListSet` looks like this:
-->

任何 `Set` 实现的客户端都不应该能够根据其功能行为将其与其他任何实现区分开来。在
客户端看来，这些操作就像是数学上理想集合的操作。在第一个实现中，列表 `[3; 1]`、
`[1; 3]` 和 `[1; 1; 3]` 对实现者来说是可区分的，但对客户端来说则不是。对客户端
而言，它们都表示抽象集合 {1, 3}，并且无法通过 `Set` 签名中的任何操作区分。从客户端
的角度来看，抽象数据类型描述了一组抽象值及其相关操作。实现者知道这些抽象值是由可能
包含客户端视角不可见的额外信息的具体值来表示的。这种信息的丢失由
【抽象函数|Abstraction Function】来描述，它是从具体值空间到抽象空间的映射。实现
`ListSet` 的抽象函数如下所示：

![af-listset](abst-fcn2.png)

<!--
Notice that several concrete values may map to a single abstract value;
that is, the abstraction function may be *many-to-one*. It is also
possible that some concrete values do not map to any abstract value; the
abstraction function may be *partial*. That is not the case with `ListSet`,
but it might be with other implementations.
-->

请注意，多个具体值可能映射到同一个抽象值；也就是说，抽象函数可能是
【多对一|Many-To-One】的。也有可能某些具体值不映射到任何抽象值；抽象函数可能是
【部分|Partial】的。`ListSet` 并非如此，但其他实现可能会是这样。

<!--
The abstraction function is important for deciding whether an
implementation is correct, therefore it belongs as a comment in the
implementation of any abstract data type. For example, in the `ListSet`
module, we could document the abstraction function as follows:
-->

抽象函数对于判断实现是否正确非常重要，因此它应该作为注释写在任何抽象数据类型的
实现中。例如，在 `ListSet` 模块中，我们可以如下记录抽象函数：

```ocaml
module ListSet : Set = struct
  (** Abstraction function: The list [[a1; ...; an]] represents the
      set [{b1, ..., bm}], where [[b1; ...; bm]] is the same list as
      [[a1; ...; an]] but with any duplicates removed. The empty list
      [[]] represents the empty set [{}]. *)
  type 'a t = 'a list
  ...
end
```

<!--
This comment explicitly points out that the list may contain duplicates, which
is helpful as a reinforcement of the first sentence. Similarly, the case of an
empty list is mentioned explicitly for clarity, although some might consider it
to be redundant.
-->

这段注释明确指出列表可能包含重复元素，这有助于强化第一句话的意思。类似地，为了清晰
起见，这里也明确提到了空列表的情况，尽管有些人可能会认为这是多余的。

<!--
The abstraction function for the second implementation, which does not allow
duplicates, hints at an important difference. We can write the abstraction
function for this second representation a bit more simply because we know that
the elements are distinct.
-->

不允许重复元素的第二个实现的抽象函数暗示了一个重要区别。因为我们知道元素是互不
相同的，所以可以为这第二种表示编写更简单的抽象函数。

```ocaml
module UniqListSet : Set = struct
  (** Abstraction function: The list [[a1; ...; an]] represents the set
      [{a1, ..., an}]. The empty list [[]] represents the empty set [{}]. *)
  type 'a t = 'a list
  ...
end
```

<!--
## Implementing the Abstraction Function
-->

## 实现抽象函数

{{ video_embed | replace("%%VID%%", "ebcnwXuWPI0")}}

<!--
What would it mean to implement the abstraction function for `ListSet`? We'd
want a function that took an input of type `'a ListSet.t`. But what should its
output type be? The abstract values are mathematical sets, not OCaml types. If
we did hypothetically have a type `'a set` that our abstraction function could
return, there would have been little point in developing `ListSet`; we could
have just used that `'a set` type without doing any work of our own.
-->

为 `ListSet` 实现抽象函数意味着什么呢？我们会想要一个接受 `'a ListSet.t` 类型输入
的函数。但是它的输出类型应该是什么呢？抽象值是数学集合，而非 OCaml 类型。如果我们
假设确实有一个我们的抽象函数可以返回的类型 `'a set`，那么开发 `ListSet` 就没什么
意义了；我们可以直接使用那个 `'a set` 类型，而无需自己做任何工作。

<!--
On the other hand, we might implement something close to the abstraction
function by converting an input of type `'a ListSet.t` to a built-in OCaml type
or standard library type:
-->

另一方面，我们可以通过将类型为 `'a ListSet.t` 的输入转换为内置 OCaml 类型或标准库
类型，来实现接近于抽象函数的东西：

<!--
- We could convert to a `string`. That would have the advantage of being easily
  readable by humans in the toplevel or in debug output. Java programmers use
  `toString()` for similar purposes.
-->

- 我们可以转换为 `string`。这样做的好处是在顶层环境或调试输出中易于人类阅读。Java
  程序员将 `toString()` 用于类似目的。

<!--
- We could convert to `'a list`. (Actually there's little conversion to be
  done). For data collections this is a convenient choice, since lists can at
  least approximately represent many data structures: stacks, queues,
  dictionaries, sets, heaps, etc.
-->

- 我们可以转换为 `'a list`。（实际上几乎不需要做转换。）对于数据集合来说，这是一个
  方便的选择，因为列表至少可以近似地表示许多数据结构：栈、队列、字典、集合、堆等。

<!--
The following functions implement those ideas.  Note that `to_string` has
to take an additional argument `string_of_val` from the client to convert
`'a` to `string`.
-->

下面的函数实现了这些想法。请注意，`to_string` 必须从客户端接收一个额外的参数
`string_of_val`，用于将 `'a` 转换为 `string`。

```ocaml
module ListSet : Set = struct
  ...

  let uniq lst = List.sort_uniq Stdlib.compare lst

  let to_string string_of_val lst =
    let interior =
      lst |> uniq |> List.map string_of_val |> String.concat ", "
    in
    "{" ^ interior ^ "}"

  let to_list = uniq
end
```

<!--
Installing a custom formatter, as discussed in the
[section on encapsulation][encap], could also be understood as implementing the
abstraction function. But in that case it's usable only by humans at the
toplevel rather than other code, programmatically.
-->

正如在[封装一节][encap]中所讨论的，安装自定义格式化器也可以理解为实现了抽象函数。
但在那种情况下，它只能在顶层环境中供人类使用，而不能以编程方式供其他代码使用。

[encap]: ../modules/encapsulation.md

<!--
## Commutative Diagrams
-->

## 交换图

{{ video_embed | replace("%%VID%%", "PKAgq97NBdg")}}

<!--
Using the abstraction function, we can now talk about what it means for an
implementation of an abstraction to be *correct*. It is correct exactly when
every operation that takes place in the concrete space makes sense when mapped
by the abstraction function into the abstract space. This can be visualized as a
*commutative diagram*:
-->

使用抽象函数，我们现在可以讨论抽象的实现「正确」意味着什么。当且仅当具体空间中
发生的每个操作，在通过抽象函数映射到抽象空间后都有意义时，它是正确的。这可以可视化
为一个【交换图|Commutative Diagram】：

![commutative-diagram](commutation.png)

<!--
A commutative diagram means that if we take the two paths around the diagram, we
have to get to the same place. Suppose that we start from a concrete value and
apply the actual implementation of some operation to it to obtain a new concrete
value or values. When viewed abstractly, a concrete result should be an abstract
value that is a possible result of applying the function *as described in its
specification* to the abstract view of the actual inputs. For example, consider
the union function from the implementation of sets as lists with repeated
elements covered last time. When this function is applied to the concrete pair
[1; 3], [2; 2], it corresponds to the lower-left corner of the diagram. The
result of this operation is the list [2; 2; 1; 3], whose corresponding abstract
value is the set {1, 2, 3}. Note that if we apply the abstraction function AF
to the input lists [1; 3] and [2; 2], we have the sets {1, 3} and {2}. The
commutative diagram requires that in this instance the union of {1, 3} and {2}
is {1, 2, 3}, which is of course true.
-->

交换图意味着，如果我们沿着图上的两条路径走，必须到达同一个地方。假设我们从一个具体
值开始，对其应用某个操作的实际实现以获得一个新的或多个具体值。从抽象角度看，这个
具体结果应该是一个抽象值，它等于将函数（**按其规约所述**）应用于实际输入的抽象视图
后可能得到的结果。例如，考虑上次讨论的将集合实现为带重复元素的列表中的 `union`
函数。当此函数应用于具体偶对 `[1; 3]`、`[2; 2]` 时，它对应于图的左下角。该操作的
结果是列表 `[2; 2; 1; 3]`，其对应的抽象值是集合 `{1, 2, 3}`。请注意，如果我们将抽象
函数 AF 应用于输入列表 `[1; 3]` 和 `[2; 2]`，我们得到集合 `{1, 3}` 和 `{2}`。交换图
要求在这个例子中 `{1, 3}` 和 `{2}` 的并集是 `{1, 2, 3}`，这当然是真的。

<!--
## Representation Invariants
-->

## 表示不变式

{{ video_embed | replace("%%VID%%", "mEtR4YGMRPY")}}

<!--
The abstraction function explains how information within the module is viewed
abstractly by module clients. But that is not all we need to know to ensure
correctness of the implementation. Consider the `size` function in each of the
two implementations. For `ListSet`, which allows duplicates, we need to be sure
not to double-count duplicate elements:
-->

抽象函数解释了模块内的信息如何被模块客户端抽象地看待。但这并不是确保实现正确所需
了解的全部内容。考虑两种实现中的 `size` 函数。对于允许重复元素的 `ListSet`，我们
需要确保不会重复计算重复元素：

```ocaml
let size lst = List.(lst |> sort_uniq Stdlib.compare |> length)
```

<!--
But for `UniqListSet`, in which the lists have no duplicates, the size is just
the length of the list:
-->

但对于列表没有重复元素的 `UniqListSet`，大小就是列表的长度：

```ocaml
let size = List.length
```

<!--
How do we know that latter implementation is correct? That is, how do we know
that "lists have no duplicates"? It's hinted at by the name of the module, and
it can be deduced from the implementation of `add`, but we've never carefully
documented it. Right now, the code does not explicitly say that there are no
duplicates.
-->

我们如何知道后一种实现是正确的呢？也就是说，我们如何知道「列表没有重复元素」？模块
名称暗示了这一点，而且也可以从 `add` 的实现中推断出来，但我们从未仔细记录过它。
目前，代码并没有明确说明没有重复元素。

<!--
In the `UniqListSet` representation, not all concrete data items represent
abstract data items. That is, the *domain* of the abstraction function does not
include all possible lists. There are some lists, such as `[1; 1; 2]`, that
contain duplicates and must never occur in the representation of a set in the
`UniqListSet` implementation; the abstraction function is undefined on such
lists. We need to include a second piece of information, the *representation
invariant* (or *rep invariant*, or *RI*), to determine which concrete data items
are valid representations of abstract data items. For sets represented as lists
without duplicates, we write this as part of the comment together with the
abstraction function:
-->

在 `UniqListSet` 表示中，并非所有具体数据项都表示抽象数据项。也就是说，抽象函数的
【定义域|Domain】并不包含所有可能的列表。有些列表，例如 `[1; 1; 2]`，包含重复元素，
绝不能出现在 `UniqListSet` 实现的集合表示中；抽象函数在这些列表上没有定义。我们
需要包含第二条信息，即【表示不变式|Representation Invariant】（或称
【表示不变式|Rep Invariant】、RI），以确定哪些具体数据项是抽象数据项的有效表示。对于
表示为无重复列表的集合，我们将其与抽象函数一起写在注释中：

```ocaml
module UniqListSet : Set = struct
  (** Abstraction function: the list [[a1; ...; an]] represents the set
      [{a1, ..., an}].  The empty list [[]] represents the empty set [{}].
      Representation invariant: the list contains no duplicates. *)
  type 'a t = 'a list
  ...
end
```

<!--
If we think about this issue in terms of the commutative diagram, we see that
there is a crucial property that is necessary to ensure correctness: namely,
that all concrete operations preserve the representation invariant. If this
constraint is broken, functions such as `size` will not return the correct
answer. The relationship between the representation invariant and the
abstraction function is depicted in this figure:
-->

如果我们从交换图的角度思考这个问题，就会发现有一个确保正确性所必需的关键属性：即
所有具体操作都保持表示不变式。如果打破了这个约束，像 `size` 这样的函数就不会返回
正确答案。表示不变式和抽象函数之间的关系如下图所示：

![af-and-ri](ri-af.png)

<!--
We can use the rep invariant and abstraction function to judge whether the
implementation of a single operation is correct *in isolation from the rest of
the functions in the module*. A function is correct if these conditions:
-->

我们可以使用表示不变式和抽象函数来判断单个操作的实现**在脱离模块其余函数的情况下**
是否正确。如果以下条件：

<!--
1. The function's preconditions hold of the argument values.
2. The concrete representations of the arguments satisfy the rep invariant.
-->

1. 函数的前置条件对参数值成立。
2. 参数的具体表示满足表示不变式。

<!--
imply these conditions:
-->

能够推出以下条件：

<!--
1. All new representation values created satisfy the rep invariant.
2. The commutative diagram holds.
-->

1. 所有创建的新表示值都满足表示不变式。
2. 交换图成立。

<!--
The rep invariant makes it easier to write code that is provably correct,
because it means that we don't have to write code that works for all possible
incoming concrete representations&mdash;only those that satisfy the rep
invariant. For example, in the implementation `UniqListSet`, we do not care what
the code does on lists that contain duplicate elements. However, we do need to
be concerned that on return, we only produce values that satisfy the rep
invariant. As suggested in the figure above, if the rep invariant holds for the
input values, then it should hold for the output values, which is why we call it
an *invariant*.
-->

表示不变式使得编写可证明正确的代码变得更加容易，因为它意味着我们不必编写适用于所有
可能的传入具体表示的代码——只需要适用于那些满足表示不变式的表示。例如，在实现
`UniqListSet` 中，我们不关心代码在包含重复元素的列表上会做什么。但是，我们确实需要
关心在返回时，我们只生成满足表示不变式的值。正如上图所示，如果表示不变式对输入值
成立，那么它应该对输出值也成立，这就是为什么我们称之为【不变式|Invariant】。

<!--
## Implementing the Representation Invariant
-->

## 实现表示不变式

{{ video_embed | replace("%%VID%%", "4bfh_aONcRc")}}

<!--
When implementing a complex abstract data type, it is often helpful to write an
internal function that can be used to check that the rep invariant holds of a
given data item. By convention, we will call this function `rep_ok`. If the
module accepts values of the abstract type that are created outside the module,
say by exposing the implementation of the type in the signature, then `rep_ok`
should be applied to these to ensure the representation invariant is satisfied.
In addition, if the implementation creates any new values of the abstract type,
`rep_ok` can be applied to them as a sanity check. With this approach, bugs are
caught early, and a bug in one function is less likely to create the appearance
of a bug in another.
-->

在实现复杂的抽象数据类型时，编写一个用于检查表示不变式对给定数据项是否成立的内部
函数通常很有帮助。按照惯例，我们将此函数称为 `rep_ok`。如果模块接受在模块外部创建
的抽象类型值（例如通过在签名中暴露类型的实现），那么应对这些值应用 `rep_ok`，以
确保满足表示不变式。此外，如果实现创建了任何新的抽象类型值，可以对它们应用 `rep_ok`
作为健全性检查。通过这种方法，bug 会被及早捕获，并且一个函数中的 bug 不太可能在
另一个函数中表现为 bug。

<!--
A convenient way to write `rep_ok` is to make it an identity function that just
returns the input value if the rep invariant holds and raises an exception if it
fails.
-->

编写 `rep_ok` 的一种方便方法是将其做成一个恒等函数：如果表示不变式成立，它就只返回
输入值；如果失败，则引发异常。

```ocaml
(* Checks whether x satisfies the representation invariant. *)
let rep_ok x =
  if (* check the RI holds of x *) then x else failwith "RI violated"
```

<!--
Here is an implementation of `Set` that uses the same data representation as
`UniqListSet`, but includes copious `rep_ok` checks. Note that `rep_ok` is
applied to all input sets and to any set that is ever created. This ensures that
if a bad set representation is created, it will be detected immediately. In case
we somehow missed a check on creation, we also apply `rep_ok` to incoming set
arguments. If there is a bug, these checks will help us quickly figure out where
the rep invariant is being broken.
-->

下面是 `Set` 的一个实现，它使用与 `UniqListSet` 相同的数据表示，但包含大量的
`rep_ok` 检查。请注意，`rep_ok` 被应用于所有输入集合以及所有被创建的集合。这确保了
如果创建了不良的集合表示，它将被立即检测到。以防我们在创建时不知何故漏掉了检查，
我们还将 `rep_ok` 应用于传入的集合参数。如果存在 bug，这些检查将帮助我们快速找出
表示不变式是在哪里被破坏的。

```{code-cell} ocaml
(** Implementation of sets as lists without duplicates. *)
module UniqListSet : Set = struct

  (** Abstraction function: The list [[a1; ...; an]] represents the
      set [{a1, ..., an}]. The empty list [[]] represents the empty set [{}].
      Representation invariant: the list contains no duplicates. *)
  type 'a t = 'a list

  let rep_ok lst =
    let u = List.sort_uniq Stdlib.compare lst in
    match List.compare_lengths lst u with 0 -> lst | _ -> failwith "RI"

  let empty = []

  let mem x lst = List.mem x (rep_ok lst)

  let add x lst = rep_ok (if mem x (rep_ok lst) then lst else x :: lst)

  let rem x lst = rep_ok (List.filter (( <> ) x) (rep_ok lst))

  let size lst = List.length (rep_ok lst)

  let union lst1 lst2 =
    rep_ok
      (List.fold_left
         (fun u x -> if mem x lst2 then u else x :: u)
         (rep_ok lst2) (rep_ok lst1))

  let inter lst1 lst2 = rep_ok (List.filter (fun h -> mem h lst2) (rep_ok lst1))
end

```

<!--
Calling `rep_ok` on every argument can be too expensive for the production
version of a program. The `rep_ok` above, for example, requires linearithmic
time, which destroys the efficiency of all the previously constant time or
linear time operations. For production code, it may be more appropriate to use a
version of `rep_ok` that only checks the parts of the rep invariant that are
cheap to check. When there is a requirement that there be no run-time cost,
`rep_ok` can be changed to an identity function (or macro) so the compiler
optimizes away the calls to it. However, it is a good idea to keep around the
full code of `rep_ok` so it can be easily reinstated during future debugging:
-->

对于程序的生产版本来说，对每个参数都调用 `rep_ok` 可能开销过大。例如，上面的
`rep_ok` 需要线性对数时间，这破坏了所有原本为常数时间或线性时间的操作的效率。对于
生产代码，使用仅检查表示不变式中检查开销较小部分的 `rep_ok` 版本可能更合适。当要求
没有运行时开销时，可以将 `rep_ok` 改为恒等函数（或宏），以便编译器优化掉对它的调用。
但是，保留 `rep_ok` 的完整代码是个好主意，这样在将来的调试中就可以轻松恢复它：

```ocaml
let rep_ok lst = lst

let rep_ok_expensive =
  let u = List.sort_uniq Stdlib.compare lst in
  match List.compare_lengths lst u with 0 -> lst | _ -> failwith "RI"
```

<!--
Some languages provide support for *conditional compilation*, which provides
some kind of support for compiling some parts of the codebase but not others.
The OCaml compiler supports a flag `noassert` that disables assertion checking.
So you could implement rep invariant checking with `assert`, and turn it off
with `noassert`. The problem with that is that some portions of your codebase
might *require* assertion checking to be turned on to work correctly.
-->

有些语言支持【条件编译|Conditional Compilation】，它提供某种支持来编译代码库的某些
部分而不编译其他部分。OCaml 编译器支持一个名为 `noassert` 的标志来禁用断言检查。
因此，你可以用 `assert` 实现表示不变式检查，然后用 `noassert` 将其关闭。问题在于，
代码库的某些部分可能**需要**开启断言检查才能正常工作。
