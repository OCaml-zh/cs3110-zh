<!--
# Specifications
-->

# 规约

{{ video_embed | replace("%%VID%%", "ehe96Xnkjys")}}

<!--
A *specification* is a contract between a *client* of some unit of code and the
*implementer* of that code. The most common place we find specifications is as
comments in the interface (`.mli`) files for a module. There, the implementer of
the module spells out what the client may and may not assume about the module's
behavior. This contract makes it clear who to blame if something goes wrong: Did
the client misuse the module? Or did the implementer fail to deliver the
promised functionality?
-->

【规约|Specification】是某段代码的【客户端|Client】与该代码的【实现者|Implementer】
之间的一份契约。我们最常见到规约的地方是模块接口（`.mli`）文件中的注释。在那里，模块
的实现者详细说明了客户端可以和不可以对模块行为做出哪些假设。这份契约明确了如果出现
问题该怪谁：是客户端误用了模块？还是实现者未能提供所承诺的功能？

<!--
Specifications usually involve preconditions and postconditions. The
preconditions inform what the client must guarantee about inputs they pass in,
and what the implementer may assume about those inputs. The postconditions
inform what the client may assume about outputs they receive, and what the
implementer must guarantee about those outputs.
-->

规约通常包含前置条件和后置条件。前置条件说明客户端必须对其传入的输入保证什么，以及
实现者可以对这些输入假设什么。后置条件说明客户端可以对其接收的输出假设什么，以及
实现者必须对这些输出保证什么。

<!--
An implementation *satisfies* a specification if it provides the behavior
described by the specification. There may be many possible implementations of a
given specification that are feasible. The client may not assume anything about
which of those implementations is actually provided. The implementer, on the
other hand, gets to provide one of their choice.
-->

如果一个实现提供了规约所描述的行为，那么就说它【满足|Satisfies】该规约。对于给定的
规约，可能存在许多可行的实现。客户端不能假设实际提供的是其中的哪一种实现。另一方面，
实现者可以自由选择提供其中的一种。

<!--
Clear specifications serve many important functions in software development
teams. One important one is when something goes wrong, everyone can agree on
whose job it is to fix the problem: either the implementer has not met the
specification and needs to fix the implementation, or the client has written
code that assumes something not guaranteed by the spec, and therefore needs to
fix the using code. Or, perhaps the spec is wrong, and then the client and
implementer need to decide on a new spec. This ability to decide whose problem a
bug is prevents problems from slipping through the cracks.
-->

清晰的规约在软件开发团队中起着许多重要作用。其中一个重要作用是，当出现问题时，每个
人都能就应该由谁来修复问题达成一致：要么是实现者没有满足规约，需要修复实现；要么是
客户端编写的代码假设了规约未保证的内容，因此需要修复调用代码；或者，也许是规约本身
有误，那么客户端和实现者就需要共同决定一个新的规约。这种判定 bug 归谁负责的能力，
可以防止问题被遗漏。

<!--
**Writing Specifications.** Good specifications have to balance two conflicting
goals; they must be
-->

**编写规约** 优秀的规约必须平衡两个相互冲突的目标；它们必须：

<!--
* sufficiently restrictive, ruling out implementations that would be useless
  to clients, as well as
-->

* 足够严格，排除掉对客户端无用的实现，以及

<!--
* sufficiently general, not ruling out implementations that would be useful
  to clients.
-->

* 足够通用，不排除对客户端有用的实现。

<!--
Some common mistakes include not stating enough in preconditions, failing to
identify when exceptions will be thrown, failing to specify behavior at boundary
cases, writing operational specifications instead of definitional and stating
too much in postconditions.
-->

一些常见的错误包括：在前置条件中说明不足、未能指出何时会抛出异常、未能指定边界情况
下的行为、编写操作性规约而非定义性规约，以及在后置条件中说明过多。

<!--
Writing good specifications is hard because the language and compiler do nothing
to check the correctness of a specification: there's no type system for them, no
warnings, etc. (Though there is ongoing research on how to improve
specifications and the writing of them.) The specifications you write will be
read by other people, and with that reading can come misunderstanding. Reading
specifications requires close attention to detail.
-->

编写优秀的规约很难，因为语言和编译器不会做任何事情来检查规约的正确性：它们没有类型
系统，没有警告，等等。（尽管目前有关于如何改进规约及其编写的研究。）你写的规约将被
其他人阅读，而阅读可能会带来误解。阅读规约需要密切关注细节。

<!--
Specifications should be written quite early. As soon as a design decision is
made, document it in a specification. Specifications should continue to be
updated throughout implementation. A specification becomes obsolete only when
the code it specifies becomes obsolete and is removed from the code base.
-->

规约应该尽早编写。一旦做出设计决策，就立即将其记录在规约中。在整个实现过程中，规约
应该持续更新。只有当它所规约的代码过时并从代码库中移除时，规约才会过时。

<!--
**Abstraction by Specification.** Abstraction enables modular programming by
hiding the details of implementations. Specifications are a part of that kind of
abstraction: they reveal certain information about the behavior of a module
without disclosing all the details of the module's implementation.
-->

**通过规约实现抽象** 抽象通过隐藏实现细节来实现模块化编程。规约是这类抽象的一
部分：它们揭示了有关模块行为的某些信息，而不透露模块实现的所有细节。

<!--
*Locality* is one of the benefits of abstraction by specification. A module can
be understood without needing to examine its implementation. This locality is
critical in implementing large programs, and even in implementing smaller
programs in teams. No one person can keep the entire system in their head at a
time.
-->

【局部性|Locality】是通过规约实现抽象的好处之一。一个模块无需检查其实现即可被理解。
这种局部性在实现大型程序时至关重要，甚至在团队中实现较小的程序时也是如此。没有哪个人
能同时把整个系统都装在脑子里。

<!--
*Modifiability* is another benefit. Modules can be reimplemented without
changing the implementation of other modules or functions. Software libraries
depend upon this to improve their functionality without forcing all their
clients to rewrite code every time the library is upgraded. Modifiability also
enables performance enhancements: we can write simple, slow implementations
first, then improve bottlenecks as necessary.
-->

【可修改性|Modifiability】是另一个好处。模块可以在不改变其他模块或函数实现的情况下
重新实现。软件库依赖于这一点来改进其功能，而不必在每次升级库时强迫所有客户端重写
代码。可修改性还支持性能优化：我们可以先编写简单、缓慢的实现，然后再根据需要改进
瓶颈。

<!--
The client should not assume more about the implementation than is given in the
spec because that allows the implementation to change. The specification forms
an *abstraction barrier* that protects the implementer from the client and vice
versa. Making assumptions about the implementation that are not guaranteed by
the specification is known as *violating the abstraction barrier*. The
abstraction barrier enforces local reasoning. Further, it promotes *loose
coupling* between different code modules. If one module changes, other modules
are less likely to have to change to match.
-->

客户端不应假设比规约中给出的更多的关于实现的信息，因为这样才允许实现发生改变。规约
形成了一个【抽象屏障|Abstraction Barrier】，保护实现者免受客户端影响，反之亦然。对
规约未保证的实现内容做出假设，被称为【破坏抽象屏障|Violating the Abstraction Barrier】。
抽象屏障强制执行局部推理。此外，它还促进了不同代码模块之间的【松耦合|Loose Coupling】。
如果一个模块发生改变，其他模块不太可能需要随之更改。
