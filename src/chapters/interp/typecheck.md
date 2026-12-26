<!--
# Type Checking
-->

# 类型检查

{{ video_embed | replace("%%VID%%", "_whuqDIWiO0")}}

<!--
Earlier, we skipped over the type checking phase. Let's come back to that now.
After lexing and parsing, the next phase of compilation is semantic analysis,
and the primary task of semantic analysis is type checking.
-->

前面我们跳过了类型检查阶段，现在回到这里。在词法分析和语法分析之后，编译的下一个阶段是语义分析，
而语义分析的主要任务就是类型检查。

<!--
A *type system* is a mathematical description of how to determine whether an
expression is *ill-typed* or *well-typed*, and in the latter case, what the type
of the expression is. A *type checker* is a program that implements a type
system, i.e., that implements the static semantics of the language.
-->

【类型系统|Type System】是一种数学描述，用于确定一个表达式是【不良类型|Ill-Typed】还是【良类型|Well-Typed】，
并在后者的情况下确定表达式的类型。【类型检查器|Type Checker】是实现类型系统的程序，
即实现语言的静态语义的程序。

<!--
Commonly, a type system is formulated as a ternary relation
$\mathit{HasType}(\Gamma, e, t)$, which means that expression $e$ has type $t$
in static environment $\Gamma$. A *static environment*, aka *typing context*, is
a map from identifiers to types. The static environment is used to record what
variables are in scope, and what their types are. The use of the Greek letter
$\Gamma$ for static environments is traditional.
-->

通常，类型系统被表述为一个三元关系 $\mathit{HasType}(\Gamma, e, t)$，表示表达式 $e$
在静态环境 $\Gamma$ 中具有类型 $t$。【静态环境|Static Environment】（又称【类型上下文|Typing Context】）
是一个从标识符到类型的映射。静态环境用于记录哪些变量处于作用域内以及它们的类型。
用希腊字母 $\Gamma$ 表示静态环境是一种传统。

<!--
That ternary relation $\mathit{HasType}$ is typically written with infix
notation, though, as $\Gamma \vdash e : t$. You can read the turnstile symbol
$\vdash$ as "proves" or "shows", i.e., the static environment $\Gamma$ shows
that $e$ has type $t$.
-->

不过，这个三元关系 $\mathit{HasType}$ 通常用中缀记法写作 $\Gamma \vdash e : t$。
你可以把十字转门符号 $\vdash$ 读作「证明」或「表明」，即静态环境 $\Gamma$ 表明 $e$ 具有类型 $t$。

<!--
Let's make that notation a little friendlier by eliminating the Greek and the
math typesetting. We'll just write `env |- e : t` to mean that static
environment `env` shows that `e` has type `t`. We previously used `env` to mean
a dynamic environment in the big-step relation `==>`. Since it's always possible
to see whether we're using the `==>` or `|-` relation, the meaning of `env` as
either a dynamic or static environment is always discernible.
-->

让我们去掉希腊字母和数学排版，让记法更友好一些。我们直接写作 `env |- e : t`，
表示静态环境 `env` 表明 `e` 具有类型 `t`。之前我们在大步关系 `==>` 中用 `env` 表示动态环境。
由于我们总是能看清当前使用的是 `==>` 关系还是 `|-` 关系，`env` 究竟表示动态环境还是静态环境总是可以分辨的。

<!--
Let's write `{}` for the empty static environment, and `x:t` to mean that `x` is
bound to `t`. So, `{foo:int, bar:bool}` would be the static environment is which
`foo` has type `int` and `bar` has type `bool`. A static environment may bind an
identifier at most once. We'll write `env[x -> t]` to mean a static environment
that contains all the bindings of `env`, and also binds `x` to `t`. If `x` was
already bound in `env`, then that old binding is replaced by the new binding to
`t` in `env[x -> t]`. As with dynamic environments, if we wanted a more
mathematical notation we would write $\mapsto$ instead of `->` in
`env[x -> v]`, but we're aiming for notation that is easily typed on a standard
keyboard.
-->

