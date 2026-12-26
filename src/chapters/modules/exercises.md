<!--
# Exercises
-->

# 练习

{{ solutions }}

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "complex synonym")}}

<!--
Here is a module type for complex numbers, which have a real and imaginary
component:
-->

下面是一个复数的模块类型，复数包含实部和虚部分量：

```ocaml
module type ComplexSig = sig
  val zero : float * float
  val add : float * float -> float * float -> float * float
end
```

<!--
Improve that code by adding `type t = float * float`. Show how the signature can
be written more tersely because of the type synonym.
-->

通过添加 `type t = float * float` 来改进上述代码。
展示如何借助该类型同义词将签名写得更加简洁。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "complex encapsulation")}}

<!--
Here is a module for the module type from the previous exercise:
-->

下面是实现上一道练习中模块类型的一个模块：

```ocaml
module Complex : ComplexSig = struct
  type t = float * float
  let zero = (0., 0.)
  let add (r1, i1) (r2, i2) = r1 +. r2, i1 +. i2
end
```

<!--
Investigate what happens if you make the following changes (each
independently), and explain why any errors arise:

- remove `zero` from the structure
- remove `add` from the signature
- change `zero` in the structure to `let zero = 0, 0`
-->

研究如果你分别独立地做出以下修改会发生什么，并解释产生任何错误的原因：

- 从结构中移除 `zero`
- 从签名中移除 `add`
- 将结构中的 `zero` 改为 `let zero = 0, 0`

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "big list queue")}}

<!--
Use the following code to create `ListQueue` of exponentially increasing length:
10, 100, 1000, etc. How big of a queue can you create before there is a
noticeable delay? How big until there's a delay of at least 10 seconds? (Note:
you can abort utop computations with Ctrl-C.)
-->

使用以下代码创建长度呈指数级增长的 `ListQueue`：10、100、1000 等。
在出现明显延迟之前，你能创建多大的队列？多大时会出现至少 10 秒的延迟？
（注意：你可以按 Ctrl-C 中止 utop 的计算。）

```ocaml
(** Creates a ListQueue filled with [n] elements. *)
let fill_listqueue n =
  let rec loop n q =
    if n = 0 then q
    else loop (n - 1) (ListQueue.enqueue n q) in
  loop n ListQueue.empty
```

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "big batched queue")}}

<!--
Use the following function to create `BatchedQueue` of exponentially increasing
length:
-->

使用以下函数创建长度呈指数级增长的 `BatchedQueue`：

```ocaml
let fill_batchedqueue n =
  let rec loop n q =
    if n = 0 then q
    else loop (n - 1) (BatchedQueue.enqueue n q) in
  loop n BatchedQueue.empty
```

<!--
Now how big of a queue can you create before there's a delay of at least 10
seconds?
-->

现在，在出现至少 10 秒的延迟之前，你能创建多大的队列？

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "queue efficiency")}}

<!--
Compare the implementations of `enqueue` in `ListQueue` vs. `BatchedQueue`.
Explain in your own words why the efficiency of `ListQueue.enqueue` is linear
time in the length of the queue. *Hint: consider the `@` operator.* Then explain
why adding $n$ elements to the queue takes time that is quadratic in $n$.
-->

比较 `ListQueue` 和 `BatchedQueue` 中 `enqueue` 的实现。
用你自己的话解释为什么 `ListQueue.enqueue` 的时间复杂度与队列长度呈线性关系。
**提示：考虑 `@` 运算符。** 然后解释为什么向队列添加 $n$ 个元素需要与 $n$ 呈平方关系的时间。

<!--
Now consider `BatchedQueue.enqueue`. Suppose that the queue is in a state where
it has never had any elements dequeued. Explain in your own words why
`BatchedQueue.enqueue` is constant time. Then explain why adding $n$ elements
to the queue takes time that is linear in $n$.
-->

