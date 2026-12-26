<!--
# Exercises
-->

# 练习

{{ solutions }}

<!--
Many of these exercises rely on the SimPL interpreter as starter code. You can
download it here: {{ code_link | replace("%%NAME%%", "simpl.zip") }}.
-->

这些练习中有许多依赖 SimPL 解释器作为起始代码。你可以在这里下载：
{{ code_link | replace("%%NAME%%", "simpl.zip") }}。

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "parse")}}

<!--
Run `make utop` in the SimPL interpreter implementation. It will
compile the interpreter and launch utop. Then type `open Interp.Main`
and evaluate the following expressions. Note what each returns.
-->

在 SimPL 解释器实现中运行 `make utop`。它会编译解释器并启动 utop。
然后输入 `open Interp.Main` 并求值以下表达式。记下每个表达式的返回值。

* `parse "22"`
* `parse "1 + 2 + 3"`
* `parse "let x = 2 in 20 + x"`

<!--
Also evaluate these expressions, which will raise exceptions.  Explain why
each one is an error, and whether the error occurs during parsing or lexing.
-->

同时求值以下表达式，它们会引发异常。解释每个表达式为何出错，以及错误发生在语法分析阶段还是词法分析阶段。

* `parse "3.14"`
* `parse "3+"`

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "simpl ids")}}

<!--
Examine the definition of the `id` regular expression in the SimPL lexer.
Identify at least one way in which it differs from the definition of OCaml
identifiers.
-->

检查 SimPL 词法分析器中 `id` 正则表达式的定义。至少指出它与 OCaml 标识符定义之间的一处不同。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "times parsing")}}

<!--
In the SimPL parser, the `TIMES` token is declared as having higher precedence
than `PLUS`, and as being left associative. Let's experiment with other choices.
-->

在 SimPL 语法分析器中，`TIMES` 记号被声明为优先级高于 `PLUS`，并且是左结合的。
让我们尝试其他选择。

<!--
* Evaluate `parse "1*2*3"`. Note the AST. Now change the declaration of the
  associativity of `TIMES` in `parser.mly` to be `%right` instead of `%left`.
  Recompile and reevaluate `parse "1*2*3"`. How did the AST change? Before
  moving on, restore the declaration to be `%left`.
-->

* 求值 `parse "1*2*3"`。记下 AST。现在将 `parser.mly` 中 `TIMES` 的结合性声明从 `%left` 改为 `%right`。
  重新编译并重新求值 `parse "1*2*3"`。AST 发生了什么变化？继续之前，将声明恢复为 `%left`。

<!--
* Evaluate `parse "1+2*3"`. Note the AST. Now swap the declaration `%left TIMES`
  in `parser.mly` with the declaration `%left PLUS`. Recompile and reevaluate
  `parse "1+2*3"`. How did the AST change? Before moving on, restore the
  original declaration order.
-->

* 求值 `parse "1+2*3"`。记下 AST。现在将 `parser.mly` 中的 `%left TIMES` 声明与 `%left PLUS` 声明交换位置。
  重新编译并重新求值 `parse "1+2*3"`。AST 发生了什么变化？继续之前，恢复原始的声明顺序。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "infer")}}

<!--
Type inference for SimPL can be done in a much simpler way than for the larger
language (with anonymous functions and let expression) that we considered in the
section on type inference.
-->

SimPL 的类型推断可以采用比我们在类型推断一节中考虑的更大语言（包含匿名函数和 let 表达式）简单得多的方式完成。

<!--
Run `make utop` in the SimPL interpreter implementation. It will compile the
interpreter and launch utop. Now, define a function `infer : string -> typ` such
that `infer s` parses `s` into an expression and infers the type of `s` in the
empty context. Your solution will make use of the `typeof` function. You don't
need constraint collection or unification.
-->

在 SimPL 解释器实现中运行 `make utop`。它会编译解释器并启动 utop。
现在定义一个函数 `infer : string -> typ`，使得 `infer s` 将 `s` 解析为表达式并在空上下文中推断 `s` 的类型。
你的解答将使用 `typeof` 函数，无需约束收集或合一。

<!--
Try out your `infer` function on these test cases:
-->

在以下测试用例上尝试你的 `infer` 函数：

* `"3110"`
* `"1 <= 2"`
* `"let x = 2 in 20 + x"`

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "subexpression types")}}

