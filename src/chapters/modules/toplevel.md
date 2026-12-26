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
# Modules and the Toplevel
-->

# 模块与顶层环境

```{note}
<!--
The video below uses the legacy build system, ocamlbuild, rather than the new
build system, dune. Some of the details change with dune, as described in the
text below.
-->

下面的视频使用的是旧版构建系统 ocamlbuild，而非新版构建系统 dune。
如下文所述，使用 dune 时某些细节会有所不同。
```

{{ video_embed | replace("%%VID%%", "4yo-04VVzIw")}}

<!--
There are several pragmatics involving modules and the toplevel that are
important to master to use the two together effectively.
-->

为了有效地结合使用模块和顶层环境，有几个实用技巧需要掌握。

<!--
## Loading Compiled Modules
-->

## 加载已编译的模块

<!--
Compiling an OCaml file produces a module having the same name as the file, but
with the first letter capitalized. These compiled modules can be loaded into the
toplevel using `#load`.
-->

编译一个 OCaml 文件会生成一个与文件同名的模块，只是首字母变为大写。
这些已编译的模块可以使用 `#load` 加载到顶层环境中。

<!--
For example, suppose you create a file called `mods.ml`, and put the following
code in it:
-->

例如，假设你创建了一个名为 `mods.ml` 的文件，并在其中放入以下代码：

```ocaml
let b = "bigred"
let inc x = x + 1
module M = struct
  let y = 42
end
```

<!--
Note that there is no `module Mods = struct ... end` around that. The code is at
the topmost level of the file, as it were.
-->

请注意，这段代码外围并没有包裹 `module Mods = struct ... end`。
代码可以说是直接位于文件的最顶层。

<!--
Then suppose you type `ocamlc mods.ml` to compile it. One of the newly-created
files is `mods.cmo`: this is a <u>c</u>ompiled <u>m</u>odule <u>o</u>bject file,
aka bytecode.
-->

接着假设你输入 `ocamlc mods.ml` 来编译它。新生成的文件之一是 `mods.cmo`：
这是一个已编译模块目标文件（<u>c</u>ompiled <u>m</u>odule <u>o</u>bject file），
即字节码。

<!--
You can make this bytecode available for use in the toplevel with the following
directives. Recall that the `#` character is required in front of a directive.
It is not part of the prompt.
-->

你可以通过以下指令使该字节码在顶层环境中可用。
请记住，指令前面必须加上 `#` 字符，它并不是提示符的一部分。

```ocaml
# #load "mods.cmo";;
```

<!--
That directive loads the bytecode found in `mods.cmo`, thus making a module
named `Mods` available to be used. It is exactly as if you had entered this
code:
-->

该指令加载 `mods.cmo` 中的字节码，从而使一个名为 `Mods` 的模块可供使用。
这与你输入以下代码的效果完全相同：

```{code-cell} ocaml
module Mods = struct
  let b = "bigred"
  let inc x = x + 1
  module M = struct
    let y = 42
  end
end
```

<!--
Both of these expressions will therefore evaluate successfully:
-->

因此，以下两个表达式都将成功求值：

```{code-cell} ocaml
Mods.b;;
Mods.M.y;;
```

<!--
But this will fail:
-->

但下面这个将会失败：

```{code-cell} ocaml
:tags: ["raises-exception"]
inc
```

<!--
It fails because `inc` is in the namespace of `Mods`.
-->

它之所以失败，是因为 `inc` 位于 `Mods` 的命名空间中。

```{code-cell} ocaml
Mods.inc
```

<!--
Of course, if you open the module, you can directly name `inc`:
-->

当然，如果你打开该模块，就可以直接使用 `inc` 这个名字：

```{code-cell} ocaml
open Mods;;
inc;;
```

<!--
## Dune
-->

## Dune

<!--
Dune provides a command to make it easier to start utop with libraries already
loaded. Suppose we add this dune file to the same directory as `mods.ml`:
-->

