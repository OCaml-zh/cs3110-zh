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
# Encapsulation
-->

# 封装

<!--
One of the main concerns of a module system is to provide *encapsulation*: the
hiding of information about implementation behind an interface. OCaml's module
system makes this possible with a feature we've already seen: the *opacity* that
module type annotations create. One special use of opacity is the declaration of
*abstract types*. We'll study both of those ideas in this section.
-->

模块系统的主要关注点之一是提供【封装|Encapsulation】：将关于实现的信息隐藏在接口之后。
OCaml 的模块系统通过我们已经见过的一个特性实现了这一点：
模块类型标注所带来的【不透明性|Opacity】。
不透明性的一个特殊用途是声明【抽象类型|Abstract Type】。
我们将在本节中学习这两个概念。

<!--
## Opacity
-->

## 不透明性

<!--
When implementing a module, you might sometimes have helper functions that you
don't want to expose to clients of the module.  For example, maybe you're
implementing a math module that provides a tail-recursive factorial function:
-->

在实现模块时，你有时可能会有一些不想暴露给模块客户端的辅助函数。
例如，假设你正在实现一个提供尾递归阶乘函数的数学模块：

```{code-cell} ocaml
module Math = struct
  (** [fact_aux n acc] is [n! * acc]. *)
  let rec fact_aux n acc =
    if n = 0 then acc else fact_aux (n - 1) (n * acc)

  (** [fact n] is [n!]. *)
  let fact n = fact_aux n 1
end
```

<!--
You'd like to make `fact` usable by clients of `Math`, but you'd also like to
keep `fact_aux` hidden. But in the code above, you can see that `fact_aux` is
visible in the signature inferred for `Math`. One way to hide it is simply to
nest `fact_aux`:
-->

你希望让 `Math` 的客户端可以使用 `fact`，但同时又想将 `fact_aux` 隐藏起来。
然而在上面的代码中，你可以看到 `fact_aux` 在为 `Math` 推断出的签名中是可见的。
隐藏它的一种方法是直接将 `fact_aux` 嵌套在函数内部：

```{code-cell} ocaml
module Math = struct
  (** [fact n] is [n!]. *)
  let fact n =
    (** [fact_aux n acc] is [n! * acc]. *)
    let rec fact_aux n acc =
      if n = 0 then acc else fact_aux (n - 1) (n * acc)
    in
    fact_aux n 1
end
```

<!--
Look at the signature, and notice how `fact_aux` is gone. But, that nesting
makes `fact` just a little harder to read. It also means `fact_aux` is not
available for any other functions *inside* `Math` to use. In this case that's
probably fine&mdash;there probably aren't any other functions in `Math` that
need `fact_aux`. But if there were, we couldn't nest `fact_aux`.
-->

看看签名，你会发现 `fact_aux` 不见了。但是，这种嵌套会让 `fact` 稍微难以阅读。
它还意味着 `Math` **内部**的其他函数也无法使用 `fact_aux`。
在这个例子中这可能没什么问题——`Math` 中大概没有其他函数需要 `fact_aux`。
但如果存在这样的函数，我们就不能把 `fact_aux` 嵌套起来了。

<!--
So another way to hide `fact_aux` from clients of `Math`, while still leaving it
available for implementers of `Math`, is to use a module type that exposes only
those names that clients should see:
-->

因此，另一种既能对 `Math` 的客户端隐藏 `fact_aux`，又能让 `Math` 的实现者继续使用它的方法，
是使用一个只暴露客户端应当看到的名称的模块类型：

```{code-cell} ocaml
module type MATH = sig
  (** [fact n] is [n!]. *)
  val fact : int -> int
end

module Math : MATH = struct
  (** [fact_aux n acc] is [n! * acc]. *)
  let rec fact_aux n acc =
    if n = 0 then acc else fact_aux (n - 1) (n * acc)

  let fact n = fact_aux n 1
end
```

<!--
Now since `MATH` does not mention `fact_aux`, the module type annotation
`Math : MATH` causes `fact_aux` to be hidden:
-->

现在，由于 `MATH` 没有提及 `fact_aux`，模块类型标注 `Math : MATH`
使得 `fact_aux` 被隐藏了起来：

```{code-cell} ocaml
:tags: ["raises-exception"]
Math.fact_aux
```