现在考虑 `BatchedQueue.enqueue`。假设队列处于从未有任何元素出队的状态。
用你自己的话解释为什么 `BatchedQueue.enqueue` 是常数时间的。
然后解释为什么向队列添加 $n$ 个元素需要与 $n$ 呈线性关系的时间。

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "binary search tree map")}}

<!--
Write a module `BstMap` that implements the `Map` module type using a binary
search tree type. *Binary trees* were covered earlier when we discussed
algebraic data types. A binary *search* tree (BST) is a binary tree that obeys
the following *BST Invariant*:

> For any node *n*, every node in the left subtree of *n* has a value less than
> *n*'s value, and every node in the right subtree of *n* has a value greater
> than *n*'s value.

Your nodes should store pairs of keys and values. The keys should be ordered by
the BST Invariant. Based on that invariant, you will always know whether to look
left or right in a tree to find a particular key.
-->

编写一个使用二叉搜索树类型实现 `Map` 模块类型的模块 `BstMap`。
我们在之前讨论代数数据类型时介绍过【二叉树|Binary Tree】。
二叉**搜索**树（BST）是满足以下【BST 不变式|BST Invariant】的二叉树：

> 对于任意节点 **n**，**n** 的左子树中的每个节点的值都小于 **n** 的值，
> 且 **n** 的右子树中的每个节点的值都大于 **n** 的值。

你的节点应当存储键和值的偶对。键应当按照 BST 不变式排序。
基于该不变式，你总能知道在树中应该向左还是向右查找某个特定的键。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "fraction")}}

<!--
Write a module that implements the `Fraction` module type below:
-->

编写一个实现以下 `Fraction` 模块类型的模块：

```ocaml
module type Fraction = sig
  (* A fraction is a rational number p/q, where q != 0. *)
  type t

  (** [make n d] represents n/d, a fraction with 
      numerator [n] and denominator [d].
      Requires d <> 0. *)
  val make : int -> int -> t

  val numerator : t -> int
  val denominator : t -> int
  val to_string : t -> string
  val to_float : t -> float

  val add : t -> t -> t
  val mul : t -> t -> t
end
```

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "fraction reduced")}}

<!--
Modify your implementation of `Fraction` to ensure these invariants hold for
every value `v` of type `t` that is returned from `make`, `add`, and `mul`:

1. `v` is in *[reduced form][irreducible]*

2. the denominator of `v` is positive
-->

修改你的 `Fraction` 实现，确保从 `make`、`add` 和 `mul` 返回的每一个类型为 `t`
的值 `v` 都满足以下不变式：

1. `v` 处于[【最简形式|Reduced Form】][irreducible]

2. `v` 的分母为正数

<!--
For the first invariant, you might find this implementation of Euclid's
algorithm to be helpful:
-->

对于第一个不变式，以下欧几里得算法的实现可能会对你有所帮助：

```ocaml
(** [gcd x y] is the greatest common divisor of [x] and [y].
    Requires: [x] and [y] are positive. *)
let rec gcd x y =
  if x = 0 then y
  else if (x < y) then gcd (y - x) x
  else gcd y (x - y)
```

[irreducible]: https://en.wikipedia.org/wiki/Irreducible_fraction

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "make char map")}}

<!--
To create a standard library map, we first have to use the `Map.Make` functor to
produce a module that is specialized for the type of keys we want. Type the
following in utop:
-->

要创建标准库映射，我们首先必须使用 `Map.Make` 函子来生成一个专门针对所需键类型的模块。
在 utop 中输入以下内容：

```ocaml
# module CharMap = Map.Make(Char);;
```

<!--
The output tells you that a new module named `CharMap` has been defined, and it
gives you a signature for it. Find the values `empty`, `add`, and `remove` in
that signature. Explain their types in your own words.
-->

输出会告诉你已定义了一个名为 `CharMap` 的新模块，并给出了它的签名。
在该签名中找到值 `empty`、`add` 和 `remove`。用你自己的话解释它们的类型。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "char ordered")}}

