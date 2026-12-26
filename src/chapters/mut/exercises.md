<!--
# Exercises
-->

# 练习

{{ solutions }}

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "mutable fields")}}

<!--
Define an OCaml record type to represent student names and GPAs. It should be
possible to mutate the value of a student's GPA. Write an expression defining a
student with name `"Alice"` and GPA `3.7`. Then write an expression to mutate
Alice's GPA to `4.0`.
-->

定义一个 OCaml 记录体类型来表示学生姓名和 GPA。应该能够修改学生的 GPA 值。编写一个表达式，定义一个姓名为 `"Alice"`、GPA 为 `3.7` 的学生。然后编写一个表达式，将 Alice 的 GPA 修改为 `4.0`。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "refs")}}

<!--
Give OCaml expressions that have the following types.  Use utop to check
your answers.

* `bool ref`
* `int list ref`
* `int ref list`
-->

给出具有以下类型的 OCaml 表达式。使用 utop 检查你的答案。

* `bool ref`
* `int list ref`
* `int ref list`

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "inc fun")}}

<!--
Define a reference to a function as follows:
-->

按如下方式定义一个指向函数的引用：

```ocaml
let inc = ref (fun x -> x + 1)
```

<!--
Write code that uses `inc` to produce the value `3110`.
-->

编写使用 `inc` 生成值 `3110` 的代码。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "addition assignment")}}

<!--
The C language and many languages derived from it, such as Java, has an
*addition assignment* operator written `a += b` and meaning `a = a + b`.
Implement such an operator in OCaml; its type should be
`int ref -> int -> unit`. Here's some code to get you started:
-->

C 语言以及许多衍生自它的语言（如 Java）都有一个【加法赋值|Addition Assignment】运算符，写作 `a += b`，含义为 `a = a + b`。在 OCaml 中实现这样一个运算符；它的类型应该是 `int ref -> int -> unit`。下面是一些帮你开始的代码：

```ocaml
let ( +:= ) x y = ...
```

<!--
And here's an example usage:
-->

下面是一个使用示例：

```ocaml
# let x = ref 0;;
# x +:= 3110;;
# !x;;
- : int = 3110
```

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "physical equality")}}

<!--
Define `x`, `y`, and `z` as follows:
-->

按如下方式定义 `x`、`y` 和 `z`：

```ocaml
let x = ref 0
let y = x
let z = ref 0
```

<!--
Predict the value of the following series of expressions:
-->

预测以下一系列表达式的值：

```ocaml
# x == y;;
# x == z;;
# x = y;;
# x = z;;
# x := 1;;
# x = y;;
# x = z;;
```

<!--
Check your answers in utop.
-->

在 utop 中检查你的答案。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "norm")}}

<!--
The [Euclidean norm][norm] of an $n$-dimensional vector
$x = (x_1, \ldots, x_n)$ is written $|x|$ and is defined to be
-->

$n$ 维向量 $x = (x_1, \ldots, x_n)$ 的[【欧几里得范数|Euclidean Norm】][norm]写作 $|x|$，定义为：

$$\sqrt{x_1^2 + \cdots + x_n^2}.$$

[norm]: https://en.wikipedia.org/wiki/Norm_(mathematics)#Euclidean_norm

<!--
Write a function `norm : vector -> float` that computes the
Euclidean norm of a vector, where `vector` is defined as follows:
-->

编写一个函数 `norm : vector -> float` 来计算向量的欧几里得范数，其中 `vector` 定义如下：

```
(* AF: the float array [| x1; ...; xn |] represents the
 *     vector (x1, ..., xn)
 * RI: the array is non-empty *)
type vector = float array
```

<!--
Your function should not mutate the input array. *Hint: although your first
instinct might be to reach for a loop, instead try to use `Array.map` and
`Array.fold_left` or `Array.fold_right`.*
-->

你的函数不应该修改输入数组。**提示：虽然你的第一反应可能是使用循环，但请改用 `Array.map` 和 `Array.fold_left` 或 `Array.fold_right`。**

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "normalize")}}

<!--
Every vector $x$ can be *normalized* by dividing each component by
$|x|$; this yields a vector with norm 1:
-->

每个向量 $x$ 都可以通过将每个分量除以 $|x|$ 来进行【归一化|Normalized】；这会得到一个范数为 1 的向量：

$$
\left(\frac{x_1}{|x|}, \ldots, \frac{x_n}{|x|}\right) .
$$

<!--
Write a function `normalize : vector -> unit` that normalizes a vector "in
place" by mutating the input array. Here's a sample usage:
-->

编写一个函数 `normalize : vector -> unit`，通过修改输入数组来「原地」归一化向量。下面是一个使用示例：

```ocaml
# let a = [|1.; 1.|];;
val a : float array = [|1.; 1.|]

# normalize a;;
- : unit = ()

# a;;
- : float array = [|0.7071...; 0.7071...|]
```

<!--
*Hint:  `Array.iteri`.*
-->

**提示：`Array.iteri`。**

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "norm loop")}}

<!--
Modify your implementation of `norm` to use a loop. Here is pseudocode for what
you should do:
-->

修改 `norm` 的实现以使用循环。下面是你应该执行的伪代码：

```text
initialize norm to 0.0
loop through array
  add to norm the square of the current array component
return sqrt of norm
```

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "normalize loop")}}

<!--
Modify your implementation of `normalize` to use a loop.
-->

修改 `normalize` 的实现以使用循环。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "init matrix")}}

<!--
The `Array` module contains two functions for creating an array: `make` and
`init`. `make` creates an array and fills it with a default value, while `init`
creates an array and uses a provided function to fill it in. The library also
contains a function `make_matrix` for creating a two-dimensional array, but it
does not contain an analogous `init_matrix` to create a matrix using a function
for initialization.
-->

`Array` 模块包含两个用于创建数组的函数：`make` 和 `init`。`make` 创建一个数组并用默认值填充它，而 `init` 创建一个数组并使用提供的函数来填充它。该库还包含一个用于创建二维数组的函数 `make_matrix`，但没有类似的 `init_matrix` 来使用函数初始化创建矩阵。

<!--
Write a function `init_matrix : int -> int -> (int -> int -> 'a) -> 'a array
array` such that `init_matrix n o f` creates and returns an `n` by `o` matrix
`m` with `m.(i).(j) = f i j` for all `i` and `j` in bounds.
-->

编写一个函数 `init_matrix : int -> int -> (int -> int -> 'a) -> 'a array array`，使得 `init_matrix n o f` 创建并返回一个 `n` 行 `o` 列的矩阵 `m`，对于所有在边界内的 `i` 和 `j`，满足 `m.(i).(j) = f i j`。

<!--
See the documentation for [`make_matrix`](https://v2.ocaml.org/api/Array.html#VALmake_matrix) for more information on the
representation of matrices as arrays.
-->

有关将矩阵表示为数组的更多信息，请参阅 [`make_matrix`](https://v2.ocaml.org/api/Array.html#VALmake_matrix) 的文档。
