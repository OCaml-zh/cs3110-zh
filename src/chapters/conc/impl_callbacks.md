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
# Implementing Callbacks
-->

# 实现回调

<!--
When a callback is registered with a promise using `bind` or one of the other syntaxes, it is
added to a list of callbacks that is stored with the promise. Eventually, if
the promise is fulfilled, the Lwt *resolution loop* runs all the callbacks
registered with the promise. There is no guarantee about the execution order of
callbacks for a promise. In other words, the execution order is
nondeterministic. If the order matters, the programmer needs to use the
composition operators (such as `bind` and `join`) to enforce an ordering. If the
promise never becomes fulfilled (or is rejected), none of its callbacks will ever
be run.
-->

当使用 `bind` 或其他语法之一将回调注册到期约上时，它会被添加到与该期约一起存储的回调列表中。
最终，如果期约被兑现，Lwt 的【解决循环|Resolution Loop】会运行注册到该期约的所有回调。
对于同一个期约的回调，其执行顺序没有任何保证。换句话说，执行顺序是非确定性的。如果顺序很重要，
程序员需要使用组合运算符（如 `bind` 和 `join`）来强制规定顺序。如果期约永远不会被兑现
（或被拒绝），它的任何回调都永远不会运行。

```{note}
<!--
Lwt also supports registering functions that are run after a promise is rejected.
`Lwt.catch` and `try%lwt` are used for this purpose. They are counterparts
to `Lwt.bind` and `let%lwt`.
-->

Lwt 还支持注册在期约被拒绝后运行的函数。`Lwt.catch` 和 `try%lwt` 就是用于此目的的。它们是
`Lwt.bind` 和 `let%lwt` 的对应物。
```

<!--
Once again, it's important to keep track of where the concurrency really comes
from: the OS. There might be many asynchronous I/O operations occurring at the
OS level. But at the OCaml level, the resolution loop is sequential, meaning
that only one callback can ever be running at a time.
-->

再次强调，牢记并发性的真正来源很重要：操作系统。在操作系统层面可能同时发生许多异步 I/O
操作。但在 OCaml 层面，解决循环是顺序的，这意味着同一时刻永远只有一个回调在运行。

<!--
Finally, the resolution loop never attempts to interrupt a callback. So if one
callback goes into an infinite loop, no other callback will ever get to run.
That makes Lwt a cooperative concurrency mechanism, rather than a preemptive one.
-->

最后，解决循环从不尝试中断回调。因此，如果某个回调进入了无限循环，其他回调就永远没有机会运行。
这使得 Lwt 成为一种协作式并发机制，而非抢占式机制。

<!--
To better understand callback resolution, let's implement it ourselves. We'll
use the `Promise` data structure we developed earlier. To start, we add a bind
operator to the `Promise` signature.
-->

为了更好地理解回调的解决过程，让我们自己实现它。我们将使用之前构建的 `Promise` 数据结构。
首先，我们在 `Promise` 签名中添加一个 `bind` 运算符。

```ocaml
module type PROMISE = sig
  ...

  (** [bind p c] registers callback [c] with promise [p].
      When the promise is fulfilled, the callback will be run
      on the promises's contents.  If the promise is never
      fulfilled, the callback will never run. *)
  val bind : 'a promise -> ('a -> 'b promise) -> 'b promise
end
```

<!--
Next, let's re-develop the entire `Promise` structure.  We start
off just like before:
-->

接下来，让我们重新构建整个 `Promise` 结构。我们像之前一样开始：

```ocaml
module Promise : PROMISE = struct
  type 'a state = Pending | Fulfilled of 'a | Rejected of exn
  ...
```

<!--
But now to implement the representation type of promises, we use a record with
mutable fields. The first field is the state of the promise, and it corresponds
to the `ref` we used before. The second field is more interesting and is
discussed below.
-->

但现在为了实现期约的表示类型，我们使用一个带有可变字段的记录体。第一个字段是期约的状态，
它对应于我们之前使用的 `ref`。第二个字段更有趣，我们将在下面讨论。

```ocaml
  (** RI: the input may not be [Pending]. *)
  type 'a handler = 'a state -> unit

  (** RI: if [state <> Pending] then [handlers = []]. *)
  type 'a promise = {
    mutable state : 'a state;
    mutable handlers : 'a handler list
  }
```

