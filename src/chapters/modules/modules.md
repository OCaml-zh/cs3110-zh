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
# Modules
-->

# 模块

{{ video_embed | replace("%%VID%%", "hIUSrPxCdHc")}}

<!--
We begin with a couple of examples of the OCaml module system before diving
into the details.
-->

在深入细节之前，我们先看几个 OCaml 模块系统的例子。

<!--
A *structure* is simply a collection of definitions, such as:
-->

【结构|Structure】仅仅是一组定义的集合，例如：

```ocaml
struct
  let inc x = x + 1
  type primary_color = Red | Green | Blue
  exception Oops
end
```

<!--
In a way, the structure is like a record: the structure has some distinct
components with names. But unlike a record, it can define new types, exceptions,
and so forth.
-->

从某种意义上说，结构很像记录体：结构包含若干带名称的独立组件。
但与记录体不同的是，它可以定义新的类型、异常等等。

<!--
By itself the code above won't compile, because structures do not have the same
first-class status as values like integers or functions. You can't just enter
that code in utop, or pass that structure to a function, etc. What you can do is
bind the structure to a name:
-->

上面的代码本身无法编译，因为结构并不具备像整数或函数那样的一等地位。
你不能直接在 utop 中输入这段代码，也不能将该结构传递给函数等。
你能做的是将结构绑定到一个名称上：

```{code-cell} ocaml
module MyModule = struct
  let inc x = x + 1
  type primary_color = Red | Green | Blue
  exception Oops
end
```

<!--
The output from OCaml has the form:
-->

OCaml 的输出形式如下：

```ocaml
module MyModule : sig ... end
```

<!--
This indicates that `MyModule` has been defined, and that it has been inferred
to have the *module type* that appears to the right of the colon. That module
type is written as *signature*:
-->

这表明 `MyModule` 已被定义，并且被推断为具有冒号右侧所示的【模块类型|Module Type】。
该模块类型被写作一个【签名|Signature】：

```ocaml
sig
  val inc : int -> int
  type primary_color = Red | Green | Blue
  exception Oops
end
```

<!--
The signature itself is a collection of *specifications*. The specifications for
variant types and exceptions are simply their original definitions, so
`primary_color` and `Oops` are no different than they were in the original
structure. The specification for `inc` though is written with the `val` keyword,
exactly as the toplevel would respond if we defined `inc` in it.
-->

签名本身是一组【规约|Specification】的集合。
变体类型和异常的规约就是它们原本的定义，因此 `primary_color` 和 `Oops`
与原始结构中的写法没有区别。不过 `inc` 的规约是用 `val` 关键字书写的，
与我们在顶层环境中定义 `inc` 时顶层环境给出的响应完全相同。

```{note}
<!--
This use of the word "specification" is perhaps confusing, since many
programmers would use that word to mean "the comments specifying the behavior of
a function." But if we broaden our sight a little, we could allow that the type
of a function is part of its specification. So it's at least a related sense of
the word.
-->

这里对「规约」一词的用法可能会令人困惑，因为许多程序员会用这个词指代
「说明函数行为的注释」。但如果我们把视野稍微放宽一点，
就可以认为函数的类型也是其规约的一部分。因此，这至少是该词的一个相关含义。
```

{{ video_embed | replace("%%VID%%", "8Q-2b7iGvXE")}}

<!--
The definitions in a module are usually more closely related than those in
`MyModule`. Often a module will implement some data structure. For example, here
is a module for stacks implemented as linked lists:
-->

模块中的定义通常比 `MyModule` 中的定义联系得更加紧密。
模块经常用于实现某种数据结构。例如，下面是一个用链表实现的栈模块：

```{code-cell} ocaml
module ListStack = struct
  (** [empty] is the empty stack. *)
  let empty = []

  (** [is_empty s] is whether [s] is empty. *)
  let is_empty = function [] -> true | _ -> false

  (** [push x s] pushes [x] onto the top of [s]. *)
  let push x s = x :: s

  (** [Empty] is raised when an operation cannot be applied
      to an empty stack. *)
  exception Empty

  (** [peek s] is the top element of [s].
      Raises [Empty] if [s] is empty. *)
  let peek = function
    | [] -> raise Empty
    | x :: _ -> x

  (** [pop s] is all but the top element of [s].
      Raises [Empty] if [s] is empty. *)
  let pop = function
    | [] -> raise Empty
    | _ :: s -> s
end
```

```{important}
<!--
The specification of `pop` might surprise you. Note that it does not return the
top element. That's the job of `peek`. Instead, `pop` returns all but the top
element.
-->

`pop` 的规约可能会让你感到意外。请注意，它并不返回栈顶元素。那是 `peek` 的工作。
相反，`pop` 返回除栈顶元素之外的所有元素。
```

<!--
We can then use that module to manipulate a stack:
-->

然后我们就可以使用该模块来操作栈：

```{code-cell} ocaml
ListStack.push 2 (ListStack.push 1 ListStack.empty)
```

```{warning}
<!--
There's a common confusion lurking here for those programmers coming from
object-oriented languages. It's tempting to think of `ListStack` as being an
object on which you invoke methods. Indeed `ListStack.push` vaguely looks like
we're invoking a `push` method on a `ListStack` object. But that's not what is
happening. In an OO language you could instantiate many stack objects. But here,
there is only one `ListStack`. Moreover it is not an object, in large part
because it has no notion of a `this` or `self` keyword to denote the receiving
object of the method call.
-->

对于来自面向对象语言的程序员来说，这里潜藏着一个常见的误解。
人们很容易把 `ListStack` 想象成一个可以调用方法的对象。
的确，`ListStack.push` 隐约看起来像是在 `ListStack` 对象上调用 `push` 方法。
但事实并非如此。在面向对象语言中，你可以实例化许多栈对象。
但在这里，只有一个 `ListStack`。此外，它并不是一个对象，
很大程度上是因为它没有 `this` 或 `self` 关键字的概念来表示方法调用的接收对象。
```

<!--
That's admittedly rather verbose code. Soon we'll see several solutions to that
problem, but for now here's one:
-->

不可否认，这段代码相当冗长。很快我们会看到几种解决这个问题的方法，
现在先看其中一种：

```{code-cell} ocaml
ListStack.(push 2 (push 1 empty))
```