<!--
In that sense, module type annotations are *opaque*: they can prevent visibility
of module items. We say that the module type *seals* the module, making any
components not named in the module type be inaccessible.
-->

从这个意义上说，模块类型标注是【不透明的|Opaque】：它们可以阻止模块项的可见性。
我们称该模块类型【密封|Seal】了该模块，使得任何未在模块类型中命名的组件都无法访问。

```{important}
<!--
Remember that module type annotations are therefore not *only* about checking to
see whether a module defines certain items. The annotations also hide items.
-->

因此请记住，模块类型标注并**不仅仅**用于检查模块是否定义了某些项。
标注还会隐藏项。
```

<!--
What if you did want to just check the definitions, but not hide anything?
Then don't supply the annotation at the time of module definition:
-->

如果你确实只想检查定义，而不隐藏任何东西呢？
那就不要在定义模块时提供标注：

```{code-cell} ocaml
module type MATH = sig
  (** [fact n] is [n!]. *)
  val fact : int -> int
end

module Math = struct
  (** [fact_aux n acc] is [n! * acc]. *)
  let rec fact_aux n acc =
    if n = 0 then acc else fact_aux (n - 1) (n * acc)

  let fact n = fact_aux n 1
end

module MathCheck : MATH = Math
```

<!--
Now `Math.fact_aux` is visible, but `MathCheck.fact_aux` is not:
-->

现在 `Math.fact_aux` 是可见的，而 `MathCheck.fact_aux` 不可见：

```{code-cell} ocaml
Math.fact_aux
```

```{code-cell} ocaml
:tags: ["raises-exception"]
MathCheck.fact_aux
```

<!--
You wouldn't even have to give the "check" module a name since you probably
never intend to access it; you could instead leave it anonymous:
-->

你甚至不必给这个「检查」模块起名字，因为你可能永远不会去访问它；
相反，你可以让它保持匿名：

```{code-cell} ocaml
module _ : MATH = Math
```

<!--
**A Comparison to Visibility Modifiers.** The use of sealing in OCaml is thus
similar to the use of visibility modifiers such as `private` and `public` in
Java. In fact one way to think about Java class definitions is that they
simultaneously define multiple signatures.
-->

**与可见性修饰符的比较。** OCaml 中密封的用法与 Java 中 `private` 和 `public`
等可见性修饰符的用法类似。事实上，理解 Java 类定义的一种方式是：
它们同时定义了多个签名。

<!--
For example, consider this Java class:
-->

例如，考虑这个 Java 类：

```java
class C {
  private int x;
  public int y;
}
```

<!--
An analogy to it in OCaml would be the following modules and types:
-->

它在 OCaml 中的类比将是以下模块和类型：

```{code-cell} ocaml
module type C_PUBLIC = sig
  val y : int
end

module CPrivate = struct
  let x = 0
  let y = 0
end

module C : C_PUBLIC = CPrivate
```

<!--
With those definitions, any code that uses `C` will have access only to the
names exposed in the `C_PUBLIC` module type.
-->

有了这些定义之后，任何使用 `C` 的代码都只能访问在 `C_PUBLIC` 模块类型中暴露的名称。

<!--
That analogy can be extended to the other visibility modifiers, `protected` and
default, as well. Which means that Java classes are effectively defining four
related types, and the compiler is making sure the right type is used at each
place in the code base `C` is named. No wonder it can be challenging to master
visibility in OO languages at first.
-->

这个类比还可以推广到其他可见性修饰符，如 `protected` 和默认可见性。
这意味着 Java 类实际上同时定义了四种相关的类型，
而编译器要确保在代码库中提及 `C` 的每个地方都使用了正确的类型。
难怪初学者一开始掌握面向对象语言中的可见性会颇具挑战性。

<!--
## Abstract Types
-->

## 抽象类型

{{ video_embed | replace("%%VID%%", "vuKBUhMpr-c")}}

<!--
In an earlier section we implemented stacks as lists with the following
module and type:
-->

在前面的一节中，我们用以下模块和类型将栈实现为列表：

