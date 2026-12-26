<!--
# Environment Model
-->

# 环境模型

{{ video_embed | replace("%%VID%%", "cYnSVZIczJE")}}

<!--
So far we've been using the substitution model to evaluate programs. It's a
great mental model for evaluation, and it's commonly used in programming
languages theory.
-->

到目前为止，我们一直在使用替换模型来求值程序。它是理解求值的一个很好的心智模型，
并且在编程语言理论中被广泛使用。

<!--
But when it comes to implementation, the substitution model is not the best
choice. It's too *eager*: it substitutes for every occurrence of a variable,
even if that occurrence will never be needed. For example, `let x = 42 in e`
will require crawling over all of `e`, which might be a very large expression,
even if `x` never occurs in `e`, or even if `x` occurs only inside a branch of
an if expression that never ends up being evaluated.
-->

但谈到实现时，替换模型并不是最好的选择。它太【急切|Eager】了：它会替换变量的每一次出现，
即使那次出现永远不会被用到。例如，`let x = 42 in e` 需要遍历整个 `e`（它可能是一个非常大的表达式），
即使 `x` 从未在 `e` 中出现，或者即使 `x` 只出现在永远不会被求值的 if 表达式分支中。

<!--
For sake of efficiency, it would be better to substitute *lazily*: only when the
value of a variable is needed should the interpreter have to do the
substitution. That's the key idea behind the *environment model*. In this model,
there is a data structure called the *dynamic environment*, or just
"environment" for short, that is a dictionary mapping variable names to values.
Whenever the value of a variable is needed, it's looked up in that dictionary.
-->

为了提高效率，更好的做法是【惰性|Lazily】替换：只有当真正需要变量的值时，解释器才执行替换。
这就是【环境模型|Environment Model】背后的核心思想。在这个模型中，存在一个名为【动态环境|Dynamic Environment】
（简称「环境」）的数据结构，它是一个将变量名映射到值的字典。每当需要变量的值时，就在该字典中查找。

<!--
To account for the environment, the evaluation relation needs to change. Instead
of `e --> e'` or `e ==> v`, both of which are binary relations, we now need a
ternary relation, which is either
-->

为了引入环境，求值关系需要改变。不再是二元关系 `e --> e'` 或 `e ==> v`，
我们现在需要一个三元关系，可以是：

<!--
* `<env, e> --> e'`, or
-->

* `<env, e> --> e'`，或者

<!--
* `<env, e> ==> v`,
-->

* `<env, e> ==> v`，

<!--
where `env` denotes the environment, and `<env, e>` is called a *machine
configuration*. That configuration represents the state of the computer as it
evaluates a program: `env` represents a part of the computer's memory (the
binding of variables to values), and `e` represents the program.
-->

其中 `env` 表示环境，`<env, e>` 被称为【机器配置|Machine Configuration】。
该配置表示计算机在求值程序时的状态：`env` 表示计算机内存的一部分（变量到值的绑定），
`e` 表示程序本身。

<!--
As notation, let:
-->

作为记法，令：

<!--
* `{}` represent the empty environment,
-->

* `{}` 表示空环境，

<!--
* `{x1:v1, x2:v2, ...}` represent the environment that binds `x1` to `v1`, etc.,
-->

* `{x1:v1, x2:v2, ...}` 表示将 `x1` 绑定到 `v1` 等的环境，

<!--
* `env[x -> v]` represent the environment `env` with the variable `x`
  additionally bound to the value `v`, and
-->

* `env[x -> v]` 表示在环境 `env` 的基础上额外将变量 `x` 绑定到值 `v`，以及

<!--
* `env(x)` represent the binding of `x` in `env`.
-->

* `env(x)` 表示 `x` 在 `env` 中的绑定。

<!--
If we wanted a more mathematical notation we would write $\mapsto$ instead of
`->` in `env[x -> v]`, but we're aiming for notation that is easily typed on a
standard keyboard.
-->

如果想要更具数学风格的记法，我们会在 `env[x -> v]` 中用 $\mapsto$ 代替 `->`，
但这里我们追求的是便于用标准键盘输入的记法。

<!--
We'll concentrate in the rest of this chapter on the big-step version of the
environment model. It would of course be possible to define a small-step
version, too.
-->

本章其余部分我们将集中讨论环境模型的大步版本。当然，也完全可以定义小步版本。

{{ video_embed | replace("%%VID%%", "93CN7gV_G2w")}}

