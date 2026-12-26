<!--
# Exercises
-->

# 练习

{{ solutions }}

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "spec game")}}

<!--
Pair up with another programmer and play the specification game with them. Take
turns being the specifier and the devious programmer. Here are some suggested
functions you could use:
-->

与另一位程序员结对，一起玩规约博弈。轮流扮演规约制定者和狡猾的程序员。以下是一些
建议使用的函数：

 - `num_vowels : string -> int`
 - `is_sorted : 'a list -> bool`
 - `sort : 'a list -> 'a list`
 - `max : 'a list -> 'a`
 - `is_prime : int -> bool`
 - `is_palindrome : string -> bool`
 - `second_largest : int list -> int`
 - `depth : 'a tree -> int`

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "poly spec")}}

<!--
Let's create a data abstraction for single-variable integer polynomials of the
form
-->

让我们为以下形式的单变量整系数多项式创建一个数据抽象：

$$
c_n x^n + \dotsb + c_1 x + c_0 .
$$

<!--
Let's assume that the polynomials are *dense*, meaning that they contain very
few coefficients that are zero. Here is an incomplete interface for polynomials:
-->

让我们假设这些多项式是【稠密的|Dense】，也就是说它们包含很少为零的系数。下面是
一个不完整的多项式接口：

```ocaml
(** [Poly] represents immutable polynomials with integer coefficients. *)
module type Poly = sig
  (** [t] is the type of polynomials. *)
  type t

  (** [eval x p] is [p] evaluated at [x]. Example: if [p] represents
      $3x^3 + x^2 + x$, then [eval 10 p] is [3110]. *)
  val eval : int -> t -> int
end
```

<!--
Finish the design of `Poly` by adding more operations to the interface. Consider
what operations would be useful to a client of the abstraction:
-->

通过向接口添加更多操作来完成 `Poly` 的设计。考虑哪些操作对该抽象的客户端有用：

<!--
* How would they create polynomials?
-->

* 他们将如何创建多项式？

<!--
* How would they combine polynomials to get new polynomials?
-->

* 他们将如何组合多项式以获得新的多项式？

<!--
* How would they query a polynomial to find out what
  it represents?
-->

* 他们将如何查询多项式以了解它表示什么？

<!--
Write specification comments for the operations that you invent. Keep in mind
the spec game as you write them: could a devious programmer subvert your
intentions?
-->

为你发明的操作编写规约注释。编写时请牢记规约博弈：狡猾的程序员能否破坏你的意图？

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "poly impl")}}

<!--
Implement your specification of `Poly`. As part of your implementation, you will
need to choose a representation type `t`. *Hint: recalling that our polynomials
are dense might guide you in choosing a representation type that makes for an
easier implementation.*
-->

实现你的 `Poly` 规约。作为实现的一部分，你需要选择一个表示类型 `t`。**提示：回想一下
我们的多项式是稠密的，这可能会指导你选择一个使实现更简单的表示类型。**

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "interval arithmetic")}}

<!--
Specify and implement a data abstraction for [interval arithmetic][int-arith].
Be sure to include the abstraction function, representation invariant, and
`rep_ok`. Also implement a `to_string` function and a `format` that can be
installed in the top level with `#install_printer`.
-->

为[区间算术][int-arith]编写规约并实现一个数据抽象。请务必包含抽象函数、表示不变式
和 `rep_ok`。还要实现一个 `to_string` 函数和一个可以用 `#install_printer` 安装到
顶层环境的 `format` 函数。

[int-arith]: http://web.mit.edu/hyperbook/Patrikalakis-Maekawa-Cho/node45.html

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "function maps")}}

<!--
Implement a map (aka dictionary) data structure with abstract type `('k, 'v) t`.
As the representation type, use `'k -> 'v`. That is, a map is represented as an
OCaml function from keys to values. Document the AF. You do not need an RI. Your
solution will make heavy use of higher-order functions. Provide at least these
values and operations: `empty`, `mem`, `find`, `add`, `remove`.
-->

实现一个具有抽象类型 `('k, 'v) t` 的映射（又称字典）数据结构。作为表示类型，使用
`'k -> 'v`。也就是说，映射被表示为一个从键到值的 OCaml 函数。记录 AF。你不需要 RI。
你的解决方案将大量使用高阶函数。至少提供以下值和操作：`empty`、`mem`、`find`、`add`、
`remove`。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "set black box")}}

