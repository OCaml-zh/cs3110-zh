<!--
# Summary
-->

# 总结

<!--
Mutable data types make programs harder to reason about. For example, before
refs, we didn't have to worry about aliasing in OCaml. But mutability does have
its uses. I/O is fundamentally about mutation. And some data structures (like
arrays and hash tables) cannot be implemented as efficiently without mutability.
-->

可变数据类型使程序更难推理。例如，在引入引用之前，我们不必担心 OCaml 中的别名问题。但可变性确实有其用途。I/O 本质上关乎变化。而且某些数据结构（如数组和哈希表）如果没有可变性就无法同样高效地实现。

<!--
Mutability thus offers great power, but with great power comes great
responsibility. Try not to abuse your new-found power!
-->

因此，可变性提供了强大的力量，但能力越大，责任越大。尽量不要滥用你新获得的力量！

<!--
## Terms and Concepts
-->

## 术语和概念

<!--
* address
* alias
* array
* assignment
* dereference
* deterministic
* immutable
* index
* loop
* memory safety
* mutable
* mutable field
* nondeterministic
* physical equality
* pointer
* pure
* ref
* ref cell
* reference
* sequencing
* structural equality
-->

| 中文 | 英语 |
| ---- | ---- |
| 地址 | Address |
| 别名 | Alias |
| 数组 | Array |
| 赋值 | Assignment |
| 解引用 | Dereference |
| 确定性的 | Deterministic |
| 不可变 | Immutable |
| 索引 | Index |
| 循环 | Loop |
| 内存安全 | Memory Safety |
| 可变 | Mutable |
| 可变字段 | Mutable Field |
| 非确定性的 | Nondeterministic |
| 物理相等性 | Physical Equality |
| 指针 | Pointer |
| 纯 | Pure |
| 引用 | Ref |
| 引用单元 | Ref Cell |
| 引用 | Reference |
| 顺序执行 | Sequencing |
| 结构相等性 | Structural Equality |

<!--
## Further Reading
-->

## 延伸阅读

<!--
* *Introduction to Objective Caml*, chapters 7 and 8.

* *OCaml from the Very Beginning*, chapter 13.

* *Real World OCaml*, chapters 8.
-->

* *Introduction to Objective Caml*，第 7 章和第 8 章。
* *OCaml from the Very Beginning*，第 13 章。
* *Real World OCaml*，第 8 章。