<!--
By writing `ListStack.(e)`, all the names from `ListStack` become usable in `e`
without needing to write the prefix `ListStack.` each time. Another improvement
could be using the pipeline operator:
-->

通过编写 `ListStack.(e)`，`ListStack` 中的所有名称都可以在 `e` 中直接使用，
而无需每次都写前缀 `ListStack.`。另一个改进是使用管道运算符：

```{code-cell} ocaml
ListStack.(empty |> push 1 |> push 2)
```

<!--
Now we can read the code left-to-right without having to parse parentheses.
Nice.
-->

现在我们可以从左到右阅读代码，而不必费力解析括号了。真不错。

```{warning}
<!--
There's another common OO confusion lurking here. It's tempting to think of
`ListStack` as being a class from which objects are instantiated. That's not the
case though. Notice how there is no `new` operator used to create a stack above,
nor any constructors (in the OO sense of that word).
-->

这里还潜藏着另一个常见的面向对象误解。人们很容易把 `ListStack`
看作一个可以实例化对象的类。然而事实并非如此。
请注意，上面创建栈时并没有使用 `new` 运算符，也没有任何构造函数（面向对象意义上的）。
```

<!--
Modules are considerably more basic than classes. A module is just a collection
of definitions in its own namespace. In `ListStack`, we have some definitions of
functions&mdash;`push`, `pop`, etc.&mdash;and one value, `empty`.
-->

模块比类要基础得多。模块只是位于其自身命名空间中的一组定义。
在 `ListStack` 中，我们有一些函数定义——`push`、`pop` 等——以及一个值 `empty`。

<!--
So whereas in Java we might create a couple of stacks using code like this:
-->

因此，在 Java 中我们可能会用如下代码创建两个栈：

```java
Stack s1 = new Stack();
s1.push(1);
s1.push(2);
Stack s2 = new Stack();
s2.push(3);
```

<!--
In OCaml the same stacks could be created as follows:
-->

而在 OCaml 中，相同的栈可以这样创建：

```{code-cell} ocaml
let s1 = ListStack.(empty |> push 1 |> push 2)
let s2 = ListStack.(empty |> push 3)
```

<!--
## Module Definitions
-->

## 模块定义

{{ video_embed | replace("%%VID%%", "EUJXBpra0oY")}}

<!--
The `module` definition keyword is much like the `let` definition keyword that
we learned before. (The OCaml designers hypothetically could have chosen to use
`let_module` instead of `module` to emphasize the similarity.) The difference is
just that:

- `let` binds a value to a name, whereas
- `module` binds a *module value* to a name.
-->

`module` 定义关键字与我们之前学过的 `let` 定义关键字非常相似。
（假设 OCaml 设计者愿意，他们甚至可以用 `let_module` 代替 `module` 来强调这种相似性。）
唯一的区别在于：

- `let` 将一个值绑定到一个名称，而
- `module` 将一个【模块值|Module Value】绑定到一个名称。

<!--
**Syntax.**
-->

**语法**

<!--
The most common syntax for a module definition is simply:
-->

模块定义最常见的语法非常简单：

```ocaml
module ModuleName = struct
  module_items
end
```

<!--
where `module_items` inside a structure can include `let` definitions, `type`
definitions, and `exception` definitions, as well as nested `module`
definitions. Module names must begin with an uppercase letter, and idiomatically
they use `CamelCase` rather than `Snake_case`.
-->

其中结构内部的 `module_items` 可以包含 `let` 定义、`type` 定义、`exception` 定义，
以及嵌套的 `module` 定义。模块名必须以大写字母开头，
按照惯例使用 `CamelCase` 而非 `Snake_case`。

<!--
But a more accurate version of the syntax would be:
-->

但更准确的语法版本应当是：

```ocaml
module ModuleName = module_expression
```

<!--
where a `struct` is just one sort of `module_expression`. Here's another: the
name of an already defined module. For example, you can write `module L = List`
if you'd like a short alias for the `List` module. We'll see other sorts of
module expressions later in this section and chapter.
-->

其中 `struct` 只是 `module_expression` 的一种形式。另一种形式是已定义模块的名称。
例如，如果你想为 `List` 模块起一个简短的别名，可以写 `module L = List`。
我们将在本节和本章后面看到其他形式的模块表达式。

<!--
The definitions inside a structure can optionally be terminated by `;;` as in
the toplevel:
-->

结构内部的定义可以像在顶层环境中一样，选择性地以 `;;` 结尾：

```{code-cell} ocaml
module M = struct
  let x = 0;;
  type t = int;;
end
```

<!--
Sometimes that can be useful to add temporarily if you are trying to diagnose
a syntax error.  It will help OCaml understand that you want two definitions
to be syntactically separate.  After fixing whatever the underlying error is,
though, you can remove the `;;`.
-->

当你试图诊断语法错误时，临时加上 `;;` 有时会很有用。
它能帮助 OCaml 理解你希望两个定义在语法上是分开的。
不过，一旦修复了底层的错误，你就可以把 `;;` 删掉。

<!--
One use case for `;;` is if you want to evaluate an expression as part of a
module:
-->

`;;` 的一个用例是你想将某个表达式作为模块的一部分进行求值：

```{code-cell} ocaml
module M = struct
  let x = 0;;
  assert (x = 0);;
end
```

<!--
But that can be rewritten without `;;` as:
-->

但这也可以不用 `;;` 而改写为：

```{code-cell} ocaml
module M = struct
  let x = 0
  let _ = assert (x = 0)
end
```

<!--
Structures can also be written on a single line, with optional `;;` between
items for readability:
-->

结构也可以写在一行中，项与项之间可以选用 `;;` 来提高可读性：

```{code-cell} ocaml
module N = struct let x = 0 let y = 1 end
module O = struct let x = 0;; let y = 1 end
```

<!--
An empty structure is permitted:
-->

空结构也是允许的：

```{code-cell} ocaml
module E = struct end
```

<!--
**Dynamic semantics.**
-->

**动态语义**

<!--
We already know that expressions are evaluated to values. Similarly, a module
expression is evaluated to a *module value* or just "module" for short. The only
interesting kind of module expression we have so far, from the perspective of
evaluation anyway, is the structure. Evaluation of structures is easy: just
evaluate each definition in it, in the order they occur. Because of that,
earlier definitions are therefore in scope in later definitions, but not vice
versa. So this module is fine:
-->

