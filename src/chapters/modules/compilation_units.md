<!--
# Compilation Units
-->

# 编译单元

{{ video_embed | replace("%%VID%%", "hjZ8FvMUw2k")}}

<!--
A *compilation unit* is a pair of OCaml source files in the same
directory. They share the same base name, call it `x`, but their
extensions differ: one file is `x.ml`, the other is `x.mli`. The file
`x.ml` is called the *implementation*, and `x.mli` is called the
*interface*.
-->

【编译单元|Compilation Unit】是指同一目录下的一对 OCaml 源文件。
它们共享相同的基本名称（假设称为 `x`），但扩展名不同：
一个文件是 `x.ml`，另一个是 `x.mli`。
文件 `x.ml` 被称为【实现|Implementation】，而 `x.mli` 被称为【接口|Interface】。

<!--
For example, suppose that `foo.mli` contains exactly the following:
-->

例如，假设 `foo.mli` 恰好包含以下内容：

```ocaml
val x : int
val f : int -> int
```

<!--
and `foo.ml`, in the same directory, contains exactly the following:
-->

而同一目录下的 `foo.ml` 恰好包含以下内容：

```ocaml
let x = 0
let y = 12
let f x = x + y
```

<!--
Then compiling `foo.ml` will have the same effect as defining the module
`Foo` as follows:
-->

那么编译 `foo.ml` 的效果将与按如下方式定义模块 `Foo` 相同：

```ocaml
module Foo : sig
  val x : int
  val f : int -> int
end = struct
  let x = 0
  let y = 12
  let f x = x + y
end
```

<!--
In general, when the compiler encounters a compilation unit, it treats it as
defining a module and a signature like this:
-->

一般而言，当编译器遇到一个编译单元时，会将其视为定义了如下的模块和签名：

```ocaml
module Foo
  : sig (* insert contents of foo.mli here *) end
= struct
  (* insert contents of foo.ml here *)
end
```

<!--
The *unit name* `Foo` is derived from the base name `foo` by just capitalizing
the first letter. Notice that there is no named module type being defined; the
signature of `Foo` is actually anonymous.
-->

【单元名称|Unit Name】`Foo` 只需将基本名称 `foo` 的首字母大写即可得到。
请注意，这里并没有定义具名的模块类型；`Foo` 的签名实际上是匿名的。

<!--
The standard library uses compilation units to implement most of the modules we
have been using so far, like `List` and `String`. You can see that in the
[standard library source code][stdlibsrc].
-->

标准库使用编译单元实现了我们迄今为止一直在使用的大多数模块，例如 `List` 和 `String`。
你可以在[标准库源代码][stdlibsrc]中看到这一点。

[stdlibsrc]: https://github.com/ocaml/ocaml/tree/trunk/stdlib

<!--
## Documentation Comments
-->

## 文档注释

<!--
Some documentation comments belong in the interface file, whereas others belong
in the implementation file:

- Clients of an abstraction can be expected to read interface files, or rather
  the HTML documentation generated from them. So the comments in an interface
  file should be written with that audience in mind. These comments should
  describe how to use the abstraction, the preconditions for calling its
  functions, what exceptions they might raise, and perhaps some notes on what
  algorithms are used to implement operations. The standard library's `List`
  module contains many examples of these kinds of comments.

- Clients should not be expected to read implementation files. Those files will
  be read by creators and maintainers of the implementation. The documentation
  in the implementation file should provide information that explains the
  internal details of the abstraction, such as how the representation type is
  used, how the code works, important internal invariants it maintains, and so
  forth.  Maintainers can also be expected to read the specifications in the
  interface files.
-->

有些文档注释属于接口文件，而另一些属于实现文件：

- 抽象的客户端通常会阅读接口文件，或者说由接口文件生成的 HTML 文档。
  因此，接口文件中的注释应当面向这部分读者来编写。
  这些注释应当说明如何使用该抽象、调用其函数的前置条件、可能引发哪些异常，
  或许还可以附带一些关于实现操作所用算法的说明。
  标准库的 `List` 模块包含大量这类注释的示例。

- 不应当要求客户端去阅读实现文件。这些文件是给实现的创建者和维护者阅读的。
  实现文件中的文档应当提供解释抽象内部细节的信息，
  例如表示类型如何使用、代码如何工作、维护了哪些重要的内部不变式等。
  维护者通常也会阅读接口文件中的规约。

<!--
Documentation should **not** be duplicated between the files. In particular, the
client-facing specification comments in the interface file should not be
duplicated in the implementation file. One reason is that duplication inevitably
leads to errors. Another reason is that OCamldoc has the ability to
automatically inject the comments from the interface file into the generated
HTML from the implementation file.
-->

文档**不应**在这两个文件之间重复。特别是，接口文件中面向客户端的规约注释
不应在实现文件中重复编写。原因之一是重复不可避免地会导致不一致和错误。
另一个原因是 OCamldoc 能够自动将接口文件中的注释注入到由实现文件生成的 HTML 中。

