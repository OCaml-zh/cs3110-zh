<!--
# Mutability
-->

# 可变性

<!--
OCaml is not a *pure* language: it does admit side effects. We have seen that
already with I/O, especially printing. But up till now we have limited ourselves
to the subset of the language that is *immutable*: values could not change.
-->

OCaml 并非一门【纯|Pure】语言：它确实允许【副作用|Side Effects】。我们已经在 I/O（尤其是打印）中见过这一点。但到目前为止，我们一直将自己限制在语言中【不可变|Immutable】的子集内：值是不能改变的。

<!--
Mutability is neither good nor bad. It enables new functionality that we
couldn't implement (at least not easily) before, and it enables us to create
certain data structures that are asymptotically more efficient than their purely
functional analogues. But mutability does make code more difficult to reason
about, hence it is a source of many faults in code. One reason for that might be
that humans are not good at thinking about change. With immutable values, we're
guaranteed that any fact we might establish about them can never change. But
with mutable values, that's no longer true. "Change is hard," as they say.
-->

可变性无所谓好坏。它使我们能够实现以前无法实现（至少不易实现）的新功能，并让我们能够创建某些在渐近意义上比纯函数式对应物更高效的【数据结构|Data Structure】。但可变性确实使代码更难【推理|Reason About】，因此它是代码中许多错误的根源。其中一种原因可能是人类不擅长思考变化。对于不可变值，我们可以保证关于它们确立的任何事实都永远不会改变。但对于可变值，这不再成立。正如人们所说：「改变是困难的。」

<!--
In this short chapter we'll cover the few mutable features of OCaml we've
omitted so far, and we'll use them for some simple data structures. The real
win, though, will come in later chapters, where we put the features to more
advanced uses.
-->

在这一短章中，我们将介绍到目前为止所遗漏的 OCaml 中为数不多的可变特性，并将它们用于一些简单的数据结构。不过，真正的收获将在后面的章节中到来，届时我们会将这些特性用于更高级的用途。