```{code-cell} ocaml
:tags: [hide-output]
module type LIST_STACK = sig
  (** [Empty] is raised when an operation cannot be applied
      to an empty stack. *)
  exception Empty

  (** [empty] is the empty stack. *)
  val empty : 'a list

  (** [is_empty s] is whether [s] is empty. *)
  val is_empty : 'a list -> bool

  (** [push x s] pushes [x] onto the top of [s]. *)
  val push : 'a -> 'a list -> 'a list

  (** [peek s] is the top element of [s].
      Raises [Empty] if [s] is empty. *)
  val peek : 'a list -> 'a

  (** [pop s] is all but the top element of [s].
      Raises [Empty] if [s] is empty. *)
  val pop : 'a list -> 'a list
end

module ListStack : LIST_STACK = struct
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push x s = x :: s
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
end
```

<!--
What if we wanted to modify that data structure to add an operation for
the size of the stack?  The easy way would be to implement it using
`List.length`:
-->

如果我们想修改该数据结构，添加一个获取栈大小的操作呢？
最简单的方法是使用 `List.length` 来实现它：

```ocaml
module type LIST_STACK = sig
  ...
  (** [size s] is the number of elements on the stack. *)
  val size : 'a list -> int
end

module ListStack : LIST_STACK = struct
  ...
  let size = List.length
end
```

<!--
That results in a linear-time implementation of `size`. What if we wanted a
faster, constant-time implementation? At the cost of a little space, we could
cache the size of the stack. Let's now represent the stack as a pair, where the
first component of the pair is the same list as before, and the second component
of the pair is the size of the stack:
-->

这样得到的 `size` 是线性时间实现。如果我们想要一个更快的常数时间实现呢？
以少量空间为代价，我们可以缓存栈的大小。
现在让我们将栈表示为一个偶对，其中偶对的第一个分量是与之前相同的列表，
第二个分量是栈的大小：

```{code-cell} ocaml
:tags: ["hide-output"]
module ListStackCachedSize = struct
  exception Empty
  let empty = ([], 0)
  let is_empty = function ([], _) -> true | _ -> false
  let push x (stack, size) = (x :: stack, size + 1)
  let peek = function ([], _) -> raise Empty | (x :: _, _) -> x
  let pop = function
    | ([], _) -> raise Empty
    | (_ :: stack, size) -> (stack, size - 1)
end
```

<!--
We have a big problem.  `ListStackCachedSize` does not implement the
`LIST_STACK` module type, because that module type specifies `'a list`
throughout it to represent the stack&mdash;not `'a list * int`.
-->

我们遇到了一个大问题。`ListStackCachedSize` 并没有实现 `LIST_STACK` 模块类型，
因为该模块类型通篇都指定用 `'a list` 来表示栈——而非 `'a list * int`。

```{code-cell} ocaml
:tags: ["raises-exception"]
module CheckListStackCachedSize : LIST_STACK = ListStackCachedSize
```

<!--
Moreover, any code we previously wrote using `ListStack` now has to be modified
to deal with the pair, which could mean revising pattern matches, function
types, and so forth.
-->

此外，我们之前使用 `ListStack` 编写的任何代码现在都必须修改以处理偶对，
这可能意味着要修改模式匹配、函数类型等等。

<!--
As you no doubt learned in earlier programming courses, the problem we are
encountering here is a lack of encapsulation. We should have kept the type that
implements `ListStack` hidden from clients. In Java, for example, we might have
written:
-->

正如你在之前的编程课程中学过的那样，我们这里遇到的问题是缺乏封装。
我们本应该将实现 `ListStack` 的类型对客户端隐藏起来。例如，在 Java 中我们可能会这样写：

```java
class ListStack<T> {
  private List<T> stack;
  private int size;
  ...
}
```

<!--
That way clients of `ListStack` would be unaware of `stack` or `size`.  In fact,
they wouldn't be able to name those fields at all.  Instead, they would
just use `ListStack` as the type of the stack:
-->

这样一来，`ListStack` 的客户端就不知道 `stack` 或 `size` 的存在。
事实上，它们根本无法引用这些字段。相反，它们只需将 `ListStack` 用作栈的类型：

```java
ListStack<Integer> s = new ListStack<>();
s.push(1);
```

<!--
So in OCaml, how can we keep the *representation type* of the stack hidden? What
we learned about opacity and sealing thus far does not suffice. The problem is
that the type `'a list * int` literally appears in the signature of
`ListStackCachedSize`, e.g., in `push`:
-->

