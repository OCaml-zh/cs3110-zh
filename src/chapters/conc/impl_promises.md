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
# Implementing Promises
-->

# 实现期约

<!--
Here is an interface for our own Lwt-style promises. The names have been changed
to make the interface clearer.
-->

这是我们自己的 Lwt 风格期约的接口。名称已做更改以使接口更清晰。

```{code-cell} ocaml
(** A signature for Lwt-style promises, with better names. *)
module type PROMISE = sig
  type 'a state =
    | Pending
    | Fulfilled of 'a
    | Rejected of exn

  type 'a promise

  type 'a resolver

  (** [make ()] is a new promise and resolver. The promise is pending. *)
  val make : unit -> 'a promise * 'a resolver

  (** [return x] is a new promise that is already fulfilled with value
      [x]. *)
  val return : 'a -> 'a promise

  (** [state p] is the state of the promise. *)
  val state : 'a promise -> 'a state

  (** [fulfill r x] fulfills the promise [p] associated with [r] with
      value [x], meaning that [state p] will become [Fulfilled x].
      Requires: [p] is pending. *)
  val fulfill : 'a resolver -> 'a -> unit

  (** [reject r x] rejects the promise [p] associated with [r] with
      exception [x], meaning that [state p] will become [Rejected x].
      Requires: [p] is pending. *)
  val reject : 'a resolver -> exn -> unit
end
```

<!--
To implement that interface, we can make the representation type of
`'a promise` be a reference to a state:
-->

为了实现该接口，我们可以将 `'a promise` 的【表示类型|Representation Type】设为对状态的
引用：

```{code-cell} ocaml
type 'a state = Pending | Fulfilled of 'a | Rejected of exn
type 'a promise = 'a state ref
```

<!--
That way it's possible to mutate the contents of the promise.
-->

这样就可以变更期约的内容。

<!--
For the representation type of the resolver, we'll do something a little clever.
It will simply be the same as a promise.
-->

对于解决器的表示类型，我们将采用一个稍微巧妙的方法。它直接与期约相同。

```{code-cell} ocaml
type 'a resolver = 'a promise
```

<!--
So internally, the two types are exactly the same. But externally, no client of
the `Promise` module will be able to distinguish them. In other words, we're
using the type system to control whether it's possible to apply certain
functions (e.g., `state` vs `fulfill`) to a promise.
-->

因此在内部，这两种类型是完全相同的。但在外部，`Promise` 模块的任何客户端都无法看出它们
相同。换句话说，我们正在使用【类型系统|Type System】来控制是否可以对期约应用某些函数
（例如，`state` 与 `fulfill`）。

<!--
To help implement the rest of the functions, let's start by writing a helper
function `write_once : 'a promise -> 'a state -> unit` to update the reference. This
function will implement changing the state of the promise from pending to either
fulfilled or rejected, and once the state has changed, it will not allow it to be
changed again. That is, it enforces the "write once" invariant.
-->

为了帮助实现其余的函数，让我们先编写一个辅助函数 `write_once : 'a promise -> 'a state -> unit`
来更新引用。该函数实现将期约的状态从待定更改为已兑现或已拒绝，并且一旦状态发生更改，它就
不允许再次更改。也就是说，它强制执行「只写一次」不变式。

```{code-cell} ocaml
(** [write_once p s] changes the state of [p] to be [s].  If [p] and [s]
    are both pending, that has no effect.
    Raises: [Invalid_arg] if the state of [p] is not pending. *)
let write_once p s =
  if !p = Pending
  then p := s
  else invalid_arg "cannot write twice"
```

<!--
Using that helper, we can implement the `make` function:
-->

使用该辅助函数，我们可以实现 `make` 函数：

```{code-cell} ocaml
let make () =
  let p = ref Pending in
  (p, p)
```

<!--
The remaining functions in the interface are trivial to implement.
Putting it altogether in a module, we have:
-->

接口中的其余函数实现起来非常简单。将它们全部放入一个模块中，我们得到：

```{code-cell} ocaml
module Promise : PROMISE = struct
  type 'a state =
    | Pending
    | Fulfilled of 'a
    | Rejected of exn

  type 'a promise = 'a state ref

  type 'a resolver = 'a promise

  (** [write_once p s] changes the state of [p] to be [s]. If [p] and
      [s] are both pending, that has no effect. Raises: [Invalid_arg] if
      the state of [p] is not pending. *)
  let write_once p s =
    if !p = Pending then p := s else invalid_arg "cannot write twice"

  let make () =
    let p = ref Pending in
    (p, p)

  let return x = ref (Fulfilled x)

  let state p = !p

  let fulfill r x = write_once r (Fulfilled x)

  let reject r x = write_once r (Rejected x)
end
```

