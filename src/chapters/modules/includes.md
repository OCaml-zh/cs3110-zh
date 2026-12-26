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
# Includes
-->

# 包含

{{ video_embed | replace("%%VID%%", "SmG3ChuOLpQ")}}

<!--
Copying and pasting code is almost always a bad idea. Duplication of code causes
duplication and proliferation of errors. So why are we so prone to making this
mistake? Maybe because it always seems like the easier option &mdash; easier and
quicker than applying the Abstraction Principle as we should to factor out
common code.
-->

复制粘贴代码几乎总是个坏主意。代码重复会导致错误的重复和蔓延。
那么为什么我们还是如此容易犯这个错误呢？
也许因为它总是看起来像更省事的选择——比我们本应遵循抽象原则去提取公共代码更简单、更快捷。

<!--
The OCaml module system provides a neat feature called *includes* that is like a
principled copy-and-paste that is quick and easy to use, but avoids actual
duplication. It can be used to solve some of the same problems as *inheritance*
in object-oriented languages.
-->

OCaml 模块系统提供了一个精巧的特性，称为【包含|Include】，
它就像一种有原则的复制粘贴，既快捷易用，又避免了真正的代码重复。
它可以用来解决面向对象语言中【继承|Inheritance】所解决的部分同类问题。

<!--
Let's start with an example. Recall this implementation of sets as lists:
-->

让我们从一个例子开始。回想一下这个用列表实现集合的例子：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Set = sig
  type 'a t
  val empty : 'a t
  val mem : 'a -> 'a t -> bool
  val add : 'a -> 'a t -> 'a t
  val elements : 'a t -> 'a list
end

module ListSet : Set = struct
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add = List.cons
  let elements s = List.sort_uniq Stdlib.compare s
end
```

<!--
Suppose we wanted to add a function `of_list : 'a list -> 'a t` that could
construct a set out of a list. If we had access to the source code of both
`ListSet` and `Set`, and if we were permitted to modify it, this wouldn't be
hard. But what if they were third-party libraries for which we didn't have
source code?
-->

假设我们想添加一个函数 `of_list : 'a list -> 'a t`，用于从列表构造集合。
如果我们能够访问 `ListSet` 和 `Set` 的源代码并且被允许修改它们，这并不难。
但如果它们是没有源代码的第三方库呢？

<!--
In Java, we might use inheritance to solve this problem:
-->

在 Java 中，我们可能会用继承来解决这个问题：

```java
interface Set<T> { ... }
class ListSet<T> implements Set<T> { ... }
class ListSetExtended<T> extends ListSet<T> {
  Set<T> ofList(List<T> lst) { ... }
}
```

<!--
That helps us to reuse code, because the subclass inherits all the methods of
its superclass.
-->

这有助于我们复用代码，因为子类继承了其父类的所有方法。

<!--
OCaml *includes* are similar. They enable a module to include all the items
defined by another module, or a module type to include all the specifications of
another module type.
-->

OCaml 的【包含|Include】与此类似。它允许一个模块包含另一个模块定义的所有项，
或者允许一个模块类型包含另一个模块类型的所有规约。

<!--
Here's how we can use includes to solve the problem of adding `of_list` to
`ListSet`:
-->

下面展示了如何使用包含来解决向 `ListSet` 添加 `of_list` 的问题：

```{code-cell} ocaml
module ListSetExtended = struct
  include ListSet
  let of_list lst = List.fold_right add lst empty
end
```

<!--
This code says that `ListSetExtended` is a module that includes all the
definitions of the `ListSet` module, as well as a definition of `of_list`. We
don't have to know the source code implementing `ListSet` to make this happen.
-->

这段代码表明 `ListSetExtended` 是一个模块，它包含了 `ListSet` 模块的所有定义，
以及一个 `of_list` 的定义。要做到这一点，我们并不需要知道实现 `ListSet` 的源代码。

```{note}
<!--
You might wonder why we can't simply implement `of_list` as the identity
function. See the section below on encapsulation for the answer.
-->

你可能会好奇，为什么不能直接把 `of_list` 实现为恒等函数。
请参阅下面关于封装的一节以寻找答案。
```

<!--
## Semantics of Includes
-->

## 包含的语义

<!--
Includes can be used inside of structures and signatures. When we include inside
a signature, we must be including another signature. And when we include inside
a structure, we must be including another structure.
-->

包含既可以在结构内部使用，也可以在签名内部使用。
当我们在签名内部使用时，包含的必须是另一个签名。
而当我们在结构内部使用时，包含的必须是另一个结构。

<!--
**Including a structure** is effectively just syntactic sugar for writing a
local definition for each name defined in the module. Writing `include ListSet`
as we did above, for example, has an effect similar to writing the following:
-->

**包含一个结构**本质上只是为该模块中定义的每个名称编写局部定义的语法糖。
例如，像上面那样写 `include ListSet`，效果类似于编写以下代码：

```{code-cell} ocaml
module ListSetExtended = struct
  (* BEGIN all the includes *)
  type 'a t = 'a ListSet.t
  let empty = ListSet.empty
  let mem = ListSet.mem
  let add = ListSet.add
  let elements = ListSet.elements
  (* END all the includes *)
  let of_list lst = List.fold_right add lst empty
