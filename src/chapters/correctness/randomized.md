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
# Randomized Testing with QCheck
-->

# 使用 QCheck 进行随机测试

{{ video_embed | replace("%%VID%%", "62SYeSlSCNM")}}

<!--
*Randomized testing* aka *fuzz testing* is the process of generating random
inputs and feeding them to a program or a function to see whether the program
behaves correctly. The immediate issue is how to determine what the correct
output is for a given input. If a *reference implementation* is
available&mdash;that is, an implementation that is believed to be correct but in
some other way does not suffice (e.g., its performance is too slow, or it is in
a different language)&mdash;then the outputs of the two implementations can be
compared. Otherwise, perhaps some *property* of the output could be checked. For
example,
-->

【随机测试|Randomized Testing】（又称【模糊测试|Fuzz Testing】）是生成随机输入并将其
提供给程序或函数，以查看程序行为是否正确的过程。直接面临的问题是如何确定给定输入的
正确输出是什么。如果存在一个【参考实现|Reference Implementation】——也就是说，一个被
认为是正确的，但在其他某些方面不够充分的实现（例如性能太慢，或者使用了不同的语言）
——那么就可以比较这两个实现的输出。否则，也许可以检查输出的某些【属性|Property】。
例如：

<!--
* "not crashing" is a property of interest in user interfaces;
-->

* 「不崩溃」是用户界面中值得关注的属性；

<!--
* adding $n$ elements to a data collection then removing those elements, and
  ending up with an empty collection, is a property of interest in data
  structures; and
-->

* 向数据集合中添加 $n$ 个元素，然后移除这些元素，最终得到一个空集合，这是数据结构中
  值得关注的属性；以及

<!--
* encrypting a string under a key then decrypting it under that key and getting
  back the original string is a property of interest in an encryption scheme
  like Enigma.
-->

* 在某个密钥下加密字符串，然后用该密钥解密并得到原始字符串，这是像 Enigma 这样的
  加密方案中值得关注的属性。

<!--
Randomized testing is an incredibly powerful technique. It is often used in
testing programs for security vulnerabilities. The [`qcheck` package][qcheck]
for OCaml supports randomized testing. We'll look at it, next, after we discuss
random number generation.
-->

随机测试是一种非常强大的技术。它常用于测试程序的安全漏洞。OCaml 的
[`qcheck` 包][qcheck]支持随机测试。在讨论完随机数生成之后，我们接下来就来看看它。

[qcheck]: https://github.com/c-cube/qcheck

<!--
## Random Number Generation
-->

## 随机数生成

<!--
To understand randomized testing, we need to take a brief digression into random
number generation.
-->

为了理解随机测试，我们需要稍微离题讨论一下随机数生成。

<!--
Most languages provide the facility to generate random numbers. In truth, these
generators are usually not truly random (in the sense that they are completely
unpredictable) but in fact are [*pseudorandom*][prng]: the sequence of numbers
they generate pass good statistical tests to ensure there is no discernible
pattern in them, but the sequence itself is a deterministic function of an
initial *seed* value. (Recall that the prefix *pseudo* is from the Greek
*pseud&emacr;s* meaning "false".) [Java][java-random] and
[Python][python-random] both provide pseudorandom number generators (PRNGs). So
does OCaml in the standard library's [`Random` module][random].
-->

大多数语言都提供生成随机数的功能。事实上，这些生成器通常并非真正随机（即完全不可
预测），而是[【伪随机|Pseudorandom】][prng]的：它们生成的数字序列能够通过良好的统计
测试，以确保其中没有可辨别的模式，但序列本身是一个初始【种子|Seed】值的确定性函数。
（回想一下，前缀 **pseudo** 来自希腊语 **pseudēs**，意为「假的」。）[Java][java-random]
和 [Python][python-random] 都提供了伪随机数生成器（PRNG）。OCaml 在标准库的
[`Random` 模块][random]中也提供了这一功能。

[prng]: https://en.wikipedia.org/wiki/Pseudorandom_number_generator
[java-random]: https://docs.oracle.com/javase/8/docs/api/java/util/Random.html
[python-random]: https://docs.python.org/3/library/random.html
[random]: https://ocaml.org/api/Random.html