<!--
## Lwt Promises
-->

## Lwt 期约

<!--
The types and names used in Lwt are a bit more obscure than those we used above.
Lwt uses analogical terminology that comes from threads&mdash;but since Lwt does
not actually implement threads, that terminology is not necessarily helpful. (We
don't mean to demean Lwt! It is a library that has been developing and changing
over time.)
-->

Lwt 中使用的类型和名称比我们上面使用的要晦涩一些。Lwt 使用了源自线程的类比术语——但由于
Lwt 实际上并不实现线程，这些术语并不一定有帮助。（我们无意贬低 Lwt！它是一个一直在发展和
演变的库。）

<!--
The Lwt interface includes the following declarations, which we have annotated
with comments to compare them to the interface we implemented above:
-->

Lwt 接口包含以下声明，我们为其添加了注释以将其与上面实现的接口进行比较：

```{code-cell} ocaml
module type Lwt = sig
  (* [Sleep] means pending. [Return] means fulfilled.
     [Fail] means rejected. *)
  type 'a state = Sleep | Return of 'a | Fail of exn

  (* a [t] is a promise *)
  type 'a t

  (* a [u] is a resolver *)
  type 'a u

  val state : 'a t -> 'a state

  (* [wakeup_later] means [fulfill] *)
  val wakeup_later : 'a u -> 'a -> unit

  (* [wakeup_later_exn] means [reject] *)
  val wakeup_later_exn : 'a u -> exn -> unit

  (* [wait] means [make] *)
  val wait : unit -> 'a t * 'a u

  val return : 'a -> 'a t
end
```

<!--
Lwt's implementation of that interface is much more complex than our own
implementation above, because Lwt actually supports many more operations on
promises. Nonetheless, the core ideas that we developed above provide sound
intuition for what Lwt implements.
-->

Lwt 对该接口的实现比我们上面的实现要复杂得多，因为 Lwt 实际上支持更多对期约的操作。
尽管如此，我们上面构建的核心思想为理解 Lwt 的实现提供了良好的直觉。

<!--
Here is some example Lwt code that you can try out in utop:
-->

下面是一些你可以在 utop 中尝试的 Lwt 示例代码：

```{code-cell} ocaml
:tags: ["remove-cell"]
#use "topfind";;
```

```{code-cell} ocaml
:tags: ["remove-output"]
#require "lwt";;
```

```{code-cell} ocaml
let p, r = Lwt.wait();;
```

<!--
To avoid those weak type variables, we can provide a further hint to OCaml as to
what type we want to eventually put into the promise. For example, if we wanted
to have a promise that will eventually contain an `int`, we could write this
code:
-->

为了避免这些弱类型变量，我们可以进一步提示 OCaml 我们希望最终在期约中放入什么类型。
例如，如果我们想要一个最终将包含 `int` 的期约，可以编写以下代码：

```{code-cell} ocaml
let (p : int Lwt.t), r = Lwt.wait ()
```

<!--
Now we can resolve the promise:
-->

现在我们可以解决该期约：

```{code-cell} ocaml
Lwt.state p
```
```{code-cell} ocaml
Lwt.wakeup_later r 42
```
```{code-cell} ocaml
Lwt.state p;;
```
```{code-cell} ocaml
:tags: ["raises-exception"]
Lwt.wakeup_later r 42
```

<!--
That last exception was raised because we attempted to resolve the promise a
second time, which is not permitted.
-->

最后一个异常是因为我们试图第二次解决该期约而引发的，这是不允许的。

<!--
To reject a promise, we can write similar code:
-->

要拒绝一个期约，我们可以编写类似的代码：

```{code-cell} ocaml
let (p : int Lwt.t), r = Lwt.wait ();;
Lwt.wakeup_later_exn r (Failure "nope");;
Lwt.state p;;
```

<!--
Note that nothing we have implemented so far does anything concurrently.
The promise abstraction by itself is not inherently concurrent.  It's
just a data structure that can be written at most once, and that provides
a means to control who can write to it (through the resolver).
-->

请注意，到目前为止我们实现的任何东西都没有并发地执行任何操作。期约抽象本身并不是固有
并发的。它只是一个最多可以写入一次的数据结构，并提供了一种控制谁可以写入它的方法（通过
解决器）。