<!--
Suppose that a SimPL expression is well-typed in a context `ctx`. Are all of its
subexpressions also well-typed in `ctx`? For every subexpression, does there
exist some context in which the subexpression is well-typed? Why or why not?
-->

假设一个 SimPL 表达式在上下文 `ctx` 中是良类型的。它的所有子表达式在 `ctx` 中也都是良类型的吗？
对于每个子表达式，是否存在某个上下文使得该子表达式是良类型的？为什么？

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "typing")}}

<!--
Use the SimPL type system to show that
`{} |- let x = 0 in if x <= 1 then 22 else 42 : int`.
-->

使用 SimPL 类型系统证明 `{} |- let x = 0 in if x <= 1 then 22 else 42 : int`。

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "substitution")}}

<!--
What is the result of the following substitutions?
-->

以下替换的结果是什么？

  - `(x + 1){2/x}`
  - `(x + y){2/x}{3/y}`
  - `(x + y){1/z}`
  - `(let x = 1 in x + 1){2/x}`
  - `(x + (let x=1 in x+1)){2/x}`
  - `((let x=1 in x+1) + x){2/x}`
  - `(let x=y in x+1){2/y}`
  - `(let x=x in x+1){2/x}`

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "step expressions")}}

<!--
Here is an example of evaluating an expression:
-->

下面是一个求值表达式的例子：

```text
  7+5*2
-->  (step * operation)
  7+10
-->  (step + operation)
  17
```

<!--
There are two steps in that example, and we've annotated each step with a
parenthetical comment to hint at which evaluation rule we've used. We stopped
evaluating when we reached a value.
-->

这个例子有两步，我们在每一步后面都加上了括号注释，提示使用了哪条求值规则。
到达一个值时我们停止求值。

<!--
Evaluate the following expressions using the small-step substitution model. Use
the "long form" of evaluation that we demonstrated above, in which you provide a
hint as to which rule is applied at each step.
-->

使用小步替换模型求值以下表达式。采用上面演示的「展开形式」求值，在每一步提示所应用的规则。

<!--
 - `(3 + 5) * 2` (2 steps)
 - `if 2 + 3 <= 4 then 1 + 1 else 2 + 2` (4 steps)
-->

 - `(3 + 5) * 2`（2 步）
 - `if 2 + 3 <= 4 then 1 + 1 else 2 + 2`（4 步）

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "step let expressions")}}

<!--
Evaluate these expressions, again using the "long form" from the previous
exercise.
-->

再次使用上一练习中的「展开形式」求值这些表达式。

<!--
 - `let x = 2 + 2 in x + x` (3 steps)
 - `let x = 5 in ((let x = 6 in x) + x)` (3 steps)
 - `let x = 1 in (let x = x + x in x + x)` (4 steps)
-->

 - `let x = 2 + 2 in x + x`（3 步）
 - `let x = 5 in ((let x = 6 in x) + x)`（3 步）
 - `let x = 1 in (let x = x + x in x + x)`（4 步）

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "variants")}}

<!--
Evaluate these Core OCaml expressions using the small-step substitution model:
-->

使用小步替换模型求值这些核心 OCaml 表达式：

<!--
 - `Left (1+2)` (1 step)
 - `match Left 42 with Left x -> x+1 | Right y -> y-1` (2 steps)
-->

 - `Left (1+2)`（1 步）
 - `match Left 42 with Left x -> x+1 | Right y -> y-1`（2 步）

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "application")}}

<!--
Evaluate these Core OCaml expressions using the small-step substitution model:
-->

使用小步替换模型求值这些核心 OCaml 表达式：

<!--
 - `(fun x -> 3 + x) 2` (2 steps)
 - `let f = (fun x -> x + x) in (f 3) + (f 3)` (6 steps)
 - `let f = fun x -> x + x in let x = 1 in let g = fun y -> x + f y in g 3` (7 steps)
 - `let f = (fun x -> fun y -> x + y) in let g = f 3 in (g 1) + (f 2 3)` (9 steps)
-->

 - `(fun x -> 3 + x) 2`（2 步）
 - `let f = (fun x -> x + x) in (f 3) + (f 3)`（6 步）
 - `let f = fun x -> x + x in let x = 1 in let g = fun y -> x + f y in g 3`（7 步）
 - `let f = (fun x -> fun y -> x + y) in let g = f 3 in (g 1) + (f 2 3)`（9 步）

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "omega")}}