{{ video_embed | replace("%%VID%%", "YZO-vQohBYA")}}

<!--
## Evaluating the Lambda Calculus in the Environment Model
-->

## 在环境模型中求值 Lambda 演算

{{ video_embed | replace("%%VID%%", "l0Db3KW5X_U")}}

<!--
Recall that the lambda calculus is the fragment of a functional language
involving functions and application:
-->

回想一下，Lambda 演算是一门函数式语言中涉及函数与应用的片段：

```text
e ::= x | e1 e2 | fun x -> e

v ::= fun x -> e
```

<!--
Let's explore how to define a big-step evaluation relation for the lambda
calculus in the environment model. The rule for variables just says to look up
the variable name in the environment:
-->

让我们探索如何在环境模型中为 Lambda 演算定义大步求值关系。变量规则只需在环境中查找变量名：

```text
<env, x> ==> env(x)
```

<!--
This rule for functions says that an anonymous function evaluates
just to itself.  After all, functions are values:
-->

下面这条函数规则表明匿名函数求值结果为它自身。毕竟，函数就是值：

```text
<env, fun x -> e> ==> fun x -> e
```

<!--
Finally, this rule for application says to evaluate the left-hand side `e1` to a
function `fun x -> e`, the right-hand side to a value `v2`, then to evaluate the
body `e` of the function in an extended environment that maps the function's
argument `x` to `v2`:
-->

最后，这条应用规则表明：先将左侧的 `e1` 求值为函数 `fun x -> e`，将右侧求值为值 `v2`，
然后在将函数参数 `x` 映射到 `v2` 的扩展环境中求值函数体 `e`：

```text
<env, e1 e2> ==> v
  if <env, e1> ==> fun x -> e
  and <env, e2> ==> v2
  and <env[x -> v2], e> ==> v
```

<!--
Seems reasonable, right? The problem is, **it's wrong.** At least, it's wrong if
you want evaluation to behave the same as OCaml. Or, to be honest, nearly any
other modern language.
-->

看起来很合理，对吧？问题是，**它是错的。** 至少，如果你希望求值行为与 OCaml 一致，
或者说与几乎任何其他现代语言一致，那么它就是错的。

<!--
It will be easier to explain why it's wrong if we add two more language
features: let expressions and integer constants. Integer constants would
evaluate to themselves:
-->

如果我们再增加两个语言特性——let 表达式和整数常量——就会更容易解释它为什么是错的。
整数常量会求值为它们自身：

```text
<env, i> ==> i
```

<!--
As for let expressions, recall that we don't actually *need* them,
because `let x = e1 in e2` can be rewritten as `(fun x -> e2) e1`.
Nonetheless, their semantics would be:
-->

至于 let 表达式，回想一下我们实际上并不**需要**它们，因为 `let x = e1 in e2`
可以重写为 `(fun x -> e2) e1`。不过，它们的语义会是：

```text
<env, let x = e1 in e2> ==> v
  if <env, e1> ==> v1
  and <env[x -> v1], e2> ==> v
```

<!--
Which is a rule that really just follows from the other rules above, using that
rewriting.
-->

利用上述重写，这条规则实际上可以从前面的其他规则直接推导出来。

<!--
What would this expression evaluate to?
-->

下面这个表达式会求值成什么？

```text
let x = 1 in
let f = fun y -> x in
let x = 2 in
f 0
```

<!--
According to our semantics thus far, it would evaluate as follows:
-->

根据我们目前为止的语义，它会这样求值：

<!--
* `let x = 1` would produce the environment `{x:1}`.
* `let f = fun y -> x` would produce the environment `{x:1, f:(fun y -> x)}`.
* `let x = 2` would produce the environment `{x:2, f:(fun y -> x)}`. Note how
  the binding of `x` to `1` is shadowed by the new binding.
* Now we would evaluate `<{x:2, f:(fun y -> x)}, f 0>`:
  ```
  <{x:2, f:(fun y -> x)}, f 0> ==> 2
	because <{x:2, f:(fun y -> x)}, f> ==> fun y -> x
	and <{x:2, f:(fun y -> x)}, 0> ==> 0
	and <{x:2, f:(fun y -> x)}[y -> 0], x> ==> 2
	  because <{x:2, f:(fun y -> x), y:0}, x> ==> 2
  ```
* The result is therefore `2`.
-->