<!--
Go back to the implementation of sets with lists in the previous chapter.
Based on the specification comments of `Set`, write an OUnit test suite
for `ListSet` that does black-box testing of all its operations.
-->

回到上一章中用列表实现集合的部分。根据 `Set` 的规约注释，为 `ListSet` 编写一个
OUnit 测试套件，对其所有操作进行黑盒测试。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "set glass box")}}

<!--
Achieve as close to 100% code coverage with Bisect as you can for `ListSet`
and `UniqListSet`.
-->

使用 Bisect 为 `ListSet` 和 `UniqListSet` 实现尽可能接近 100% 的代码覆盖率。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "random lists")}}

<!--
Use `QCheck.Gen.generate1` to generate a list whose length is between 5 and 10,
and whose elements are integers between 0 and 100. Then use
`QCheck.Gen.generate` to generate a 3-element list, each element of which is a
list of the kind you just created with `generate1`.
-->

使用 `QCheck.Gen.generate1` 生成一个长度在 5 到 10 之间、元素为 0 到 100 之间的
整数的列表。然后使用 `QCheck.Gen.generate` 生成一个包含 3 个元素的列表，其中每个
元素都是你刚才用 `generate1` 创建的那种列表。

<!--
Then use `QCheck.make` to create an arbitrary that represents a list whose
length is between 5 and 10, and whose elements are integers between 0 and 100.
The type of your arbitrary should be `int list QCheck.arbitrary`.
-->

然后使用 `QCheck.make` 创建一个 arbitrary，它表示长度在 5 到 10 之间、元素为 0 到
100 之间的整数的列表。你的 arbitrary 的类型应为 `int list QCheck.arbitrary`。

<!--
Finally, create and run a QCheck test that checks whether at least one element
of an arbitrary list (of 5 to 10 elements, each between 0 and 100) is even.
You'll need to "upgrade" the `is_even` property to work on a list of integers
rather than a single integer.
-->

最后，创建并运行一个 QCheck 测试，检查一个任意列表（包含 5 到 10 个元素，每个元素在
0 到 100 之间）中是否至少有一个元素是偶数。你需要将 `is_even` 属性「升级」为适用于
整数列表而非单个整数。

<!--
Each time you run the test, recall that it will generate 100 lists and check the
property of them. If you run the test many times, you'll likely see some
successes and some failures.
-->

请记住，每次运行该测试时，它都会生成 100 个列表并检查它们的属性。如果你多次运行该
测试，可能会看到一些成功和一些失败。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "qcheck odd divisor")}}

<!--
Here is a buggy function:
-->

下面是一个有 bug 的函数：

```ocaml
(** [odd_divisor x] is an odd divisor of [x].
    Requires: [x >= 0]. *)
let odd_divisor x =
  if x < 3 then 1 else
    let rec search y =
      if y >= x then y  (* exceeded upper bound *)
      else if x mod y = 0 then y  (* found a divisor! *)
      else search (y + 2) (* skip evens *)
    in search 3
```

<!--
Write a QCheck test to determine whether the output of that function (on a
positive integer, per its precondition; *hint: there is an arbitrary that
generates positive integers*) is both odd and is a divisor of the input. You
will discover that there is a bug in the function. What is the smallest integer
that triggers that bug?
-->

编写一个 QCheck 测试，以确定该函数的输出（根据其前置条件，在正整数上运行；**提示：
有一个可以生成正整数的 arbitrary**）是否既是奇数又是输入的约数。你会发现该函数存在
一个 bug。触发该 bug 的最小整数是多少？

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "qcheck avg")}}

<!--
Here is a buggy function:
-->

下面是一个有 bug 的函数：

```ocaml
(** [avg [x1; ...; xn]] is [(x1 + ... + xn) / n].
     Requires: the input list is not empty. *)
let avg lst =
  let rec loop (s, n) = function
    | [] -> (s, n)
    | [ h ] -> (s + h, n + 1)
    | h1 :: h2 :: t -> if h1 = h2 then loop (s + h1, n + 1) t
      else loop (s + h1 + h2, n + 2) t
  in
  let (s, n) = loop (0, 0) lst
  in float_of_int s /. float_of_int n
```

