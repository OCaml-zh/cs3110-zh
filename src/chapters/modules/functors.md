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
# Functors
-->

# 函子

{{ video_embed | replace("%%VID%%", "CLi5RmgQ9Mg")}}

<!--
The problem we were having in the previous section was that we wanted to add
code to two different modules, but that code needed to be parameterized on the
details of the module to which it was being added. It's that kind of
parameterization that is enabled by an OCaml language feature called *functors*.
-->

上一节我们遇到的问题是：我们想向两个不同的模块添加代码，
但这些代码需要根据被添加模块的细节进行参数化。
正是这种参数化能力由 OCaml 的一个语言特性所提供，它被称为【函子|Functor】。

```{note}
<!--
**Why the name "functor"?** In [category theory][intellectualterrorism], a
*category* contains *morphisms*, which are a generalization of functions as we
know them, and a *functor* is map between categories. Likewise, OCaml modules
contain functions, and OCaml functors map from modules to modules.
-->

**为什么叫「函子」（functor）？** 在[范畴论][intellectualterrorism]中，
【范畴|Category】包含【态射|Morphism】（它是我们所熟知的函数的推广），
而【函子|Functor】是范畴之间的映射。类似地，OCaml 的模块包含函数，
而 OCaml 的函子是从模块到模块的映射。
```

[intellectualterrorism]: https://en.wikipedia.org/wiki/Category_theory

<!--
The name is unfortunately intimidating, but **a functor is simply a "function"
from modules to modules.** The word "function" is in quotation marks in that
sentence only because it's a kind of function that's not interchangeable with
the rest of the functions we've already seen. OCaml's type system is
*stratified*: module values are distinct from other values, so functions from
modules to modules cannot be written or used in the same way as functions from
values to values. But conceptually, functors really are just functions.
-->

这个名字听起来不幸地有些吓人，但**函子本质上就是一个从模块到模块的「函数」。**
这句话中把「函数」加上引号，仅仅是因为它与我们已经见过的普通函数不能互换。
OCaml 的类型系统是【分层|Stratified】的：模块值与其他值不同，
因此从模块到模块的函数不能以与从值到值的函数相同的方式来编写或使用。
但从概念上讲，函子真的就是函数。

<!--
Here's a tiny example of a functor:
-->

下面是一个微小的函子示例：

```{code-cell} ocaml
module type X = sig
  val x : int
end

module IncX (M : X) = struct
  let x = M.x + 1
end
```

<!--
The functor's name is `IncX`. It's essentially a function from modules to
modules. As a function, it takes an input and produces an output. Its input is
named `M`, and the type of its input is `X`. Its output is the structure that
appears on the right-hand side of the equals sign: `struct let x = M.x + 1 end`.
-->

这个函子的名称是 `IncX`。它本质上是一个从模块到模块的函数。
作为函数，它接收一个输入并产生一个输出。它的输入名为 `M`，输入的类型是 `X`。
它的输出是等号右侧出现的结构：`struct let x = M.x + 1 end`。

<!--
Another way to think about `IncX` is that it's a *parameterized structure*. The
parameter that it takes is named `M` and has type `X`. The structure itself has
a single value named `x` in it. The value that `x` has will depend on the
parameter `M`.
-->

理解 `IncX` 的另一种方式是将其视为一个【参数化结构|Parameterized Structure】。
它接收的参数名为 `M`，类型为 `X`。结构本身只包含一个名为 `x` 的值。
`x` 所具有的值取决于参数 `M`。

<!--
Since functors are essentially functions, we *apply* them. Here's an example of
applying `IncX`:
-->

由于函子本质上是函数，我们可以【应用|Apply】它们。下面是应用 `IncX` 的一个例子：

```{code-cell} ocaml
module A = struct let x = 0 end
```

```{code-cell} ocaml
A.x
```

```{code-cell} ocaml
module B = IncX (A)
```

```{code-cell} ocaml
B.x
```

```{code-cell} ocaml
module C = IncX (B)
```

```{code-cell} ocaml
C.x
```

<!--
Each time, we pass `IncX` a module. When we pass it the module bound to the name
`A`, the input to `IncX` is `struct let x = 0 end`. Functor `IncX` takes that
input and produces an output `struct let x = A.x + 1 end`. Since `A.x` is `0`,
the result is `struct let x = 1 end`. So `B` is bound to `struct let x = 1 end`.
Similarly, `C` ends up being bound to `struct let x = 2 end`.
-->

每一次，我们都向 `IncX` 传递一个模块。当我们把绑定到名称 `A` 的模块传给它时，
`IncX` 的输入是 `struct let x = 0 end`。函子 `IncX` 接收该输入并产生输出
`struct let x = A.x + 1 end`。由于 `A.x` 是 `0`，结果便是 `struct let x = 1 end`。
因此 `B` 被绑定到 `struct let x = 1 end`。类似地，`C` 最终被绑定到 `struct let x = 2 end`。