<!--
Try evaluating `(fun x -> x x) (fun x -> x x)`. This expression, which is
usually called $\Omega$, doesn't type check in real OCaml, but we can still use
the Core OCaml small-step semantics on it.
-->

尝试求值 `(fun x -> x x) (fun x -> x x)`。这个通常被称为 $\Omega$ 的表达式在真正的 OCaml 中无法通过类型检查，
但我们仍然可以对它应用核心 OCaml 的小步语义。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "pair parsing")}}

<!--
Add pairs (i.e., tuples with exactly two components) to SimPL. Implement lexing
and parsing of pairs. Assume that the parentheses around the pair are required
(not optional, as they sometimes are in OCaml). Follow this strategy:
-->

向 SimPL 中添加偶对（即恰好包含两个分量的元组）。实现偶对的词法分析和语法分析。
假设偶对周围的括号是必需的（不像 OCaml 中有时可以省略）。遵循以下策略：

<!--
* Add a constructor for pairs to the `expr` type.
* Add a comma token to the parser.
* Implement lexing the comma token.
* Implement parsing of pairs.
-->

* 向 `expr` 类型添加一个表示偶对的构造子。
* 向语法分析器添加一个逗号记号。
* 实现逗号记号的词法分析。
* 实现偶对的语法分析。

<!--
When you compile, you will get some inexhaustive pattern match warnings, because
you have not yet implemented type checking nor interpretation of pairs. But you
can still try parsing them in utop with the `parse` function.
-->

编译时会出现一些模式匹配不穷尽的警告，因为你还没有实现偶对的类型检查和解释。
但你仍然可以在 utop 中用 `parse` 函数尝试解析它们。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "pair type checking")}}

<!--
Implement type checking of pairs.  Follow this strategy:
-->

实现偶对的类型检查。遵循以下策略：

<!--
* Write down a new typing rule before implementing any code.
* Add a new constructor for pairs to the `typ` type.
* Add a new branch to `typeof`.
-->

* 在实现任何代码之前，先写下一条新的类型规则。
* 向 `typ` 类型添加一个表示偶对的新构造子。
* 向 `typeof` 添加一个新分支。

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "pair evaluation")}}

<!--
Implement evaluation of pairs.  Follow this strategy:
-->

实现偶对的求值。遵循以下策略：

<!--
* Implement `is_value` for pairs. A pair of values (e.g., `(0,1)`) is itself a
  value, so the function will need to become recursive.
* Implement `subst` for pairs: `(e1, e2){v/x} = (e1{v/x}, e2{v/x})`.
* Implement small-step and big-step evaluation of pairs, using these rules:
  ```text
  (e1, e2) --> (e1', e2)
    if e1 --> e1'

  (v1, e2) --> (v1, e2')
    if e2 --> e2'

  (e1, e2) ==> (v1, v2)
    if e1 ==> v1
    and e2 ==> v2
  ```
-->

* 为偶对实现 `is_value`。由值组成的偶对（例如 `(0,1)`）本身也是值，因此该函数需要变成递归函数。
* 为偶对实现 `subst`：`(e1, e2){v/x} = (e1{v/x}, e2{v/x})`。
* 使用以下规则实现偶对的小步和大步求值：
  ```text
  (e1, e2) --> (e1', e2)
    if e1 --> e1'

  (v1, e2) --> (v1, e2')
    if e2 --> e2'

  (e1, e2) ==> (v1, v2)
    if e1 ==> v1
    and e2 ==> v2
  ```

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "desugar list")}}

<!--
Suppose we treat list expressions like syntactic sugar in the following way:
-->

假设我们按如下方式将列表表达式视为语法糖：

<!--
* `[]` is syntactic sugar for `Left 0`.
* `e1 :: e2` is syntactic sugar for `Right (e1, e2)`.
-->

* `[]` 是 `Left 0` 的语法糖。
* `e1 :: e2` 是 `Right (e1, e2)` 的语法糖。

<!--
What is the Core OCaml expression to which `[1; 2; 3]` desugars?
-->

`[1; 2; 3]` 脱糖后对应的核心 OCaml 表达式是什么？

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "list not empty")}}

<!--
Write a Core OCaml function `not_empty` that returns `1` if a list is non-empty
and `0` if the list is empty. Use the substitution model to check that your
function behaves properly on these test cases:
-->

编写一个核心 OCaml 函数 `not_empty`：如果列表非空则返回 `1`，如果列表为空则返回 `0`。
使用替换模型检查你的函数在以下测试用例上的行为是否正确：

 - `not_empty []`
 - `not_empty [1]`

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "generalize patterns")}}

