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
# Module Type Constraints
-->

# 模块类型约束

<!--
We have extolled the virtues of encapsulation. Now we're going to do something
that might seem counter-intuitive: selectively violate encapsulation.
-->

我们已经赞颂了封装的诸多优点。现在我们要做一件可能看起来违反直觉的事情：
有选择地打破封装。

<!--
As a motivating example, here is a module type that represents values that
support the usual addition and multiplication operations from arithmetic, or more precisely, a *[ring][]*:
-->

作为一个引入示例，下面是一个模块类型，表示支持算术中常规加法和乘法运算的值，
或者更精确地说，一个[【环|Ring】][ring]：

[ring]: https://en.wikipedia.org/wiki/Ring_(mathematics)

```{code-cell} ocaml
module type Ring = sig
  type t
  val zero : t
  val one : t
  val ( + ) : t -> t -> t
  val ( * ) : t -> t -> t
  val ( ~- ) : t -> t  (* additive inverse *)
  val to_string : t -> string
end
```

<!--
Recall that we must write `( * )` instead of `(*)` because the latter would be
parsed as beginning a comment. And we write the `~` in `( ~- )` to indicate a
*unary* operator.
-->

回想一下，我们必须写 `( * )` 而非 `(*)`，因为后者会被解析为注释的开始。
而我们在 `( ~- )` 中写 `~` 是为了表示一个【一元|Unary】运算符。

<!--
This is a bit weird of an example. We don't normally think of numbers as a data
structure. But what is a data structure except for a set of values and
operations on them? The `Ring` module type makes it clear that's what we have.
-->

这个例子有点奇特。我们通常不会把数字看作一种数据结构。
但是，数据结构不就是一组值以及作用在它们上面的操作吗？
`Ring` 模块类型清楚地表明了这正是我们所拥有的东西。

<!--
Here is a module that implements that module type:
-->

下面是实现该模块类型的一个模块：

```{code-cell} ocaml
module IntRing : Ring = struct
  type t = int
  let zero = 0
  let one = 1
  let ( + ) = Stdlib.( + )
  let ( * ) = Stdlib.( * )
  let ( ~- ) = Stdlib.( ~- )
  let to_string = string_of_int
end
```

<!--
Because `t` is abstract, the toplevel can't give us good output about what the
sum of one and one is:
-->

因为 `t` 是抽象的，顶层环境无法很好地输出 1 加 1 的和是多少：

```{code-cell} ocaml
IntRing.(one + one)
```

<!--
But we could convert it to a string:
-->

但我们可以将其转换为字符串：

```{code-cell} ocaml
IntRing.(one + one |> to_string)
```

<!--
We could even install a pretty printer to avoid having to manually call
`to_string`:
-->

我们甚至可以安装一个美观打印器，以避免手动调用 `to_string`：

```{code-cell} ocaml
let pp_intring fmt i =
  Format.fprintf fmt "%s" (IntRing.to_string i);;

#install_printer pp_intring;;

IntRing.(one + one)
```

<!--
We could implement other kinds of rings, too:
-->

我们也可以实现其他种类的环：

```{code-cell} ocaml
module FloatRing : Ring = struct
  type t = float
  let zero = 0.
  let one = 1.
  let ( + ) = Stdlib.( +. )
  let ( * ) = Stdlib.( *. )
  let ( ~- ) = Stdlib.( ~-. )
  let to_string = string_of_float
end
```

<!--
Then we'd have to install a printer for it, too:
-->

然后我们也必须为它安装一个打印器：

```{code-cell} ocaml
let pp_floatring fmt f =
  Format.fprintf fmt "%s" (FloatRing.to_string f);;

#install_printer pp_floatring;;

FloatRing.(one + one)
```

<!--
Was there really a need to make type `t` abstract in the ring examples above?
Arguably not. And if it were not abstract, we wouldn't have to go to the trouble
of converting abstract values into strings, or installing printers. Let's pursue
that idea, next.
-->

在上面的环示例中，真的有必要把类型 `t` 设为抽象吗？可以说并没有必要。
如果它不是抽象的，我们就不必费事把抽象值转换成字符串，或者安装打印器了。
接下来，让我们沿着这个思路继续探索。

<!--
## Specializing Module Types
-->

## 特化模块类型

<!--
In the past, we've seen that we can leave off the module type annotation,
then do a separate check to make sure the structure satisfies the signature:
-->

以前我们见过，可以省去模块类型标注，然后再单独做一次检查，
以确保结构满足签名：

```{code-cell} ocaml
:tags: ["hide-output"]
module IntRing = struct
  type t = int
  let zero = 0
  let one = 1
  let ( + ) = Stdlib.( + )
  let ( * ) = Stdlib.( * )
  let ( ~- ) = Stdlib.( ~- )
  let to_string = string_of_int
end

module _ : Ring = IntRing
```

```{code-cell} ocaml
IntRing.(one + one)
```

<!--
There's a more sophisticated way of accomplishing the same goal. We can
specialize the `Ring` module type to specify that `t` must be `int` or `float`.
We do that by adding a *constraint* using the `with` keyword:
-->

还有一种更精巧的方式可以达到同样的目的。我们可以特化 `Ring` 模块类型，
指定 `t` 必须是 `int` 或 `float`。我们通过使用 `with` 关键字添加【约束|Constraint】来实现这一点：

```{code-cell} ocaml
module type INT_RING = Ring with type t = int
```

<!--
Note how the `INT_RING` module type now specifies that `t` and `int` are the
same type. It exposes or *shares* that fact with the world, so we could
call these "sharing constraints."
-->

请注意，`INT_RING` 模块类型现在指定了 `t` 和 `int` 是同一个类型。
它向外界暴露或【共享|Share】了这一事实，因此我们可以称之为「共享约束」（sharing constraint）。