<!--
Although the functor `IncX` returns a module that is quite similar to its input
module, that need not be the case. In fact, a functor can return any module it
likes, perhaps something very different than its input structure:
-->

尽管函子 `IncX` 返回的模块与其输入模块非常相似，但这并非必然。
事实上，函子可以返回它想要的任何模块，也许是与其输入结构截然不同的模块：

```{code-cell} ocaml
module AddX (M : X) = struct
  let add y = M.x + y
end
```

<!--
Let's apply that functor to a module.  The module doesn't even have to
be bound to a name; we can just write an anonymous structure:
-->

让我们将该函子应用到一个模块上。该模块甚至不必绑定到名称；
我们可以直接写一个匿名结构：

```{code-cell} ocaml
module Add42 = AddX (struct let x = 42 end)
```

```{code-cell} ocaml
Add42.add 1
```

<!--
Note that the input module to `AddX` contains a value named `x`, but the output
module from `AddX` does not:
-->

请注意，传给 `AddX` 的输入模块包含一个名为 `x` 的值，但 `AddX` 的输出模块并不包含：

```{code-cell} ocaml
:tags: ["raises-exception"]
Add42.x
```

```{warning}
<!--
It's tempting to think that a functor is the same as `extends` in Java, and that
the functor therefore extends the input module with new definitions while
keeping the old definitions around too. The example above shows that is not the
case. A functor is essentially just a function, and that function can return
whatever the programmer wants. In fact the output of the functor could be
arbitrarily different than the input.
-->

人们很容易认为函子等同于 Java 中的 `extends`，以为函子会用新定义扩展输入模块，
同时保留原有的定义。上面的例子表明事实并非如此。函子本质上只是一个函数，
这个函数可以返回程序员想要的任何内容。事实上，函子的输出可以与输入完全不同。
```

<!--
## Functor Syntax and Semantics
-->

## 函子的语法与语义

<!--
In the functor syntax we've been using:
-->

在我们一直使用的函子语法中：

```ocaml
module F (M : S) = ...
end
```

<!--
the type annotation `: S` and the parentheses around it, `(M : S)` are required.
The reason why is that OCaml needs the type information about `S` to be provided
in order to do a good job with type inference for `F` itself.
-->

类型标注 `: S` 及其外围的括号 `(M : S)` 都是必需的。
原因在于 OCaml 需要获得关于 `S` 的类型信息，才能很好地对 `F` 本身进行类型推断。

<!--
Much like functions, functors can be written anonymously. The following two
syntaxes for functors are equivalent:
-->

与函数非常相似，函子也可以写成匿名的。下面两种函子语法是等价的：

```ocaml
module F (M : S) = ...

module F = functor (M : S) -> ...
```

<!--
The second form uses the `functor` keyword to create an anonymous functor, like
how the `fun` keyword creates an anonymous function.
-->

第二种形式使用 `functor` 关键字来创建匿名函子，就像 `fun` 关键字创建匿名函数一样。

<!--
And functors can be parameterized on multiple structures:
-->

并且函子可以对多个结构进行参数化：

```ocaml
module F (M1 : S1) ... (Mn : Sn) = ...
```

<!--
Of course, that's just syntactic sugar for a *higher-order functor* that takes
a structure as input and returns an anonymous functor:
-->

当然，这只是【高阶函子|Higher-Order Functor】的语法糖，
它接收一个结构作为输入并返回一个匿名函子：

```ocaml
module F = functor (M1 : S1) -> ... -> functor (Mn : Sn) -> ...
```

<!--
If you want to specify the output type of a functor, the syntax is again
similar to functions:
-->

如果你想指定函子的输出类型，语法同样与函数类似：

```ocaml
module F (M : Si) : So = ...
```

<!--
As usual, it's also possible to write the output type annotation on the module
expression:
-->

照例，也可以把输出类型标注写在模块表达式上：

```ocaml
module F (M : Si) = (... : So)
```

<!--
To evaluate an application `module_expression1 (module_expression2)`, the first
module expression is evaluated and must produce a functor `F`. The second module
expression is then evaluated to a module `M`. The functor is then applied to the
module. The functor will be producing a new module `N` as part of that
application. That new module is evaluated as always, in order of definition from
top to bottom, with the definitions of `M` available for use.
-->

要求值一个应用 `module_expression1 (module_expression2)`，
首先对第一个模块表达式求值，它必须产生一个函子 `F`。
接着对第二个模块表达式求值，得到一个模块 `M`。然后将该函子应用到该模块上。
作为此次应用的一部分，函子会产生一个新模块 `N`。
这个新模块照常从上到下按定义顺序求值，且求值过程中可以使用 `M` 中的定义。

<!--
## Functor Type Syntax and Semantics
-->

## 函子类型的语法与语义

<!--
The simplest syntax for functor types is actually the same as for functions:
-->