我们已经知道表达式会被求值为值。类似地，模块表达式会被求值为【模块值|Module Value】，
或者简称为「模块」。至少从求值的角度来看，
我们目前遇到的唯一有趣的一类模块表达式就是结构。结构的求值很简单：
只需按照出现的顺序依次求值其中的每个定义即可。正因如此，
前面的定义在后面的定义中处于作用域内，反之则不然。因此下面这个模块是没问题的：

```{code-cell} ocaml
module M = struct
  let x = 0
  let y = x
end
```

<!--
But this module is not, because at the time the `let` definition of `x` is
being evaluated, `y` has not yet been bound:
-->

但下面这个模块不行，因为在求值 `x` 的 `let` 定义时，`y` 尚未绑定：

```{code-cell} ocaml
:tags: ["raises-exception"]
module M = struct
  let x = y
  let y = 0
end
```

<!--
Of course, mutual recursion can be used if desired:
-->

当然，如果需要的话，可以使用互递归：

```{code-cell} ocaml
module M = struct
  (* Requires: input is non-negative. *)
  let rec even = function
    | 0 -> true
    | n -> odd (n - 1)
  and odd = function
    | 0 -> false
    | n -> even (n - 1)
end
```

<!--
**Static semantics.**
-->

**静态语义**

<!--
A structure is well-typed if all the definitions in it are themselves
well-typed, according to all the typing rules we have already learned.
-->

根据我们已经学过的所有类型检查规则，如果一个结构中的所有定义本身都是类型良好的，
那么该结构就是类型良好的。

<!--
As we've seen in toplevel output, the module type of a structure is a signature.
There's more to module types than that, though. Let's put that off for a moment
to first talk about scope.
-->

正如我们在顶层环境输出中看到的，结构的模块类型是一个签名。
不过，模块类型远不止于此。让我们先把这个问题放一放，先讨论作用域。

<!--
## Scope and Open
-->

## 作用域与 Open

{{ video_embed | replace("%%VID%%", "GjlKfsY2nY8")}}

<!--
After a module `M` has been defined, you can access the names within it using
the dot operator. For example:
-->

在定义了模块 `M` 之后，你可以使用点运算符访问其中的名称。例如：

```{code-cell} ocaml
module M = struct let x = 42 end
```

```{code-cell} ocaml
M.x
```

<!--
Of course from outside the module the name `x` by itself is not meaningful:
-->

当然，在模块外部，单独的名称 `x` 是没有意义的：

```{code-cell} ocaml
:tags: ["raises-exception"]
x
```

<!--
But you can bring all of the definitions of a module into the current scope
using `open`:
-->

但你可以使用 `open` 将模块中的所有定义引入当前作用域：

```{code-cell} ocaml
open M
```

```{code-cell} ocaml
x
```

<!--
Opening a module is like writing a local definition for each name defined in the
module. For example, `open String` brings all the definitions from the
[String module][string] into scope, and has an effect similar to the following
on the local namespace:
-->

打开一个模块就像为该模块中定义的每个名称编写一个局部定义一样。
例如，`open String` 会将 [String 模块][string] 中的所有定义引入作用域，
对局部命名空间产生类似于以下的效果：

```ocaml
let length = String.length
let get = String.get
let lowercase_ascii = String.lowercase_ascii
...
```

[string]: https://ocaml.org/api/String.html

<!--
If there are types, exceptions, or modules defined in a module, those also are
brought into scope with `open`.
-->

如果模块中定义了类型、异常或模块，它们也会通过 `open` 一并引入作用域。

<!--
**The Always-Open Module.**
There is a [special module called `Stdlib`][stdlib] that is automatically opened
in every OCaml program. It contains the "built-in" functions and operators. You
therefore never need to prefix any of the names it defines with `Stdlib.`,
though you could do so if you ever needed to unambiguously identify a name from
it. In earlier days, this module was named `Pervasives`, and you might still see
that name in some code bases.
-->

**始终打开的模块。** 有一个名为 [`Stdlib` 的特殊模块][stdlib]，
它会在每个 OCaml 程序中自动打开。它包含了「内置」的函数和运算符。
因此，你永远不需要为它定义的任何名称加上 `Stdlib.` 前缀，
尽管在需要无歧义地指明来自其中的某个名称时你可以这样做。
早期这个模块被称为 `Pervasives`，你可能仍会在一些代码库中看到这个名字。

[stdlib]: https://ocaml.org/api/Stdlib.html

<!--
**Open as a Module Item.**
An `open` is another sort of `module_item`. So we can open one module inside
another:
-->

**作为模块项的 Open。** `open` 是另一种 `module_item`。
因此我们可以在一个模块内部打开另一个模块：

```{code-cell} ocaml
module M = struct
  open List

  (** [uppercase_all lst] upper-cases all the elements of [lst]. *)
  let uppercase_all = map String.uppercase_ascii
end
```

<!--
Since `List` is open, the name `map` from it is in scope.  But what if we wanted
to get rid of the `String.` as well?
-->

由于 `List` 已被打开，来自其中的 `map` 就在作用域内。
但如果我们也想去掉 `String.` 前缀呢？

```{code-cell} ocaml
:tags: ["raises-exception"]
module M = struct
  open List
  open String

  (** [uppercase_all lst] upper-cases all the elements of [lst]. *)
  let uppercase_all = map uppercase_ascii
end
```

<!--
Now we have a problem, because `String` also defines the name `map`, but with a
different type than `List`. As usual a later definition shadows an earlier one,
so it's `String.map` that gets chosen instead of `List.map` as we intended.
-->

现在问题来了，因为 `String` 也定义了名为 `map` 的函数，
但其类型与 `List` 中的不同。照例，后出现的定义会遮蔽先前的定义，
因此最终被选中的是 `String.map`，而非我们本意想用的 `List.map`。

<!--
If you're using many modules inside your code, chances are you'll have at least
one collision like this. Often it will be with a standard higher-order function
like `map` that is defined in many library modules.
-->

如果你在代码中使用了许多个模块，很可能会遇到至少一次这样的名称冲突。
通常冲突的对象会是像 `map` 这样在许多库模块中都有定义的标准高阶函数。

