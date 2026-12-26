<!--
# Substitution Model
-->

# 替换模型

<!--
After lexing and parsing, the next phase is type checking (and other semantic
analysis). We will skip that phase for now and return to it at the end of this
chapter.
-->

词法分析和语法分析之后，下一个阶段是类型检查（以及其他语义分析）。
我们现在先跳过这个阶段，在本章末尾再回到它。

<!--
Instead, let's turn our attention to evaluation. In a compiler, the next phase
after semantic analysis would be rewriting the AST into an intermediate
representation (IR), in preparation for translating the program into machine
code. An interpreter might also rewrite the AST into an IR, or it might directly
begin evaluating the AST. One reason to rewrite the AST would be to simplify it:
sometimes, certain language features can be implemented in terms of others, and
it makes sense to reduce the language to a small core to keep the interpreter
implementation shorter. Syntactic sugar is a great example of that idea.
-->

相反，让我们把注意力转向求值。在编译器中，语义分析之后的下一个阶段是将 AST 重写为中间表示（IR），
为把程序翻译成机器码做准备。解释器也可能将 AST 重写为 IR，或者直接开始求值 AST。
重写 AST 的一个原因是简化它：有时某些语言特性可以用其他特性来实现，
把语言归约到一个小核心是很有意义的，这样能让解释器的实现更简短。语法糖就是这一思想的绝佳例子。

<!--
Eliminating syntactic sugar is called *desugaring.* As an example, we know that
`let x = e1 in e2` and `(fun x -> e2) e1` are equivalent. So, we could regard
let expressions as syntactic sugar.
-->

消除语法糖称为【脱糖|Desugaring】。例如，我们知道 `let x = e1 in e2` 与 `(fun x -> e2) e1` 等价。
因此，我们可以把 let 表达式视为语法糖。

<!--
Suppose we had a language whose AST corresponded to this BNF:
-->

假设我们有一门语言，其 AST 对应于下面的 BNF：

```text
e ::= x | fun x -> e | e1 e2
    | let x = e1 in e2
```

<!--
Then the interpreter could desugar that into a simpler AST&mdash;in
a sense, an IR&mdash;by transforming all occurrences of
`let x = e1 in e2` into `(fun x -> e2) e1`.  Then the interpreter
would need to evaluate only this smaller language:
-->

那么解释器就可以将所有出现的 `let x = e1 in e2` 转换为 `(fun x -> e2) e1`，
从而将其脱糖为更简单的 AST（在某种意义上也就是 IR）。这样，解释器就只需要求值这门更小的语言：

```text
e ::= x | fun x -> e | e1 e2
```

<!--
After having simplified the AST, it's time to evaluate it. *Evaluation* is the
process of continuing to simplify the AST until it's just a value. In other
words, evaluation is the implementation of the language's dynamic semantics.
Recall that a *value* is an expression for which there is no computation
remaining to be done. Typically, we think of values as a strict syntactic subset
of expressions, though we'll see some exceptions to that later.
-->

简化 AST 之后，就该对它求值了。【求值|Evaluation】是继续简化 AST 直到它只剩一个值的过程。
换句话说，求值就是语言动态语义的实现。回想一下，【值|Value】是指不再有计算需要完成的表达式。
通常，我们把值视为表达式的一个真句法子集，不过稍后我们会看到一些例外情况。

<!--
**Big vs. small step evaluation.** We'll define evaluation with a mathematical
relation, just as we did with type checking. Actually, we're going to define
three relations for evaluation:
-->

**大步与小步求值。** 就像对待类型检查一样，我们将用数学关系来定义求值。
实际上，我们将为求值定义三个关系：

<!--
* The first, `-->`, will represent how a program takes one single step of
  execution.
-->

* 第一个 `-->` 表示程序如何执行单步。

<!--
* The second, `-->*`, is the reflexive transitive closure of `-->`, and it
  represents how a program takes multiple steps of execution.
-->

* 第二个 `-->*` 是 `-->` 的自反传递闭包，表示程序如何执行多步。

<!--
* The third, `==>`, abstracts away from all the details of single steps and
  represents how a program reduces directly to a value.
-->

* 第三个 `==>` 抽象掉了所有单步细节，表示程序如何直接归约为一个值。

<!--
The style in which we are defining evaluation with these relations is known as
*operational semantics*, because we're using the relations to specify how the
machine "operates" as it evaluates programs. There are two other major styles,
known as *denotational semantics* and *axiomatic semantics*, but we won't cover
those here.
-->

用这些关系来定义求值的风格被称为【操作语义|Operational Semantics】，因为我们用这些关系来指定机器在求值程序时如何「操作」。
另外还有两种主要风格，分别称为【指称语义|Denotational Semantics】和【公理语义|Axiomatic Semantics】，
但这里我们不作介绍。

<!--
We can further divide operational semantics into two separate sub-styles of
defining evaluation: *small step* vs. *big step* semantics. The first relation,
`-->`, is in the small-step style, because it represents execution in terms of
individual small steps. The third, `==>`, is in the big-step style, because it
represents execution in terms of a big step from an expression directly to a
value. The second relation, `-->*`, blends the two. Indeed, our desire is for it
to bridge the gap in the following sense:
-->

我们可以进一步把操作语义分为两种不同的子风格：【小步语义|Small-Step Semantics】与【大步语义|Big-Step Semantics】。
第一个关系 `-->` 属于小步风格，因为它以单个小步来表示执行。
第三个关系 `==>` 属于大步风格，因为它以从表达式直接到值的一大步来表示执行。
第二个关系 `-->*` 融合了两者。实际上，我们希望它在如下意义上弥合两者之间的差距：

<!--
**Relating big and small steps:** For all expressions `e` and values `v`, it
holds that `e -->* v` if and only if `e ==> v`.
-->

**关联大步与小步：** 对于所有表达式 `e` 和值 `v`，`e -->* v` 当且仅当 `e ==> v`。

<!--
In other words, if an expression takes many small steps and eventually reaches a
value, e.g., `e --> e1 --> .... --> en --> v`, then it ought to be the case that
`e ==> v`. So the big step relation is a faithful abstraction of the small step
relation: it just forgets about all the intermediate steps.
-->

换言之，如果一个表达式经过许多小步最终到达一个值，例如 `e --> e1 --> .... --> en --> v`，
那么应当有 `e ==> v`。因此，大步关系是小步关系的忠实抽象：它只是忽略了所有中间步骤。

<!--
Why have two different styles, big and small? Each is a little easier to use
than the other in certain circumstances, so it helps to have both in our
toolkit. The small-step semantics tends to be easier to work with when it comes
to modeling complicated language features, but the big-step semantics tends to
be more similar to how an interpreter would actually be implemented.
-->

为什么要有大步和小步两种不同的风格？在特定情况下，它们各自都比另一种更好用一些，
所以工具箱里同时备着两者很有帮助。小步语义在为复杂语言特性建模时往往更容易处理，
而大步语义则往往更接近解释器的实际实现方式。

<!--
**Substitution vs. environment models.** There's another choice we have to make,
and it's orthogonal to the choice of small vs. big step. There are two different
ways to think about the implementation of variables:
-->

**替换模型与环境模型。** 我们还有一个必须做出的选择，它与小步还是大步的选择是正交的。
思考变量的实现有两种不同的方式：

<!--
* We could eagerly *substitute* the value of a variable for its name throughout
  the scope of that name, as soon as we find a binding of the variable.
-->

* 一旦发现变量的绑定，我们就可以急切地在该变量名的整个作用域内，用它的值【替换|Substitute】变量名。

<!--
* We could lazily record the substitution in a dictionary, which is usually
  called an *environment* when used for this purpose, and we could look up the
  variable's value in that environment whenever we find its name mentioned in a
  scope.
