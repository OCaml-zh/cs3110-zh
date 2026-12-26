<!--
# Testing and Debugging
-->

# 测试与调试

{{ video_embed | replace("%%VID%%", "Rgo-T6gF9cA")}}

<!--
Correct programs behave as we intend them to behave. *Validation* is the process
of building our confidence in correct program behavior.
-->

正确的程序会按我们的意图运行。【确认|Validation】是建立我们对程序正确行为信心的
过程。

<!--
## Validation
-->

## 确认

<!--
There are many ways to increase that confidence. Social methods, formal methods,
and testing are three. The latter is our main focus, but let's first consider
the other two.
-->

有很多方法可以增强这种信心。社交方法、形式化方法和测试是其中的三种。后者是我们的
主要关注点，但让我们先看看另外两种。

<!--
**Social methods** involve developing programs with other people, relying on
their assistance to improve correctness. Some good techniques include the
following:
-->

【社交方法|Social Methods】涉及与他人一起开发程序，依靠他们的协助来提高正确性。一些
不错的技术包括以下几种：

<!--
- *Code walkthrough.* In the walkthrough approach, the programmer presents the
  documentation and code to a reviewing team, and the team gives comments. This
  is an informal process. The focus is on the code rather than the coder, so
  hurt feelings are easier to avoid. However, the team may not get as much
  assurance that the code is correct.
-->

- 【代码走查|Code Walkthrough】。在走查方法中，程序员向审查团队展示文档和代码，团队
  给出意见。这是一个非正式的过程。重点在于代码而非程序员，因此更容易避免伤害感情。
  然而，团队可能无法获得对代码正确性的足够保证。

<!--
- *Code inspection.* Here, the review team drives the code review process. Some,
  though not necessarily very much, team preparation beforehand is useful. They
  define goals for the review process and interact with the coder(s) to
  understand where there may be quality problems. Again, making the process as
  blameless as possible is important.
-->

- 【代码审查|Code Inspection】。在这里，审查团队主导代码评审过程。团队事先做一些
  （尽管不一定很多）准备是有用的。他们定义评审过程的目标，并与程序员互动以了解可能
  存在质量问题的地方。同样，尽可能让这个过程不带指责性非常重要。

<!--
- *Pair programming.* The most informal approach to code review is through pair
  programming, in which code is developed by a pair of engineers: the driver who
  writes the code, and the observer who watches. The role of the observer is to
  be a critic, to think about potential errors, and to help navigate larger
  design issues. It's usually better to have the observer be the engineer with
  the greater experience with the coding task at hand. The observer reviews the
  code, serving as the devil's advocate that the driver must convince. When the
  pair is developing specifications, the observer thinks about how to make specs
  clearer or shorter. Pair programming has other benefits. It is often more fun
  and educational to work with a partner, and it helps focus both partners on
  the task. If you are just starting to work with another programmer, pair
  programming is a good way to understand how your partner thinks and to
  establish common vocabulary. It is a good idea for partners to trade off
  roles, too.
-->

- 【结对编程|Pair Programming】。代码评审最非正式的方法是结对编程，即代码由一对
  工程师共同开发：负责写代码的驾驶员，以及负责观察的观察者。观察者的角色是充当
  批评者，思考潜在的错误，并帮助把控更大的设计问题。通常最好让对当前编码任务经验更
  丰富的工程师担任观察者。观察者审查代码，充当驾驶员必须说服的反对者。当两人正在
  制定规约时，观察者会思考如何使规约更清晰或更简短。结对编程还有其他好处。与搭档
  合作通常更有趣、更有教育意义，并且有助于双方专注于任务。如果你刚开始与另一位
  程序员合作，结对编程是了解搭档思维方式并建立共同词汇的好方法。搭档之间轮换角色也
  是个好主意。

<!--
These social techniques for *code review* can be remarkably effective. In one
study conducted at IBM (Jones, 1991), code inspection found 65% of the known
coding errors and 25% of the known documentation errors, whereas testing found
only 20% of the coding errors and none of the documentation errors. The code
inspection process may be more effective than walkthroughs. One study (Fagan,
1976) found that code inspections resulted in code with 38% fewer failures,
compared to code walkthroughs.
-->