函子类型最简单的语法实际上与函数相同：

```ocaml
module_type -> module_type
```

<!--
For example, `X -> Add` below is a functor type, and it works for the `AddX`
module we defined earlier in this section:
-->

例如，下面的 `X -> Add` 就是一个函子类型，它适用于我们在本节前面定义的 `AddX` 模块：

```{code-cell} ocaml
module type Add = sig val add : int -> int end
module CheckAddX : X -> Add = AddX
```

<!--
Functor type syntax becomes more complicated if the output module type is
dependent upon the input module type. For example, suppose we wanted to create a
functor that pairs up a value from one module with another value:
-->

如果输出模块类型依赖于输入模块类型，函子类型的语法就会变得更复杂。
例如，假设我们想创建一个函子，将来自一个模块的值与另一个值配成偶对：

```{code-cell} ocaml
module type T = sig
  type t
  val x : t
end

module Pair1 (M : T) = struct
  let p = (M.x, 1)
end
```

<!--
The type of `Pair1` turns out to be:
-->

`Pair1` 的类型实际上是：

```ocaml
functor (M : T) -> sig val p : M.t * int end
```

<!--
So we could also write:
-->

因此我们也可以这样写：

```{code-cell} ocaml
module type P1 = functor (M : T) -> sig val p : M.t * int end

module Pair1 : P1 = functor (M : T) -> struct
  let p = (M.x, 1)
end
```

<!--
Module type `P1` is the type of a functor that takes an input module named `M`
of module type `T`, and returns an output module whose module type is given by
the signature `sig..end`. Inside the signature, the name `M` is in scope. That's
why we can write `M.t` in it, thereby ensuring that the type of the first
component of pair `p` is the type from the *specific* module `M` that is passed
into `Pair1`, not any *other* module. For example, here are two different
instantiations:
-->

模块类型 `P1` 是这样一种函子的类型：它接收一个名为 `M`、模块类型为 `T` 的输入模块，
并返回一个模块类型由签名 `sig..end` 给出的输出模块。在该签名内部，名称 `M` 处于作用域内。
这就是为什么我们可以在其中写 `M.t`，从而确保偶对 `p` 的第一个分量的类型
是来自传入 `Pair1` 的那个**特定**模块 `M` 的类型，而非任何**其他**模块的类型。
例如，下面是两个不同的实例化：

```{code-cell} ocaml
module P0 = Pair1 (struct type t = int let x = 0 end)
module PA = Pair1 (struct type t = char let x = 'a' end)
```

<!--
Note the difference between `int` and `char` in the resulting module types. It's
important that the output module type of `Pair1` can distinguish those. And
that's why `M` has to be nameable on the right-hand side of the arrow in `P1`.
-->

请注意结果模块类型中 `int` 和 `char` 的区别。`Pair1` 的输出模块类型能够区分它们这一点非常重要。
而这正是为什么在 `P1` 中箭头右侧必须能够引用 `M` 的名称。

```{note}
<!--
Functor types are an example of an advanced programming language feature called
*dependent types*, with which the **type** of an output is determined by the
**value** of an input. That's different than the normal case of a function,
where it's the output **value** that's determined by the input value, and the
output **type** is independent of the input value.

Dependent types enable type systems to express much more about the correctness
of a program, but type checking and inference for dependent types is much more
challenging. Practical dependent type systems are an active area of research.
Perhaps someday they will become popular in mainstream languages.
-->

函子类型是一种称为【依赖类型|Dependent Type】的高级编程语言特性的示例，
在依赖类型中，输出的**类型**由输入的**值**决定。这与普通函数的情况不同，
在普通函数中，是输出的**值**由输入值决定，而输出的**类型**独立于输入值。

依赖类型使类型系统能够表达更多关于程序正确性的信息，
但依赖类型的类型检查和类型推断要困难得多。实用的依赖类型系统是一个活跃的研究领域。
也许有一天它们会在主流语言中流行起来。
```

<!--
The module type of a functor's actual argument need not be identical to the
formal declared module type of the argument; it's fine to be a subtype. For
example, it's fine to apply `F` below to either `X` or `Z`. The extra item in
`Z` won't cause any difficulty.
-->

函子实参的模块类型不必与形参声明的模块类型完全相同；只要是其子类型即可。
例如，下面将 `F` 应用于 `X` 或 `Z` 都是可以的。`Z` 中多出的项不会造成任何问题。

```{code-cell} ocaml
module F (M : sig val x : int end) = struct let y = M.x end
module X = struct let x = 0 end
module Z = struct let x = 0;; let z = 0 end
module FX = F (X)
module FZ = F (Z)
```

<!--
## The `Map` Module
-->

## `Map` 模块

{{ video_embed | replace("%%VID%%", "sCbUwQvNYJA")}}