<!--
A *handler* is a new abstraction: a function that takes a state.
The primary use for a handler will be to run callbacks.
It will be used to fulfill and reject promises when their state is
ready to switch away from pending. This is why we ask, via a representation
invariant, that the input state to a handler may not be pending.
-->

【处理程序|Handler】是一个新的抽象：一个接受状态作为参数的函数。处理程序的主要用途是
运行回调。当期约的状态准备从待定状态切换出去时，它将用于兑现和拒绝期约。这就是为什么我们通过
表示不变式要求处理程序的输入状态不能是待定的。

<!--
We require that only pending promises may have handlers waiting in their list.
Once the state becomes non-pending, i.e., either fulfilled or rejected,
the handlers associated with the promise will all be processed and
removed from the list.
This is why we say, as a representation invariant, that if the state is not pending,
then the handlers list must be empty.
-->

我们要求只有待定期约才可以在其列表中等待处理程序。一旦状态变为非待定（即已兑现或已拒绝），
与该期约关联的所有处理程序都会被处理并从列表中移除。这就是为什么我们作为表示不变式声明：
如果状态不是待定的，那么处理程序列表必须为空。

<!--
This helper function that enqueues a handler on a promise's handler list will be
helpful later:
-->

下面这个将处理程序加入期约处理程序列表的辅助函数稍后会很有用：

```ocaml
  let enqueue
      (handler : 'a state -> unit)
      (promise : 'a promise) : unit
    =
    promise.handlers <- handler :: promise.handlers
```

<!--
We continue to pun resolvers and promises internally:
-->

我们在内部继续让解决器和期约使用相同的类型：

```ocaml
  type 'a resolver = 'a promise
```

<!--
Because we changed the representation type from a `ref` to a record,
we have to update a few of the functions in trivial ways:
-->

因为我们将表示类型从 `ref` 改为了记录体，所以必须对几个函数做简单的更新：

```ocaml
  (** [write_once p s] changes the state of [p] to be [s].  If [p] and [s]
      are both pending, that has no effect.
      Raises: [Invalid_arg] if the state of [p] is not pending. *)
  let write_once p s =
    if p.state = Pending
    then p.state <- s
    else invalid_arg "cannot write twice"

  let make () =
    let p = {state = Pending; handlers = []} in
    (p, p)

  let return x =
    {state = Fulfilled x; handlers = []}

  let state p = p.state
```

<!--
Now we get to the trickier parts of the implementation.
-->

现在我们来到了实现中更棘手的部分。

<!--
The steps needed to reject a promise (with an exception) or fulfill a promise
(with a value) are quite similar, so we implement a helper function `resolve`.
This helper takes a resolver and a state, and it changes the state of the associated promise to
the given state.
We require that the state `st` that we are moving over to may not be the pending state.
We mutate the handlers list to be empty to ensure that the RI holds,
but we save the handlers in a local variable.
Then we call `write_once` on the resolver to change its state.
Finally, we process all the handlers that were waiting on
this promise. Each of those handlers requires a state for an input, and
we pass them the new state that the promise has just been set to.
-->

拒绝一个期约（带异常）或兑现一个期约（带值）所需的步骤非常相似，因此我们实现一个辅助函数
`resolve`。该辅助函数接受一个解决器和一个状态，并将关联期约的状态更改为给定状态。
我们要求要切换到的状态 `st` 不能是待定状态。我们将处理程序列表修改为空以确保表示不变式成立，
但先将处理程序保存在一个局部变量中。然后我们在解决器上调用 `write_once` 来更改其状态。
最后，我们处理所有等待该期约的处理程序。这些处理程序中的每一个都需要一个状态作为输入，
我们将期约刚刚被设置的新状态传递给它们。

```ocaml
  (** Requires: [st] may not be [Pending]. *)
  let resolve (r : 'a resolver) (st : 'a state) =
    assert (st <> Pending);
    let handlers = r.handlers in
    r.handlers <- [];
    write_once r st;
    List.iter (fun f -> f st) handlers

  let reject r e =
    resolve r (Rejected e)

  let fulfill r v =
    resolve r (Fulfilled v)
```

<!--
Finally, the implementation of `bind` is the trickiest part.
Recall that this function needs to immediately return a new promise.
First, consider the case where the input promise is already fulfilled with some value `x`.
We need to *immediately*
run the callback on `x`:
we cannot enqueue a handler on the input promise, because the representation invariant states that a non-pending promise (such as our input promise) *must* have an empty list of handlers.
Running the callback will yield a new promise, which we immediately return:
-->