<!--
Write a QCheck test that detects the bug. For the property that you check,
construct your own *reference implementation* of average&mdash;that is,
a less optimized version of `avg` that is obviously correct.
-->

编写一个能检测到该 bug 的 QCheck 测试。对于你要检查的属性，构造你自己的平均值
【参考实现|Reference Implementation】——也就是说，一个优化程度较低但明显正确的 `avg`
版本。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "exp")}}

<!--
Prove that `exp x (m + n) = exp x m * exp x n`, where
-->

证明 `exp x (m + n) = exp x m * exp x n`，其中：

```ocaml
let rec exp x n =
  if n = 0 then 1 else x * exp x (n - 1)
```

<!--
Proceed by induction on `m`.
-->

对 `m` 进行归纳证明。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "fibi")}}

<!--
Prove that `forall n >= 1, fib n = fibi n (0, 1)`, where
-->

证明 `forall n >= 1, fib n = fibi n (0, 1)`，其中：

```ocaml
let rec fib n =
  if n = 1 then 1
  else if n = 2 then 1
  else fib (n - 2) + fib (n - 1)

let rec fibi n (prev, curr) =
  if n = 1 then curr
  else fibi (n - 1) (curr, prev + curr)
```

<!--
Proceed by induction on `n`, rather than trying to apply the theorem about
converting recursion into iteration.
-->

对 `n` 进行归纳证明，而非尝试应用关于将递归转换为迭代的定理。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "expsq")}}

<!--
Prove that `expsq x n = exp x n`, where
-->

证明 `expsq x n = exp x n`，其中：

```ocaml
let rec expsq x n =
  if n = 0 then 1
  else if n = 1 then x
  else (if n mod 2 = 0 then 1 else x) * expsq (x * x) (n / 2)
```

<!--
Proceed by *[strong induction][strong-ind]* on `n`. Function `expsq` implements
*exponentiation by repeated squaring*, which results in more efficient
computation than `exp`.
-->

对 `n` 进行[【强归纳|Strong Induction】][strong-ind]。函数 `expsq` 实现了
【快速幂|Exponentiation By Repeated Squaring】，其计算效率比 `exp` 更高。

[strong-ind]: https://en.wikipedia.org/wiki/Mathematical_induction#Complete_(strong)_induction

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "expsq simplified")}}

<!--
Redo the preceding exercise, but with this simplified version of the function.
The simplified version requires less code, but requires an additional recursive
call.
-->

使用该函数的简化版本重做上一道练习。简化版本所需代码更少，但需要额外一次递归调用。

```ocaml
let rec expsq' x n =
  if n = 0 then 1
  else (if n mod 2 = 0 then 1 else x) * expsq' (x * x) (n / 2)
```

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "mult")}}

<!--
Prove that `forall n, mult n Z = Z` by induction on `n`, where:
-->

通过对 `n` 进行归纳，证明 `forall n, mult n Z = Z`，其中：

```ocaml
let rec mult a b =
  match a with
  | Z -> Z
  | S k -> plus b (mult k b)
```

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "append nil")}}

<!--
Prove that `forall lst, lst @ [] = lst` by induction on `lst`.
-->

通过对 `lst` 进行归纳，证明 `forall lst, lst @ [] = lst`。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "rev dist append")}}

<!--
Prove that reverse distributes over append, i.e., that
`forall lst1 lst2, rev (lst1 @ lst2) = rev lst2 @ rev lst1`, where:
-->

证明反转对追加满足分配律，即
`forall lst1 lst2, rev (lst1 @ lst2) = rev lst2 @ rev lst1`，其中：

```ocaml
let rec rev = function
  | [] -> []
  | h :: t -> rev t @ [h]
```

<!--
(That is, of course, an inefficient implementation of `rev`.) You will need to
choose which list to induct over. You will need the previous exercise as a
lemma, as well as the associativity of `append`, which was proved in the notes
above.
-->

（当然，这是一个低效的 `rev` 实现。）你需要选择对哪个列表进行归纳。你需要将上一道
练习作为引理，以及上文笔记中证明过的 `append` 的结合律。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "rev involutive")}}

<!--
Prove that reverse is an involution, i.e., that
`forall lst, rev (rev lst) = lst`. Proceed by induction on `lst`. You will need
the previous exercise as a lemma.
-->