<!--
The `Map.Make` functor requires its input module to match the `Map.OrderedType`
signature. Look at [that signature][ord] as well as the
[signature for the `Char` module][char]. Explain in your own words why we are
allowed to pass `Char` as an argument to `Map.Make`.
-->

`Map.Make` 函子要求其输入模块匹配 `Map.OrderedType` 签名。
查看[该签名][ord]以及 [`Char` 模块的签名][char]。
用你自己的话解释为什么我们能够将 `Char` 作为参数传递给 `Map.Make`。

[ord]: https://ocaml.org/api/Map.OrderedType.html
[char]: https://ocaml.org/api/Char.html

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "use char map")}}

<!--
Using the `CharMap` you just made, create a map that contains the following
bindings:

* `'A'` maps to `"Alpha"`
* `'E'` maps to `"Echo"`
* `'S'` maps to `"Sierra"`
* `'V'` maps to `"Victor"`

Use `CharMap.find` to find the binding for `'E'`.

Now remove the binding for `'A'`. Use `CharMap.mem` to find whether `'A'` is
still bound.

Use the function `CharMap.bindings` to convert your map into an association
list.
-->

使用你刚刚创建的 `CharMap`，创建一个包含以下绑定的映射：

* `'A'` 映射到 `"Alpha"`
* `'E'` 映射到 `"Echo"`
* `'S'` 映射到 `"Sierra"`
* `'V'` 映射到 `"Victor"`

使用 `CharMap.find` 查找 `'E'` 的绑定。

现在移除 `'A'` 的绑定。使用 `CharMap.mem` 检查 `'A'` 是否仍然存在绑定。

使用函数 `CharMap.bindings` 将你的映射转换为关联列表。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "bindings")}}

<!--
Investigate the [documentation of the `Map.S`][map.s] signature to find the
specification of `bindings`. Which of these expressions will return the same
association list?

1. `CharMap.(empty |> add 'x' 0 |> add 'y' 1 |> bindings)`

2. `CharMap.(empty |> add 'y' 1 |> add 'x' 0 |> bindings)`

3. `CharMap.(empty |> add 'x' 2 |> add 'y' 1 |> remove 'x' |> add 'x' 0 |> bindings)`

Check your answer in utop.
-->

查阅 [`Map.S` 签名的文档][map.s]，找到 `bindings` 的规约。
以下哪些表达式将返回相同的关联列表？

1. `CharMap.(empty |> add 'x' 0 |> add 'y' 1 |> bindings)`

2. `CharMap.(empty |> add 'y' 1 |> add 'x' 0 |> bindings)`

3. `CharMap.(empty |> add 'x' 2 |> add 'y' 1 |> remove 'x' |> add 'x' 0 |> bindings)`

在 utop 中验证你的答案。

[map.s]: https://ocaml.org/api/Map.S.html


<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "date order")}}

<!--
Here is a type for dates:
-->

下面是一个表示日期的类型：

```ocaml
type date = {month : int; day : int}
```

<!--
For example, March 31st would be represented as `{month = 3; day = 31}`. Our
goal in the next few exercises is to implement a map whose keys have type
`date`.
-->

例如，3 月 31 日将表示为 `{month = 3; day = 31}`。
我们在接下来几道练习中的目标是实现一个键类型为 `date` 的映射。

<!--
Obviously it's possible to represent invalid dates with type `date`&mdash;for
example, `{ month=6; day=50 }` would be June 50th, which is
[not a real date][parksandrec]. The behavior of your code in the exercises below
is unspecified for invalid dates.
-->

显然，类型 `date` 可能会表示无效的日期——例如，`{ month=6; day=50 }` 表示 6 月 50 日，
这[并不是一个真实的日期][parksandrec]。在下面的练习中，代码对于无效日期的行为不做规定。

[parksandrec]: http://nbcparksandrec.tumblr.com/post/46760908046/march-31st-is-a-day

