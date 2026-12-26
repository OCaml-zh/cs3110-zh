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
# Refs
-->

# 引用

{{ video_embed | replace("%%VID%%", "R0tGac0jaEQ")}}

<!--
A *ref* is like a pointer or reference in an imperative language. It is a
location in memory whose contents may change. Refs are also called *ref cells*,
the idea being that there's a cell in memory that can change.
-->

【引用|Ref】就像命令式语言中的【指针|Pointer】或【引用|Reference】。它是【内存|Memory】中一个内容可以改变的位置。引用也被称为【引用单元|Ref Cell】，其含义是内存中有一个可以改变的单元格。

<!--
Here's an example of creating a ref, getting the value from inside it, changing
its contents, and observing the changed contents:
-->

下面是一个创建引用、获取其内部值、改变其内容以及观察改变后内容的示例：

```{code-cell} ocaml
let x = ref 0;;
```
```{code-cell} ocaml
!x;;
```
```{code-cell} ocaml
x := 1;;
```
```{code-cell} ocaml
!x;;
```

<!--
The first phrase, `let x = ref 0`, creates a reference using the `ref` keyword.
That's a location in memory whose contents are initialized to `0`. Think of the
location itself as being an address&mdash;for example, 0x3110bae0&mdash;even
though there's no way to write down such an address in an OCaml program. The
keyword `ref` is what causes the memory location to be allocated and
initialized.
-->

第一句 `let x = ref 0` 使用 `ref` 【关键字|Keyword】创建了一个引用。这是一个内存位置，其内容被初始化为 `0`。可以把该位置本身想象成一个【地址|Address】——例如 `0x3110bae0`——尽管在 OCaml 程序中没有办法写出这样的地址。正是 `ref` 关键字导致了该内存位置的分配和初始化。

<!--
The first part of the response from OCaml, `val x : int ref`, indicates that `x`
is a variable whose type is `int ref`. We have a new type constructor here. Much
like `list` and `option` are type constructors, so is `ref`. A `t ref`, for any
type `t`, is a reference to a memory location that is guaranteed to contain a
value of type `t`. As usual, we should read a type from right to left: `t ref`
means a reference to a `t`. The second part of the response shows us the
contents of the memory location. Indeed, the contents have been initialized to
`0`.
-->

OCaml 响应的第一部分 `val x : int ref` 表明 `x` 是一个类型为 `int ref` 的变量。这里我们有了一个新的【类型构造子|Type Constructor】。就像 `list` 和 `option` 是类型构造子一样，`ref` 也是。对于任意类型 `t`，`t ref` 是指向一个内存位置的引用，且保证该位置包含一个类型为 `t` 的值。与往常一样，我们应该从右到左阅读类型：`t ref` 表示对 `t` 的引用。响应的第二部分向我们展示了该内存位置的内容。确实，内容已经被初始化为 `0`。

<!--
The second phrase, `!x`, dereferences `x` and returns the contents of the memory
location. Note that `!` is the dereference operator in OCaml, not Boolean
negation.
-->

第二句 `!x` 对 `x` 进行【解引用|Dereference】并返回该内存位置的内容。注意 `!` 在 OCaml 中是解引用运算符，而非布尔取反。

<!--
The third phrase, `x := 1`, is an assignment. It mutates the contents `x` to be
`1`. Note that `x` itself still points to the same location (i.e., address) in
memory. Memory is mutable; variable bindings are not. What changes is the
contents. The response from OCaml is simply `()`, meaning that the assignment
took place&mdash;much like printing functions return `()` to indicate that the
printing did happen.
-->

第三句 `x := 1` 是一次【赋值|Assignment】。它将 `x` 的内容修改为 `1`。注意 `x` 本身仍然指向内存中的同一个位置（即地址）。内存是可变的，而【变量绑定|Variable Binding】不是。改变的只是内容。OCaml 的响应仅仅是 `()`，表示赋值已经发生——就像打印函数返回 `()` 来表明打印确实已经完成一样。

<!--
The fourth phrase, `!x` again dereferences `x` to demonstrate that the contents
of the memory location did indeed change.
-->

第四句 `!x` 再次解引用 `x`，以表明该内存位置的内容确实发生了变化。

<!--
## Aliasing
-->

## 别名

{{ video_embed | replace("%%VID%%", "pt06BxGhjDQ")}}

<!--
Now that we have refs, we have *aliasing*: two refs could point to the same
memory location, hence updating through one causes the other to also be updated.
For example,
-->

现在我们有了引用，也就有了【别名|Aliasing】：两个引用可能指向同一个内存位置，因此通过其中一个进行更新会导致另一个也被更新。例如：

```{code-cell} ocaml
let x = ref 42;;
let y = ref 42;;
let z = x;;
x := 43;;
let w = !y + !z;;
```

<!--
The result of executing that code is that `w` is bound to `85`, because
`let z = x` causes `z` and `x` to become aliases, hence updating `x` to be `43`
also causes `z` to be `43`.
-->

执行上述代码的结果是 `w` 被绑定到 `85`，因为 `let z = x` 使 `z` 和 `x` 成为了别名，因此将 `x` 更新为 `43` 也会导致 `z` 变为 `43`。

<!--
## Syntax and Semantics
-->

## 语法与语义

{{ video_embed | replace("%%VID%%", "ByV1N3hDgSw")}}

<!--
The semantics of refs is based on *locations* in memory. Locations are values
that can be passed to and returned from functions. But unlike other values
(e.g., integers, variants), there is no way to directly write a location in an
OCaml program. That's different than languages like C, in which programmers can
directly write memory addresses and do arithmetic on pointers. C programmers
want that kind of low-level access to do things like interfacing with hardware
and building operating systems. Higher-level programmers are willing to forego
it to get *memory safety*. That's a hard term to define, but according to
[Hicks 2014][memory-safety-hicks] it intuitively means that
-->