<!--
In Core OCaml, there are only two patterns: `Left x` and `Right x`,
where `x` is a variable name.  But in full OCaml, patterns are far more
general. Let's see how far we can generalize patterns in Core OCaml.
-->

在核心 OCaml 中，只有两种模式：`Left x` 和 `Right x`，其中 `x` 是变量名。
但在完整的 OCaml 中，模式要通用得多。让我们看看可以把核心 OCaml 中的模式推广到什么程度。

<!--
**Step 1:** Here is a BNF grammar for patterns, and slightly revised
BNF grammar for expressions:
-->

**第 1 步：** 以下是模式的 BNF 文法，以及略微修改后的表达式 BNF 文法：

```text
p ::= i | (p1, p2) | Left p | Right p | x | _

e ::= ...
    | match e with | p1 -> e1 | p2 -> e2 | ... | pn -> en
```

<!--
In the revised syntax for `match`, only the very first `|` on the line,
immediately before the keyword `match`, is meta-syntax.  The remaining
four `|` on the line are syntax.  Note that we require `|` before the
first pattern.
-->

在修改后的 `match` 语法中，该行中只有紧挨在关键字 `match` 前面的第一个 `|` 是元语法，
其余四个 `|` 都是语法本身。注意我们要求第一个模式前也必须有 `|`。

<!--
**Step 2:** A value `v` matches a pattern `p` if by substituting any
variables or wildcards in `p` with values, we can obtain exactly `v`.
For example:
-->

**第 2 步：** 如果通过用值替换模式 `p` 中的任何变量或通配符就能恰好得到值 `v`，
那么称值 `v` 匹配模式 `p`。例如：

<!--
* `2` matches `x` because `x{2/x}` is `2`.
* `Right(0,Left 0)` matches `Right(x,_)` because
  `Right(x,_){0/x}{Left 0/_}` is `Right(0,Left 0)`.
-->

* `2` 匹配 `x`，因为 `x{2/x}` 是 `2`。
* `Right(0,Left 0)` 匹配 `Right(x,_)`，因为 `Right(x,_){0/x}{Left 0/_}` 是 `Right(0,Left 0)`。

<!--
Let's define a new ternary relation called `matches`, guided by those
examples:
-->

受这些例子的启发，我们来定义一个名为 `matches` 的新三元关系：

```text
v =~ p // s
```

<!--
Pronounce this relation as "`v` matches `p` producing substitutions `s`."
-->

将这个关系读作「`v` 匹配 `p` 并产生替换 `s`」。

<!--
Here, `s` is a sequence of substitutions, such as `{0/x}{Left 3/y}{(1,2)/z}`.
There is just a single rule for this relation:
-->

这里，`s` 是一系列替换，例如 `{0/x}{Left 3/y}{(1,2)/z}`。该关系只有一条规则：

```text
v =~ p // s
  if v = p s
```

<!--
For example,
-->

例如，

```text
2 =~ x // {2/x}
  because 2 = x{2/x}
```

<!--
**Step 3:** To evaluate a match expression:
-->

**第 3 步：** 求值匹配表达式的步骤如下：

<!--
* Evaluate the expression being matched to a value.
* If that expression matches the first pattern, evaluate the expression
  corresponding to that pattern.
* Otherwise, match against the second pattern, the third, etc.
* If none of the patterns matches, evaluation is *stuck*: it cannot take any
  more steps.
-->

* 将待匹配的表达式求值为一个值。
* 如果该值匹配第一个模式，就求值该模式对应的表达式。
* 否则，继续尝试匹配第二个模式、第三个模式，依此类推。
* 如果没有任何模式匹配，求值就**卡住**了：它无法再向前走任何一步。

<!--
Using those insights, complete the following evaluation rules
by filling in the places marked with `???`:
-->

利用这些洞察，填补下面标有 `???` 的位置，补全以下求值规则：

```text
(* This rule should implement evaluation of e. *)
match e with | p1 -> e1 | p2 -> e2 | ... | pn -> en
--> ???
  if ???

(* This rule implements moving past p1 to the next pattern. *)
match v with | p1 -> e1 | p2 -> e2 | ... | pn -> en
--> match v with | p2 -> e2 | ... | pn -> en
  if there does not exist an s such that ???

(* This rule implements matching v with p1 then proceeding to evaluate e1. *)
match v with | p1 -> e1 | p2 -> e2 | ... | pn -> en
--> ??? (* something involving e1 *)
  if ???
```