<!--
To create a map over dates, we need a module that we can pass as input to
`Map.Make`. That module will need to match the `Map.OrderedType` signature.
Create such a module. Here is some code to get you started:
-->

要创建一个以日期为键的映射，我们需要一个可以作为输入传递给 `Map.Make` 的模块。
该模块需要匹配 `Map.OrderedType` 签名。请创建这样一个模块。
下面是一些起始代码：

```ocaml
module Date = struct
  type t = date
  let compare ...
end
```

<!--
Recall the [specification of `compare`][ord] in `Map.OrderedType` as you write
your `Date.compare` function.
-->

编写 `Date.compare` 函数时，请回忆 `Map.OrderedType` 中 [`compare` 的规约][ord]。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "calendar")}}

<!--
Use the `Map.Make` functor with your `Date` module to create a `DateMap` module.
Then define a `calendar` type as follows:
-->

将 `Map.Make` 函子与你的 `Date` 模块结合使用，创建一个 `DateMap` 模块。
然后按如下方式定义一个 `calendar` 类型：

```ocaml
type calendar = string DateMap.t
```

<!--
The idea is that `calendar` maps a `date` to the name of an event occurring on
that date.

Using the functions in the `DateMap` module, create a calendar with a few
entries in it, such as birthdays or anniversaries.
-->

其思想是 `calendar` 将一个 `date` 映射到在该日期发生的事件名称。

使用 `DateMap` 模块中的函数，创建一个包含若干条目（如生日或纪念日）的日历。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "print calendar")}}

<!--
Write a function `print_calendar : calendar -> unit` that prints each entry in a
calendar in a format similar to the inspiring examples in the previous exercise.
*Hint: use `DateMap.iter`, which is documented in the
[`Map.S` signature][map.s].*
-->

编写一个函数 `print_calendar : calendar -> unit`，以类似上一道练习中示例的格式
打印日历中的每一个条目。**提示：使用 `DateMap.iter`，其文档见 [`Map.S` 签名][map.s]。**

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "is for")}}

<!--
Write a function `is_for : string CharMap.t -> string CharMap.t` that given an
input map with bindings from $k_1$ to $v_1$, ..., $k_n$ to $v_n$, produces an
output map with the same keys, but where each key $k_i$ is now bound to the
string "$k_i$ is for $v_i$". For example, if `m` maps `'a'` to `"apple"`, then
`is_for m` would map `'a'` to `"a is for apple"`. *Hint: there is a one-line
solution that uses a function from the `Map.S` signature. To convert a character
to a string, you could use `String.make`. An even fancier way would be to use
`Printf.sprintf`.*
-->

编写一个函数 `is_for : string CharMap.t -> string CharMap.t`，
给定一个包含从 $k_1$ 到 $v_1$、……、$k_n$ 到 $v_n$ 绑定的输入映射，
生成一个具有相同键的输出映射，但其中每个键 $k_i$ 现在绑定到字符串 `"$k_i$ is for $v_i$"`。
例如，如果 `m` 将 `'a'` 映射到 `"apple"`，那么 `is_for m` 会将 `'a'` 映射到 `"a is for apple"`。
**提示：使用 `Map.S` 签名中的一个函数可以一行解决。要将字符转换为字符串，可以使用 `String.make`。
更巧妙的方法是使用 `Printf.sprintf`。**

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "first after")}}

<!--
Write a function `first_after : calendar -> Date.t -> string` that returns the
name of the first event that occurs strictly after the given date. If there is
no such event, the function should raise `Not_found`, which is an exception
already defined in the standard library. *Hint: you can do this in one-line by using a function or two from the `Map.S` signature.*
-->

编写一个函数 `first_after : calendar -> Date.t -> string`，
返回严格发生在给定日期之后的第一个事件的名称。如果不存在这样的事件，
函数应引发 `Not_found`（这是标准库中已经定义的一个异常）。
**提示：使用 `Map.S` 签名中的一两个函数，你可以用一行代码完成。**

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "sets")}}