```{tip}
<!--
It is therefore generally good practice **not** to `open` all the modules you're
going to use at the top of a `.ml` file or structure. This is perhaps different
than how you're used to working with languages like Java, where you might
`import` many packages with `*`. Instead, it's good to restrict the scope in
which you open modules.
-->

因此，通常良好的实践是**不要**在 `.ml` 文件或结构的顶部 `open` 所有要使用的模块。
这可能与你在 Java 等语言中的习惯不同，在 Java 中你可能会用 `*` 导入许多包。
相反，限制打开模块的作用域才是更好的做法。
```

<!--
**Limiting the Scope of Open.**
We've already seen one way of limiting the scope of an open: `M.(e)`. Inside `e`
all the names from module `M` are in scope. This is useful for briefly using `M`
in a short expression:
-->

**限制 Open 的作用域。** 我们已经见过一种限制 `open` 作用域的方法：`M.(e)`。
在 `e` 内部，模块 `M` 中的所有名称都在作用域内。
这对于在简短表达式中临时使用 `M` 非常有用：

```{code-cell} ocaml
(* remove surrounding whitespace from [s] and convert it to lower case *)
let s = "BigRed "
let s' = s |> String.trim |> String.lowercase_ascii (* long way *)
let s'' = String.(s |> trim |> lowercase_ascii) (* short way *)
```

<!--
But what if you want to bring a module into scope for an entire function, or
some other large block of code? The (admittedly strange) syntax for that is
`let open M in e`. It makes all the names from `M` be in scope in `e`. For
example:
-->

但如果你想为整个函数或其他大段代码将一个模块引入作用域呢？
为此使用的（不可否认有点奇怪的）语法是 `let open M in e`。
它会使 `M` 中的所有名称在 `e` 中处于作用域内。例如：

```{code-cell} ocaml
(** [lower_trim s] is [s] in lower case with whitespace removed. *)
let lower_trim s =
  let open String in
  s |> trim |> lowercase_ascii
```

<!--
Going back to our `uppercase_all` example, it might be best to eschew any kind
of opening and simply to be explicit about which module we are using where:
-->

回到我们的 `uppercase_all` 例子，最好的做法也许是避免任何形式的打开操作，
直接明确写出我们在何处使用了哪个模块：

```{code-cell} ocaml
module M = struct
  (** [uppercase_all lst] upper-cases all the elements of [lst]. *)
  let uppercase_all = List.map String.uppercase_ascii
end
```

<!--
## Module Type Definitions
-->

## 模块类型定义

{{ video_embed | replace("%%VID%%", "4Uew8GEegyg")}}

<!--
We've already seen that OCaml will infer a signature as the type of a module.
Let's now see how to write those modules types ourselves. As an example, here is
a module type for our list-based stacks:
-->

我们已经看到 OCaml 会推断出一个签名作为模块的类型。
现在让我们看看如何自己编写这些模块类型。例如，
下面是我们基于列表的栈的模块类型：

```{code-cell} ocaml
module type LIST_STACK = sig
  exception Empty
  val empty : 'a list
  val is_empty : 'a list -> bool
  val push : 'a -> 'a list -> 'a list
  val peek : 'a list -> 'a
  val pop : 'a list -> 'a list
end
```

<!--
Now that we have both a module and a module type for list-based stacks, we
should move the specification comments from the structure into the signature.
Those comments are properly part of the specification of the names in the
signature. They specify behavior, thus augmenting the specification of types
provided by the `val` declarations.
-->

既然我们同时拥有了基于列表的栈的模块和模块类型，
我们就应该将规约注释从结构移到签名中。
这些注释本就属于签名中各个名称的规约的一部分。
它们规定了行为，从而补充了 `val` 声明所提供的类型规约。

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

module ListStack = struct
  let empty = []

  let is_empty = function [] -> true | _ -> false

  let push x s = x :: s

  exception Empty

  let peek = function
    | [] -> raise Empty
    | x :: _ -> x

  let pop = function
    | [] -> raise Empty
    | _ :: s -> s
end
```

<!--
Nothing so far, however, tells OCaml that there is a relationship between
`LIST_STACK` and `ListStack`. If we want OCaml to ensure that `ListStack` really
does have the module type specified by `LIST_STACK`, we can add a type
annotation in the first line of the `module` definition:
-->

然而，到目前为止，还没有任何内容告诉 OCaml `LIST_STACK` 和 `ListStack` 之间存在关系。
如果我们希望 OCaml 确保 `ListStack` 确实具有 `LIST_STACK` 所指定的模块类型，
可以在 `module` 定义的第一行添加一个类型标注：

```{code-cell} ocaml
module ListStack : LIST_STACK = struct
  let empty = []

  let is_empty = function [] -> true | _ -> false

  let push x s = x :: s

  exception Empty

  let peek = function
    | [] -> raise Empty
    | x :: _ -> x

  let pop = function
    | [] -> raise Empty
    | _ :: s -> s
end
```

<!--
The compiler agrees that the module `ListStack` does define all the items
specified by `LIST_STACK` with appropriate types.  If we had accidentally
omitted some item, the type annotation would have been rejected:
-->

编译器确认模块 `ListStack` 确实以恰当的类型定义了 `LIST_STACK` 所指定的所有项。
如果我们不小心漏掉了某一项，该类型标注就会被拒绝：

```{code-cell} ocaml
:tags: ["raises-exception"]
module ListStack : LIST_STACK = struct
  let empty = []

  let is_empty = function [] -> true | _ -> false

  let push x s = x :: s

  exception Empty

  let peek = function
    | [] -> raise Empty
    | x :: _ -> x

  (* [pop] is missing *)
end
```

<!--
**Syntax.**
-->

**语法**

<!--
The most common syntax for a module type is simply:
-->

模块类型最常见的语法非常简单：

```ocaml
module type ModuleTypeName = sig
  specifications
