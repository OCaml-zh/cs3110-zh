<!--
# Type Inference
-->

# 类型推断

<!--
OCaml and Java are *statically typed* languages, meaning every binding has a
type that is determined at *compile time*&mdash;that is, before any part of the
program is executed. The type-checker is a compile-time procedure that either
accepts or rejects a program. By contrast, JavaScript and Ruby are
dynamically-typed languages; the type of a binding is not determined ahead of
time. Computations like binding 42 to `x` and then treating `x` as a string
therefore either result in run-time errors, or run-time conversion between
types.
-->

OCaml 和 Java 是【静态类型|Statically Typed】语言，这意味着每个绑定都有一个在【编译时|Compile Time】
（即在程序任何部分执行之前）确定的类型。类型检查器是一个编译时过程，它要么接受程序，要么拒绝程序。
相比之下，JavaScript 和 Ruby 是动态类型语言；绑定的类型不会预先确定。
因此，像先把 42 绑定到 `x` 再把 `x` 当作字符串处理的计算，要么导致运行时错误，要么在运行时进行类型转换。

<!--
Unlike Java, OCaml is *implicitly typed*, meaning programmers rarely need to
write down the types of bindings. This is often convenient, especially with
higher-order functions. (Although some people disagree as to whether it makes
code easier or harder to read). But implicit typing in no way changes the fact
that OCaml is statically typed. Rather, the type-checker has to be more
sophisticated because it must infer what the *type annotations* "would have
been" had the programmers written all of them. In principle, type inference and
type checking could be separate procedures (the inferencer could figure out the
types then the checker could determine whether the program is well-typed), but
in practice they are often merged into a single procedure called *type
reconstruction*.
-->

与 Java 不同，OCaml 是【隐式类型|Implicitly Typed】的，这意味着程序员很少需要写出绑定的类型。
这通常很方便，尤其是在使用高阶函数时。（尽管有人对于这究竟让代码更易读还是更难读持不同意见。）
但隐式类型丝毫没有改变 OCaml 是静态类型语言这一事实。相反，类型检查器必须更加精密，
因为它必须推断出：如果程序员把所有【类型标注|Type Annotation】都写出来，它们「原本会是什么」。
原则上，类型推断和类型检查可以是两个独立的过程（推断器先算出类型，检查器再判断程序是否良类型），
但在实践中，它们通常合并为一个称为【类型重建|Type Reconstruction】的单一过程。

<!--
## OCaml Type Reconstruction
-->

## OCaml 类型重建

{{ video_embed | replace("%%VID%%", "_yDo9Q9EOHY")}}

<!--
At a very high level, OCaml's type reconstruction algorithm works as follows:
-->

从非常高的层次看，OCaml 的类型重建算法按如下方式工作：

<!--
- Determine the types of definitions in order, using the types of earlier
  definitions to infer the types of later ones. (Which is one reason you may not
  use a name before it is bound in an OCaml program.)
-->

- 按顺序确定各个定义的类型，用前面定义的类型来推断后面定义的类型。
  （这也是在 OCaml 程序中不能在绑定之前使用某个名字的原因之一。）

<!--
- For each `let` definition, analyze the definition to determine *constraints*
  about its type. For example, if the inferencer sees `x + 1`, it concludes that
  `x` must have type `int`. It gathers similar constraints for function
  applications, pattern matches, etc. Think of these constraints as a system of
  equations like you might have in algebra.
-->

- 对于每个 `let` 定义，分析该定义以确定关于其类型的【约束|Constraint】。
  例如，如果推断器看到 `x + 1`，它就得出结论 `x` 必须具有类型 `int`。
  它还会为函数应用、模式匹配等收集类似的约束。你可以把这些约束想象成代数中的方程组。

<!--
- Use that system of equations to solve for the type of the name being defined.
-->

- 使用该方程组求解正在定义的名称的类型。

<!--
The OCaml type reconstruction algorithm attempts to never reject a program that
could type check, if the programmer had written down types. It also attempts
never to accept a program that cannot possibly type check. Some more obscure
parts of the language can sometimes make type annotations either necessary or at
least helpful (see *Real World OCaml* chapter 22, "Type inference", for
examples). But for most code you write, type annotations really are completely
optional.
-->

OCaml 的类型重建算法力图做到：如果程序员写出类型后程序能通过类型检查，就绝不拒绝该程序；
同时也绝不接受不可能通过类型检查的程序。语言中某些较冷僻的部分有时可能使类型标注变得必要，
或者至少有所帮助（参见《Real World OCaml》第 22 章「Type inference」中的示例）。
但对于你编写的大多数代码而言，类型标注确实是完全可选的。

<!--
Since it would be verbose to keep writing "the type reconstruction algorithm
used by OCaml and other functional languages," we'll call the algorithm HM. That
name is used throughout the programming languages literature, because the
algorithm was independently invented by Roger <u>H</u>indley and Robin
<u>M</u>ilner.
-->

由于反复写「OCaml 和其他函数式语言所使用的类型重建算法」太啰嗦，我们称之为 HM 算法。
这个名称贯穿了编程语言文献，因为该算法是由 Roger <u>H</u>indley 和 Robin <u>M</u>ilner 独立发明的。

<!--
HM has been rediscovered many times by many people. Curry used it informally in
the 1950s (perhaps even the 1930s). He wrote it up formally in 1967 (published
1969). Hindley discovered it independently in 1969; Morris in 1968; and Milner
in 1978. In the realm of logic, similar ideas go back perhaps as far as Tarski
in the 1920s. Commenting on this history, Hindley wrote,
-->

HM 算法曾被许多人多次重新发现。Curry 在 1950 年代（甚至可能在 1930 年代）曾非正式地使用过它，
并于 1967 年（1969 年发表）正式撰写出来。Hindley 于 1969 年、Morris 于 1968 年、Milner 于 1978 年
各自独立发现了它。在逻辑学领域，类似的思想或许可以追溯到 1920 年代的 Tarski。评论这段历史时，Hindley 写道：

<!--
> There must be a moral to this story of continual re-discovery; perhaps someone
> along the line should have learned to read. Or someone else learn to write.
-->

> 这段不断重新发现的故事一定包含着某种寓意；也许在这条路上，有人应该学会阅读，
> 或者有人应该学会写作。

<!--
Although we haven't seen the HM algorithm yet, you probably won't be surprised
to learn that it's usually very efficient&mdash;you've probably never had to
wait for the toplevel to print the inferred types of your programs. In practice,
it runs in approximately linear time. But in theory, there are some very strange
programs that can cause its running-time to blow up. (Technically, it's
exponential time.) For fun, try typing the following code in utop:
-->

虽然我们还没看到 HM 算法本身，但得知它通常非常高效，你大概也不会感到惊讶——
你大概从来不用等顶层环境打印出程序的推断类型。在实践中，它大约以线性时间运行。
但在理论上，存在一些非常奇特的程序会导致它的运行时间爆炸（技术上是指数时间）。
为了好玩，试试在 utop 中输入以下代码：

```ocaml
# let b = true;;
# let f0 = fun x -> x + 1;;
# let f = fun x -> if b then f0 else fun y -> x y;;
# let f = fun x -> if b then f else fun y -> x y;;
# let f = fun x -> if b then f else fun y -> x y;;
(* keep repeating that last line *)
```

<!--
You'll see the types get longer and longer, and eventually (around 20
repetitions or so) type inference will cause a significant delay.
-->

你会看到类型变得越来越长，最终（大约重复 20 次左右）类型推断会造成明显的延迟。

<!--
## Constraint-Based Inference
-->

## 基于约束的推断

<!--
Let's build up to the HM type inference algorithm by starting with this little
language:
-->

让我们从下面这门小语言开始，逐步构建 HM 类型推断算法：

```text
e ::= x | i | b | e1 bop e2
    | if e1 then e2 else e3
    | fun x -> e
    | e1 e2

bop ::= + | * | <=

t ::= int | bool | t1 -> t2
```

<!--
That language is SimPL, plus the lambda calculus, minus `let` expressions. It
turns out `let` expressions add an extra layer of complication, so we'll come
back to them later.
-->

这门语言就是 SimPL 加上 Lambda 演算，再去掉 `let` 表达式。
事实证明，`let` 表达式会增加一层额外的复杂性，所以我们稍后再回到它。

<!--
Since anonymous functions in this language do not have type annotations, we have
to infer the type of the argument `x`. For example,
-->

由于这门语言中的匿名函数没有类型标注，我们必须推断参数 `x` 的类型。例如：

<!--
- In `fun x -> x + 1`, argument `x` must have type `int` hence the function has
  type `int -> int`.
-->

- 在 `fun x -> x + 1` 中，参数 `x` 必须具有类型 `int`，因此该函数具有类型 `int -> int`。

<!--
- In `fun x -> if x then 1 else 0`, argument `x` must have type `bool` hence the
  function has type `bool -> int`.
-->

- 在 `fun x -> if x then 1 else 0` 中，参数 `x` 必须具有类型 `bool`，因此该函数具有类型 `bool -> int`。

<!--
- The function `fun x -> if x then x else 0` is untypeable, because it would
  require `x` to have both type `int` and `bool`, which isn't allowed.
-->

- 函数 `fun x -> if x then x else 0` 是不可类型化的，因为它要求 `x` 同时具有 `int` 和 `bool` 类型，这是不允许的。

<!--
**A Syntactic Simplification.** We can treat `e1 bop e2` as syntactic sugar for
`( bop ) e1 e2`. That is, we treat infix binary operators as prefix function
application. Let's introduce a new syntactic class `n` for *names*, which
generalize identifiers and operators. That changes the syntax to:
-->