<!--
**An Experiment.** Start a new session of utop and enter the following:
-->

**一个实验** 启动一个新的 utop 会话并输入以下内容：

```ocaml
# Random.int 100;;
# Random.int 100;;
# Random.int 100;;
```

<!--
Each response will be an integer $i$ such that $0 \leq i < 100$.
-->

每次响应都将是一个满足 $0 \leq i < 100$ 的整数 $i$。

<!--
Now quit utop and start another new session. Enter the same phrases again. You
will get the same responses as last time. In fact, unless your OCaml
installation is somehow different than that used to produce this book, you will
get the same numbers as those below:
-->

现在退出 utop 并启动另一个新会话。再次输入相同的表达式。你将得到与上次相同的响应。
事实上，除非你的 OCaml 安装环境与本书制作时使用的环境有所不同，否则你将得到与下面
相同的数字：

```{code-cell} ocaml
Random.int 100;;
Random.int 100;;
Random.int 100;;
```

<!--
Not exactly unpredictable, eh?
-->

并不是那么不可预测，对吧？

<!--
**PRNGs.** Although for purposes of security and cryptography a PRNG leads to
terrible vulnerabilities, for other purposes&mdash;including testing and
simulation&mdash;PRNGs are just fine. Their predictability can even be useful:
given the same initial seed, a PRNG will always produce the same sequence of
pseudorandom numbers, leading to the ability to repeat a particular sequence of
tests or a particular simulation.
-->

**PRNG** 尽管出于安全和密码学目的，PRNG 会导致严重的漏洞，但对于其他目的——包括测试
和模拟——PRNG 完全没问题。它们的可预测性甚至可能很有用：给定相同的初始种子，PRNG
总是会产生相同的伪随机数序列，从而能够重复特定的测试序列或特定的模拟。

<!--
The way a PRNG works in general is that it initializes a *state* that it keeps
internally from the initial seed. From then on, each time the PRNG generates a
new value, it imperatively updates that state. The `Random` module makes it
possible to manipulate that state in limited ways. For example, you can
-->

PRNG 的一般工作原理是从初始种子初始化一个内部维护的【状态|State】。从那时起，每次
PRNG 生成新值时，它都会以命令式方式更新该状态。`Random` 模块允许以有限的方式操作
该状态。例如，你可以：

<!--
* get the current state with `Random.get_state`,
-->

* 使用 `Random.get_state` 获取当前状态，

<!--
* duplicate the current state with `Random.State.copy`,
-->

* 使用 `Random.State.copy` 复制当前状态，

<!--
* request a random `int` generated from a particular state with
  `Random.State.int`, and
-->

* 使用 `Random.State.int` 请求从特定状态生成的随机 `int`，以及

<!--
* initialize the state yourself. The functions `Random.self_init` and
  `Random.State.make_self_init` will choose a "random" seed to initialize the
  state. They do so by sampling from a special Unix file named
  [`/dev/urandom`][urandom], which is meant to provide as close to true
  randomness as a computer can.
-->

* 自己初始化状态。函数 `Random.self_init` 和 `Random.State.make_self_init` 会选择
  一个「随机」种子来初始化状态。它们通过从名为 [`/dev/urandom`][urandom] 的特殊
  Unix 文件采样来实现这一点，该文件旨在提供计算机所能达到的最接近真随机的数据。

[urandom]: https://en.wikipedia.org/wiki//dev/random

<!--
**Repeating the Experiment.** Start a new session of utop. Enter the following:
-->

**重复实验** 启动一个新的 utop 会话。输入以下内容：

```ocaml
# Random.self_init ();;
# Random.int 100;;
# Random.int 100;;
# Random.int 100;;
```

<!--
Now do that a second time (it doesn't matter whether you exit utop
or not in between).  You will notice that you get a different
sequence of values.  With high probability, what you get will be different
than the values below:
-->

现在再做第二次（中间是否退出 utop 无所谓）。你会注意到你得到了不同的值序列。在很大
概率下，你得到的值将与下面的值不同：

