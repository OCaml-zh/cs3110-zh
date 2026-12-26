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
# Arrays and Loops
-->

# 数组与循环

{{ video_embed | replace("%%VID%%", "-k4rM1viJH4")}}

<!--
Arrays are fixed-length mutable sequences with constant-time access and update.
So they are similar in various ways to refs, lists, and tuples. Like refs, they
are mutable. Like lists, they are (finite) sequences. Like tuples, their length
is fixed in advance and cannot be resized.
-->

【数组|Array】是具有常数时间访问和更新能力的定长可变序列。因此，它们在各个方面与引用、列表和元组相似。像引用一样，它们是可变的。像列表一样，它们是（有限）序列。像元组一样，它们的长度预先固定且无法调整大小。

<!--
The syntax for arrays is similar to lists:
-->

数组的语法与列表相似：

```{code-cell} ocaml
let v = [|0.; 1.|]
```

<!--
That code creates an array whose length is fixed to be 2 and whose contents are
initialized to `0.` and `1.`. The keyword `array` is a type constructor, much
like `list`.
-->

这段代码创建了一个长度固定为 2 且内容初始化为 `0.` 和 `1.` 的数组。关键字 `array` 是一个类型构造子，非常类似于 `list`。

<!--
Later those contents can be changed using the `<-` operator:
-->

之后可以使用 `<-` 运算符更改这些内容：

```{code-cell} ocaml
v.(0) <- 5.
```

```{code-cell} ocaml
v
```

<!--
As you can see in that example, indexing into an array uses the syntax
`array.(index)`, where the parentheses are mandatory.
-->

正如你在该示例中所见，对数组进行【索引|Index】使用语法 `array.(index)`，其中括号是强制性的。

<!--
The [`Array` module][array] has many useful functions on arrays.
-->

[`Array` 模块][array]中有许多用于操作数组的实用函数。

[array]: https://ocaml.org/api/Array.html

<!--
**Syntax.**
-->

**语法**

<!--
* Array creation: `[|e0; e1; ...; en|]`

* Array indexing: `e1.(e2)`

* Array assignment: `e1.(e2) <- e3`
-->

* 创建数组：`[|e0; e1; ...; en|]`
* 数组索引：`e1.(e2)`
* 数组赋值：`e1.(e2) <- e3`

<!--
**Dynamic semantics.**
-->

**动态语义**

<!--
* To evaluate `[|e0; e1; ...; en|]`, evaluate each `ei` to a value `vi`, create
  a new array of length `n+1`, and store each value in the array at its index.

* To evaluate `e1.(e2)`, evaluate `e1` to an array value `v1`, and `e2` to an
  integer `v2`. If `v2` is not within the bounds of the array (i.e., `0` to
  `n-1`, where `n` is the length of the array), raise `Invalid_argument`.
  Otherwise, index into `v1` to get the value `v` at index `v2`, and return `v`.

* To evaluate `e1.(e2) <- e3`, evaluate each expression `ei` to a value `vi`.
  Check that `v2` is within bounds, as in the semantics of indexing. Mutate the
  element of `v1` at index `v2` to be `v3`.
-->

* 对 `[|e0; e1; ...; en|]` 求值：将每个 `ei` 求值为值 `vi`，创建一个长度为 `n+1` 的新数组，并将每个值存储到数组中对应的索引处。

* 对 `e1.(e2)` 求值：将 `e1` 求值为数组值 `v1`，将 `e2` 求值为整数 `v2`。如果 `v2` 不在数组的边界范围内（即 `0` 到 `n-1`，其中 `n` 是数组长度），则引发 `Invalid_argument`。否则，索引 `v1` 以获取索引 `v2` 处的值 `v`，并返回 `v`。

* 对 `e1.(e2) <- e3` 求值：将每个表达式 `ei` 求值为值 `vi`。像索引语义那样检查 `v2` 是否在边界范围内。将 `v1` 中索引 `v2` 处的元素修改为 `v3`。

<!--
**Static semantics.**
-->

**静态语义**

<!--
* `[|e0; e1; ...; en|] : t array` if `ei : t` for all the `ei`.

* `e1.(e2) : t` if `e1 : t array` and `e2 : int`.

* `e1.(e2) <- e3 : unit` if `e1 : t array` and `e2 : int` and `e3 : t`.
-->

* 如果对于所有 `ei` 都有 `ei : t`，则 `[|e0; e1; ...; en|] : t array`。
* 如果 `e1 : t array` 且 `e2 : int`，则 `e1.(e2) : t`。
* 如果 `e1 : t array`、`e2 : int` 且 `e3 : t`，则 `e1.(e2) <- e3 : unit`。

<!--
**Loops.**
-->

**循环**

<!--
OCaml has while loops and for loops. Their syntax is as follows:
-->

OCaml 有 while 【循环|Loop】和 for 循环。它们的语法如下：

```ocaml
while e1 do e2 done
for x=e1 to e2 do e3 done
for x=e1 downto e2 do e3 done
```

<!--
Each of these three expressions evaluates the expression between `do` and `done`
for each iteration of the loop; `while` loops terminate when `e1` becomes false;
`for` loops execute once for each integer from `e1` to `e2`; `for..to` loops
evaluate starting at `e1` and incrementing `x` each iteration; `for..downto`
loops evaluate starting at `e1` and decrementing `x` each iteration. All three
expressions evaluate to `()` after the termination of the loop. Because they
always evaluate to `()`, they are less general than folds, maps, or recursive
functions.
-->

这三个表达式中的每一个都会在循环的每次迭代中对 `do` 和 `done` 之间的表达式求值；`while` 循环在 `e1` 变为 false 时终止；`for` 循环对从 `e1` 到 `e2` 的每个整数各执行一次；`for..to` 循环从 `e1` 开始求值并在每次迭代中递增 `x`；`for..downto` 循环从 `e1` 开始求值并在每次迭代中递减 `x`。这三个表达式在循环终止后都求值为 `()`。因为它们总是求值为 `()`，所以不如折叠、映射或递归函数通用。

<!--
Loops are themselves not inherently mutable, but they are most often used in
conjunction with mutable features like arrays&mdash;typically, the body of the
loop causes side effects. We can also use functions like `Array.iter`,
`Array.map`, and `Array.fold_left` instead of loops.
-->

循环本身并非固有可变，但它们最常与数组等可变特性结合使用——通常，循环体产生副作用。我们也可以使用 `Array.iter`、`Array.map` 和 `Array.fold_left` 等函数来代替循环。

{{ video_embed | replace("%%VID%%", "GkIgGhqHI7M")}}