<!--
The standard library's Map module implements a map (a binding from keys to
values) using balanced binary trees. It uses functors in an important way. In
this section, we study how to use it. You can see the
[implementation of that module on GitHub][mapimplsrc] as well as its
[interface][mapintsrc].
-->

标准库的 `Map` 模块使用平衡二叉树实现了映射（从键到值的绑定）。
它以一种重要的方式使用了函子。在本节中，我们学习如何使用它。
你可以在 GitHub 上查看[该模块的实现][mapimplsrc]以及它的[接口][mapintsrc]。

[mapintsrc]: https://github.com/ocaml/ocaml/blob/trunk/stdlib/map.mli
[mapimplsrc]: https://github.com/ocaml/ocaml/blob/trunk/stdlib/map.ml

<!--
The Map module defines a functor `Make` that creates a structure implementing a
map over a particular type of keys. That type is the input structure to `Make`.
The type of that input structure is `Map.OrderedType`, which are types that
support a `compare` operation:
-->

`Map` 模块定义了一个函子 `Make`，用于创建一个针对特定键类型实现映射的结构。
该类型通过输入结构传递给 `Make`。该输入结构的类型是 `Map.OrderedType`，
即支持 `compare` 操作的类型：

```{code-cell} ocaml
module type OrderedType = sig
  type t
  val compare : t -> t -> int
end
```

<!--
The Map module needs ordering, because balanced binary trees need to be able to
compare keys to determine whether one is greater than another. The `compare`
function's specification is the same as that for the comparison argument to
`List.sort_uniq`, which we previously discussed:

- The comparison should return `0` if two keys are equal.
- The comparison should return a strictly negative number if the first key is
  lesser than the second.
- The comparison should return a strictly positive number if the first key is
  greater than the second.
-->

`Map` 模块需要顺序关系，因为平衡二叉树必须能够比较键以确定哪一个更大。
`compare` 函数的规约与我们之前讨论过的 `List.sort_uniq` 的比较参数相同：

- 如果两个键相等，比较应返回 `0`。
- 如果第一个键小于第二个键，比较应返回一个严格负数。
- 如果第一个键大于第二个键，比较应返回一个严格正数。

````{note}
<!--
Does that specification seem a little strange? Does it seem hard to remember
when to return a negative vs. positive number? Why not define a variant instead?
-->

这个规约看起来有点奇怪吗？是不是觉得很难记住什么时候该返回负数、什么时候该返回正数？
为什么不改为定义一个变体呢？

```ocaml
type order = LT | EQ | GT
val compare : t -> t -> order
```

<!--
Alas, historically many languages have used comparison functions with similar
specifications, such as the C standard library's [`strcmp` function][strcmp].
-->

遗憾的是，历史上许多语言都采用了具有类似规约的比较函数，
例如 C 标准库的 [`strcmp` 函数][strcmp]。

[strcmp]: http://www.gnu.org/software/libc/manual/html_node/String_002fArray-Comparison.html
````

<!--
The output of `Map.Make` supports all the usual operations we would expect from
a dictionary:
-->

`Map.Make` 的输出支持我们期望字典具备的所有常规操作：

```ocaml
module type S = sig
  type key
  type 'a t
  val empty: 'a t
  val mem: key -> 'a t -> bool
  val add: key -> 'a -> 'a t -> 'a t
  val find: key -> 'a t -> 'a
  ...
end
```

<!--
The type variable `'a` is the type of values in the map.  So any particular
map module created by `Map.Make` can handle only one type of key, but is not
restricted to any particular type of value.
-->

类型变量 `'a` 是映射中值的类型。因此，由 `Map.Make` 创建的任何特定映射模块
只能处理一种类型的键，但不限制值的类型。

<!--
### An Example Map
-->

### 一个映射示例

<!--
Here's an example of using the `Map.Make` functor:
-->

下面是使用 `Map.Make` 函子的一个例子：

```{code-cell} ocaml
:tags: ["hide-output"]
module IntMap = Map.Make(Int)
```

<!--
If you show that output, you'll see the long module type of `IntMap`. The `Int`
module is part of the standard library. Conveniently, it already defines the two
items required by `OrderedType`, which are `t` and `compare`, with appropriate
behaviors. The standard library also already defines modules for the other
primitive types (`String`, etc.) that make it convenient to use any primitive
type as a key.
-->

如果你展开输出，就会看到 `IntMap` 很长的模块类型。`Int` 模块是标准库的一部分。
方便的是，它已经定义了 `OrderedType` 所要求的两个项——`t` 和 `compare`，并且行为恰当。
标准库也已经为其他基本类型（`String` 等）定义了相应的模块，
使得将任何基本类型用作键都非常方便。

<!--
Now let's try out that map by mapping an `int` to a `string`:
-->

现在让我们试用一下这个映射，将 `int` 映射到 `string`：