那么在 OCaml 中，我们如何隐藏栈的【表示类型|Representation Type】呢？
迄今为止我们学到的关于不透明性和密封的知识还不够。
问题在于类型 `'a list * int` 直接出现在了 `ListStackCachedSize` 的签名中，例如在 `push` 里：

```{code-cell} ocaml
ListStackCachedSize.push
```

<!--
A module type annotation could hide one of the values defined in
`ListStackCachedSize`, e.g., `push` itself, but that doesn't solve the problem:
we need to **hide the type** `'a list * int` while **exposing the operation**
`push`. So OCaml has a feature for doing exactly that: *abstract types*.
Let's see an example of this feature.
-->

模块类型标注可以隐藏 `ListStackCachedSize` 中定义的某个值（例如 `push` 本身），
但这并不能解决问题：我们需要**隐藏类型** `'a list * int`，同时**暴露操作** `push`。
为此，OCaml 提供了专门的特性：【抽象类型|Abstract Type】。让我们看一个使用该特性的例子。

<!--
We begin by modifying `LIST_STACK`, replacing `'a list` with a new type
`'a stack` everywhere. We won't repeat the specification comments here, so as to
keep the example shorter. And while we're at it, let's add the `size` operation.
-->

我们首先修改 `LIST_STACK`，将其中所有的 `'a list` 替换为一个新类型 `'a stack`。
为了让示例更简短，这里不再重复规约注释。顺便，我们也加上 `size` 操作。

```{code-cell} ocaml
:tags: [hide-output]
module type LIST_STACK = sig
  type 'a stack
  exception Empty
  val empty : 'a stack
  val is_empty : 'a stack -> bool
  val push : 'a -> 'a stack -> 'a stack
  val peek : 'a stack -> 'a
  val pop : 'a stack -> 'a stack
  val size : 'a stack -> int
end
```

<!--
Note how `'a stack` is not actually defined in that signature. We haven't said
anything about what it is. It might be `'a list`, or `'a list * int`, or
`{stack : 'a list; size : int}`, or anything else. That is what makes it an
*abstract* type: we've declared its name but not specified its definition.
-->

请注意，`'a stack` 在该签名中实际上并没有给出具体定义。我们没有说明它到底是什么。
它可能是 `'a list`，也可能是 `'a list * int`，或者是 `{stack : 'a list; size : int}`，
或者是任何其他类型。正是这一点使它成为一个**抽象**类型：
我们声明了它的名称，但没有指定它的定义。

<!--
Now `ListStackCachedSize` can implement that module type with the addition
of just one line of code: the first line of the structure, which defines
`'a stack`:
-->

现在，`ListStackCachedSize` 只需增加一行代码就可以实现该模块类型：
即结构的第一行，用来定义 `'a stack`：

```{code-cell} ocaml
module ListStackCachedSize : LIST_STACK = struct
  type 'a stack = 'a list * int
  exception Empty
  let empty = ([], 0)
  let is_empty = function ([], _) -> true | _ -> false
  let push x (stack, size) = (x :: stack, size + 1)
  let peek = function ([], _) -> raise Empty | (x :: _, _) -> x
  let pop = function
    | ([], _) -> raise Empty
    | (_ :: stack, size) -> (stack, size - 1)
  let size = snd
end
```

<!--
Take a careful look at the output: nowhere does `'a list` show up in it. In
fact, only `LIST_STACK` does. And `LIST_STACK` mentions only `'a stack`. So no
one's going to know that internally a list is used. (Ok, they're going to know:
the name suggests it. But the point is they can't take advantage of that,
because the type is abstract.)
-->

仔细看输出：其中任何地方都没有出现 `'a list`。事实上，出现的只有 `LIST_STACK`。
而 `LIST_STACK` 只提到了 `'a stack`。因此没有人会知道内部使用了列表。
（好吧，他们其实会知道：名字已经暗示了这一点。但关键在于他们无法利用这一点，
因为该类型是抽象的。）

<!--
Likewise, our original implementation with linear-time `size` satisfies
the module type.  We just have to add a line to define `'a stack`:
-->