Dune 提供了一个命令，可以更方便地在已加载库的情况下启动 utop。
假设我们在与 `mods.ml` 相同的目录下添加这个 dune 文件：

```text
(library
 (name mods))
```

<!--
That tells dune to build a library named `Mods` out of `mods.ml` (and any other
files in the same directory, if they existed).  Then we can run this command
to launch utop with that library already loaded:
-->

这告诉 dune 根据 `mods.ml`（以及同一目录下的其他文件，如果存在的话）构建一个名为 `Mods` 的库。
然后我们可以运行以下命令，在已加载该库的情况下启动 utop：

```console
$ dune utop
```

<!--
Now right away we can access components of `Mods` without having to issue
a `#load` directive:
-->

现在我们无需执行 `#load` 指令，就可以立即访问 `Mods` 的组件：

```{code-cell} ocaml
Mods.inc
```

<!--
The `dune utop` command accepts a directory name as an argument if you want to
load libraries in a particular subdirectory of your source code.
-->

如果你想加载源代码特定子目录中的库，`dune utop` 命令接受一个目录名作为参数。

<!--
## Initializing the Toplevel
-->

## 初始化顶层环境

<!--
If you are doing a lot of testing of a particular module, it can be annoying to
have to type directives every time you start utop. You really want to initialize
the toplevel with some code as it launches, so that you don't have to keep
typing that code.
-->

如果你正在对某个特定模块进行大量测试，每次启动 utop 时都要输入指令会很烦人。
你肯定希望在顶层环境启动时用某些代码对其进行初始化，这样就不必反复输入这些代码了。

<!--
The solution is to create a file in the working directory and call that file
`.ocamlinit`. Note that the `.` at the front of that filename is required and
makes it a [hidden file][hidden] that won't appear in directory listings unless
explicitly requested (e.g., with `ls -a`). Everything in `.ocamlinit` will be
processed by utop when it loads.
-->

解决办法是在工作目录中创建一个名为 `.ocamlinit` 的文件。
请注意，文件名开头的 `.` 是必需的，它会使该文件成为一个[隐藏文件][hidden]，
除非明确指定（例如使用 `ls -a`），否则不会出现在目录列表中。
utop 加载时会处理 `.ocamlinit` 中的所有内容。

[hidden]: https://en.wikipedia.org/wiki/Hidden_file_and_hidden_directory

<!--
For example, suppose you create a file named `.ocamlinit` in the same directory
as `mods.ml`, and in that file put the following code:
-->

例如，假设你在与 `mods.ml` 相同的目录下创建了一个名为 `.ocamlinit` 的文件，
并在其中放入以下代码：

```ocaml
open Mods;;
```

<!--
Now restart utop with `dune utop`. All the names defined in `Mods` will already
be in scope. For example, these will both succeed:
-->

现在使用 `dune utop` 重启 utop。`Mods` 中定义的所有名称都将已经在作用域内。
例如，以下两句都会成功：

```{code-cell} ocaml
inc;;
M.y;;
```

<!--
## Requiring Libraries
-->

## 引入库

<!--
Suppose you wanted to experiment with some OUnit code in utop. You can't
actually open it:
-->

假设你想在 utop 中试验一些 OUnit 代码。实际上你无法直接打开它：

```{code-cell} ocaml
:tags: ["raises-exception"]
open OUnit2;;
```

<!--
The problem is that the OUnit library hasn't been loaded into utop yet. It can
be with the following directive:
-->

问题在于 OUnit 库尚未加载到 utop 中。可以通过以下指令加载它：

```{code-cell} ocaml
:tags: ["remove-cell"]
#use "topfind";;
```

```{code-cell} ocaml
:tags: ["remove-output"]
#require "ounit2";;
```

<!--
Now you can successfully load your own module without getting an error.
-->

现在你可以成功加载自己的模块而不会报错了。

