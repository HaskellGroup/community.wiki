[original](https://github.com/kowainik/kowainik.github.io/blob/develop/posts/2018-06-21-haskell-build-tools.md)

author: Dmitrii Kovanikov

# Haskell: Build Tools

该文描述了两种管理和构建 Haskell 项目的主要方式，分别是使用 `cabal` 和 `stack` 构建工具。
该文无意取代这两者任一之文档，亦非想囊括涵盖所有构建 Haskell 项目的方式方法。
而是意图竭尽所能地给予初学者在如何创建以及构建一个简单的项目时以明确的操作步骤。目标是消除其迷思，尤以初涉 Haskell 者为要。
虽然文档对于获取深层次的理解最有裨益，但偶尔你也需要一些更直给的内容把事情搞定。

## 简介

Haskell 是一门编译型语言，而同时也有自己的解释器。使用解释器你可以对 [Hackage](https://hackage.haskell.org/) 
(Haskell 集中包管理仓库) 中的一些包进行实验。这既可以在一个小的单个文件中进行，
也可以在一个叫做 `ghci` 的交互式的 REPL 环境下操作。但是对于一些大项目而言，最好还是把源代码按照模块的方式来进行组织，
这样更有利于维护。像 `cabal` 和 `stack` 这样的构建工具就是帮助你管理该构建过程的。

Hackage 上有着大量的库，你并不一定会顺利地就找到所需要的那个合适的函数。幸运的是你可以使用 [hoogle](https://hoogle.haskell.org/) 通过名称或类型进行搜索。即便如此，Haskell 又有多个构建工具，而选择用其中哪一个也是一个头痛的问题。本文会重点讲述这其中的两个工具：

1. `cabal-install`
    * 文档: [https://www.haskell.org/cabal/users-guide/](https://www.haskell.org/cabal/users-guide/)
2. `stack`
    * 文档: [https://docs.haskellstack.org/en/stable/README/](https://docs.haskellstack.org/en/stable/README/)

之所以选择这俩是因为它们最为流行的同时也很成熟。我不会冒然说其中哪一个更好，而是会告诉你两者在包开发过程中的整体思路是怎样的。
很希望在阅读完本文后你能自己选择更适合你的那一个。

## Cabal

`cabal` 这个词在 Haskell 中算是在语意上进行重载了。在 Haskell 中，`cabal` 可以指：

1. `cabal-install`
   * Haskell 项目的构建工具
2. 以 `.cabal` 为后缀的文件格式
   * 比如 `foo` 这个包其配置信息(模块、依赖、元信息等) 必须被写入一个叫做 `foo.cabal` 的文件，且使用符合 `cabal-install` 命令可读的特定语法
3. Haskell 的一个库 [`Cabal`](http://hackage.haskell.org/package/Cabal)
   * 一个库， `cabal-install` 用其对 `.cabal` 格式文件实现了一个解析器

**务请不要在没有上下文的情况下使用 "CABAL" 一词！**

在本文中，当我没有明确指明时，`cabal` 则是指 `cabal-install`。

### 安装

#### Ubuntu

最新版本的 `cabal` 和 `ghc` 都可以通过 `hvr/ghc` PPA 来安装：

* [https://launchpad.net/~hvr/+archive/ubuntu/ghc](https://launchpad.net/~hvr/+archive/ubuntu/ghc)

使用如下命令进行安装：

```shell
$ sudo add-apt-repository ppa:hvr/ghc
$ sudo apt update
$ sudo apt install ghc-8.4.3 cabal-install-head
```

> **提示:** 最好还是要安装 `cabal` HEAD 的版本，因其对我们接下来将用到的使用 `cabal` 来构建项目的命令有更好的支持。

你可以如下这般来检查一番安装好的这些预编译二进制的版本：

```shell
$ /opt/ghc/bin/ghc --version
The Glorious Glasgow Haskell Compilation System, version 8.4.3
$ /opt/ghc/bin/cabal --version
cabal-install version 2.3.0.0
compiled using version 2.3.0.0 of the Cabal library
```

为了使开发时操作起来更方便，你还是要把这些二进制可执行文件加入到当前 `$PATH` 环境变量里：

```shell
$ echo 'export PATH="$PATH:/opt/ghc/bin"' >> ~/.profile
$ . ~/.profile
```

#### mac OS

在 macOS 上获取 `cabal` 命令的话还是使用 [`brew`](https://brew.sh/) 就好：

```
$ brew install ghc cabal-install
```
如果你想在 macOS 上使用多个版本的 GHC，你会发现这个精炼的 `haskell-on-macos.py` 脚本很好用：

* [https://haskell.futurice.com/](https://haskell.futurice.com/)

#### Windows

对于 Windows 的话安装 `cabal` 以及 `ghc` 最简便的方式是安装 Haskell Platform，你可以按照如下链接中的指南进行安装：

* [https://www.haskell.org/platform/](https://www.haskell.org/platform/)

另外你也可以使用 `chocolatey`, 一个针对 Windows 的包管理器：

* [https://chocolatey.org/packages/ghc](https://chocolatey.org/packages/ghc)

### 初始化项目

通过运行 `cabal init` 命令来初始化一个新的项目。Cabal 将通过一个交互式过程来指引你操作，同时会问你几个有关项目目录结构方面的问题。

```shell
$ mkdir cabal-example # 创建项目目录
$ cd cabal-example    # 进入到该文件夹
$ cabal init          # 在该目录下初始化项目
```

作为替代方案，你也可以选择 [`summoner`](https://github.com/kowainik/summoner) 这个工具。`summoner` 会为你生成比 `cabal init` 命令更多的内容，而且还不会问你一堆啰嗦的问题。或许你的第一个 Haskell 项目还是用 `cabal init` 比较好，因为 `summoner` 毕竟要先安装好才能用的。

### 项目结构

比如说你准备创建 `cabal-example` 这个项目，选择 `src` 作为源代码的目录。

在你使用 `cabal-example` 作为名字，选择构建一个 `Library`，同时把 `src/` 作为源代码目录来初始化一个包项目之后，你会得到如下的目录结构：

```shell
$ tree cabal-example
cabal-example/
├── ChangeLog.md
├── LICENSE
├── Setup.hs
├── src/
└── cabal-example.cabal

1 directory, 4 files
```

`cabal-example.cabal` 描述了你这个包项目的结构。你要把你的源码放到 `src/` 这个文件夹里。不必关心那个 `Setup.hs` 文件，它大多时候基本没啥用，可以完全无视或是直接删了就完了。

### 构建项目

要构建这个项目，你得有几行代码才行。我们就在 `src/` 下面创建一个 `Dummy.hs` 文件，写入如下内容：

```haskell
module Dummy where

inc :: Int -> Int
inc x = x + 1
```

然后把 `cabal-example.cabal` 中的这一行:

```cabal
  -- exposed-modules:
```

替换为:

```cabal
  exposed-modules: Dummy
```

这是告诉 `cabal` 该模块现在是你这个包的一部分。

然后你需要更新一下 Hackage 的索引，这样的话 `cabal` 会获取到 Haskell 所有包的最新版本。为此你需要在项目根目录运行如下命令：

```shell
$ cabal new-update
```

你只能在如下情形之一时执行此命令：

1. 尚未运行过此命令；
2. 你删除过 `~/.cabal` 这个文件夹；
3. 在你上次执行过 `cabal new-update` 命令后，你想使用其中一个库的更新一些的版本；

> **提示:** 当构建依赖时出现了一些莫名其妙的错误(比如那些骇人的 linker 错误)， 这时删除 `~/.cabal` 文件夹可能会有效。

最后到了真正构建这个包的这一步了，执行命令：

```shell
$ cabal new-build
```

> **重要提示:** `cabal` 还有两个**不带** `new-` 这个前缀的命令：`build` 和 `update`。千万莫用这两个命令！要用带 `new-` 前缀的：它们工作的更好些。实现一个合适的构建工具的确是一个艰难的任务，不是一下子就能很清晰地认识到如何把事情搞定。但这也不是说一旦你又找到一个更好的方式时依然把它实现在旧的接口上。包的作者们要为其用户多考虑：使用老套路构建包的人们还是可以继续使用，同时也用 `new-` 前缀的新命令提供了更正确的方式。在 `cabal-3.0` 版本中会用新的命令替换掉老的命令，同时这些前缀也就被移除了。 

### 添加依赖

所有的依赖都应该在 `.cabal` 配置文件的 `build-depends` 条目下指定。每一个新的包都默认把 `base` 库作为一个依赖。但是在 Hackage 上可是有大量可用的包！举个例子说，要处理随机数的话我们可以用 [`random`](https://hackage.haskell.org/package/random) 这个包。为此你需要在 `.cabal` 文件中如下这般修改 `build-depends` 这一栏：

```cabal
  build-depends:       base >=4.11 && <4.12, random
```

然后我们就可以来用该包中的任何函数啦！

```haskell
module Dummy where

import System.Random (randomRIO)

inc :: Int -> Int
inc x = x + 1

dice :: IO Int
dice = randomRIO (1, 6)
```

之后执行 `cabal new-build` 以确保所有的内容再次完成构建。

> **提示:** 一个包通常都是以一个相同的名称但多个版本的形式存在。你会发现在你的 `.cabal` 文件里会为 `base` 这个包指定其版本界限。如果你有大量的包依赖没有明确给出版本限定，`cabal` 或许不能完成项目的构建，因其无从知晓该为这些包选哪一个版本为好。

### REPL

好啦，我们写了两个函数。然后要不要测试一下？前面提到过 `ghc` 有一个交互式的编译器。你可以通过如下的命令启动它：

```shell
$ cabal new-repl
```

然后在 REPL 中运行我们刚写的代码：

```haskell
ghci> inc 64
65
ghci> dice
2
ghci> dice
1
ghci> :q
Leavning GHCi.
$
```

可能每次执行 `dice` 函数并不会看到其输出相同的数字，但你还是有 `1/36` 的几率会看到它会输出相同的数字。

### 添加可执行文件

Evaluating functions in REPL is really fun! But usually programs are implemented
to be used as executables later. As I mentioned earlier Haskell is a compiled
language so you can have native binary. To do this you need to add `executable`
to the `.cabal` file.
在 REPL 下执行函数可谓其乐无穷啊！但程序通常都是实现成可执行文件的形式以做后用。前面也提到了 Haskell 是可编译语言，所以你可以生成原生的二进制文件。为此你需要在 `.cabal` 文件中添加 `executable` 配置。

> **提示:** 在 cabal 格式规范中，诸如 `library`, `executable` 及其它的这些顶级区域部分的配置被称作 _stanza_。

我们通过在 `.cabal` 配置文件的结尾处添加如下的几行来说明一下如何配置一个可执行文件的这一部分(stanza)。

```haskell
executable my-exe
  main-is:             Main.hs
  build-depends:       base, cabal-example
  default-language:    Haskell2010
```

> **提示:** 我们把 `cabal-example` 添加到 `build-depends`，这样就可以使用来自 `library` 定义部分的函数了。此处不必为 `base` 添加版本限定，因其可以从 `cabal-example` 中获取到。

接下来我们需要在项目根目录创建 `Main.hs` 文件。该文件除了必须包含一个 `main :: IO ()` 的函数外，其余的你想写啥都如君所愿的往里面写就是。发挥你的想象力吧！我反正就随便写了这么几行：

```haskell
module Main where

import Dummy (dice)

main :: IO ()
main = do
  putStrLn "777"
  n <- dice
  print n
```

我们给可执行文件起了个 `my-exe` 的名字，所以可以通过执行 `cabal new-exec` 命令来启动它：

```shell
$ cabal new-build # 在对项目做了修改后不要忘了重新执行构建
$ cabal new-exec my-exe
```

恭喜你，你刚刚运行了你的首个 Haskell 程序！

推荐一个更详细同时也是对初学者友好的 `cabal` 入门播客：

* [https://haskell-at-work.com/episodes/2018-05-13-introduction-to-cabal.html](https://haskell-at-work.com/episodes/2018-05-13-introduction-to-cabal.html)

## Stack

即便你只是对使用 `stack` 更感兴趣，你还是应该先读下 `cabal` 那一节，因为我在接下来的一些部分里会用到它。

### 安装

You can find instructions for how to build `stack` at the beginning of the
`stack` documentation:

* [https://docs.haskellstack.org/en/stable/README/#how-to-install](https://docs.haskellstack.org/en/stable/README/#how-to-install)

You don't need to install `ghc` separately since `stack` will download a
suitable compiler version for you.

#### Unix

Installing `stack` on any unix system is really easy:

```shell
$ curl -sSL https://get.haskellstack.org/ | sh
```

#### Windows

For Windows, you can download the official binary directly from the website:

* [https://docs.haskellstack.org/en/stable/install_and_upgrade/#windows](https://docs.haskellstack.org/en/stable/install_and_upgrade/#windows)

### 初始化项目

To create a new project named `stack-example` you run:

```shell
$ stack new stack-example
```

> **NOTE:** To successfully finish the project initialization with `stack` your
> working machine should have an internet connection since offline mode has not
> been implemented yet.

Unlike `cabal init` command `stack new` doesn't ask you any questions. It just
creates the project according to a default template. However, you can specify an
existing template (or even create your own one):

* [commercialhaskell/stack-templates](https://github.com/commercialhaskell/stack-templates)

Alternatively you can use the [`summoner`](https://github.com/kowainik/summoner)
tool to create your projects. Any `stack` template describes a static project
hierarchy with only simple configurable metadata like _user name_. But sometimes
you might want more, like the ability to add `benchmarks` stanza to your
package. Generally, you don't want to have multiple templates that are just
slightly different versions of one major template. `summoner` can also
automatically create a GitHub repository for your new project, so it is
somewhere in between the `cabal init` and `stack` templates, but with some extra
features.

### 项目结构

The directory hierarchy for the default `stack` template looks like this:

```shell
$ tree stack-example/
stack-example/
├── app/
│   └── Main.hs
├── ChangeLog.md
├── LICENSE
├── package.yaml
├── README.md
├── Setup.hs
├── src/
│   └── Lib.hs
├── stack-example.cabal
├── stack.yaml
└── test/
    └── Spec.hs

3 directories, 10 files
```

Here you see that many more files were created for you than with `cabal`. Here
are `library`, `executable` and `test-suite` stanzas added to the `.cabal` file
with the corresponding Haskell code being put into the `src/`, `app/` and
`test/` directories respectively.

The `stack.yaml` file contains some extra configuration for `stack`.

The `package.yaml` file contains the packages description in an alternative
format that is used by [`hpack`](https://github.com/sol/hpack). TL;DR Instead of
writing package description in `cabal` format you can write it in YAML and you
get some extra features like automatic modules discovery. `hpack` then generates
a `.cabal` file using information from `package.yaml`. But if you don't want to
deal with `hpack` for now you can just delete `package.yaml` file.

### 构建项目

Use the following command to build the project including `library`, `executable`
and `test-suite` stanzas, and run tests as well.

```shell
$ stack build --test
```

`stack` will automatically download the proper GHC version during your first build.

### LTS resolver

One of the main differences between `stack` and `cabal` is how they determine
the proper version for package dependencies. They both use the `Cabal` library
to parse `.cabal` files. However, `stack` uses the notion of LTS resolver. In
simple words: resolver is just a Hackage snapshot where packages can work with
each other smoothly. You can check `stack.yaml` file to see which resolver you
use. Look for a line like this one:

```haskell
resolver: lts-11.14
```

> **NOTE:** This is the only line in `stack.yaml` that is required for stack to
> work in most cases. The default `stack.yaml` file will contain a lot of
> redundant stuff. You can safely delete everything except this one line, unless
> you need some more advanced usage.

### 添加依赖

Adding dependency for `stack` is almost the same as for `cabal`: you just add
the library you want to the `build-depends` field.

If you are wondering which version of the package from `build-depends` will be
used in your project, you can open the Stackage web page with the resolver
specified in your `stack.yaml` and search for the library you're interested in.
For example, here we need

* [https://www.stackage.org/lts-11.14](https://www.stackage.org/lts-11.14)

You can also do this through the terminal. For instance, for the `random` library
we can run:

```shell
$ stack ls dependencies | grep random
```

Sometimes a library might not be in the specified resolver. In that case, you
need to add the library and its version to the `extra-deps` field inside
`stack.yaml`.
[See example here](https://github.com/kowainik/summoner/blob/21c4bbf2888b232ee8937e0d880cb438d9514d81/stack.yaml#L3-L5).

### REPL 及可执行文件

You can use `stack repl` command to launch the `ghci` inside your project.

Use the following command to run a specific executable stanza:

```shell
$ stack exec name-of-my-executable
```

## 结论

In conclusion, I want to say that workflows for `cabal` and `stack` might look
very similar, but the ideas behind them are different. I recommend you to try
both before sticking to one tool. And I hope the instructions above will help
you to get started with creating Haskell projects!

## 补充

Useful addition to `cabal` and `stack` in terms of building tools is `nix`.
[Nix](https://nixos.org/nix/) is also a very popular choice but it's not yet
beginner friendly. If you are interested in knowing more about how to apply
`nix` to Haskell, I suggest you read this tutorial:

* [Gabriel439/haskell-nix](https://github.com/Gabriel439/haskell-nix)

If you're interested in more experimental ways to build Haskell packages, you
can check the following repositories:

* [phischu/fragnix](https://github.com/phischu/fragnix)
* [nmattia/snack](https://github.com/nmattia/snack)
* [mrkgnao/rien](https://github.com/mrkgnao/rien)

tags: haskell, stack, cabal, build-tools, tutorial