-->

* 我们可以惰性地把替换记录在一个字典里（用于此目的时通常称为【环境|Environment】），
  每当在作用域中遇到该变量名时，就去环境里查找它的值。

<!--
Those ideas lead to the *substitution model* of evaluation and the *environment
model* of evaluation. As with small step vs. big step, the substitution model
tends to be nicer to work with mathematically, whereas the environment model
tends to be more similar to how an interpreter is implemented.
-->

这些思想分别引出了求值的【替换模型|Substitution Model】和【环境模型|Environment Model】。
就像小步与大步一样，替换模型在数学上往往更好处理，而环境模型往往更接近解释器的实际实现方式。

<!--
Some examples will help to make sense of all this. Let's look, next, at how to
define the relations for SimPL.
-->

一些例子会帮助大家理清这些概念。接下来让我们看看如何为 SimPL 定义这些关系。

<!--
## Evaluating SimPL in the Substitution Model
-->

## 在替换模型中求值 SimPL

{{ video_embed | replace("%%VID%%", "J-DkHQ37kaM")}}

<!--
Let's begin by defining a small-step substitution-model semantics for SimPL.
That is, we're going to define a relation `-->` that represents how an
expression take a single step at a time, and we'll implement variables using
substitution of values for names.
-->

让我们首先为 SimPL 定义小步替换模型语义。也就是说，我们要定义一个关系 `-->`，
表示表达式一次如何走一步，并且通过用值替换变量名来实现变量。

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
We're going to need to know when expressions are done evaluating, that is, when
they are considered to be values. For SimPL, we'll define the values as follows:
-->

我们需要知道表达式何时求值完成，即何时被视为值。对于 SimPL，我们把值定义如下：

```text
v ::= i | b
```

<!--
That is, a value is either an integer constant or a Boolean constant.
-->

也就是说，一个值要么是整数常量，要么是布尔常量。

<!--
For each of the syntactic forms that a SimPL expression could have, we'll now
define some *evaluation rules*, which constitute an inductive definition of the
`-->` relation. Each rule will have the form `e --> e'`, meaning that `e` takes
a single step to `e'`.
-->

对于 SimPL 表达式可能具有的每一种句法形式，我们现在来定义一些【求值规则|Evaluation Rule】，
它们构成了 `-->` 关系的归纳定义。每条规则的形式都是 `e --> e'`，表示 `e` 单步演化为 `e'`。

<!--
Although variables are given first in the BNF, let's pass over them for now, and
come back to them after all the other forms.
-->

虽然变量在 BNF 中排在第一个，但我们暂时先跳过它，等讲完其他所有形式后再回来讨论。

<!--
**Constants.** Integer and Boolean constants are already values, so they cannot
take a step. That might at first seem surprising, but remember that we are
intending to also define a `-->*` relation that will permit zero or more steps;
whereas, the `-->` relation represents *exactly* one step.
-->

**常量。** 整数和布尔常量本身就已经是值了，因此无法再走一步。
起初这可能让人惊讶，但别忘了我们还打算定义一个允许零步或多步的 `-->*` 关系；
而 `-->` 关系表示**恰好**一步。

<!--
Technically, all we have to do to accomplish this is to just not write any rules
of the form `i --> e` or `b --> e` for some `e`. So we're already done,
actually: we haven't defined any rules yet.
-->

从技术上讲，要实现这一点，我们只需不编写任何形如 `i --> e` 或 `b --> e` 的规则。
所以实际上我们已经完成了：我们还没有定义任何规则。

<!--
Let's introduce another notation written `e -/->`, which is meant to look like
an arrow with a slash through it, to mean "there does not exist an `e'` such
that `e --> e'`". Using that we could write:
-->

我们引入另一种记法 `e -/->`，它看起来像一个被斜杠划掉的箭头，意思是「不存在 `e'` 使得 `e --> e'`」。
用这种记法，我们可以写：

* `i -/->`
* `b -/->`

<!--
Though not strictly speaking part of the definition of `-->`, those propositions
help us remember that constants do not step. In fact, we could more generally
write, "for all `v`, it holds that `v -/->`."
-->

虽然严格来说它们不是 `-->` 定义的一部分，但这些命题有助于我们记住常量不会单步演化。
事实上，我们可以更一般地写为：「对于所有 `v`，都有 `v -/->`。」

<!--
**Binary operators.** A binary operator application `e1 bop e2` has two
subexpressions, `e1` and `e2`. That leads to some choices about how to evaluate
the expression:
-->

**二元运算符。** 二元运算符应用 `e1 bop e2` 有两个子表达式 `e1` 和 `e2`。
这带来了关于如何求值该表达式的若干选择：

<!--
* We could first evaluate the left-hand side `e1`, then the right-hand side
  `e2`, then apply the operator.
-->

* 我们可以先求值左侧的 `e1`，再求值右侧的 `e2`，最后应用运算符。

<!--
* Or we could do the right-hand side first, then the left-hand side.
-->

* 或者我们可以先求值右侧，再求值左侧。

<!--
* Or we could interleave the evaluation, first doing a step of `e1`, then of
  `e2`, then `e1`, then `e2`, etc.
-->

* 或者我们可以交替求值：先走一步 `e1`，再走一步 `e2`，再 `e1`，再 `e2`，依此类推。

<!--
* Or maybe the operator is a *short-circuit* operator, in which case one of the
  subexpressions might never be evaluated.
-->

* 或者该运算符是一个【短路|Short-Circuit】运算符，在这种情况下，其中一个子表达式可能永远不会被求值。

<!--
And there are many other strategies you might be able to invent.
-->

你也许还能想出许多其他策略。

<!--
It turns out that the OCaml language definition says that (for non-short-circuit
operators) it is unspecified which side is evaluated first. The current
implementation happens to evaluate the right-hand side first, but that's not
something any programmer should rely upon.
-->

事实证明，OCaml 语言规范规定（对于非短路运算符）先求值哪一侧是未指定的。
当前实现碰巧是先求值右侧，但这不是任何程序员应该依赖的行为。

<!--
Many people would expect left-to-right evaluation, so let's define the `-->`
relation for that. We start by saying that the left-hand side can take a step:
-->

大多数人会预期从左到右求值，所以让我们为这种顺序定义 `-->` 关系。
首先，左侧可以先走一步：

```text
e1 bop e2 --> e1' bop e2
  if e1 --> e1'
```

<!--
Similarly to the type system for SimPL, this rule says that two expressions are
in the `-->` relation if two other (simpler) subexpressions are also in the
`-->` relation. That's what makes it an inductive definition.
-->

与 SimPL 的类型系统类似，这条规则表示：如果另外两个（更简单的）子表达式处于 `-->` 关系中，
那么这两个表达式也处于 `-->` 关系中。正是这一点使它成为归纳定义。

<!--
If the left-hand side is finished evaluating, then the right-hand side may begin
stepping:
-->

如果左侧已经求值完毕，右侧就可以开始单步演化：

```text
v1 bop e2 --> v1 bop e2'
  if e2 --> e2'
```

<!--
Finally, when both sides have reached a value, the binary operator
may be applied:
-->

最后，当两侧都到达值时，就可以应用二元运算符：

```text
v1 bop v2 --> v
  if v is the result of primitive operation v1 bop v2
```

<!--
By *primitive operation*, we mean that there is some underlying notion of what
`bop` actually means. For example, the character `+` is just a piece of syntax,
but we are conditioned to understand its meaning as an arithmetic addition
operation. The primitive operation typically is something implemented by
hardware (e.g., an `ADD` opcode), or by a run-time library (e.g., a `pow`
function).
-->