这些用于【代码评审|Code Review】的社交技术可能非常有效。在 IBM 进行的一项研究
（Jones, 1991）中，代码审查发现了 65% 的已知编码错误和 25% 的已知文档错误，而测试
仅发现了 20% 的编码错误，且未发现任何文档错误。代码审查过程可能比走查更有效。一项
研究（Fagan, 1976）发现，与代码走查相比，代码审查使代码的故障率降低了 38%。

<!--
Thorough code review can be expensive, however. Jones found that preparing for
code inspection took one hour per 150 lines of code, and the actual inspection
covered 75 lines of code per hour. Having up to three people on the inspection
team improves the quality of inspection; beyond that, more inspectors doesn't
seem to help. Spending a lot of time preparing for inspection did not seem to be
useful, either. Perhaps this is because much of the value of inspection lies in
the interaction with the coders.
-->

然而，彻底的代码评审可能代价高昂。Jones 发现，代码审查的准备时间约为每 150 行代码
一小时，而实际审查速度为每小时 75 行代码。审查团队最多有三个人可以提高审查质量；
超过这个人数，增加审查员似乎没有帮助。花大量时间准备审查似乎也没有用。也许这是因为
审查的大部分价值在于与程序员的互动。

<!--
**Formal methods** use the power of mathematics and logic to validate program
behavior. *Verification* uses the program code and its specifications to
construct a proof that the program behaves correctly on all possible inputs.
There are research tools available to help with program verification, often
based on automated theorem provers, as well as research languages that are
designed for program verification. Verification tends to be expensive and to
require thinking carefully about and deeply understanding the code to be
verified. So in practice, it tends to be applied to code that is important and
relatively short. Verification is particularly valuable for critical systems
where testing is less effective. Because their execution is not deterministic,
concurrent programs are hard to test, and sometimes subtle bugs can only be
found by attempting to verify the code formally. In fact, tools to help prove
programs correct have been getting increasingly effective and some large systems
have been fully verified, including compilers, processors and processor
emulators, and key pieces of operating systems.
-->

【形式化方法|Formal Methods】利用数学和逻辑的力量来确认程序行为。【验证|Verification】
使用程序代码及其规约来构造一个证明，以表明程序在所有可能的输入上都能正确运行。目前
有一些研究工具可以帮助进行程序验证，它们通常基于自动定理证明器，也有专门为程序验证
设计的研究语言。验证往往代价高昂，并且需要仔细思考和深入理解待验证的代码。因此，在
实践中，它往往被应用于重要且相对简短的代码。对于测试效果较差的关键系统，验证尤为
宝贵。由于并发程序的执行不是确定性的，它们很难测试，有时微妙的 bug 只有通过尝试
形式化验证代码才能发现。事实上，帮助证明程序正确的工具已经变得越来越有效，一些大型
系统已经得到了完全验证，包括编译器、处理器和处理器模拟器，以及操作系统的关键部分。

<!--
**Testing** involves actually executing the program on sample inputs to see
whether the behavior is as expected. By comparing the actual results of the
program with the expected results, we find out whether the program really works
on the particular inputs we try it on. Testing can never provide the absolute
guarantees that formal methods do, but it is significantly easier and cheaper to
do. It is also the validation methodology with which you are probably most
familiar. Testing is a good, cost-effective way of building confidence in
correct program behavior.
-->

【测试|Testing】涉及在样本输入上实际执行程序，以查看其行为是否符合预期。通过将程序
的实际结果与预期结果进行比较，我们可以发现程序在我们尝试的特定输入上是否真的有效。
测试永远无法提供像形式化方法那样的绝对保证，但它的执行要容易得多，成本也低得多。它
也可能是你最熟悉的确认方法。测试是一种良好且具有成本效益的方式，可用于建立对程序
正确行为的信心。

<!--
## Debugging
-->

## 调试

{{ video_embed | replace("%%VID%%", "zF3updL6EkM")}}

