# Linux/UNIX 系统编程接口

**The Linux Programming Interface**

中文译注 · Michael Kerrisk · No Starch Press, 2010 · 第 1 版

[书库首页](https://juanniaoxx.github.io/CS-Books-Chinese/) · [开始阅读](https://juanniaoxx-books.github.io/Linux-UNIX-/) · [完整目录](https://juanniaoxx-books.github.io/Linux-UNIX-/contents/) · [术语表](https://juanniaoxx-books.github.io/Linux-UNIX-/glossary/) · [GitHub 源码](https://github.com/juanniaoxx-books/Linux-UNIX-)

> 64 章覆盖 Linux/UNIX 系统编程全貌，示例密集，案头常备的接口手册。

## 导读

Michael Kerrisk 的《Linux/UNIX 系统编程接口》是系统编程领域的百科全书。64 章、6 卷，从历史与标准、文件 I/O、进程、内存、用户与权限，到信号、线程、进程间通信、套接字与终端，几乎覆盖 Linux 系统调用与库函数的全部常用面。

它的价值在于「细节密度」：每个接口的系统调用号、错误码、可移植性陷阱与可运行示例都写得很实在。适合通读建立框架，也适合在实现某个功能时按主题查阅。

**适合读者**：系统程序员、运维与 SRE、后端工程师；准备深入 Linux 或做系统方向面试的读者。

**阅读建议**

- 第 1–13 章是基础：历史、文件 I/O、进程、内存、用户与时间。
- 第 14–19 章文件系统与属性，第 20–28 章信号与进程管理。
- 第 29–42 章线程与系统服务，第 43–55 章 IPC，第 56–64 章套接字与终端。

## 内容概览

第 1–64 章正文全译，共 6 卷。

| 卷 | 主题 | 范围 | 篇数 |
| --- | --- | --- | --- |
| 第一卷 | 基础与文件 I/O | 第 1–13 章 | 13 |
| 第二卷 | 文件系统与属性 | 第 14–19 章 | 6 |
| 第三卷 | 信号与进程管理 | 第 20–28 章 | 9 |
| 第四卷 | 线程与系统服务 | 第 29–42 章 | 14 |
| 第五卷 | 进程间通信 | 第 43–55 章 | 13 |
| 第六卷 | 套接字与终端 | 第 56–64 章 | 9 |

<details>
<summary>展开完整章目（64 篇）</summary>

**第一卷　基础与文件 I/O**

- 第 1 章　历史与标准
- 第 2 章　基本概念
- 第 3 章　系统编程概念
- 第 4 章　文件 I/O：通用 I/O 模型
- 第 5 章　文件 I/O：进阶
- 第 6 章　进程
- 第 7 章　内存分配
- 第 8 章　用户与组
- 第 9 章　进程凭证
- 第 10 章　时间
- 第 11 章　系统限制与选项
- 第 12 章　系统与进程信息
- 第 13 章　文件 I/O 缓冲

**第二卷　文件系统与属性**

- 第 14 章　文件系统
- 第 15 章　文件属性
- 第 16 章　扩展属性
- 第 17 章　访问控制列表
- 第 18 章　目录与链接
- 第 19 章　监控文件事件

**第三卷　信号与进程管理**

- 第 20 章　信号：基本概念
- 第 21 章　信号：信号处理函数
- 第 22 章　信号：高级特性
- 第 23 章　定时器与休眠
- 第 24 章　进程的创建
- 第 25 章　进程的终止
- 第 26 章　监控子进程
- 第 27 章　程序的执行
- 第 28 章　深入解析进程创建与程序执行

**第四卷　线程与系统服务**

- 第 29 章　线程：介绍
- 第 30 章　线程：线程同步
- 第 31 章　线程：线程安全与线程私有存储
- 第 32 章　线程：线程取消
- 第 33 章　线程：进阶
- 第 34 章　进程组、会话与作业控制
- 第 35 章　进程优先级与调度
- 第 36 章　进程资源
- 第 37 章　守护进程
- 第 38 章　编写安全的特权程序
- 第 39 章　能力（capabilities）
- 第 40 章　登录记账
- 第 41 章　共享库基础
- 第 42 章　共享库高级特性

**第五卷　进程间通信**

- 第 43 章　进程间通信概述
- 第 44 章　管道与 FIFO
- 第 45 章　System V IPC 简介
- 第 46 章　System V 消息队列
- 第 47 章　System V 信号量
- 第 48 章　System V 共享内存
- 第 49 章　内存映射
- 第 50 章　虚拟内存操作
- 第 51 章　POSIX IPC 简介
- 第 52 章　POSIX 消息队列
- 第 53 章　POSIX 信号量
- 第 54 章　POSIX 共享内存
- 第 55 章　文件锁定

**第六卷　套接字与终端**

- 第 56 章　套接字：介绍
- 第 57 章　套接字：UNIX 域
- 第 58 章　套接字：TCP/IP 网络基础
- 第 59 章　套接字：Internet 域
- 第 60 章　套接字：服务器设计
- 第 61 章　套接字：高级主题
- 第 62 章　终端
- 第 63 章　其他 I/O 模型
- 第 64 章　伪终端

</details>

## 译本特色

- 64 章、6 卷全译，示例与错误处理细节完整。
- 115 幅插图、85 张表格，编号沿用原书。
- 示例与接口细节密集，适合按主题查阅。
- 术语首次出现写作「中文（English）」，书末[术语表](https://juanniaoxx-books.github.io/Linux-UNIX-/glossary/)收录 1170 条。
- 全文可检索，支持浅色/深色模式、字号调节与阅读进度；插图可点击放大；代码块可一键复制。

## 书库导航

同一书架上的全部书目：

| 分类 | 书目 |
| --- | --- |
| 系统与底层 | [操作系统：三个简单部分](https://juanniaoxx-books.github.io/OSTEP_Chinese/) · [UNIX 环境高级编程](https://juanniaoxx-books.github.io/APUN-Chinese/) · **Linux/UNIX 系统编程接口** · [深入理解计算机系统](https://juanniaoxx-books.github.io/CSAPP-Chinese/) · [计算机程序的构造和解释](https://juanniaoxx-books.github.io/SICP-Chinese/) |
| C++ 语言与工程 | [C++ Primer 第 5 版](https://juanniaoxx-books.github.io/C-Primer_Chinese/) · [Effective C++ 双卷中文译注](https://juanniaoxx-books.github.io/Effective-morden-C-Chinese-Version/) · [C++ 模板：完整指南](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/) · [C++ 并发编程实战](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/) · [STL源码剖析](https://juanniaoxx-books.github.io/STL-/) |
| 数据、网络与算法 | [数据库系统概念](https://juanniaoxx-books.github.io/CMU15445_Book/) · [数据密集型应用系统设计](https://juanniaoxx-books.github.io/DDIA-Chinese/) · [算法导论](https://juanniaoxx-books.github.io/CLRS-Chinese/) · [深入浅出 SQL](https://juanniaoxx-books.github.io/Head-First-SQL-Chinese/) · [计算机网络：自顶向下方法](https://juanniaoxx-books.github.io/ComputerNetwork_Top_to_Down_Chinese/) · [破解编程面试：189 道编程题与解答](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/) |
| 数学基础 | [具体数学](https://juanniaoxx-books.github.io/Concrete-Mathematics-Chinese/) |

## 版权说明

本书译文仅供学习交流。原书版权归 Michael Kerrisk 与 No Starch Press, 2010 所有，请勿用于商业用途。