**一个句法简化。** 我们可以把 `e1 bop e2` 视为 `( bop ) e1 e2` 的语法糖。
也就是说，我们把中缀二元运算符视为前缀函数应用。我们引入一个新的句法类别 `n` 表示【名称|Name】，
用于统一概括标识符和运算符。这样语法就变为：

```text
e ::= n | i | b
    | if e1 then e2 else e3
    | fun x -> e
    | e1 e2

n ::= x | bop

bop ::= ( + ) | ( * ) | ( <= )

t ::= int | bool | t1 -> t2
```

<!--
We already know the types of those built-in operators:
-->

我们已经知道这些内置运算符的类型：

```text
( + ) : int -> int -> int
( * ) : int -> int -> int
( <= ) : int -> int -> bool
```

<!--
Those types are given; we don't have to infer them. They are part of the initial
static environment. In OCaml those operator names could later be shadowed by
values with different types, but here we don't have to worry about that because
we don't yet have `let`.
-->

这些类型是预先给定的，不需要我们去推断。它们是初始静态环境的一部分。
在 OCaml 中，这些运算符名称后来可能会被不同类型的值遮蔽，但这里我们不必担心这一点，
因为目前还没有 `let`。

<!--
How would *you* mentally infer the type of `fun x -> 1 + x`, or rather,
`fun x -> ( + ) 1 x`? It's automatic by now, but we could break it down into
pieces:
-->

**你**在脑海里会如何推断 `fun x -> 1 + x`，或者说 `fun x -> ( + ) 1 x` 的类型？
现在这对你来说大概已经是条件反射了，但我们可以把它拆解成几个步骤：

<!--
- Start with `x` having some unknown type `t`.
- Note that `( + )` is known to have type `int -> (int -> int)`.
- So its first argument must have type `int`.  Which `1` does.
- And its second argument must have type `int`, too. So `t = int`. That is a
  _constraint_ on `t`.
- Finally, the body of the function must also have type `int`, since that's the
  return type of `( + )`.
- Therefore, the type of the entire function must be `t -> int`.
- Since `t = int`, that type is `int -> int`.
-->

- 首先假设 `x` 具有某个未知类型 `t`。
- 注意已知 `( + )` 具有类型 `int -> (int -> int)`。
- 因此它的第一个参数必须具有类型 `int`，而 `1` 确实如此。
- 它的第二个参数也必须具有类型 `int`，所以 `t = int`。这就是对 `t` 的一个**约束**。
- 最后，函数体也必须具有类型 `int`，因为那是 `( + )` 的返回类型。
- 因此，整个函数的类型必须是 `t -> int`。
- 由于 `t = int`，该类型就是 `int -> int`。

<!--
The type inference algorithm follows the same idea of generating unknown types,
collecting constraints on them, and using the constraints to solve for the type
of the expression.
-->

类型推断算法遵循相同的思路：生成未知类型，收集关于它们的约束，然后利用约束求解表达式的类型。

{{ video_embed | replace("%%VID%%", "hrl9Q68dIfQ")}}

<!--
Let's introduce a new quaternary relation `env |- e : t -| C`, which should be
read as follows: "in environment `env`, expression `e` is inferred to have type
`t` and generates constraint set `C`." A constraint is an equation of the form
`t1 = t2` for any types `t1` and `t2`.
-->

我们引入一个新的四元关系 `env |- e : t -| C`，应读作：「在环境 `env` 中，
表达式 `e` 被推断为具有类型 `t`，并生成约束集 `C`。」约束是对于任意类型 `t1` 和 `t2`，
形如 `t1 = t2` 的等式。

<!--
If we think of the relation as a type-inference function, the colon in the
middle separates the input from the output. The inputs are `env` and `e`: we
want to know what the type of `e` is in environment `env`. The function returns
as output a type `t` and constraints `C`.
-->

如果我们把这个关系看作一个类型推断函数，中间的冒号分隔了输入和输出。
输入是 `env` 和 `e`：我们想知道 `e` 在环境 `env` 中的类型是什么。
函数返回一个类型 `t` 和约束集 `C` 作为输出。

<!--
The `e : t` in the middle of the relation is approximately what you see in the
toplevel: you enter an expression, and it tells you the type. But around that is
an environment and constraint set `env |- ... -| C` that is invisible to you.
So, the turnstiles around the outside show the parts of type inference that the
toplevel does not.
-->

关系中间的 `e : t` 大致就是你在顶层环境中看到的内容：你输入一个表达式，它告诉你类型。
但它外围的环境和约束集 `env |- ... -| C` 是你看不见的。
因此，外侧的两个十字转门符号展示的正是顶层环境没有显示出来的类型推断部分。

{{ video_embed | replace("%%VID%%", "NkAt9eApGSw")}}

<!--
The easiest parts of inference are constants:
-->

推断中最简单的部分是常量：

```text
env |- i : int -| {}

env |- b : bool -| {}
```

<!--
Any integer constant `i`, such as `42`, is known to have type `int`, and there
are no constraints generated.  Likewise for Boolean constants.
-->

任何整数常量 `i`（例如 `42`）都已知具有类型 `int`，且不会生成任何约束。布尔常量同理。

<!--
Inferring the type of a name requires looking it up in the environment:
-->

推断名称的类型需要在环境中查找它：

```text
env |- n : env(n) -| {}
```

<!--
No constraints are generated.
-->

不会生成任何约束。

<!--
If the name is not bound in the environment, the expression cannot be typed.
It's an unbound name error.
-->

如果该名称没有在环境中绑定，表达式就无法类型化，这属于未绑定名称错误。

<!--
The remaining rules are at their core the same as the type-checking rules we saw
previously, but they each generate a _type variable_ and possibly some
constraints on that type variable.
-->

其余规则的核心与我们之前见过的类型检查规则相同，但它们各自都会生成一个**类型变量**，
并可能生成一些关于该类型变量的约束。

<!--
**If.**
-->

**If**

{{ video_embed | replace("%%VID%%", "0EHUTbWnYWw")}}

<!--
Here's the rule for `if` expressions:
-->

以下是 `if` 表达式的规则：

```text
env |- if e1 then e2 else e3 : 't -| C1, C2, C3, t1 = bool, 't = t2, 't = t3
  if fresh 't
  and env |- e1 : t1 -| C1
  and env |- e2 : t2 -| C2
  and env |- e3 : t3 -| C3
```

<!--
To infer the type of an `if`, we infer the types `t1`, `t2`, and `t3` of each of
its subexpressions, along with any constraints on them. We have no control over
what those types might be; it depends on what the programmer wrote. But we do
know that the type of the guard must be `bool`. So we generate a constraint that
`t1 = bool`.
-->

要推断 `if` 的类型，我们推断其每个子表达式的类型 `t1`、`t2` 和 `t3`，以及它们各自的约束。
我们无法控制这些类型可能是什么，这取决于程序员写了什么。但我们确实知道条件的类型必须是 `bool`，
因此我们生成约束 `t1 = bool`。

<!--
Furthermore, we know that both branches must have the same type&mdash;though, we
don't know in advance what that type might be. So, we invent a _fresh_ type
variable `'t` to stand for that type. A type variable is fresh if it has never
been used elsewhere during type inference. So, picking a fresh type variable
just means picking a new name that can't possibly be confused with any other
names in the program. We return `'t` as the type of the `if`, and we record two
constraints `'t = t2` and `'t = t3` to say that both branches must have that
type.
-->

此外，我们知道两个分支必须具有相同的类型——虽然我们事先不知道那是什么类型。
因此，我们发明一个**新鲜**的类型变量 `'t` 来代表那个类型。
如果在类型推断过程中该类型变量从未在别处使用过，它就是新鲜的。
所以，挑选新鲜类型变量不过是挑选一个不可能与程序中其他任何名字混淆的新名字。
我们返回 `'t` 作为 `if` 的类型，并记录两条约束 `'t = t2` 和 `'t = t3`，表示两个分支都必须具有该类型。

<!--
We therefore need to add type variables to the syntax of types:
-->

因此我们需要把类型变量添加到类型的语法中：

```text
t ::= 'x | int | bool | t1 -> t2
```

<!--
Some example type variables include `'a`, `'foobar`, and `'t`. In the last, `t`
is an identifier, not a meta-variable.
-->

类型变量的例子包括 `'a`、`'foobar` 和 `'t`。在最后一个例子中，`t` 是标识符，而非元变量。

<!--
Here's an example:
-->

下面是一个例子：

```text
{} |- if true then 1 else 0 : 't -| bool = bool, 't = int
  {} |- true : bool -| {}
  {} |- 1 : int -| {}
  {} |- 0 : int -| {}
```

<!--
The full constraint set generated is
`{}, {}, {}, bool = bool, 't = int, 't = int`, but of course that simplifies to
just `bool = bool, 't = int`. From that constraint set we can see that the type
of `if true then 1 else 0` must be `int`.
-->

生成的完整约束集是 `{}, {}, {}, bool = bool, 't = int, 't = int`，
当然它可以简化为 `bool = bool, 't = int`。从该约束集中我们可以看出，
`if true then 1 else 0` 的类型必须是 `int`。

<!--
**Anonymous functions.**
-->

**匿名函数**

{{ video_embed | replace("%%VID%%", "y2Y2aRnxncE")}}

<!--
Since there is no type annotation on `x`, its type must be inferred:
-->

由于 `x` 上没有类型标注，必须推断它的类型：