<!--
OCamldoc comments can be placed either before or after an element of the
interface. For example, both of these placements are possible:
-->

OCamldoc 注释既可以放在接口元素之前，也可以放在其后。例如，以下两种位置都是可行的：

```ocaml
(** The mathematical constant 3.14... *)
val pi : float
```

```ocaml
val pi : float
(** The mathematical constant 3.14... *)
```

```{tip}
<!--
The standard library developers apparently prefer the post-placement of the
comment, and OCamlFormat seems to work better with that, too.
-->

标准库的开发者显然更偏爱将注释放在后面，而且 OCamlFormat 似乎也对这种写法支持得更好。
```

<!--
## An Example with Stacks
-->

## 栈的示例

<!--
Put this code in `mystack.mli`, noting that there is no `sig..end` around it or
any `module type`:
-->

将下面的代码放入 `mystack.mli`，注意外围没有 `sig..end`，也没有任何 `module type`：

```ocaml
type 'a t
exception Empty
val empty : 'a t
val is_empty : 'a t -> bool
val push : 'a -> 'a t -> 'a t
val peek : 'a t -> 'a
val pop : 'a t -> 'a t
```

<!--
We're using the name "mystack" because the standard library already has a
`Stack` module. Re-using that name could lead to error messages that are
somewhat hard to understand.
-->

这里我们使用名称 `mystack`，是因为标准库中已经有一个 `Stack` 模块。
重复使用该名称可能会导致一些难以理解的错误信息。

<!--
Also put this code in `mystack.ml`, noting that there is no `struct..end`
around it or any `module`:
-->

同样将下面的代码放入 `mystack.ml`，注意外围没有 `struct..end`，也没有任何 `module`：

```ocaml
type 'a t = 'a list
exception Empty
let empty = []
let is_empty = function [] -> true | _ -> false
let push = List.cons
let peek = function [] -> raise Empty | x :: _ -> x
let pop = function [] -> raise Empty | _ :: s -> s
```

<!--
Create a dune file:
-->

创建一个 dune 文件：

```text
(library
 (name mystack))
```

<!--
Compile the code and launch utop:
-->

编译代码并启动 utop：

```console
$ dune utop
```

<!--
Your compilation unit is ready for use:
-->

你的编译单元现在就可以使用了：

```ocaml
# Mystack.empty;;
- : 'a Mystack.t = <abstr>
```

<!--
## Incomplete Compilation Units
-->

## 不完整的编译单元

<!--
What if either the interface or implementation file is missing for a compilation
unit?
-->

如果一个编译单元缺少了接口文件或实现文件，会发生什么呢？

<!--
**Missing Interface Files.** Actually this is exactly how we've normally been
working up until this point. For example, you might have done some homework in a
file named `lab1.ml` but never needed to worry about `lab1.mli`. There is no
requirement that every `.ml` file have a corresponding `.mli` file, or in other
words, that every compilation unit be complete.
-->

**缺少接口文件。** 实际上，这正是我们迄今为止通常的工作方式。
例如，你可能在名为 `lab1.ml` 的文件中完成过一些作业，但从未需要操心 `lab1.mli`。
并没有要求每个 `.ml` 文件都必须有一个对应的 `.mli` 文件，
换句话说，并不要求每个编译单元都是完整的。

<!--
If the `.mli` file is missing there is still a module that is created, as we saw
back when we learned about `#load` and modules. It just doesn't have an
automatically imposed signature. For example, the situation with `lab1` above
would lead to the following module being created during compilation:
-->

正如我们在学习 `#load` 和模块时看到的那样，即使缺少 `.mli` 文件，仍然会创建一个模块。
它只是没有自动施加的签名而已。例如，上面 `lab1` 的情况会在编译期间创建如下模块：

```ocaml
module Lab1 = struct
  (* insert contents of lab1.ml here *)
end
```

<!--
**Missing Implementation Files.** This case is much rarer, and not one you are
likely to encounter in everyday development. But be aware that there is a
**misuse** case that Java or C++ programmers sometimes accidentally fall into.
Suppose you have an interface for which there will be a few implementations.
Thinking back to stacks earlier in this chapter, perhaps you have a module type
`Stack` and two modules that implement it, `ListStack` and `CustomStack`:
-->

**缺少实现文件。** 这种情况要罕见得多，你在日常开发中不太可能遇到。
但请注意，Java 或 C++ 程序员有时会不小心掉进一个**误用**陷阱中。
假设你有一个接口，它将有多个实现。回想一下本章前面的栈示例，
也许你有一个模块类型 `Stack`，以及实现它的两个模块 `ListStack` 和 `CustomStack`：

