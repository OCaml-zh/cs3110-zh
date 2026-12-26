<!--
# Example: Calculator
-->

# 示例：计算器

<!--
Let's start with a video guided tour of implementing an interpreter for a tiny
language: just a calculator, essentially, with addition and multiplication. The
point of this guided tour is not to go into great detail about any single piece
of it. Rather, the goal is to get a little familiarity with the OCaml tools and
techniques for lexing, parsing, and evaluation. They are all rather tightly
coupled, which makes it challenging to understand one piece without having a
high-level understanding of the whole. After we get that understanding from the
tour, we'll start over again in the next section (on parsing), and at that time
we'll dive into the details.
-->

让我们从一段视频导览开始，了解如何为一个极小的语言实现解释器：本质上它只是一个计算器，
支持加法和乘法。这段导览的重点不在于深入讲解其中的某一个具体部分，
而在于让大家对用于词法分析、语法分析和求值的 OCaml 工具与技术有一个初步熟悉。
这些部分彼此耦合得相当紧密，如果不先从高层理解整体流程，就很难单独看懂其中某一部分。
在通过这段导览建立整体认知后，我们将在下一节（语法分析）从头开始，届时再深入探讨各个细节。

{{ video_embed | replace("%%VID%%", "yySh6WLCn7A")}}

{{ video_embed | replace("%%VID%%", "bUJg1vEJXDc")}}

{{ video_embed | replace("%%VID%%", "VzefPP4769w")}}

{{ video_embed | replace("%%VID%%", "BPJQgWCHJyU")}}

{{ video_embed | replace("%%VID%%", "H6ctVn-DpP4")}}

{{ video_embed | replace("%%VID%%", "73c6fmcaJ0w")}}

{{ video_embed | replace("%%VID%%", "n5okhQHguU0")}}
