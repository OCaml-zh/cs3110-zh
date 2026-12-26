<!--
# Correctness
-->

# 正确性

<!--
When we write code, we always hope that we get it right. We *hope* that our code
is correct. But how can we *know* it's correct? In this chapter, we'll study
three possible answers: documentation, testing, and proof.
-->

当我们编写代码时，我们总是希望自己写对了。我们**希望**代码是正确的。但是我们如何
**知道**它是正确的呢？在本章中，我们将研究三个可能的答案：文档、测试和证明。

<!--
Let's be honest: we all at one time or another have thought that documentation
or testing was a boring, tedious, and altogether postponable task. But with
maturity programmers come to realize that both are essential to writing correct
code.  Both get at the *truth* of what code really does.
-->

老实说：我们都曾在不同时期觉得写文档或测试是一项无聊、繁琐、完全可以推迟的任务。
但随着经验的积累，程序员会逐渐意识到这两者对于编写正确代码都是必不可少的。它们都
触及了代码实际行为的**真相**。

<!--
**Documentation** is the ground truth of what a programmer intended, as opposed
to what they actually implemented. It communicates to other humans the ideas the
author had in their head. No small amount of the time (even in this book!), we
fail at communicating ideas as we intended. Maybe the failure occurs in the
code, or maybe in the documentation. But writing documentation forces us to
think a second (er, *hopefully* second) time about our intentions. The cognitive
task of explaining our ideas to other humans is certainly different than
explaining our ideas to the computer. That can expose failures in our thinking.
-->

【文档|Documentation】是程序员意图的客观事实，与他们实际实现的内容相对。它向其他人
传达作者脑海中的想法。在不少时候（甚至在本书中！），我们都未能如愿地传达想法。这种
失败可能发生在代码中，也可能发生在文档中。但是编写文档迫使我们再次（呃，**希望**是
第二次）思考我们的意图。向其他人解释我们的想法这一认知任务，显然不同于向计算机解释
我们的想法。这可以暴露出我们思维中的缺陷。

<!--
More importantly, documentation is a message in a time capsule. Imagine this:
someone far away and now unreachable has sent that message to you, the
programmer. You need that message to interpret the archeological evidence now in
front of you&mdash;i.e., the otherwise unintelligible source code you have
inherited. Your only hope is that the original author, long ago, had enough
empathy to commit their thoughts to the written word.
-->

更重要的是，文档是时间胶囊中的一条信息。想象一下：一个遥远而如今无法联系的人向作为
程序员的你发送了这条信息。你需要这条信息来解读眼前这份考古证据——也就是说，你继承的
那份否则难以理解的源代码。你唯一的希望是，很久以前的原作者有足够的同理心，把他的
想法记录成了文字。

<!--
And now imagine this: that author from the distant past? **What if they were
YOU?** It might be you from two weeks ago, two months ago, or two years ago.
Human memory is fleeting. If you've only been programming for a couple of years
yourself, this can be difficult to understand, but give it a generous try:
Someday, you're going to come back to the code you're writing today and have no
clue what it means. Your only hope is to leave yourself some breadcrumbs at the
time you write it. Otherwise, you'll be lost when you circle back.
-->

现在再想象一下：那个来自遥远过去的作者，**万一就是你自己呢？** 他可能是两周前的你、
两个月前的你，或者两年前的你。人类的记忆是短暂的。如果你自己只编程了几年，这可能
很难理解，但不妨试着设想一下：总有一天，你会回到今天写的代码前，却完全不知道它是
什么意思。你唯一的希望就是在写代码的时候给自己留下一些线索。否则，当你绕回来时就
会迷路。

<!--
**Testing** is the ground truth of what a program actually does, as opposed to
what the programmer intended. It provides evidence that the programmer got it
right. Good scientists demand evidence. That demand comes not out of arrogance
but humility. We human beings are so amazingly good at deluding ourselves.
(Consider the echo chamber of modern social media.) You can write a piece of
code that you *think* is right. But then you can write a test case that
*demonstrates* it's right. Then you can write ten more. The evidence
accumulates, and eventually it's enough to be convincing. Is it absolute? Of
course not. Maybe there's some test case you weren't clever enough to invent.
That's science: new ideas come along to challenge the old.
-->

【测试|Testing】是程序实际行为的客观事实，与程序员的意图相对。它提供了程序员写对了
的证据。优秀的科学家要求证据。这种要求并非出于傲慢，而是出于谦逊。我们人类太擅长
欺骗自己了。（想想现代社交媒体的回音室效应。）你可以写一段你**认为**正确的代码。
但随后你可以写一个测试用例来**证明**它是正确的。然后你可以再写十个。证据不断积累，
最终足以令人信服。这是绝对的吗？当然不是。也许有某个你不够聪明、没能想出来的测试
用例。这就是科学：新想法不断出现，挑战旧想法。

<!--
Even more importantly, testing is *repeatable* science. The ability to replicate
experiments is crucial to the truth they establish. By capturing tests as
automatically repeatable experiments as unit test suites, we can demonstrate to
ourselves and other, now and in the future, that our code is correct.
Furthermore, it ensures the code remains correct over time, even as changes are
made — whether by others or by ourselves.
-->

更重要的是，测试是**可重复的**科学。复制实验的能力对于它们所确立的真相至关重要。
通过将测试捕获为单元测试套件中可自动重复的实验，我们可以向自己和他人——无论是现在
还是未来——证明我们的代码是正确的。此外，它还能确保代码随着时间的推移保持正确，即使
代码发生了改动——无论是他人所为还是我们自己所为。

<!--
**The challenge** of documentation and testing is discipline. It's so tempting,
so easy, to care only about writing the code. "That's the fun part", right? But
it's like leaving out a third of the letter we intended to write. One part of
the letter is to the machine, regarding how to compute. But another part is to
other humans, about what we wanted to compute. And another part is to both
machines and humans, about what we really did manage to compute. Your job isn't
done until all three parts have been written.
-->

文档和测试的**挑战**在于自律。只关心写代码是如此诱人，如此轻松。「那才是有趣的
部分」，对吧？但这就像漏掉了我们打算写的那封信的三分之一。信的一部分是写给机器的，
关于如何计算。但另一部分是写给其他人的，关于我们想要计算什么。还有一部分是同时写给
机器和人类的，关于我们实际设法计算出了什么。在所有三部分都写完之前，你的工作还没有
完成。

<!--
If you're not yet convinced about the importance of documentation and testing,
no worries. You will be in the future, if you stick with the craft of
programming long enough. Meanwhile, let's proceed with learning about how to do
it better. In this chapter, we're going to learn about some successful (and
hopefully new-to-you) techniques for both.
-->

如果你还没有被说服相信文档和测试的重要性，不用担心。只要你在编程这门手艺上坚持得
足够久，将来你自然会明白的。与此同时，让我们继续学习如何把它们做得更好。在本章中，
我们将学习针对这两者的一些成功（而且希望这对你是新的）的技术。

<!--
Finally, beyond documentation and testing, there is mathematical **proof** of
correctness. Techniques from logic and discrete math can be used to formally
prove that a program is correct according to a specification. Such proofs aren't
necessarily easy&mdash;in fact they take even more human discipline and training
than documentation and testing do. But they can make sense to apply when
programs are used for safety critical tasks where human lives are on the line.
-->

最后，在文档和测试之外，还有正确性的数学【证明|Proof】。逻辑学和离散数学中的技术
可以用来形式化地证明程序根据某个规约是正确的。这样的证明未必容易——事实上，它们比
文档和测试需要更多的人类自律和训练。但当程序用于人命关天的安全关键任务时，应用它们
是非常有意义的。
