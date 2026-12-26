<!--
# Summary
-->

# 总结

<!--
Concurrent programming is challenging, which perhaps explains why there are so many different libraries and language features that support it.
Promises are elegant and useful both in functional and imperative programming.
But they are not the last word:
OCaml 5 recently added new mechanisms for parallelism and concurrency based on *domains* and threads.
You might find it interesting to read more about those in the OCaml manual.
-->

并发编程颇具挑战性，这或许解释了为什么有如此多不同的库和语言特性来支持它。期约在函数式和
命令式编程中都既优雅又有用。但它们并不是最终定论：OCaml 5 最近增加了基于【域|Domain】和
线程的并行与并发新机制。你可能会有兴趣在 OCaml 手册中阅读更多相关内容。

<!--
## Terms and Concepts
-->

## 术语和概念

| 中文 | 英语 |
| ---- | ---- |
| 异步 | Asynchronous |
| 绑定 | Bind |
| 阻塞 | Blocking |
| 回调 | Callback |
| 通道 | Channel |
| 计算 | Computations |
| 并发 | Concurrent |
| 并发组合 | Concurrent Composition |
| 协作式 | Cooperative |
| 确定性 | Deterministic |
| 效应 | Effects |
| 交错执行 | Interleaving |
| 延迟隐藏 | Latency Hiding |
| 左单位元 | Left Identity |
| Lwt 单子 | Lwt Monad |
| Maybe 单子 | Maybe Monad |
| 单子 | Monads |
| 单子律 | Monad Laws |
| 非阻塞 | Non-Blocking |
| 非确定性 | Nondeterministic |
| 并行 | Parallelism |
| 待定 | Pending |
| 抢占式 | Preemptive |
| 期约 | Promises |
| 竞态条件 | Race Conditions |
| 已拒绝 | Rejected |
| 解决循环 | Resolution Loop |
| 已解决 | Resolved |
| 解决器 | Resolver |
| 右单位元 | Right Identity |
| 顺序 | Sequential |
| 顺序组合 | Sequential Composition |
| 标准输入 | Standard Input |
| 标准输出 | Standard Output |
| 同步 | Synchronous |
| 线程 | Threads |
| Writer 单子 | Writer Monad |

<!--
## Further Reading
-->

## 延伸阅读

<!--
* *Real World OCaml*, chapter 16
-->

* *Real World OCaml* 第 16 章

<!--
* The [Lwt Manual](https://ocsigen.org/lwt/latest/manual/manual)
-->

* [Lwt 手册](https://ocsigen.org/lwt/latest/manual/manual)

<!--
* [OCaml 5 Manual, "Parallel Programming"](https://ocaml.org/manual/latest/parallelism.html)
-->

* [OCaml 5 手册，「并行编程」](https://ocaml.org/manual/latest/parallelism.html)