```ocaml
open OUnit2;;
```

<!--
MRC 8/12/21: I don't think we need this section anymore.  `dune utop` takes
  care of recursive loads automatically, and none of the assignments needs
  this functionality.  Moreover, we can't actually demo this easily without
  ocamlbuild.  We'd have to use ocamlc or set up a kind of strange dune
  hierarchy.  So I'm commenting out now, with the intent of deleting in a year
  or so if all is going well.

## Dependencies

When compiling a file, the build system automatically figures out which other
files it depends on and recompiles those as necessary. The toplevel, however, is
not as sophisticated: you have to make sure to load all the dependencies of a
file.

Suppose you have a file named `mods2.ml` in the same directory as `mods.ml`
from above, and `mods2.ml` contains this code:

```ocaml
open Mods
let x = inc 0
```

If you run `ocamlbuild -pkg ounit2 mods2.byte`, the compilation will succeed.
You don't have to name `mods.byte` on the command line, even though `mods2.ml`
depends on the module `Mod`. The build system is smart that way.

Also suppose that `.ocamlinit` contains exactly the following:

```ocaml
#directory "_build";;
#require "ounit2";;
```

If you restart utop and try to load `mods2.cmo`, you will get an error:

```text
# #load "mods2.cmo";;
Error: Reference to undefined global `Mods'
```

The problem is that the toplevel does not automatically load the modules that
`Mods2` depends upon. There are two ways to solve this problem.
First, you can manually load the dependencies, like this:

```ocaml
# #load "mods.cmo";;
# #load "mods2.cmo";;
```

Second, you could instead tell the toplevel to load `Mods2` and recursively
to load everything it depends on:

```ocaml
# #load_rec "mods2.cmo";;
```

And that is probably the better solution.
-->

<!--
## Load vs Use
-->

## Load 与 Use 的对比

<!--
There is a big difference between `#load`-ing a compiled module file and
`#use`-ing an uncompiled source file. The former loads bytecode and makes it
available for use. For example, loading `mods.cmo` caused the `Mod` module to be
available, and we could access its members with expressions like `Mod.b`. The
latter (`#use`) is *textual inclusion*: it's like typing the contents of the
file directly into the toplevel. So using `mods.ml` does **not** cause a `Mod`
module to be available, and the definitions in the file can be accessed
directly, e.g., `b`.
-->

使用 `#load` 加载已编译的模块文件与使用 `#use` 加载未编译的源文件之间有着很大的区别。
前者加载字节码并使其可供使用。例如，加载 `mods.cmo` 会使 `Mod` 模块可用，
我们可以用 `Mod.b` 这样的表达式访问其成员。
后者（`#use`）则是【文本包含|Textual Inclusion】：
它就像直接将文件内容键入顶层环境一样。
因此，使用 `mods.ml` **不会**使 `Mod` 模块可用，而是可以直接访问文件中的定义，例如 `b`。

<!--
For example, in the following interaction, we can directly refer to `b` but
cannot use the qualified name `Mods.b`:
-->

例如，在下面的交互中，我们可以直接引用 `b`，但不能使用限定名 `Mods.b`：

```text
# #use "mods.ml"

# b;;
val b : string = "bigred"

# Mods.b;;
Error: Unbound module Mods
```

<!--
Whereas in this interaction the situation is reversed:
-->

而在下面这个交互中，情况正好相反：

```text
# #directory "_build";;
# #load "mods.cmo";;

# Mods.b;;
- : string = "bigred"

# b;;
Error: Unbound value b
```

<!--
So when you're using the toplevel to experiment with your code, it's often
better to work with `#load` rather than `#use`. The `#load` directive accurately
reflects how your modules interact with each other and with the outside world.
-->

因此，当你使用顶层环境试验代码时，通常最好使用 `#load` 而非 `#use`。
`#load` 指令准确地反映了你的模块如何相互交互以及如何与外部世界交互。