最后，`bind` 的实现是最棘手的部分。回想一下，这个函数需要立即返回一个新的期约。
首先，考虑输入期约已经以某个值 `x` 兑现的情况。我们需要**立即**在 `x` 上运行回调：
我们不能将处理程序入队到输入期约上，因为表示不变式规定非待定期约（如我们的输入期约）
**必须**有一个空的处理程序列表。运行回调将产生一个新的期约，我们将其立即返回：

```ocaml
  let bind
      (input_promise : 'a promise)
      (callback : 'a -> 'b promise) : 'b promise
    =
    match input_promise.state with
    | Fulfilled x -> callback x
```

<!--
However, this code has an issue.
Recall that the callback itself may raise an exception.
If that happens, we must craft a trivial new promise
that is already rejected with the same exception.
We employ a simple helper function `fail` to craft such already-rejected promises.
The correct code for this first case is thus:
-->

然而，这段代码有一个问题。回想一下，回调本身可能会引发异常。如果发生这种情况，我们必须
构造一个简单的、已经以相同异常被拒绝的新期约。我们使用一个简单的辅助函数 `fail` 来构造
这种已拒绝的期约。因此，第一种情况的正确代码如下：

```ocaml
  let fail exc = {state = Rejected exc; handlers = []}

  let bind
      (input_promise : 'a promise)
      (callback : 'a -> 'b promise) : 'b promise
    =
    match input_promise.state with
    | Fulfilled x -> (try callback x with exc -> fail exc)
```

<!--
Second, if the promise is already rejected with some exception, we again craft a trivial new promise
that is also rejected with the same exception.
We return that new promise to the user immediately:
-->

其次，如果期约已经以某个异常被拒绝，我们同样构造一个简单的、也以相同异常被拒绝的新期约，
并立即将其返回给用户：

```ocaml
    | Rejected exc -> fail exc
```

<!--
Third, if the input promise is pending, we need to do more work.
Our task is delicate: we need to immediately return a new promise
(which we will call the output promise) to the user, but we also need that
output promise to become fulfilled when (or, more precisely, if) the input promise becomes
fulfilled and the callback completes running, sometime in the future.
Its contents will be whatever contents are contained within the promise that the
callback itself returns.
-->

第三，如果输入期约处于待定状态，我们需要做更多工作。我们的任务很微妙：我们需要立即向用户
返回一个新期约（我们称之为输出期约），但我们也需要该输出期约在未来某个时刻输入期约被兑现
且回调运行完成时（更准确地说，如果发生的话）变为已兑现状态。它的内容将是回调本身返回的
期约所包含的内容。

<!--
So, we create a new promise and resolver
called `output_promise` and `output_resolver`. That promise is what `bind`
returns. Before returning it, we use a helper function `handler_of_callback`
(described below) to transform the callback into a handler, and enqueue that
handler on the promise. That ensures the handler will be run when the promise
later becomes resolved:
-->

因此，我们创建一个新的期约和解决器，称为 `output_promise` 和 `output_resolver`。该期约
就是 `bind` 返回的内容。在返回它之前，我们使用辅助函数 `handler_of_callback`（下面描述）
将回调转换为处理程序，并将该处理程序入队到期约上。这确保了处理程序将在期约稍后被解决时运行：

```ocaml
    | Pending ->
      let output_promise, output_resolver = make () in
      enqueue (handler_of_callback callback output_resolver) input_promise;
      output_promise
```

<!--
All that's left is to implement that helper function to create handlers out of
callbacks. Recall that a handler's type is itself a *function type*,
`'a state -> unit`. This is why our helper function's output is actually an
anonymous function. That anonymous function takes a state as its input:
-->

剩下的就是实现那个从回调创建处理程序的辅助函数。回想一下，处理程序的类型本身就是一个
【函数类型|Function Type】`'a state -> unit`。这就是为什么我们辅助函数的输出实际上是
一个匿名函数。该匿名函数接受一个状态作为输入：

```ocaml
  let handler_of_callback
      (callback : 'a -> 'b promise)
      (resolver : 'b resolver) : 'a handler =
      fun (state : 'a state) ->
```

