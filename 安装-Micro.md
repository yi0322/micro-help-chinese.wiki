README 提供了快速安装 micro 的说明，可以通过二进制文件（如果你的系统没有安装 Go），或者通过 `go get` 从源代码构建 micro

本页将包含一些关于使用软件包管理器安装 micro 的说明，以及 micro 自带的 makefile 是如何工作的。

## 安装脚本

有一个很棒的安装脚本可以直接安装最新的预编译二进制文件。你可以查阅 https://getmic.ro (它的 Github Repo 在 [这里](https://github.com/benweissmann/getmic.ro))。

然后你可以简单地安装 micro:

```bash
$ curl https://getmic.ro | bash
```

这个脚本会安装 micro 二进制文件到你当前目录

查阅 [Github page](https://github.com/benweissmann/getmic.ro) 来获取更多信息。

## 软件包管理器

#### Homebrew

如果你使用 OSX ，你可以通过 Homebrew 来安装 micro ：

```sh
brew install micro
```

#### Arch Linux

如果你使用 Arch Linux ，你可以通过 AUR 来安装 micro ：

```sh
git clone https://aur.archlinux.org/micro.git
cd micro
makepkg -si
```

或者使用 yay ：

```sh
yay -S micro
```

#### CRUX

如果你使用 CRUX ，你可以通过 6c37-git repo 安装 micro ：

```sh
git clone https://github.com/6c37/crux-ports-git
cd crux-ports-git/micro
# make sure you have go installed!
pkgmk -i
```

#### Termux for Android 5+

* 安装开源终端环境 Termux (https://termux.com)
* 通过 Termux 的 apt 软件包管理器来安装 micro

```sh
apt update
apt install micro
```

#### pkgsrc

在 NetBSD 或任何其他支持 [pkgsrc](http://www.pkgsrc.org/) 的平台上，比如Illumos, Linux, 或 macOS ，可以通过源码安装 micro 。

```sh
$ cd /usr/pkgsrc/editors/micro
$ bmake install
```

或者二进制包，如果可行的话：

```sh
$ pkg_add micro
```

## Makefile

使用 Makefile (可以查阅 [这里](https://github.com/zyedidia/micro/blob/master/Makefile) ) 让安装更简单。

下面是 Makefile 的概述和每个命令的作用：

`make update` 更新 micro 源代码和所有依赖。

`make runtime` 下载和安装 [github.com/jteeuwen/go-bindata/](https://github.com/jteeuwen/go-bindata/)，然后用它在 `runtime/` 目录下创建 `runtime.go` 文件。这个文件被用来将 `runtime/` 目录(包含 micro 的默认运行时文件，如颜色方案和插件) 嵌入至 micro 二进制文件中。

`make build` 运行 `make deps` 和 `make tcell` ，然后构建 micro 并链接到正确的版本（从当前提交哈希值），并将二进制文件放在当前目录中。

`make install` 运行 `make build` ，然后将二进制文件放到 `$GOPATH/bin` 目录。