<!--
Note that we don't need to write the following rule explicitly:
-->

注意我们不需要显式写出下面这条规则：

```text
match v with |  -/->
```

<!--
Evaluation will get stuck at that point because none of the three other
rules above will apply.
-->

求值会在那一点卡住，因为上面其余三条规则都不适用。

<!--
**Step 4:** Double-check your rules by evaluating the following
expression:
-->

**第 4 步：** 通过求值以下表达式来复核你的规则：

`match (1 + 2, 3) with | (1,0) -> 4 | (1,x) -> x | (x,y) -> x + y`

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "let rec")}}

<!--
One of the evaluation rules for `let` is
-->

`let` 的其中一条求值规则是

```text
let x = v in e --> e{v/x}
```

<!--
We could try adapting that to `let rec`:
-->

我们可以尝试把它改写为适用于 `let rec` 的规则：

```text
let rec x = v in e --> e{v/x}   (* broken *)
```

<!--
But that rule doesn't work properly, as we see in the following example:
-->

但这条规则无法正常工作，正如我们在下面的例子中所看到的：

```text
  let rec fact = fun x ->
    if x <= 1 then 1 else x * (fact (x - 1)) in
  fact 3

-->

  (fun x -> if x <= 1 then 1 else x * (fact (x - 1)) 3

-->

  if 3 <= 1 then 1 else 3 * (fact (3 - 1))

-->

  3 * (fact (3 - 1))

-->

  3 * (fact 2)

-/->
```

<!--
We're now stuck, because we need to evaluate `fact`, but it doesn't step. In
essence, the semantic rule we used "forgot" the function value that should have
been associated with `fact`.
-->

现在我们卡住了，因为我们需要求值 `fact`，但它无法向前走一步。
本质上，我们刚才使用的语义规则「忘记」了原本应该与 `fact` 关联的函数值。

<!--
A good way to fix this problem is to introduce a new language construct for
recursion called simply `rec`. (Note that OCaml does not have any construct that
corresponds directly to `rec`.) Formally, we extend the syntax for expressions
as follows:
-->

解决这个问题的一个好办法是引入一个专门用于递归的新语言结构，直接叫作 `rec`。
（注意 OCaml 中没有任何结构直接对应 `rec`。）形式化地，我们按如下方式扩展表达式的语法：

```text
e ::= ...
    | rec f -> e
```

<!--
and add the following evaluation rule:
-->

并添加以下求值规则：

```text
rec f -> e  -->  e{(rec f -> e)/f}
```

<!--
The intuitive reading of this rule is that when evaluating
`rec f -> e`, we "unfold" `f` in the body of `e`.  For example,
here is an infinite loop coded with `rec`:
-->

这条规则的直观含义是：在求值 `rec f -> e` 时，我们在 `e` 的函数体中「展开」`f`。
例如，下面是使用 `rec` 编写的无限循环：

```text
  rec f -> f

-->  (* step rec *)

  f{(rec f -> f)/f}

= (* substitute *)

  rec f -> f

--> (* step rec *)

  f{(rec f -> f)/f}

...
```

<!--
Now we can use `rec` to implement `let rec`. Anywhere `let rec` appears in a
program:
-->

现在我们可以用 `rec` 来实现 `let rec`。在程序中任何出现 `let rec` 的地方：

```ocaml
let rec f = e1 in e2
```

<!--
we *desugar* (i.e., rewrite) it to
-->

我们将其【脱糖|Desugar】（即重写）为

```ocaml
let f = rec f -> e1 in e2
```

<!--
Note that the second occurrence of `f` (inside the `rec`) shadows the first one.
Going back to the `fact` example, its desugared version is
-->

注意第二次出现的 `f`（在 `rec` 内部）遮蔽了第一次出现的 `f`。
回到 `fact` 的例子，它脱糖后的版本是

```ocaml
let fact = rec fact -> fun x ->
  if x <= 1 then 1 else x * (fact (x - 1)) in
fact 3
```

<!--
Evaluate the following expression (17 steps, we think, though it does get pretty
tedious). You may want to simplify your life by writing "F" in place of
`(rec fact -> fun x -> if x <= 1 then 1 else x * (fact (x-1)))`
-->