引用的语义基于内存中的【位置|Location】。位置是可以传递给函数也可以从函数返回的值。但与其他值（例如整数、变体）不同，在 OCaml 程序中没有办法直接写出一个位置。这与 C 等语言不同，在 C 中程序员可以直接写出内存地址并对指针进行算术运算。C 程序员需要这种底层访问来执行与硬件交互和构建操作系统等任务。更高级语言的程序员则愿意放弃它以换取【内存安全|Memory Safety】。这是一个难以定义的术语，但根据 [Hicks 2014][memory-safety-hicks]，它直观上意味着：

<!--
* pointers are only created in a safe way that defines their legal memory
  region,

* pointers can only be dereferenced if they point to their allotted memory
  region,

* that region is (still) defined.
-->

* 指针只能以定义其合法内存区域的安全方式创建，
* 指针只有在其指向所分配的内存区域时才能被解引用，
* 该区域（仍然）是已定义的。

[memory-safety-hicks]: http://www.pl-enthusiast.net/2014/07/21/memory-safety/

<!--
**Syntax.**
-->

**语法**

<!--
* Ref creation: `ref e`

* Ref assignment: `e1 := e2`

* Dereference: `!e`
-->

* 创建引用：`ref e`
* 引用赋值：`e1 := e2`
* 解引用：`!e`

<!--
**Dynamic semantics.**
-->

**动态语义**

<!--
* To evaluate `ref e`,

  - Evaluate `e` to a value `v`

  - Allocate a new location `loc` in memory to hold `v`

  - Store `v` in `loc`

  - Return `loc`

* To evaluate `e1 := e2`,

  - Evaluate `e2` to a value `v`, and `e1` to a location `loc`.

  - Store `v` in `loc`.

  - Return `()`, i.e., unit.

* To evaluate `!e`,

  - Evaluate `e` to a location `loc`.

  - Return the contents of `loc`.
-->

* 对 `ref e` 求值：
  - 将 `e` 求值为值 `v`。
  - 在内存中分配一个新位置 `loc` 以保存 `v`。
  - 将 `v` 存入 `loc`。
  - 返回 `loc`。

* 对 `e1 := e2` 求值：
  - 将 `e2` 求值为值 `v`，将 `e1` 求值为位置 `loc`。
  - 将 `v` 存入 `loc`。
  - 返回 `()`，即 unit。

* 对 `!e` 求值：
  - 将 `e` 求值为位置 `loc`。
  - 返回 `loc` 的内容。

<!--
**Static semantics.**
-->

**静态语义**

<!--
We have a new type constructor, `ref`, such that `t ref` is a type for any type
`t`. Note that the `ref` keyword is used in two ways: as a type constructor, and
as an expression that constructs refs.
-->

我们有了一个新的类型构造子 `ref`，使得对于任意类型 `t`，`t ref` 都是一个类型。注意 `ref` 关键字有两种用法：作为类型构造子，以及作为构造引用的表达式。

<!--
* `ref e : t ref` if  `e : t`.

* `e1 := e2 : unit` if `e1 : t ref` and `e2 : t`.

* `!e : t` if `e : t ref`.
-->

* 如果 `e : t`，则 `ref e : t ref`。
* 如果 `e1 : t ref` 且 `e2 : t`，则 `e1 := e2 : unit`。
* 如果 `e : t ref`，则 `!e : t`。

<!--
## Sequencing of Effects
-->

## 副作用的顺序执行

{{ video_embed | replace("%%VID%%", "aj0bpOyv7Gs")}}

<!--
The semicolon operator is used to sequence effects, such as mutating refs. We've
seen semicolon occur previously with printing. Now that we're studying
mutability, it's time to treat it formally.
-->

分号运算符用于对副作用进行【顺序执行|Sequencing】，例如修改引用。我们之前在打印中见过分号的出现。既然现在我们正在学习可变性，是时候正式地对待它了。

<!--
* **Syntax:** `e1; e2`

* **Dynamic semantics:** To evaluate `e1; e2`,

  - First evaluate `e1` to a value `v1`.

  - Then evaluate `e2` to a value `v2`.

  - Return `v2`.  (`v1` is not used at all.)

  - If there are multiple expressions in a sequence, e.g., `e1; e2; ...; en`,
    then evaluate each one in order from left to right, returning only `vn`.

* **Static semantics:** `e1; e2 : t` if `e1 : unit` and `e2 : t`. Similarly,
  `e1; e2; ...; en : t` if `e1 : unit`, `e2 : unit`, ... (i.e., all expressions
  except `en` have type `unit`), and `en : t`.
-->

* **语法：** `e1; e2`

* **动态语义：** 对 `e1; e2` 求值：
  - 首先将 `e1` 求值为值 `v1`。
  - 然后将 `e2` 求值为值 `v2`。
  - 返回 `v2`。（`v1` 完全不会被使用。）
  - 如果序列中有多个表达式，例如 `e1; e2; ...; en`，则按从左到右的顺序依次求值，只返回 `vn`。

* **静态语义：** 如果 `e1 : unit` 且 `e2 : t`，则 `e1; e2 : t`。类似地，如果 `e1 : unit`、`e2 : unit`、……（即除 `en` 外的所有表达式都具有类型 `unit`）且 `en : t`，则 `e1; e2; ...; en : t`。