```text
env |- fun x -> e : 't1 -> t2 -| C
  if fresh 't1
  and env, x : 't1 |- e : t2 -| C
```

<!--
We introduce a fresh type variable `'t1` to stand for the type of `x`, and infer
the type of body `e` under the environment in which `x : 't1`. Wherever `x` is
used in `e`, that can cause constraints to be generated involving `'t1`. Those
constraints will become part of `C`.
-->

我们引入一个新鲜的类型变量 `'t1` 来代表 `x` 的类型，并在包含 `x : 't1` 的环境下推断函数体 `e` 的类型。
在 `e` 中任何使用 `x` 的地方，都可能生成涉及 `'t1` 的约束。这些约束会成为 `C` 的一部分。

<!--
Here's a function where we can immediately see that `x : bool`, but let's work
through the inference:
-->

下面这个函数我们可以一眼看出 `x : bool`，但还是完整走一遍推断过程：

```text
{} |- fun x -> if x then 1 else 0 : 't1 -> 't -| 't1 = bool, 't = int
  {}, x : 't1 |- if x then 1 else 0 : 't -| 't1 = bool, 't = int
    {}, x : 't1 |- x : 't1 -| {}
    {}, x : 't1 |- 1 : int -| {}
    {}, x : 't1 |- 0 : int -| {}
```

<!--
The inferred type of the function is `'t1 -> 't`, with constraints `'t1 = bool`
and `'t = int`. Simplifying that, the function's type is `bool -> int`.
-->

推断出的函数类型是 `'t1 -> 't`，约束为 `'t1 = bool` 和 `'t = int`。简化后，函数类型为 `bool -> int`。

<!--
**Function application.**
-->

**函数应用**

{{ video_embed | replace("%%VID%%", "2HRcvmQBWIM")}}

<!--
The type of the entire application must be inferred, because we don't yet know
anything about the types of either subexpression:
-->

整个应用表达式的类型必须推断出来，因为我们目前对两个子表达式的类型一无所知：

```text
env |- e1 e2 : 't -| C1, C2, t1 = t2 -> 't
  if fresh 't
  and env |- e1 : t1 -| C1
  and env |- e2 : t2 -| C2
```

<!--
We introduce a fresh type variable `'t` for the type of the application
expression. We use inference to determine the types of the subexpressions and
any constraints they happen to generate. We add one new constraint,
`t1 = t2 -> 't`, which expresses that the type of the left-hand side `e1` must
be a function that takes in an argument of type `t2` and returns a value of type
`'t`.
-->

我们为应用表达式的类型引入一个新鲜的类型变量 `'t`。我们用推断确定两个子表达式的类型以及它们生成的约束。
我们再添加一条新约束 `t1 = t2 -> 't`，它表达了左侧 `e1` 的类型必须是一个接收 `t2` 类型参数并返回 `'t` 类型值的函数。

<!--
Let `I` be the _initial environment_ that binds the boolean operators. Let's
infer the type of a partial application of `( + )`:
-->

令 `I` 为绑定了运算符的**初始环境**。让我们推断 `( + )` 的一个部分应用的类型：

```text
I |- ( + ) 1 : 't -| int -> int -> int = int -> 't
  I |- ( + ) : int -> int -> int -| {}
  I |- 1 : int -| {}
```

<!--
From the resulting constraint, we see that
-->

从得到的约束中，我们看到

```text
int -> int -> int
=
int -> 't
```

<!--
Stripping the `int ->` off the left-hand side of each of those function types,
we are left with
-->

把这两个函数类型左侧的 `int ->` 都去掉，我们得到

```text
int -> int
=
't
```

<!--
Hence, the type of `( + ) 1` is `int -> int`.
-->

因此，`( + ) 1` 的类型是 `int -> int`。

<!--
## Solving Constraints
-->

## 求解约束

{{ video_embed | replace("%%VID%%", "o1wT8FC9hpE")}}

<!--
What does it mean to solve a set of constraints? Since constraints are equations
on types, it's much like solving a system of equations in algebra. We want to
solve for the values of the variables appearing in those equations. By
substituting those values for the variables, we should get equations that are
identical on both sides. For example, in algebra we might have:
-->

求解一个约束集意味着什么？由于约束是关于类型的等式，这非常像在代数中解方程组。
我们想要求出出现在这些方程中的变量的值。把这些值代入变量后，每个方程的左右两边应当完全相同。
例如，在代数中我们可能有：

```text
5x + 2y =  9
 x -  y = -1
```

<!--
Solving that system, we'd get that `x = 1` and `y = 2`.  If we substitute
`1` for `x` and `2` for `y`, we get:
-->

求解该方程组，我们得到 `x = 1` 和 `y = 2`。如果把 `1` 代入 `x`，把 `2` 代入 `y`，我们得到：

```text
5(1) + 2(2) =  9
  1  -   2  = -1
```

<!--
which reduces to
-->

化简为

```text
 9 =  9
-1 = -1
```

<!--
In programming languages terminology (though perhaps not high-school algebra),
we say that the substitutions `{1 / x}` and `{2 / y}` together *unify* that set
of equations, because they make each equation "unite" such that its left side is
identical to its right side.
-->

在编程语言术语中（尽管高中代数里大概不这么说），我们说替换 `{1 / x}` 和 `{2 / y}`
合起来【合一|Unify】了这组方程，因为它们让每个方程「统一」起来，使其左侧与右侧完全相同。

{{ video_embed | replace("%%VID%%", "cNqPY5MSutM")}}

<!--
Solving systems of equations on types is similar. Just as we found numbers to
substitute for variables above, we now want to find types to substitute for type
variables, and thereby unify the set of equations.
-->

求解类型方程组也是类似的。就像上面寻找数值来替换变量一样，现在我们要寻找类型来替换类型变量，
从而合一这组方程。

<!--
Much like the substitutions we defined before for the substitution model of
evaluation, we'll write `{t / 'x}` for the *type substitution* that maps type
variable `'x` to type `t`. For example, `t1 {t2/'x}` means type `t1` with `t2`
substituted for `'x`.
-->

与之前为求值替换模型定义的替换非常相似，我们用 `{t / 'x}` 表示将类型变量 `'x` 映射到类型 `t`
的【类型替换|Type Substitution】。例如，`t1 {t2/'x}` 表示在类型 `t1` 中用 `t2` 替换 `'x`。

<!--
We can define substitution on types as follows:
-->

我们可以将类型上的替换定义如下：

```text
int {t / 'x} = int
bool {t / 'x} = bool
'x {t / 'x} = t
'y {t / 'x} = 'y
(t1 -> t2) {t / 'x} =  (t1 {t / 'x} ) -> (t2 {t / 'x} )
```

<!--
Given two substitutions `S1` and `S2`, we write `S1; S2` to mean the
substitution that is their *sequential composition*, which is defined as
follows:
-->

给定两个替换 `S1` 和 `S2`，我们用 `S1; S2` 表示它们的【顺序组合|Sequential Composition】，定义如下：

```text
t (S1; S2) = (t S1) S2
```

<!--
The order matters. For example, `'x ({('y -> 'y) / 'x}; {bool / 'y}) ` is
`bool -> bool`, not `'y -> 'y`. We can build up bigger and bigger substitutions
this way.
-->

顺序很重要。例如，`'x ({('y -> 'y) / 'x}; {bool / 'y})` 是 `bool -> bool`，
而非 `'y -> 'y`。我们可以用这种方式构造出越来越大的替换。

<!--
A substitution `S` can be applied to a constraint `t = t'`. The result
`(t = t') S` is defined to be `t S = t' S`. So we just apply the substitution on
both sides of the constraint.
-->

替换 `S` 可以应用于约束 `t = t'`。结果 `(t = t') S` 定义为 `t S = t' S`。
因此我们只需在约束两侧都应用该替换。

<!--
Finally, a substitution can be applied to a set `C` of constraints; the result
`C S` is the result of applying `S` to each of the individual constraints in
`C`.
-->

最后，替换还可以应用于约束集 `C`；结果 `C S` 是将 `S` 应用于 `C` 中每一条约束所得的结果。

<!--
A substitution *unifies* a constraint `t_1 = t_2` if `t_1 S` results in the same
type as `t_2 S`. For example, substitution `S = {int -> int / 'y}; {int / 'x}`
unifies constraint `'x -> ('x -> int) = int -> 'y`, because
-->

如果 `t_1 S` 与 `t_2 S` 得到相同的类型，就说替换 `S`【合一|Unify】了约束 `t_1 = t_2`。
例如，替换 `S = {int -> int / 'y}; {int / 'x}` 合一了约束 `'x -> ('x -> int) = int -> 'y`，因为

```text
('x -> ('x -> int)) S
=
int -> (int -> int)
```

<!--
and
-->

并且

```text
(int -> 'y) S
=
int -> (int -> int)
```

<!--
A substitution `S` unifies a set `C` of constraints if `S` unifies every
constraint in `C`.
-->

如果替换 `S` 合一了 `C` 中的每一条约束，就说 `S` 合一了约束集 `C`。

<!--
At last, we can precisely say what it means to solve a set of constraints: we
must find a substitution that unifies the set. That is, we need to find a
sequence of maps from type variables to types, such that the sequence causes
each equation in the constraint set to "unite", meaning that its left-hand side
and right-hand side become the same.
-->

至此，我们终于可以精确地说出求解约束集的含义：我们必须找到一个合一该集合的替换。
也就是说，我们需要找到一个从类型变量到类型的映射序列，使该序列让约束集中的每个等式都「统一」起来，
即左右两侧变得完全相同。