```{code-cell} ocaml
Random.self_init ();;
Random.int 100;;
Random.int 100;;
Random.int 100;;
```

<!--
## QCheck Abstractions
-->

## QCheck 抽象

<!--
QCheck has three abstractions we need to cover before using it for testing:
generators, properties, and arbitraries.  If you want to follow along in
utop, load QCheck with this directive:
-->

在使用 QCheck 进行测试之前，我们需要介绍它的三个抽象：生成器、属性和 arbitrary。
如果你想在 utop 中跟着操作，请使用以下指令加载 QCheck：

```{code-cell} ocaml
:tags: ["remove-cell"]
#use "topfind";;
```

```{code-cell} ocaml
:tags: ["remove-output"]
#require "qcheck";;
```

<!--
**Generators.** One of the key pieces of functionality provided by QCheck is the
ability to generate pseudorandom values of various types. Here is some of the
signature of the module that does that:
-->

**生成器** QCheck 提供的关键功能之一是能够生成各种类型的伪随机值。以下是执行此
操作的模块的部分签名：

```ocaml
module QCheck : sig
  ...
  module Gen :
  sig
    type 'a t = Random.State.t -> 'a
    val int : int t
    val generate : ?rand:Random.State.t -> n:int -> 'a t -> 'a list
    val generate1 : ?rand:Random.State.t -> 'a t -> 'a
    ...
  end
  ...
end
```

<!--
An `'a QCheck.Gen.t` is a function that takes in a PRNG state and uses it to
produce a pseudorandom value of type `'a`. So `QCheck.Gen.int` produces
pseudorandom integers. The function `generate1` actually does the generation of
one pseudorandom value. It takes an optional argument that is a PRNG state; if
that argument is not supplied, it uses the default PRNG state. The function
`generate` produces a list of `n` pseudorandom values.
-->

`'a QCheck.Gen.t` 是一个函数，它接收一个 PRNG 状态并用它来生成类型为 `'a` 的伪随机
值。因此 `QCheck.Gen.int` 生成伪随机整数。函数 `generate1` 实际执行一个伪随机值的
生成。它接受一个可选参数，即 PRNG 状态；如果未提供该参数，它将使用默认的 PRNG 状态。
函数 `generate` 生成包含 `n` 个伪随机值的列表。

<!--
QCheck implements many producers of pseudorandom values. Here are a few more of
them:
-->

QCheck 实现了许多伪随机值的生产者。以下是其中的另外几个：

```ocaml
module QCheck : sig
  ...
  module Gen :
  sig
    val int : int t
    val small_int : int t
    val int_range : int -> int -> int t
    val list : 'a t -> 'a list t
    val list_size : int t -> 'a t -> 'a list t
    val string : ?gen:char t -> string t
    val small_string : ?gen:char t -> string t
    ...
  end
  ...
end
```

<!--
You can [read the documentation][qcheckdoc] of those and many others.
-->

你可以[阅读这些以及其他许多函数的文档][qcheckdoc]。

[qcheckdoc]: https://c-cube.github.io/qcheck/0.17/qcheck-core/QCheck/Gen/index.html

<!--
**Properties.** It's tempting to think that QCheck would enable us to test a
function by generating many pseudorandom inputs to the function, running the
function on them, then checking that the outputs are correct. But there's
immediately a problem: how can QCheck know what the correct output is for each
of those inputs? Since they're randomly generated, the test engineer can't
hardcode the right outputs.
-->

**属性** 人们很容易认为 QCheck 可以通过为函数生成大量伪随机输入、在这些输入上运行
函数，然后检查输出是否正确来测试函数。但这里立刻出现了一个问题：QCheck 如何知道每个
输入对应的正确输出是什么呢？因为它们是随机生成的，测试工程师无法硬编码正确的输出。

<!--
So instead, QCheck allows us to check whether a *property* of each output holds.
A property is a function of type `t -> bool`, for some type `t`, that tells us
whether the value of type `t` exhibits some desired characteristic. Here, for
example, are two properties; one that determines whether an integer is
even, and another that determines whether a list is sorted in non-decreasing
order according to the built-in `<=` operator:
-->