同样，我们最初那个线性时间 `size` 的实现也满足这个模块类型。
我们只需加一行来定义 `'a stack`：

```{code-cell} ocaml
module ListStack : LIST_STACK = struct
  type 'a stack = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push x s = x :: s
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
  let size = List.length
end
```

<!--
Note that omitting that added line would result in an error, just as if
we had failed to define `push` or any of the other operations from
the module type:
-->

请注意，如果省略了新增的这一行，就会导致错误，
就像我们漏掉了 `push` 或模块类型中的任何其他操作一样：

```{code-cell} ocaml
:tags: ["raises-exception"]
module ListStack : LIST_STACK = struct
  (* type 'a stack = 'a list *)
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push x s = x :: s
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
  let size = List.length
end
```

<!--
Here is a third, custom implementation of `LIST_STACK`. This one is deliberately
overly-complicated, in part to illustrate how the abstract type can hide
implementation details that are better not revealed to clients:
-->

下面是 `LIST_STACK` 的第三种自定义实现。这个实现故意写得过于复杂，
部分目的是为了说明抽象类型如何隐藏那些最好不要向客户端暴露的实现细节：

```{code-cell} ocaml
module CustomStack : LIST_STACK = struct
  type 'a entry = {top : 'a; rest : 'a stack; size : int}
  and 'a stack = S of 'a entry option
  exception Empty
  let empty = S None
  let is_empty = function S None -> true | _ -> false
  let size = function S None -> 0 | S (Some {size}) -> size
  let push x s = S (Some {top = x; rest = s; size = size s + 1})
  let peek = function S None -> raise Empty | S (Some {top}) -> top
  let pop = function S None -> raise Empty | S (Some {rest}) -> rest
end
```

<!--
Is that really a "list" stack? It satisfies the module type `LIST_STACK`. But
upon reflection, that module type never really had anything to do with lists
once we made the type `'a stack` abstract. There's really no need to call it
`LIST_STACK`. We'd be better off using just `STACK`, since it can be implemented
with `list` or without. At that point, we could just go with `Stack` as its
name, since there is no module named `Stack` we've written that would be
confused with it. That avoids the all-caps look of our code shouting at us.
-->

这真的是一个「列表」栈吗？它确实满足模块类型 `LIST_STACK`。但仔细想想，
一旦我们将 `'a stack` 设为抽象类型，该模块类型实际上就与列表毫无关系了。
实在没有必要叫它 `LIST_STACK`。我们最好只用 `STACK`，
因为它可以用 `list` 实现，也可以不用 `list` 实现。
既然如此，我们干脆直接把它命名为 `Stack`，因为我们并没有编写名为 `Stack` 的模块会与它混淆。
这样也避免了全大写风格看起来像代码在朝我们大喊大叫。

```{code-cell} ocaml
:tags: [hide-output]
module type Stack = sig
  type 'a stack
  exception Empty
  val empty : 'a stack
  val is_empty : 'a stack -> bool
  val push : 'a -> 'a stack -> 'a stack
  val peek : 'a stack -> 'a
  val pop : 'a stack -> 'a stack
  val size : 'a stack -> int
end

module ListStack : Stack = struct
  type 'a stack = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push x s = x :: s
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
  let size = List.length
end
```

<!--
There's one further naming improvement we could make. Notice the type of
`ListStack.empty` (and don't worry about the `abstr` part for now; we'll come
back to it):
-->

我们还可以做一个进一步的命名改进。注意 `ListStack.empty` 的类型
（暂时不用担心 `abstr` 部分，我们稍后会回过头来解释）：

```{code-cell} ocaml
ListStack.empty
```

<!--
That type, `'a ListStack.stack`, is rather unwieldy, because it conveys the word
"stack" twice: once in the name of the module, and again in the name of the
representation type inside that module. In places like this, OCaml programmers
idiomatically use a standard name, `t`, in place of a longer representation type
name:
-->

`'a ListStack.stack` 这个类型显得有些笨拙，因为它把「stack」这个词重复了两次：
一次在模块名中，一次在该模块内部的表示类型名中。在这样的地方，
OCaml 程序员习惯使用一个标准名称 `t` 来代替较长的表示类型名：