<!--
To find a substitution that unifies constraint set `C`, we use an algorithm
`unify`, which is defined as follows:
-->

为了找到合一约束集 `C` 的替换，我们使用算法 `unify`，其定义如下：

<!--
- If `C` is the empty set, then `unify(C)` is the empty substitution.
-->

- 如果 `C` 是空集，那么 `unify(C)` 是空替换。

<!--
- If `C` contains at least one constraint `t1 = t2` and possibly some other
  constraints `C'`, then `unify(C)` is defined as follows:
-->

- 如果 `C` 至少包含一条约束 `t1 = t2` 以及可能的其他约束 `C'`，那么 `unify(C)` 定义如下：

<!--
    - If `t1` and `t2` are both the same simple type&mdash;i.e., both the same
      type variable `'x`, or both `int` or both `bool`&mdash;then return
      `unify(C')`. *In this case, the constraint contained no useful
      information, so we're tossing it out and continuing.*
-->

    - 如果 `t1` 和 `t2` 是相同的简单类型——即都是同一个类型变量 `'x`，或都是 `int`，或都是 `bool`——
      则返回 `unify(C')`。**在这种情况下，该约束不包含有用信息，所以我们把它丢弃并继续。**

<!--
    - If `t1` is a type variable `'x` and `'x` does not occur in `t2`, then let
      `S = {t2 / 'x}`, and return `S; unify(C' S)`. *In this case, we are
      eliminating the variable `'x` from the system of equations, much like
      Gaussian elimination in solving algebraic equations.*
-->

    - 如果 `t1` 是类型变量 `'x` 且 `'x` 不出现在 `t2` 中，则令 `S = {t2 / 'x}`，
      并返回 `S; unify(C' S)`。**在这种情况下，我们正在从方程组中消去变量 `'x`，
      非常像解代数方程组时的 Gauss 消元法。**

<!--
    - If `t2` is a type variable `'x` and `'x` does not occur in `t1`, then let
      `S = {t1 / 'x}`, and return `S; unify(C' S)`. *This is an elimination
      like the previous case.*
-->

    - 如果 `t2` 是类型变量 `'x` 且 `'x` 不出现在 `t1` 中，则令 `S = {t1 / 'x}`，
      并返回 `S; unify(C' S)`。**这是与前一种情况类似的消元。**

<!--
    - If `t1 = i1 -> o1` and `t2 = i2 -> o2`, where `i1`, `i2`, `o1`, and `o2`
      are types, then `unify(i1 = i2, o1 = o2, C')`. *In this case, we break one
      constraint down into two smaller constraints and add those constraints
      back in to be further unified.*
-->

    - 如果 `t1 = i1 -> o1` 且 `t2 = i2 -> o2`（其中 `i1`、`i2`、`o1` 和 `o2` 是类型），
      则返回 `unify(i1 = i2, o1 = o2, C')`。**在这种情况下，我们把一条约束拆解成两条更小的约束，
      并把它们放回去继续合一。**

<!--
    - Otherwise, fail. There is no possible unifier.
-->

    - 否则失败，不存在可能的合一子。

<!--
    - if `t = t0 * t1` and `t' = t'0 * t'1`,
      then let `C''` be the union of `C'` with the constraints
      `t0 = t'0` and `t1 = t'1`, and return `unify(C'')`.

    - if `t = (t0, ..., tn) tc` and `t' = (t'0, ..., t'n) tc` for some
      type constructor `tc`,
      then let `C''` be the union of `C'` with the constraints
      `ti = t'i`, and return `unify(C'')`.
-->

<!--
In the second and third subcases, the check that `'x` should not occur in the
type ensures that the algorithm is actually eliminating the variable. Otherwise,
the algorithm could end up re-introducing the variable instead of eliminating
it.
-->

在第二种和第三种情形中，检查 `'x` 不出现在另一个类型中，是为了确保算法确实消去了该变量。
否则，算法可能会重新引入该变量，而非消去它。

<!--
It's possible to prove that the unification algorithm always terminates, and
that it produces a result if and only if a unifier actually exists&mdash;that is,
if and only if the set of constraints has a solution. Moreover, the solution the
algorithm produces is the *most general unifier*, in the sense that if
`S = unify(C)` and `S'` also unifies `C`, then there must exist some `S''` such
that `S' = S; S''`. Such an `S'` is less general than `S` because it contains
the additional substitutions of `S''`.
-->

可以证明，合一算法总会终止，并且当且仅当合一子确实存在（即约束集有解）时才会产生结果。
此外，该算法产生的解是【最一般合一子|Most General Unifier】，即如果 `S = unify(C)`
且 `S'` 也合一了 `C`，那么必定存在某个 `S''` 使得 `S' = S; S''`。
这样的 `S'` 比 `S` 更不一般，因为它包含了 `S''` 中的额外替换。

<!--
## Finishing Type Inference
-->

## 完成类型推断

<!--
Let's review what we've done so far. We started with this language:
-->

让我们回顾一下到目前为止所做的工作。我们从这门语言开始：

```text
e ::= n | i | b
    | if e1 then e2 else e3
    | fun x -> e
    | e1 e2

n ::= x | bop

bop ::= ( + ) | ( * ) | ( <= )

t ::= int | bool | t1 -> t2
```

<!--
We then introduced an algorithm for inferring a type of an expression. That type
came along with a set of constraints. The algorithm was expressed in the form of
a relation `env |- e : t -| C`.
-->

然后我们引入了一种推断表达式类型的算法。该类型附带一个约束集。
该算法以关系 `env |- e : t -| C` 的形式表达。

<!--
Next, we introduced the unification algorithm for solving constraint sets. That
algorithm produces as output a sequence `S` of substitutions, or it fails. If it
fails, then `e` is not typeable.
-->

接下来，我们引入了用于求解约束集的合一算法。该算法输出一个替换序列 `S`，或者失败。
如果失败，说明 `e` 是不可类型化的。

<!--
To finish type inference and reconstruct the type of `e`, we just compute `t S`.
That is, we apply the solution to the constraints to the type `t` produced by
constraint generation.
-->

为了完成类型推断并重建 `e` 的类型，我们只需计算 `t S`。
也就是说，我们把约束的解应用到约束生成阶段产生的类型 `t` 上。

<!--
Let `p` be that type. That is, `p = t S`. It's possible to prove `p` is the
*principal* type for the expression, meaning that if `e` also has type `t` for
any other `t`, then there exists a substitution `S` such that `t = p S`.
-->

令 `p` 为该类型，即 `p = t S`。可以证明 `p` 是该表达式的【主类型|Principal Type】，
意味着如果对于其他任意 `t`，`e` 也具有类型 `t`，那么存在替换 `S` 使得 `t = p S`。

<!--
For example, the principal type of the identity function `fun x -> x` would be
`'a -> 'a`. But you could also give that function the less helpful type
`int -> int`. What we're saying is that HM will produce `'a -> 'a`, not
`int -> int`. So in a sense, HM actually infers the most "lenient" type that is
possible for an expression.
-->

例如，恒等函数 `fun x -> x` 的主类型是 `'a -> 'a`。但你也可以给该函数赋予不太有用的类型 `int -> int`。
我们的意思是，HM 算法会得出 `'a -> 'a`，而非 `int -> int`。
所以在某种意义上，HM 实际推断出的是一个表达式所可能拥有的最「宽松」的类型。

<!--
**A Worked Example.** Let's infer the type of the following expression:
-->

**一个演算示例。** 让我们推断以下表达式的类型：

```ocaml
fun f -> fun x -> f (( + ) x 1)
```

<!--
It's not much code, but this will get quite involved!
-->

代码没几行，但过程会相当复杂！

{{ video_embed | replace("%%VID%%", "trmq3wYcUxU")}}

<!--
We start in the initial environment `I` that, among other things, maps `( + )`
to `int -> int -> int`.
-->

我们从初始环境 `I` 开始，它除了其他内容外，还将 `( + )` 映射到 `int -> int -> int`。

```text
I |- fun f -> fun x -> f (( + ) x 1)
```

<!--
For now we leave off the `: t -| C`, because that's the output of constraint
generation. We haven't figured out the output yet! Since we have a function, we
use the function rule for inference to proceed by introducing a fresh type
variable for the argument:
-->

现在我们先省略 `: t -| C`，因为那是约束生成的输出，我们还没算出来呢！
由于这是一个函数，我们使用推断的函数规则，为参数引入一个新鲜类型变量以继续：

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)  <-- Here
```

<!--
Again we have a function, hence a fresh type variable:
-->

又是一个函数，因此再引入一个新鲜类型变量：

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)  <-- Here
```

<!--
Now we have an application expression. Before dealing with it, we need to
descend into its subexpressions. The first one is easy. It's just a variable. So
we finally can finish a judgment with the variable's type from the environment,
and an empty constraint set.
-->

现在我们有一个应用表达式。在处理它之前，需要深入它的子表达式。第一个很简单，它只是一个变量。
所以我们终于可以用环境中的变量类型和空约束集完成一条判断。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}  <-- Here
```

<!--
Next is the second subexpression.
-->

接下来是第二个子表达式。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1  <-- Here
```

<!--
That is another application, so we need to handle its subexpressions. Recall
that `( + ) x 1` is parsed as `(( + ) x) 1`. So the first subexpression is the
complicated one to handle.
-->

那是另一个应用，所以我们需要处理它的子表达式。记住 `( + ) x 1` 被解析为 `(( + ) x) 1`，
因此第一个子表达式是需要处理的复杂部分。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1
        I, f : 'a, x : 'b |- ( + ) x  <-- Here