end
```

<!--
where `specifications` inside a signature can include `val` declarations, type
definitions, exception definitions, and nested `module type` definitions. Like
structures, a signature can be written on many lines or just one line, and the
empty signature `sig end` is allowed.
-->

其中签名内部的 `specifications` 可以包含 `val` 声明、类型定义、异常定义
以及嵌套的 `module type` 定义。与结构一样，签名可以写成多行，也可以只写一行，
并且允许空签名 `sig end`。

<!--
But, as we saw with module definitions, a more accurate version of the syntax
would be:
-->

但是，正如我们在模块定义中看到的，更准确的语法版本是：

```ocaml
module type ModuleTypeName = module_type
```

<!--
where a signature is just one sort of `module_type`. Another would be the name
of an already defined module type&mdash;e.g., `module type LS = LIST_STACK`.
We'll see other module types later in this section and chapter.
-->

其中签名只是 `module_type` 的一种形式。另一种形式是已定义模块类型的名称——
例如 `module type LS = LIST_STACK`。我们将在本节和本章后面看到其他模块类型。

<!--
By convention, module type names are usually `CamelCase`, like module names. So
why did we use `ALL_CAPS` above for `LIST_STACK`? It was to avoid a possible
point of confusion in that example, which we now illustrate. We could instead
have used `ListStack` as the name of both the module and the module type:
-->

按照惯例，模块类型名通常像模块名一样采用 `CamelCase`。
那为什么我们在上面的 `LIST_STACK` 中使用了 `ALL_CAPS`（全大写）呢？
这是为了避免该示例中的一个潜在混淆，下面我们来说明这一点。
我们原本也可以同时用 `ListStack` 作为模块和模块类型的名称：

```ocaml
module type ListStack = sig ... end
module ListStack : ListStack = struct ... end
```

<!--
In OCaml the namespaces for modules and module types are distinct, so it's
perfectly valid to have a module named `ListStack` and a module type named
`ListStack`. The compiler will not get confused about which you mean, because
they occur in distinct syntactic contexts. But as a human you might well get
confused by those seemingly overloaded names.
-->

在 OCaml 中，模块和模块类型的命名空间是彼此独立的，
因此同时拥有一个名为 `ListStack` 的模块和一个名为 `ListStack` 的模块类型是完全合法的。
编译器不会混淆你指的是哪一个，因为它们出现在不同的语法上下文中。
但作为人类读者，你很可能会被这些看似重载的名称搞糊涂。

```{note}
<!--
The use of `ALL_CAPS` for module types was at one point common, and you might
see it still. It's an older convention from Standard ML. But the social
conventions of all caps have changed since those days. To modern readers, a name
like `LIST_STACK` might feel like your code is impolitely shouting at you. That
is a connotation that [evolved in the 1980s][all-caps]. Older programming
languages (e.g., Pascal, COBOL, FORTRAN) commonly used all caps for keywords and
even their own names. Modern languages still idiomatically use all caps for
constants&mdash;see, for example, Java's `Math.PI` or Python's
[style guide][python-caps].
-->

用 `ALL_CAPS` 命名模块类型曾经一度很常见，你现在可能仍然会看到它。
这是源自 Standard ML 的一种较旧的惯例。但自那时以来，全大写的社会习惯已经发生了变化。
对于现代读者来说，像 `LIST_STACK` 这样的名字可能会让人觉得你的代码在没礼貌地对你大喊大叫。
这种联想是在 [20 世纪 80 年代演变出来的][all-caps]。
较老的编程语言（例如 Pascal、COBOL、FORTRAN）通常用全大写表示关键字，甚至用于语言本身的名称。
现代语言仍然习惯用全大写表示常量——例如 Java 的 `Math.PI` 或 Python 的[风格指南][python-caps]。
```

[all-caps]: https://newrepublic.com/article/117390/netiquette-capitalization-how-caps-became-code-yelling

[python-caps]: https://www.python.org/dev/peps/pep-0008/#constants

<!--
**More Syntax.**
-->

**更多语法**

<!--
We should also add syntax now for module type annotations.  Module
definitions may include an optional type annotation:
-->

现在我们还应该补充模块类型标注的语法。模块定义可以包含一个可选的类型标注：

```ocaml
module ModuleName : module_type = module_expression
```

<!--
And module expressions may include manual type annotations:
-->

并且模块表达式可以包含手动类型标注：

```ocaml
(module_expression : module_type)
```

<!--
That syntax is analogous to how we can write `(e : t)` to manually specify the
type `t` of an expression `e`.
-->

这种语法类似于我们可以写 `(e : t)` 来手动指定表达式 `e` 的类型 `t`。

<!--
Here are a few examples to show how that syntax can be used:
-->

下面几个例子展示了如何使用这种语法：

```{code-cell} ocaml
:tags: ["hide-output"]
module ListStackAlias : LIST_STACK = ListStack
(* equivalently *)
module ListStackAlias = (ListStack : LIST_STACK)

module M : sig val x : int end = struct let x = 42 end
(* equivalently *)
module M = (struct let x = 42 end : sig val x : int end)
```

<!--
And, module types can include nested module specifications:
-->

而且，模块类型可以包含嵌套的模块规约：

```{code-cell} ocaml
:tags: ["hide-output"]
module type X = sig
  val x : int
end

module type T = sig
  module Inner : X
end

module M : T = struct
  module Inner : X = struct
    let x = 42
  end