<!--
When testing reveals an error, we usually say that the program is "buggy". But
the word "bug" suggests something that wandered into a program. Better
terminology would be that there are
-->

当测试发现错误时，我们通常说程序「有 bug」。但「bug」这个词暗示着有什么东西溜进了
程序里。更好的术语是：

<!--
* *faults*, which are the result of human errors in software systems, and
-->

* 【缺陷|Fault】，它是软件系统中人为错误的结果，以及

<!--
* *failures*, which are violations of requirements.
-->

* 【失效|Failure】，它是对需求的违背。

<!--
Some faults might never appear to an end user of a system, but failures are
those faults that do. A fault might result because an implementation doesn't
match design, or a design doesn't match the requirements.
-->

有些缺陷可能永远不会出现在系统的最终用户面前，而失效正是那些实际显现出来的缺陷。
缺陷可能是由于实现与设计不匹配，或者设计与需求不匹配而导致的。

<!--
*Debugging* is the process of discovering and fixing faults. Testing clearly is
the "discovery" part, but fixing can be more complicated. Debugging can be a
task that takes even more time than an original implementation itself! So you
would do well to make it easy to debug your programs from the start. Write good
specifications for each function. Document the AF and RI for each data
abstraction. Keep modules small, and test them independently.
-->

【调试|Debugging】是发现和修复缺陷的过程。测试显然是「发现」部分，但修复可能更加
复杂。调试可能是一项比最初实现本身花费更多时间的任务！因此，你最好从一开始就让你的
程序易于调试。为每个函数编写良好的规约。为每个数据抽象记录 AF 和 RI。保持模块小巧，
并独立地测试它们。

{{ video_embed | replace("%%VID%%", "4dp6ODe4MH4")}}

<!--
Inevitably, though, you will discover faults in your programs. When you do,
approach them as a scientist by employing the *scientific method:*
-->

不过，你不可避免地会在程序中发现缺陷。当你发现时，像科学家一样使用
【科学方法|Scientific Method】来处理它们：

<!--
* evaluate the data that are available;
-->

* 评估可用的数据；

<!--
* formulate a hypothesis that might explain the data;
-->

* 提出一个可能解释这些数据的假设；

<!--
* design a repeatable experiment to test that hypothesis; and
-->

* 设计一个可重复的实验来检验该假设；以及

<!--
* use the result of that experiment to refine or refute your hypothesis.
-->

* 使用该实验的结果来改进或反驳你的假设。

<!--
Often the crux of this process is finding the simplest, smallest input that
triggers a fault. That's not usually the original input for which we discover a
fault. So some initial experimentation might be needed to find a *minimal test
case*.
-->

通常，这一过程的关键是找到触发缺陷的最简单、最小的输入。这通常不是我们最初发现缺陷
的那个输入。因此，可能需要进行一些初步实验来找到一个【最小测试用例|Minimal Test Case】。

<!--
Never be afraid to write additional code, even a lot of additional code, to help
you find faults. Functions like `to_string` or `format` can be invaluable in
understanding computations, so writing them up front before any faults are
detected is completely worthwhile.
-->

永远不要害怕编写额外的代码，甚至是大量的额外代码，来帮助你寻找缺陷。像 `to_string`
或 `format` 这样的函数在理解计算过程方面可能非常宝贵，因此在检测到任何缺陷之前就
提前编写它们是完全值得的。

<!--
When you do discover the source of a fault, be extra careful in fixing it. It is
tempting to slap a quick fix into the code and move on. This is quite dangerous.
Far too often, fixing a fault just introduces a new (and unknown) fault! If a
bug is difficult to find, it is often because the program logic is complex and
hard to reason about. Think carefully about why the fault could have been
introduced in the first place, and about how you might prevent similar faults
in the future.
-->

当你确实发现了缺陷的根源时，在修复它时要格外小心。在代码里随便打个快速补丁然后继续
前进是很诱人的。这非常危险。很多时候，修复一个缺陷只会引入一个新的（且未知的）缺陷！
如果一个 bug 很难找到，通常是因为程序逻辑复杂且难以推理。仔细思考缺陷最初为什么会
被引入，以及未来如何防止类似的缺陷。
