---
title: "Agent 沙箱机制：从进程组、bwrap 到 OverlayFS 和 MicroVM"
date: 2026-12-21 23:45:00
categories:
  - "精读笔记"
tags:
  - "Agent"
  - "沙箱"
  - "Linux"
  - "系统安全"
  - "OverlayFS"
---

> 披露：本文为我的个人学习笔记，不是原文翻译或逐字稿；内容依据文末来源整理，部分细节未能独立核对。整理、排版与校对使用了 AI 工具；个人判断与原作者观点请区分阅读。
>
> 原文系列：[从零设计一个 Agent Sandbox](https://namiai.tech/sandbox/)（共 8 篇）

很多人对沙箱的第一反应是“跑完可以一键还原”。这组文章先把这句话拆开了：还原只是最后一道保险，真正要守的是命令执行那一刻的边界——进程、环境变量、文件、网络，任何一条漏了，事后还原都没有意义。

我顺着八篇读下来，把笔记整理成下面几条。原文从 DeepSeek Harness 的沙箱源码出发，但大部分机制并不依赖某个具体框架。

## 进程不是杀掉了 PID 就结束了

最直觉的命令执行器是 `spawn` 一条命令，再设一个超时，到点 `kill`。可只要命令里写了 `sh -c 'sleep 100 &'`，被杀掉的往往只是外面的 `sh`，里面的 `sleep` 会被系统收养，变成孤儿进程继续活在宿主机上。

反过来，子进程已经退出、父进程却没有回收它的退出状态，就会留下僵尸进程。

所以超时杀 PID 只能算做了一半。要关住整棵进程树，得用进程组：让子进程独立成组，超时时用 `kill(-pid)` 给整个组发信号。先发 `SIGTERM` 留几百毫秒收尾，再升级到 `SIGKILL`。跨平台还要单独处理 Windows，它没有 POSIX 进程组，只能用 `taskkill /PID <pid> /T /F` 这类树形强杀。

这里还有个容易忽略的细节：组长退出，不代表组里都退出了。DeepSeek Harness 的实现会故意保留 `SIGKILL` 的升级定时器，防止孙子进程漏网；如果孙子进程一直占着 stdout 管道，还会有一个排空超时，避免整个 Agent 循环被拖死。

## 内存里的密钥，会跟着环境变量进沙箱

进程关住了，它还能读到什么？

`spawn()` 默认会把父进程的 `process.env` 整表抄给子进程。很多人以为密钥都在 `.env` 或 `~/.zshrc` 里，其实不少 Token 只存在主进程内存里：临时 `export` 的 Key、CI 注入的 Secret、Agent 运行时从远端拉回来的凭据。沙箱里只要执行一句 `env`，就能看光。

所以环境变量要先洗后合：按 `KEY`、`PASSWORD`、`SECRET`、`TOKEN` 这类命名剥掉敏感项，也剥掉框架自己的 `DSH_*` 内部变量；保留 `PATH`、`HOME` 这些运行必需项；某条命令确实需要某个变量，再由调用方显式放行。

直接传 `env: {}` 不行，连 `ls`、`git` 都找不到。Windows 下还有个细节：环境变量名不区分大小写，清洗和合并都得按大写处理，否则一个全小写的 `dsh_token` 就能绕过检查。

但这层只防“内存继承”，防不住读文件。`.env`、`.zshrc`、`~/.ssh` 还在硬盘上，下一步必须锁文件系统。

## bwrap 的两扇门，和它借来的 namespace

Linux 上做文件隔离，最轻的工具是 `bwrap`（Bubblewrap）。它不先起容器，而是在执行一条命令时临时搭一个隔离环境：

```sh
bwrap --ro-bind / / \
      --bind /my-project /my-project \
      --tmpfs /tmp \
      -- python fix.py
```

前面两个参数就是两扇门：`--ro-bind / /` 把整台电脑挂成只读；`--bind /my-project /my-project` 只给当前项目开一扇可写的门。`--tmpfs /tmp` 则是给沙箱一块独立的内存目录，里面写的东西宿主机看不到，命令结束，这块内存直接回收。

读到这里，我顺手解开了笔记里的一个疑问：Agent 主程序自己不在沙箱里，它要联网调模型、管理上下文；只有真正执行 `bash`、`pytest` 这些命令时才进沙箱。所以“Agent 在沙箱外”和“命令在沙箱里”并不矛盾。

那为什么在沙箱里挂只读、挂可写，不会动到宿主机？因为 `bwrap` 先用 mount namespace 给子进程复制了一份私有的挂载表。Linux 的 namespace 是资源视图隔离，常见的有 PID、Mount、Network、User，可以按需组合。它管的是“看得到什么”，不是“能用多少”；CPU 和内存的配额要靠 cgroup。

同一个目录用两扇门挂进来，权限怎么区分？靠挂载来源。从只读门打开的句柄，内核记着它来自哪条挂载，进程就算在目录里 `cd` 来 `cd` 去，也不能拿着它当可写句柄用。

`--unshare-pid` 之后，沙箱里的命令会觉得自己是 PID 1；这个 PID 1 退出时，内核会清掉它下面的进程。

这套轻量方案有个明确的边界：项目目录本身还是可写的。AI 真在项目里 `rm -rf .`，`bwrap` 拦不住。所以本地项目要么靠 git 兜底，要么在只查代码时把工作区也挂成只读。

## bwrap 不是装上就万事大吉

文章里列了几个上线会踩的坑，我觉得比 API 本身更重要。

**一是云环境不一定允许 `bwrap`。** 很多 Docker 或云主机出于安全原因禁用了 user namespace，`bwrap` 起来就失败。Linux 5.13+ 可以用 Landlock：不需要 namespace，也不需要 root，直接给进程贴一张目录读写白名单，子进程继承，撕不掉。DeepSeek Harness 的降级链是 Linux 优先 `bwrap`、失败转 Landlock；macOS 用 Seatbelt；Windows 用受限令牌和 ACL。

**二是软链接和内置工具是两条后门。** 项目里放一个指向 `~/.ssh` 的软链接，只检查路径字符串是不是以项目开头，就会放行；而 `write_file`、`edit_file` 这些内置工具由 Agent 主进程直接调文件接口，根本不经过 `bwrap`。解法是把真实路径规范化后去重，并让 shell 沙箱和内置文件工具共用同一份可写白名单。

**三是把模式收成三个。** `read-only` 全局只读；`workspace-write` 只允许写当前工作区和 `/tmp`；`danger-full-access` 明确绕过沙箱。业务侧只选模式，不用关心底层是 `bwrap`、Landlock 还是 Seatbelt。

**四是沙箱失败不能当成业务失败。** 装了一个 `bwrap` 二进制，不代表内核允许它跑。启动前要用只读模式真起一条空命令做探测；所有后端都失败，就直接拒绝执行，不能静默降级成无保护裸跑。命令返回非零时，还要区分是用户代码测试失败，还是沙箱自身没起来。

这一条我印象最深：安全机制最怕的不是报错，是“看起来打开了，实际上没打开”。

## 只读挡不住“读出去”

文件边界锁的只是写。为了让 `python`、`node`、`git` 正常启动，本地沙箱默认放行全局只读。这意味着攻击者不需要改文件，只要把 `~/.ssh/id_rsa` 读出来发到外网就行。

网络层的处理分两档。

第一档是一刀切：`--unshare-net`。沙箱分到一套空的网络栈，没有网卡、没有默认路由，`curl` 会直接报 `Network is unreachable`。这不会影响外面的 Agent 主进程调大模型，因为调模型是主进程的事，沙箱只负责跑那条命令。

第二档是给确实需要联网的命令开一扇安检门：沙箱内仍然禁止直连，所有流量强制走宿主机上的出口代理。代理检查目标域名，只放行白名单；需要鉴权时，真实 Token 留在代理外部的保险箱里，由代理核验域名后再注入请求头。沙箱里的代码就算失控，也摸不到真实密钥。

边界也要说清楚：只要 Agent 依赖云端大模型，绝对封闭就不存在。沙箱能做的是把不信任的代码关到最小范围，对 `~/.ssh`、`~/.aws` 这种高危目录连只读都不给，真正要跨界的动作留给人工审批。

## 要能还原，就再加一层 OverlayFS

前面说的本地轻量沙箱，项目目录是可写的。如果想让“项目被改烂也能一键还原”，Linux 原生给了 OverlayFS。

它通常用三个目录：lowerdir 是只读的原始层，upperdir 是可写的改动层，merged 是最终展示层。读文件从 lower 来；修改时先把文件拷到 upper 再改（copy-on-write）；新增直接写 upper；删除则在 upper 里写一个 whiteout 标记，把 lower 里的文件遮住，原件其实还在。

一键还原就是：卸载 merged，清空 upper，重新挂载。底下的 lower 一直没动。如果改得对，也可以等命令结束后，由宿主机同时查看 lower 和 upper，再决定怎么合并回原目录。主动权在沙箱外的主程序手里。

OverlayFS 不是什么新发明：路由器恢复出厂设置、Docker 镜像共享基础层、多个 Agent 共用一份大代码库各自试错，都是这个思路。

但它有几个现实限制：Linux 原生支持，macOS 和 Windows 没有；本地写代码通常希望改完立刻在编辑器里看到，bind mount 比 OverlayFS 更直接；更重要的是，它仍然共享宿主机内核，内核漏洞面前并不安全。

## 到了云端，边界要往内核下面挪

本地 `bwrap` 和普通 Docker 容器有一个共同前提：容器里的进程和宿主机共享同一个 Linux 内核。多租户平台上，只要有一个用户利用内核漏洞逃逸，整台宿主机上的其他容器都会受影响。

所以云端 Agent 沙箱会在容器之上再加一层：

- **gVisor**：Google 的用户态内核。容器里的系统调用先被这层“假内核”接住，不再直接打到宿主机内核。
- **Firecracker**：AWS 开源的轻量微虚拟机。每个任务一台独立小虚拟机，有自己的内核，即使里面被攻破，也只影响这一台。E2B 给每个 Agent 会话的就是一台 Firecracker microVM；Modal 也提供 microVM 运行时，以及 gVisor 运行时可供选择。

回头看，这不是“换一个更高级的沙箱”，而是承认共享内核的边界不够硬，把隔离层级往下挪。

| 场景 | 常用方案 | 主要边界 |
| --- | --- | --- |
| 本地 Coding Agent | `bwrap` / Landlock / Seatbelt + git | 防项目外的文件和网络外泄；项目内回滚靠 git |
| 需要无痕还原 | OverlayFS / 容器 | 改动都落在临时层，跑完清空 |
| 云端多租户 | Firecracker microVM / gVisor | 隔开内核，防内核逃逸 |

把这套读完，我最大的感受是：Agent 沙箱没有多少新算法，难的是把进程、环境变量、文件、网络、还原和内核边界一条条对清楚。每一条都要问：这层边界是操作系统给的，还是应用层自己补的？如果是自己补的，旁路在哪里？

## 参考来源

- [从零设计一个 Agent Sandbox（系列总目录）](https://namiai.tech/sandbox/)
- [01：沙箱到底能做到什么](https://namiai.tech/sandbox/sandbox-01-goals/)
- [02：怎么防止子进程往外跑](https://namiai.tech/sandbox/sandbox-02-process/)
- [03：怎么防止子进程偷走 API Key](https://namiai.tech/sandbox/sandbox-03-env/)
- [04：沙箱背后的 Linux 底层知识](https://namiai.tech/sandbox/sandbox-04-linux-basics/)
- [05：怎么防止 AI 抽疯删光你的文件](https://namiai.tech/sandbox/sandbox-05-filesystem/)
- [06：怎么防止 API Key 泄露到外网](https://namiai.tech/sandbox/sandbox-06-network/)
- [07：不靠 Docker，怎么做一键还原](https://namiai.tech/sandbox/sandbox-07-overlayfs/)
- [08：一条命令的完整沙箱生命周期](https://namiai.tech/sandbox/sandbox-08-lifecycle/)
- [gVisor 官网](https://gvisor.dev/)
- [Firecracker 官网](https://firecracker-microvm.github.io/)
- [E2B: About E2B](https://e2b.dev/about)
- [Modal: Sandbox security and isolation](https://modal.com/docs/guide/sandbox-security-and-isolation)