```{code-cell} ocaml
open IntMap;;
let m1 = add 1 "one" empty
```
```{code-cell} ocaml
find 1 m1
```
```{code-cell} ocaml
mem 42 m1
```
```{code-cell} ocaml
:tags: ["raises-exception"]
find 42 m1
```
```{code-cell} ocaml
bindings m1
```

<!--
The same `IntMap` module allows us to map an `int` to a `float`:
-->

同一个 `IntMap` 模块也允许我们将 `int` 映射到 `float`：

```{code-cell} ocaml
let m2 = add 1 1. empty
```
```{code-cell} ocaml
bindings m2
```

<!--
But the keys must be `int`, not any other type:
-->

但键必须是 `int`，不能是任何其他类型：

```{code-cell} ocaml
:tags: ["raises-exception"]
let m3 = add true "one" empty
```

<!--
That's because the `IntMap` module was specifically created for keys that are
integers and ordered accordingly. Again, order is crucial, because the
underlying data structure is a binary search tree, which requires key
comparisons to figure out where in the tree to store a key. You can even see
that in the [standard library source code (v4.12)][mapv412], of which the
following is a lightly-edited extract:
-->

这是因为 `IntMap` 模块是专门为整数键及其相应顺序而创建的。
再次强调，顺序至关重要，因为底层数据结构是二叉搜索树，需要通过比较键来确定在树的何处存储该键。
你甚至可以在[标准库源代码（v4.12）][mapv412]中看到这一点，下面是略作编辑的节选：

[mapv412]: https://github.com/ocaml/ocaml/blob/4.12/stdlib/map.ml

```ocaml
module Make (Ord : OrderedType) = struct
  type key = Ord.t

  type 'a t =
    | Empty
    | Node of {l : 'a t; v : key; d : 'a; r : 'a t; h : int}
      (** Left subtree, key, value/data, right subtree, height of node. *)

  let empty = Empty

  let rec mem x = function
    | Empty -> false
    | Node {l, v, r} ->
        let c = Ord.compare x v in
        c = 0 || mem x (if c < 0 then l else r)
  ...
end
```

<!--
The `key` type is defined to be a synonym for the type `t` inside `Ord`, so
`key` values are comparable using `Ord.compare`.  The `mem` function uses
that to compare keys and decide whether to recurse on the left subtree or right
subtree.
-->

`key` 类型被定义为 `Ord` 内部类型 `t` 的同义词，因此 `key` 值可以使用 `Ord.compare` 进行比较。
`mem` 函数利用它来比较键，并决定是递归进入左子树还是右子树。

<!--
Note how the implementor of `Map` had a tricky problem to solve: balanced binary
search trees require a way to compare keys, but the implementor can't know in
advance all the different types of keys that a client of the data structure will
want to use. And each type of key might need its own comparison function.
Although `Stdlib.compare` *can* be used to compare any two values of the same
type, the result it returns isn't necessarily what a client will want. For
example, it's not guaranteed to sort names in the way we wanted above.
-->

请注意 `Map` 的实现者面临一个棘手的问题：平衡二叉搜索树需要一种比较键的方法，
但实现者无法预先知道数据结构的客户端会想使用哪些不同类型的键。
而且每种键类型可能都需要自己的比较函数。
尽管 `Stdlib.compare` **可以**用来比较任意两个相同类型的值，
但它返回的结果未必是客户端想要的。例如，它无法保证按我们上面期望的方式对姓名排序。

<!--
So the implementor of `Map` used a functor to solve their problem. They
parameterized on a module that bundles together the type of keys with a function
that can be used to compare them. It's the client's responsibility to implement
that module.
-->

因此，`Map` 的实现者使用函子解决了这个问题。
他们以一个将键的类型和比较函数打包在一起的模块作为参数。
实现该模块则是客户端的责任。

<!--
The Java Collections Framework solves a similar problem in the `TreeMap` class,
which has a [constructor that takes a Comparator][treemapcomparator]. There, the
client has the responsibility of implementing a class for comparisons, rather
than a structure. Though the language features are different, the idea is the
same.
-->

Java 集合框架在 `TreeMap` 类中解决了类似的问题，它有一个[接收 `Comparator` 的构造函数][treemapcomparator]。
在那里，客户端负责实现一个用于比较的类，而非一个结构。
尽管语言特性不同，但思想是一致的。

[treemapcomparator]: https://docs.oracle.com/javase/8/docs/api/java/util/TreeMap.html#TreeMap-java.util.Comparator-

<!--
### Maps with Custom Key Types
-->

### 使用自定义键类型的映射

<!--
When the type of a key becomes complicated, we might want to write our own
custom comparison function. For example, suppose we want a map in which keys are
records representing names, and in which names are sorted alphabetically by last
name then by first name. In the code below, we provide a module `Name` that can
compare records that way:
-->