因此，QCheck 允许我们转而检查每个输出的某个【属性|Property】是否成立。对于某个类型
`t`，属性是一个类型为 `t -> bool` 的函数，它告诉我们类型为 `t` 的值是否展现出某种
期望的特征。例如，下面是两个属性：一个确定整数是否为偶数，另一个确定列表是否根据
内置的 `<=` 运算符按非递减顺序排序：

```{code-cell} ocaml
let is_even n = n mod 2 = 0

let rec is_sorted = function
  | [] -> true
  | [_] -> true
  | h1 :: (h2 :: t as t') -> h1 <= h2 && is_sorted t'
```

<!--
**Arbitraries.** The way we present to QCheck the outputs to be checked is with
a value of type `'a QCheck.arbitrary`. This type represents an "arbitrary" value
of type `'a`&mdash;that is, it has been pseudorandomly chosen as a value that we
want to check, and more specifically, to check whether it satisfies a property.
-->

**Arbitrary** 我们向 QCheck 呈现待检查输出的方式是使用类型为 `'a QCheck.arbitrary`
的值。该类型表示类型为 `'a` 的「任意」值——也就是说，它是被伪随机选中以供我们检查的
值，更具体地说，是检查它是否满足某个属性。

<!--
We can create *arbitraries* out of generators using the function
`QCheck.make : 'a QCheck.Gen.t -> 'a QCheck.arbitrary`. (Actually that function
takes some optional arguments that we elide here.) This isn't actually the
normal way to create arbitraries, but it's a simple way that will help us
understand them; we'll get to the normal way in a little while. For example, the
following expression represents an arbitrary integer:
-->

我们可以使用函数 `QCheck.make : 'a QCheck.Gen.t -> 'a QCheck.arbitrary` 从生成器
创建【任意值对象|Arbitrary】。（实际上，该函数还接受一些我们在此省略的可选参数。）
这实际上并不是创建 arbitrary 的常规方式，但它是一种有助于我们理解它们的简单方式；
我们稍后会介绍常规方式。例如，下面的表达式表示一个任意整数：

```{code-cell} ocaml
:tags: ["hide-output"]
QCheck.make QCheck.Gen.int
```

<!--
## Testing Properties
-->

## 测试属性

<!--
To construct a QCheck test, we create an arbitrary and a property, and pass them
to `QCheck.Test.make`, whose type can be simplified to:
-->

要构造一个 QCheck 测试，我们创建一个 arbitrary 和一个属性，并将它们传递给
`QCheck.Test.make`，其类型可以简化为：

```ocaml
QCheck.Test.make : 'a QCheck.arbitrary -> ('a -> bool) -> QCheck.Test.t
```

<!--
In reality, that function also takes several optional arguments that we elide
here. The test will generate some number of arbitraries and check whether the
property holds of each of them. For example, the following code creates a QCheck
test that checks whether an arbitrary integer is even:
-->

实际上，该函数还接受几个我们在此省略的可选参数。测试将生成一定数量的 arbitrary，
并检查属性对其中每一个是否成立。例如，下面的代码创建了一个 QCheck 测试，用于检查
任意整数是否为偶数：

```{code-cell} ocaml
let t = QCheck.Test.make (QCheck.make QCheck.Gen.int) is_even
```

<!--
If we want to change the number of arbitraries that are checked, we can
pass an optional integer argument `~count` to `QCheck.Test.make`.
-->

如果我们想改变被检查的 arbitrary 的数量，可以向 `QCheck.Test.make` 传递一个可选
整数参数 `~count`。

<!--
We can run that test with `QCheck_runner.run_tests : QCheck.Test.t list -> int`.
(Once more, that function takes some optional arguments that we elide here.) The
integer it returns is 0 if all the tests in the list pass, and 1 otherwise. For
the test above, running it will output 1 with high probability, because it will
generate at least one odd integer.
-->

我们可以使用 `QCheck_runner.run_tests : QCheck.Test.t list -> int` 运行该测试。
（同样，该函数接受一些我们在此省略的可选参数。）如果列表中的所有测试都通过，它返回
的整数为 0，否则为 1。对于上面的测试，运行它很有可能会输出 1，因为它至少会生成
一个奇数。