```{code-cell} ocaml
:tags: [hide-output]
module type Stack = sig
  type 'a t
  exception Empty
  val empty : 'a t
  val is_empty : 'a t -> bool
  val push : 'a -> 'a t -> 'a t
  val peek : 'a t -> 'a
  val pop : 'a t -> 'a t
  val size : 'a t -> int
end

module ListStack : Stack = struct
  type 'a t = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push x s = x :: s
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
  let size = List.length
end

module CustomStack : Stack = struct
  type 'a entry = {top : 'a; rest : 'a t; size : int}
  and 'a t = S of 'a entry option
  exception Empty
  let empty = S None
  let is_empty = function S None -> true | _ -> false
  let size = function S None -> 0 | S (Some {size}) -> size
  let push x s = S (Some {top = x; rest = s; size = size s + 1})
  let peek = function S None -> raise Empty | S (Some {top}) -> top
  let pop = function S None -> raise Empty | S (Some {rest}) -> rest
end
```

<!--
Now the type of stacks is simpler:
-->

现在栈的类型更简洁了：

```{code-cell} ocaml
ListStack.empty;;
CustomStack.empty;;
```

<!--
That idiom is fairly common when there's a single representation type exposed by
an interface to a data structure. You'll see it used throughout the standard
library.
-->

当数据结构的接口只暴露单一的表示类型时，这种习语非常常见。
你会看到整个标准库中都在使用它。

<!--
In informal conversation we would usually pronounce those types without the "dot
t" part. For example, we might say "alpha ListStack", simply ignoring the
`t`&mdash;though it does technically have to be there to be legal OCaml code.
-->

在非正式交谈中，我们读这些类型时通常会省去「dot t」部分。
例如，我们可能会说「alpha ListStack」，直接忽略 `t`——
尽管从语法上讲它必须存在才是合法的 OCaml 代码。

<!--
Finally, abstract types are really just a special case of opacity. You actually
can expose the definition of a type in a signature if you want to:
-->

最后，抽象类型实际上只是不透明性的一个特例。如果你愿意，
你确实可以在签名中暴露类型的定义：

```{code-cell} ocaml
module type T = sig
  type t = int
  val x : t
end

module M : T = struct
  type t = int
  let x = 42
end

let a : int = M.x
```

<!--
Note how we're able to use `M.x` as an `int`.  That works because
the equality of types `t` and `int` has been exposed in the module type.
But if we kept `t` abstract, the same usage would fail:
-->

请注意我们可以将 `M.x` 用作 `int`。之所以可行，
是因为类型 `t` 和 `int` 的相等关系已在模块类型中暴露出来。
但如果我们让 `t` 保持抽象，同样的用法就会失败：

```{code-cell} ocaml
:tags: ["raises-exception"]
module type T = sig
  type t (* = int *)
  val x : t
end

module M : T = struct
  type t = int
  let x = 42
end

let a : int = M.x
```

<!--
We're not allowed to use `M.x` at type `int` outside of `M`, because its type
`M.t` is abstract. This is encapsulation at work, keeping that implementation
detail hidden.
-->

我们不允许在 `M` 外部将 `M.x` 作为 `int` 类型来使用，因为它的类型 `M.t` 是抽象的。
这正是封装在起作用，将实现细节隐藏了起来。

<!--
## Pretty Printing
-->

## 美观打印

<!--
In some output above, we observed something curious: the toplevel prints
`<abstr>` in place of the actual contents of a value whose type is abstract:
-->

在上面的某些输出中，我们观察到了一个有趣的现象：
对于抽象类型的值，顶层环境会打印 `<abstr>` 来代替其实际内容：

```{code-cell} ocaml
ListStack.empty;;
ListStack.(empty |> push 1 |> push 2);;
```

<!--
Recall that the toplevel uses this angle-bracket convention to indicate an
unprintable value. We've encountered that before with functions and `<fun>`:
-->

回想一下，顶层环境使用这种尖括号约定来表示不可打印的值。
我们之前在函数和 `<fun>` 上也遇到过这种情况：

```{code-cell} ocaml
fun x -> x
```

<!--
On the one hand, it's reasonable for the toplevel to behave this way. Once a
type is abstract, its implementation isn't meant to be revealed to clients. So
actually printing out the list `[]` or `[2; 1]` as responses to the above inputs
would be revealing more than is intended.
-->