```

<!--
Yet another application.
-->

又是一个应用。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1
        I, f : 'a, x : 'b |- ( + ) x
          I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}  <-- Here
```

<!--
That one was easy, because we just had to look up the name `( + )` in the
environment. The next is also easy, because we just look up `x`.
-->

这个很简单，因为我们只需在环境中查找名称 `( + )`。下一个也很简单，只需查找 `x`。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1
        I, f : 'a, x : 'b |- ( + ) x
          I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}
          I, f : 'a, x : 'b |- x : 'b -| {}  <-- Here
```

<!--
At last, we're ready to resolve a function application! We introduce a fresh
type variable and add a constraint. The constraint is that the inferred type
`int -> int -> int` of the left-hand subexpression must equal the inferred type
`'b` of the right-hand subexpression arrow the fresh type variable `'c`, that
is, `'b -> 'c`.
-->

终于，我们可以完成一个函数应用了！我们引入一个新鲜类型变量并添加一条约束。
这条约束是：左侧子表达式的推断类型 `int -> int -> int` 必须等于右侧子表达式的推断类型 `'b`
箭头新鲜类型变量 `'c`，即 `'b -> 'c`。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1
        I, f : 'a, x : 'b |- ( + ) x : 'c -| int -> int -> int = 'b -> 'c  <-- Here
          I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}
          I, f : 'a, x : 'b |- x : 'b -| {}
```

<!--
Now we're ready for the argument being passed to that function.
-->

现在来处理传给该函数的参数。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1
        I, f : 'a, x : 'b |- ( + ) x : 'c -| int -> int -> int = 'b -> 'c
          I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}
          I, f : 'a, x : 'b |- x : 'b -| {}
        I, f : 'a, x : 'b |- 1 : int -| {}  <-- Here
```

<!--
Again we can resolve a function application with a new type variable
and constraint.
-->

我们再次用一个新的类型变量和约束来完成一个函数应用。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1)
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1 : 'd -| 'c = int -> 'd, int -> int -> int = 'b -> 'c  <-- Here
        I, f : 'a, x : 'b |- ( + ) x : 'c -| int -> int -> int = 'b -> 'c
          I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}
          I, f : 'a, x : 'b |- x : 'b -| {}
        I, f : 'a, x : 'b |- 1 : int -| {}
```

<!--
And once more, a function application, so a new type variable and a new
constraint.
-->

再来一次函数应用，再引入一个新的类型变量和一条新约束。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1)
    I, f : 'a, x : 'b |- f (( + ) x 1) : 'e -| 'a = 'd -> 'e, 'c = int -> 'd, int -> int -> int = 'b -> 'c   <-- Here
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1 : 'd -| 'c = int -> 'd, int -> int -> int = 'b -> 'c
        I, f : 'a, x : 'b |- ( + ) x : 'c -| int -> int -> int = 'b -> 'c
          I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}
          I, f : 'a, x : 'b |- x : 'b -| {}
        I, f : 'a, x : 'b |- 1 : int -| {}
```

<!--
Now we finally get to finish off an anonymous function.  Its inferred type
is the fresh type variable `'b` of its parameter `x`, arrow the inferred
type `e` of its body.
-->

现在我们终于可以收尾一个匿名函数了。它的推断类型是其参数 `x` 的新鲜类型变量 `'b`，
箭头其函数体的推断类型 `'e`。

```text
I |- fun f -> fun x -> f (( + ) x 1)
  I, f : 'a |- fun x -> f (( + ) x 1) : 'b -> 'e -| 'a = 'd -> 'e, 'c = int -> 'd, int -> int -> int = 'b -> 'c   <-- Here
    I, f : 'a, x : 'b |- f (( + ) x 1) : 'e -| 'a = 'd -> 'e, 'c = int -> 'd, int -> int -> int = 'b -> 'c
      I, f : 'a, x : 'b |- f : 'a -| {}
      I, f : 'a, x : 'b |- ( + ) x 1 : 'd -| 'c = int -> 'd, int -> int -> int = 'b -> 'c
        I, f : 'a, x : 'b |- ( + ) x : 'c -| int -> int -> int = 'b -> 'c
          I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}
          I, f : 'a, x : 'b |- x : 'b -| {}
        I, f : 'a, x : 'b |- 1 : int -| {}
```

<!--
And the last anonymous function can now be complete in the same way:
-->

最后一个匿名函数现在也可以按同样方式完成：

```text
I |- fun f -> fun x -> f (( + ) x 1) : 'a -> 'b -> 'e -| 'a = 'd -> 'e, 'c = int -> 'd, int -> int -> int = 'b -> 'c  <-- Here
  I, f : 'a |- fun x -> f (( + ) x 1) : 'b -> 'e -| 'a = 'd -> 'e, 'c = int -> 'd, int -> int -> int = 'b -> 'c
    I, f : 'a, x : 'b |- f (( + ) x 1) : 'e -| 'a = 'd -> 'e, 'c = int -> 'd, int -> int -> int = 'b -> 'c
       I, f : 'a, x : 'b |- f : 'a -| {}
       I, f : 'a, x : 'b |- ( + ) x 1 : 'd -| 'c = int -> 'd, int -> int -> int = 'b -> 'c
         I, f : 'a, x : 'b |- ( + ) x : 'c -| int -> int -> int = 'b -> 'c
           I, f : 'a, x : 'b |- ( + ) : int -> int -> int -| {}
           I, f : 'a, x : 'b |- x : 'b -| {}
         I, f : 'a, x : 'b |- 1 : int -| {}
```

<!--
As a result of constraint generation, we know that the type of the expression is
`'a -> 'b -> 'e`, where
-->

作为约束生成的结果，我们知道表达式的类型是 `'a -> 'b -> 'e`，其中

```text
'a = 'd -> 'e
'c = int -> 'd
int -> int -> int = 'b -> 'c
```

<!--
To solve that system of equations, we use the unification algorithm:
-->

为了求解这个方程组，我们使用合一算法：

```text
unify('a = 'd -> 'e, 'c = int -> 'd, int -> int -> int = 'b -> 'c)
```

<!--
The first constraint yields a substitution `{('d -> 'e) / 'a}`, which we record
as part of the solution, and also apply it to the remaining constraints:
-->

第一条约束产生替换 `{('d -> 'e) / 'a}`，我们将其记录为解的一部分，并应用到其余约束上：

```text
...
=
{('d -> 'e) / 'a}; unify(('c = int -> 'd, int -> int -> int = 'b -> 'c) {('d -> 'e) / 'a})
=
{('d -> 'e) / 'a}; unify('c = int -> 'd, int -> int -> int = 'b -> 'c)
```

<!--
The second constraint behaves similarly to the first:
-->

第二条约束的处理与第一条类似：

```text
...
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; unify((int -> int -> int = 'b -> 'c) {(int -> 'd) / 'c})
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; unify(int -> int -> int = 'b -> int -> 'd)
```

<!--
The function constraint breaks down into two smaller constraints:
-->

函数约束被拆解成两条更小的约束：

```text
...
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; unify(int = 'b, int -> int = int -> 'd)
```

<!--
We get another substitution:
-->

我们又得到一个替换：

```text
...
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; {int / 'b}; unify((int -> int = int -> 'd) {int / 'b})
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; {int / 'b}; unify(int -> int = int -> 'd)
```

<!--
Then we get to break down another function constraint:
-->

然后我们再拆解另一条函数约束：

```text
...
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; {int / 'b}; unify(int = int, int = 'd)
```

<!--
The first of the resulting new constraints is trivial and just gets dropped:
-->

得到的新约束中第一条是平凡的，直接丢弃：

```text
...
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; {int / 'b}; unify(int = 'd)
```

<!--
The very last constraint gives us one more substitution:
-->

最后一条约束再给我们一个替换：

```text
=
{('d -> 'e) / 'a}; {(int -> 'd) / 'c}; {int / 'b}; {int / 'd}
```

<!--
To finish, we apply the substitution output by unification to the type inferred
by constraint generation:
-->

最后，我们把合一算法输出的替换应用到约束生成所推断出的类型上：

```text
('a -> 'b -> 'e) {('d -> 'e) / 'a}; {(int -> 'd) / 'c}; {int / 'b}; {int / 'd}
=
(('d -> 'e) -> 'b -> 'e) {(int -> 'd) / 'c}; {int / 'b}; {int / 'd}
=
(('d -> 'e) -> 'b -> 'e) {int / 'b}; {int / 'd}
=
(('d -> 'e) -> int -> 'e) {int / 'd}
=
(int -> 'e) -> int -> 'e
```

<!--
And indeed that is the same type that OCaml would infer for the original
expression:
-->

这确实与 OCaml 为原表达式推断出的类型相同：

```ocaml
# fun f -> fun x -> f (( + ) x 1);;
- : (int -> 'a) -> int -> 'a = <fun>
```

<!--
Except that OCaml uses a different type variable identifier. OCaml is nice to us
and "lowers" the type variables down to smaller letters of the alphabet. We
could do that too with a little extra work.
-->

只不过 OCaml 使用了不同的类型变量标识符。OCaml 很贴心地把类型变量「降级」成了字母表中更靠前的字母。
多花一点功夫，我们也可以做到这一点。