```{code-cell} ocaml
QCheck_runner.run_tests [t]
```

<!--
Unfortunately, that output isn't very informative; it doesn't tell us what
particular values failed to satisfy the property! We'll fix that problem in a
little while.
-->

不幸的是，该输出并没有提供太多信息；它没有告诉我们是哪些具体的值未能满足该属性！
我们稍后会解决这个问题。

<!--
If you want to make an OCaml program that runs QCheck tests and prints the
results, there is a function `QCheck_runner.run_tests_main` that works much like
`OUnit2.run_test_tt_main`: just invoke it as the final expression in a test
file. For example:
-->

如果你想编写一个运行 QCheck 测试并打印结果的 OCaml 程序，有一个函数
`QCheck_runner.run_tests_main`，它的工作方式非常像 `OUnit2.run_test_tt_main`：只需
将其作为测试文件中的最后一个表达式调用即可。例如：

```ocaml
let tests = (* code that constructs a [QCheck.Test.t list] *)
let _ = QCheck_runner.run_tests_main tests
```

<!--
To compile QCheck code, just add the `qcheck` library to your `dune` file:
-->

要编译 QCheck 代码，只需将 `qcheck` 库添加到你的 `dune` 文件中：

```console
(executable
 ...
 (libraries ... qcheck))
```

<!--
QCheck tests can be converted to OUnit tests and included in the usual kind of
OUnit test suite we've been writing all along. The function that does this is:
-->

QCheck 测试可以转换为 OUnit 测试，并包含在我们一直编写的那种常规 OUnit 测试套件中。
执行此操作的函数是：

```{code-cell} ocaml
QCheck_runner.to_ounit2_test
```

<!--
## Informative Output from QCheck
-->

## 来自 QCheck 的信息丰富的输出

<!--
We noted above that the output of QCheck so far has told us only *whether* some
arbitraries satisfied a property, but not *which* arbitraries failed to satisfy
it. Let's fix that problem.
-->

我们上面注意到，到目前为止 QCheck 的输出只告诉了我们某些 arbitrary **是否**满足
某个属性，而没有告诉我们**哪些** arbitrary 未能满足它。让我们来解决这个问题。

<!--
The issue is with how we constructed an arbitrary directly out of a generator.
An arbitrary is properly more than just a generator. The QCheck library needs to
know how to print values of the generator, and a few other things as well. You
can see that in the definition of `'a QCheck.arbitrary`:
-->

问题出在我们直接从生成器构造 arbitrary 的方式上。一个 arbitrary 实际上不仅仅是一
个生成器。QCheck 库需要知道如何打印生成器的值，以及其他一些事情。你可以在
`'a QCheck.arbitrary` 的定义中看到这一点：

```{code-cell} ocaml
#show QCheck.arbitrary;;
```

<!--
In addition to the generator field `gen`, there is a field containing an
optional function to print values from the generator, and a few other optional
fields as well. Luckily, we don't usually have to find a way to complete those
fields ourselves; the `QCheck` module provides many arbitraries that correspond
to the generators found in `QCheck.Gen`:
-->

除了生成器字段 `gen` 之外，还有一个包含用于打印生成器值的可选函数的字段，以及其他
几个可选字段。幸运的是，我们通常不必自己想办法填写这些字段；`QCheck` 模块提供了
许多与 `QCheck.Gen` 中的生成器相对应的 arbitrary：

```ocaml
module QCheck :
  sig
    ...
  val int : int arbitrary
  val small_int : int arbitrary
  val int_range : int -> int -> int arbitrary
  val list : 'a arbitrary -> 'a list arbitrary
  val list_of_size : int Gen.t -> 'a arbitrary -> 'a list arbitrary
  val string : string arbitrary
  val small_string : string arbitrary
    ...
  end
```

<!--
Using those arbitraries, we can get improved error messages:
-->

使用这些 arbitrary，我们可以得到更好的错误消息：

```{code-cell} ocaml
let t = QCheck.Test.make ~name:"my_test" QCheck.int is_even;;
QCheck_runner.run_tests [t];;
```