<!--
Now `IntRing` can be given that module type:
-->

现在可以赋予 `IntRing` 该模块类型：

```{code-cell} ocaml
module IntRing : INT_RING = struct
  type t = int
  let zero = 0
  let one = 1
  let ( + ) = Stdlib.( + )
  let ( * ) = Stdlib.( * )
  let ( ~- ) = Stdlib.( ~- )
  let to_string = string_of_int
end
```

<!--
And since the equality of `t` and `int` is exposed, the toplevel can print
values of type `t` without any help needed from a pretty printer:
-->

并且由于 `t` 与 `int` 的相等性已经暴露，顶层环境无需借助美观打印器即可打印类型为 `t` 的值：

```{code-cell} ocaml
IntRing.(one + one)
```

<!--
Programmers can even mix and match built-in `int` values with those provided
by `IntRing`:
-->

程序员甚至可以将内置的 `int` 值与 `IntRing` 提供的值混用：

```{code-cell} ocaml
IntRing.(1 + one)
```

<!--
The same can be done for floats:
-->

对浮点数也可以做同样的处理：

```{code-cell} ocaml
module type FLOAT_RING = Ring with type t = float

module FloatRing : FLOAT_RING = struct
  type t = float
  let zero = 0.
  let one = 1.
  let ( + ) = Stdlib.( +. )
  let ( * ) = Stdlib.( *. )
  let ( ~- ) = Stdlib.( ~-. )
  let to_string = string_of_float
end
```

<!--
It turns out there's no need to separately define `INT_RING` and `FLOAT_RING`.
The `with` keyword can be used as part of the `module` definition, though the
syntax becomes a little harder to read because of the proximity of the two `=`
signs:
-->

实际上，没有必要单独定义 `INT_RING` 和 `FLOAT_RING`。
`with` 关键字可以直接用作 `module` 定义的一部分，
不过由于两个 `=` 号靠得很近，语法可读性会稍微差一点：

```{code-cell} ocaml
module FloatRing : Ring with type t = float = struct
  type t = float
  let zero = 0.
  let one = 1.
  let ( + ) = Stdlib.( +. )
  let ( * ) = Stdlib.( *. )
  let ( ~- ) = Stdlib.( ~-. )
  let to_string = string_of_float
end
```

<!--
## Constraints
-->

## 约束

<!--
**Syntax.**
-->

**语法**

<!--
There are two sorts of constraints. One is the sort we saw above, with `type`
equations:

- `T with type x = t`, where `T` is a module type, `x` is a type name, and
  `t` is a type.
-->

约束有两种。一种是我们上面看到的带有 `type` 等式的约束：

- `T with type x = t`，其中 `T` 是模块类型，`x` 是类型名，`t` 是类型。

<!--
The other sort is a `module` equation, which is syntactic sugar for specifying
the equality of *all* types in the two modules:

- `T with module M = N`, where `M` and `N` are module names.
-->

另一种是 `module` 等式，它是用于指定两个模块中**所有**类型相等的语法糖：

- `T with module M = N`，其中 `M` 和 `N` 是模块名。

<!--
Multiple constraints can be added with the `and` keyword:

- `T with constraint1 and constraint2 and ... constraintN`
-->

可以使用 `and` 关键字添加多个约束：

- `T with constraint1 and constraint2 and ... constraintN`

<!--
**Static semantics.**
-->

**静态语义**

<!--
The constrained module type `T with type x = t` is the same as `T`, except that
the declaration of `type x` inside `T` is replaced by `type x = t`. For example,
compare the two signatures output below:
-->

带约束的模块类型 `T with type x = t` 与 `T` 相同，只是 `T` 内部的声明 `type x`
被替换为了 `type x = t`。例如，比较下面输出的两个签名：

```{code-cell} ocaml
module type T = sig type t end
module type U = T with type t = int
```

<!--
Likewise, `T with module M = N` is the same as `T`, except that the any
declaration `type x` inside the module type of `M` is replaced by
`type x = N.x`. (And the same recursively for any nested modules.) It takes more
work to give and understand this example:
-->

类似地，`T with module M = N` 与 `T` 相同，只是 `M` 的模块类型中的任何声明 `type x`
都被替换为 `type x = N.x`（对于任何嵌套模块也递归地应用同样规则）。
下面这个例子需要多花些功夫来给出和理解：

```{code-cell} ocaml
module type XY = sig
  type x
  type y
end

module type T = sig
  module A : XY
end

module B = struct
  type x = int
  type y = float
end

module type U = T with module A = B

module C : U = struct
  module A = struct
    type x = int
    type y = float
    let x = 42
  end
end
```

<!--
Focus on the output for module type `U`. Notice that the types of `x` and `y` in
it have become `int` and `float` because of the `module A = B` constraint. Also
notice how modules `B` and `C.A` are *not* the same module; the latter has an
extra item `x` in it. So the syntax `module A = B` is potentially confusing. The
constraint is not specifying that the two *modules* are the same. Rather, it
specifies that all their *types* are constrained to be equal.
-->

重点观察模块类型 `U` 的输出。请注意，由于 `module A = B` 约束，
其中 `x` 和 `y` 的类型变成了 `int` 和 `float`。
另请注意，模块 `B` 和 `C.A` **并不是**同一个模块；后者多了一个项 `x`。
因此 `module A = B` 这个语法可能会引起混淆。
该约束并不是规定两个**模块**相同，而是规定它们所有的**类型**都被约束为相等。

<!--
**Dynamic semantics.**
-->

**动态语义**

<!--
There are no dynamic semantics for constraints, because they are only for type
checking.
-->

约束没有动态语义，因为它们仅用于类型检查。