当键的类型变得复杂时，我们可能希望编写自己的自定义比较函数。
例如，假设我们想要一个映射，其键是表示姓名的记录体，
并且姓名按姓氏的字母顺序排序，姓氏相同时再按名字排序。
在下面的代码中，我们提供了一个可以按这种方式比较记录体的 `Name` 模块：

```{code-cell} ocaml
type name = {first : string; last : string}

module Name = struct
  type t = name
  let compare { first = first1; last = last1 } { first = first2; last = last2 }
      =
    match String.compare last1 last2 with
    | 0 -> String.compare first1 first2
    | c -> c
end
```

<!--
The `Name` module can be used as input to `Map.Make` because it satisfies the
`Map.OrderedType` signature:
-->

由于 `Name` 模块满足 `Map.OrderedType` 签名，它可以作为 `Map.Make` 的输入：

```{code-cell} ocaml
:tags: ["hide-output"]
module NameMap = Map.Make (Name)
```

<!--
Now we could use that map to associate names with birth years:
-->

现在我们可以使用该映射将姓名与出生年份关联起来：

```{code-cell} ocaml
let k1 = {last = "Kardashian"; first = "Kourtney"}
let k2 = {last = "Kardashian"; first = "Kimberly"}
let k3 = {last = "Kardashian"; first = "Khloe"}

let nm =
  NameMap.(empty |> add k1 1979 |> add k2 1980 |> add k3 1984)

let lst = NameMap.bindings nm
```

<!--
Note how the order of keys in that list is not the same as the order in which we
added them. The list is sorted according to the `Name.compare` function we
wrote. Several of the other functions in the `Map.S` signature will also process
map bindings in that sorted order&mdash;for example, `map`, `fold`, and `iter`.
-->

请注意该列表中键的顺序与我们添加它们的顺序并不相同。
该列表是按照我们编写的 `Name.compare` 函数排序的。
`Map.S` 签名中的其他几个函数也会按这种排序后的顺序处理映射绑定——例如 `map`、`fold` 和 `iter`。

<!--
### How `Map` Uses Module Type Constraints
-->

### `Map` 如何使用模块类型约束

<!--
In the standard library's `map.mli` interface, the specification for
`Map.Make` is:
-->

在标准库的 `map.mli` 接口中，`Map.Make` 的规约是：

```ocaml
module Make (Ord : OrderedType) : S with type key = Ord.t
```

<!--
The `with` constraint there is crucial. Recall that type constraints specialize
a module type. Here, `S with type key = Ord.t` specializes `S` to expose the
equality of `S.key` and `Ord.t`. In other words, the type of keys is the ordered
type.
-->

这里的 `with` 约束至关重要。回想一下，类型约束用于特化模块类型。
在这里，`S with type key = Ord.t` 特化了 `S`，暴露了 `S.key` 和 `Ord.t` 的相等性。
换句话说，键的类型就是该有序类型。

<!--
You can see the effect of that sharing constraint by looking at the module type
of our `IntMap` example from before. The sharing constraint is what caused the
`= Int.t` to be present:
-->

通过查看我们之前 `IntMap` 示例的模块类型，可以看到这一共享约束的效果。
正是共享约束使得 `= Int.t` 出现在其中：

```ocaml
module IntMap : sig
  type key = Int.t
  ...
end
```

<!--
And the `Int` module contains this line:
-->

而 `Int` 模块包含这一行：

```ocaml
type t = int
```

<!--
So `IntMap.key = Int.t = int`, which is exactly why we're allowed to pass
an `int` to the `add` and `mem` functions of `IntMap`.
-->

因此 `IntMap.key = Int.t = int`，这正是我们能够将 `int` 传递给 `IntMap` 的 `add` 和 `mem` 函数的原因。

<!--
Without the type constraint, type `key` would have remained abstract. We can
simulate that by adding a module type annotation of `Map.S`, thereby
resealing the module at that type without exposing the equality:
-->

如果没有类型约束，类型 `key` 将保持抽象。
我们可以通过添加 `Map.S` 模块类型标注来模拟这一点，
从而在不暴露相等性的情况下重新将该模块密封在该类型下：

```{code-cell} ocaml
module UnusableMap = (IntMap : Map.S);;
```

<!--
Now it's impossible to add a binding to the map:
-->

现在就无法向该映射添加绑定了：

```{code-cell} ocaml
:tags: ["raises-exception"]
let m = UnusableMap.(empty |> add 0 "zero")
```

<!--
This kind of use case is why module type constraints are quite important in
effective programming with the OCaml module system. Often it is necessary to
specialize the output type of a functor to show a relationship between a type in
it and a type in one of the functor's inputs. Thinking through exactly what
constraint is necessary can be challenging, though!
-->

正是这类用例使得模块类型约束在高效使用 OCaml 模块系统编程时显得尤为重要。
我们经常需要特化函子的输出类型，以表明其中的某个类型与函子某个输入中的类型之间的关系。
不过，想清楚究竟需要什么样的约束有时颇具挑战性！