<!--
The output tells us the `my_test` failed, and shows us the input that
caused the failure.
-->

输出告诉我们 `my_test` 失败了，并向我们展示了导致失败的输入。

<!--
## Testing Functions with QCheck
-->

## 使用 QCheck 测试函数

<!--
The final piece of the QCheck puzzle is to use a randomly generated input to
test whether a function's output satisfies some property. For example, here is a
QCheck test to see whether the output of `double` is correct:
-->

QCheck 拼图的最后一块是使用随机生成的输入来测试函数的输出是否满足某个属性。例如，
下面是一个用来检查 `double` 的输出是否正确的 QCheck 测试：

```{code-cell} ocaml
let double x = 2 * x;;
let double_check x = double x = x + x;;
let t = QCheck.Test.make ~count:1000 QCheck.int double_check;;
QCheck_runner.run_tests [t];;
```

<!--
Above, `double` is the function we are testing. The property we're testing
`double_check`, is that `double x` is always `x + x`. We do that by having
QCheck create 1000 arbitrary integers and test that the property holds of each
of them.
-->

在上面，`double` 是我们正在测试的函数。我们测试的属性 `double_check` 是 `double x`
始终等于 `x + x`。我们通过让 QCheck 创建 1000 个任意整数，并测试该属性对其中每一个
是否都成立来实现这一点。

<!--
Here are a couple more examples, drawn from QCheck's own documentation.  The
first checks that `List.rev` is an *involution*, meaning that applying it
twice brings you back to the original list.  That is a property that should
hold of a correct implementation of list reversal.
-->

这里还有另外几个来自 QCheck 官方文档的示例。第一个示例检查 `List.rev` 是否是一个
【对合|Involution】，这意味着将它应用两次会回到原来的列表。这是列表反转的正确实现
应该满足的属性。

```{code-cell} ocaml
let rev_involutive lst = List.(lst |> rev |> rev = lst);;
let t = QCheck.(Test.make ~count:1000 (list int) rev_involutive);;
QCheck_runner.run_tests [t];;
```

<!--
Indeed, running 1000 random tests reveals that none of them fails. The `int`
generator used above generates integers uniformly over the entire range of OCaml
integers. The `list` generator creates lists whose elements are individual
generated by `int`. According to the documentation of `list`, the length of each
list is randomly generated by another generator `nat`, which generates "small
natural numbers." What does that mean? It isn't specified. But if we read the
[current source code][src-nat], we see that those are integers from 0 to 10,000,
and biased toward being smaller numbers in that range.
-->

确实，运行 1000 次随机测试显示它们没有一个失败。上面使用的 `int` 生成器在 OCaml
整数的整个范围内均匀生成整数。`list` 生成器创建的列表，其元素由 `int` 逐个生成。
根据 `list` 的文档，每个列表的长度由另一个生成器 `nat` 随机生成，它生成「小的自然数」。
那是什么意思？它没有被明确说明。但如果我们阅读[当前源代码][src-nat]，可以看到这些是
0 到 10,000 之间的整数，并且偏向于该范围内较小的数字。

[src-nat]: https://github.com/c-cube/qcheck/blob/18247cf40af4272f7a2f93e273724b962db61b01/src/core/QCheck2.ml#L276

<!--
The second example checks that all lists are sorted.  Of course, not all lists
*are* sorted!  So we should expect this test to fail.
-->

第二个示例检查是否所有列表都已排序。当然，并非所有列表**都**已排序！所以我们应该
预期这个测试会失败。

```{code-cell} ocaml
let is_sorted lst = lst = List.sort Stdlib.compare lst;;
let t = QCheck.(Test.make ~count:1000 (list small_nat) is_sorted);;
QCheck_runner.run_tests [t];;
```

<!--
The output shows an example of a list that is not sorted, hence violates the
property. Generator `small_nat` is like `nat` but ranges from 0 to 100.
-->

输出展示了一个未排序因而违反该属性的列表的示例。生成器 `small_nat` 与 `nat` 类似，
但范围是 0 到 100。