所谓【原语操作|Primitive Operation】，是指 `bop` 实际含义的某种底层概念。
例如，字符 `+` 只是一段语法，但我们习惯将其理解为算术加法运算。
原语操作通常由硬件（如 `ADD` 操作码）或运行时库（如 `pow` 函数）实现。

<!--
For SimPL, let's delegate all primitive operations to OCaml. That is, the SimPL
`+` operator will be the same as the OCaml `+` operator, as will `*` and `<=`.
-->

对于 SimPL，我们把所有原语操作都委托给 OCaml。也就是说，SimPL 的 `+` 运算符将与 OCaml 的 `+` 运算符相同，
`*` 和 `<=` 也是如此。

<!--
Here's an example of using the binary operator rule:
-->

下面是使用二元运算符规则的一个例子：

```text
    (3*1000) + ((1*100) + ((1*10) + 0))
--> 3000 + ((1*100) + ((1*10) + 0))
--> 3000 + (100 + ((1*10) + 0))
--> 3000 + (100 + (10 + 0))
--> 3000 + (100 + 10)
--> 3000 + 110
--> 3110
```

<!--
**If expressions.** As with binary operators, there are many choices of how to
evaluate the subexpressions of an if expression. Nonetheless, most programmers
would expect the guard to be evaluated first, then only one of the branches to
be evaluated, because that's how most languages work. So let's write evaluation
rules for that semantics.
-->

**If 表达式。** 与二元运算符一样，求值 if 表达式的子表达式也有很多选择。
不过，大多数程序员会预期先求值条件（guard），然后再只求值其中一个分支，因为大多数语言都是这样工作的。
因此我们为这种语义编写求值规则。

<!--
First, the guard is evaluated to a value:
-->

首先，将条件求值为一个值：

```text
if e1 then e2 else e3 --> if e1' then e2 else e3
  if e1 --> e1'
```

<!--
Then, based on the guard, the if expression is simplified
to just one of the branches:
-->

然后，根据条件的值，将 if 表达式简化为其中一个分支：

```text
if true then e2 else e3 --> e2

if false then e2 else e3 --> e3
```

<!--
**Let expressions.** Let's make SimPL let expressions evaluate in the same way
as OCaml let expressions: first the binding expression, then the body.
-->

**Let 表达式。** 我们让 SimPL 的 let 表达式按与 OCaml 相同的方式求值：先求值绑定表达式，再求值主体。

<!--
The rule that steps the binding expression is:
-->

单步演化绑定表达式的规则是：

```text
let x = e1 in e2 --> let x = e1' in e2
  if e1 --> e1'
```

<!--
Next, if the binding expression has reached a value, we want to substitute that
value for the name of the variable in the body expression:
-->

接下来，如果绑定表达式已经到达一个值，我们希望在主体表达式中用该值替换变量名：

```text
let x = v1 in e2 --> e2 with v1 substituted for x
```

<!--
For example, `let x = 42 in x + 1` should step to `42 + 1`, because substituting
`42` for `x` in `x + 1` yields `42 + 1`.
-->

例如，`let x = 42 in x + 1` 应该单步演化为 `42 + 1`，因为在 `x + 1` 中用 `42` 替换 `x` 会得到 `42 + 1`。

<!--
Of course, the right-hand side of that rule isn't really an expression. It's
just giving an intuition for the expression that we really want. We need to
formally define what "substitute" means. It turns out to be rather tricky. So,
rather than getting side-tracked by it right now, let's assume a new notation:
`e'{e/x}`, which means, "the expression `e'` with `e` substituted for `x`."
We'll come back to that notation in the next section and give it a careful
definition.
-->

当然，这条规则的右侧并不是一个真正的表达式，它只是直观说明我们想要的表达式。
我们需要形式化地定义「替换」的含义。事实证明这相当棘手。因此，为了现在不跑偏，我们先引入一个新记法：
`e'{e/x}`，表示「在表达式 `e'` 中用 `e` 替换 `x`」。我们会在下一节回到这个记法并给出仔细的定义。

<!--
For now, we can add this rule:
-->

现在，我们可以添加这条规则：

```text
let x = v1 in e2 --> e2{v1/x}
```

{{ video_embed | replace("%%VID%%", "c_11LeMoPtk")}}

<!--
**Variables.** Note how the let expression rule eliminates a variable from
showing up in the body expression: the variable's name is replaced by the value
that variable should have. So, we should *never* reach the point of attempting
to step a variable name&mdash;assuming that the program was well-typed.
-->

**变量。** 注意 let 表达式规则是如何消除主体表达式中出现的变量的：变量名被替换成了它应有的值。
因此，只要程序是良类型的，我们就**永远不会**到达需要单步演化变量名的地步。

<!--
Consider OCaml: if we try to evaluate an expression with an unbound variable,
what happens? Let's check utop:
-->

考虑 OCaml：如果我们尝试求值包含未绑定变量的表达式，会发生什么？让我们在 utop 中看看：

```text
# x;;
Error: Unbound value x

# let y = x in y;;
Error: Unbound value x
```

<!--
It's an error &mdash;a type-checking error&mdash; for an expression to contain
an unbound variable. Thus, any well-typed expression `e` will never reach the
point of attempting to step a variable name.
-->

表达式包含未绑定变量是一个错误——准确地说是一个类型检查错误。
因此，任何良类型表达式 `e` 都永远不会到达需要单步演化变量名的地步。

<!--
As with constants, we therefore don't need to add any rules for variables. But,
for clarity, we could state that `x -/->`.
-->

因此，与常量一样，我们不需要为变量添加任何规则。不过为了清晰起见，我们可以写明 `x -/->`。

<!--
## Implementing the Single-Step Relation
-->

## 实现单步关系

<!--
It's easy to turn the above definitions of `-->` into an OCaml function that
pattern matches against AST nodes. In the code below, recall that we have not
yet finished defining substitution (i.e., `subst`); we'll return to that in the
next section.
-->

把上面 `-->` 的定义转换为一个对 AST 节点进行模式匹配的 OCaml 函数很容易。
在下面的代码中，别忘了我们还没有完成替换（即 `subst`）的定义；我们会在下一节回到它。

```ocaml
(** [is_value e] is whether [e] is a value. *)
let is_value : expr -> bool = function
  | Int _ | Bool _ -> true
  | Var _ | Let _ | Binop _ | If _ -> false

(** [subst e v x] is [e{v/x}]. *)
let subst _ _ _ =
  failwith "See next section"

(** [step] is the [-->] relation, that is, a single step of
    evaluation. *)
let rec step : expr -> expr = function
  | Int _ | Bool _ -> failwith "Does not step"
  | Var _ -> failwith "Unbound variable"
  | Binop (bop, e1, e2) when is_value e1 && is_value e2 ->
    step_bop bop e1 e2
  | Binop (bop, e1, e2) when is_value e1 ->
    Binop (bop, e1, step e2)
  | Binop (bop, e1, e2) -> Binop (bop, step e1, e2)
  | Let (x, e1, e2) when is_value e1 -> subst e2 e1 x
  | Let (x, e1, e2) -> Let (x, step e1, e2)
  | If (Bool true, e2, _) -> e2
  | If (Bool false, _, e3) -> e3
  | If (Int _, _, _) -> failwith "Guard of if must have type bool"
  | If (e1, e2, e3) -> If (step e1, e2, e3)

(** [step_bop bop v1 v2] implements the primitive operation
    [v1 bop v2].  Requires: [v1] and [v2] are both values. *)
and step_bop bop e1 e2 = match bop, e1, e2 with
  | Add, Int a, Int b -> Int (a + b)
  | Mult, Int a, Int b -> Int (a * b)
  | Leq, Int a, Int b -> Bool (a <= b)
  | _ -> failwith "Operator and operand type mismatch"
```

