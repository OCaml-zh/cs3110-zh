<!--
# Virtual Machine
-->

# 虚拟机

<!--
A *virtual machine* is what the name suggests: a machine running virtually
inside another machine. With virtual machines, there are two operating systems
involved: the *host* operating system (OS) and the *guest* OS. The host is your
own native OS (maybe Windows). The guest is the OS that runs inside the host.
-->

【虚拟机|Virtual Machine】顾名思义：在另一台机器内部虚拟运行的机器。使用
虚拟机时，会涉及两个操作系统：【宿主机|Host】操作系统（OS）和【客户机|Guest】
操作系统。宿主机是你自己的原生操作系统（比如 Windows）。客户机是在宿主机内部
运行的操作系统。

<!--
The virtual machines (VM) we provide here have OCaml pre-installed in an Ubuntu
guest OS. Ubuntu is a free Linux OS, and is an ancient African word meaning
"[humanity to others][ubuntu]". The process we use to create the VM is
[documented here][vmrepo].
-->

我们在此提供的虚拟机（VM）在 Ubuntu 客户机操作系统中预装了 OCaml。Ubuntu 是
一款免费的 Linux 操作系统，这个词源自古老的非洲语言，意为「[仁爱待人][ubuntu]」。
我们创建虚拟机的过程[记录在此][vmrepo]。

[ubuntu]: https://ubuntu.com/about
[vmrepo]: https://github.com/cs3110/vm

<!--
## Starting the Installation on Windows
-->

## 在 Windows 上开始安装

<!--
- Download and install [VMware Workstation Pro][vmware]. It is currently free for personal use, though you will have to create an account with Broadcom.
-->

- 下载并安装 [VMware Workstation Pro][vmware]。目前它对个人使用免费，不过你
  需要在 Broadcom 创建一个账号。

<!--
- Download our [AMD64-based VM][3110vms]. Save the ".ova" file wherever you like.
-->

- 下载我们提供的 [基于 AMD64 的虚拟机][3110vms]。将「.ova」文件保存到你喜欢的
  任意位置。

<!--
- Launch VMware Workstation, select File → Open, and select the ".ova" file you just downloaded into the window. Click Open. Choose your own name for the VM (perhaps "CS 3110") and click Import. Click "Power on this virtual machine". It can take about 2 minutes for all the jobs to launch and the GUI to appear.
-->

- 启动 VMware Workstation，选择 File → Open，然后选择你刚刚下载的「.ova」文件。
  点击 Open。为虚拟机选择一个名字（例如「CS 3110」）并点击 Import。点击
  「Power on this virtual machine」。所有任务启动并显示图形界面可能需要大约 2 分钟。

<!--
- Skip down to "Finishing the Installation" below.
-->

- 跳转到下面的「完成安装」部分。

<!--
## Starting the Installation on Mac
-->

## 在 Mac 上开始安装

<!--
- Download and install [VMware Fusion Pro][vmware]. It is currently free for personal use, though you will have to create an account with Broadcom.
-->

- 下载并安装 [VMware Fusion Pro][vmware]。目前它对个人使用免费，不过你需要在
  Broadcom 创建一个账号。

<!--
- If you have an Apple Silicon (M1, M2, or M3) Mac, download our [ARM-based VM][3110vms]. If you have an Intel Mac, download our [AMD64-based VM][3110vms]. Save the ".ova" file wherever you like.
-->

- 如果你使用的是 Apple Silicon（M1、M2 或 M3）Mac，请下载我们提供的
  [基于 ARM 的虚拟机][3110vms]。如果你使用的是 Intel Mac，请下载我们提供的
  [基于 AMD64 的虚拟机][3110vms]。将「.ova」文件保存到你喜欢的任意位置。

<!--
- Launch VMware Fusion, select File → New, and drag the ".ova" file you just downloaded into the window. Click Continue. Choose your own name for the VM (perhaps "CS 3110") and click Save. When the import is done, click Customize Settings → System Settings → OS → Linux → Ubuntu 64-bit ARM. Close the settings. Click the play icon in the middle of the black window. It can take about 2 minutes for all the jobs to launch and the GUI to appear.
-->

- 启动 VMware Fusion，选择 File → New，然后将你刚刚下载的「.ova」文件拖入窗口。
  点击 Continue。为虚拟机选择一个名字（例如「CS 3110」）并点击 Save。导入完成后，
  点击 Customize Settings → System Settings → OS → Linux → Ubuntu 64-bit ARM。
  关闭设置。点击黑色窗口中央的播放图标。所有任务启动并显示图形界面可能需要大约
  2 分钟。

<!--
- Continue with "Finishing the Installation" below.
-->

- 继续阅读下面的「完成安装」部分。

<!--
## Finishing the Installation
-->

## 完成安装

<!--
The VM will log you in automatically. The username is `camel` and the password is `camel`. There are icons provided for the Terminal, VS Code, and the Firefox web browser. They are in the left-hand launcher bar.
-->

虚拟机将自动为你登录。用户名为 `camel`，密码为 `camel`。左侧启动栏中提供了
Terminal、VS Code 和 Firefox 网页浏览器的图标。

<!--
- Open Terminal and update Ubuntu and OPAM:
-->

- 打开 Terminal 并更新 Ubuntu 和 OPAM：

  ```console
  $ sudo apt update
  $ sudo apt upgrade
  $ sudo opam update
  $ sudo opam upgrade
  ```

<!--
- If you are a student in CS 3110, create an OPAM switch for the current semester as described in the [install instructions](../preface/install.md). Otherwise there is already a default OPAM switch you can use.
-->

- 如果你是 CS 3110 的学生，请按照[安装说明](../preface/install.md)中的描述为
  当前学期创建一个 OPAM switch。否则，已经有一个默认的 OPAM switch 供你使用。

<!--
- Launch VS Code and update it to the most recent version. OCaml Platform is already installed for you.
-->

- 启动 VS Code 并将其更新到最新版本。OCaml Platform 已经为你安装好了。

<!--
Optionally, if you want to change your password, run `passwd` from the terminal and follow the prompts. And if you’d rather have your own username, you are welcome to go to Settings → Users to create a new account. Just be aware that OPAM and VS Code won’t be installed for that user. You'll need to follow the [install instructions](../preface/install.md) to add them.
-->

可选地，如果你想更改密码，可以在终端中运行 `passwd` 并按照提示操作。如果你想
使用自己的用户名，欢迎前往 Settings → Users 创建一个新账户。但请注意，该用户
将不会安装 OPAM 和 VS Code。你需要按照[安装说明](../preface/install.md)来添加
它们。

[vmware]: https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
[3110vms]: https://cornell.box.com/v/cs3110-virtual-machines