<!--
**Type Errors.** In reality there is yet another piece to type inference. If
unification fails, the compiler or interpreter needs to produce a helpful error
message. That's an important engineering challenge that we won't address here.
It requires keeping track of more than just constraints: we need to know why a
constraint was introduced, and the ramification of its violation. We also need
to track the constraint back to the lexical piece of code that produced it, so
that programmers can see where the problem occurs. And since it's possible that
constraints can be processed in many different orders, there are many possible
error messages that could be produced. Figuring out which one will lead the
programmer to the root cause of an error, instead of some downstream consequence
of it, is an area of ongoing research.
-->

**类型错误。** 现实中，类型推断还有另一部分。如果合一失败，编译器或解释器需要生成有帮助的错误信息。
这是一个重要的工程挑战，但这里不作讨论。它需要跟踪的不仅仅是约束本身：
我们还需要知道某条约束为何被引入，以及违反它会带来什么后果。
我们还需要将约束追溯回产生它的词法代码片段，以便程序员看到问题出在哪里。
而且由于约束可以按多种不同顺序处理，可能产生的错误信息有很多种。
弄清哪一条信息能把程序员引向错误的根本原因，而非它的某个下游后果，是一个仍在持续研究的领域。

{{ video_embed | replace("%%VID%%", "1jjGyPA9o1g")}}

<!--
## Let Polymorphism
-->

## Let 多态

<!--
Now we'll add `let` expressions to our little language:
-->

现在我们把 `let` 表达式加入到这门小语言中：

```text
e ::= x | i | b | e1 bop e2
    | if e1 then e2 else e3
    | fun x -> e
    | e1 e2
    | let x = e1 in e2   (* new *)
```

{{ video_embed | replace("%%VID%%", "tB8sDHFT54I")}}

<!--
It turns out type inference for them is considerably trickier than might be
expected. The naive approach would be to add this constraint generation rule:
-->

事实证明，它们的类型推断比预期的要棘手得多。朴素的做法是添加下面这条约束生成规则：

```text
env |- let x = e1 in e2 : t2 -| C1, C2
  if env |- e1 : t1 -| C1
  and env, x : t1 |- e2 : t2 -| C2
```

<!--
From the type-checking perspective, that's the same rule we've always used.
And for many `let` expressions it works perfectly fine. For example:
-->

从类型检查的角度看，这与我们一直使用的规则相同。而且对于许多 `let` 表达式，它工作得完全正常。例如：

```text
{} |- let x = 42 in x : int -| {}
  {} |- 42 : int -| {}
  x : int |- x : int -| {}
```

<!--
The problem is that when the value being bound is a polymorphic function, that
rule generates constraints that are too restrictive. For example, consider the
identity function:
-->

问题在于，当绑定的值是一个多态函数时，这条规则生成的约束过于严格。例如，考虑恒等函数：

```ocaml
let id = fun x -> x in
let a = id 0 in
id true
```

<!--
OCaml has no trouble inferring the type of `id` as `'a -> 'a` and permitting it
to be applied both to an `int` and a `bool`. But the rule above isn't so
permissive about application to both types. When we use it, we generate the
following types and constraints:
-->

OCaml 可以毫不费力地把 `id` 的类型推断为 `'a -> 'a`，并允许它同时应用于 `int` 和 `bool`。
但上面的规则对于同时应用于两种类型就没那么宽容了。使用它时，我们会生成以下类型和约束：

```text
{} |- let id = fun x -> x in (let a = id 0 in id true) : 'c -| 'a -> 'a = int -> 'b, 'a -> 'a = bool -> 'c
  {} |- fun x -> x : 'a -| {}
    x : 'a |- x : 'a -| {}
  id : 'a -> 'a |- let a = id 0 in id true : 'c -| 'a -> 'a = int -> 'b, 'a -> 'a = bool -> 'c   <--- POINT 1
    id : 'a -> 'a |- id 0 : 'b -| 'a -> 'a = int -> 'b
      id : 'a -> 'a |- id : 'a -> 'a -| {}
      id : 'a -> 'a |- 0 : int -| {}
    id : 'a -> 'a, a : 'b |- id true : 'c -| 'a -> 'a = bool -> 'c   <--- POINT 2
      id : 'a -> 'a, a : 'b |- id : 'a -> 'a -| {}
      id : 'a -> 'a, a : 'b |- true : bool -| {}
```

<!--
Notice that we do infer a type `'a -> 'a` for `id`, which you can see in the
environment in later lines of the example. But, at Point 1, we infer a
constraint `'a -> 'a = int -> 'b`, and at Point 2, we infer
`'a -> 'a = bool -> 'c`. When the unification algorithm encounters those
constraints, it will break them down into `'a = int`, '`a = 'b`, `'a = bool`,
and `'a = 'c`. The first and third of those are contradictory, because we can't
have `'a = int` and `'a = bool`. One or the other will be substituted away
during unification, leaving an unsatisfiable constraint `int = bool`. At that
point unification will fail, declaring the program to be ill-typed.
-->

注意，我们确实为 `id` 推断出了类型 `'a -> 'a`，这在例子后面几行的环境中可以看到。
但是，在 Point 1 处我们推断出约束 `'a -> 'a = int -> 'b`，而在 Point 2 处我们推断出
`'a -> 'a = bool -> 'c`。合一算法遇到这些约束时，会把它们拆解为 `'a = int`、`'a = 'b`、
`'a = bool` 和 `'a = 'c`。其中第一条和第三条互相矛盾，因为 `'a` 不可能既等于 `int` 又等于 `bool`。
合一过程中其中一条会被替换掉，留下一个不可满足的约束 `int = bool`。此时合一将会失败，判定该程序为不良类型。

<!--
The problem is that the `'a` type variable in the inferred type of `id` stands
for an unknown but **fixed** type. At each application of `id`, we want to let
`'a` become a **different** type, instead of forcing it to always be the same
type.
-->

问题在于，`id` 推断类型中的类型变量 `'a` 代表一个未知但**固定**的类型。
在每次应用 `id` 时，我们希望让 `'a` 变成**不同**的类型，而非强制它始终是同一个类型。

{{ video_embed | replace("%%VID%%", "me-Ll7mjNh8")}}

<!--
The solution to the problem of polymorphism for `let` expressions is not simple.
It requires us to introduce a new kind of type: a *type scheme*. Type schemes
resemble *universal quantification* from mathematical logic. For example, in
logic you might write, "for all natural numbers $x$, it holds that $0 \cdot x
= 0$". The "for all" is the universal quantification: it abstracts away from a
particular $x$ and states a property that is true of all natural numbers.
-->

解决 `let` 表达式多态问题的方案并不简单。它需要我们引入一种新的类型：【类型方案|Type Scheme】。
类型方案类似于数理逻辑中的【全称量化|Universal Quantification】。例如，在逻辑中你可能会写：
「对于所有自然数 $x$，都有 $0 \cdot x = 0$。」这里的「对于所有」就是全称量化：
它抽象掉具体的 $x$，陈述一个对所有自然数都成立的性质。

<!--
A type scheme is written `'a . t`, where `'a` is a type variable and `t` is a
type in which `'a` may appear. For example, `'a . 'a -> 'a` is a type scheme. It
is the type of a function that takes in a value of type `'a` and returns a value
of type `'a`, for all `'a`. Thus, it is the type of the polymorphic identity
function.
-->

类型方案写作 `'a . t`，其中 `'a` 是类型变量，`t` 是 `'a` 可能出现其中的类型。
例如，`'a . 'a -> 'a` 就是一个类型方案。它是这样一个函数的类型：对于所有 `'a`，
它接收类型为 `'a` 的值并返回类型为 `'a` 的值。因此，它正是多态恒等函数的类型。

<!--
We can also have many type variables to the left of the dot in a type scheme.
For example, `'a 'b . 'a -> 'b -> 'a` is the type of a function that takes in
two arguments and returns the first. In OCaml, we could write that as
`fun x y -> x`. Note that utop infers the type of it as we would expect:
-->

类型方案的点号左侧也可以有多个类型变量。例如，`'a 'b . 'a -> 'b -> 'a` 是一个接收两个参数并返回第一个参数的函数的类型。
在 OCaml 中，我们可以写成 `fun x y -> x`。注意 utop 会如我们所预期地推断其类型：

```ocaml
# let f = fun x y -> x;;
val f : 'a -> 'b -> 'a = <fun>
```

<!--
But we could actually manually write down an annotation with a type scheme:
-->

但实际上我们可以手动写出带有类型方案的标注：

```ocaml
# let f : 'a 'b . 'a -> 'b -> 'a = fun x y -> x;;
val f : 'a -> 'b -> 'a = <fun>
```

<!--
Note that OCaml accepts our manual type annotation but doesn't include the
`'a 'b .` part of it in its output. **But it's implicitly there and always has
been.** In general, anytime OCaml has inferred a type `t` and that type has had
type variables in it, in reality it's a type scheme. For example, the type of
`List.length` is really a type scheme:
-->

注意 OCaml 接受了我们的手动类型标注，但在输出中没有包含 `'a 'b .` 这一部分。
**但它实际上一直在那里，只是隐式存在。** 一般来说，每当 OCaml 推断出包含类型变量的类型 `t` 时，
它实际上都是一个类型方案。例如，`List.length` 的类型实际上就是一个类型方案：

```ocaml
# let mylen : 'a . 'a list -> int = List.length;;
val mylen : 'a list -> int = <fun>
```

<!--
OCaml just doesn't bother outputting the list of type variables that are to the
left of the dot in the type scheme. Really they'd just clutter the output, and
many programmers never need to know about them. But now that you're learning
type inference, it's time for you to know.
-->