<!--
The only new thing we had to deal with in that implementation was the two places
where a run-time type error is discovered, namely, in the evaluation of
`If (Int _, _, _)` and in the very last line, in which we discover that a binary
operator is being applied to arguments of the wrong type. Type checking will
guarantee that an exception never gets raised here, but OCaml's exhaustiveness
analysis of pattern matching forces us to write a branch nonetheless. Moreover,
if it ever turned out that we had a bug in our type checker that caused
ill-typed binary operator applications to be evaluated, this exception would
help us discover what was going wrong.
-->

在这个实现中，我们唯一需要新处理的地方是两处发现运行时类型错误的位置：
即求值 `If (Int _, _, _)` 时，以及最后一行发现二元运算符被应用到了错误类型的参数上时。
类型检查会保证这里永远不会引发异常，但 OCaml 对模式匹配的穷尽性分析仍然要求我们写出对应的分支。
此外，如果我们的类型检查器万一存在 bug，导致不良类型的二元运算符应用进入了求值阶段，
这个异常也能帮助我们发现问题所在。

<!--
## The Multistep Relation
-->

## 多步关系

<!--
Now that we've defined `-->`, there's really nothing left to do to define
`-->*`. It's just the reflexive transitive closure of `-->`. In other words, it
can be defined with just these two rules:
-->

既然我们已经定义了 `-->`，定义 `-->*` 就几乎没什么好做的了。它不过是 `-->` 的自反传递闭包。
换言之，只需以下两条规则即可定义它：

```text
e -->* e

e -->* e''
  if e --> e' and e' -->* e''
```

<!--
Of course, in implementing an interpreter, what we really want is to take as
many steps as possible until the expression reaches a value. That is, we're
interested in the sub-relation `e -->* v` in which the right-hand side is a not
just an expression, but a value. That's easy to implement:
-->

当然，在实现解释器时，我们真正想要的是尽可能多地走下去，直到表达式到达一个值。
也就是说，我们关心的是右侧不仅是一个表达式而且是一个值的子关系 `e -->* v`。这很容易实现：

```ocaml
(** [eval_small e] is the [e -->* v] relation.  That is,
    keep applying [step] until a value is produced.  *)
let rec eval_small (e : expr) : expr =
  if is_value e then e
  else e |> step |> eval_small
```

<!--
## Defining the Big-Step Relation
-->

## 定义大步关系

{{ video_embed | replace("%%VID%%", "P456qGgeoYs")}}

<!--
Recall that our goal in defining the big-step relation `==>` is to make sure it
agrees with the multistep relation `-->*`.
-->

回想一下，我们定义大步关系 `==>` 的目标是确保它与多步关系 `-->*` 一致。

<!--
Constants are easy, because they big-step to themselves:
-->

常量很简单，因为它们大步求值为自身：

```text
i ==> i

b ==> b
```

<!--
Binary operators just big-step both of their subexpressions,
then apply whatever the primitive operator is:
-->

二元运算符只需对两个子表达式分别大步求值，然后应用对应的原语运算符：

```text
e1 bop e2 ==> v
  if e1 ==> v1
  and e2 ==> v2
  and v is the result of primitive operation v1 bop v2
```

<!--
If expressions big step the guard, then big step one
of the branches:
-->

If 表达式先大步求值条件，然后大步求值其中一个分支：

```text
if e1 then e2 else e3 ==> v2
  if e1 ==> true
  and e2 ==> v2

if e1 then e2 else e3 ==> v3
  if e1 ==> false
  and e3 ==> v3
```

<!--
Let expressions big step the binding expression, do a substitution, and big step
the result of the substitution:
-->

Let 表达式先大步求值绑定表达式，执行替换，然后再大步求值替换的结果：

```text
let x = e1 in e2 ==> v2
  if e1 ==> v1
  and e2{v1/x} ==> v2
```

<!--
Finally, variables do not big step, for the same reason as with the small step
semantics&mdash;a well-typed program will never reach the point of attempting to
evaluate a variable name:
-->

最后，变量不进行大步求值，原因与小步语义相同——良类型程序永远不会到达尝试求值变量名的地步：

```text
x =/=>
```

<!--
## Implementing the Big-Step Relation
-->

## 实现大步关系

<!--
The big-step evaluation relation is, if anything, even easier to implement than
the small-step relation. It just recurses over the tree, evaluating
subexpressions as required by the definition of `==>`:
-->

如果要说区别的话，大步求值关系比小步关系还要更容易实现。
它只需在树上递归，按照 `==>` 的定义要求求值子表达式：

```ocaml
(** [eval_big e] is the [e ==> v] relation. *)
let rec eval_big (e : expr) : expr = match e with
  | Int _ | Bool _ -> e
  | Var _ -> failwith "Unbound variable"
  | Binop (bop, e1, e2) -> eval_bop bop e1 e2
  | Let (x, e1, e2) -> subst e2 (eval_big e1) x |> eval_big
  | If (e1, e2, e3) -> eval_if e1 e2 e3

(** [eval_bop bop e1 e2] is the [e] such that [e1 bop e2 ==> e]. *)
and eval_bop bop e1 e2 = match bop, eval_big e1, eval_big e2 with
  | Add, Int a, Int b -> Int (a + b)
  | Mult, Int a, Int b -> Int (a * b)
  | Leq, Int a, Int b -> Bool (a <= b)
  | _ -> failwith "Operator and operand type mismatch"

(** [eval_if e1 e2 e3] is the [e] such that [if e1 then e2 else e3 ==> e]. *)
and eval_if e1 e2 e3 = match eval_big e1 with
  | Bool true -> eval_big e2
  | Bool false -> eval_big e3
  | _ -> failwith "Guard of if must have type bool"
```

<!--
It's good engineering practice to factor out functions for each of the pieces of
syntax, as we did above, unless the implementation can fit on just a single line
in the main pattern match inside `eval_big`.
-->

像上面这样为每一种语法片段提取出独立函数是良好的工程实践，除非该实现在 `eval_big` 的主模式匹配中只需要一行就能写完。

<!--
## Substitution in SimPL
-->

## SimPL 中的替换

<!--
In the previous section, we posited a new notation `e'{e/x}`, meaning
"the expression `e'` with `e` substituted for `x`." The intuition is
that anywhere `x` appears in `e'`, we should replace `x` with `e`.
-->

在上一节中，我们假定了一个新记法 `e'{e/x}`，表示「在表达式 `e'` 中用 `e` 替换 `x`」。
直观上，就是把 `e'` 中所有出现 `x` 的地方都替换成 `e`。

<!--
Let's give a careful definition of substitution for SimPL. For the most part,
it's not too hard.
-->

让我们给出 SimPL 中替换的仔细定义。大部分情况下，它并不难。

<!--
**Constants** have no variables appearing in them (e.g., `x` cannot
syntactically occur in `42`), so substitution leaves them unchanged:
-->

**常量** 中不会出现任何变量（例如 `x` 在句法上不可能出现在 `42` 中），因此替换不会改变它们：

```text
i{e/x} = i
b{e/x} = b
```

<!--
For **binary operators and if expressions**, all that substitution needs to do
is to recurse inside the subexpressions:
-->

对于 **二元运算符和 if 表达式**，替换只需递归进入子表达式：

```text
(e1 bop e2){e/x} = e1{e/x} bop e2{e/x}
(if e1 then e2 else e3){e/x} = if e1{e/x} then e2{e/x} else e3{e/x}
```

<!--
**Variables** start to get a little trickier. There are two possibilities:
either we encounter the variable `x`, which means we should do the substitution,
or we encounter some other variable with a different name, say `y`, in which
case we should not do the substitution:
-->

**变量** 开始变得有点棘手。有两种可能：要么遇到变量 `x`，这意味着我们应该执行替换；
要么遇到其他不同名字的变量，比如 `y`，此时我们不应该执行替换：