end
```

<!--
None of that is actually copying the source code of `ListSet`. Rather, the
`include` just creates a new definition in `ListSetExtended` with the same name
as each definition in `ListSet`. But if the set of names defined inside
`ListSet` ever changed, the `include` would reflect that change, whereas a
copy-paste job would not.
-->

这些做法并没有真正复制 `ListSet` 的源代码。相反，`include` 只是在 `ListSetExtended` 中
为 `ListSet` 里的每个定义创建一个同名的新定义。但如果 `ListSet` 内部定义的名称集合日后发生变化，
`include` 会自动反映这一变化，而复制粘贴则不会。

<!--
**Including a signature** is much the same. For example, we could write:
-->

**包含一个签名**也大同小异。例如，我们可以这样写：

```{code-cell} ocaml
module type SetExtended = sig
  include Set
  val of_list : 'a list -> 'a t
end
```

<!--
Which would have an effect similar to writing the following:
-->

其效果类似于编写以下内容：

```{code-cell} ocaml
module type SetExtended = sig
  (* BEGIN all the includes *)
  type 'a t
  val empty : 'a t
  val mem : 'a -> 'a t -> bool
  val add : 'a -> 'a t -> 'a t
  val elements  : 'a t -> 'a list
  (* END all the includes *)
  val of_list : 'a list -> 'a t
end
```

<!--
That module type would be suitable for `ListSetExtended`:
-->

这个模块类型就非常适合 `ListSetExtended`：

```{code-cell} ocaml
module ListSetExtended : SetExtended = struct
  include ListSet
  let of_list lst = List.fold_right add lst empty
end
```

<!--
## Encapsulation and Includes
-->

## 封装与包含

<!--
We mentioned above that you might wonder why we didn't write this simpler
definition of `of_list`:
-->

前面我们提到，你可能会好奇为什么我们不把 `of_list` 写成下面这个更简单的定义：

```{code-cell} ocaml
:tags: ["raises-exception"]
module ListSetExtended : SetExtended = struct
  include ListSet
  let of_list lst = lst
