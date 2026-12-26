<!--
# Modular Programming
-->

# 模块化编程

{{ video_embed | replace("%%VID%%", "PRvrkOy1ihY")}}

<!--
When a program is small enough, we can keep all of the details of the program in
our heads at once. But real-world applications can be many order of magnitude
larger than those we write in college classes. They are simply too large and
complex to hold all their details in our heads. They are also written by many
programmers. To build large software systems requires techniques we haven't
talked about so far.
-->

当程序足够小时，我们可以一次性在脑海中记住程序的所有细节。
但现实世界中的应用程序可能比我们在大学课堂上编写的程序大上好几个数量级。
它们实在太过庞大和复杂，无法把所有细节都装在脑子里，而且通常由众多程序员共同编写。
要构建大型软件系统，需要我们迄今为止尚未讨论过的技术。

<!--
One key solution to managing complexity of large software is *modular
programming*: the code is composed of many different code modules that are
developed separately. This allows different developers to take on discrete
pieces of the system and design and implement them without having to understand
all the rest. But to build large programs out of modules effectively, we need to
be able to write modules that we can convince ourselves are correct *in
isolation* from the rest of the program. Rather than have to think about every
other part of the program when developing a code module, we need to be able to
use *local reasoning*: that is, reasoning about just the module and the contract
it needs to satisfy with respect to the rest of the program. If everyone has
done their job, separately developed code modules can be plugged together to
form a working program without every developer needing to understand everything
done by every other developer in the team. This is the key idea of modular
programming.
-->

管理大型软件复杂性的一个关键解决方案是【模块化编程|Modular Programming】：
代码由许多独立开发的不同代码【模块|Module】组成。
这使得不同的开发者可以各自负责系统中独立的部分，进行设计和实现，
而无需理解其余所有部分。但为了有效地用模块构建大型程序，
我们需要能够编写出可以**孤立于**程序其余部分来确信其正确性的模块。
在开发一个代码模块时，我们不必考虑程序的每一个其他部分，
而是需要能够使用【局部推理|Local Reasoning】：
也就是只推理该模块本身，以及它相对于程序其余部分需要满足的契约。
如果每个人都做好了自己的工作，
独立开发的代码模块就可以组合在一起形成一个正常工作的程序，
而无需每位开发者都理解团队中其他开发者所做的一切。这就是模块化编程的核心思想。

<!--
Therefore, to build large programs that work, we must use *abstraction* to make
it manageable to think about the program. Abstraction is simply the removal of
detail. A well-written program has the property that we can think about its
components (such as functions) abstractly, without concerning ourselves with all
the details of how those components are implemented.
-->

因此，为了构建能够正常工作的大型程序，
我们必须使用【抽象|Abstraction】来使思考程序变得可控。抽象就是去除细节。
一个编写良好的程序具有这样的特性：我们可以抽象地思考其组件（例如函数），
而无需关心这些组件具体是如何实现的全部细节。

<!--
Modules are abstracted by giving *specifications* of what they are supposed to
do. A good module specification is clear, understandable, and gives just enough
information about what the module does for clients to successfully use it. This
abstraction makes the programmer's job much easier; it is helpful even when
there is only one programmer working on a moderately large program, and it is
crucial when there is more than one programmer.
-->

模块通过给出关于其预期功能的【规约|Specification】来进行抽象。
一个好的模块规约清晰易懂，
并且恰到好处地提供足够的信息说明模块的功能，使调用方能够成功使用它。
这种抽象让程序员的工作轻松得多；
即使只有一名程序员在开发一个中等规模的程序，它也很有帮助；
而当有不止一名程序员时，它更是至关重要。

<!--
Industrial-strength languages contain mechanisms that support modular
programming. In general (i.e., across programming languages), a module
specification is known as an *interface*, which provides information to clients
about the module's functionality while hiding the *implementation*.
Object-oriented languages support modular programming with *classes*. The Java
`interface` construct is one example of a mechanism for specifying the interface
to a class. A Java `interface` informs clients of the available functionality in
any class that implements it without revealing the details of the
implementation. But even just the public methods of a class constitute an
interface in the more general sense&mdash;an abstract description of what the
module can do.
-->

工业级语言都包含支持模块化编程的机制。一般而言（即跨越各种编程语言），
模块规约被称为【接口|Interface】，它在隐藏【实现|Implementation】的同时，
向调用方提供关于模块功能的信息。面向对象语言通过【类|Class】支持模块化编程。
Java 的 `interface` 结构就是为类指定接口的机制之一。
Java 的 `interface` 向调用方告知实现该接口的任何类所提供的可用功能，
而不暴露实现细节。但即便只是一个类的公共方法，
在更广泛的意义上也构成了一个接口——即对模块能够做什么的抽象描述。

<!--
Developers working with a module take on distinct roles. Most developers are
usually *clients* of the module who understand the interface but do not need to
understand the implementation of the module. A developer who works on the module
implementation is naturally called an *implementer*. The module interface is a
*contract* between the client and the implementer, defining the responsibilities
of both. Contracts are very important because they help us to isolate the source
of the problem when something goes wrong&mdash;and to know who to blame!
-->

使用模块的开发者扮演着不同的角色。大多数开发者通常是模块的【客户端|Client】，
他们理解接口，但不需要理解模块的实现。
而负责编写模块实现的开发者自然被称为【实现者|Implementer】。
模块接口是客户端与实现者之间的【契约|Contract】，定义了双方的职责。
契约非常重要，因为当出现问题时，它们帮助我们定位问题的根源——并明确责任归属！

<!--
It is good practice to involve both clients and implementers in the design of a
module's interface. Interfaces designed solely by one or the other can be
seriously deficient. Each side will have its own view of what the final product
should look like, and these may not align! So mutual agreement on the contract
is essential. It is also important to think hard about global module structure
and interfaces *early*, because changing an interface becomes more and more
difficult as the development proceeds and more of the code comes to depend on
it.
-->

让客户端和实现者共同参与模块接口的设计是一种良好的实践。
仅由其中一方设计的接口可能会存在严重缺陷。
每一方对最终产品应该是什么样子都有自己的看法，而这些看法可能并不一致！
因此，就契约达成共识至关重要。同样重要的是，
要**尽早**深入思考全局模块结构和接口，因为随着开发的推进，
越来越多的代码会依赖于接口，修改接口会变得越来越困难。

<!--
Modules should be used only through their declared interfaces, which the
language should help to enforce. This is true even when the client and the
implementer are the same person. Modules decouple the system design and
implementation problem into separate tasks that can be carried out largely
independently. When a module is used only through its interface, the implementer
has the flexibility to change the module as long as the module still satisfies
its interface.
-->

模块应当仅通过其声明的接口来使用，而编程语言应当帮助强制执行这一点。
即使客户端和实现者是同一个人也是如此。
模块将系统设计和实现问题解耦为可以很大程度上独立进行的单独任务。
当一个模块仅通过其接口被使用时，只要模块仍然满足其接口，
实现者就可以灵活地修改模块内部实现。