一方面，顶层环境这样做是合理的。一旦一个类型是抽象的，
它的实现就不应该向客户端透露。因此，如果对上述输入实际打印出列表 `[]` 或 `[2; 1]`，
就会暴露超出预期的信息。

<!--
On the other hand, it's also reasonable for implementers to provide clients with
a friendly way to view a value of an abstract type. Java programmers, for
example, will often write `toString()` methods so that objects can be printed
as output in the terminal or in JShell.  To support that, the OCaml toplevel
has a directive `#install_printer`, which registers a function to print values.
Here's how it works.

- You write a *pretty printing* function of type
  `Format.formatter -> t -> unit`, for whatever type `t` you like. Let's suppose
  for sake of example that you name that function `pp`.

- You invoke `#install_printer pp` in the toplevel.

- From now on, anytime the toplevel wants to print a value of type `t` it uses
  your function `pp` to do so.
-->

另一方面，实现者为客户端提供一种友好的方式来查看抽象类型的值也是合情合理的。
例如，Java 程序员经常会编写 `toString()` 方法，以便对象可以在终端或 JShell 中作为输出打印出来。
为了支持这一点，OCaml 顶层环境提供了一个指令 `#install_printer`，用于注册一个打印值的函数。
其工作方式如下：

- 为你想要的任何类型 `t` 编写一个类型为 `Format.formatter -> t -> unit` 的【美观打印|Pretty Printing】函数。
  为了举例方便，假设你将该函数命名为 `pp`。

- 在顶层环境中调用 `#install_printer pp`。

- 从此以后，每当顶层环境需要打印类型为 `t` 的值时，都会使用你的函数 `pp` 来完成。

<!--
It probably makes sense the pretty printing function needs to take in a value of
type `t` (because that's what it needs to print) and returns `unit` (as other
printing functions do). But why does it take the `Format.formatter` argument?
It's because of a fairly high-powered feature that OCaml is attempting to
provide here: automatic line breaking and indentation in the middle of very
large outputs.
-->

美观打印函数需要接收一个类型为 `t` 的值（因为这就是它要打印的内容）并返回 `unit`
（与其他打印函数一样），这很容易理解。但为什么它还要接收一个 `Format.formatter` 参数呢？
这是因为 OCaml 在这里试图提供一个相当强大的特性：
在非常庞大的输出中间进行自动换行和缩进。

<!--
Consider the output from this expression, which creates nested lists:
-->

请看这个创建嵌套列表的表达式的输出：

```{code-cell} ocaml
List.init 15 (fun n -> List.init n (Fun.const n))
```

<!--
Each inner list contains `n` copies of the number `n`. Note how the indentation
and line breaks are somewhat sophisticated. All the inner lists are indented one
space from the left-hand margin. Line breaks have been inserted to avoid
splitting inner lists over multiple lines.
-->

每个内部列表包含 `n` 个数字 `n` 的副本。请注意缩进和换行是如何精巧排版的。
所有内部列表都相对左边界缩进了一个空格，并且插入了换行符以避免将内部列表拆分到多行上。

<!--
The `Format` module is what provides this functionality, and `Format.formatter`
is an abstract type in it. You could think of a formatter as being a place to
send output, like a file, and have it be automatically formatted along the way.
The typical use of a formatter is as argument to a function such as
`Format.fprintf`, which like `Printf` uses format specifiers.
-->

正是 `Format` 模块提供了这一功能，而 `Format.formatter` 是其中的一个抽象类型。
你可以把格式化器（formatter）想象成一个像文件一样用来发送输出的目标，
并且在发送过程中会自动进行格式化。格式化器的典型用法是作为参数传递给诸如
`Format.fprintf` 之类的函数，它像 `Printf` 一样使用格式说明符。

<!--
For example, suppose you wanted to change how strings are printed by the
toplevel and add " kupo" to the end of each string. Here's code that would do
it:
-->

例如，假设你想改变顶层环境打印字符串的方式，在每个字符串的末尾加上 `" kupo"`。
下面的代码可以实现这一点：

```{code-cell} ocaml
let kupo_pp fmt s = Format.fprintf fmt "%s kupo" s;;
#install_printer kupo_pp;;
```

