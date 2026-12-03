---
title: 术语表
hide:
  - toc
---

# 术语表

<p class="page-lead">全书术语按卷汇集，卷内按英文条目排序；「章」列为该词首次出现的章节，说明中的「—」表示暂无单独释义。</p>

<h2 id="g-vol-1">第一卷　正文</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| /proc file system | /proc 文件系统 | 以文件形式暴露内核数据结构的虚拟文件系统 | 2 |
| anonymous mapping | 匿名映射 | 无对应文件、页面初始化为 0 的映射 | 2 |
| ANSI C | ANSI C | 1989 年 ANSI 的 C 语言标准（C89） | 1 |
| atomic | 原子的 | 不可被中断、要么全做要么不做 | 4 |
| atomicity | 原子性 | 操作的原子性质 | 4 |
| Austin CSRG | Austin CSRG | 负责合并 POSIX 与 SUS 的工作组 | 1 |
| background process group | 后台进程组 | 不能从控制终端读写的进程组 | 2 |
| block | 块 | 文件系统分配磁盘空间的基本单位 | 4 |
| BSD | BSD | Berkeley Software Distribution | 1 |
| buffer cache | 缓冲区高速缓存 | 内核用于缓存磁盘 I/O 的内存区域 | 4 |
| calendar time | 日历时间 | 自某个标准时点（UNIX 纪元）起度量的时间 | 2 |
| capability | 能力 | Linux 2.2 起将超级用户特权细分成的单元 | 2 |
| client-server | 客户-服务器 | 由客户端与服务器两个进程组成的应用架构 | 2 |
| close-on-exec flag | 执行时关闭标志 | FD_CLOEXEC，exec 时自动关闭描述符 | 4 |
| command interpreter | 命令解释器 | 读取并执行用户命令的程序 | 2 |
| command-line argument | 命令行参数 | 运行程序时在命令行提供的词 | 2 |
| command-line option | 命令行选项 | 以连字符开头的命令行参数 | 3 |
| compatibility library | 兼容库 | 模拟另一 UNIX 变体行为的库 | 1 |
| condition variable | 条件变量 | 线程间同步原语 | 2 |
| conditional-compilation facility | 条件编译设施 | 按条件选择编译代码的机制 | 1 |
| conformance test | 一致性测试 | 判定实现是否符合规范的测试 | 1 |
| consortium | 联盟 | 多个组织组成的协作团体 | 1 |
| controlling terminal | 控制终端 | 与会话关联、至多一个会话可占用的终端 | 2 |
| core dump | 核心转储 | 进程异常终止时生成的内存转储文件 | 3 |
| current working directory | 当前工作目录 | 解释相对路径名的基准目录 | 2 |
| daemon | 守护进程 | 长期后台运行、无控制终端的进程 | 2 |
| dangling link | 悬空链接 | 指向不存在文件的符号链接 | 2 |
| default access control list | 默认访问控制列表 | 父目录上的可选 ACL，影响新文件权限 | 4 |
| directory | 目录 | 内容为文件名及对应引用表的特殊文件 | 2 |
| directory part | 目录部分 | 路径名中最后一个斜杠之前的部分 | 2 |
| directory permissions | 目录权限 | 影响能否访问或创建目录中的文件 | 4 |
| distribution | 发行版 | Linux 内核与用户态软件的组合与分发 | 1 |
| dynamic linker | 动态链接器 | 运行时加载共享库并完成符号解析的程序 | 2 |
| effective user ID | 有效用户 ID | 决定进程访问受保护资源权限的用户 ID | 2 |
| elapsed time | 经过时间 | 自进程起点等固定时点起度量的时间 | 2 |
| environment list | 环境列表 | 进程用户空间内存中维护的环境变量集合 | 2 |
| errno | errno | 全局整数变量，保留原文 | 3 |
| error-diagnostic function | 错误诊断函数 | 本书示例中统一处理错误的函数 | 3 |
| feature test macro | 特性测试宏 | 控制头文件暴露哪些定义的宏 | 3 |
| file access mode | 文件访问模式 | O_RDONLY/O_WRONLY/O_RDWR | 4 |
| file creation flags | 文件创建标志 | 影响 open() 行为、不可读取或修改 | 4 |
| file descriptor | 文件描述符 | 引用打开文件的（通常较小的）非负整数 | 2 |
| file descriptor flag | 文件描述符标志 | 每个描述符私有，如 close-on-exec | 5 |
| file descriptor table | 文件描述符表 | 每个进程一张 | 5 |
| file hole | 文件空洞 | 文件末尾之外写入数据时留下的未分配区域 | 4 |
| file mapping | 文件映射 | 把文件某区域映射到进程虚拟内存 | 2 |
| file offset | 文件偏移量 | 下一次 read/write 的起始位置 | 4 |
| filter | 过滤器 | 从标准输入读取、变换后写到标准输出的程序 | 2 |
| FIPS | 联邦信息处理标准 | Federal Information Processing Standard | 1 |
| foreground process group | 前台进程组 | 可从控制终端读取输入、向其写出输出的进程组 | 2 |
| free software | 自由软件 | 与「免费」不同，强调使用/修改/再分发自由 | 1 |
| gather output | 聚集输出 | writev() 把多个缓冲区的数据聚集写出 | 5 |
| GNU C Library | GNU C 库 | glibc，Linux 上最常用的 C 库实现 | 3 |
| GNU Project | GNU 项目 | GNU's Not UNIX，自由软件项目 | 1 |
| GPL | GNU 通用公共许可证 | GNU General Public License | 1 |
| group ID | 组 ID | GID，组的数字标识 | 2 |
| hard limit | 硬限制 | 软限制最多可调整到的上限 | 2 |
| hard link | 硬链接 | 目录中「文件名 + 指针」形式的链接 | 2 |
| header file | 头文件 | 声明函数原型与常量的文件 | 3 |
| i-node | i-node | 索引节点，保留原文 | 5 |
| i-node table | i-node 表 | 记录文件系统内所有文件的 i-node | 5 |
| implementation standard | 实现标准 | 由具体 UNIX 实现（BSD/SVR4）事实形成的标准 | 1 |
| independent software vendor | 独立软件供应商 | ISV，独立开发和销售软件的公司 | 1 |
| init | init 进程 | 所有进程的父进程，PID 恒为 1 | 2 |
| interprocess communication | 进程间通信 | IPC，进程之间交换数据与同步动作的机制 | 2 |
| ISO C | ISO C | ISO/IEC 9899 系列 C 语言标准 | 1 |
| job control | 作业控制 | shell 中同时执行和操作多个命令的交互功能 | 2 |
| journaling file system | 日志文件系统 | 记录变更日志的文件系统 | 1 |
| kernel | 内核 | 操作系统的核心 | 1 |
| kernel mode | 内核态 | CPU 可访问用户空间与内核空间的运行模式 | 2 |
| large file | 大文件 | 超出 32 位可表示范围的文件 | 5 |
| Large File Summit | 大文件峰会 | LFS，扩展 SUSv2 以支持大文件 | 5 |
| large file support | 大文件支持 | 32 位系统上访问大文件的机制 | 4 |
| LFS | LFS | Large File Summit 的缩写 | 5 |
| library function | 库函数 | 标准 C 库中的函数 | 3 |
| link | 链接 | 文件名与对应文件引用之间的关联 | 2 |
| Linux kernel | Linux 内核 | Linus Torvalds 于 1991 年发起 | 1 |
| login shell | 登录 shell | 用户登录时创建以运行 shell 的进程 | 2 |
| LSB | Linux 标准库 | Linux Standard Base，Linux 的二进制兼容标准 | 1 |
| lvalue | 左值 | 指代一块存储区域的表达式 | 3 |
| macro | 宏 | C 预处理器的文本替换机制 | 3 |
| mainline kernel | 主线内核 | Torvalds 维护的官方 Linux 内核 | 1 |
| mandatory file locking | 强制文件锁定 | 由内核强制执行的文件锁 | 5 |
| memory mapping | 内存映射 | 通过 mmap() 在进程虚拟地址空间中建立的映射 | 2 |
| mutex | 互斥量 | 线程间同步原语 | 2 |
| nonblocking | 非阻塞 | 不因等待而挂起的调用方式 | 3 |
| nonblocking I/O | 非阻塞 I/O | 由 O_NONBLOCK 标志启用 | 5 |
| nonblocking mode | 非阻塞模式 | O_NONBLOCK，I/O 不阻塞 | 4 |
| object library | 目标库 | 包含一组函数已编译目标代码的文件 | 2 |
| open file description | 打开的文件描述 | 内核中记录打开文件全部信息的结构 | 5 |
| open file handle | 打开文件句柄 | 打开文件表表项的别称 | 5 |
| open file status flags | 打开文件状态标志 | 可用 fcntl() F_GETFL/F_SETFL 读写 | 4 |
| open file table | 打开文件表 | 系统级的打开的文件描述表 | 5 |
| operating system | 操作系统 | 管理计算机资源的核心软件及其配套工具，或仅指核心软件 | 2 |
| parent process ID | 父进程 ID | PPID，创建该进程的进程标识 | 2 |
| partial write | 部分写 | write() 未能写完请求的全部字节 | 5 |
| pathname | 路径名 | 由斜杠分隔的文件名序列 | 2 |
| PDP-7 | PDP-7 | DEC 小型机，第一个 UNIX 的运行平台 | 1 |
| pending signal | 待决信号 | 已生成但尚未递送给进程的信号 | 2 |
| portability | 可移植性 | 软件在不同实现间迁移的能力 | 1 |
| POSIX | POSIX | Portable Operating System Interface | 1 |
| POSIX.1 | POSIX.1 | 基于 UNIX 的接口标准 | 1 |
| preemptive multitasking | 抢占式多任务 | 由内核决定进程何时获得 CPU 及使用时长的多任务方式 | 2 |
| privileged process | 特权进程 | 有效用户 ID 为 0、绕过权限检查的进程 | 2 |
| process | 进程 | 运行中的程序实例 | 2 |
| process group | 进程组 | 一组相关进程，共享进程组标识 | 2 |
| process group leader | 进程组组长 | 进程组中其 PID 成为进程组 ID 的进程 | 2 |
| process ID | 进程 ID | PID，进程的唯一整数标识 | 2 |
| pseudoterminal | 伪终端 | PTY，主从设备对模拟终端 | 1 |
| race condition | 竞争条件 | 结果异常地取决于进程获得 CPU 的相对顺序 | 5 |
| race hazard | 竞争风险 | 竞争条件的别称 | 5 |
| read-write offset | 读写偏移量 | 文件偏移量的别称 | 4 |
| real time | 实时（日历/经过时间） | 指日历时间或经过时间 | 2 |
| real user ID | 实际用户 ID | 标识进程所属用户的用户 ID | 2 |
| realtime | 实时（系统/应用） | 保证在截止期限内响应的系统或应用 | 2 |
| regular file | 普通文件 | 存储普通数据的文件类型 | 2 |
| resource limit | 资源限制 | 进程对某类资源消耗的上限 | 2 |
| root | 根 | 超级用户登录名；亦指根目录 / | 2 |
| scatter input | 分散输入 | readv() 把读到的数据分散到多个缓冲区 | 5 |
| scatter-gather I/O | 分散-聚集 I/O | 一次系统调用在多个缓冲区间传输数据 | 5 |
| segment | 段 | 进程的逻辑分区：文本、数据、堆、栈 | 2 |
| semaphore | 信号量 | 用于进程间同步的计数器 | 3 |
| session | 会话 | 一组进程组的集合 | 2 |
| session leader | 会话首进程 | 创建会话、其 PID 成为会话 ID 的进程 | 2 |
| shared library | 共享库 | 运行时加载、可被多个程序共享的库 | 2 |
| shell | 外壳 | 读取并执行用户命令的命令解释程序 | 2 |
| shell script | shell 脚本 | 包含 shell 命令的文本文件 | 2 |
| signal | 信号 | 通知进程某事件已发生的「软件中断」 | 2 |
| signal handler | 信号处理函数 | 信号递送时自动调用的程序员定义函数 | 2 |
| signal mask | 信号掩码 | 进程当前阻塞的信号集合 | 2 |
| signal-driven I/O | 信号驱动 I/O | I/O 就绪时产生信号 | 4 |
| Single UNIX Specification | 单一 UNIX 规范 | SUS，The Open Group 的可移植性规范 | 1 |
| SMP | 对称多处理 | Symmetric Multiprocessing | 1 |
| soft limit | 软限制 | 限制进程实际可消耗资源量的限值 | 2 |
| sparsely populated file | 稀疏文件 | 含大量空洞、占用磁盘块少于名义大小的文件 | 4 |
| stable branch | 稳定分支 | 内核开发中的稳定版本线 | 1 |
| standard C library | 标准 C 库 | C 语言标准规定的函数库 | 3 |
| standard error | 标准错误 | 文件描述符 2 | 2 |
| standard input | 标准输入 | 文件描述符 0 | 2 |
| standard output | 标准输出 | 文件描述符 1 | 2 |
| static library | 静态库 | 编译目标模块的结构化集合 | 2 |
| stdio library | stdio 库 | C 标准 I/O 函数库 | 2 |
| superuser | 超级用户 | 用户 ID 为 0、通常登录名为 root 的用户 | 2 |
| supplementary group ID | 附加组 ID | 进程所属的额外组的 ID | 2 |
| SUSv3 | SUSv3 | 单一 UNIX 规范第 3 版，等同 POSIX.1-2001 | 1 |
| SUSv4 | SUSv4 | 单一 UNIX 规范第 4 版，等同 POSIX.1-2008 | 1 |
| swap area | 交换区 | 用于补充 RAM 的预留磁盘空间 | 2 |
| symbolic link | 符号链接 | 含有另一文件名的特殊标记文件 | 2 |
| synchronized I/O data integrity completion | 同步 I/O 数据完整性完成 | O_DSYNC 的语义 | 4 |
| synchronized write | 同步写 | O_SYNC，数据落盘后 write() 才返回 | 5 |
| system call | 系统调用 | 进程请求内核服务的受控入口 | 3 |
| system call service routine | 系统调用服务例程 | 内核中实现某系统调用的函数，如 sys_execve() | 3 |
| system data type | 系统数据类型 | SUSv3 规定的标准 typedef 类型 | 3 |
| System V | System V | AT&T 的 UNIX 分支 | 1 |
| technical corrigendum | 技术勘误 | 对标准技术细节的修正文档 | 1 |
| temporary file | 临时文件 | 程序运行期间使用、结束后删除的文件 | 5 |
| termination status | 终止状态 | 进程终止时留给父进程检查的小非负整数 | 2 |
| The Open Group | The Open Group | UNIX 商标持有者 | 1 |
| thread | 线程 | 共享同一虚拟内存与数据的执行流 | 2 |
| transitional LFS API | 过渡性 LFS API | 以 64 为后缀的函数访问大文件的旧接口 | 5 |
| trap | 陷阱 | 陷入内核的机器指令机制 | 3 |
| trap handler | 陷阱处理程序 | 内核处理陷阱的例程 | 3 |
| umask | 文件模式创建掩码 | 影响新建文件的实际权限 | 4 |
| universal I/O model | 通用 I/O 模型 | open/read/write/close 一组系统调用 | 4 |
| UNIX | UNIX | 操作系统家族与商标名，保留原文 | 1 |
| user ID | 用户 ID | UID，用户的数字标识 | 2 |
| user mode | 用户态 | CPU 只能访问用户空间的运行模式 | 2 |
| virtual file system | 虚拟文件系统 | 以文件接口暴露内核对象的文件系统 | 2 |
| virtual memory | 虚拟内存 | 进程独占的虚拟地址空间抽象 | 2 |
| wrapper function | 包装函数 | C 库中封装系统调用的函数 | 3 |
| X/Open | X/Open | X/Open Company，后与 OSF 合并为 The Open Group | 1 |