<!--
The standard library `Set` module is quite similar to the `Map` module. Use it
to create a module that represents sets of *case-insensitive strings*. Strings
that differ only in their case should be considered equal by the set. For
example, the sets {"grr", "argh"} and {"aRgh", "GRR"} should be considered the
same, and adding "gRr" to either set should not change the set.
-->

标准库的 `Set` 模块与 `Map` 模块非常相似。
使用它创建一个表示【大小写不敏感字符串|Case-Insensitive String】集合的模块。
仅在大小写上有所不同的字符串应被集合视为相等。
例如，集合 `{"grr", "argh"}` 和 `{"aRgh", "GRR"}` 应被视为相同，
并且向任一集合中添加 `"gRr"` 都不应改变该集合。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "ToString")}}

<!--
Write a module type `ToString` that specifies a signature with an abstract type
`t` and a function `to_string : t -> string`.
-->

编写一个模块类型 `ToString`，它指定一个包含抽象类型 `t` 和函数 `to_string : t -> string` 的签名。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "Print")}}

<!--
Write a functor `Print` that takes as input a module named `M` of type
`ToString`. The module returned by your functor should have exactly one value in
it, `print`, which is a function that takes a value of type `M.t` and prints a
string representation of that value.
-->

编写一个函子 `Print`，它接收一个名为 `M`、类型为 `ToString` 的模块作为输入。
你的函子返回的模块中应当恰好只有一个值 `print`，
它是一个接收类型为 `M.t` 的值并打印该值字符串表示的函数。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "Print Int")}}

<!--
Create a module named `PrintInt` that is the result of applying the functor
`Print` to a new module `Int`. You will need to write `Int` yourself. The type
`Int.t` should be `int`. *Hint: do not seal `Int`.*

Experiment with `PrintInt` in utop. Use it to print the value of an integer.
-->

创建一个名为 `PrintInt` 的模块，它是将函子 `Print` 应用于一个新模块 `Int` 的结果。
你需要自己编写 `Int`。类型 `Int.t` 应为 `int`。**提示：不要密封 `Int`。**

在 utop 中试验 `PrintInt`，用它打印一个整数的值。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "Print String")}}

<!--
Create a module named `PrintString` that is the result of applying the functor
`Print` to a new module `MyString`. You will need to write `MyString` yourself.
*Hint: do not seal `MyString`.*

Experiment with `PrintString` in utop. Use it to print the value of a string.
-->

创建一个名为 `PrintString` 的模块，它是将函子 `Print` 应用于一个新模块 `MyString` 的结果。
你需要自己编写 `MyString`。**提示：不要密封 `MyString`。**

在 utop 中试验 `PrintString`，用它打印一个字符串的值。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "Print Reuse")}}

<!--
Explain in your own words how `Print` has achieved code reuse, albeit a very
small amount.
-->

用你自己的话解释 `Print` 是如何实现代码复用的，尽管复用的代码量非常小。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "Print String reuse revisited")}}

<!--
The `PrintString` module you created above supports just one operation: `print`.
It would be great to have a module that supports all the `String` module
functions in addition to that `print` operation, and it would be super great to
derive such a module without having to copy any code.

Define a module `StringWithPrint`. It should have all the values of the built-in
`String` module. It should also have the `print` operation, which should be
derived from the `Print` functor rather than being copied code. *Hint: use two
`include` statements.*
-->

你上面创建的 `PrintString` 模块只支持一个操作：`print`。
如果能有一个模块在支持 `print` 操作的同时还支持 `String` 模块的所有函数，那就太好了；
而且如果无需复制任何代码就能派生出这样一个模块，那就更棒了。

定义一个模块 `StringWithPrint`。它应当拥有内置 `String` 模块的所有值，
还应当拥有 `print` 操作，且该操作应派生自 `Print` 函子而非复制代码。
**提示：使用两条 `include` 语句。**

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "implementation without interface")}}