我们用 `{}` 表示空静态环境，用 `x:t` 表示 `x` 绑定到 `t`。因此，`{foo:int, bar:bool}`
表示 `foo` 类型为 `int`、`bar` 类型为 `bool` 的静态环境。一个静态环境对每个标识符最多绑定一次。
我们用 `env[x -> t]` 表示这样一个静态环境：它包含 `env` 的所有绑定，同时还将 `x` 绑定到 `t`。
如果 `x` 之前已经在 `env` 中绑定过，那么在 `env[x -> t]` 中，旧绑定会被新的 `t` 绑定所替换。
与动态环境一样，如果想要更具数学风格的记法，我们会在 `env[x -> v]` 中用 $\mapsto$ 代替 `->`，
但这里我们追求的是便于用标准键盘输入的记法。

<!--
With all that machinery, we can at last define what it means to be well-typed:
An expression `e` is **well-typed** in static environment `env` if there exists
a type `t` for which `env |- e : t`. The goal of a type checker is thus to find
such a type `t`, starting from some initial static environment.
-->

有了这些工具，我们终于可以定义良类型的含义：如果存在类型 `t` 使得 `env |- e : t`，
那么表达式 `e` 在静态环境 `env` 中是【良类型|Well-Typed】的。
因此，类型检查器的目标就是从某个初始静态环境出发，找到这样一个类型 `t`。

<!--
It's convenient to pretend that the initial static environment is empty. But in
practice, it's rare that a language truly uses the empty static environment to
determine whether a program is well-typed. In OCaml, for example, there are many
built-in identifiers that are always in scope, such as everything in the
`Stdlib` module.
-->

假装初始静态环境为空是很方便的。但在实践中，很少有语言真正使用空静态环境来判断程序是否是良类型的。
例如在 OCaml 中，有许多内置标识符始终处于作用域内，比如 `Stdlib` 模块中的所有内容。

<!--
## A Type System for SimPL
-->

## SimPL 的类型系统

{{ video_embed | replace("%%VID%%", "9Lxz8qS3uQ8")}}

<!--
Recall the syntax of SimPL:
-->

回想一下 SimPL 的语法：

```text
e ::= x | i | b | e1 bop e2
    | if e1 then e2 else e3
    | let x = e1 in e2

bop ::= + | * | <=
```

<!--
Let's define a type system `env |- e : t` for SimPL. The only types in SimPL are
integers and booleans:
-->

让我们为 SimPL 定义类型系统 `env |- e : t`。SimPL 中仅有的类型是整数和布尔值：

```text
t ::= int | bool
```

<!--
To define `|-`, we'll invent a set of *typing rules* that specify what the type
of an expression is based on the types of its subexpressions. In other words,
`|-` is an *inductively-defined relation*, as can be learned about in a discrete
math course. So, it has some base cases, and some inductive cases.
-->

为了定义 `|-`，我们将设计一组【类型规则|Typing Rule】，根据子表达式的类型来指定表达式的类型。
换言之，`|-` 是一个【归纳定义的关系|Inductively-Defined Relation】，正如在离散数学课程中所学的。
因此，它包含一些基本情况和一些归纳情况。

<!--
For the base cases, an integer constant has type `int` in any static environment
whatsoever, a Boolean constant likewise always has type `bool`, and a variable
has whatever type the static environment says it should have. Here are the
typing rules that express those ideas:
-->

对于基本情况：整数常量在任何静态环境中都具有类型 `int`，布尔常量同样始终具有类型 `bool`，
而变量则具有静态环境中为它指定的类型。以下是表达这些思想的类型规则：

```text
env |- i : int
env |- b : bool
{x : t, ...} |- x : t
```

<!--
The remaining syntactic forms are inductive cases.
-->

其余的句法形式都是归纳情况。

<!--
**Let.** As we already know from OCaml, we type check the body of a let
expression using a scope that is extended with a new binding.
-->

**Let。** 正如我们在 OCaml 中已经知道的那样，我们对 let 表达式的主体进行类型检查时，
会使用扩展了新绑定的作用域。