```text
x{e/x} = e
y{e/x} = y
```

<!--
The first of those cases, `x{e/x} = e`, is important to note: it's where the
substitution operation finally takes place. Suppose, for example, we were trying
to figure out the result of `(x + 42){1/x}`. Using the definitions from above,
-->

这两种情况中的第一种 `x{e/x} = e` 值得注意：它正是替换操作最终实际发生的地方。
例如，假设我们想算出 `(x + 42){1/x}` 的结果。利用上面的定义：

```text
  (x + 42){1/x}
= x{1/x} + 42{1/x}   by the bop case
= 1 + 42{1/x}        by the first variable case
= 1 + 42             by the integer case
```

<!--
Note that we are not defining the `-->` relation right now. That is, none of
these equalities represents a step of evaluation. To make that concrete, suppose
we were evaluating `let x = 1 in x + 42`:
-->

注意我们现在并不是在定义 `-->` 关系。也就是说，这些等式都不代表一步求值。
具体来说，假设我们正在求值 `let x = 1 in x + 42`：

```text
    let x = 1 in x + 42
--> (x + 42){1/x}
  = 1 + 42
--> 43
```

<!--
There are two single steps here, one for the `let` and the other for `+`. But we
consider the substitution to happen all at once, as part of the step that `let`
takes. That's why we write `(x + 42){1/x} = 1 + 42`, not
`(x + 42){1/x} --> 1 + 42`.
-->

这里有两个单步，一个是 `let`，另一个是 `+`。但我们认为替换是一次性完成的，
是 `let` 所走那一步的一部分。这就是为什么我们写 `(x + 42){1/x} = 1 + 42`，
而非 `(x + 42){1/x} --> 1 + 42`。

<!--
Finally, **let expressions** also have two cases, depending on the name of the
bound variable:
-->

最后，**let 表达式** 也有两种情况，取决于所绑定变量的名称：

```text
(let x = e1 in e2){e/x}  =  let x = e1{e/x} in e2
(let y = e1 in e2){e/x}  =  let y = e1{e/x} in e2{e/x}
```

<!--
Both of those cases substitute `e` for `x` inside the binding expression `e1`.
That's to ensure that expressions like `let x = 42 in let y = x in y` would
evaluate correctly: `x` needs to be in scope inside the binding `y = x`, so we
have to do a substitution there regardless of the name being bound.
-->

这两种情况都会在绑定表达式 `e1` 内部用 `e` 替换 `x`。
这是为了确保像 `let x = 42 in let y = x in y` 这样的表达式能够正确求值：
`x` 必须在绑定 `y = x` 内部处于作用域内，因此无论绑定的是什么名字，我们都必须在那里执行替换。

<!--
But the first case does not do a substitution inside `e2`, whereas the second
case does. That's so we *stop* substituting when we reach a shadowed name.
Consider `let x = 5 in let x = 6 in x`. We know it would evaluate to `6` in
OCaml because of shadowing. Here's how it would evaluate with our definitions of
SimPL:
-->

但第一种情况不会在 `e2` 内部执行替换，而第二种情况会。
这是为了让我们在遇到被遮蔽的名字时**停止**替换。考虑 `let x = 5 in let x = 6 in x`。
由于遮蔽，我们知道它在 OCaml 中会求值为 `6`。用我们的 SimPL 定义，它是这样求值的：

```text
    let x = 5 in let x = 6 in x
--> (let x = 6 in x){5/x}
  = let x = 6{5/x} in x      ***
  = let x = 6 in x
--> x{6/x}
  = 6
```

<!--
On the line tagged `***` above, we've stopped substituting inside the body
expression, because we reached a shadowed variable name. If we had instead kept
going inside the body, we'd get a different result:
-->

在上面标有 `***` 的那一行，我们停止了在主体表达式内部的替换，因为遇到了被遮蔽的变量名。
如果我们在主体内部继续替换，就会得到不同的结果：

```text
    let x = 5 in let x = 6 in x
--> (let x = 6 in x){5/x}
  = let x = 6{5/x} in x{5/x}      ***WRONG***
  = let x = 6 in 5
--> 5{6/x}
  = 5
```

{{ video_embed | replace("%%VID%%", "4eywIvwhTfs")}}

<!--
**Example 1:**
-->

**示例 1：**

```text
let x = 2 in x + 1
--> (x + 1){2/x}
  = 2 + 1
--> 3
```

<!--
**Example 2:**
-->

**示例 2：**

```text
    let x = 0 in (let x = 1 in x)
--> (let x = 1 in x){0/x}
  = (let x = 1{0/x} in x)
  = (let x = 1 in x)
--> x{1/x}
  = 1
```

<!--
**Example 3:**
-->

**示例 3：**

```text
    let x = 0 in x + (let x = 1 in x)
--> (x + (let x = 1 in x)){0/x}
  = x{0/x} + (let x = 1 in x){0/x}
  = 0 + (let x = 1{0/x} in x)
  = 0 + (let x = 1 in x)
--> 0 + x{1/x}
  = 0 + 1
--> 1
```

{{ video_embed | replace("%%VID%%", "lBqdzVTSdCc")}}

<!--
## Implementing Substitution
-->

## 实现替换

{{ video_embed | replace("%%VID%%", "gttjeAd5IS0")}}

<!--
The definitions above are easy to turn into OCaml code. Note that, although we
write `v` below, the function is actually able to substitute any expression for
a variable, not just a value. The interpreter will only ever call this function
on a value, though.
-->

上面的定义很容易转化为 OCaml 代码。注意，虽然下面我们写了 `v`，
但该函数实际上能够用任意表达式替换变量，而不仅仅是值。不过，解释器只会用值来调用这个函数。

```ocaml
(** [subst e v x] is [e] with [v] substituted for [x], that
    is, [e{v/x}]. *)
let rec subst e v x = match e with
  | Var y -> if x = y then v else e
  | Bool _ -> e
  | Int _ -> e
  | Binop (bop, e1, e2) -> Binop (bop, subst e1 v x, subst e2 v x)
  | Let (y, e1, e2) ->
    let e1' = subst e1 v x in
    if x = y
    then Let (y, e1', e2)
    else Let (y, e1', subst e2 v x)
  | If (e1, e2, e3) ->
    If (subst e1 v x, subst e2 v x, subst e3 v x)
```

<!--
## The SimPL Interpreter is Done!
-->

## SimPL 解释器完成了！

<!--
We've completed developing our SimPL interpreter. Recall that the finished
interpreter can be downloaded here: {{ code_link | replace("%%NAME%%",
"simpl.zip") }}. It includes some rudimentary test cases, as well as makefile
targets that you will find helpful.
-->

我们已经完成了 SimPL 解释器的开发。回想一下，完成的解释器可以在这里下载：
{{ code_link | replace("%%NAME%%", "simpl.zip") }}。
它包含一些基础测试用例，以及你会觉得很有用的 makefile 目标。

{{ video_embed | replace("%%VID%%", "348PIgywcss")}}

{{ video_embed | replace("%%VID%%", "Y2hiUqlfW8U")}}

<!--
## Capture-Avoiding Substitution
-->

## 避免捕获的替换

{{ video_embed | replace("%%VID%%", "WrHrKnbRc1w")}}

<!--
The definition of substitution for SimPL was a little tricky but not too
complicated. It turns out, though, that in general, the definition gets
more complicated.
-->

SimPL 的替换定义虽然有点棘手，但并不算太复杂。然而事实证明，在一般情况下，这个定义会变得更复杂。

<!--
Let's consider this tiny language:
-->

让我们考虑这门极小的语言：

```text
e ::= x | e1 e2 | fun x -> e
v ::= fun x -> e
x ::= <identifiers>
```