end
```

<!--
In the example above, `T` specifies that there must be an inner module named
`Inner` whose module type is `X`. Here, the type annotation is mandatory,
because otherwise nothing would be known about `Inner`. In implementing `T`,
module `M` therefore has to provide a module (i) with that name, which also (ii)
meets the specifications of module type `X`.
-->

在上面的例子中，`T` 规定必须有一个名为 `Inner` 的内部模块，其模块类型为 `X`。
这里的类型标注是强制性的，否则我们对 `Inner` 将一无所知。
因此在实现 `T` 时，模块 `M` 必须提供一个模块，它 (i) 具有该名称，
并且 (ii) 满足模块类型 `X` 的规约。

<!--
**Dynamic semantics.**
-->

**动态语义**

<!--
Since module types are in fact types, they are not evaluated. They have no
dynamic semantics.
-->

由于模块类型本质上是类型，它们不会被求值。它们没有动态语义。

<!--
**Static semantics.**
-->

**静态语义**

<!--
Earlier in this section we delayed discussing the static semantics of module
expressions. Now that we have learned about module types, we can return to that
discussion.  We do so, next, in its own section, because the discussion will
be lengthy.
-->

在本节前面，我们推迟了对模块表达式静态语义的讨论。
既然我们已经学习了模块类型，现在可以回到这个讨论了。
接下来我们将其单独列为一节，因为这部分讨论会比较长。

<!--
## Module Type Semantics
-->

## 模块类型语义

{{ video_embed | replace("%%VID%%", "VprvFk7KKWk")}}

<!--
If `M` is just a `struct` block, its module type is whatever signature the
compiler infers for it. But that can be changed by module type annotations. The
key question we have to answer is: what does a type annotation mean for modules?
That is, what does it mean when we write the `: T` in `module M : T = ...`?
-->

如果 `M` 只是一个 `struct` 块，它的模块类型就是编译器为其推断出的任何签名。
但模块类型标注可以改变这一点。我们需要回答的关键问题是：
类型标注对于模块意味着什么？也就是说，当我们在 `module M : T = ...` 中写下 `: T` 时，
它意味着什么？

<!--
There are two properties the compiler guarantees:

  1. *Signature matching:* every name declared in `T` is defined in `M` at the
      same or a more general type.

  2. *Encapsulation* aka *opacity:* any name defined in `M` that does not appear in `T` is not
     visible to code outside of `M`.
-->

编译器保证了两条性质：

  1. 【签名匹配|Signature Matching】：`T` 中声明的每一个名称都在 `M` 中
     以相同或更通用的类型被定义。

  2. 【封装|Encapsulation】，又称【不透明性|Opacity】：`M` 中定义的任何
     未出现在 `T` 中的名称，对 `M` 外部的代码都不可见。

<!--
But a more complete answer turns out to involve *subtyping*, which is a concept
you've probably seen before in an object-oriented language. We're going to take
a brief detour into that realm now, then come back to OCaml and modules.
-->

但更完整的答案涉及【子类型化|Subtyping】，这是你可能在面向对象语言中见过的概念。
我们现在先短暂绕道进入那个领域，然后再回到 OCaml 和模块。

<!--
In Java, the `extends` keyword creates subtype relationships between classes:
-->

在 Java 中，`extends` 关键字在类之间创建子类型关系：

```java
class C { }
class D extends C { }

D d = new D();
C c = d;
```

<!--
Subtyping is what permits the assignment of `d` to `c` on the last line of that
example. Because `D` extends `C`, Java considers `D` to be a subtype of `C`, and
therefore permits an object instantiated from `D` to be used any place where an
object instantiated from `C` is expected. It's up to the programmer of `D` to
ensure that doesn't lead to any run-time errors, of course. The methods of `D`
have to ensure that class invariants of `C` hold, for example. So by writing
`D extends C`, the programmer is taking on some responsibility, and in turn
gaining some flexibility by being able to write such assignment statements.
-->

正是子类型化允许了上述示例最后一行中将 `d` 赋值给 `c`。
因为 `D` 继承了 `C`，Java 认为 `D` 是 `C` 的子类型，
因此允许将由 `D` 实例化的对象用在任何期望由 `C` 实例化的对象的地方。
当然，确保这不会导致任何运行时错误取决于编写 `D` 的程序员。
例如，`D` 的方法必须确保 `C` 的类不变式成立。
因此，通过编写 `D extends C`，程序员承担了一定的责任，
作为回报，也获得了能够编写此类赋值语句的灵活性。

<!--
So what is a "subtype"? That notion is in many ways dependent on the language.
For a language-independent notion, we turn to Barbara Liskov. She won the Turing
Award in 2008 in part for her work on object-oriented language design. Twenty
years before that, she invented what is now called the *Liskov Substitution
Principle* to explain subtyping. It says that if `S` is a subtype of `T`, then
substituting an object of type `S` for an object of type `T` should not change
any desirable behaviors of a program. You can see that at work in the Java
example above, both in terms of what the language allows and what the programmer
must guarantee.
-->

那么什么是「子类型」呢？这个概念在很多方面取决于具体语言。
为了得到一个独立于语言的概念，我们可以求助于 Barbara Liskov。
她在 2008 年获得图灵奖，部分原因是她在面向对象语言设计方面的工作。
在此之前二十年，她提出了现在被称为【里氏替换原则|Liskov Substitution Principle】的原理来解释子类型化。
该原则指出：如果 `S` 是 `T` 的子类型，那么用类型为 `S` 的对象替换类型为 `T` 的对象，
不应改变程序的任何期望行为。你可以在上面的 Java 例子中看到这一原则的作用，
既体现在语言所允许的操作上，也体现在程序员必须做出的保证上。

<!--
The particular flavor of subtyping in Java is called *nominal subtyping*, which
is to say, it is based on names. In our example, `D` is a subtype of `C` just
because of the way the names were declared. The programmer decreed that subtype
relationship, and the language accepted the decree without question. Indeed, the
*only* subtype relationships that exist are those that have been decreed by name
through such uses of `extends` and `implements`.
-->

Java 中特定风格的子类型化被称为【名义子类型化|Nominal Subtyping】，
也就是说，它是基于名称的。在我们的例子中，`D` 是 `C` 的子类型，
仅仅是因为名称的声明方式如此。程序员宣告了这种子类型关系，
语言便毫不质疑地接受了这一宣告。事实上，**唯一**存在的子类型关系，
就是那些通过 `extends` 和 `implements` 按名称宣告的关系。

<!--
Now it's time to return to OCaml. Its module system also uses subtyping, with
the same underlying intuition about the Liskov Substitution Principle. But OCaml
uses a different flavor called *structural subtyping*. That is, it is based on
the structure of modules rather than their names. "Structure" here simply means
the definitions contained in the module. Those definitions are used to determine
whether `(M : T)` is acceptable as a type annotation, where `M` is a module and
`T` is a module type.
-->

现在该回到 OCaml 了。它的模块系统也使用子类型化，
并且背后有着关于里氏替换原则的相同直觉。
但 OCaml 使用了另一种不同的风格，称为【结构子类型化|Structural Subtyping】。
也就是说，它是基于模块的结构而非名称。这里的「结构」仅仅是指模块中包含的定义。
这些定义被用来判断 `(M : T)` 作为类型标注是否可接受，其中 `M` 是模块，`T` 是模块类型。

<!--
Let's play with this idea of structure through several examples, starting with
this module:
-->

让我们通过几个例子来体会这种结构的概念，从下面这个模块开始：

```{code-cell} ocaml
module M = struct
  let x = 0
  let z = 2