* `let x = 1` 会产生环境 `{x:1}`。
* `let f = fun y -> x` 会产生环境 `{x:1, f:(fun y -> x)}`。
* `let x = 2` 会产生环境 `{x:2, f:(fun y -> x)}`。注意 `x` 到 `1` 的绑定被新绑定遮蔽了。
* 现在我们求值 `<{x:2, f:(fun y -> x)}, f 0>`：
  ```
  <{x:2, f:(fun y -> x)}, f 0> ==> 2
	because <{x:2, f:(fun y -> x)}, f> ==> fun y -> x
	and <{x:2, f:(fun y -> x)}, 0> ==> 0
	and <{x:2, f:(fun y -> x)}[y -> 0], x> ==> 2
	  because <{x:2, f:(fun y -> x), y:0}, x> ==> 2
  ```
* 因此结果是 `2`。

<!--
But according to utop (and the substitution model), it evaluates as follows:
-->

但根据 utop（以及替换模型），它的求值结果如下：

```ocaml
# let x = 1 in
  let f = fun y -> x in
  let x = 2 in
  f 0;;
- : int = 1
```

<!--
And the result is therefore `1`. Obviously, `1` and `2` are different answers!
-->

因此结果是 `1`。显然，`1` 和 `2` 是不同的答案！

<!--
What went wrong??  It has to do with scope.
-->

哪里出错了？这与作用域有关。

<!--
## Lexical vs. Dynamic Scope
-->

## 词法作用域与动态作用域

{{ video_embed | replace("%%VID%%", "s9kiXx0cSb4")}}

<!--
There are two different ways to understand the scope of a variable: variables
can be *dynamically* scoped or *lexically* scoped. It all comes down to the
environment that is used when a function body is being evaluated:
-->

理解变量作用域有两种不同的方式：变量可以是【动态作用域|Dynamic Scope】的，
也可以是【词法作用域|Lexical Scope】的。归根结底，这取决于求值函数体时所使用的环境：

<!--
* With the **rule of dynamic scope**, the body of a function is evaluated in the
  current dynamic environment at the time the function is applied, not the old
  dynamic environment that existed at the time the function was defined.
-->

* 按照【动态作用域规则|Rule Of Dynamic Scope】，函数体在函数被**应用**时的当前动态环境中求值，
  而非在函数被**定义**时存在的旧动态环境中求值。

<!--
* With the **rule of lexical scope**, the body of a function is evaluated in the
  old dynamic environment that existed at the time the function was defined, not
  the current environment when the function is applied.
-->

* 按照【词法作用域规则|Rule Of Lexical Scope】，函数体在函数被**定义**时存在的旧动态环境中求值，
  而非在函数被**应用**时的当前环境中求值。

<!--
The rule of dynamic scope is what our semantics, above, implemented. Let's look
back at the semantics of function application:
-->

我们上面的语义实现的正是动态作用域规则。回头看看函数应用的语义：

```text
<env, e1 e2> ==> v
  if <env, e1> ==> fun x -> e
  and <env, e2> ==> v2
  and <env[x -> v2], e> ==> v
```

<!--
Note how the body `e` is being evaluated in the same environment `env`
as when the function is applied.  In the example program
-->

注意函数体 `e` 是在应用函数时的同一个环境 `env` 中求值的。在示例程序

```text
let x = 1 in
let f = fun y -> x in
let x = 2 in
f 0
```

<!--
that means that `f` is evaluated in an environment in which `x` is bound to `2`,
because that's the most recent binding of `x`.
-->

这意味着 `f` 在 `x` 绑定到 `2` 的环境中求值，因为那是 `x` 最近的绑定。

<!--
But OCaml implements the rule of lexical scope, which coincides with the
substitution model. With that rule, `x` is bound to `1` in the body of `f` when
`f` is defined, and the later binding of `x` to `2` doesn't change that fact.
-->

但 OCaml 实现的是词法作用域规则，它与替换模型一致。按照这条规则，在定义 `f` 时，`f` 的函数体中
`x` 绑定到 `1`，随后将 `x` 绑定到 `2` 并不会改变这一事实。

<!--
The consensus after decades of experience with programming language design is
that lexical scope is the right choice. Perhaps the main reason for that is that
lexical scope supports the Principle of Name Irrelevance. Recall, that principle
says that the name of a variable shouldn't matter to the meaning of program, as
long as the name is used consistently.
-->