<!--
Now you can see that the toplevel adds " kupo" to each string while printing it,
even though it's not actual a part of the original string:
-->

现在你可以看到，顶层环境在打印每个字符串时都会在后面加上 `" kupo"`，
尽管它实际上并不是原字符串的一部分：

```{code-cell} ocaml
let h = "Hello"
let s = String.length h
```

<!--
To keep ourselves from getting confused about strings in the rest of this
section, let's uninstall that pretty printer before going on:
-->

为了避免在本节余下部分对字符串感到困惑，我们在继续之前先卸载这个美观打印器：

```{code-cell} ocaml
#remove_printer kupo_pp;;
```

<!--
As a bigger example, let's add pretty printing to `ListStack`:
-->

作为一个更大的例子，让我们为 `ListStack` 添加美观打印功能：

```{code-cell} ocaml
:tags: ["hide-output"]
module type Stack = sig
  type 'a t
  exception Empty
  val empty : 'a t
  val is_empty : 'a t -> bool
  val push : 'a -> 'a t -> 'a t
  val peek : 'a t -> 'a
  val pop : 'a t -> 'a t
  val size : 'a t -> int
  val pp :
    (Format.formatter -> 'a -> unit) -> Format.formatter -> 'a t -> unit
end
```

<!--
First, notice that we have to expose `pp` as part of the module type.
Otherwise it would be encapsulated, hence we wouldn't be able to install it.
Second, notice that the type of `pp` now takes an extra first argument
of type `Format.formatter -> 'a -> unit`.  That is itself a pretty printer
for type `'a`, on which `t` is parameterized.  We need that argument in order
to be able to pretty print the values of type `'a`.
-->

首先，请注意我们必须将 `pp` 作为模块类型的一部分暴露出来。
否则它会被封装起来，从而导致我们无法安装它。
其次，请注意 `pp` 的类型现在多了一个类型为 `Format.formatter -> 'a -> unit` 的第一参数。
这本身就是一个针对类型 `'a`（`t` 的类型参数）的美观打印器。
我们需要这个参数，以便能够美观地打印类型为 `'a` 的值。

```{code-cell} ocaml
:tags: ["hide-output"]
module ListStack : Stack = struct
  type 'a t = 'a list
  exception Empty
  let empty = []
  let is_empty = function [] -> true | _ -> false
  let push x s = x :: s
  let peek = function [] -> raise Empty | x :: _ -> x
  let pop = function [] -> raise Empty | _ :: s -> s
  let size = List.length
  let pp pp_val fmt s =
    let open Format in
    let pp_break fmt () = fprintf fmt "@," in
    fprintf fmt "@[<v 0>top of stack";
    if s <> [] then fprintf fmt "@,";
    pp_print_list ~pp_sep:pp_break pp_val fmt s;
    fprintf fmt "@,bottom of stack@]"
end
```

<!--
In `ListStack.pp`, we use some of the advanced features of the `Format` module.
Function `Format.pp_print_list` does the heavy lifting to print all the elements
of the stack. The rest of the code handles the indentation and line breaks.
Here's the result:
-->

在 `ListStack.pp` 中，我们使用了一些 `Format` 模块的高级特性。
函数 `Format.pp_print_list` 承担了打印栈中所有元素的主要工作。
其余代码负责处理缩进和换行。结果如下：

```{code-cell} ocaml
#install_printer ListStack.pp
```

```{code-cell} ocaml
ListStack.empty
```

```{code-cell} ocaml
ListStack.(empty |> push 1 |> push 2)
```

<!--
For more information, see the [toplevel manual][toplevel] (search for
`#install_printer`), the [Format module][format], and this
[OCaml GitHub issue][poly-printer]. The latter seems to be the only place that
documents the use of extra arguments, as in `pp_val` above, to print values of
polymorphic types.
-->

更多信息请参阅[顶层环境手册][toplevel]（搜索 `#install_printer`）、
[Format 模块][format]以及这个 [OCaml GitHub issue][poly-printer]。
后者似乎是唯一记录了如何使用额外参数（如上面的 `pp_val`）来打印多态类型值的地方。

[toplevel]: https://ocaml.org/manual/toplevel.html
[format]: https://ocaml.org/api/Format.html
[poly-printer]: https://github.com/ocaml/ocaml/issues/5958