end
```

<!--
Check out that error message.  It looks like `of_list` doesn't have the right
type.  What if we try adding some type annotations?
-->

看看这条错误信息。看起来 `of_list` 的类型不对。
如果我们试着加上一些类型标注呢？

```{code-cell} ocaml
:tags: ["raises-exception"]
module ListSetExtended : SetExtended = struct
  include ListSet
  let of_list (lst : 'a list) : 'a t = lst
end
```

<!--
Ah, now the problem is clearer: in the body of `of_list`, the equality of `'a t`
and `'a list` isn't known. In `ListSetExtended`, we do know that
`'a t = 'a ListSet.t`, because that's what the `include` gave us. But the fact
that `'a ListSet.t = 'a list` was hidden when `ListSet` was sealed at module
type `Set`. So, includes must obey encapsulation, just like the rest of the
module system.
-->

啊，现在问题更清楚了：在 `of_list` 的函数体中，`'a t` 和 `'a list` 相等这一事实是未知的。
在 `ListSetExtended` 中，我们确实知道 `'a t = 'a ListSet.t`，因为那是 `include` 给我们的。
但 `'a ListSet.t = 'a list` 这一事实在 `ListSet` 被模块类型 `Set` 密封时已经被隐藏了。
因此，与模块系统的其他部分一样，包含也必须遵守封装原则。

<!--
One workaround is to rewrite the definitions as follows:
-->

一种变通方法是按如下方式改写这些定义：

```{code-cell} ocaml
module ListSetImpl = struct
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add = List.cons
  let elements s = List.sort_uniq Stdlib.compare s
end

module ListSet : Set = ListSetImpl

module type SetExtended = sig
  include Set
  val of_list : 'a list -> 'a t
end

module ListSetExtendedImpl = struct
  include ListSetImpl
  let of_list lst = lst
end

module ListSetExtended : SetExtended = ListSetExtendedImpl
```

<!--
The important change is that `ListSetImpl` is not sealed, so its type `'a t` is
not abstract. When we include it in `ListSetExtended`, we can therefore exploit
the fact that it's a synonym for `'a list`.
-->

关键的改动在于 `ListSetImpl` 没有被密封，因此它的类型 `'a t` 不是抽象的。
当我们在 `ListSetExtended` 中包含它时，就可以利用它是 `'a list` 的同义词这一事实。

<!--
What we just did is effectively the same as what Java does to handle the
visibility modifiers `public`, `private`, etc. The "private version" of a class
is like the `Impl` version above: anyone who can see that version gets to see
all the exposed items (fields in Java, types in OCaml), without any
encapsulation. The "public version" of a class is like the sealed version above:
anyone who can see that version is forced to treat the items as abstract, hence
encapsulated.
-->

我们刚才所做的，本质上与 Java 处理 `public`、`private` 等可见性修饰符的方式相同。
类的「私有版本」就像上面的 `Impl` 版本：任何能看到该版本的人都能看到所有暴露出来的项
（Java 中的字段，OCaml 中的类型），没有任何封装。
类的「公有版本」则像上面的密封版本：任何能看到该版本的人都被迫将这些项视为抽象的，从而实现了封装。

<!--
With that technique, if we want to provide a new implementation of one of the
included functions we *could* do that too:
-->

使用这种技术，如果我们想为某个被包含的函数提供一个新实现，我们也**可以**做到：

```{code-cell} ocaml
module ListSetExtendedImpl = struct
  include ListSetImpl
  let of_list lst = List.fold_right add lst empty
  let rec elements = function
    | [] -> []
    | h :: t -> if mem h t then elements t else h :: elements t
end
```

<!--
But that's a bad idea. First, it's actually a quadratic implementation of
`elements` instead of linearithmic. Second, it does not *replace* the original
implementation of `elements`. Remember the semantics of modules: all definitions
are evaluated from top to bottom, in order. So the new definition of `elements`
above won't come into use until the very end of evaluation. If any earlier
functions had happened to use `elements` as a helper, they would use the
original linearithmic version, not the new quadratic version.
-->

但这是个坏主意。首先，这实际上是一个平方时间而非线性对数时间的 `elements` 实现。
其次，它并没有**替换**原本的 `elements` 实现。请记住模块的语义：
所有定义都是从上到下按顺序求值的。因此上面新的 `elements` 定义直到求值的最后才开始生效。
如果之前有任何函数恰好将 `elements` 用作辅助函数，它们使用的仍会是原来的线性对数版本，
而非新的平方时间版本。

```{warning}
<!--
This differs from what you might expect from Java, which uses a language feature
called [dynamic dispatch][dd] to figure out which method implementation to
invoke. Dynamic dispatch is arguably *the* defining feature of object-oriented
languages. OCaml functions are not methods, and they do not use dynamic
dispatch.
-->

这与你在 Java 中可能期望的行为不同，Java 使用一种称为[动态分派][dd]的语言特性
来决定调用哪个方法实现。动态分派可以说是面向对象语言**最核心的**标志性特性。
OCaml 的函数不是方法，它们不使用动态分派。
```

[dd]: https://en.wikipedia.org/wiki/Dynamic_dispatch

<!--
## Include vs. Open
-->

## Include 与 Open 的对比

{{ video_embed | replace("%%VID%%", "P1-gLiagAK4")}}

<!--
The `include` and `open` statements are quite similar, but they have
a subtly different effect on a structure.  Consider this code:
-->

`include` 和 `open` 语句非常相似，但它们对结构产生的影响有着微妙的差别。
考虑以下代码：

```{code-cell} ocaml
module M = struct
  let x = 0
end

module N = struct
  include M
  let y = x + 1
end

module O = struct
  open M
  let y = x + 1
end
```

<!--
Look closely at the values contained in each structure. `N` has both an `x` and
`y`, whereas `O` has only a `y`. The reason is that `include M` causes all the
definitions of `M` to also be included in `N`, so the definition of `x` from `M`
is present in `N`. But `open M` only made those definitions available in the
*scope* of `O`; it doesn't actually make them part of the *structure*. So `O`
does not contain a definition of `x`, even though `x` is in scope during the
evaluation of `O`'s definition of `y`.
-->

仔细观察每个结构中所包含的值。`N` 同时拥有 `x` 和 `y`，而 `O` 只有 `y`。
原因在于 `include M` 会使 `M` 中的所有定义也一并被包含进 `N`，
因此来自 `M` 的 `x` 的定义也存在于 `N` 中。
但 `open M` 只是让这些定义在 `O` 的**作用域**内可用；它实际上并没有让它们成为**结构**的一部分。
因此，尽管在求值 `O` 中 `y` 的定义时 `x` 处于作用域内，`O` 本身并不包含 `x` 的定义。

<!--
A metaphor for understanding this difference might be: `open M` imports
definitions from `M` and makes them available for local consumption, but they
aren't exported to the outside world. Whereas `include M` imports definitions
from `M`, makes them available for local consumption, and additionally exports
them to the outside world.
-->

理解这种区别的一个比喻是：`open M` 从 `M` 导入定义并使其可供本地使用，
但不会将它们导出到外部世界。而 `include M` 从 `M` 导入定义，使其可供本地使用，
并且还会将它们导出到外部世界。

<!--
## Including Code in Multiple Modules
-->

## 在多个模块中包含代码

<!--
Recall that we also had an implementation of sets that made sure every element
of the underlying list was unique:
-->

回想一下，我们还有另一个集合实现，它确保底层列表中的每个元素都是唯一的：

```{code-cell} ocaml
module UniqListSet : Set = struct
  (** All values in the list must be unique. *)
  type 'a t = 'a list
  let empty = []
  let mem = List.mem
  let add x s = if mem x s then s else x :: s
  let elements = Fun.id
end
```

<!--
Suppose we wanted to add `of_list` to that module too. One possibility would be to
copy and paste that function from `ListSet` into `UniqListSet`. But that's poor
software engineering. So let's rule that out right away as a non-solution.
-->

假设我们也想把 `of_list` 添加到那个模块中。一种可能是把该函数从 `ListSet` 复制粘贴到 `UniqListSet`。
但那是糟糕的软件工程实践，所以我们立刻将其排除，不予考虑。

<!--
Instead, suppose we try to define the function outside of either module:
-->

相反，假设我们试着在两个模块之外定义该函数：

```{code-cell} ocaml
:tags: ["raises-exception"]
let of_list lst = List.fold_right add lst empty
```

<!--
The problem is we either need to choose which module's `add` and `empty` we
want. But as soon as we do, the function becomes useful only with that one
module:
-->

问题在于我们必须选择要使用哪个模块的 `add` 和 `empty`。
但只要我们做出选择，该函数就只对那一个模块有用了：

```{code-cell} ocaml
let of_list lst = List.fold_right ListSet.add lst ListSet.empty
```

<!--
We could make `add` and `empty` be parameters instead:
-->

我们可以改为将 `add` 和 `empty` 作为参数：

```{code-cell} ocaml
let of_list' add empty lst = List.fold_right add lst empty

let of_list lst = of_list' ListSet.add ListSet.empty lst
let of_list_uniq lst = of_list' UniqListSet.add UniqListSet.empty lst
```

<!--
But this is annoying in a couple of ways. First, we have to remember which
function name to call, whereas all the other operations that are part of those
modules have the same name, regardless of which module they're in. Second, the
`of_list` functions live outside either module, so clients who open one of the
modules won't automatically get the ability to name those functions.
-->

但这在两个方面令人烦恼。首先，我们必须记住该调用哪个函数名，
而属于这些模块的所有其他操作无论在哪个模块中都具有相同的名称。
其次，这些 `of_list` 函数位于两个模块之外，因此打开其中一个模块的客户端
不会自动获得直接引用这些函数的能力。

<!--
Let's try to use includes to solve this problem. First, we write a module that
contains the parameterized implementation:
-->

让我们尝试用包含来解决这个问题。首先，我们编写一个包含参数化实现的模块：

```{code-cell} ocaml
module SetOfList = struct
  let of_list' add empty lst = List.fold_right add lst empty
end
```

<!--
Then we include that module to get the helper function:
-->

然后我们包含该模块以获得辅助函数：

```{code-cell} ocaml
module UniqListSetExtended : SetExtended = struct
  include UniqListSet
  include SetOfList
  let of_list lst = of_list' add empty lst
end

module ListSetExtended : SetExtended = struct
  include ListSet
  include SetOfList
  let of_list lst = of_list' add empty lst
end
```

<!--
That works, but we've only partially succeeded in achieving code reuse:

- On the positive side, the code that implements `of_list'` has been factored
  out into a single location and reused in the two structures.

- But on the negative side, we still had to write an implementation of `of_list`
  in both modules. Worse yet, those implementations are identical. So there's
  still code duplication occurring.
-->

这确实行得通，但我们只在一定程度上实现了代码复用：

- 积极的一面是，实现 `of_list'` 的代码被提取到了一个单独的位置，并在两个结构中得到了复用。

- 但消极的一面是，我们仍然必须在两个模块中各自编写 `of_list` 的实现。
  更糟糕的是，这两个实现一模一样。因此仍然存在代码重复。

<!--
Could we do better? Yes. And that leads us to functors, next.
-->

我们能做得更好吗？可以。这就把我们引向了下一节的主题：函子。