<!--
## Using Functors
-->

## 使用函子

<!--
With `Map` we saw one use case for functors: producing a data structure that was
parameterized on a client-provided ordering. Here are two more use cases.
-->

在 `Map` 中我们看到了函子的一个用例：生成基于客户端所提供顺序的参数化数据结构。
下面再看另外两个用例。

<!--
### Test Suites
-->

### 测试套件

<!--
Here are two implementations of a stack:
-->

下面是栈的两种实现：

```{code-cell} ocaml
:tags: ["hide-output"]
exception Empty

module type Stack = sig
  type 'a t
  val empty : 'a t
  val push : 'a -> 'a t -> 'a t
  val peek : 'a t -> 'a
  val pop : 'a t -> 'a t
end

module ListStack = struct
  type 'a t = 'a list
  let empty = []
  let push = List.cons
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
end

module VariantStack = struct
  type 'a t = E | S of 'a * 'a t
  let empty = E
  let push x s = S (x, s)
  let peek = function E -> raise Empty | S (x, _) -> x
  let pop = function E -> raise Empty | S (_, s) -> s
end
```

<!--
Suppose we wanted to write an OUnit test for `ListStack`:
-->

假设我们想为 `ListStack` 编写一个 OUnit 测试：

```{code-cell} ocaml
:tags: ["remove-cell"]
#use "topfind";;
#require "ounit2";;
open OUnit2;;
```

```{code-cell} ocaml
:tags: ["remove-output"]
let test = "peek (push x empty) = x" >:: fun _ ->
  assert_equal 1 ListStack.(empty |> push 1 |> peek)
```

<!--
Unfortunately, to test a `VariantStack`, we'd have to duplicate that code:
-->

遗憾的是，为了测试 `VariantStack`，我们不得不复制那段代码：

```{code-cell} ocaml
:tags: ["remove-output"]
let test' = "peek (push x empty) = x" >:: fun _ ->
  assert_equal 1 VariantStack.(empty |> push 1 |> peek)
```

<!--
And if we had other stack implementations, we'd have to duplicate the test for
them, too. That's not so horrible to contemplate if it's just one test case for
a couple implementations, but if it's hundreds of tests for even a couple
implementations, that's just too much duplication to be good software
engineering.
-->

如果还有其他栈实现，我们也必须为它们复制这份测试。
如果只是针对几个实现的单个测试用例，这看起来还不算太糟糕；
但即便只有几个实现，如果有成百上千个测试，这样的重复就太多了，绝非良好的软件工程实践。

<!--
Functors offer a better solution. We can write a functor that is parameterized
on the stack implementation, and produces the test for that implementation:
-->

函子提供了更好的解决方案。我们可以编写一个以栈实现为参数的函子，
为该实现生成测试：

```{code-cell} ocaml
:tags: ["remove-output"]
module StackTester (S : Stack) = struct
  let tests = [
    "peek (push x empty) = x" >:: fun _ ->
      assert_equal 1 S.(empty |> push 1 |> peek)
  ]
end

module ListStackTester = StackTester (ListStack)
module VariantStackTester = StackTester (VariantStack)

let all_tests = List.flatten [
  ListStackTester.tests;
  VariantStackTester.tests
]
```

<!--
Now whenever we invent a new test we add it to `StackTester`, and it
automatically gets run on both stack implementations. Nice!
-->

现在每当我们编写一个新测试时，只需将其添加到 `StackTester` 中，
它就会自动在两种栈实现上运行。太棒了！

<!--
There is still some objectionable code duplication, though, in that we
have to write two lines of code per implementation.  We can eliminate
that duplication through the use of first-class modules:
-->

不过，这里仍然存在一些令人不快的代码重复，因为每个实现都需要写两行代码。
我们可以通过使用一等模块来消除这种重复：

```{code-cell} ocaml
:tags: ["remove-output"]
let stacks = [ (module ListStack : Stack); (module VariantStack) ]

let all_tests =
  let tests m =
    let module S = (val m : Stack) in
    let module T = StackTester (S) in
    T.tests
  in
  let open List in
  stacks |> map tests |> flatten
```

<!--
Now it suffices just to add the newest stack implementation to the `stacks`
list. Nicer!
-->

现在只需把最新的栈实现添加到 `stacks` 列表中就足够了。更棒了！

<!--
### Extending Multiple Modules
-->

### 扩展多个模块

<!--
Earlier, we tried to add a function `of_list` to both `ListSet` and
`UniqListSet` without having any duplicated code, but we didn't totally succeed.
Now let's really do it right.
-->

前面，我们曾试图在不产生任何重复代码的情况下向 `ListSet` 和 `UniqListSet`
同时添加 `of_list` 函数，但没有完全成功。现在让我们真正把它做好。

<!--
The problem we had earlier was that we needed to parameterize the implementation
of `of_list` on the `add` function and `empty` value in the set module. We can
accomplish that parameterization with a functor:
-->