求值以下表达式（我们数的是 17 步，不过确实相当繁琐）。
你可以用「F」代替 `(rec fact -> fun x -> if x <= 1 then 1 else x * (fact (x-1)))` 来简化书写：

```text
let rec fact = fun x ->
  if x <= 1 then 1 else x * (fact (x - 1)) in
fact 3
```

<!--
Use the following (capture-avoiding) substitution rules, which are similar to
the rules for `let` and `fun`:
-->

使用以下（避免捕获的）替换规则，它们与 `let` 和 `fun` 的规则类似：

```text
(rec f -> e){v/x} = rec f -> e{v/x}
  if x <> f
  and f not in FV(v)

(rec f -> e){v/f} = rec f -> e
```

<!--------------------------------------------------------------------------->
{{ ex1 | replace("%%NAME%%", "simple expressions")}}

<!--
In the small-step substitution model, evaluation of an expression was rather
*list-like*: we could write an evaluation in a linear form like
`e --> e1 --> e2 --> ... --> en --> v`. In the big-step environment model,
evaluation is instead rather *tree-like*: evaluations have a nested, recursive
structure. Here's an example:
-->

在小步替换模型中，表达式的求值相当**像列表**：我们可以把求值写成线性形式，
如 `e --> e1 --> e2 --> ... --> en --> v`。而在大步环境模型中，求值反而**像树**：
求值过程具有嵌套的递归结构。下面是一个例子：

```text
<{}, (3 + 5) * 2> ==> 16          (op rule)
    because <{}, (3 + 5)> ==> 8   (op rule)
        because <{}, 3> ==> 3     (int const rule)
        and     <{}, 5> ==> 5     (int const rule)
        and 3+5 is 8
    and <{}, 2> ==> 2             (int const rule)
    and 8*2 is 16
```

<!--
We've used indentation here to show the shape of the tree, and we've labeled
each usage of one of the semantic rules.
-->

我们在这里使用缩进来展示树的形状，并标明了每一处语义规则的使用。

<!--
Evaluate the following expressions using the big-step environment model. Use the
notation for evaluation that we demonstrated above, in which you provide a hint
as to which rule is applied at each node in the tree.
-->

使用大步环境模型求值以下表达式。采用上面演示的求值记法，在树的每个节点处提示所应用的规则。

<!--
 - `110 + 3*1000` *hint: three uses of the constant rule, two uses of the op
   rule*
 - `if 2 + 3 < 4 then 1 + 1 else 2 + 2` *hint: five uses of constant, three uses
   of op, one use of if(else)*
-->

 - `110 + 3*1000` **提示：三次常量规则，两次运算规则**
 - `if 2 + 3 < 4 then 1 + 1 else 2 + 2` **提示：五次常量规则，三次运算规则，一次 if(else) 规则**

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "let and match expressions")}}

<!--
Evaluate these expressions, continuing to use the tree notation, and continuing
to label each usage of a rule.
-->

继续使用树状记法求值这些表达式，并继续标明每次规则的使用。

<!--
 - `let x=0 in 1` *hint: one use of let, two uses of constant*
 - `let x=2 in x+1` *hint: one use of let, two uses of constant, one use of op,
   one use of variable*
 - `match Left 2 with Left x -> x+1 | Right x -> x-1` *hint: one use of
   match(left), two uses of constant, one use of op, one use of variable*
-->

 - `let x=0 in 1` **提示：一次 let 规则，两次常量规则**
 - `let x=2 in x+1` **提示：一次 let 规则，两次常量规则，一次运算规则，一次变量规则**
 - `match Left 2 with Left x -> x+1 | Right x -> x-1` **提示：一次 match(left) 规则，两次常量规则，一次运算规则，一次变量规则**

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "closures")}}

<!--
Evaluate these expressions:
-->

求值这些表达式：

<!--
 - `(fun x -> x+1) 2` *hint: one use of application, one use of anonymous
   function, two uses of constant, one use of op, one use of variable*
 - `let f = fun x -> x+1 in f 2` *hint: one use of let, one use of anonymous
   function, one use of application, two uses of variable, one use of op, two
   uses of constant*
-->

 - `(fun x -> x+1) 2` **提示：一次应用规则，一次匿名函数规则，两次常量规则，一次运算规则，一次变量规则**
 - `let f = fun x -> x+1 in f 2` **提示：一次 let 规则，一次匿名函数规则，一次应用规则，两次变量规则，一次运算规则，两次常量规则**

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "lexical scope and shadowing")}}