OCaml 只是懒得输出类型方案点号左侧的类型变量列表。说真的，它们只会让输出显得杂乱，
而且许多程序员根本不需要知道它们。但既然你正在学习类型推断，现在是时候了解了。

<!--
Now that we have type schemes, we'll have static environments that map names to
type schemes. We can think of types as being special cases of type schemes in
which the list of type variables is empty. With type schemes, the `let` rule
changes in only one way from the naive rule above, which is the `generalize` on
the last line:
-->

既然有了类型方案，我们的静态环境就会把名称映射到类型方案。
我们可以把普通类型看作类型变量列表为空的特殊类型方案。有了类型方案之后，`let` 规则与上面的朴素规则相比只有一处变化，
那就是最后一行的 `generalize`：

```text
env |- let x = e1 in e2 : t2 -| C1, C2
  if env |- e1 : t1 -| C1
  and generalize(C1, env, x : t1) |- e2 : t2 -| C2
```

<!--
The job of `generalize` is to take a type like `'a -> 'a` and _generalize_ it
into a type scheme like `'a . 'a -> 'a` in an environment `env` against
constraints `C1`. Let's come back to how it works in a minute. Before that,
there's one other rule that needs to change, which is the name rule:
-->

`generalize` 的任务是在环境 `env` 中针对约束 `C1`，把像 `'a -> 'a` 这样的类型**泛化**为像
`'a . 'a -> 'a` 这样的类型方案。我们过一会儿再讲它具体怎么工作。在此之前，还有另一条规则需要修改，那就是名称规则：

```text
env |- n : instantiate(env(n)) -| {}
```

<!--
The only thing that changes there is that use of `instantiate`. Its job is to
take a type scheme like `'a . 'a -> 'a` and _instantiate_ it into a new type
(and here we strictly mean a type, not a type scheme) with fresh type variables.
For example, `'a . 'a -> 'a` could be instantiated as `'b -> 'b`, if `'b` isn't
yet in use anywhere else as a type variable.
-->

这里唯一的变化就是使用了 `instantiate`。它的任务是把像 `'a . 'a -> 'a` 这样的类型方案，
用新鲜的类型变量**实例化**为一个新类型（这里我们严格指普通类型，而非类型方案）。
例如，如果 `'b` 尚未在别处用作类型变量，那么 `'a . 'a -> 'a` 就可以实例化为 `'b -> 'b`。

<!--
Here's how those two revised rules work together to get our earlier example with
the identify function right:
-->

以下是这两条修改后的规则如何配合，从而正确处理前面恒等函数例子的过程：

```text
{} |- let id = fun x -> x in (let a = id 0 in id true)
  {} |- fun x -> x : 'a -> 'a -| {}
    x : 'a |- x : 'a -| {}
  id : 'a . 'a -> 'a |- let a = id 0 in id true   <--- POINT 1
```

<!--
Let's pause there at Point 1. When `id` is put into the environment by the `let`
rule, its type is generalized from `'a -> 'a` to `'a . 'a -> 'a`; that is, from
a type to a type scheme. That records the fact that each application of `id`
should get to use its own value for `'a`. Going on:
-->

我们在 Point 1 处暂停一下。当 `let` 规则把 `id` 放入环境时，它的类型从 `'a -> 'a`
泛化成了 `'a . 'a -> 'a`；即从普通类型变成了类型方案。这记录了一个事实：`id` 的每次应用都可以为 `'a` 使用自己独立的值。继续：

```text
{} |- let id = fun x -> x in (let a = id 0 in id true)
  {} |- fun x -> x : 'a -> 'a -| {}
    x : 'a |- x : 'a -| {}
  id : 'a . 'a -> 'a |- let a = id 0 in id true   <--- POINT 1
    id : 'a . 'a -> 'a |- id 0
      id : 'a . 'a -> 'a |- id : 'b -> 'b -| {}   <--- POINT 3
```

<!--
Pausing here at Point 3, when `id` is applied to `0`, we instantiate its type
variable `'a` with a fresh type variable `'b`. Let's finish:
-->

在 Point 3 处暂停，当 `id` 应用于 `0` 时，我们用一个新鲜类型变量 `'b` 来实例化它的类型变量 `'a`。完成剩余部分：

```text
{} |- let id = fun x -> x in (let a = id 0 in id true) : 'e -| 'b -> 'b = int -> 'c, 'd -> 'd = bool -> 'e
  {} |- fun x -> x : 'a -> 'a -| {}
    x : 'a |- x : 'a -| {}
  id : 'a . 'a -> 'a |- let a = id 0 in id true : 'e -| 'b -> 'b = int -> 'c, 'd -> 'd = bool -> 'e   <--- POINT 1
    id : 'a . 'a -> 'a |- id 0 : 'c -| 'b -> 'b = int -> 'c
      id : 'a . 'a -> 'a |- id : 'b -> 'b -| {}   <--- POINT 3
      id : 'a . 'a -> 'a |- 0 : int -| {}
    id : 'a . 'a -> 'a, a : 'b |- id true : 'e -| 'd -> 'd = bool -> 'e   <--- POINT 2
      id : 'a . 'a -> 'a, a : 'b |- id : 'd -> 'd -| {}   <--- POINT 4
      id : 'a . 'a -> 'a, a : 'b |- true : bool -| {}
```

<!--
At Point 4, when `id` is applied to `true`, we again instantiate its type
variable `'a` with a fresh type variable, this time `'d`. So the constraints
collected at Points 1 and 2 are no longer contradictory, because they are
talking about different type variables. Those constraints are:
-->

在 Point 4 处，当 `id` 应用于 `true` 时，我们再次用一个新鲜类型变量实例化它的类型变量 `'a`，
这次是 `'d`。因此，在 Point 1 和 Point 2 处收集到的约束不再矛盾，因为它们讨论的是不同的类型变量。这些约束是：

```text
'b -> 'b = int -> 'c
'd -> 'd = bool -> 'e
```

<!--
The unification algorithm will therefore conclude:
-->

因此合一算法会得出结论：

```text
'b = int
'c = int
'd = bool
'e = bool
```

<!--
So the entire expression is successfully inferred to have type `bool`.
-->

于是整个表达式成功被推断为具有类型 `bool`。

<!--
**Instantiation and Generalization.** We used two new functions, `instantiate`
and `generalize`, to define type inference for `let` expressions. We need to
define those functions.
-->

**实例化与泛化。** 我们用了两个新函数 `instantiate` 和 `generalize` 来定义 `let` 表达式的类型推断。
我们需要定义这两个函数。

<!--
The easy one is `instantiate`.  Given a type scheme `'a1 'a2 ... 'an . t`,
we instantiate it by:
-->

简单的是 `instantiate`。给定类型方案 `'a1 'a2 ... 'an . t`，我们通过以下方式实例化它：

<!--
- choosing `n` fresh type variables, and
- substituting each of those for `'a1` through `'an` in `t`.
-->

- 挑选 `n` 个新鲜类型变量，以及
- 在 `t` 中用它们分别替换 `'a1` 到 `'an`。

<!--
Substitution is uncomplicated here, compared to how it was for evaluation in
the substitution model, because there is nothing in a type that can bind
variable names.
-->

与求值替换模型相比，这里的替换并不复杂，因为类型中没有任何能够绑定变量名的结构。

<!--
But `generalize` requires more work.  Here's the `let` rule again:
-->

但 `generalize` 需要更多工作。再看一遍 `let` 规则：

```text
env |- let x = e1 in e2 : t2 -| C1, C2
  if env |- e1 : t1 -| C1
  and generalize (C1, env, x : t1) |- e2 : t2 -| C2
```

<!--
To generalize `t1`, we do the following.
-->

要泛化 `t1`，我们执行以下步骤。

<!--
First, we pretend like `e1` is all that matters, and that the rest of the `let`
expression doesn't exist. If `e1` were the entire program, how would we finish
type inference? We'd run the unification algorithm on `C1`, get a substitution
`S`, and return `t1 S` as the inferred type of `e1`. So, do that now. Let's call
that inferred type `u1`. Let's also apply `S` to `env` to get a new environment
`env1`, which now reflects all the type information we've gleaned from `e1`.
-->

首先，假装只有 `e1` 重要，`let` 表达式的其余部分不存在。如果 `e1` 就是整个程序，
我们会如何完成类型推断？我们会在 `C1` 上运行合一算法，得到替换 `S`，然后返回 `t1 S` 作为 `e1` 的推断类型。
现在就这样去做，把得到的推断类型记为 `u1`。同时把 `S` 应用到 `env` 上得到新环境 `env1`，
它现在反映了我们从 `e1` 中收集到的全部类型信息。

<!--
Second, we figure out which type variables in `u1` should be generalized. Why
not all of them? Because some type variables could have been introduced by code
that surrounds the `let` expression, e.g.,
-->

其次，弄清 `u1` 中的哪些类型变量应该被泛化。为什么不全部泛化？
因为有些类型变量可能是由包围该 `let` 表达式的外围代码引入的，例如：

```ocaml
fun x ->
  (let y = e1 in e2) (let z = e3 in e4)
```

<!--
The type variable for `x` should not be generalized in inferring the type of
either `y` or `z`, because `x` has to have the same type in all four
subexpressions, `e1` through `e4`. Generalizing could mistakenly allow `x` to
have one type in `e1` and `e2`, but a different type in `e3` and `e4`.
-->

在推断 `y` 或 `z` 的类型时，不应泛化 `x` 的类型变量，因为 `x` 在 `e1` 到 `e4`
这四个子表达式中必须具有相同的类型。泛化它可能会错误地允许 `x` 在 `e1` 和 `e2` 中是一种类型，
而在 `e3` 和 `e4` 中是另一种类型。