<!--
The typing rule for semicolon is designed to prevent programmer mistakes. For
example, a programmer who writes `2+3; 7` probably didn't mean to: there's no
reason to evaluate `2+3` then throw away the result and instead return `7`. The
compiler will give you a warning if you violate this particular typing rule.
-->

分号的类型规则旨在防止程序员犯错。例如，写出 `2+3; 7` 的程序员很可能不是故意的：没有理由先计算 `2+3`，然后扔掉结果而返回 `7`。如果你违反了这条特定的类型规则，编译器会给出警告。

<!--
To get rid of the warning (if you're sure that's what you need to do), there's a
function `ignore : 'a -> unit` in the standard library. Using it,
`ignore(2+3); 7` will compile without a warning. Of course, you could code up
`ignore` yourself: `let ignore _ = ()`.
-->

为了消除这个警告（如果你确定确实需要这样做），标准库中提供了一个函数 `ignore : 'a -> unit`。使用它，`ignore(2+3); 7` 就可以在没有警告的情况下编译。当然，你也可以自己编写 `ignore`：`let ignore _ = ()`。

<!--
## Example: Mutable Counter
-->

## 示例：可变计数器

{{ video_embed | replace("%%VID%%", "o5wFQvCRJsc")}}

<!--
Here is code that implements a *counter*. Every time `next_val` is called, it
returns one more than the previous time.
-->

下面这段代码实现了一个【计数器|Counter】。每次调用 `next_val` 时，它都会返回比上一次大 1 的值。

```{code-cell} ocaml
let counter = ref 0

let next_val =
  fun () ->
    counter := !counter + 1;
    !counter
```

```{code-cell} ocaml
next_val ()
```

```{code-cell} ocaml
next_val ()
```

```{code-cell} ocaml
next_val ()
```

<!--
In the implementation of `next_val`, there are two expressions separated by
semicolon. The first expression, `counter := !counter + 1`, is an assignment
that increments `counter` by 1. The second expression, `!counter`, returns the
newly incremented contents of `counter`.
-->

在 `next_val` 的实现中，有两个由分号分隔的表达式。第一个表达式 `counter := !counter + 1` 是一个赋值，将 `counter` 递增 1。第二个表达式 `!counter` 返回 `counter` 递增后的新内容。

<!--
The `next_val` function is unusual in that every time we call it, it returns a
different value. That's quite different than any of the functions we've
implemented ourselves so far, which have always been *deterministic*: for a
given input, they always produced the same output. On the other hand, some
functions are *nondeterministic*: each invocation of the function might produce
a different output despite receiving the same input. In the standard library,
for example, functions in the `Random` module are nondeterministic, as is
`Stdlib.read_line`, which reads input from the user. It's no coincidence that
those happen to be implemented using mutable features.
-->

`next_val` 函数的不寻常之处在于，我们每次调用它，它都会返回一个不同的值。这与我们迄今为止自己实现的任何函数都大不相同，那些函数始终是【确定性的|Deterministic】：对于给定的输入，它们总是产生相同的输出。另一方面，有些函数是【非确定性的|Nondeterministic】：尽管接收相同的输入，每次调用该函数都可能产生不同的输出。例如在标准库中，`Random` 模块中的函数是非确定性的，从用户读取输入的 `Stdlib.read_line` 也是如此。它们恰好都是使用可变特性实现的，这并非巧合。