<!--
This syntax is also known as the *lambda calculus*. There are only three kinds
of expressions in it: variables, function application, and anonymous functions.
The only values are anonymous functions. The language isn't even typed. Yet, one
of its most remarkable properties is that it is *computationally universal:* it
can express any computable function. (To learn more about that, read about the
*Church-Turing Hypothesis*.)
-->

这种语法也被称为【Lambda 演算|Lambda Calculus】。其中只有三种表达式：变量、函数应用和匿名函数。
唯一的值是匿名函数。这门语言甚至没有类型。然而，它最非凡的性质之一是它是【计算通用|Computationally Universal】的：
它可以表达任何可计算函数。（想了解更多，可以阅读【邱奇-图灵论题|Church-Turing Hypothesis】。）

<!--
There are several ways to define an evaluation semantics for the lambda
calculus. Perhaps the simplest way---also closest to OCaml---uses the following
rule:
-->

有几种方式可以为 Lambda 演算定义求值语义。也许最简单（也最接近 OCaml）的方式使用以下规则：

```text
e1 e2 ==> v
  if e1 ==> fun x -> e
  and e2 ==> v2
  and e{v2/x} ==> v
```

<!--
This rule is the *only* rule we need: no other rules are required. This rule is
also known as the *call by value* semantics, because it requires arguments to be
reduced to *values* before a function can be applied. If that seems obvious,
it's because you're used to it from OCaml.
-->

这条规则是我们**唯一**需要的规则：不需要其他规则。这条规则也被称为【传值调用|Call By Value】语义，
因为它要求在应用函数之前，必须先把参数归约为**值**。如果这听起来显而易见，那是因为你已经在 OCaml 中习惯了它。

<!--
However, other semantics are certainly possible. For example, Haskell uses a
variant called *call by name*, with the single rule:
-->

不过，其他语义当然也是可能的。例如，Haskell 使用一种称为【传名调用|Call By Name】的变体，其唯一规则为：

```text
e1 e2 ==> v
  if e1 ==> fun x -> e
  and e{e2/x} ==> v
```

<!--
With call by name, `e2` does not have to be reduced to a value; that can lead to
greater efficiency if the value of `e2` is never needed.
-->

在传名调用中，`e2` 不必先归约为值；如果永远用不到 `e2` 的值，这能带来更高的效率。

<!--
Now we need to define the substitution operation for the lambda calculus. We'd
like a definition that works for either call by name or call by value. Inspired
by our definition for SimPL, here's the beginning of a definition:
-->

现在我们需要为 Lambda 演算定义替换操作。我们希望这个定义同时适用于传名调用和传值调用。
受 SimPL 定义的启发，我们先写下定义的开头：

```text
x{e/x} = e
y{e/x} = y
(e1 e2){e/x} = e1{e/x} e2{e/x}
```

<!--
The first two lines are exactly how we defined variable substitution in SimPL.
The next line resembles how we defined binary operator substitution; we just
recurse into the subexpressions.
-->

前两行与我们在 SimPL 中定义变量替换的方式完全相同。下一行类似于我们定义二元运算符替换的方式：
只需递归进入子表达式。

<!--
What about substitution in a function? In SimPL, we stopped substituting when we
reached a bound variable of the same name; otherwise, we proceeded. In the
lambda calculus, that idea would be stated as follows:
-->

函数中的替换怎么办？在 SimPL 中，遇到同名的绑定变量时我们停止替换，否则继续。
在 Lambda 演算中，这一思想可以表述为：

```text
(fun x -> e'){e/x} = fun x -> e'
(fun y -> e'){e/x} = fun y -> e'{e/x}
```

<!--
Perhaps surprisingly, that definition turns out to be incorrect. Here's why: it
violates the Principle of Name Irrelevance. Suppose we were attempting this
substitution:
-->

也许令人惊讶的是，这个定义其实是错误的。原因在于它违反了名称无关原则。
假设我们尝试执行以下替换：

```text
(fun z -> x){z/x}
```

<!--
The result would be:
-->

结果会是：

```text
  fun z -> x{z/x}
= fun z -> z
```

<!--
And, suddenly, a function that was *not* the identity function becomes the
identity function. Whereas, if we had attempted this substitution:
-->

突然之间，一个原本**不是**恒等函数的函数变成了恒等函数。然而，如果我们尝试执行这个替换：

```text
(fun y -> x){z/x}
```

<!--
The result would be:
-->

结果会是：

```text
  fun y -> x{z/x}
= fun y -> z
```

<!--
Which is not the identity function. So our definition of substitution inside
anonymous functions is incorrect, because it *captures* variables. A variable
name being substituted inside an anonymous function can accidentally be
"captured" by the function's argument name.
-->

这不是恒等函数。因此我们刚才对匿名函数内部替换的定义是错误的，因为它【捕获|Capture】了变量。
被替换进匿名函数内部的变量名，可能会意外地被该函数的参数名「捕获」。

<!--
Note that we never had this problem in SimPL, in part because SimPL was typed.
The function `fun y -> z` if applied to any argument would just return `z`,
which is an unbound variable. But the lambda calculus is untyped, so we can't
rely on typing to rule out this possibility here.
-->

注意我们在 SimPL 中从未遇到过这个问题，部分原因在于 SimPL 是有类型的。
函数 `fun y -> z` 如果应用到任何参数，都只会返回未绑定的变量 `z`。
但 Lambda 演算是无类型的，因此在这里我们不能依赖类型检查来排除这种可能性。

<!--
So the question becomes, how do we define substitution so that it gets the right
answer, without capturing variables? The answer is called *capture-avoiding
substitution*, and a correct definition of it eluded mathematicians for
centuries.
-->

于是问题就变成了：如何定义替换，使其在不捕获变量的前提下得到正确答案？
答案叫做【避免捕获的替换|Capture-Avoiding Substitution】，它的正确定义曾困扰了数学家数个世纪。

<!--
A correct definition is as follows:
-->

一个正确的定义如下：

```text
(fun x -> e'){e/x} = fun x -> e'
(fun y -> e'){e/x} = fun y -> e'{e/x}  if y is not in FV(e)
```

<!--
where `FV(e)` means the "free variables" of `e`, i.e., the variables
that are not bound in it, and is defined as follows:
-->

其中 `FV(e)` 表示 `e` 的「自由变量」（即其中未被绑定的变量），定义如下：

```text
FV(x) = {x}
FV(e1 e2) = FV(e1) + FV(e2)
FV(fun x -> e) = FV(e) - {x}
```

<!--
and `+` means set union, and `-` means set difference.
-->

其中 `+` 表示集合并集，`-` 表示集合差集。

<!--
That definition prevents the substitution `(fun z -> x){z/x}` from occurring,
because `z` is in `FV(z)`.
-->

这个定义阻止了 `(fun z -> x){z/x}` 这样的替换发生，因为 `z` 在 `FV(z)` 中。

<!--
Unfortunately, because of the side-condition `y is not in FV(e)`, the
substitution operation is now *partial*: there are times, like the example we
just gave, where it cannot be applied.
-->

不幸的是，由于附带条件 `y is not in FV(e)`，替换操作现在变成了【偏函数|Partial】：
有些时候（就像我们刚才举的例子），它无法应用。

<!--
That problem can be solved by changing the names of variables: if we detect that
a partiality has been encountered, we can change the name of the function's
argument. For example, when `(fun z -> x){z/x}` is encountered, the function's
argument could be replaced with a new name `w` that doesn't occur anywhere else,
yielding `(fun w -> x){z/x}`. (And if `z` occurred anywhere in the body, it
would be replaced by `w`, too.) This is *replacement*, not substitution:
absolutely anywhere we see `z`, we replace it with `w`. Then the substitution
may proceed and correctly produce `fun w -> z`.
-->