end
```

<!--
Module `M` contains two definitions. You can see those in the signature for
the module that OCaml outputs: it contains `x : int` and `z : int`.  Because
of the former, the module type annotation below is accepted:
-->

模块 `M` 包含两个定义。你可以在 OCaml 为该模块输出的签名中看到它们：
它包含 `x : int` 和 `z : int`。由于前者，下面的模块类型标注是被接受的：

```{code-cell} ocaml
module type X = sig
  val x : int
end

module MX = (M : X)
```

<!--
Module type `X` requires a module item named `x` with type `int`.  Module `M`
does contain such an item.  So `(M : X)` is valid.  The same would work
for `z`:
-->

模块类型 `X` 要求一个名为 `x`、类型为 `int` 的模块项。
模块 `M` 确实包含这样一项。因此 `(M : X)` 是有效的。对于 `z` 也是如此：

```{code-cell} ocaml
module type Z = sig
  val z : int
end

module MZ = (M : Z)
```

<!--
Or for both `x` and `z`:
-->

或者同时包含 `x` 和 `z`：

```{code-cell} ocaml
module type XZ = sig
  val x : int
  val z : int
end

module MXZ = (M : XZ)
```

<!--
But not for `y`, because `M` contains no such item:
-->

但对于 `y` 则不行，因为 `M` 中不包含这样的项：

```{code-cell} ocaml
:tags: ["raises-exception"]
module type Y = sig
  val y : int
end

module MY = (M : Y)
```

<!--
Take a close look at that error message. Learning to read such errors on small
examples will help you when they appear in large bodies of code. OCaml is
comparing two signatures, corresponding to the two expressions on either side of
the colon in `(M : Y)`. The line
-->

仔细看看这条错误信息。学会在小例子上阅读此类错误，
将有助于你在大型代码库中遇到它们时快速排查。OCaml 正在比较两个签名，
它们分别对应 `(M : Y)` 中冒号两侧的两个表达式。这一行

```ocaml
sig val x : int val z : int end
```

<!--
is the signature that OCaml is using for `M`. Since `M` is a module, that
signature is just the names and types as they were defined in `M`. OCaml
compares that signature to `Y`, and discovers a mismatch:
-->

是 OCaml 为 `M` 使用的签名。由于 `M` 是一个模块，
该签名就是 `M` 中所定义的名称和类型。OCaml 将这个签名与 `Y` 进行比较，发现了不匹配之处：

```text
The value `y' is required but not provided
```

<!--
That's because `Y` requires `y` but `M` provides no such definition.
-->

这是因为 `Y` 要求 `y`，但 `M` 没有提供这样的定义。

<!--
Here's another error message to practice reading:
-->

下面是另一条可以用来练习阅读的错误信息：

```{code-cell} ocaml
:tags: ["raises-exception"]
module type Xstring = sig
  val x : string
end

module MXstring = (M : Xstring)
```

<!--
This time the error is
-->

这一次的错误是

```text
Values do not match: val x : int is not included in val x : string
```

<!--
The error changed, because `M` does provide a definition of `x`, but at a
different type than `Xstring` requires. That's what "is not included in" means
here. So why doesn't OCaml say something a little more straightforward, like "is
not the same as"? It's because the types do not have to be exactly the same. If
the provided value's type is polymorphic, it suffices for the required value's
type to be an instantiation of that polymorphic type.
-->

错误变了，因为 `M` 确实提供了 `x` 的定义，但其类型与 `Xstring` 所要求的不同。
这就是这里「is not included in」（不包含在……中）的含义。
那么为什么 OCaml 不说得更直白一些，比如「is not the same as」（不相同）呢？
因为类型并不必完全相同。如果所提供值的类型是多态的，
只要所要求值的类型是该多态类型的一个实例化就足够了。

<!--
For example, if a signature requires a type `int -> int`, it suffices for a
structure to provide a value of type `'a -> 'a`:
-->

例如，如果一个签名要求类型 `int -> int`，那么结构只需提供一个类型为 `'a -> 'a` 的值即可：

```{code-cell} ocaml
:tags: ["raises-exception"]
module type IntFun = sig
  val f : int -> int
end

module IdFun = struct
  let f x = x
end

module Iid = (IdFun : IntFun)
```

<!--
So far all these examples were just a matter of comparing the definitions
required by a signature to the definitions provided by a structure. But here's
an example that might be surprising:
-->

到目前为止，所有这些例子都只是将签名要求的定义与结构提供的定义进行比较。
但下面这个例子可能会令人惊讶：

```{code-cell} ocaml
:tags: ["raises-exception"]
module MXZ' = ((M : X) : Z)
```

<!--
Why does OCaml complain that `z` is required but not provided? We know from the
definition of `M` that it indeed does have a value `z : int`.  Yet the
error message perhaps strangely claims:
-->

为什么 OCaml 会抱怨 `z` 是必需的但未提供呢？我们从 `M` 的定义中知道它确实有一个值 `z : int`。
然而错误信息却有些奇怪地声称：

```text
The value `z' is required but not provided.
```

<!--
The reason for this error is that we've already supplied the type annotation
`X` in the module expression `(M : X)`.  That causes the module expression
to be known only at the module type `X`.  In other words, we've forgotten
irrevocably about the existence of `z` after that annotation.  All that is
known is that the module has items required by `X`.
-->

出现这个错误的原因是，我们已经在模块表达式 `(M : X)` 中提供了类型标注 `X`。
这使得该模块表达式仅以模块类型 `X` 为外界所知。
换句话说，在该标注之后，我们已经不可逆转地遗忘了 `z` 的存在。
外界所知道的全部信息只是该模块拥有 `X` 所要求的项。

<!--
After all those examples, here are the static semantics of module type
annotations:

- Module type annotation `(M : T)` is valid if the module type of `M` is a
  subtype of `T`. The module type of `(M : T)` is then `T` in any further type
  checking.

- Module type `S` is a subtype of `T` if the set of definitions in `S` is a
  superset of those in `T`.  Definitions in `T` are permitted to instantiate
  type variables from `S`.
-->

看完了所有这些例子，下面给出模块类型标注的静态语义：

- 如果 `M` 的模块类型是 `T` 的子类型，则模块类型标注 `(M : T)` 是有效的。
  在随后的任何类型检查中，`(M : T)` 的模块类型都是 `T`。

- 如果 `S` 中的定义集合是 `T` 中定义集合的超集，则模块类型 `S` 是 `T` 的子类型。
  允许 `T` 中的定义实例化 `S` 中的类型变量。

<!--
The "sub" vs. "super" in the second rule is not a typo. Consider these module
types and modules:
-->

第二条规则中的「子」（sub）与「超」（super）并不是笔误。考虑以下模块类型和模块：

```{code-cell} ocaml
module type T = sig
  val a : int