```ocaml
module type Stack = sig
  type 'a t
  val empty : 'a t
  val push : 'a -> 'a t -> 'a t
  (* etc. *)
end

module ListStack : Stack = struct
  type 'a t = 'a list
  let empty = []
  let push = List.cons
  (* etc. *)
end

module CustomStack : Stack = struct
  (* omitted *)
end
```

<!--
It's tempting to divide that code up into files as follows:
-->

人们很容易想把这段代码拆分成如下文件：

```ocaml
(********************************)
(* stack.mli *)
type 'a t
val empty : 'a t
val push : 'a -> 'a t -> 'a t
(* etc. *)

(********************************)
(* listStack.ml *)
type 'a t = 'a list
let empty = []
let push = List.cons
(* etc. *)

(********************************)
(* customStack.ml *)
(* omitted *)
```

<!--
The reason it's tempting is that in Java you might put the `Stack` interface
into a `Stack.java` file, the `ListStack` class in a `ListStack.java` file, and
so forth. In C++ something similar might be done with `.hpp` and `.cpp` files.
-->

之所以容易产生这种想法，是因为在 Java 中你可能会把 `Stack` 接口放在 `Stack.java` 文件中，
把 `ListStack` 类放在 `ListStack.java` 文件中，依此类推。
在 C++ 中也可能会用 `.hpp` 和 `.cpp` 文件做类似的事情。

<!--
But the OCaml file organization shown above just won't work. To be a compilation
unit, the interface for `listStack.ml` **must** be in `listStack.mli`. It can't
be in a file with any other name.  So there's no way with that code division
to stipulate that `ListStack : Stack`.
-->

但上面展示的这种 OCaml 文件组织方式根本行不通。为了构成一个编译单元，
`listStack.ml` 的接口**必须**放在 `listStack.mli` 中，而不能放在任何其他名称的文件里。
因此，采用这种代码拆分方式根本无法规定 `ListStack : Stack`。

<!--
Instead, the code could be divided like this:
-->

相反，代码可以按如下方式拆分：

```ocaml
(********************************)
(* stack.ml *)
module type S = sig
  type 'a t
  val empty : 'a t
  val push : 'a -> 'a t -> 'a t
  (* etc. *)
end

(********************************)
(* listStack.ml *)
module M : Stack.S = struct
  type 'a t = 'a list
  let empty = []
  let push = List.cons
  (* etc. *)
end

(********************************)
(* customStack.ml *)
module M : Stack.S = struct
  (* omitted *)
end
```

<!--
Note the following about that division:

- The module type goes in a `.ml` file not a `.mli`, because we're not
  trying to create a compilation unit.

- We give short names to the modules and module types in the files, because they
  will already be inside a module based on their filename. It would be rather
  verbose, for example, to name `S` something longer like `Stack`. If we did,
  we'd have to write `Stack.Stack` in the module type annotations instead of
  `Stack.S`.
-->

关于这种拆分方式，请注意以下几点：

- 模块类型放在 `.ml` 文件中而非 `.mli` 文件中，因为我们并不是试图创建一个编译单元。

- 我们为文件中的模块和模块类型取了简短的名称，因为它们本身已经位于根据文件名生成的模块内部。
  例如，如果把 `S` 命名为更长的 `Stack` 就会相当冗长。
  那样的话，我们在模块类型标注中就得写 `Stack.Stack` 而非 `Stack.S`。

<!--
Another possibility for code division would be to put all the code in a single
file `stack.ml`. That works if all the code is part of the same library, but not
if (e.g.) `ListStack` and `CustomStack` are developed by separate organizations.
If it is in a single file, then we could turn it into a compilation unit:
-->

另一种拆分代码的方式是将所有代码放在单个文件 `stack.ml` 中。
如果所有代码都属于同一个库，这是可行的；但如果（例如）`ListStack` 和 `CustomStack`
是由不同组织开发的，就行不通了。如果它们在同一个文件中，我们就可以将其变成一个编译单元：

```ocaml
(********************************)
(* stack.mli *)
module type S = sig
  type 'a t
  val empty : 'a t
  val push : 'a -> 'a t -> 'a t
  (* etc. *)
end

module ListStack : S

module CustomStack : S

(********************************)
(* stack.ml *)
module type S = sig
  type 'a t
  val empty : 'a t
  val push : 'a -> 'a t -> 'a t
  (* etc. *)
end

module ListStack : S = struct
  type 'a t = 'a list
  let empty = []
  let push = List.cons
  (* etc. *)
end

module CustomStack : S = struct
  (* omitted *)
end
```

<!--
Unfortunately that does mean we've duplicated `Stack.S` in both the interface
and implementation files. There's no way to automatically "import" an already
declared module type from a `.mli` file into the corresponding `.ml` file.
-->

遗憾的是，这确实意味着我们在接口文件和实现文件中重复定义了 `Stack.S`。
目前没有办法自动将 `.mli` 文件中已声明的模块类型「导入」到对应的 `.ml` 文件中。