这个问题可以通过修改变量名来解决：如果检测到遇到了偏函数未定义的情况，我们可以修改函数的参数名。
例如，遇到 `(fun z -> x){z/x}` 时，可以把函数参数替换为任何其他地方都没有出现过的新名字 `w`，
得到 `(fun w -> x){z/x}`。（而且如果 `z` 在函数体中出现，也会被替换为 `w`。）
这是【置换|Replacement】，而非替换：在所有看到 `z` 的地方，都无条件地将其置换为 `w`。
然后替换就可以继续进行，并正确地产生 `fun w -> z`。

<!--
The tricky part of that is how to pick a new name that doesn't occur anywhere
else, that is, how to pick a *fresh* name. Here are three strategies:
-->

棘手之处在于如何挑选一个在别处从未出现过的新名字，即如何挑选一个【新鲜|Fresh】的名字。
这里有三种策略：

<!--
1. Pick a new variable name, check whether is fresh or not, and if not, try
   again, until that succeeds. For example, if trying to replace `z`, you might
   first try `z'`, then `z''`, etc.
-->

1. 挑选一个新变量名，检查它是否新鲜，如果不是就再试一次，直到成功为止。
   例如，如果要替换 `z`，可以先试 `z'`，再试 `z''`，依此类推。

<!--
1. Augment the evaluation relation to maintain a stream (i.e., infinite list) of
   unused variable names. Each time you need a new one, take the head of the
   stream. But you have to be careful to use the tail of the stream anytime
   after that. To guarantee that they are unused, reserve some variable names
   for use by the interpreter alone, and make them illegal as variable names
   chosen by the programmer. For example, you might decide that programmer
   variable names may never start with the character `$`, then have a stream
   `<$x1, $x2, $x3, ...>` of fresh names.
-->

1. 扩展求值关系以维护一个未使用变量名的流（即无限列表）。每次需要新名字时，就取流头；
   但必须小心在之后的任何时候都使用流尾。为了保证它们确实未被使用，
   可以将某些变量名保留给解释器专用，并规定程序员不得使用这些名字。
   例如，你可以规定程序员的变量名绝不能以字符 `$` 开头，然后维护一个新鲜名字流 `<$x1, $x2, $x3, ...>`。

<!--
1. Use an imperative counter to simulate the stream from the previous strategy.
   For example, the following function is guaranteed to return a fresh variable
   name each time it is called:
   ```ocaml
   let gensym =
     let counter = ref 0 in
     fun () -> incr counter; "$x" ^ string_of_int !counter
   ```
   The name `gensym` is traditional for this kind of function. It comes from
   LISP, and shows up throughout compiler implementations. It means
   <u>gen</u>erate a fresh <u>sym</u>bol.
-->

1. 使用命令式计数器来模拟上一策略中的流。例如，下面的函数保证每次调用都会返回一个新鲜的变量名：
   ```ocaml
   let gensym =
     let counter = ref 0 in
     fun () -> incr counter; "$x" ^ string_of_int !counter
   ```
   `gensym` 是这类函数的传统名称。它源自 LISP，并贯穿于各种编译器实现之中，
   意思是「生成新鲜符号」（<u>gen</u>erate a fresh <u>sym</u>bol）。

<!--
There is a complete implementation of an interpreter for the lambda calculus,
including capture-avoiding substitution, that you can download: {{ code_link |
replace("%%NAME%%", "lambda-subst.zip") }}. It uses the `gensym` strategy from
above to generate fresh names. There is a definition named `strategy` in
`main.ml` that you can use to switch between call-by-value and call-by-name.
-->

这里有一个包含避免捕获替换的 Lambda 演算解释器完整实现可供下载：
{{ code_link | replace("%%NAME%%", "lambda-subst.zip") }}。
它使用上述 `gensym` 策略来生成新鲜名字。`main.ml` 中有一个名为 `strategy` 的定义，
你可以用它在传值调用和传名调用之间切换。

<!--
## Core OCaml
-->

## 核心 OCaml

<!--
Let's now upgrade from SimPL and the lambda calculus to a larger language that
we call *Core OCaml*. Here is its syntax in BNF:
-->

现在让我们从 SimPL 和 Lambda 演算升级到一门更大的语言，称之为【核心 OCaml|Core OCaml】。
以下是它的 BNF 语法：

```text
e ::= x | e1 e2 | fun x -> e
    | i | b | e1 bop e2
    | (e1, e2) | fst e | snd e
    | Left e | Right e
    | match e with Left x1 -> e1 | Right x2 -> e2
    | if e1 then e2 else e3
    | let x = e1 in e2

bop ::= + | - | * | <=

x ::= <identifiers>

i ::= <integers>

b ::= true | false

v ::= fun x -> e | i | b | (v1, v2) | Left v | Right v
```

<!--
The binary operators we have specified in `bop` are meant to be representative,
not exhaustive. We could add `<`, `=`, and others.
-->

我们在 `bop` 中指定的二元运算符旨在作为代表，而非穷尽列表。我们还可以添加 `<`、`=` 等运算符。

<!--
To keep tuples simple in this core model, we represent them with only two
components (i.e., they are pairs). A longer tuple could be coded up with nested
pairs. For example, `(1, 2, 3)` in OCaml could be `(1, (2, 3))` in this core
language.
-->

为了在这个核心模型中保持元组简单，我们只用两个分量来表示它们（即偶对）。
更长的元组可以用嵌套偶对来编码。例如，OCaml 中的 `(1, 2, 3)` 在这门核心语言中可以表示为 `(1, (2, 3))`。

<!--
Also, to keep variant types simple in this core model, we represent them with
only two constructors, which we name `Left` and `Right`. A variant with more
constructors could be coded up with nested applications of those two
constructors. Since we have only two constructors, match expressions need only
two branches. One caution in reading the BNF above: the occurrence of `|` in the
match expression just before the `Right` constructor denotes syntax, not
metasyntax.
-->

同样，为了在这个核心模型中保持变体类型简单，我们只用两个构造子来表示它们，命名为 `Left` 和 `Right`。
构造子更多的变体可以通过嵌套应用这两个构造子来编码。由于只有两个构造子，match 表达式也只需要两个分支。
阅读上述 BNF 时要注意一点：match 表达式中紧靠在 `Right` 构造子之前的 `|` 表示语法本身，而非元语法。

<!--
There are a few important OCaml constructs omitted from this core language,
including recursive functions, exceptions, mutability, and modules. Types are
also missing; Core OCaml does not have any type checking. Nonetheless, there is
enough in this core language to keep us entertained.
-->

这门核心语言省略了几个重要的 OCaml 结构，包括递归函数、异常、可变性和模块。
类型也被省略了；核心 OCaml 没有任何类型检查。不过，这门核心语言的内容已经足够让我们玩味一番了。

<!--
## Evaluating Core OCaml in the Substitution Model
-->

## 在替换模型中求值核心 OCaml

{{ video_embed | replace("%%VID%%", "ozocssmPMFY")}}

<!--
Let's define the small and big step relations for Core OCaml. To be honest,
there won't be much that's surprising at this point; we've seen just about
everything already in SimPL and in the lambda calculus.
-->

让我们为核心 OCaml 定义小步和大步关系。说实话，到目前为止已经没有什么令人意外的内容了；
几乎所有东西我们都已经在 SimPL 和 Lambda 演算中见过了。

<!--
**Small-Step Relation.** Here is the fragment of Core OCaml we already know from
SimPL:
-->

**小步关系。** 以下是核心 OCaml 中我们从 SimPL 已经熟悉的片段：