<!--
So instead we generalize only variables that **are** in `u1` but are **not** in
`env1`. That way we generalize only the type variables from `e1`, not variables
that were already in the environment when we started inferring the `let`
expression's type. Suppose those variables are `'a1 ... 'an`. The type scheme we
give to `x` is then `'a1 ... 'an . u1`.
-->

因此，我们只泛化那些**在** `u1` 中但**不在** `env1` 中的变量。
这样我们就只泛化来自 `e1` 的类型变量，而非开始推断 `let` 表达式类型时就已经在环境中的变量。
假设这些变量是 `'a1 ... 'an`。那么我们赋予 `x` 的类型方案就是 `'a1 ... 'an . u1`。

<!--
Putting all that together, we end up with:
-->

综合以上全部步骤，我们最终得到：

```text
generalize(C1, env, x : t1) =
  env1, x : 'a1 ... 'an . u1
```

<!--
Returning to our example with the identify function from above, we had
`generalize({}, {}, x : 'a -> 'a)`. In that rather simple case, `unify`
discovers no new equalities from the environment, so `u1 = 'a -> 'a` and
`env1 = {}`. The only type variable in `u1` is `'a`, and it doesn't appear in
`env1`. So `'a` is generalized, yielding `'a . 'a -> 'a` as the type scheme for
`id`.
-->

回到上面恒等函数的例子，我们有 `generalize({}, {}, x : 'a -> 'a)`。
在这个相当简单的情况中，`unify` 没有从环境中发现任何新等式，所以 `u1 = 'a -> 'a` 且 `env1 = {}`。
`u1` 中唯一的类型变量是 `'a`，且它没有出现在 `env1` 中。于是 `'a` 被泛化，
得到 `'a . 'a -> 'a` 作为 `id` 的类型方案。

<!--
## Polymorphism and Mutability
-->

## 多态与可变性

{{ video_embed | replace("%%VID%%", "6tj9WrRqPeU")}}

<!--
There is yet one more complication to type inference for `let` expressions. It
appears when we add mutable references to the language. Consider this example
code, which does not type check in OCaml:
-->

`let` 表达式的类型推断还有最后一个复杂问题，它在我们向语言添加可变引用时出现。
考虑下面这段在 OCaml 中无法通过类型检查的示例代码：

```ocaml
let succ = fun x -> ( + ) 1 x;;
let id = fun x -> x;;
let r = ref id;;
r := succ;;
!r true;;  (* error *)
```

<!--
It's clear we should infer `succ : int -> int` and `id : 'a . 'a -> 'a`. But
what should the type of `r` be? It's tempting to say we should infer
`r : 'a . ('a -> 'a) ref`. That would let us instantiate the type of `r` to be
`(int -> int) ref` on line 4 and store `succ` in `r`. But it also would let us
instantiate the type of `r` to be `(bool -> bool) ref` on line 5. That's a
disaster: it causes the application of `succ` to `true`, which is not type safe.
-->

显然我们应该推断出 `succ : int -> int` 和 `id : 'a . 'a -> 'a`。但 `r` 的类型应该是什么？
人们很容易想说应该推断为 `r : 'a . ('a -> 'a) ref`。那样我们就可以在第 4 行把 `r` 的类型实例化为
`(int -> int) ref` 并把 `succ` 存入 `r`；但这也会允许我们在第 5 行把 `r` 的类型实例化为
`(bool -> bool) ref`。那是一场灾难：它会导致 `succ` 被应用到 `true` 上，这是不类型安全的。

<!--
The solution adopted by OCaml and related languages is called the *value
restriction:* the type system is designed to prevent a polymorphic mutable value
from ever holding more than one type. Let's redo some of that example again,
pausing to look at the toplevel output:
-->

OCaml 及相关语言采用的解决方案称为【值限制|Value Restriction】：
类型系统被设计为防止一个多态可变值持有超过一种类型。让我们重做刚才例子的部分步骤，暂停看看顶层环境的输出：

```ocaml
# let id = fun x -> x;;
val id : 'a -> 'a = <fun>   (* as expected *)

# let r = ref id;;
val r : ('_weak1 -> '_weak1) ref = { ... }   (* what is _weak? *)

# r;;
- : ('_weak1 -> '_weak1) ref = { ... }   (* it's consistent at least *)

# r := succ;;
- : unit = ()

# r;;
- : (int -> int) ref = { ... }   (* did r just change type ?! *)
```

<!--
When the type of `r` is inferred, OCaml gives it a type involving a _weak_ type
variable. All such variables have a name starting with `'_weak`. A weak type
variable is one that has not been generalized hence cannot be instantiated on
multiple types. Rather, it indicates a single type that is not yet known. Think
of it as type inference for that variable is not yet finished: OCaml is waiting
for more information to pin down precisely what it is. When `r := succ` is
executed, that information finally becomes available. OCaml infers that
`'_weak1 = int` from the type of `succ`. Then OCaml replaces `'_weak1` with
`int` everywhere. That's what yields an error on the final line:
-->

推断 `r` 的类型时，OCaml 给它赋予了一个包含【弱类型变量|Weak Type Variable】的类型。
所有这类变量的名称都以 `'_weak` 开头。弱类型变量是尚未被泛化、因此不能被实例化为多种类型的变量。
相反，它表示一个尚未知晓的单一类型。你可以把它理解为对该变量的类型推断尚未完成：
OCaml 正在等待更多信息来确切锁定它是什么。当执行 `r := succ` 时，这些信息终于变得可用了。
OCaml 从 `succ` 的类型推断出 `'_weak1 = int`，然后在所有地方把 `'_weak1` 替换为 `int`。
正是这一点在最后一行引发了错误：

```text
# !r true;;
Error: This expression has type bool but an expression was expected of type int
```

<!--
Since `r : (int -> int) ref`, we cannot apply `!r` to a `bool`.
-->

由于 `r : (int -> int) ref`，我们不能把 `!r` 应用到 `bool` 上。

<!--
We won't cover the implementation of weak type variables here.
-->

我们在这里不介绍弱类型变量的实现。

<!--
But, let's not leave this topic of the interaction between polymorphic types and
mutability yet. You might be tempted to think that it's a phenomenon that
affects only OCaml. But indeed, even Java suffers.
-->

不过，先别急着离开多态类型与可变性相互作用的这个话题。你可能会以为这只是影响 OCaml 的现象。
但事实上，就连 Java 也受此影响。

<!--
Consider the following class hierarchy:
-->

考虑以下类层次结构：

```java
class Animal { }
class Elephant extends Animal { }
class Rabbit extends Animal { }
```

<!--
Now suppose we create an array of animals:
-->

现在假设我们创建一个动物数组：

```java
Animal[] a= new Rabbit[2]
```

<!--
Here we are using *subtype polymorphism* to assign an array of `Rabbit` objects
to an `Animal[]` reference. That's not the same as *parametric polymorphism* as
we've been using in OCaml, but it's nonetheless polymorphism.
-->

这里我们使用【子类型多态|Subtype Polymorphism】将一个 `Rabbit` 对象数组赋值给 `Animal[]` 引用。
这与我们在 OCaml 中一直使用的【参数多态|Parametric Polymorphism】不同，但它仍然是多态。

<!--
What if we try this?
-->

如果我们尝试这样做呢？

```java
a[0]= new Elephant()
```

<!--
Since `a` is typed as an `Animal` array, it stands to reason that we could
assign an elephant object into it, just as we could assign a rabbit object. And
indeed that code is fine according to the Java compiler. But Java gives us a
runtime error if we run that code!
-->

由于 `a` 的类型是 `Animal` 数组，按理说我们可以往里面赋值一个大象对象，就像可以赋值兔子对象一样。
而且 Java 编译器确实认为这段代码没问题。但如果我们运行这段代码，Java 会报运行时错误！

```java
Exception java.lang.ArrayStoreException
```

<!--
The problem is that mutating the first array element to be a rabbit would leave
us with a `Rabbit` array in which one element is a `Elephant`. (Ouch! An
elephant would sit on a rabbit. Poor bun bun.) But in Java, the type of every
object of an array is supposed to be a property of the array as a whole. Every
element of the array created by `new Rabbit[2]` therefore must be a `Rabbit`. So
Java prevents the assignment above by detecting the error at run time and
raising an exception.
-->

问题在于，把数组第一个元素修改为大象（译注：原文此处笔误写成了 rabbit），
会导致一个 `Rabbit` 数组中混入一个 `Elephant` 元素。（哎哟！一头大象坐在一只兔子身上，可怜的小兔兔。）
但在 Java 中，数组每个元素的类型应当是数组整体的属性。因此由 `new Rabbit[2]` 创建的数组的每个元素都必须是 `Rabbit`。
于是 Java 在运行时检测这一错误并抛出异常，从而阻止了上述赋值。

<!--
This is really the value restriction in another guise! The type of a value
stored in a mutable location may not change, according to the value restriction.
With arrays, Java implements that with a run-time check, instead of rejecting
the program at compile time. This strikes a balance between soundness
(preventing errors from happening) and expressivity (allowing more error-free
programs to type check).
-->

这其实是值限制的另一种化身！根据值限制，存储在可变位置中的值的类型不得改变。
对于数组，Java 通过运行时检查来实现这一点，而非在编译时拒绝程序。
这在可靠性（防止错误发生）和表达能力（允许更多无错程序通过类型检查）之间取得了平衡。