<!--
We proceed by taking cases on that input state.
The first two cases, below, are simple. It would violate the RI to
call a handler on a pending state. And if the state is rejected, then the
handler should propagate that rejection to the resolver, which causes the
promise returned by bind to also be rejected.
-->

我们通过对输入状态分情况讨论来继续。下面的前两种情况很简单。在待定状态上调用处理程序会违反
表示不变式。如果状态是被拒绝的，那么处理程序应该将该拒绝传播给解决器，这会导致 `bind`
返回的期约也被拒绝。

```ocaml
  let handler_of_callback
      (callback : 'a -> 'b promise)
      (resolver : 'b resolver) : 'a handler =
      fun (state : 'a state) ->
      match state with
      | Pending -> failwith "handler RI violated"
      | Rejected exc -> reject resolver exc
```

<!--
But if the state is fulfilled, then the callback registered with the promise
can&mdash;at last!&mdash;be run on the contents of the fulfilled promise. If the callback executes successfully it produces a new promise, but recall that the callback
may itself raise an exception.
-->

但如果状态是已兑现的，那么注册到该期约上的回调就——终于！——可以在已兑现期约的内容上运行了。
如果回调执行成功，它会产生一个新的期约，但回想一下回调本身可能会引发异常。

<!--
First, consider the optimistic case in which the callback executes successfully and produces a promise. That promise might already be rejected or fulfilled,
in which case that state again propagates.
-->

首先，考虑回调成功执行并产生期约的乐观情况。该期约可能已经被拒绝或兑现，在这种情况下，
该状态会再次传播。

```ocaml
      | Fulfilled x ->
        let promise = callback x in
        match promise.state with
        | Fulfilled y -> resolve resolver y
        | Rejected exc -> reject resolver exc
```

<!--
But the promise might still be pending.  In that case, we need to enqueue
a new handler whose purpose is to do the propagation once the result is
available:
-->

但该期约可能仍处于待定状态。在这种情况下，我们需要入队一个新的处理程序，其目的是在结果
可用时执行传播：

```ocaml
        | Pending -> enqueue (copying_handler resolver) promise
```

<!--
where `copying_handler` is a new helper function that creates a very simple handler
to do that propagation:
-->

其中 `copying_handler` 是一个新的辅助函数，用于创建一个非常简单的处理程序来执行该传播：

```ocaml
  let copying_handler (resolver : 'a resolver) : 'a handler
    = function
      | Pending -> failwith "handler RI violated"
      | Rejected exc -> reject resolver exc
      | Fulfilled x -> resolve resolver x
```

<!--
Second, consider the case in which the callback function itself raises some exception `exc`. In that case, we need to reject the promise with that exception. We do this by wrapping the execution of the callback in a `try` block:
-->

其次，考虑回调函数本身引发某个异常 `exc` 的情况。在这种情况下，我们需要用该异常拒绝期约。
我们通过将回调的执行包装在 `try` 块中来实现这一点：

```ocaml
      | Fulfilled x ->
        try
          let promise = callback x in
          match promise.state with
          | Fulfilled y -> resolve resolver y
          | Rejected exc -> reject resolver exc
          | Pending -> enqueue (copying_handler resolver) promise
        with exc -> reject resolver exc
```

<!--
The Lwt implementation of `bind` follows essentially the same algorithm as we
just implemented. Note that there is no concurrency in `bind`: as we said above,
it's the OS that provides the concurrency.
-->

Lwt 对 `bind` 的实现基本上遵循我们刚刚实现的相同算法。请注意，`bind` 中没有并发性：
正如我们上面所说，提供并发性的是操作系统。

```{warning}
<!--
Lwt makes a different choice than we did here when the input promise is already fulfilled and the callback raises an exception. In that case, Lwt has `bind` raise the exception itself, instead of returning a rejected promise that contains the exception. This is [known][lwt-bind-bug] to violate the specification of `bind` but is not going to be fixed for backward compatibility reasons.
-->

当输入期约已经兑现且回调引发异常时，Lwt 做出了与我们这里不同的选择。在这种情况下，Lwt
会让 `bind` 本身引发该异常，而非返回一个包含该异常的已拒绝期约。这被[已知][lwt-bind-bug]
违反了 `bind` 的规约，但出于向后兼容性的原因不会修复。
```

[lwt-bind-bug]: https://discuss.ocaml.org/t/lwt-3-2-0-released-we-plan-to-change-lwt-bind/1337/13