<!--
Create a file named `date.ml`.  In it put the following code:
-->

创建一个名为 `date.ml` 的文件，并在其中放入以下代码：

```ocaml
type date = {month : int; day : int}
let make_date month day = {month; day}
let get_month d = d.month
let get_day d = d.day
let to_string d = (string_of_int d.month) ^ "/" ^ (string_of_int d.day)
```

<!--
Also create a dune file:
-->

同时创建一个 dune 文件：

```text
(library
 (name date))
```

<!--
Load the library into utop:
-->

将该库加载到 utop 中：

```console
$ dune utop
```

<!--
In utop, open `Date`, create a date, access its day, and convert it to a string.
-->

在 utop 中，打开 `Date`，创建一个日期，访问它的 `day`，并将其转换为字符串。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "implementation with interface")}}

<!--
After doing the previous exercise, also create a file named `date.mli`. In it
put the following code:
-->

完成上一道练习后，再创建一个名为 `date.mli` 的文件，并在其中放入以下代码：

```ocaml
type date = {month : int; day : int}
val make_date : int -> int -> date
val get_month : date -> int
val get_day : date -> int
val to_string : date -> string
```

<!--
Then re-do the same work as before in utop.
-->

然后在 utop 中重新执行与之前相同的操作。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "implementation with abstracted interface")}}

<!--
After doing the previous two exercises, edit `date.mli` and change the first
declaration in it to the following:
-->

完成前两道练习后，编辑 `date.mli`，将其中的第一个声明改为如下内容：

```ocaml
type date
```

<!--
The type `date` is now abstract. Again re-do the same work in utop. Some of the
responses will change. Explain in your own words those changes.
-->

类型 `date` 现在是抽象的。再次在 utop 中重新执行相同的操作。
部分响应将会发生变化。用你自己的话解释这些变化。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "printer for date")}}

<!--
Add a declaration to `date.mli`:
-->

在 `date.mli` 中添加一条声明：

```ocaml
val format : Format.formatter -> date -> unit
```

<!--
And add a definition of `format` to `date.ml`. *Hint: use `Format.fprintf` and
`Date.to_string`.*

Now recompile, load utop, and after loading `date.cmo` install the printer by
issuing the directive
-->

并在 `date.ml` 中添加 `format` 的定义。**提示：使用 `Format.fprintf` 和 `Date.to_string`。**

现在重新编译，启动 utop，并在加载 `date.cmo` 之后通过执行以下指令来安装打印器：

```ocaml
#install_printer Date.format;;
```

<!--
Reissue the other phrases to utop as you did in the exercises above. The
response from one phrase will change in a helpful way. Explain why.
-->

像上面的练习那样向 utop 重新输入其他语句。其中一条语句的响应会以一种有益的方式发生变化。
解释其原因。

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "refactor arith")}}

<!--
Download this file: {{ code_link | replace("%%NAME%%", "algebra.ml")}}. It
contains these signatures and structures:

* `Ring` is signature that describes the algebraic structure called a *[ring]*,
  which is an abstraction of the addition and multiplication operators.

* `Field` is a signature that describes the algebraic structure called a
  *[field]*, which is like a ring but also has an abstraction of the division
  operation.

* `IntRing` and `FloatRing` are structures that implement rings in terms of
  `int` and `float`.

* `IntField` and `FloatField` are structures that implement fields in terms of
  `int` and `float`.

* `IntRational` and `FloatRational` are structures that implement fields in
  terms of ratios (aka fractions)&mdash;that is, pairs of `int` and pairs of
  `float`.
-->

下载此文件：{{ code_link | replace("%%NAME%%", "algebra.ml")}}。
它包含以下签名和结构：

* `Ring` 是一个签名，描述称为[【环|Ring】][ring]的代数结构，它是加法和乘法运算符的抽象。