我们之前遇到的问题是，需要将 `of_list` 的实现根据集合模块中的 `add` 函数和 `empty` 值进行参数化。
我们可以用函子来实现这种参数化：

```{code-cell} ocaml
:tags: ["remove-output"]
module type Set = sig
  type 'a t
  val empty : 'a t
  val mem : 'a -> 'a t -> bool
  val add : 'a -> 'a t -> 'a t
  val elements : 'a t -> 'a list
end

module SetOfList (S : Set) = struct
  let of_list lst = List.fold_right S.add lst S.empty
end
```

<!--
Notice how the functor, in its body, uses `S.add`. It takes the implementation
of `add` from `S` and uses it to implement `of_list` (and the same for `empty`),
thus solving the exact problem we had before when we tried to use includes.
-->

请注意函子在其主体中是如何使用 `S.add` 的。它从 `S` 中取得 `add` 的实现
并用它来实现 `of_list`（对 `empty` 亦然），从而正好解决了我们之前尝试使用包含时遇到的问题。

<!--
When we apply `SetOfList` to our set implementations, we get modules
containing an `of_list` function for each implementation:
-->

当我们将 `SetOfList` 应用于我们的集合实现时，会为每个实现得到一个包含 `of_list` 函数的模块：

```{code-cell} ocaml
:tags: ["remove-output"]
module ListSet : Set = struct
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add = List.cons
  let elements s = List.sort_uniq Stdlib.compare s
end

module UniqListSet : Set = struct
  (** All values in the list must be unique. *)
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add x s = if mem x s then s else x :: s
  let elements = Fun.id
end
```

```{code-cell} ocaml
module OfList = SetOfList (ListSet)
module UniqOfList = SetOfList (UniqListSet)
```

<!--
The functor has enabled the code reuse we couldn't get before: we now can
implement a single `of_list` function and from it derive implementations for two
different sets.
-->

函子实现了我们之前无法获得的代码复用：现在我们只需实现一个 `of_list` 函数，
就能从中派生出两种不同集合的实现。

<!--
But that's the **only** function those two modules contain. Really what we want
is a full set implementation that also contains the `of_list` function. We can
get that by combining includes with functors:
-->

但那是这两个模块包含的**唯一**函数。我们真正想要的是一个完整的集合实现，
同时包含 `of_list` 函数。通过将包含与函子结合起来，我们就能做到这一点：

```{code-cell} ocaml
module SetWithOfList (S : Set) = struct
  include S
  let of_list lst = List.fold_right S.add lst S.empty
end
```

<!--
That functor takes a set as input, and produces a module that contains
everything from that set (because of the `include`) as well as a new function
`of_list`.
-->

该函子接收一个集合作为输入，并生成一个模块，该模块（因为 `include`）
包含该集合的所有内容，以及一个新函数 `of_list`。

<!--
When we apply the functor, we get a very nice set module:
-->

应用该函子后，我们得到了一个非常漂亮的集合模块：

```{code-cell} ocaml
module SetL = SetWithOfList (ListSet)
module UniqSetL = SetWithOfList (UniqListSet)
```

<!--
Notice how the output structure records the fact that its type `t` is the same
type as the type `t` in its input structure. They share it because of the
`include`.
-->

请注意输出结构记录了这样一个事实：它的类型 `t` 与其输入结构中的类型 `t` 是同一个类型。
它们因为 `include` 而共享该类型。

<!--
Stepping back, what we just did bears more than a passing resemblance to class
extension in Java. We created a base module and extended its functionality with
new code while preserving its old functionality. But whereas class extension
necessitates that the newly extended class is a subtype of the old, and that it
still has all the old functionality, OCaml functors are more fine-grained in
what they can accomplish. We can choose whether they include the old
functionality. And no subtyping relationships are necessarily involved.
Moreover, the functor we wrote can be used to extend **any** set implementation
with `of_list`, whereas class extension applies to just a **single** base class.
There are ways of achieving something similar in object-oriented languages with
*mixins*, which enable a class to re-use functionality from other classes
without necessitating the complication of multiple inheritance.
-->

退一步看，我们刚才所做的与 Java 中的类扩展有着相当的相似之处。
我们创建了一个基础模块，在保留其原有功能的同时用新代码扩展了它的功能。
但类扩展要求新扩展的类必须是旧类的子类型，并且仍然保留所有旧功能；
而 OCaml 函子在所能实现的效果上更加细粒度。我们可以选择是否包含旧功能，
而且不一定涉及任何子类型关系。此外，我们编写的函子可以用来为**任意**集合实现扩展 `of_list`，
而类扩展只适用于**单个**基类。
在面向对象语言中，可以通过【混入|Mixin】实现类似的效果，
它允许一个类复用其他类的功能，而不必引入多重继承的复杂性。