```text
env |- let x = e1 in e2 : t2
  if env |- e1 : t1
  and env[x -> t1] |- e2 : t2
```

<!--
The rule says that `let x = e1 in e2` has type `t2` in static environment `env`,
but only if certain conditions hold. The first condition is that `e1` has type
`t1` in `env`. The second is that `e2` has type `t2` in a new static
environment, which is `env` extended to bind `x` to `t1`.
-->

这条规则表明：`let x = e1 in e2` 在静态环境 `env` 中具有类型 `t2`，但前提是满足特定条件。
第一个条件是 `e1` 在 `env` 中具有类型 `t1`；第二个条件是 `e2` 在新的静态环境中具有类型 `t2`，
该新静态环境是 `env` 扩展了 `x` 到 `t1` 的绑定之后的结果。

<!--
**Binary operators.** We'll need a couple different rules for binary operators.
-->

**二元运算符。** 对于二元运算符，我们需要几条不同的规则。

```text
env |- e1 bop e2 : int
  if bop is + or *
  and env |- e1 : int
  and env |- e2 : int

env |- e1 <= e2 : bool
  if env |- e1 : int
  and env |- e2 : int
```

<!--
**If.** Just like OCaml, an if expression must have a Boolean guard, and its two
branches must have the same type.
-->

**If。** 与 OCaml 一样，if 表达式的条件（guard）必须是布尔类型，且它的两个分支必须具有相同的类型。

```text
env |- if e1 then e2 else e3 : t
  if env |- e1 : bool
  and env |- e2 : t
  and env |- e3 : t
```

<!--
## A Type Checker for SimPL
-->

## SimPL 的类型检查器

{{ video_embed | replace("%%VID%%", "BN_nIMgFZ_o")}}

<!--
Let's implement a type checker for SimPL, based on the type system we defined in
the previous section. You can download the completed type checker as part of the
SimPL interpreter: {{ code_link | replace("%%NAME%%", "simpl.zip") }}
-->

让我们根据上一节定义的类型系统，为 SimPL 实现一个类型检查器。
你可以作为 SimPL 解释器的一部分下载已完成的类型检查器：{{ code_link | replace("%%NAME%%", "simpl.zip") }}

<!--
We need a variant to represent types:
-->

我们需要一个变体来表示类型：

```ocaml
type typ =
  | TInt
  | TBool
```

<!--
The natural name for that variant would of course have been "type" not "typ",
but the former is already a keyword in OCaml. We have to prefix the constructors
with "T" to disambiguate them from the constructors of the `expr` type, which
include `Int` and `Bool`.
-->

这个变体最自然的名字当然应该是「type」而非「typ」，但前者已经是 OCaml 的关键字了。
我们必须在构造子前加上前缀「T」，以将它们与 `expr` 类型中的 `Int` 和 `Bool` 构造子区分开来。

<!--
Let's introduce a small signature for static environments, based on the
abstractions we've introduced so far: the empty static environment, looking up a
variable, and extending a static environment.
-->

基于到目前为止引入的抽象，我们来为静态环境定义一个小签名：空静态环境、查找变量和扩展静态环境。

```ocaml
module type StaticEnvironment = sig
  (** [t] is the type of a static environment. *)
  type t

  (** [empty] is the empty static environment. *)
  val empty : t

  (** [lookup env x] gets the binding of [x] in [env].
      Raises: [Failure] if [x] is not bound in [env]. *)
  val lookup : t -> string -> typ

  (** [extend env x ty] is [env] extended with a binding
      of [x] to [ty]. *)
  val extend : t -> string -> typ -> t
end
```

<!--
It's easy to implement that signature with an association list.
-->

用关联列表来实现这个签名很容易。

```ocaml
module StaticEnvironment : StaticEnvironment = struct
  type t = (string * typ) list

  let empty = []

  let lookup env x =
    try List.assoc x env
    with Not_found -> failwith "Unbound variable"

  let extend env x ty =
    (x, ty) :: env
end
```