end

module type S = sig
  val a : int
  val b : bool
end

module A = struct
  let a = 0
end

module AB = struct
  let a = 0
  let b = true
end

module AC = struct
  let a = 0
  let c = 'c'
end
```

<!--
Module type `S` provides a *super*set of the definitions in `T`, because it adds
a definition of `b`. So why is `S` called a *sub*type of `T`? Think about the
set $\mathit{Type}(T)$ of all module values `M` such that `M : T`. That set
contains `A`, `AB`, `AC`, and many others. Also think about the set
$\mathit{Type}(S)$ of all module values `M` such that `M : S`. That set contains
`AB` but not `A` nor `AC`. So $\mathit{Type}(S) \subset \mathit{Type}(T)$,
because there are some module values that are in $\mathit{Type}(T)$ but not in
$\mathit{Type}(S)$.
-->

模块类型 `S` 提供了 `T` 中定义的**超**集，因为它增加了一个 `b` 的定义。
那为什么称 `S` 是 `T` 的**子**类型呢？想一想满足 `M : T` 的所有模块值 `M` 组成的集合
$\mathit{Type}(T)$。这个集合包含 `A`、`AB`、`AC` 以及许多其他模块。
再想一想满足 `M : S` 的所有模块值 `M` 组成的集合 $\mathit{Type}(S)$。
这个集合包含 `AB`，但不包含 `A` 和 `AC`。因此 $\mathit{Type}(S) \subset \mathit{Type}(T)$，
因为存在一些模块值属于 $\mathit{Type}(T)$ 但不属于 $\mathit{Type}(S)$。

<!--
As another example, a module type `StackHistory` for stacks might customize our
usual `Stack` signature by adding an operation `history : 'a t -> int` to return
how many items have ever been pushed on the stack in its history. That `history`
operation makes the set of definitions in `StackHistory` bigger than the set in
`Stack`, hence the use of "superset" in the rule above. But the set of module
values that implement `StackHistory` is smaller than the set of module values
that implement `Stack`, hence the use of "subset".
-->

再举一个例子，栈的模块类型 `StackHistory` 可能会通过添加一个操作 `history : 'a t -> int`
来定制我们通常的 `Stack` 签名，以返回历史上曾经压入该栈的元素总数。
这个 `history` 操作使 `StackHistory` 中的定义集合比 `Stack` 中的集合更大，
因此上述规则中使用了「超集」。但实现 `StackHistory` 的模块值集合比实现 `Stack`
的模块值集合更小，因此这里使用的是「子集」。

<!--
## Module Types are Static
-->

## 模块类型是静态的

<!--
Decisions about validity of module type annotations are made at compile time
rather than run time.
-->

关于模块类型标注是否有效的决定是在编译时而非运行时做出的。

```{important}
<!--
Module type annotations therefore offer potential confusion to programmers
accustomed to object-oriented languages, in which subtyping works differently.
-->

因此，对于习惯了面向对象语言的程序员来说，模块类型标注可能会带来困惑，
因为在面向对象语言中子类型化的工作方式有所不同。
```

<!--
Python programmers, for example, are accustomed to so-called "duck typing". They
might expect `((M : X) : Z)` to be valid, because `z` does exist at run-time in
`M`. But in OCaml, the compile-time type of `(M : X)` has hidden `z` from view
irrevocably.
-->

例如，Python 程序员习惯了所谓的「鸭子类型」（duck typing）。
他们可能会认为 `((M : X) : Z)` 是有效的，因为在运行时 `z` 确实存在于 `M` 中。
但在 OCaml 中，`(M : X)` 的编译时类型已经不可逆转地将 `z` 从视野中隐藏了。

<!--
Java programmers, on the other hand, might expect that module type annotations
work like type casts. So it might seem valid to first "cast" `M` to `X` then to
`Z`. In Java such type casts are checked, as needed, at run time. But OCaml
module type annotations are static. Once an annotation of `X` is made, there is
no way to check at compile time what other items might exist in the
module&mdash;that would require a run-time check, which OCaml does not permit.
-->

另一方面，Java 程序员可能会认为模块类型标注的工作方式像类型转换（type cast）。
因此，先把 `M` 「转换」为 `X`，再转换为 `Z` 似乎是可行的。
在 Java 中，这类类型转换会在需要时于运行时进行检查。
但 OCaml 的模块类型标注是静态的。一旦加上了 `X` 的标注，
就无法在编译时检查模块中还可能存在哪些其他项——那需要运行时检查，而 OCaml 不允许这样做。

<!--
In both cases it might feel as though OCaml is being too restrictive. Maybe. But
in return for that restrictiveness, OCaml is guaranteeing an **absence of
run-time errors** of the kind that would occur in Java or Python, whether
because of a run-time error from a cast, or a run-time error from a missing
method.
-->

在这两种情况下，你可能会觉得 OCaml 限制得太严格了。也许吧。
但作为这种严格限制的回报，OCaml 保证了**不会出现运行时错误**——
无论是 Java 中由类型转换导致的运行时错误，还是 Python 中因缺少方法导致的运行时错误。

<!--
## First-Class Modules
-->

## 一等模块

<!--
Modules are not as first-class in OCaml as functions. But it is possible to
*package* modules as first-class values. Briefly:

- `(module M : T)` packages module `M` with module type `T` into a value.
- `(val e : T)` un-packages `e` into a module with type `T`.
-->

在 OCaml 中，模块不像函数那样天然是一等公民。但可以将模块【打包|Package】为一等值。简而言之：

- `(module M : T)` 将具有模块类型 `T` 的模块 `M` 打包成一个值。
- `(val e : T)` 将 `e` 解包成一个具有类型 `T` 的模块。

<!--
We won't cover this much further, but if you're curious you can have a look at
[the manual][firstclassmodules].
-->

我们不会对此做过多展开，但如果你感兴趣，可以查阅[官方手册][firstclassmodules]。

[firstclassmodules]: https://ocaml.org/manual/firstclassmodules.html