经过数十年编程语言设计的经验积累，学界和业界的共识是词法作用域才是正确的选择。
也许最主要的原因在于词法作用域支持名称无关原则。回想一下，该原则指出，只要变量名使用一致，
变量叫什么名字不应影响程序的含义。

<!--
Nonetheless, dynamic scope is useful in some situations. Some languages use it
as the norm (e.g., Emacs LISP, LaTeX), and some languages have special ways to
do it (e.g., Perl, Racket). But these days, most languages just don’t have it.
-->

尽管如此，动态作用域在某些情况下仍然有用。有些语言将其作为默认规则（例如 Emacs LISP、LaTeX），
有些语言则提供了专门的方式来使用它（例如 Perl、Racket）。但如今，大多数语言都不再提供动态作用域了。

<!--
There is one language feature that modern languages *do* have that resembles
dynamic scope, and that is exceptions. Exception handling resembles dynamic
scope, in that raising an exception transfers control to the "most recent"
exception handler, just like how dynamic scope uses the "most recent" binding of
variable.
-->

现代语言中确实有一个与动态作用域相似的特性，那就是异常。异常处理之所以像动态作用域，
是因为引发异常会将控制权转移给「最近」的异常处理程序，正如动态作用域使用变量「最近」的绑定一样。

<!--
## A Second Attempt at Evaluating the Lambda Calculus in the Environment Model
-->

## 在环境模型中求值 Lambda 演算的第二次尝试

{{ video_embed | replace("%%VID%%", "Y0V_92x5J-Q")}}

<!--
The question then becomes, how do we implement lexical scope? It seems to
require time travel, because function bodies need to be evaluated in old dynamic
environment that have long since disappeared.
-->

于是问题就变成了：我们如何实现词法作用域？它似乎需要时间旅行，因为函数体需要在早已消失的旧动态环境中求值。

<!--
The answer is that the language implementation must arrange to keep old
environments around. And that is indeed what OCaml and other languages must do.
They use a data structure called a *closure* for this purpose.
-->

答案是语言实现必须想办法把旧环境保存下来。而这确实正是 OCaml 和其他语言所做的。
它们为此使用了一种称为【闭包|Closure】的数据结构。

<!--
A closure has two parts:
-->

闭包由两部分组成：

<!--
* a *code* part, which contains a function `fun x -> e`, and
-->

* 【代码|Code】部分，包含函数 `fun x -> e`，以及

<!--
* an *environment* part, which contains the environment `env` at the time that
  function was defined.
-->

* 【环境|Environment】部分，包含定义该函数时的环境 `env`。

<!--
You can think of a closure as being like a pair, except that there's no way to
directly write a closure in OCaml source code, and there's no way to destruct
the pair into its components in OCaml source code. The pair is entirely hidden
from you by the language implementation.
-->

你可以把闭包想象成一个偶对，只不过在 OCaml 源代码中无法直接写出闭包，也无法将该偶对拆解为它的各个分量。
语言实现将这个偶对完全对你隐藏起来了。

<!--
Let's notate a closure as `(| fun x -> e, env |)`. The delimiters `(| ... |)`
are meant to evoke an OCaml pair, but of course they are not legal OCaml syntax.
-->

我们把闭包记作 `(| fun x -> e, env |)`。分隔符 `(| ... |)` 旨在让人联想到 OCaml 的偶对，
当然它们并不是合法的 OCaml 语法。

<!--
Using that notation, we can re-define the evaluation relation as follows:
-->

使用这种记法，我们可以将求值关系重新定义如下：

<!--
The rule for functions now says that an anonymous function evaluates to a
closure:
-->

现在，函数规则表明匿名函数求值为一个闭包：

```text
<env, fun x -> e> ==> (| fun x -> e, env |)
```

<!--
That rule saves the defining environment as part of the closure, so that it can
be used at some future point.
-->

这条规则将定义环境作为闭包的一部分保存下来，以便将来某个时候使用。

<!--
The rule for application says to use that closure:
-->

应用规则表明要使用该闭包：

```text
<env, e1 e2> ==> v
  if <env, e1> ==> (| fun x -> e, defenv |)
  and <env, e2> ==> v2
  and <defenv[x -> v2], e> ==> v
```

<!--
That rule uses the closure's environment `defenv` (whose name is meant to
suggest the "defining environment") to evaluate the function body `e`.
-->

这条规则使用闭包中的环境 `defenv`（其名称意在提示「定义环境」）来求值函数体 `e`。

<!--
The derived rule for let expressions remains unchanged:
-->