<!--
Now we can implement the typing relation `|-`. We'll do that by writing a
function `typeof : StaticEnvironment.t -> expr -> typ`, such that
`typeof env e = t` if and only if `env |- e : t`. Note that the `typeof`
function produces the type as output, so the function is actually inferring the
type! That inference is easy for SimPL; it would be considerably harder for
larger languages.
-->

现在我们可以实现类型关系 `|-` 了。方法是在 `StaticEnvironment.t -> expr -> typ` 上编写一个函数 `typeof`，
使得 `typeof env e = t` 当且仅当 `env |- e : t`。注意，`typeof` 函数直接将类型作为输出，
所以该函数实际上是在推断类型！对于 SimPL 来说，这种推断很容易；而对于更大的语言，这会困难得多。

{{ video_embed | replace("%%VID%%", "m3bt3BYB0vQ")}}

<!--
Let's start with the base cases:
-->

让我们从基本情况开始：

```ocaml
open StaticEnvironment

(** [typeof env e] is the type of [e] in static environment [env].
    Raises: [Failure] if [e] is not well-typed in [env]. *)
let rec typeof env = function
  | Int _ -> TInt
  | Bool _ -> TBool
  | Var x -> lookup env x
  ...
```

<!--
Note how the implementation of `typeof` so far is based on the rules we
previously defined for `|-`. In particular:
-->

注意目前为止 `typeof` 的实现是如何基于我们之前为 `|-` 定义的规则的。具体来说：

<!--
* `typeof` is a recursive function, just as `|-` is an inductive relation.
* The base cases for the recursion of `typeof` are the same as the base cases
  for `|-`.
-->

* `typeof` 是一个递归函数，正如 `|-` 是一个归纳关系。
* `typeof` 递归的基本情况与 `|-` 的基本情况相同。

<!--
Also note how the implementation of `typeof` differs in one major way from the
definition of `|-`: error handling. The type system didn't say what to do about
errors; rather, it just defined what it meant to be well-typed. The type
checker, on the other hand, needs to take action and report ill-typed programs.
Our `typeof` function does that by raising exceptions. The `lookup` function, in
particular, will raise an exception if we attempt to lookup a variable that
hasn't been bound in the static environment.
-->

还需注意 `typeof` 的实现与 `|-` 的定义在一个主要方面有所不同：错误处理。
类型系统并没有说明遇到错误该怎么办，而是只定义了良类型的含义。
另一方面，类型检查器需要采取行动并报告不良类型程序。我们的 `typeof` 函数通过引发异常来做到这一点。
特别是，如果我们尝试查找一个尚未在静态环境中绑定的变量，`lookup` 函数就会引发异常。

{{ video_embed | replace("%%VID%%", "TiKPU5rYeF8")}}

<!--
Let's continue with the recursive cases:
-->

让我们继续看递归情况：

```ocaml
  ...
  | Let (x, e1, e2) -> typeof_let env x e1 e2
  | Binop (bop, e1, e2) -> typeof_bop env bop e1 e2
  | If (e1, e2, e3) -> typeof_if env e1 e2 e3
```

<!--
We're factoring out a helper function for each branch for the sake of keeping
the pattern match readable. Each of the helpers directly encodes the ideas of
the `|-` rules, with error handling added.
-->

为了保持模式匹配的可读性，我们为每个分支都提取了一个辅助函数。
每个辅助函数都直接编码了 `|-` 规则的思想，并加上了错误处理。

```ocaml
and typeof_let env x e1 e2 =
  let t1 = typeof env e1 in
  let env' = extend env x t1 in
  typeof env' e2

and typeof_bop env bop e1 e2 =
  let t1, t2 = typeof env e1, typeof env e2 in
  match bop, t1, t2 with
  | Add, TInt, TInt
  | Mult, TInt, TInt -> TInt
  | Leq, TInt, TInt -> TBool
  | _ -> failwith "Operator and operand type mismatch"

and typeof_if env e1 e2 e3 =
  if typeof env e1 = TBool
  then begin
    let t2 = typeof env e2 in
    if t2 = typeof env e3 then t2
    else failwith "Branches of if must have same type"
  end
  else failwith "Guard of if must have type bool"
```