```text
e1 bop e2 --> e1' bop e2
	if e1 --> e1'

v1 bop e2 --> v1 bop e2'
	if e2 --> e2'

v1 bop v2 --> v3
	where v3 is the result of applying primitive operation bop
	to v1 and v2

if e1 then e2 else e3 --> if e1' then e2 else e3
	if e1 --> e1'

if true then e2 else e3 --> e2

if false then e2 else e3 --> e3

let x = e1 in e2 --> let x = e1' in e2
	if e1 --> e1'

let x = v in e2 --> e2{v/x}
```

<!--
Here's the fragment of Core OCaml that corresponds to the lambda calculus:
-->

以下是核心 OCaml 中对应 Lambda 演算的片段：

```text
e1 e2 --> e1' e2
	if e1 --> e1'

v1 e2 --> v1 e2'
	if e2 --> e2'

(fun x -> e) v2 --> e{v2/x}
```

<!--
And here are the new parts of Core OCaml. First, **pairs** evaluate their first
component, then their second component:
-->

以下是核心 OCaml 中新增的部分。首先，**偶对** 先求值第一个分量，再求值第二个分量：

```text
(e1, e2) --> (e1', e2)
	if e1 --> e1'

(v1, e2) --> (v1, e2')
	if e2 --> e2'

fst e --> fst e'
  if e --> e'

snd e --> snd e'
  if e --> e'

fst (v1, v2) --> v1

snd (v1, v2) --> v2
```

<!--
**Constructors** evaluate the expression they carry:
-->

**构造子** 求值它们所携带的表达式：

```text
Left e --> Left e'
	if e --> e'

Right e --> Right e'
	if e --> e'
```

<!--
**Pattern matching** evaluates the expression being matched, then reduces to one
of the branches:
-->

**模式匹配** 先求值待匹配的表达式，然后归约为其中一个分支：

```text
match e with Left x1 -> e1 | Right x2 -> e2
--> match e' with Left x1 -> e1 | Right x2 -> e2
	if e --> e'

match Left v with Left x1 -> e1 | Right x2 -> e2
--> e1{v/x1}

match Right v with Left x1 -> e1 | Right x2 -> e2
--> e2{v/x2}
```

<!--
**Substitution.** We also need to define the substitution operation for Core
OCaml. Here is what we already know from SimPL and the lambda calculus:
-->

**替换。** 我们还需要为核心 OCaml 定义替换操作。以下是我们从 SimPL 和 Lambda 演算已经知道的部分：

```text
i{v/x} = i

b{v/x} = b

(e1 bop e2) {v/x} = e1{v/x} bop e2{v/x}

(if e1 then e2 else e3){v/x}
 = if e1{v/x} then e2{v/x} else e3{v/x}

(let x = e1 in e2){v/x} = let x = e1{v/x} in e2

(let y = e1 in e2){v/x} = let y = e1{v/x} in e2{v/x}
  if y not in FV(v)

x{v/x} = v

y{v/x} = y

(e1 e2){v/x} = e1{v/x} e2{v/x}

(fun x -> e'){v/x} = (fun x -> e')

(fun y -> e'){v/x} = (fun y -> e'{v/x})
  if y not in FV(v)
```

<!--
Note that we've now added the requirement of capture-avoiding substitution to
the definitions for `let` and `fun`: they both require `y` not to be in the free
variables of `v`. We therefore need to define the free variables of an
expression:
-->

注意，我们现在把避免捕获替换的要求加到了 `let` 和 `fun` 的定义中：它们都要求 `y` 不在 `v` 的自由变量中。
因此我们需要定义表达式的自由变量：

```text
FV(x) = {x}
FV(e1 e2) = FV(e1) + FV(e2)
FV(fun x -> e) = FV(e) - {x}
FV(i) = {}
FV(b) = {}
FV(e1 bop e2) = FV(e1) + FV(e2)
FV((e1,e2)) = FV(e1) + FV(e2)
FV(fst e1) = FV(e1)
FV(snd e2) = FV(e2)
FV(Left e) = FV(e)
FV(Right e) = FV(e)
FV(match e with Left x1 -> e1 | Right x2 -> e2)
 = FV(e) + (FV(e1) - {x1}) + (FV(e2) - {x2})
FV(if e1 then e2 else e3) = FV(e1) + FV(e2) + FV(e3)
FV(let x = e1 in e2) = FV(e1) + (FV(e2) - {x})
```

<!--
Finally, we define substitution for the new syntactic forms in Core OCaml.
Expressions that do not bind variables are easy to handle:
-->

最后，我们为核心 OCaml 中新增的句法形式定义替换。不绑定变量的表达式很容易处理：

```text
(e1,e2){v/x} = (e1{v/x}, e2{v/x})

(fst e){v/x} = fst (e{v/x})

(snd e){v/x} = snd (e{v/x})

(Left e){v/x} = Left (e{v/x})

(Right e){v/x} = Right (e{v/x})
```

<!--
Match expressions take a little more work, just like let expressions and
anonymous functions, to make sure we get capture-avoidance correct:
-->

匹配表达式需要多花点功夫，就像 let 表达式和匿名函数一样，要确保避免捕获处理正确：

```text
(match e with Left x1 -> e1 | Right x2 -> e2){v/x}
 = match e{v/x} with Left x1 -> e1{v/x} | Right x2 -> e2{v/x}
     if ({x1,x2} intersect FV(v)) = {}

(match e with Left x -> e1 | Right x2 -> e2){v/x}
 = match e{v/x} with Left x -> e1 | Right x2 -> e2{v/x}
     if ({x2} intersect FV(v)) = {}

(match e with Left x1 -> e1 | Right x -> e2){v/x}
 = match e{v/x} with Left x1 -> e1{v/x} | Right x -> e2
      if ({x1} intersect FV(v)) = {}

(match e with Left x -> e1 | Right x -> e2){v/x}
 = match e{v/x} with Left x -> e1 | Right x -> e2
```

<!--
For typical implementations of programming languages, we don't have to worry
about capture-avoiding substitution because we only evaluate well-typed
expressions, which don't have free variables. But for more exotic programming
languages, it can be necessary to evaluate open expressions. In these cases,
we'd need all the extra conditions about free variables that we gave above.
-->

对于典型的编程语言实现，我们不必担心避免捕获的替换，因为我们只求值没有自由变量的良类型表达式。
但对于更特殊的编程语言，有时可能需要求值开放表达式。在这些情况下，我们就需要上面给出的关于自由变量的所有额外条件。

<!--
## Big-Step Relation
-->

## 大步关系

<!--
At this point there aren't any new concepts remaining to introduce.
We can just give the rules:
-->

到目前为止已经没有新概念需要介绍了，我们可以直接给出规则：

```
e1 e2 ==> v
  if e1 ==> fun x -> e
  and e2 ==> v2
  and e{v2/x} ==> v

fun x -> e ==> fun x -> e

i ==> i

b ==> b

e1 bop e2 ==> v
  if e1 ==> v1
  and e2 ==> v2
  and v is the result of primitive operation v1 bop v2

(e1, e2) ==> (v1, v2)
  if e1 ==> v1
  and e2 ==> v2

fst e ==> v1
  if e ==> (v1, v2)

snd e ==> v2
  if e ==> (v1, v2)

Left e ==> Left v
  if e ==> v

Right e ==> Right v
  if e ==> v

match e with Left x1 -> e1 | Right x2 -> e2 ==> v
  if e ==> Left v1
  and e1{v1/x1} ==> v

match e with Left x1 -> e1 | Right x2 -> e2 ==> v
  if e ==> Right v2
  and e2{v2/x2} ==> v

if e1 then e2 else e3 ==> v
  if e1 ==> true
  and e2 ==> v

if e1 then e2 else e3 ==> v
  if e1 ==> false
  and e3 ==> v

let x = e1 in e2 ==> v
  if e1 ==> v1
  and e2{v1/x} ==> v
```