* `Field` 是一个签名，描述称为[【域|Field】][field]的代数结构，
  它类似于环，但还包含除法运算的抽象。

* `IntRing` 和 `FloatRing` 是用 `int` 和 `float` 实现环的结构。

* `IntField` 和 `FloatField` 是用 `int` 和 `float` 实现域的结构。

* `IntRational` 和 `FloatRational` 是用比率（又称分数）——即 `int` 偶对和 `float` 偶对——实现域的结构。

```{note}
<!--
Dear fans of abstract algebra: of course these representations don't necessarily
obey all the axioms of rings and fields because of the limitations of machine
arithmetic. Also, the division operation in `IntField` is ill-defined on zero.
Try not to worry about that.
-->

亲爱的抽象代数爱好者们：由于机器算术的局限，这些表示当然不一定满足环和域的所有公理。
此外，`IntField` 中的除法运算在零处也是未良好定义的。请尽量不要为此过于纠结。
```

[ring]: https://en.wikipedia.org/wiki/Ring_(mathematics)
[field]: https://en.wikipedia.org/wiki/Field_(mathematics)

<!--
Refactor the code to improve the amount of code reuse it exhibits. To do that,
use `include`, functors, and introduce additional structures and signatures as
needed. There isn't necessarily a right answer here, but here's some advice:

* No name should be *directly declared* in more than one signature. For example,
  `( + )` should not be directly declared in `Field`; it should be reused from
  an earlier signature. By "directly declared" we mean a declaration of the form
  `val name : ...`. An indirect declaration would be one that results from an
  `include`.

* You need only three *direct definitions* of the algebraic operations and
  numbers (plus, minus, times, divide, zero, one): once for `int`, once for
  `float`, and once for ratios. For example, `IntField.( + )` should not be
  directly defined as `Stdlib.( + )`; rather, it should be reused from
  elsewhere. By "directly defined" we mean a definition of the form
  `let name = ...`. An indirect definition would be one that results from an
  `include` or a functor application.

* The rational structures can both be produced by a single functor that is
  applied once to `IntRing` and once to `FloatRing`.

* It's possible to eliminate all duplication of `of_int`, such that it is
  directly defined exactly once, and all structures reuse that definition; and
  such that it is directly declared in only one signature. This will require the
  use of functors. It will also require inventing an algorithm that can convert
  an integer to an arbitrary `Ring` representation, regardless of what the
  representation type of that `Ring` is.

When you're done, the types of all the modules should remain unchanged. You can
easily see those types by running `ocamlc -i algebra.ml`.
-->

重构这段代码以提高其代码复用程度。为此，请使用 `include`、函子，
并根据需要引入额外的结构和签名。这里不一定有唯一正确的答案，但有以下几点建议：

* 任何名称都不应在多个签名中被**直接声明**。例如，`( + )` 不应在 `Field` 中直接声明，
  而应从先前的签名中复用。所谓「直接声明」，是指形如 `val name : ...` 的声明。
  间接声明则是通过 `include` 产生的声明。

* 代数运算和数字（加、减、乘、除、零、一）只需要三处**直接定义**：
  一处用于 `int`，一处用于 `float`，一处用于比率。例如，`IntField.( + )`
  不应直接定义为 `Stdlib.( + )`，而应从别处复用。所谓「直接定义」，
  是指形如 `let name = ...` 的定义。间接定义则是通过 `include` 或函子应用产生的定义。

* 两个有理数结构都可以由单个函子分别应用于 `IntRing` 和 `FloatRing` 来生成。

* 完全有可能消除所有关于 `of_int` 的重复，使其恰好只被直接定义一次，
  且所有结构都复用该定义；同时它也只在一个签名中被直接声明。这需要使用函子，
  还需要设计一种算法，无论某个 `Ring` 的表示类型是什么，都能将整数转换为该 `Ring` 的表示。

完成后，所有模块的类型应保持不变。你可以通过运行 `ocamlc -i algebra.ml` 轻松查看这些类型。