证明反转是一个对合，即 `forall lst, rev (rev lst) = lst`。对 `lst` 进行归纳。你
需要将上一道练习作为引理。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "reflect size")}}

<!--
Prove that `forall t, size (reflect t) = size t` by induction on `t`, where:
-->

通过对 `t` 进行归纳，证明 `forall t, size (reflect t) = size t`，其中：

```ocaml
let rec size = function
  | Leaf -> 0
  | Node (l, v, r) -> 1 + size l + size r

let rec reflect = function
  | Leaf -> Leaf
  | Node (l, v, r) -> Node (reflect r, v, reflect l)
```

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "fold theorem 2")}}

<!--
We proved that `fold_left` and `fold_right` yield the same results if their
function argument is associative and commutative. But that doesn't explain why
these two implementations of `concat` yield the same results, because `( ^ )` is
not commutative:
-->

我们证明了如果函数参数满足结合律和交换律，那么 `fold_left` 和 `fold_right` 会产生
相同的结果。但这并不能解释为什么下面两个 `concat` 的实现会产生相同的结果，因为
`( ^ )` 不满足交换律：

```ocaml
let concat_l lst = List.fold_left ( ^ ) "" lst
let concat_r lst = List.fold_right ( ^ ) "" lst
```

<!--
Formulate and prove a new theorem about when `fold_left` and `fold_right` yield
the same results, under the relaxed assumption that their function argument is
associative but not necessarily commutative. *Hint: make a new assumption about
the initial value of the accumulator.*
-->

在放宽假设（其函数参数满足结合律但不一定满足交换律）的情况下，陈述并证明一个关于
`fold_left` 和 `fold_right` 何时产生相同结果的新定理。**提示：对累加器的初始值做一个
新的假设。**

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "propositions")}}

<!--
In propositional logic, we have atomic propositions, negation, conjunction,
disjunction, and implication. For example, `raining /\ snowing /\ cold` is a
proposition stating that it is simultaneously raining and snowing and cold (a
weather condition known as *Ithacating*).
-->

在命题逻辑中，我们有原子命题、否定、合取、析取和蕴含。例如，
`raining /\ snowing /\ cold` 是一个陈述同时下雨、下雪且寒冷的命题（这种天气状况被
称为【伊萨卡式天气|Ithacating】）。

<!--
Define an OCaml type to represent propositions. Then state the induction
principle for that type.
-->

定义一个 OCaml 类型来表示命题。然后陈述该类型的归纳原理。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "list spec")}}

<!--
Design an OCaml interface for lists that has `nil`, `cons`, `append`, and
`length` operations. Design the equational specification. Hint: the equations
will look strikingly like the OCaml implementations of `@` and `List.length`.
-->

为包含 `nil`、`cons`、`append` 和 `length` 操作的列表设计一个 OCaml 接口。设计其
等式规约。提示：这些等式看起来会与 `@` 和 `List.length` 的 OCaml 实现惊人地相似。

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "bag spec")}}

<!--
A *bag* or *multiset* is like a blend of a list and a set: like a set, order
does not matter; like a list, elements may occur more than once. The number of
times an element occurs is its *multiplicity*. An element that does not occur in
the bag has multiplicity 0. Here is an OCaml signature for bags:
-->

【包|Bag】或【多重集|Multiset】像是列表和集合的混合体：像集合一样，顺序无关紧要；
像列表一样，元素可以出现不止一次。一个元素出现的次数称为它的【重数|Multiplicity】。
没有出现在包中的元素，其重数为 0。下面是包的 OCaml 签名：

```ocaml
module type Bag = sig
  type 'a t
  val empty : 'a t
  val is_empty : 'a t -> bool
  val insert : 'a -> 'a t -> 'a t
  val mult : 'a -> 'a t -> int
  val remove : 'a -> 'a t -> 'a t
end
```

<!--
Categorize the operations in the `Bag` interface as generators, manipulators, or
queries. Then design an equational specification for bags. For the `remove`
operation, your specification should cause at most one occurrence of an element
to be removed. That is, the multiplicity of that value should decrease by at
most one.
-->

将 `Bag` 接口中的操作分类为生成器、操作器或查询器。然后为包设计一个等式规约。对于
`remove` 操作，你的规约应导致最多移除一个元素的出现。也就是说，该值的重数最多减少
1。