<!--
Note how the recursive calls in the implementation of `typeof` occur exactly in
the same places where the definition of `|-` is inductive.
-->

注意 `typeof` 实现中的递归调用，正好出现在 `|-` 定义中具有归纳性的相同位置。

<!--
Finally, we can implement a function to check whether an expression is
well-typed:
-->

最后，我们可以实现一个函数来检查表达式是否是良类型的：

```ocaml
(** [typecheck e] checks whether [e] is well-typed in
    the empty static environment. Raises: [Failure] if not. *)
let typecheck e =
  ignore (typeof empty e)
```

<!--
## Type Safety
-->

## 类型安全

{{ video_embed | replace("%%VID%%", "MrmEIbDOfnk")}}

<!--
What is the purpose of a type system? There might be many, but one of the
primary purposes is to ensure that certain run-time errors don't occur. Now that
we know how to formalize type systems with the `|-` relation and evaluation with
the `-->` relation, we can make that idea precise.
-->

类型系统的目的是什么？可能有很多，但最主要的目的之一是确保某些运行时错误不会发生。
既然我们已经知道如何用 `|-` 关系形式化类型系统、用 `-->` 关系形式化求值，我们就可以把这一思想精确化。

<!--
The goals of a language designer usually include ensuring that these two
properties, which establish a relationship between `|-` and `-->`, both hold:
-->

语言设计者的目标通常包括确保以下两条建立 `|-` 与 `-->` 之间关系的性质同时成立：

<!--
* **Progress:** If an expression is well-typed, then either it is already a
  value, or it can take at least one step. We can formalize that as, "for all
  `e`, if there exists a `t` such that `{} |- e : t`, then `e` is a value, or
  there exists an `e'` such that `e --> e'`."
-->

* **进展性（Progress）：** 如果一个表达式是良类型的，那么它要么已经是一个值，要么至少可以向前走一步。
  我们可以将其形式化为：「对于所有 `e`，如果存在 `t` 使得 `{} |- e : t`，那么 `e` 是一个值，
  或者存在 `e'` 使得 `e --> e'`。」

<!--
* **Preservation:** If an expression is well-typed, then if the expression
  steps, the new expression has the same type as the old expression. Formally,
  "for all `e` and `t` such that `{} |- e : t`, if there exists an `e'` such
  that `e --> e'`, then `{} |- e' : t`."
-->

* **保持性（Preservation）：** 如果一个表达式是良类型的，那么如果该表达式向前走了一步，
  新表达式与旧表达式具有相同的类型。形式化地说：「对于所有 `e` 和 `t`，如果 `{} |- e : t` 且存在
  `e'` 使得 `e --> e'`，那么 `{} |- e' : t`。」

<!--
Put together, progress plus preservation imply that evaluation of a
well-typed expression can never *get stuck*, meaning it reaches a non-value that
cannot take a step. This property is known as *type safety*.
-->

合在一起，进展性加上保持性意味着良类型表达式的求值永远不会【卡住|Get Stuck】，
也就是不会到达一个既不是值又无法继续走下一步的状态。这一性质被称为【类型安全|Type Safety】。

<!--
For example, `5 + true` would get stuck using the SimPL evaluation relation,
because the primitive `+` operation cannot accept a Boolean as an operand. But
the SimPL type system won't accept that program, thus saving us from ever
reaching that situation.
-->

例如，在使用 SimPL 求值关系时，`5 + true` 会卡住，因为原语 `+` 运算不能接受布尔值作为操作数。
但 SimPL 类型系统不会接受这个程序，从而使我们免于陷入那种境地。

<!--
Looking back at the SimPL we wrote, everywhere in the implementation of `step`
where we raised an exception was a place where evaluation would get stuck. But
the type system guarantees those exceptions will never occur.
-->

回顾我们编写的 SimPL，在 `step` 的实现中，每一个引发异常的地方都是求值可能卡住的地方。
但类型系统保证了这些异常永远不会发生。