推导出的 let 表达式规则保持不变：

```text
<env, let x = e1 in e2> ==> v
  if <env, e1> ==> v1
  and <env[x -> v1], e2> ==> v
```

<!--
That's because the defining environment for the body `e2` is the same as the
current environment `env` when the let expression is being evaluated.
-->

这是因为对于主体 `e2` 而言，它的定义环境与求值该 let 表达式时的当前环境 `env` 是相同的。

<!--
## An Implementation of the Lambda Calculus in the Environment Model
-->

## 环境模型中 Lambda 演算的实现

<!--
You can download a complete implementation of the above two lambda calculus semantics:
{{ code_link | replace("%%NAME%%", "lambda-env.zip") }}. In `main.ml`, there is a
definition named `scope` that you can use to switch between lexical and dynamic
scope.
-->

你可以下载上述两种 Lambda 演算语义的完整实现：
{{ code_link | replace("%%NAME%%", "lambda-env.zip") }}。在 `main.ml` 中，
有一个名为 `scope` 的定义，你可以用它在词法作用域和动态作用域之间切换。

<!--
## Evaluating Core OCaml in the Environment Model
-->

## 在环境模型中求值核心 OCaml

{{ video_embed | replace("%%VID%%", "z2ktAgYTCRw")}}

<!--
There isn't anything new in the (big step) environment model semantics of Core
OCaml, now that we know about closures, but for sake of completeness let's state
it anyway.
-->

既然我们已经了解了闭包，核心 OCaml 的（大步）环境模型语义并没有什么新内容，
但为了完整性起见，我们还是把它列出来。

<!--
**Syntax.**
-->

**语法**

```text
e ::= x | e1 e2 | fun x -> e
    | i | b | e1 bop e2
    | (e1,e2) | fst e1 | snd e2
    | Left e | Right e
    | match e with Left x1 -> e1 | Right x2 -> e2
    | if e1 then e2 else e3
    | let x = e1 in e2
```

<!--
**Semantics.**
-->

**语义**

<!--
We've already seen the semantics of the lambda calculus fragment of Core OCaml:
-->

我们已经见过核心 OCaml 中 Lambda 演算片段的语义：

```text
<env, x> ==> v
  if env(x) = v

<env, e1 e2> ==> v
  if  <env, e1> ==> (| fun x -> e, defenv |)
  and <env, e2> ==> v2
  and <defenv[x -> v2], e> ==> v

<env, fun x -> e> ==> (|fun x -> e, env|)
```

<!--
Evaluation of constants ignores the environment:
-->

常量的求值忽略环境：

```text
<env, i> ==> i

<env, b> ==> b
```

<!--
Evaluation of most other language features just uses the environment without
changing it:
-->

大多数其他语言特性的求值只是使用环境而不改变它：

```text
<env, e1 bop e2> ==> v
  if  <env, e1> ==> v1
  and <env, e2> ==> v2
  and v is the result of applying the primitive operation bop to v1 and v2

<env, (e1, e2)> ==> (v1, v2)
  if  <env, e1> ==> v1
  and <env, e2> ==> v2

<env, fst e> ==> v1
  if <env, e> ==> (v1, v2)

<env, snd e> ==> v2
  if <env, e> ==> (v1, v2)

<env, Left e> ==> Left v
  if <env, e> ==> v

<env, Right e> ==> Right v
  if <env, e> ==> v

<env, if e1 then e2 else e3> ==> v2
  if <env, e1> ==> true
  and <env, e2> ==> v2

<env, if e1 then e2 else e3> ==> v3
  if <env, e1> ==> false
  and <env, e3> ==> v3
```

<!--
Finally, evaluation of binding constructs (i.e., match
and let expression) extends the environment with a new binding:
-->

最后，绑定结构（即 match 和 let 表达式）的求值会用新绑定来扩展环境：

```text
<env, match e with Left x1 -> e1 | Right x2 -> e2> ==> v1
  if  <env, e> ==> Left v
  and <env[x1 -> v], e1> ==> v1

<env, match e with Left x1 -> e1 | Right x2 -> e2> ==> v2
  if  <env, e> ==> Right v
  and <env[x2 -> v], e2> ==> v2

<env, let x = e1 in e2> ==> v2
  if  <env, e1> ==> v1
  and <env[x -> v1], e2> ==> v2
```

{{ video_embed | replace("%%VID%%", "VZTrEYb6PPk")}}