<!--
We could improve our counter in a couple ways. First, there is a library
function `incr : int ref -> unit` that increments an `int ref` by 1. Thus it is
like the `++` operator that is familiar from many languages in the C family.
Using it, we could write `incr counter` instead of `counter := !counter + 1`.
(There's also a `decr` function that decrements by 1.)
-->

我们可以用几种方式改进我们的计数器。首先，标准库中有一个函数 `incr : int ref -> unit`，它可以将一个 `int ref` 递增 1。因此它就像许多 C 语言家族中常见的 `++` 运算符一样。使用它，我们可以写 `incr counter` 而非 `counter := !counter + 1`。（还有一个将值递减 1 的 `decr` 函数。）

<!--
Second, the way we coded the counter currently exposes the `counter` variable to
the outside world. Maybe we’d prefer to hide it so that clients of `next_val`
can't directly change it. We could do so by nesting `counter` inside the scope
of `next_val`:
-->

其次，我们目前编写计数器的方式将 `counter` 变量暴露给了外部世界。也许我们更希望将其隐藏起来，以便 `next_val` 的客户端无法直接修改它。我们可以通过将 `counter` 嵌套在 `next_val` 的作用域内来做到这一点：

```{code-cell} ocaml
let next_val =
  let counter = ref 0 in
  fun () ->
    incr counter;
    !counter
```

<!--
Now `counter` is in scope inside of `next_val`, but not accessible outside that
scope.
-->

现在 `counter` 在 `next_val` 内部处于作用域中，但在该作用域之外不可访问。

<!--
When we gave the dynamic semantics of let expressions before, we talked about
substitution. One way to think about the definition of `next_val` is as follows.
-->

之前我们在给出 let 表达式的动态语义时谈到了替换。理解 `next_val` 定义的一种方式如下。

<!--
* First, the expression `ref 0` is evaluated. That returns a location `loc`,
  which is an address in memory. The contents of that address are initialized to
  `0`.

* Second, everywhere in the body of the let expression that `counter` occurs, we
  substitute for it that location. So we get:
  ```
  fun () -> incr loc; !loc
  ```

* Third, that anonymous function is bound to `next_val`.
-->

* 首先，对表达式 `ref 0` 求值。这会返回一个位置 `loc`，即内存中的一个地址。该地址的内容被初始化为 `0`。

* 其次，在 let 表达式的主体中，凡是出现 `counter` 的地方，我们都用该位置替换它。于是我们得到：
  ```
  fun () -> incr loc; !loc
  ```

* 第三，将该匿名函数绑定到 `next_val`。

<!--
So any time `next_val` is called, it increments and returns the contents of that
one memory location `loc`.
-->

因此，每次调用 `next_val` 时，它都会递增并返回那同一个内存位置 `loc` 的内容。

<!--
Now imagine that we instead had written the following (broken) code:
-->

现在想象一下，如果我们改写成了下面这段（有问题的）代码：

```{code-cell} ocaml
let next_val_broken = fun () ->
  let counter = ref 0 in
  incr counter;
  !counter
```

<!--
It's only a little different:  the binding of `counter` occurs after
the `fun () ->` instead of before.  But it makes a huge difference:
-->

它只有一点点不同：`counter` 的绑定出现在 `fun () ->` 之后而非之前。但这带来了巨大的差异：

```{code-cell} ocaml
next_val_broken ();;
next_val_broken ();;
next_val_broken ();;
```

<!--
Every time we call `next_val_broken`, it returns `1`: we no longer have a
counter. What's going wrong here?
-->

每次我们调用 `next_val_broken`，它都返回 `1`：我们不再拥有一个计数器了。这里出了什么问题？

<!--
The problem is that every time `next_val_broken` is called, the first thing it
does is to evaluate `ref 0` to a new location that is initialized to `0`. That
location is then incremented to `1`, and `1` is returned. *Every* call to
`next_val_broken` is thus allocating a new ref cell, whereas `next_val`
allocates just *one* new ref cell.
-->

问题在于，每次调用 `next_val_broken` 时，它做的第一件事就是将 `ref 0` 求值为一个初始化为 `0` 的新位置。然后该位置被递增为 `1`，并返回 `1`。因此，**每一次**调用 `next_val_broken` 都会分配一个新的引用单元，而 `next_val` 只分配**一个**新的引用单元。

<!--
## Example: Pointers
-->

## 示例：指针

<!--
In languages like C, pointers combine two features: they can be null, and they
can be changed. (Java has a similar construct with object references, but that
term is confusing in our OCaml context since "reference" currently means a ref
cell. So we'll stick with the word "pointer".) Let's code up pointers using
OCaml ref cells.
-->

在 C 等语言中，指针结合了两个特性：它们可以是空（null），并且可以被修改。（Java 中有类似的对象引用构造，但在我们的 OCaml 语境中该术语容易令人困惑，因为「引用」目前指的是引用单元。因此我们将坚持使用「指针」一词。）让我们使用 OCaml 引用单元来编写指针。

```{code-cell} ocaml
type 'a pointer = 'a ref option
```

<!--
As usual, read that type right to left. The `option` part of it encodes the fact
that a pointer might be null. We're using `None` to represent that possibility.
-->

与往常一样，从右到左阅读该类型。其中的 `option` 部分编码了指针可能为空的事实。我们使用 `None` 来表示这种可能性。

```{code-cell} ocaml
let null : 'a pointer = None
```

<!--
The `ref` part of the type encodes the fact that the contents are mutable. We
can create a helper function to allocate and initialize the contents of a new
pointer:
-->

类型中的 `ref` 部分编码了内容是可变的这一事实。我们可以创建一个辅助函数来分配并初始化新指针的内容：

```{code-cell} ocaml
let malloc (x : 'a) : 'a pointer = Some (ref x)
```

<!--
Now we could create a pointer to any value we like:
-->

现在我们可以创建一个指向任何我们喜欢的值的指针：

```{code-cell} ocaml
let p = malloc 42
```

<!--
*Dereferencing* a pointer is the `*` prefix operator in C. It returns the
contents of the pointer, and raises an exception if the pointer is null:
-->

对指针进行【解引用|Dereferencing】在 C 中是 `*` 前缀运算符。它返回指针的内容，并在指针为空时引发异常：

```{code-cell} ocaml
exception Segfault

let deref (ptr : 'a pointer) : 'a =
  match ptr with None -> raise Segfault | Some r -> !r
```

```{code-cell} ocaml
deref p
```

```{code-cell} ocaml
:tags: ["raises-exception"]
deref null
```

<!--
We could even introduce our own OCaml operator for dereference. We have to put
`~` in front of it to make it parse as a prefix operator, though.
-->

我们甚至可以引入自己用于解引用的 OCaml 运算符。不过，我们必须在它前面加上 `~`，以使其被解析为前缀运算符。

```{code-cell} ocaml
let ( ~* ) = deref;;
~*p
```

<!--
In C, an assignment through a pointer is written `*p = x`.  That changes
the memory to which `p` points, making it contain `x`.  We can code up
that operator as follows:
-->

在 C 中，通过指针赋值写作 `*p = x`。这会改变 `p` 所指向的内存，使其包含 `x`。我们可以按如下方式编写该运算符：

```{code-cell} ocaml
let assign (ptr : 'a pointer) (x : 'a) : unit =
  match ptr with None -> raise Segfault | Some r -> r := x
```

```{code-cell} ocaml
assign p 2;
deref p
```

```{code-cell} ocaml
:tags: ["raises-exception"]
assign null 0
```

<!--
Again, we could introduce our own OCaml operator for that, though it's hard to
pick a good symbol involving `*` and `=` that won't be misunderstood as
involving multiplication:
-->

同样，我们可以为此引入自己的 OCaml 运算符，尽管很难挑选一个包含 `*` 和 `=` 且不会被误解为涉及乘法的好符号：

```{code-cell} ocaml
let ( =* ) = assign;;
p =* 3;;
~*p
```

<!--
The one thing we can't do is treat a pointer as an integer. C allows that,
including taking the address of a variable, which enables *pointer arithmetic*.
That's great for efficiency, but also terrible because it leads to all kinds of
program errors and security vulnerabilities.
-->

唯一我们做不到的事情是把指针当作整数。C 允许这样做，包括获取变量的地址，从而支持【指针算术|Pointer Arithmetic】。这对效率来说非常棒，但也很糟糕，因为它会导致各种各样的程序错误和安全漏洞。

````{admonition} Evil Secret
<!--
Okay that wasn't actually true what we just said, but this is dangerous
knowledge that you really shouldn't even read.  There is an undocumented
function `Obj.magic` that we could use to get a memory address of a ref:
-->

好吧，我们刚才说的其实并不完全正确，但这是危险的知识，你真的根本不应该读。有一个未记录的函数 `Obj.magic`，我们可以用它来获取引用的内存地址：

```ocaml
let address (ptr : 'a pointer) : int =
  match ptr with None -> 0 | Some r -> Obj.magic r

let ( ~& ) = address
```

<!--
But you have to promise to never, ever use that function yourself, because it
completely circumvents the safety of the OCaml type system. All bets are off if
you do.
-->

但你必须保证永远、永远不要自己使用那个函数，因为它完全绕过了 OCaml 类型系统的安全性。如果你用了，一切后果自负。
````

<!--
None of this pointer encoding is part of the OCaml standard library, because you
don't need it. You can always use refs and options yourself as you need to.
Coding as we just did above is not particularly idiomatic. The reason we did it
was to illustrate the relationship between OCaml refs and C pointers
(equivalently, Java references).
-->

这些指针编码都不是 OCaml 标准库的一部分，因为你并不需要它。你总是可以根据需要自己使用引用和选项。像上面那样编写代码并不特别符合惯用法。我们这样做是为了说明 OCaml 引用与 C 指针（等效地，Java 引用）之间的关系。

<!--
## Example: Recursion Without Rec
-->

## 示例：不使用 Rec 实现递归

<!--
Here's a neat trick that's possible with refs:  we can build recursive functions
without ever using the keyword `rec`.  Suppose we want to define a recursive
function such as `fact`, which we would normally write as follows:
-->

这里有一个用引用就能实现的巧妙技巧：我们可以完全不使用关键字 `rec` 来构建递归函数。假设我们想定义一个递归函数，比如 `fact`，我们通常会这样写：

```{code-cell} ocaml
let rec fact_rec n = if n = 0 then 1 else n * fact_rec (n - 1)
```

<!--
We want to define that function without using `rec`.  We can begin by
defining a ref to an obviously incorrect version of the function:
-->

我们想在不使用 `rec` 的情况下定义该函数。我们可以先定义一个指向该函数明显错误版本的引用：

```{code-cell} ocaml
let fact0 = ref (fun x -> x + 0)
```

<!--
The way in which `fact0` is incorrect is actually irrelevant. We just need it to
have the right type. We could just as well have used `fun x -> x` instead of
`fun x -> x + 0`.
-->

`fact0` 究竟哪里不正确其实无关紧要。我们只需要它具有正确的类型。我们完全可以使用 `fun x -> x` 而非 `fun x -> x + 0`。

<!--
At this point, `fact0` clearly doesn't compute the factorial function.
For example, $5!$ ought to be 120, but that's not what `fact0` computes:
-->

此时，`fact0` 显然没有计算阶乘函数。例如，$5!$ 应该是 120，但这不是 `fact0` 计算出的结果：

```{code-cell} ocaml
!fact0 5
```

<!--
Next, we write `fact` as usual, but without `rec`. At the place where we need to
make the recursive call, we instead invoke the function stored inside `fact0`:
-->

接下来，我们像往常一样编写 `fact`，但不加 `rec`。在需要进行递归调用的地方，我们改为调用存储在 `fact0` 中的函数：

```{code-cell} ocaml
let fact n = if n = 0 then 1 else n * !fact0 (n - 1)
```

<!--
Now `fact` does actually get the right answer for `0`, but not for `5`:
-->

现在 `fact` 对 `0` 确实得到了正确答案，但对 `5` 却没有：

```{code-cell} ocaml
fact 0;;
fact 5;;
```

<!--
The reason it's not right for `5` is that the recursive call isn't actually
to the right function.  We want the recursive call to go to `fact`, not to
`fact0`.  **So here's the trick:** we mutate `fact0` to point to `fact`:
-->

对 `5` 不正确的原因是递归调用实际上并没有调用正确的函数。我们希望递归调用指向 `fact`，而非 `fact0`。**所以技巧就在这里：** 我们修改 `fact0` 使其指向 `fact`：

```{code-cell} ocaml
fact0 := fact
```

<!--
Now when `fact` makes its recursive call and dereferences `fact0`, it gets
back itself!  That makes the computation correct:
-->

现在当 `fact` 进行递归调用并解引用 `fact0` 时，它得到的就是它自己！这使得计算变得正确了：

```{code-cell} ocaml
fact 5
```

<!--
Abstracting a little, here's what we did. We started with a function that is
recursive:
-->

稍微抽象一下，我们所做的事情如下。我们从一个递归函数开始：

```ocaml
let rec f x = ... f y ...
```

<!--
We rewrote it as follows:
-->

我们将其重写如下：

```ocaml
let f0 = ref (fun x -> x)

let f x = ... !f0 y ...

f0 := f
```

<!--
Now `f` will compute the same result as it did in the version where we defined
it with `rec`.
-->

现在 `f` 将计算出与使用 `rec` 定义的版本相同的结果。

<!--
What's happening here is sometimes called "tying the recursive knot": we update
the reference to `f0` to point to `f`, such that when `f` dereferences `f0`, it
gets itself back. The initial function to which we made `f0` point (in this case
the identity function) doesn't really matter; it's just there as a placeholder
until we tie the knot.
-->

这里发生的事情有时被称为「系上递归结」（tying the recursive knot）：我们更新引用 `f0` 使其指向 `f`，这样当 `f` 解引用 `f0` 时，它就能取回自己。我们让 `f0` 最初指向的那个函数（在本例中是恒等函数）其实并不重要；它只是在我们系上结之前充当占位符而已。

<!--
## Weak Type Variables
-->

## 弱类型变量

<!--
Perhaps you have already tried using the identity function to define `fact0`,
as we mentioned above.  If so, you will have encountered this rather puzzling
output:
-->

也许你已经按照我们上面提到的，尝试使用恒等函数来定义 `fact0` 了。如果是这样，你会遇到这个相当令人费解的输出：

```{code-cell} ocaml
let fact0 = ref (fun x -> x)
```

<!--
What is this strange type for the identity function, `'_weak1 -> '_weak1`? Why
isn't it the usual `'a -> 'a`?
-->

恒等函数的这个奇怪类型 `'_weak1 -> '_weak1` 是什么？为什么它不是通常的 `'a -> 'a`？

<!--
The answer has to do with a particularly tricky interaction between polymorphism
and mutability. In a later chapter on interpreters, we'll learn how type
inference works, and at that point we'll be able to explain the problem in
detail. In short, allowing the type `'a -> 'a` for that ref would lead to the
possibility of programs that crash at run time because of type errors.
-->

答案与多态性和可变性之间一个特别棘手的交互有关。在后面关于解释器的章节中，我们将学习【类型推断|Type Inference】是如何工作的，届时我们将能够详细解释这个问题。简而言之，允许该引用具有 `'a -> 'a` 类型可能会导致程序在运行时因类型错误而崩溃。

<!--
For now, think about it this way: although the *value* stored in a ref cell is
permitted to change, the *type* of that value is not. And if OCaml gave
`ref (fun x -> x)` the type `('a -> 'a) ref`, then that cell could first store
`fun x -> x + 1 : int -> int` but later store
`fun x -> s ^ "!" : string -> string`. That would be the kind of change in type
that is not allowed.
-->

目前，可以这样理解：尽管存储在引用单元中的**值**允许改变，但该值的**类型**不允许改变。如果 OCaml 给 `ref (fun x -> x)` 赋予类型 `('a -> 'a) ref`，那么该单元可以先存储 `fun x -> x + 1 : int -> int`，但随后又存储 `fun x -> s ^ "!" : string -> string`。这将是一种不被允许的类型变化。

<!--
So OCaml uses *weak type variables* to stand for unknown but not polymorphic
types. These variables always start with `_weak`. Essentially, type inference
for these is just not finished yet. Once you give OCaml enough information, it
will finish type inference and replace the weak type variable with the actual
type:
-->

因此 OCaml 使用【弱类型变量|Weak Type Variable】来表示未知但非多态的类型。这些变量总是以 `_weak` 开头。本质上，针对这些变量的类型推断还没有完成。一旦你给 OCaml 足够的信息，它就会完成类型推断，并用实际类型替换弱类型变量：

```{code-cell} ocaml
!fact0
```

```{code-cell} ocaml
!fact0 1
```

```{code-cell} ocaml
!fact0
```

<!--
After the application of `!fact0` to `1`, OCaml now knows that the function
is meant to have type `int -> int`. So from then on, that's the only type
at which it can be used. It can't, for example, be applied to a string.
-->

在将 `!fact0` 应用于 `1` 之后，OCaml 现在知道该函数的类型应该是 `int -> int`。因此从那时起，这就是它唯一可以使用的类型。例如，它不能被应用于字符串。

```{code-cell} ocaml
:tags: ["raises-exception"]
!fact0 "camel"
```

<!--
If you would like to learn more about weak type variables right now, take a look
at Section 2 of [*Relaxing the value restriction*][relaxing] by Jacques
Garrigue, or [this section][weak] of the OCaml manual.
-->

如果你现在就想了解更多关于弱类型变量的知识，请参阅 Jacques Garrigue 的论文 [*Relaxing the value restriction*][relaxing] 第 2 节，或 OCaml 手册的[这一节][weak]。

[relaxing]: https://caml.inria.fr/pub/papers/garrigue-value_restriction-fiwflp04.pdf
[weak]: https://ocaml.org/manual/polymorphism.html

<!--
## Physical Equality
-->

## 物理相等性

<!--
OCaml has two equality operators, physical equality and structural equality. The
[documentation][stdlib] of `Stdlib.(==)` explains physical equality:
-->

OCaml 有两个相等运算符：【物理相等性|Physical Equality】和【结构相等性|Structural Equality】。`Stdlib.(==)` 的[文档][stdlib]解释了物理相等性：

<!--
> `e1 == e2` tests for physical equality of `e1` and `e2`. On mutable types such
> as references, arrays, byte sequences, records with mutable fields and objects
> with mutable instance variables, `e1 == e2` is `true` if and only if physical
> modification of `e1` also affects `e2`. On non-mutable types, the behavior of
> `( == )` is implementation-dependent; however, it is guaranteed that
> `e1 == e2` implies `compare e1 e2 = 0`.
-->

> `e1 == e2` 测试 `e1` 和 `e2` 的物理相等性。对于可变类型（如引用、数组、字节序列、带有可变字段的记录体以及带有可变实例变量的对象），`e1 == e2` 为 `true` 当且仅当对 `e1` 的物理修改也会影响 `e2`。对于非可变类型，`( == )` 的行为取决于具体实现；但是，保证 `e1 == e2` 蕴含 `compare e1 e2 = 0`。

[stdlib]: https://ocaml.org/api/Stdlib.html

<!--
One interpretation could be that `==` should be used only when comparing refs
(and other mutable data types) to see whether they point to the same location in
memory. Otherwise, don't use `==`.
-->

一种理解是，`==` 应该仅在比较引用（及其他可变数据类型）以查看它们是否指向内存中的同一位置时使用。否则，不要使用 `==`。

<!--
Structural equality is also explained in the documentation of `Stdlib.(=)`:
-->

`Stdlib.(=)` 的文档也解释了结构相等性：

<!--
> `e1 = e2` tests for structural equality of `e1` and `e2`. Mutable structures
> (e.g. references and arrays) are equal if and only if their current contents
> are structurally equal, even if the two mutable objects are not the same
> physical object. Equality between functional values raises `Invalid_argument`.
> Equality between cyclic data structures may not terminate.
-->

> `e1 = e2` 测试 `e1` 和 `e2` 的结构相等性。可变结构（例如引用和数组）相等当且仅当它们的当前内容在结构上相等，即使这两个可变对象并非同一个物理对象。函数值之间的相等性比较会引发 `Invalid_argument`。循环数据结构之间的相等性比较可能不会终止。

<!--
Structural equality is usually what you want to test. For refs, it checks
whether the contents of the memory location are equal, regardless of whether
they are the same location.
-->

结构相等性通常才是你想要测试的。对于引用，它检查内存位置的内容是否相等，而不管它们是否是同一个位置。

<!--
The negation of physical equality is `!=`, and the negation of structural
equality is `<>`. This can be hard to remember.
-->

物理相等性的否定是 `!=`，而结构相等性的否定是 `<>`。这可能有点难以记住。

<!--
Here are some examples involving equality and refs to illustrate the difference
between structural equality (`=`) and physical equality (`==`):
-->

下面是一些涉及相等性和引用的示例，用于说明结构相等性（`=`）和物理相等性（`==`）之间的区别：

```{code-cell} ocaml
let r1 = ref 42
let r2 = ref 42
```

<!--
A ref is physically equal to itself, but not to another ref that is a different
location in memory:
-->

一个引用与它自身在物理上相等，但与另一个位于不同内存位置的引用不相等：

```{code-cell} ocaml
r1 == r1
```
```{code-cell} ocaml
r1 == r2
```
```{code-cell} ocaml
r1 != r2
```

<!--
Two refs that are at different locations in memory but store structurally
equal values are themselves structurally equal:
-->

位于不同内存位置但存储着结构相等的值的两个引用，它们本身在结构上是相等的：

```{code-cell} ocaml
r1 = r1
```
```{code-cell} ocaml
r1 = r2
```
```{code-cell} ocaml
r1 <> r2
```

<!--
Two refs that store structurally unequal values are themselves structurally
unequal:
-->

存储着结构不相等的值的两个引用，它们本身在结构上是不相等的：

```{code-cell} ocaml
ref 42 <> ref 43
```

<!--
## Example: Singly-linked Lists
-->

## 示例：单链表

<!--
OCaml's built-in singly-linked lists are functional, not imperative. But we can
code up imperative singly-linked lists, of course, with refs. (We could also use
the pointers we invented above, but that only makes the code more complicated.)
-->

OCaml 内置的【单链表|Singly-Linked List】是函数式的，而非命令式的。但我们当然可以用引用来编写命令式的单链表。（我们也可以使用上面发明的指针，但这只会让代码更加复杂。）

<!--
We start by defining a type `'a node` for nodes of a list that contains values
of type `'a`.  The `next` field of a node is itself another list.
-->

我们首先为包含 `'a` 类型值的列表节点定义一个类型 `'a node`。节点的 `next` 字段本身是另一个列表。

```{code-cell} ocaml
(** An ['a node] is a node of a mutable singly-linked list. It contains a value
    of type ['a] and a link to the [next] node. *)
type 'a node = { next : 'a mlist; value : 'a }

(** An ['a mlist] is a mutable singly-linked list with elements of type ['a].
    The [option] represents the possibility that the list is empty.
    RI: The list does not contain any cycles. *)
and 'a mlist = 'a node option ref
```

<!--
To create an empty list, we simply return a ref to `None`:
-->

要创建一个空列表，我们只需返回一个指向 `None` 的引用：

```{code-cell} ocaml
(** [empty ()] is an empty singly-linked list. *)
let empty () : 'a mlist = ref None
```

<!--
Note the type of `empty`: instead of being a value, it is now a function. This
is typical of functions that create mutable data structures. At the end of this
section, we'll return to why `empty` *has* to be a function.
-->

注意 `empty` 的类型：它现在是一个函数，而非一个值。这对于创建可变数据结构的函数来说很典型。在本节末尾，我们将回来讨论为什么 `empty` **必须**是一个函数。

<!--
Inserting a new first element just requires creating a new node, linking from
it to the original list, and mutating the list:
-->

插入一个新的首元素只需要创建一个新节点，将其链接到原列表，并修改该列表：

```{code-cell} ocaml
(** [insert_first lst v] mutates mlist [lst] by inserting value [v] as the
    first value in the list. *)
let insert_first (lst : 'a mlist) (v : 'a) : unit =
  lst := Some { next = ref !lst; value = v }
```

<!--
Again, note the type of `insert_first`. Rather than returning an `'a mlist`, it
returns `unit`. This again is typical of functions that modify mutable data
structures.
-->

再次注意 `insert_first` 的类型。它没有返回 `'a mlist`，而是返回 `unit`。这同样是修改可变数据结构的函数的典型特征。

<!--
In both `empty` and `insert_first`, the use of `unit` makes the functions more
like their equivalents in an imperative language. The constructor for an empty
list in Java, for example, might not take any arguments (which is equivalent to
taking `unit`). And the `insert_first` operation for a Java linked list might
return `void`, which is equivalent to returning `unit`.
-->

在 `empty` 和 `insert_first` 中，使用 `unit` 都让这些函数更像是它们在命令式语言中的等价物。例如，Java 中空列表的构造器可能不接受任何参数（等效于接受 `unit`）。而 Java 链表的 `insert_first` 操作可能返回 `void`（等效于返回 `unit`）。

<!--
Finally, here's a conversion function from our new mutable lists to
OCaml's built-in lists:
-->

最后，这是一个将我们的新可变列表转换为 OCaml 内置列表的转换函数：

```{code-cell} ocaml
(** [to_list lst] is an OCaml list containing the same values as [lst]
    in the same order. Not tail recursive. *)
let rec to_list (lst : 'a mlist) : 'a list =
  match !lst with None -> [] | Some { next; value } -> value :: to_list next
```

<!--
Now we can see mutability in action:
-->

现在我们可以看到可变性的实际效果了：

```{code-cell} ocaml
let lst0 = empty ();;
let lst1 = lst0;;
insert_first lst0 1;;
to_list lst1;;
```

<!--
The change to `lst0` mutates `lst1`, because they are aliases.
-->

对 `lst0` 的更改修改了 `lst1`，因为它们是别名。

<!--
**The type of `empty`.** Returning to `empty`, why must it be a function? It
might seem as though we could define it more simply as follows:
-->

**`empty` 的类型。** 回到 `empty`，为什么它必须是一个函数？似乎我们可以更简单地将其定义如下：

```{code-cell} ocaml
let empty = ref None
```

<!--
But now there is only ever *one* ref that gets created, hence there is only one
list ever in existence:
-->

但现在永远只有**一个**引用被创建出来，因此永远只有一个列表存在：

```{code-cell} ocaml
let lst2 = empty;;
let lst3 = empty;;
insert_first lst2 2;;
insert_first lst3 3;;
to_list lst2;;
to_list lst3;;
```

<!--
Note how the mutations affect both lists, because they are both aliases
for the same ref.
-->

注意这些修改如何同时影响了两个列表，因为它们都是同一个引用的别名。

<!--
By correctly making `empty` a function, we guarantee that a new ref is
returned every time an empty list is created.
-->

通过正确地将 `empty` 设为函数，我们保证了每次创建空列表时都会返回一个新的引用。

```{code-cell} ocaml
let empty () = ref None
```

<!--
It really doesn't matter what argument that function takes, since it will
never use it.  We could define it as any of these in principle:
-->

该函数接受什么参数其实并不重要，因为它永远不会使用该参数。原则上我们可以将其定义为以下任意一种：

```{code-cell} ocaml
let empty _ = ref None
let empty (b : bool) = ref None
let empty (n : int) = ref None
(* etc. *)
```

<!--
But the reason we prefer `unit` as the argument type is to indicate to the
client that the argument value is not going to be used. After all, there's
nothing interesting that the function can do with the unit value. Another way to
think about that would be that a function whose input type is `unit` is like a
function or method in an imperative language that takes in no arguments. For
example, in Java a linked list class could have a constructor that takes no
arguments and creates an empty list:
-->

但我们之所以倾向于将 `unit` 作为参数类型，是为了向客户端表明参数值不会被使用。毕竟，函数无法用 unit 值做任何有趣的事情。另一种理解方式是，输入类型为 `unit` 的函数就像命令式语言中不接受任何参数的函数或方法。例如，在 Java 中，链表类可以有一个不接受任何参数并创建空列表的构造器：

```java
class LinkedList {
  /** Returns an empty list. */
  LinkedList() { ... }
}
```

<!--
**Mutable values.** In `mlist`, the nodes of the list are mutable, but the
values are not.  If we wanted the values also to be mutable, we can make
them refs too:
-->

**可变值。** 在 `mlist` 中，列表的节点是可变的，但值是不可变的。如果我们希望值也是可变的，也可以把它们设为引用：

```{code-cell} ocaml
:tags: ["hide-output"]
type 'a node = { next : 'a mlist; value : 'a ref }
and 'a mlist = 'a node option ref

let empty () : 'a mlist = ref None

let insert_first (lst : 'a mlist) (v : 'a) : unit =
  lst := Some { next = ref !lst; value = ref v }

let rec set (lst : 'a mlist) (n : int) (v : 'a) : unit =
  match (!lst, n) with
  | None, _ -> invalid_arg "out of bounds"
  | Some { value }, 0 -> value := v
  | Some { next }, _ -> set next (n - 1) v

let rec to_list (lst : 'a mlist) : 'a list =
  match !lst with None -> [] | Some { next; value } -> !value :: to_list next
```

<!--
Now rather than having to create new nodes if we want to change a value,
we can directly mutate the value in a node:
-->

现在，如果我们想改变一个值，不必创建新节点，而是可以直接修改节点中的值：

```{code-cell} ocaml
let lst = empty ();;
insert_first lst 42;;
insert_first lst 41;;
to_list lst;;
set lst 1 43;;
to_list lst;;
```