<!--
Evaluate these expressions:
-->

求值这些表达式：

<!--
 - `let x=0 in x + (let x=1 in x)` *hint: two uses of let, two uses of variable,
   one use of op, two uses of constant*
 - `let x=1 in let f=fun y -> x in let x=2 in f 0` *hint: three uses of let, one
   use of anonymous function, one use of application, two uses of variable,
   three uses of constant*
-->

 - `let x=0 in x + (let x=1 in x)` **提示：两次 let 规则，两次变量规则，一次运算规则，两次常量规则**
 - `let x=1 in let f=fun y -> x in let x=2 in f 0` **提示：三次 let 规则，一次匿名函数规则，一次应用规则，两次变量规则，三次常量规则**

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "more evaluation")}}

<!--
Evaluate these:
-->

求值以下表达式：

 - `let x = 2 + 2 in x + x`
 - `let x = 1 in let x = x + x in x + x`
 - `let f = fun x -> fun y -> x + y in let g = f 3 in g 2`
 - `let f = fst ((let x = 3 in fun y -> x), 2) in f 0`

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "dynamic scope")}}

<!--
Use dynamic scope to evaluate the following expression. You do not need to write
down all of the evaluation steps unless you find it helpful. Compare your answer
to the answer you would expect from a language with lexical scope.
-->

使用动态作用域求值以下表达式。除非你觉得有帮助，否则无需写出全部求值步骤。
将你的答案与在具有词法作用域的语言中所预期的答案进行比较。

```ocaml
let x = 5 in
let f y = x + y in
let x = 4 in
f 3
```

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "more dynamic scope")}}

<!--
Use dynamic scope to evaluate the following expressions. Compare your answers to
the answers you would expect from a language with lexical scope.
-->

使用动态作用域求值以下表达式。将你的答案与在具有词法作用域的语言中所预期的答案进行比较。

<!--
Expression 1:
-->

表达式 1：

```ocaml
let x = 5 in
let f y = x + y in
let g x = f x in
let x = 4 in
g 3
```

<!--
Expression 2:
-->

表达式 2：

```ocaml
let f y = x + y in
let x = 3 in
let y = 4 in
f 2
```

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "constraints")}}

<!--
Show the derivation of the `env |- e : t -| C` relation for these expressions:
-->

展示以下表达式的 `env |- e : t -| C` 关系推导过程：

```text
1. fun x -> ( + ) 1 x
2. fun b -> if b then false else true
3. fun x -> fun y -> if x <= y then y else x
```

<!--------------------------------------------------------------------------->
{{ ex2 | replace("%%NAME%%", "unify")}}

<!--
Use the unification algorithm to solve the following system of constraints. Your
answer should be a *substitution*, in the sense that the unification algorithm
defines that term.
-->

使用合一算法求解以下约束系统。你的答案应该是一个【替换|Substitution】（按照合一算法对该术语的定义）。

```text
X = int
Y = X -> X
```

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "unify more")}}

<!--
Use the unification algorithm to solve the following system of constraints. Your
answer should be a *substitution*, in the sense that the unification algorithm
defines that term.
-->

使用合一算法求解以下约束系统。你的答案应该是一个【替换|Substitution】（按照合一算法对该术语的定义）。

```text
X -> Y = Y -> Z
     Z = U -> W
```

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "infer apply")}}

<!--
Using the HM type inference algorithm, infer the type of the following
definition:
-->

使用 HM 类型推断算法，推断以下定义的类型：

```ocaml
let apply f x = f x
```

<!--
Remember to go through these steps:
-->

记住依次完成以下步骤：

<!--
* desugar the definition entirely (i.e., construct an AST)
* collect constraints
* solve the constraints with unification
-->

* 将定义完全脱糖（即构造 AST）
* 收集约束
* 使用合一求解约束

<!--------------------------------------------------------------------------->
{{ ex3 | replace("%%NAME%%", "infer double")}}

<!--
Using the HM type inference algorithm, infer the type of the following
definition:
-->

使用 HM 类型推断算法，推断以下定义的类型：

```ocaml
let double f x = f (f x)
```

<!--------------------------------------------------------------------------->
{{ ex4 | replace("%%NAME%%", "infer S")}}

<!--
Using the HM type inference algorithm, infer the type of the following
definition:
-->

使用 HM 类型推断算法，推断以下定义的类型：

```ocaml
let s x y z = (x z) (y z)
```
