---
title: 术语表
hide:
  - toc
---

# 术语表

<p class="page-lead">全书术语按卷汇集，卷内按英文条目排序；「章」列为该词首次出现的章节，说明中的「—」表示暂无单独释义。</p>

<h2 id="g-vol-1">第一卷　基础与文件 I/O</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| /proc file system | /proc 文件系统 | 以文件形式暴露内核数据结构的虚拟文件系统 | 2 |
| aligned memory | 对齐内存 | 起始地址按指定 2 的幂边界对齐而分配的内存 | 7 |
| alignment | 对齐 | 内存起始地址为某个指定倍数的性质 | 7 |
| all-or-nothing | 要么全改要么不改 | setresuid() 等调用对多个 ID 的修改具备的原子语义 | 9 |
| allocated block | 已分配块 | 已由 malloc() 等返回给调用者、正在使用的内存块 | 7 |
| anonymous mapping | 匿名映射 | 无对应文件、页面初始化为 0 的映射 | 2 |
| ANSI C | ANSI C | 1989 年 ANSI 的 C 语言标准（C89） | 1 |
| application binary interface | 应用二进制接口 | ABI，规定二进制程序运行时如何与内核或库交换信息的规则集 | 6 |
| application programming interface | 应用编程接口 | API，如 SUSv3 一类只保证源码级可移植性的标准化接口 | 6 |
| atomic | 原子的 | 不可被中断、要么全做要么不做 | 4 |
| atomicity | 原子性 | 操作的原子性质 | 4 |
| Austin CSRG | Austin CSRG | 负责合并 POSIX 与 SUS 的工作组 | 1 |
| authenticate | 认证 | 验证用户所声称的身份 | 8 |
| automatic variable | 自动变量 | C 中函数内的局部变量，随函数调用自动创建、随返回自动消失 | 6 |
| background process group | 后台进程组 | 不能从控制终端读写的进程组 | 2 |
| best-fit | 最佳适应 | 扫描空闲列表时取大小最接近需求的块的策略 | 7 |
| binary format identification | 二进制格式标识 | 程序文件中描述可执行文件格式、供内核解释文件其余内容的元信息 | 6 |
| block | 块 | 文件系统分配磁盘空间的基本单位 | 4 |
| block size | 块大小 | 设备物理块或文件系统逻辑块的分配/传输单位（常见 512、1024、4096 字节） | 13 |
| broken-down time | 分解时间 | 把日历时间拆成年、月、日、时、分、秒等字段的 struct tm | 10 |
| BSD | BSD | Berkeley Software Distribution | 1 |
| bss segment | bss 段 | 未初始化数据段的别称，源自旧汇编助记符 block started by symbol | 6 |
| buffer cache | 缓冲区高速缓存 | 内核用于缓存磁盘 I/O 的内存区域 | 4 |
| calendar time | 日历时间 | 自某个标准时点（UNIX 纪元）起度量的时间 | 2 |
| call linkage information | 调用链接信息 | 栈帧中保存的程序计数器等 CPU 寄存器副本 | 6 |
| CAP_FOWNER | CAP_FOWNER | 允许进程为任意文件设置 set-user-ID/set-group-ID 位的能力 | 9 |
| CAP_SETGID | CAP_SETGID | 允许进程任意修改其组 ID 的能力 | 9 |
| CAP_SETUID | CAP_SETUID | 允许进程任意修改其用户 ID 的能力 | 9 |
| CAP_SYS_TIME | CAP_SYS_TIME | 允许进程修改系统时钟的能力 | 10 |
| capability | 能力 | Linux 2.2 起将超级用户特权细分成的单元 | 2 |
| client-server | 客户-服务器 | 由客户端与服务器两个进程组成的应用架构 | 2 |
| clock tick | 时钟滴答 | clock_t 的计时单位；每秒滴答数由 sysconf(_SC_CLK_TCK) 取得 | 10 |
| close-on-exec flag | 执行时关闭标志 | FD_CLOEXEC，exec 时自动关闭描述符 | 4 |
| coalesce | 合并 | 把相邻的空闲块合并为一个更大的空闲块 | 7 |
| codeset | 编码集 | 区域设置名中指定的字符编码集 | 10 |
| collation rule | 排序规则 | 定义字符集「字母」顺序的规则 | 10 |
| command interpreter | 命令解释器 | 读取并执行用户命令的程序 | 2 |
| command-line argument | 命令行参数 | 运行程序时在命令行提供的词 | 2 |
| command-line option | 命令行选项 | 以连字符开头的命令行参数 | 3 |
| comment | 注释 | /etc/passwd 第五字段，passwd 结构的 pw_gecos，源自 GECOS | 8 |
| compatibility library | 兼容库 | 模拟另一 UNIX 变体行为的库 | 1 |
| condition variable | 条件变量 | 线程间同步原语 | 2 |
| conditional-compilation facility | 条件编译设施 | 按条件选择编译代码的机制 | 1 |
| conformance test | 一致性测试 | 判定实现是否符合规范的测试 | 1 |
| consortium | 联盟 | 多个组织组成的协作团体 | 1 |
| controlling terminal | 控制终端 | 与会话关联、至多一个会话可占用的终端 | 2 |
| conversion specification | 转换说明 | printf/strftime 等格式串中以 % 开头的片段 | 10 |
| Coordinated Universal Time | 协调世界时 | UTC，旧称格林尼治标准时间 | 10 |
| core dump | 核心转储 | 进程异常终止时生成的内存转储文件 | 3 |
| credentials | 凭证 | 进程用户 ID 与组 ID 的简称，同 process credentials | 9 |
| current working directory | 当前工作目录 | 解释相对路径名的基准目录 | 2 |
| daemon | 守护进程 | 长期后台运行、无控制终端的进程 | 2 |
| dangling link | 悬空链接 | 指向不存在文件的符号链接 | 2 |
| daylight saving time | 夏令时 | DST，夏季把时钟拨快的制度 | 10 |
| default access control list | 默认访问控制列表 | 父目录上的可选 ACL，影响新文件权限 | 4 |
| DES | 数据加密标准 | Data Encryption Standard，历史 UNIX 口令加密算法 | 8 |
| direct I/O | 直接 I/O | 以 O_DIRECT 绕过缓冲区高速缓存、直接在用户空间与文件/设备间传输数据，也称 raw I/O | 13 |
| directory | 目录 | 内容为文件名及对应引用表的特殊文件 | 2 |
| directory part | 目录部分 | 路径名中最后一个斜杠之前的部分 | 2 |
| directory permissions | 目录权限 | 影响能否访问或创建目录中的文件 | 4 |
| distribution | 发行版 | Linux 内核与用户态软件的组合与分发 | 1 |
| DST regime | 夏令时制度 | 某一时区施行夏令时的规则集合 | 10 |
| dynamic data structure | 动态数据结构 | 大小仅在运行时才能确定的数据结构，如链表、二叉树 | 7 |
| dynamic linker | 动态链接器 | 运行时加载共享库并完成符号解析的程序 | 2 |
| effective user ID | 有效用户 ID | 决定进程访问受保护资源权限的用户 ID | 2 |
| elapsed time | 经过时间 | 自进程起点等固定时点起度量的时间 | 2 |
| encrypted password | 加密口令 | 经 crypt() 单向变换后存放的口令串 | 8 |
| environment list | 环境列表 | 进程用户空间内存中维护的环境变量集合 | 2 |
| environment variable | 环境变量 | 环境列表中 name=value 字符串的 name 部分 | 6 |
| Epoch | 纪元 | UNIX 纪元，即 1970-01-01 00:00:00 UTC | 10 |
| errno | errno | 全局整数变量，保留原文 | 3 |
| error-diagnostic function | 错误诊断函数 | 本书示例中统一处理错误的函数 | 3 |
| execed file | 被执行的文件 | 作为 exec() 参数装入进程内存的可执行文件 | 9 |
| Executable and Linking Format | 可执行与可链接格式 | ELF，现代 UNIX 实现（含 Linux）采用的可执行文件格式 | 6 |
| feature test macro | 特性测试宏 | 控制头文件暴露哪些定义的宏 | 3 |
| file access mode | 文件访问模式 | O_RDONLY/O_WRONLY/O_RDWR | 4 |
| file creation flags | 文件创建标志 | 影响 open() 行为、不可读取或修改 | 4 |
| file descriptor | 文件描述符 | 引用打开文件的（通常较小的）非负整数 | 2 |
| file descriptor flag | 文件描述符标志 | 每个描述符私有，如 close-on-exec | 5 |
| file descriptor table | 文件描述符表 | 每个进程一张 | 5 |
| file hole | 文件空洞 | 文件末尾之外写入数据时留下的未分配区域 | 4 |
| file mapping | 文件映射 | 把文件某区域映射到进程虚拟内存 | 2 |
| file offset | 文件偏移量 | 下一次 read/write 的起始位置 | 4 |
| file-system group ID | 文件系统组 ID | Linux 特有，文件系统操作中与文件系统用户 ID 配对使用 | 9 |
| file-system IDs | 文件系统 ID | 文件系统用户 ID 与文件系统组 ID 的合称 | 9 |
| file-system user ID | 文件系统用户 ID | Linux 特有，与附加组 ID 一起决定文件系统操作权限 | 9 |
| filter | 过滤器 | 从标准输入读取、变换后写到标准输出的程序 | 2 |
| FIPS | 联邦信息处理标准 | Federal Information Processing Standard | 1 |
| first-fit | 首次适应 | 扫描空闲列表时取第一个足够大的块的策略 | 7 |
| flush | 冲刷 | 将缓冲数据写入下一层（内核缓冲或磁盘） | 13 |
| foreground process group | 前台进程组 | 可从控制终端读取输入、向其写出输出的进程组 | 2 |
| free block | 空闲块 | 位于空闲列表中、尚未分配出去的内存块 | 7 |
| free list | 空闲列表 | 由 free() 释放、可供后续 malloc() 复用的内存块链表 | 7 |
| free software | 自由软件 | 与「免费」不同，强调使用/修改/再分发自由 | 1 |
| fully buffered | 全缓冲 | stdio 缓冲模式 _IOFBF，按缓冲区大小为单位读写 | 13 |
| gather output | 聚集输出 | writev() 把多个缓冲区的数据聚集写出 | 5 |
| GNU C Library | GNU C 库 | glibc，Linux 上最常用的 C 库实现 | 3 |
| GNU Project | GNU 项目 | GNU's Not UNIX，自由软件项目 | 1 |
| GPL | GNU 通用公共许可证 | GNU General Public License | 1 |
| Greenwich Mean Time | 格林尼治标准时间 | GMT，UTC 的旧称 | 10 |
| group file | 组文件 | /etc/group，每行四个冒号分隔字段 | 8 |
| group ID | 组 ID | GID，组的数字标识 | 2 |
| group membership | 组成员身份 | 用户属于某个组的关系 | 8 |
| group password | 组口令 | 组的可选口令，现极少使用 | 8 |
| hard limit | 硬限制 | 软限制最多可调整到的上限 | 2 |
| hard link | 硬链接 | 目录中「文件名 + 指针」形式的链接 | 2 |
| hardware clock | 硬件时钟 | 计算机体系结构内置、供内核度量时间的时钟 | 10 |
| hashing function | 散列函数 | 如 MD5 一类的复杂哈希函数 | 8 |
| header file | 头文件 | 声明函数原型与常量的文件 | 3 |
| heap | 堆 | 运行时可动态分配变量内存的区域 | 6 |
| high-water mark | 高水位标记 | 程序运行期间程序中断点曾达到的最高位置 | 7 |
| home directory | 主目录 | 登录后用户的初始目录，成为 HOME 环境变量的值 | 8 |
| i-node | i-node | 索引节点，保留原文 | 5 |
| i-node table | i-node 表 | 记录文件系统内所有文件的 i-node | 5 |
| implementation limit | 实现限制 | 某一具体实现实际强制实施的限制值 | 11 |
| implementation standard | 实现标准 | 由具体 UNIX 实现（BSD/SVR4）事实形成的标准 | 1 |
| independent software vendor | 独立软件供应商 | ISV，独立开发和销售软件的公司 | 1 |
| indeterminate limit | 不确定限制 | 既无法由常量确定、调用相应函数也得不到确定值的限制 | 11 |
| init | init 进程 | 所有进程的父进程，PID 恒为 1 | 2 |
| initialized data segment | 已初始化数据段 | 存放显式初始化的全局与静态变量，值从可执行文件读入 | 6 |
| inline code | 内联代码 | 由编译器直接展开、无需函数调用开销的代码 | 7 |
| internationalization | 国际化 | 使程序可适配多种语言与区域的过程，常缩写为 I18N | 10 |
| interprocess communication | 进程间通信 | IPC，进程之间交换数据与同步动作的机制 | 2 |
| ISO C | ISO C | ISO/IEC 9899 系列 C 语言标准 | 1 |
| jiffy | 节拍 | 软件时钟的计时单位，长度由内核常量 HZ 决定 | 10 |
| job control | 作业控制 | shell 中同时执行和操作多个命令的交互功能 | 2 |
| journaling file system | 日志文件系统 | 记录变更日志的文件系统 | 1 |
| kernel | 内核 | 操作系统的核心 | 1 |
| kernel mode | 内核态 | CPU 可访问用户空间与内核空间的运行模式 | 2 |
| kernel stack | 内核栈 | 内核内存中每进程一块，供系统调用内部函数执行时用作栈 | 6 |
| large file | 大文件 | 超出 32 位可表示范围的文件 | 5 |
| Large File Summit | 大文件峰会 | LFS，扩展 SUSv2 以支持大文件 | 5 |
| large file support | 大文件支持 | 32 位系统上访问大文件的机制 | 4 |
| LDAP | 轻量目录访问协议 | Lightweight Directory Access Protocol，网络目录服务 | 8 |
| leap second | 闰秒 | 为使人历与回归年一致而偶尔插入的 1 秒 | 10 |
| LFS | LFS | Large File Summit 的缩写 | 5 |
| library function | 库函数 | 标准 C 库中的函数 | 3 |
| line-buffered | 行缓冲 | stdio 缓冲模式 _IOLBF，终端设备流的默认模式 | 13 |
| link | 链接 | 文件名与对应文件引用之间的关联 | 2 |
| Linux kernel | Linux 内核 | Linus Torvalds 于 1991 年发起 | 1 |
| locale | 区域设置 | 依赖语言与文化习惯的用户环境子集 | 10 |
| locale category | 区域设置类别 | LC_TIME、LC_NUMERIC 等类别常量 | 10 |
| locality of reference | 引用局部性 | 程序倾向于集中访问相近或最近访问过的内存地址 | 6 |
| localization | 本地化 | 使程序在特定区域按当地习惯工作的过程 | 10 |
| login name | 登录名 | 用户登录时输入的唯一名称；username 为同义俗称 | 8 |
| login shell | 登录 shell | 用户登录时创建以运行 shell 的进程 | 2 |
| LSB | Linux 标准库 | Linux Standard Base，Linux 的二进制兼容标准 | 1 |
| lvalue | 左值 | 指代一块存储区域的表达式 | 3 |
| macro | 宏 | C 预处理器的文本替换机制 | 3 |
| mainline kernel | 主线内核 | Torvalds 维护的官方 Linux 内核 | 1 |
| malloc debugging library | malloc 调试库 | 提供与 malloc 包相同的 API、额外检查内存分配错误的库 | 7 |
| malloc family of functions | malloc 函数族 | malloc 包中用于分配和释放堆内存的一组函数 | 7 |
| malloc package | malloc 包 | C 库中 malloc/calloc/realloc/free 等堆内存分配函数的集合 | 7 |
| mandatory file locking | 强制文件锁定 | 由内核强制执行的文件锁 | 5 |
| MD5 | MD5 | 可替代 DES 的算法，产生 34 字符、以 $ 开头的串 | 8 |
| memory leak | 内存泄漏 | 长期运行的程序持续分配却不释放，导致堆不断增长 | 7 |
| memory mapping | 内存映射 | 通过 mmap() 在进程虚拟地址空间中建立的映射 | 2 |
| memory protection | 内存保护 | 通过页表项标记页的可读、可写、可执行属性 | 6 |
| message catalog | 消息目录 | 存放本地化消息的目录 | 10 |
| message digest | 消息摘要 | MD5 对输入产生的 128 位散列值 | 8 |
| metadata | 元数据 | 描述文件属性的数据（属主、权限、大小、时间戳等） | 13 |
| modifier | 修饰符 | 区域设置命名中的附加修饰部分 | 10 |
| mutex | 互斥量 | 线程间同步原语 | 2 |
| name-value pair | 名-值对 | 环境列表中 name=value 形式的信息单元 | 6 |
| Network Information System | 网络信息系统 | 原文作 Network Information System (NIS)，在网络中分发口令等信息；标准名亦作 Network Information Service | 8 |
| Network Time Protocol | 网络时间协议 | NTP，用于同步系统时钟的协议 | 10 |
| NGROUPS_MAX | NGROUPS_MAX | 进程可隶属的附加组数量上限，2.6.4 起为 65536 | 9 |
| NIS domain name | NIS 域名 | 由 setdomainname() 设置的主机 NIS 域名，不同于 DNS 域名 | 12 |
| node name | 节点名 | utsname.nodename 字段，通常为 DNS 域名中的主机名前缀 | 12 |
| nonblocking | 非阻塞 | 不因等待而挂起的调用方式 | 3 |
| nonblocking I/O | 非阻塞 I/O | 由 O_NONBLOCK 标志启用 | 5 |
| nonblocking mode | 非阻塞模式 | O_NONBLOCK，I/O 不阻塞 | 4 |
| nonlocal goto | 非局部跳转 | 从当前函数跳转到另一函数中某位置的跳转 | 6 |
| normalized codeset | 规范化编码集 | 去掉非字母数字字符、转小写并加 iso 前缀的编码集名 | 10 |
| object library | 目标库 | 包含一组函数已编译目标代码的文件 | 2 |
| off-by-one error | 差一错误 | 循环或指针运算中多访问或少访问一个字节的错误 | 7 |
| one-way encryption | 单向加密 | 无法由密文反推明文的变换 | 8 |
| open file description | 打开的文件描述 | 内核中记录打开文件全部信息的结构 | 5 |
| open file handle | 打开文件句柄 | 打开文件表表项的别称 | 5 |
| open file status flags | 打开文件状态标志 | 可用 fcntl() F_GETFL/F_SETFL 读写 | 4 |
| open file table | 打开文件表 | 系统级的打开的文件描述表 | 5 |
| operating system | 操作系统 | 管理计算机资源的核心软件及其配套工具，或仅指核心软件 | 2 |
| option constant | 选项常量 | unistd.h 中以 _POSIX_ 或 _XOPEN_ 为前缀、用于声明选项支持情况的常量 | 11 |
| page | 页 | 虚拟内存被划分成的小而固定大小的单位 | 6 |
| page boundary | 页边界 | 虚拟内存页的起始地址，程序中断点按页向上取整 | 7 |
| page cache | 页高速缓存 | 内核缓存页面的统一机制，自内核 2.4 起包含文件 I/O 缓冲与内存映射文件页 | 13 |
| page fault | 缺页异常 | 进程引用未驻留页时内核挂起进程、从磁盘装入该页 | 6 |
| page frame | 页框 | RAM 中与页等大的物理内存单元 | 6 |
| page table | 页表 | 每进程一张，描述各虚拟页在 RAM 或磁盘上的位置 | 6 |
| paged memory management unit | 分页内存管理单元 | PMMU，把虚拟地址翻译为物理地址并通告缺页的硬件 | 6 |
| parent process ID | 父进程 ID | PPID，创建该进程的进程标识 | 2 |
| partial write | 部分写 | write() 未能写完请求的全部字节 | 5 |
| password | 口令 | 全章统一译「口令」，不译「密码」 | 8 |
| password aging | 口令时效 | 强制用户定期更换口令的可选特性 | 8 |
| password file | 口令文件 | /etc/passwd，每个用户账户一行 | 8 |
| password shadowing | 口令遮蔽 | 把加密口令移入 /etc/shadow 的机制；启用后 /etc/passwd 口令字段惯例为 x | 8 |
| pathname | 路径名 | 由斜杠分隔的文件名序列 | 2 |
| pathname variable value | 路径名可变值 | 与路径名相关、可能随文件系统而异的限制 | 11 |
| pdflush | pdflush 内核线程 | Linux 2.6 中负责将脏缓冲冲刷到磁盘的常驻内核线程 | 13 |
| PDP-7 | PDP-7 | DEC 小型机，第一个 UNIX 的运行平台 | 1 |
| pending signal | 待决信号 | 已生成但尚未递送给进程的信号 | 2 |
| portability | 可移植性 | 软件在不同实现间迁移的能力 | 1 |
| POSIX | POSIX | Portable Operating System Interface | 1 |
| POSIX.1 | POSIX.1 | 基于 UNIX 的接口标准 | 1 |
| preemptive multitasking | 抢占式多任务 | 由内核决定进程何时获得 CPU 及使用时长的多任务方式 | 2 |
| privileged process | 特权进程 | 有效用户 ID 为 0、绕过权限检查的进程 | 2 |
| process | 进程 | 运行中的程序实例 | 2 |
| process credentials | 进程凭证 | 进程关联的一组用户 ID 与组 ID 的统称 | 9 |
| process group | 进程组 | 一组相关进程，共享进程组标识 | 2 |
| process group leader | 进程组组长 | 进程组中其 PID 成为进程组 ID 的进程 | 2 |
| process ID | 进程 ID | PID，进程的唯一整数标识 | 2 |
| process time | 进程时间 | 进程自创建以来消耗的 CPU 时间 | 10 |
| program | 程序 | 描述如何在运行时构造进程的信息集合，与进程相区别 | 6 |
| program break | 程序中断点 | 堆的顶端边界 | 6 |
| program counter | 程序计数器 | 指向下一条待执行机器语言指令的寄存器 | 6 |
| pseudoterminal | 伪终端 | PTY，主从设备对模拟终端 | 1 |
| race condition | 竞争条件 | 结果异常地取决于进程获得 CPU 的相对顺序 | 5 |
| race hazard | 竞争风险 | 竞争条件的别称 | 5 |
| raw I/O | 裸 I/O | 直接 I/O 的别称，绕过缓冲区高速缓存直接在用户空间与设备间传输数据 | 13 |
| read-ahead | 预读 | 内核在进程需要之前提前将文件后续块读入缓冲区高速缓存的优化 | 13 |
| read-write offset | 读写偏移量 | 文件偏移量的别称 | 4 |
| real time | 实时（日历/经过时间） | 指日历时间或经过时间 | 2 |
| real user ID | 实际用户 ID | 标识进程所属用户的用户 ID | 2 |
| realtime | 实时（系统/应用） | 保证在截止期限内响应的系统或应用 | 2 |
| realtime signal | 实时信号 | SUSv3 实时信号扩展定义的信号，RTSIG_MAX 为其数量上限 | 11 |
| reentrant | 可重入的 | 函数不依赖静态分配内存等共享状态、可被重入的性质 | 6 |
| regular file | 普通文件 | 存储普通数据的文件类型 | 2 |
| resident set | 驻留集 | 某时刻驻留于物理内存页框中的页的集合 | 6 |
| resource limit | 资源限制 | 进程对某类资源消耗的上限 | 2 |
| root | 根 | 超级用户登录名；亦指根目录 / | 2 |
| round-robin time-sharing | 轮转分时调度 | 按时间片轮流分配 CPU 的调度算法 | 10 |
| runtime increasable value | 运行时可增值 | 有固定最小值、但特定系统可在运行时提高的限制 | 11 |
| runtime invariant value | 运行时不变值 | 对实现固定、但可能不确定而省略于 limits.h 的限制 | 11 |
| salt | 盐值 | crypt() 的 2 字符参数，扰动算法以抵御预计算攻击 | 8 |
| saved group ID | 保存的组 ID | saved set-group-ID 的同义简称 | 9 |
| saved set IDs | 保存的设置 ID | saved set-user-ID 与 saved set-group-ID 的合称 | 9 |
| saved set-group-ID | 保存的设置组 ID | 执行程序时从有效组 ID 复制而来，供 set-group-ID 程序暂存特权 | 9 |
| saved set-user-ID | 保存的设置用户 ID | 执行程序时从有效用户 ID 复制而来，供 set-user-ID 程序暂存特权 | 9 |
| saved user ID | 保存的用户 ID | saved set-user-ID 的同义简称 | 9 |
| scatter input | 分散输入 | readv() 把读到的数据分散到多个缓冲区 | 5 |
| scatter-gather I/O | 分散-聚集 I/O | 一次系统调用在多个缓冲区间传输数据 | 5 |
| segment | 段 | 进程的逻辑分区：文本、数据、堆、栈 | 2 |
| segmentation fault | 段错误 | 访问无效内存地址时触发的 SIGSEGV 对应的错误 | 7 |
| semaphore | 信号量 | 用于进程间同步的计数器 | 3 |
| session | 会话 | 一组进程组的集合 | 2 |
| session leader | 会话首进程 | 创建会话、其 PID 成为会话 ID 的进程 | 2 |
| set-group-ID permission bit | set-group-ID 权限位 | 可执行文件上的特殊权限位，由 chmod g+s 设置 | 9 |
| set-group-ID program | set-group-ID 程序 | 执行时把进程有效组 ID 置为可执行文件属组 ID 的程序 | 9 |
| set-user-ID permission bit | set-user-ID 权限位 | 可执行文件上的特殊权限位，由 chmod u+s 设置 | 9 |
| set-user-ID program | set-user-ID 程序 | 执行时把进程有效用户 ID 置为可执行文件属主 ID 的程序；沿用 c2 保留原文 | 9 |
| set-user-ID-root | set-user-ID-root 程序 | 由 root 拥有的 set-user-ID 程序，运行时取得超级用户特权 | 9 |
| shadow group file | 影子组文件 | /etc/gshadow，存放组口令 | 8 |
| shadow password | 影子口令 | 存放在影子口令文件中的加密口令 | 8 |
| shadow password file | 影子口令文件 | /etc/shadow，仅特权程序可读 | 8 |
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
| software clock | 软件时钟 | 内核以节拍为单位维护的时钟 | 10 |
| sparsely populated file | 稀疏文件 | 含大量空洞、占用磁盘块少于名义大小的文件 | 4 |
| spatial locality | 空间局部性 | 倾向于访问与最近访问地址邻近的内存 | 6 |
| stable branch | 稳定分支 | 内核开发中的稳定版本线 | 1 |
| stack | 栈 | 随函数调用与返回动态增减、由栈帧组成的段 | 6 |
| stack frame | 栈帧 | 每次函数调用分配，保存局部变量、实参、返回值与调用链接信息 | 6 |
| stack overflow | 栈溢出 | 栈空间耗尽，调用 alloca() 时行为不可预测 | 7 |
| stack pointer | 栈指针 | 跟踪栈顶当前位置的专用寄存器 | 6 |
| standard C library | 标准 C 库 | C 语言标准规定的函数库 | 3 |
| standard error | 标准错误 | 文件描述符 2 | 2 |
| standard input | 标准输入 | 文件描述符 0 | 2 |
| standard output | 标准输出 | 文件描述符 1 | 2 |
| static library | 静态库 | 编译目标模块的结构化集合 | 2 |
| statically allocated | 静态分配 | 返回的指针指向静态缓冲区，后续调用会覆盖 | 8 |
| statically allocated memory | 静态分配内存 | 位于已初始化或未初始化数据段，其存在独立于函数调用 | 6 |
| stdio buffer | stdio 缓冲区 | 用户空间内由 stdio 库维护的缓冲区 | 13 |
| stdio library | stdio 库 | C 标准 I/O 函数库 | 2 |
| STREAMS | STREAMS 机制 | System V 的流式 I/O 框架，与 stdio 流无关，主线 Linux 内核未实现 | 13 |
| superuser | 超级用户 | 用户 ID 为 0、通常登录名为 root 的用户 | 2 |
| supplementary group ID | 附加组 ID | 进程所属的额外组的 ID | 2 |
| SUSv3 | SUSv3 | 单一 UNIX 规范第 3 版，等同 POSIX.1-2001 | 1 |
| SUSv4 | SUSv4 | 单一 UNIX 规范第 4 版，等同 POSIX.1-2008 | 1 |
| swap area | 交换区 | 用于补充 RAM 的预留磁盘空间 | 2 |
| swap file | 交换文件 | 换出页可能泄露明文口令 | 8 |
| symbolic identifier | 符号标识符 | 人类可读的名称，与数字 ID 相对 | 8 |
| symbolic link | 符号链接 | 含有另一文件名的特殊标记文件 | 2 |
| synchronized I/O completion | 同步 I/O 完成 | SUSv3 术语，指已成功传输到磁盘或被诊断为失败的 I/O 操作 | 13 |
| synchronized I/O data integrity completion | 同步 I/O 数据完整性完成 | O_DSYNC 的语义 | 4 |
| synchronized I/O file integrity completion | 同步 I/O 文件完整性完成 | SUSv3 同步 I/O 完成的一种，要求传输全部更新的文件元数据 | 13 |
| synchronized write | 同步写 | O_SYNC，数据落盘后 write() 才返回 | 5 |
| system call | 系统调用 | 进程请求内核服务的受控入口 | 3 |
| system call service routine | 系统调用服务例程 | 内核中实现某系统调用的函数，如 sys_execve() | 3 |
| system clock | 系统时钟 | 由内核维护的日历时间 | 10 |
| system CPU time | 内核态 CPU 时间 | 进程在内核态执行系统调用等所耗时间 | 10 |
| system data type | 系统数据类型 | SUSv3 规定的标准 typedef 类型 | 3 |
| system limit | 系统限制 | 实现可能对系统特性与资源施加的上限 | 11 |
| system option | 系统选项 | 实现可选择支持或不支持的标准特性 | 11 |
| System V | System V | AT&T 的 UNIX 分支 | 1 |
| technical corrigendum | 技术勘误 | 对标准技术细节的修正文档 | 1 |
| temporal locality | 时间局部性 | 倾向于在不久后再次访问刚访问过的地址 | 6 |
| temporary file | 临时文件 | 程序运行期间使用、结束后删除的文件 | 5 |
| termination status | 终止状态 | 进程终止时留给父进程检查的小非负整数 | 2 |
| territory | 地区 | 区域设置命名中的地区部分 | 10 |
| text segment | 文本段 | 存放程序机器语言指令、只读且可共享的内存段 | 6 |
| The Open Group | The Open Group | UNIX 商标持有者 | 1 |
| thread | 线程 | 共享同一虚拟内存与数据的执行流 | 2 |
| thread group | 线程组 | Linux 2.4 为支持 POSIX 线程模型引入的概念，组内线程共享同一进程 ID | 12 |
| thread ID | 线程 ID | TID，gettid() 返回的线程唯一标识 | 12 |
| timezone | 时区 | 按地理位置划分的时间制度 | 10 |
| timezone file | 时区文件 | /usr/share/zoneinfo 下描述某地区时间制度的文件 | 10 |
| tracing | 跟踪 | 把内存分配函数的调用记录到文件以供事后分析 | 7 |
| transitional LFS API | 过渡性 LFS API | 以 64 为后缀的函数访问大文件的旧接口 | 5 |
| trap | 陷阱 | 陷入内核的机器指令机制 | 3 |
| trap handler | 陷阱处理程序 | 内核处理陷阱的例程 | 3 |
| tropical year | 回归年 | 天文意义上的精确年，约 365.24219 天 | 10 |
| umask | 文件模式创建掩码 | 影响新建文件的实际权限 | 4 |
| unbuffered | 不缓冲 | stdio 缓冲模式 _IONBF，stderr 的默认模式 | 13 |
| uninitialized data segment | 未初始化数据段 | 存放未显式初始化的全局与静态变量，程序启动前由系统清零 | 6 |
| universal I/O model | 通用 I/O 模型 | open/read/write/close 一组系统调用 | 4 |
| UNIX | UNIX | 操作系统家族与商标名，保留原文 | 1 |
| unprivileged process | 非特权进程 | 有效用户 ID 非零、须遵守内核权限检查的进程 | 9 |
| unwinding the stack | 栈展开 | longjmp() 丢弃中间各函数栈帧、重置栈指针的过程 | 6 |
| user account | 用户账户 | 口令文件中的一条用户记录 | 8 |
| user authentication | 用户认证 | 依据用户名与口令验证身份 | 8 |
| user CPU time | 用户态 CPU 时间 | 进程在用户态执行所耗时间 | 10 |
| user ID | 用户 ID | UID，用户的数字标识 | 2 |
| user list | 用户列表 | 组文件第四字段，逗号分隔的用户名 | 8 |
| user mode | 用户态 | CPU 只能访问用户空间的运行模式 | 2 |
| user stack | 用户栈 | 进程用户空间中的栈，与内核栈相区别 | 6 |
| username | 用户名 | 登录名的俗称，正文中与 login name 区分使用 | 8 |
| vanilla kernel | 原版内核 | 未经修改补丁的内核主线版本，区别于发行版内核 | 13 |
| virtual file system | 虚拟文件系统 | 以文件接口暴露内核对象的文件系统 | 2 |
| virtual memory | 虚拟内存 | 进程独占的虚拟地址空间抽象 | 2 |
| virtual memory management | 虚拟内存管理 | 利用引用局部性高效使用 CPU 与 RAM 的技术 | 6 |
| virtual time | 虚拟时间 | 进程在用户态执行所花的 CPU 时间，即 user CPU time | 10 |
| wall clock time | 墙上时钟时间 | 经过时间的同义说法 | 10 |
| wrapper function | 包装函数 | C 库中封装系统调用的函数 | 3 |
| X/Open | X/Open | X/Open Company，后与 OSF 合并为 The Open Group | 1 |
| Year 2038 problem | 2038 年问题 | 32 位有符号 time_t 在 2038-01-19 溢出的问题 | 10 |

<h2 id="g-vol-2">第二卷　文件系统与属性</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| access ACL | 访问 ACL | 决定进程访问文件时的权限 | 17 |
| access control list (ACL) | 访问控制列表 | 逐用户或逐组指定文件权限的扩展权限机制，Linux 2.6 起支持 | 17 |
| ACL entry | ACL 条目 | 由标签类型、可选标签限定符与权限集组成 | 17 |
| append-only file | 只追加文件 | 设置 FS_APPEND_FL 后仅能以 O_APPEND 方式写入的文件 | 15 |
| bind mount | 绑定挂载 | 把目录或文件挂载到层级中另一位置的机制 | 14 |
| bit mask | 位掩码 | 以位或方式组合指定所监控事件的掩码 | 19 |
| block device | 块设备 | 按块处理数据的设备，如磁盘、磁带机 | 14 |
| block group | 块组 | ext2 把文件系统划分为的等大小分组 | 14 |
| boot block | 引导块 | 文件系统中的第一个块，存放引导信息 | 14 |
| character device | 字符设备 | 按逐字符处理数据的设备，如终端、键盘 | 14 |
| chroot jail | chroot 监牢 | 通过 chroot() 把进程限制在文件系统某一子树中的隔离环境 | 18 |
| cookie | cookie | 关联重命名相关事件的 32 位标识值 | 19 |
| data block | 数据块 | 存放构成文件与目录的数据的块 | 14 |
| default ACL | 默认 ACL | 目录上的 ACL，决定其中新建文件与子目录的 ACL（总表已有「默认访问控制列表」译法） | 17 |
| dereference | 解引用 | 对符号链接名追溯其指向的文件 | 15 |
| device driver | 设备驱动程序 | 内核中处理某类设备全部 I/O 请求的代码单元 | 14 |
| device file | 设备文件 | device special file 的简称 | 14 |
| device special file | 设备特殊文件 | 对应系统上设备的文件，亦称设备文件 | 14 |
| direct pointer | 直接指针 | i-node 中直接指向文件数据块的指针 | 14 |
| directory entry | 目录项 | 目录表中的一条「文件名 + i-node 号」记录 | 18 |
| directory stream | 目录流 | opendir() 返回的 DIR 类型句柄，用于后续 readdir() 等调用 | 18 |
| directory subtree | 目录子树 | 目录及其所有下级目录构成的整体 | 19 |
| disk partition | 磁盘分区 | 磁盘上划分出的互不重叠的区域，内核视作独立设备 | 14 |
| dnotify | dnotify | inotify 之前的旧文件事件监控机制，基于信号通知 | 19 |
| double indirect pointer | 双重间接指针 | 指向指针块的指针块的指针 | 14 |
| EA namespace | 扩展属性命名空间 | user/trusted/system/security 等功能分类前缀 | 16 |
| event queue | 事件队列 | inotify 实例中有序排列的待读事件 | 19 |
| ext2 extended file attributes | ext2 扩展文件属性 | i-node 标志的别称 | 15 |
| extended ACL | 扩展 ACL | 额外含 ACL_USER、ACL_GROUP、ACL_MASK 条目的 ACL | 17 |
| extended attribute (EA) | 扩展属性 | 以名–值对形式关联到文件 i-node 的元数据，Linux 2.6 起支持 | 16 |
| file capabilities | 文件能力 | 与可执行文件关联的能力（第 39 章） | 16 |
| file event | 文件事件 | 受监控文件或目录上发生的事件 | 19 |
| file metadata | 文件元数据 | 描述文件属性的数据；总表中已有 metadata（元数据），本章统一作「文件元数据」 | 15 |
| file permission mask | 文件权限掩码 | st_mode 中为属主/组/其他定义读、写、执行权限的 9 位掩码 | 15 |
| file system | 文件系统 | 文件与目录的有组织集合 | 14 |
| file timestamp | 文件时间戳 | st_atime、st_mtime、st_ctime 三类时间戳 | 15 |
| file tree walk | 文件树遍历 | nftw（new file tree walk）名称的由来，递归走完整棵目录树 | 18 |
| file type | 文件类型 | st_mode 高位段标识的文件类别（普通文件、目录、设备等） | 15 |
| fragmentation | 碎片 | 空闲磁盘空间被切成大量过小而无法利用的碎片 | 14 |
| group class | 组类 | ACL 中所有 ACL_USER、ACL_GROUP、ACL_GROUP_OBJ 条目的集合 | 17 |
| handle | 句柄 | 指代对象或数据结构的抽象术语，表示形式由 API 实现私有 | 17 |
| i-node flag | i-node 标志 | 控制内核处理文件行为的非标准 Linux 扩展，经 ioctl() 或 chattr 设置 | 15 |
| immutable file | 不可变文件 | 设置 FS_IMMUTABLE_FL 后内容与元数据均不可修改的文件 | 15 |
| indirect pointer | 间接指针 | 指向「指针块」的指针 | 14 |
| inotify | inotify | Linux 特有的文件事件监控机制，自内核 2.6.13 起提供 | 19 |
| inotify file descriptor | inotify 文件描述符 | 引用 inotify 实例的文件描述符 | 19 |
| inotify instance | inotify 实例 | 由 inotify_init() 创建、以文件描述符引用的监控上下文 | 19 |
| input event | 输入事件 | 可经 inotify_add_watch() 的 mask 指定的事件位 | 19 |
| journal | 日志 | 日志文件系统中记录元数据更新的磁盘文件 | 14 |
| link count | 链接计数 | st_nlink 字段，指向文件的（硬）链接数 | 15 |
| logical block | 逻辑块 | 文件系统分配空间的基本单位，由若干连续物理块组成 | 14 |
| long text form | 长文本形式 | 每行一个 ACL 条目、可含 # 注释的文本表示 | 17 |
| major ID | 主设备号 | 标识设备大类、供内核查找驱动程序的编号 | 14 |
| minimal ACL | 最小 ACL | 仅含 ACL_USER_OBJ、ACL_GROUP_OBJ、ACL_OTHER 三个条目，语义等价于传统权限 | 17 |
| minor ID | 次设备号 | 在同一大类内唯一标识某具体设备的编号 | 14 |
| mount namespace | 挂载命名空间 | 每进程各自可见的一组挂载点 | 14 |
| mount point | 挂载点 | 文件系统挂载到目录层级中的位置 | 14 |
| mount stacking | 挂载堆叠 | 在同一挂载点上叠加多个挂载 | 14 |
| os2 namespace | os2 命名空间 | JFS 独有，兼容传统 OS/2 文件系统扩展属性 | 16 |
| output event | 输出事件 | read() 返回的 inotify_event.mask 中可能出现的事件位 | 19 |
| padding null byte | 填充空字节 | 为使后续 inotify_event 对齐而填充的空字节 | 19 |
| permission bit | 权限位 | st_mode 低 12 位中控制访问权限的位 | 15 |
| permission set | 权限集 | 条目授予的读、写、执行权限 | 17 |
| physical block | 物理块 | 驱动器可读写的最小信息单位，通常 512 字节 | 14 |
| platter | 盘片 | 硬盘中高速旋转的磁性圆盘 | 14 |
| postorder traversal | 后序遍历 | 先处理目录内容、最后处理目录本身的树遍历方式（FTW_DEPTH） | 18 |
| preorder traversal | 先序遍历 | 先处理目录本身、再处理其中文件与子目录的树遍历方式 | 18 |
| queue limit | 队列限制 | 内核对 inotify 事件队列等资源设置的限制 | 19 |
| recursive bind mount | 递归绑定挂载 | 连同子挂载一并复制的绑定挂载 | 14 |
| reserved block | 保留块 | 为超级用户预留的文件系统块 | 14 |
| restricted deletion flag | 受限删除标志 | 目录 sticky 位的现代用途：仅属主或目录属主可删除/更名文件 | 15 |
| root directory | 根目录 | 决定绝对路径名解释起点的进程属性；亦指文件系统的 / | 18 |
| rotational latency | 旋转延迟 | 等待目标扇区转到磁头下方所需时间 | 14 |
| sector | 扇区 | 磁道划分出的区段，由若干物理块组成 | 14 |
| security EA | security 扩展属性 | 存储文件安全标签、关联文件能力的扩展属性 | 16 |
| seek time | 寻道时间 | 磁头移动到目标磁道所需时间 | 14 |
| shared subtree | 共享子树 | 可在挂载命名空间之间受控传播挂载的机制 | 14 |
| short text form | 短文本形式 | 以逗号分隔 ACL 条目的单行文本表示 | 17 |
| soft link | 软链接 | 符号链接（symbolic link）的别称 | 18 |
| stat structure | stat 结构 | stat()/lstat()/fstat() 填充的文件信息结构，字段以 st_ 开头 | 15 |
| sticky bit | sticky 位 | 权限位 01000；目录上作受限删除标志 | 15 |
| superblock | 超级块 | 紧随引导块、记录文件系统参数信息的块 | 14 |
| sysfs | sysfs | 经 /sys 挂载的伪文件系统，向用户空间导出设备等信息 | 14 |
| system EA | system 扩展属性 | 内核用于关联系统对象（如访问控制列表）的扩展属性 | 16 |
| tag qualifier | 标签限定符 | ACL_USER 与 ACL_GROUP 条目中标识具体用户或组的 UID/GID | 17 |
| tag type | 标签类型 | 条目适用的用户类别：ACL_USER_OBJ/ACL_USER/ACL_GROUP_OBJ/ACL_GROUP/ACL_MASK/ACL_OTHER | 17 |
| tail packing | 尾部打包 | Reiserfs 把小文件尾部塞入元数据块以节省空间的特性 | 14 |
| tmpfs | tmpfs | Linux 的虚拟内存文件系统 | 14 |
| track | 磁道 | 盘面上的一组同心圆 | 14 |
| transaction | 事务 | 一组相关的元数据更新 | 14 |
| transfer time | 传输时间 | 实际传输所需块的时间 | 14 |
| triple indirect pointer | 三重间接指针 | 三重间接寻址的最高层指针 | 14 |
| trusted EA | trusted 扩展属性 | 须 CAP_SYS_ADMIN 特权才能操作的扩展属性 | 16 |
| udev | udev | Linux 2.6 中动态维护 /dev 下设备项的程序 | 14 |
| user EA | user 扩展属性 | 非特权进程可按文件权限读写的扩展属性 | 16 |
| virtual file switch | 虚拟文件开关 | virtual file system (VFS) 的别称 | 14 |
| virtual memory file system | 虚拟内存文件系统 | 驻留内存、必要时可使用交换空间的文件系统 | 14 |
| watch descriptor | 监控描述符 | inotify_add_watch() 返回、用于引用监控项的非负整数 | 19 |
| watch item | 监控项 | 由路径名与事件掩码组成的监控条目 | 19 |
| watch list | 监控列表 | inotify 实例中全部监控项的集合 | 19 |

<h2 id="g-vol-3">第三卷　信号与进程管理</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| abnormal process termination | 异常进程终止 | 由信号导致的进程终止，区别于调用 exit() 的正常终止 | 20 |
| abnormal termination | 异常终止 | 由默认动作为终止进程的信号所导致的终止 | 25 |
| accounting record | 记账记录 | 进程终止时写入记账文件的记录，含资源使用统计 | 28 |
| adopt | 收养 | init 接管孤儿进程成为其父进程 | 26 |
| alternate signal stack | 备用信号栈 | 调用信号处理函数时替代标准进程栈使用的内存区域 | 21 |
| arm a timer | 装填定时器 | 用 timer_settime() 启动定时器 | 23 |
| async-signal-safe | 异步信号安全的 | 可在信号处理函数中安全调用的函数所具备的性质 | 20 |
| async-signal-safe function | 异步信号安全函数 | 实现保证可从信号处理函数中安全调用的函数 | 21 |
| asynchronous signal generation | 异步信号生成 | 由内核或其他进程发送信号，接收方无法精确预知递送时刻 | 22 |
| block-buffered | 块缓冲 | stdio 全缓冲的别称，标准输出重定向到文件时的默认模式 | 25 |
| broadcast signal | 广播信号 | 以 kill(-1) 向有权限发送的所有进程发送的信号 | 20 |
| built-in command | 内建命令 | 由 shell 自身直接执行、不 fork 也不 exec 的命令 | 27 |
| checkpoint | 检查点 | 转储应用程序状态以便日后恢复继续计算的机制 | 28 |
| checksum | 校验和 | 由文件内容算出的数值，用于验证内容未被替换 | 27 |
| child process | 子进程 | 由 fork() 创建的新进程，是父进程的（近乎）精确副本 | 24 |
| compressed clock ticks | 压缩时钟滴答 | comp_t 类型所表示的浮点式时钟滴答计数（3 位指数 + 13 位尾数） | 28 |
| container | 容器 | 一种轻量级虚拟化形式，同内核上的进程组彼此隔离 | 28 |
| controlling process | 控制进程 | 终端断开时接收 SIGHUP 的进程 | 20 |
| copy-on-write | 写时复制 | 内核让父子进程共享只读页面、修改时才复制的技术 | 24 |
| core dump file | 核心转储文件 | 进程终止时生成的内存映像文件；总表已有 core dump（核心转储），本章侧重文件实体 | 22 |
| core pattern | 核心转储文件名模板 | /proc/sys/kernel/core_pattern 中控制核心转储文件命名与位置的模板 | 22 |
| CPU-time clock | CPU 时间时钟 | 度量进程或线程所消耗 CPU 时间的时钟 | 23 |
| default disposition | 默认处置 | 未设置处理函数时内核对信号执行的预设动作 | 22 |
| deregister | 注销 | 取消先前注册的退出处理函数 | 25 |
| disarm a timer | 解除定时器 | 用 timer_settime() 把 it_value 置零以停止定时器 | 23 |
| ELF interpreter | ELF 解释器 | 可执行文件通过 PT_INTERP 指定的、负责装入并运行该文件的程序 | 27 |
| exec operation | exec 操作 | 用任一 exec 系列调用装入新程序的通称 | 27 |
| exit handler | 退出处理函数 | 进程正常终止时由 exit() 自动调用的、程序员注册的函数 | 25 |
| field separator | 字段分隔符 | IFS 变量定义、用于把命令切分为词的分隔字符 | 27 |
| format specifier | 格式说明符 | core_pattern 中以 % 开头、运行时被替换为具体值的片段 | 22 |
| futex | 快速用户空间互斥量 | futex，内核把 ctid 所指位置当作的高效同步原语 | 28 |
| guard variable | 保护变量 | 用于确保初始化先于信号处理函数的同步标志变量 | 21 |
| hardware exception | 硬件异常 | 硬件检测到错误并通知内核，内核据此向相关进程发送信号 | 20 |
| hardware-generated signal | 硬件生成信号 | 由硬件异常（如除以零、非法内存访问）同步产生的信号 | 22 |
| high-resolution timer | 高精度定时器 | 自内核 2.6.21 起可选支持（CONFIG_HIGH_RES_TIMERS），精度不再受软件时钟节拍限制 | 23 |
| install a signal handler | 安装信号处理函数 | 即建立（establish）信号处理函数，通知内核在信号递送时调用之 | 20 |
| interpreter | 解释器 | 读入文本形式的命令并执行它们的程序，与编译器相对 | 27 |
| interpreter script | 解释器脚本 | 以 #! 行指明解释器的可执行文本文件 | 27 |
| interruptible process sleep | 可中断进程睡眠 | TASK_INTERRUPTIBLE 状态，进程等待事件时可被信号唤醒 | 22 |
| interval timer | 间隔定时器 | 在未来某一时点到期、此后可选地按固定间隔重复到期的定时器 | 23 |
| kernel scheduling entity (KSE) | 内核调度实体 | 内核调度器所处理的对象，线程与进程均为 KSE | 28 |
| lightweight virtualization | 轻量级虚拟化 | 与容器相关、各隔离环境共享同一内核的虚拟化 | 28 |
| memory footprint | 内存足迹 | 进程使用的虚拟内存页范围 | 24 |
| monotonic clock | 单调时钟 | 自过去某个固定时点起单调递增、不可设置的时钟（CLOCK_MONOTONIC） | 23 |
| nonreentrant function | 非可重入函数 | 使用静态分配状态、不可被信号处理器重入的函数 | 21 |
| normal termination | 正常终止 | 调用 _exit()/exit() 或从 main() 返回所导致的终止 | 25 |
| notification method | 通知方式 | 定时器到期时通知进程的方法，由 sigevent.sigev_notify 指定 | 23 |
| null signal | 空信号 | 信号编号 0，不发送信号，仅用于检查进程存在性或权限 | 20 |
| one-shot timer | 一次性定时器 | 仅到期一次、不再重复的定时器；setitimer()/timer_settime() 的 it_interval 为 0 时即为此类 | 23 |
| orphan | 孤儿进程 | 父进程先终止、由 init 收养的进程 | 26 |
| orphaned process group | 孤儿进程组 | 因父进程终止而失去上级进程组依托的进程组 | 25 |
| out-of-band data | 带外数据 | 亦称紧急数据，socket 上需优先处理的数据 | 20 |
| overrun count | 溢出计数 | 实时信号在被阻塞期间重复生成的次数，存于 si_overrun | 21 |
| parent process | 父进程 | 调用 fork() 创建子进程的进程 | 24 |
| path prefix | 路径前缀 | PATH 中以冒号分隔的每个目录名 | 27 |
| periodic timer | 周期性定时器 | 按固定间隔重复到期的定时器 | 23 |
| poll | 轮询 | 以非阻塞方式反复检查事件是否发生 | 26 |
| POSIX clock | POSIX 时钟 | 以纳秒精度计时的时钟接口，最初定义于 POSIX.1b | 23 |
| process accounting | 进程记账 | 内核在每个进程终止时写入记账记录的特性 | 28 |
| process accounting file | 进程记账文件 | 保存记账记录的系统级文件，如 /var/log/pacct | 28 |
| process attribute | 进程属性 | 进程的地址空间、凭证、信号、定时器等诸项状态 | 28 |
| process image | 进程映像 | exec 时由可执行文件各段构造出的进程内存布局 | 27 |
| profiling timer | 剖析定时器 | 统计进程所用 CPU 时间的定时器，含用户态与内核态 | 20 |
| program termination routine | 程序终止例程 | System V 旧手册对退出处理函数的称呼 | 25 |
| queued signal | 排队信号 | 已生成并存入队列、等待多次递送的实时信号实例 | 22 |
| real-time clock | 实时时钟 | 度量墙上时钟时间、可设置的时钟（CLOCK_REALTIME）；区别于 real-time timer（实时定时器） | 23 |
| real-time timer | 实时定时器 | 按墙上时钟时间计时的定时器，由 alarm()/setitimer() 设置；区别于 realtime signal | 20 |
| realtime signal queue | 实时信号队列 | 内核中为实时信号维护、可容纳同一信号多个实例的队列 | 22 |
| reap | 回收 | 父进程取回已终止子进程的状态并清除其进程表条目 | 26 |
| restart of interrupted system call | 被中断系统调用的重启 | 信号处理函数返回后内核自动重启慢系统调用的机制，由 SA_RESTART 控制 | 22 |
| SA_NODEFER | SA_NODEFER | sigaction 标志，执行处理器期间不阻塞该信号，保留原文 | 21 |
| SA_ONSTACK | SA_ONSTACK | sigaction 标志，在备用栈上创建处理器栈帧，保留原文 | 21 |
| SA_RESTART | SA_RESTART | sigaction 标志，自动重启被打断的系统调用，保留原文 | 21 |
| SA_SIGINFO | SA_SIGINFO | sigaction 标志，启用三参数信号处理函数，保留原文 | 21 |
| scalar type | 标量类型 | 整数、指针等只表示单个值的类型 | 25 |
| script | 脚本 | 存放供解释器读入执行的命令的文本文件 | 27 |
| self-pipe trick | 自管道技巧 | 用管道把信号到达转换为文件描述符可读事件的技术（第 63 章） | 22 |
| semaphore undo value | 信号量撤销值 | System V 信号量的 semadj 撤销量，随 fork()/exec() 处理不同 | 28 |
| shell expansion | 外壳展开 | shell 在命令执行前对词所做的各种替换与展开 | 27 |
| sig_atomic_t | sig_atomic_t | 保证原子访问的数据类型，保留原文 | 21 |
| sigaltstack() | sigaltstack() | 建立/查询备用信号栈的系统调用，保留原文 | 21 |
| siginfo_t | siginfo_t | 携带信号附加信息的结构，保留原文 | 21 |
| siginfo_t structure | siginfo_t 结构 | 保留原文 | 21 |
| siginterrupt() | siginterrupt() | 修改信号 SA_RESTART 设置的函数，保留原文 | 21 |
| signal delivery | 信号递送 | 把已生成的信号交给目标进程的过程 | 20 |
| signal disposition | 信号处置 | 进程收到信号时所采取的动作，可为默认、忽略或执行处理函数 | 20 |
| signal generation | 信号生成 | 某事件导致信号产生的过程 | 20 |
| signal is pending | 信号待决 | 信号已生成但尚未递送的状态 | 20 |
| signal mask and wait | 掩码后等待 | 原子地设置信号掩码并挂起等待信号的模式，由 sigsuspend() 提供 | 22 |
| signal number | 信号编号 | 标识信号的整数，从 1 开始顺序编号 | 20 |
| signal queue limit | 信号队列限制 | 可排队实时信号数量的上限，达到上限时 sigqueue() 失败并置 errno 为 EAGAIN | 22 |
| signal set | 信号集 | 用 sigset_t 表示的多个信号的集合 | 20 |
| signal stack | 信号栈 | 备用信号栈的简称 | 21 |
| slow device | 慢速设备 | 可能无限阻塞的 I/O 设备（如终端、管道） | 21 |
| software interrupt | 软件中断 | 信号常被描述为软件中断，类比硬件中断打断程序正常执行流 | 20 |
| spawn | spawn（派生） | 其他操作系统中合并 fork 与 exec 的单一操作；posix_spawn() 亦基于此概念 | 24 |
| standard signal | 标准信号 | 传统信号，Linux 上编号 1～31；与实时信号相对 | 20 |
| status event | 状态事件 | waitid() 每次等待所消费的一次子进程状态变化 | 26 |
| sure kill signal | 必杀信号 | SIGKILL 的别称，不可阻塞、忽略或捕获 | 20 |
| sure stop signal | 必停信号 | SIGSTOP 的别称，不可阻塞、忽略或捕获 | 20 |
| synchronous signal generation | 同步信号生成 | 进程执行指令直接产生信号，递送时机精确可预测 | 22 |
| synchronously wait for a signal | 同步等待信号 | 进程主动阻塞并等待信号到达，而非异步另行处理，如 sigwaitinfo()、signalfd() | 22 |
| terminal special character | 终端特殊字符 | 可产生信号的终端字符，如中断字符、挂起字符、退出字符 | 20 |
| terminal-generated signal | 终端生成信号 | 由终端产生的信号，如 SIGHUP、SIGINT、SIGQUIT 等；exec 时若其处置为 SIG_IGN 通常不应更改 | 22 |
| thread group identifier (TGID) | 线程组标识符 | 同一线程组内所有 KSE 共享的标识，即 getpid() 返回的进程 ID | 28 |
| thread group leader | 线程组首线程 | 新线程组中 TID 与 TGID 相同的首个线程 | 28 |
| thread-local storage (TLS) | 线程局部存储 | 每个线程各自独立的一份存储，见 31.4 节 | 28 |
| timer expiration | 定时器到期 | 定时器计数到达零、产生通知的时刻 | 23 |
| timer ID | 定时器 ID | timer_t 类型的定时器标识句柄，由 timer_create() 返回 | 23 |
| timer overrun | 定时器溢出 | 定时器在通知被处理前多次到期、而信号只递送一次的情形；总表已有 overrun count（溢出计数） | 23 |
| timerfd | timerfd 设施 | Linux 特有，令定时器到期事件可从文件描述符读取的 API | 23 |
| uninterruptible process sleep | 不可中断进程睡眠 | TASK_UNINTERRUPTIBLE 状态，如等待磁盘 I/O 完成，信号递送被推迟 | 22 |
| user-context information | 用户上下文信息 | ucontext_t 结构描述的、信号处理器调用前的进程状态 | 21 |
| virtual timer | 虚拟定时器 | 只统计进程用户态 CPU 时间的定时器 | 20 |
| wait status | 等待状态 | wait()/waitpid() 返回的状态值，涵盖终止、停止与继续四类事件 | 26 |
| waitable state | 可等待状态 | waitid() 指定 WNOWAIT 时子进程状态未被消费、仍可再次等待的状态 | 26 |
| zombie | 僵尸进程 | 已终止但父进程尚未 wait() 回收的进程，仅剩进程表条目 | 26 |

<h2 id="g-vol-4">第四卷　线程与系统服务</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| acquire | 获取 | 与 lock 同义的术语：取得互斥量的锁 | 30 |
| address-space randomization | 地址空间随机化 | 随机变化栈及内存映射位置以增加攻击难度 | 38 |
| advisory locking | 劝告性加锁 | 线程可自愿忽略、不加锁而直接访问共享变量 | 30 |
| algorithmic-complexity attack | 算法复杂度攻击 | 构造输入使数据结构退化、性能骤降 | 38 |
| allowed capability | 允许能力 | 文件可继承能力的旧称，已废弃 | 39 |
| anonymous version tag | 匿名版本标签 | 省略版本标签名时版本节点所具有的标签 | 42 |
| archive | 归档文件 | 静态库的别称，由 ar(1) 创建维护 | 41 |
| asynchronous cancelability | 异步可取消性 | 线程可在任意机器指令处被取消的可取消类型 | 32 |
| audit trail | 审计线索 | 按时间顺序保留的历史记录 | 40 |
| background job | 后台作业 | 在后台进程组中运行、不能读控制终端的作业 | 34 |
| barrier | 屏障 | 使一组线程相互等待、全部到达后才继续的同步原语 | 33 |
| batch execution | 批处理执行 | SCHED_BATCH 策略的用途 | 35 |
| bit-mapped monitor | 位图显示器 | 以像素而非字符单元显示图形的显示器 | 34 |
| buffer overrun | 缓冲区溢出 | 输入值或复制的字符串超出已分配的缓冲区空间 | 38 |
| cancelability state | 可取消状态 | PTHREAD_CANCEL_ENABLE/DISABLE，决定线程是否响应取消请求 | 32 |
| cancelability type | 可取消类型 | PTHREAD_CANCEL_DEFERRED/ASYNCHRONOUS，决定响应取消的时机 | 32 |
| cancellation point | 取消点 | 延迟取消生效所必须到达的一组函数调用 | 32 |
| cancellation request | 取消请求 | 要求目标线程终止的请求，由 pthread_cancel() 发送 | 32 |
| capability bounding set | 能力边界集 | 限制 exec() 可获得的能力，并作为可继承集上界 | 39 |
| capability set | 能力集 | 进程或文件关联的 permitted/effective/inheritable 集合 | 39 |
| capability transformation | 能力转换 | exec() 时按公式由旧能力集和文件能力集算出新能力集 | 39 |
| capability-aware | 能力感知的 | 按能力框架设计、自行升降能力的程序 | 39 |
| capability-dumb | 能力无感知的 | 不知道能力机制、按传统 set-user-ID-root 方式设计的程序 | 39 |
| capability-only environment | 纯能力环境 | root 不享受任何特殊待遇、仅靠能力授权的环境 | 39 |
| cleanup handler | 清理处理函数 | 线程被取消或经 pthread_exit() 终止时自动执行的函数 | 32 |
| coarse granularity | 粗粒度 | 以有效用户 ID 是否为 0 划分权限的缺点 | 39 |
| compromise | 攻破 | 系统、程序或安全因缺陷或攻击而受损 | 38 |
| condition variable attributes object | 条件变量属性对象 | pthread_condattr_t | 29 |
| constructor attribute | constructor 属性 | gcc 属性，标记库加载时自动执行的函数 | 42 |
| CPU affinity | CPU 亲和性 | 限制线程只能在特定 CPU 上运行的 Linux 特有属性，见 35.4 节 | 29 |
| CPU affinity mask | CPU 亲和性掩码 | 用 cpu_set_t 表示的 CPU 集合 | 35 |
| critical section | 临界区 | 访问共享资源、其执行应具原子性的代码段 | 30 |
| current job | 当前作业 | 最近在前台停止、否则最近在后台启动的作业，记作 %% 或 %+ | 34 |
| deadlock | 死锁 | 两个或多个线程各持一把锁并相互等待对方持有的锁 | 30 |
| deferred cancelability | 延迟可取消性 | 取消请求保留到到达取消点才生效的可取消类型 | 32 |
| denial-of-service attack | 拒绝服务攻击 | 使合法客户端无法使用某项服务 | 38 |
| dependency tree | 依赖树 | 某共享库及其递归加载的全部依赖库的集合 | 42 |
| destructor | 析构函数 | 线程终止时由 Pthreads API 自动调用、用于释放其 TSD 块的函数 | 31 |
| destructor attribute | destructor 属性 | gcc 属性，标记库卸载时自动执行的函数 | 42 |
| detach | 分离 | 用 pthread_detach() 把线程标记为 detached | 29 |
| detached | 分离的 | 线程终止后由系统自动清理，不可再连接 | 29 |
| disk quota | 磁盘配额 | 限制用户或组可用的磁盘空间 | 38 |
| distributed attack | 分布式攻击 | 借助多台不知情的中间主机向目标发起攻击 | 38 |
| dlopen API | dlopen API | 动态链接器的运行时加载接口，保留原文 | 42 |
| dumb terminal | 哑终端 | 只能显示 ASCII 字符的物理终端设备 | 34 |
| dynamic dependency list | 动态依赖列表 | 程序全部共享库依赖的清单 | 41 |
| dynamic linking | 动态链接 | 运行时由动态链接器加载并链接共享库的过程 | 41 |
| dynamic linking loader | 动态链接加载器 | 动态链接器的别称 | 41 |
| dynamically loaded library | 动态加载库 | 运行时经 dlopen() 装入的共享库 | 42 |
| effective capability set | 有效能力集 | 内核执行权限检查时实际使用的能力集 | 39 |
| facility | 设施 | syslog 消息中标识产生程序类别的属性 | 37 |
| file capability set | 文件能力集 | 与可执行文件关联的能力集，存于 security.capability | 39 |
| file descriptor leak | 文件描述符泄漏 | 程序未关闭已打开的文件描述符 | 37 |
| forced capability | 强制能力 | 文件许可能力的旧称，已废弃 | 39 |
| foreground job | 前台作业 | 在前台进程组中运行、可读写控制终端的作业 | 34 |
| fork bomb | fork 炸弹 | 通过不断 fork 耗尽系统资源的程序 | 35 |
| fork handler | fork 处理函数 | pthread_atfork() 注册的 prepare/parent/child 三阶段函数 | 33 |
| format-string attack | 格式化字符串攻击 | 把用户输入直接当作格式串所导致的攻击 | 37 |
| global symbol | 全局符号 | 库或程序中定义的函数或变量 | 41 |
| hangup | 挂断 | 终端连接中断的事件，通常伴随 SIGHUP | 34 |
| hard page fault | 硬缺页 | 需要从磁盘读入页面才能解决的缺页 | 36 |
| hard realtime | 硬实时 | 要求保证最大响应时间，需内核额外支持 | 35 |
| in use flag | in use 标志 | pthread_keys 数组元素中表示该键是否已被分配的字段 | 31 |
| inheritable capability set | 可继承能力集 | 可跨越 exec() 传递、再与文件可继承集按位与 | 39 |
| initial thread | 初始线程 | 程序启动时进程中唯一的线程 | 29 |
| Internet superserver daemon | 因特网超级服务器守护进程 | inetd，按端口启动相应服务器程序 | 37 |
| interpose | 拦截（interpose） | 程序中的定义优先于库中定义而被绑定 | 41 |
| interposition | 介入 | 运行时符号解析中一个定义取代另一同名定义的现象 | 42 |
| involuntary context switch | 非自愿上下文切换 | 因更高优先级进程就绪或时间片耗尽而切换 | 36 |
| Java Native Interface | Java 本地接口 | JNI，Java 代码调用共享库中 C 函数的接口 | 41 |
| job | 作业 | 命令或管道，作业控制中的调度单位，常与进程组同义 | 34 |
| job number | 作业号 | shell 为后台作业分配的编号，写作 %num | 34 |
| job-control shell | 作业控制 shell | 支持前后台作业切换的交互式 shell | 34 |
| job-control signal | 作业控制信号 | SIGTSTP、SIGSTOP、SIGCONT、SIGTTIN、SIGTTOU 等 | 34 |
| join | 连接 | 用 pthread_join() 等待线程终止并取得其返回值 | 29 |
| joinable | 可连接的 | 线程终止后可由其他线程用 pthread_join() 获取返回状态 | 29 |
| kernel log daemon | 内核日志守护进程 | klogd，收集 printk() 产生的内核消息 | 37 |
| kernel scheduling entity | 内核调度实体 | KSE，内核对之分配 CPU 与其他资源的单位 | 33 |
| kernel thread | 内核线程 | 内核代码的一部分，在 ps 中名字带方括号 | 37 |
| kernel-level thread | 内核级线程 | 1:1 模型中每个线程映射一个 KSE 的线程 | 33 |
| lastlog file | lastlog 文件 | 按用户 ID 索引记录最后登录时间 | 40 |
| LD_ASSUME_KERNEL | LD_ASSUME_KERNEL | 动态链接器环境变量，用于指定假定的内核版本 | 33 |
| least privilege | 最小特权 | 程序始终只持有完成当前任务所需的特权 | 38 |
| level | 级别 | syslog 消息的严重程度（priority） | 37 |
| linker name | 链接器名称 | 形如 libname.so 的符号链接，用于构建与版本无关的链接命令 | 41 |
| LinuxThreads | LinuxThreads | 最初的 Linux 线程实现，Xavier Leroy 开发，已过时 | 33 |
| load throttling | 负载抑制 | 负载超过预定限制时丢弃请求 | 38 |
| lock contention | 锁竞争 | 多个线程争用同一把锁、需要内核介入的情形 | 30 |
| lock count | 锁计数 | 递归互斥量中记录同一线程已加锁次数的计数器 | 30 |
| log rotation | 日志轮转 | 移走旧日志并让守护进程重开新文件 | 37 |
| login accounting | 登录记账 | 记录当前及历史登录与注销的机制 | 40 |
| login accounting file | 登录记账文件 | utmp、wtmp、lastlog 等文件的总称 | 40 |
| login process | 登录进程 | 代表一次用户登录的会话首进程，如 login(1) | 40 |
| login session | 登录会话 | 一次用户登录到注销的完整过程 | 40 |
| main thread | 主线程 | 初始线程的另一种称呼 | 29 |
| major version | 主版本 | 共享库不兼容版本递增的版本号 | 41 |
| manager thread | 管理线程 | LinuxThreads 中负责线程创建与终止的额外线程 | 33 |
| many-to-many | 多对多 | M:N 线程实现模型，亦称两级模型 | 33 |
| many-to-one | 多对一 | M:1 线程实现模型，亦称用户级线程 | 33 |
| minor version | 次版本 | 同一主版本下兼容版本递增的版本号 | 41 |
| modifiable lvalue | 可修改左值 | 可出现在赋值号左侧的表达式，如每线程 errno 的展开结果 | 29 |
| multiprocess | 多进程的 | 由多个进程而非多个线程实现并发 | 29 |
| multithreaded | 多线程的 | 一个进程内含多个线程 | 29 |
| mutex attributes | 互斥量属性 | 由 pthread_mutexattr_t 对象描述、初始化时指定的互斥量特性 | 30 |
| mutex attributes object | 互斥量属性对象 | pthread_mutexattr_t | 29 |
| mutex hierarchy | 互斥量层级 | 规定所有线程按同一顺序加锁以避免死锁 | 30 |
| mutex ownership | 互斥量所有权 | 加锁成功的线程成为互斥量所有者，只有所有者可解锁 | 30 |
| mutex type | 互斥量类型 | PTHREAD_MUTEX_NORMAL/ERRORCHECK/RECURSIVE/DEFAULT | 30 |
| mutual exclusion | 互斥 | 同一时刻只允许一个线程进入临界区的性质 | 30 |
| NGPT | 下一代 POSIX 线程 | Next Generation POSIX Threads，IBM 的 M:N 实现，已停止开发 | 33 |
| nice value | nice 值 | 即谦让值；nice 一词源于对其他进程「友善」，降低优先级 | 35 |
| non-job-control shell | 非作业控制 shell | 不支持作业控制的 shell，如传统 Bourne shell | 34 |
| non-thread-safe | 非线程安全的 | 不能保证多线程并发调用安全的性质 | 31 |
| NPTL | 本地 POSIX 线程库 | Native POSIX Threads Library，现代 Linux 线程实现 | 33 |
| once_control | once_control | 保留原文；pthread_once_t 类型的一次性控制变量 | 31 |
| one-time initialization | 一次性初始化 | 无论创建多少线程都只执行一次的初始化动作 | 31 |
| one-time initialization control context | 一次性初始化控制上下文 | pthread_once_t，保证初始化代码只执行一次 | 29 |
| one-to-one | 一对一 | 1:1 线程实现模型，亦称内核级线程 | 33 |
| opaque data | 不透明数据 | 只可使用、不可依赖其内部结构或内容的数据类型 | 29 |
| peer thread | 对等线程 | 同一进程中彼此没有父子层次关系的线程 | 29 |
| pending cancellation | 未决取消 | 已发出但尚未生效的取消请求 | 32 |
| per-thread attribute | 每线程属性 | 能力与能力边界集实际按线程维护 | 39 |
| per-thread stack | 每线程栈 | 每个线程私有的栈，用于局部变量与函数调用链接信息 | 29 |
| per-thread stack size | 每线程栈大小 | 默认 2 MB（Linux/x86-32） | 33 |
| per-thread storage | 线程私有存储 | 每个线程各自独立的一份存储 | 31 |
| permanently drop privileges | 永久放弃特权 | 重置全部用户/组 ID，使保存的设置 ID 也一并失效 | 38 |
| permitted capability set | 许可能力集 | 能力集之一，为有效集的上界 | 39 |
| pipeline | 管道 | 用 | 连接的一组命令，shell 将其放入同一进程组 | 34 |
| position-independent code | 位置无关代码 | PIC，可加载到任意虚拟地址运行的代码 | 41 |
| POSIX threads | POSIX 线程 | 由 POSIX.1c 标准化的线程接口 | 29 |
| predicate | 谓词 | 与条件变量相关联、涉及一个或多个共享变量的判定条件 | 30 |
| preloading | 预加载 | 通过 LD_PRELOAD 或 /etc/ld.so.preload 让库先于其他库加载 | 42 |
| privilege check | 权限检查 | 内核判断进程是否具备执行某操作的权限 | 39 |
| privileged program | 特权程序 | 以特权身份运行、可访问普通用户不可用资源的程序 | 38 |
| process count limit | 进程数限制 | 按真实用户 ID 统计的进程（线程）数量上限 | 36 |
| process group ID (PGID) | 进程组 ID | 类型为 pid_t，等于进程组组长的进程 ID | 34 |
| process group lifetime | 进程组生存期 | 从组长创建进程组到最后一个成员离开的期间 | 34 |
| process resource usage | 进程资源使用 | getrusage() 统计的进程资源消耗 | 36 |
| process termination status | 进程终止状态 | 记录进程因何终止的状态值 | 40 |
| process-directed signal | 进程定向信号 | 指向整个进程的信号 | 33 |
| process-shared mutex | 进程共享互斥量 | 置于进程间共享内存、可供多个进程使用的互斥量 | 33 |
| pseudohandle | 伪句柄 | RTLD_DEFAULT 与 RTLD_NEXT，供 dlsym() 使用的特殊 handle 值 | 42 |
| pthread_atfork() | pthread_atfork() | 注册 fork 处理函数的调用，保留原文 | 33 |
| PTHREAD_CANCELED | PTHREAD_CANCELED | 保留原文；被取消线程经 pthread_join() 返回的特殊线程返回值 | 32 |
| Pthreads | Pthreads | POSIX 线程的常用称谓，保留原文 | 29 |
| publicly writable directory | 公共可写目录 | 如 /tmp，任意用户均可在其中创建文件 | 38 |
| quantum | 时间配额 | 时间片的同义词 | 35 |
| reacquire privileges | 重新获得特权 | 借助保存的设置用户 ID 恢复有效用户 ID | 38 |
| read-write lock | 读写锁 | 区分读锁与写锁的同步原语 | 33 |
| real name | 真实名称 | 共享库实体文件的名称，形如 libname.so.major-id.minor-id | 41 |
| realtime scheduling | 实时调度 | POSIX 实时进程调度扩展 | 35 |
| realtime scheduling group | 实时调度组 | 内核 2.6.25 引入、由 CONFIG_RT_GROUP_SCHED 配置 | 35 |
| realtime scheduling priority | 实时调度优先级 | 实时调度策略下进程可设置的优先级 | 36 |
| recursive mutex | 递归互斥量 | 以锁计数记录同一线程重入次数，计数归零才真正释放 | 30 |
| reentrancy | 可重入性 | 函数不依赖全局/静态共享状态、可被重入的性质；形容词见总表 reentrant | 31 |
| reinitialize | 重新初始化 | 如收到 SIGHUP 后重读配置、重开日志 | 37 |
| release | 释放 | 与 unlock 同义的术语：交出互斥量的锁 | 30 |
| resident set size | 驻留集大小 | 进程当前驻留物理内存的页集合大小 | 36 |
| root semantics | root 语义 | root 拥有全部特权、exec 时忽略文件能力的传统行为 | 39 |
| rpath | 运行时库路径（rpath） | 嵌入可执行文件的运行时库搜索目录列表，保留原文 | 41 |
| run queue | 运行队列 | 每个 CPU 各自的就绪进程队列 | 35 |
| run-level | 运行级 | init 控制的系统运行状态 | 40 |
| run-time linker | 运行时链接器 | 动态链接器的别称 | 41 |
| rusage | rusage 结构 | 保存 getrusage() 结果的结构体，保留原文 | 36 |
| scheduling policy | 调度策略 | 如 SCHED_OTHER、SCHED_RR、SCHED_FIFO | 35 |
| scheduling priority | 调度优先级 | 实时策略下的 1–99 级优先级 | 35 |
| screen-handling program | 屏幕处理程序 | 自行控制终端布局与输入模式的程序，如 vi、less | 34 |
| securebits | securebits | 机制名，正文保留原文；相关标志为 SECBIT_* | 39 |
| securebits flag | securebits 标志 | 控制能力在 exec 前后如何保留的标志 | 38 |
| security extended attribute | 安全扩展属性 | 文件能力存放于名为 security.capability 的扩展属性 | 39 |
| selector | 选择器 | syslog.conf 规则中由 facility.level 构成的部分 | 37 |
| sensitive information | 敏感信息 | 口令等不应留在内存或核心转储中的数据 | 38 |
| serialize | 串行化 | 通过互斥使同一时刻只有一个线程能执行某函数 | 31 |
| session ID (SID) | 会话 ID | 类型为 pid_t，等于会话首进程的进程 ID | 34 |
| signal action | 信号动作 | 信号的默认动作（终止、停止、忽略等），进程范围 | 33 |
| soft page fault | 软缺页 | 无需 I/O 即可解决的缺页 | 36 |
| soft realtime | 软实时 | 只能控制哪些进程获得 CPU，不能保证响应时限 | 35 |
| soname | soname | 共享库的别名（ELF 中的 DT_SONAME 标签），保留原文不译 | 41 |
| spin lock | 自旋锁 | 以忙等待方式反复尝试获取的锁 | 33 |
| spoof | 伪造 | 如伪造网络数据包的源 IP 地址 | 38 |
| spurious wake-up | 虚假唤醒 | 没有线程发信号，等待条件变量的线程却被唤醒 | 30 |
| stack crashing | 栈破坏 | 利用缓冲区溢出把精心编码的字节写入栈帧以执行任意代码 | 38 |
| stack smashing | 栈粉碎 | stack crashing 的别称 | 38 |
| starvation | 饥饿 | 线程长期得不到所需资源（如始终抢不到锁） | 30 |
| static linking | 静态链接 | 链接器 ld 在编译期将目标文件组合为可执行文件的过程 | 41 |
| subvert | 破坏 | 通过缺陷或恶意输入使程序按攻击者意图行事 | 38 |
| symbol relocation | 符号重定位 | 运行时把符号引用修改为其实际虚拟内存位置的过程 | 41 |
| symbol versioning | 符号版本化 | 让单个共享库提供同一符号多个版本的机制 | 42 |
| symbol visibility | 符号可见性 | 符号能否被库外绑定或解析的属性 | 42 |
| syslog facility | syslog 设施 | 集中式系统日志机制，含 syslogd 与 syslog(3) | 37 |
| system break-in | 系统入侵 | 未经授权进入系统的行为 | 37 |
| system console | 系统控制台 | /dev/console | 37 |
| system log daemon | 系统日志守护进程 | syslogd，接收并分发日志消息 | 37 |
| system-wide capability bounding set | 系统级能力边界集 | 2.6.25 前全系统共用的能力边界集 | 39 |
| temporarily drop privileges | 临时放弃特权 | 如用 seteuid(getuid()) 暂时降低权限，需要时再取回 | 38 |
| terminal disconnect | 终端断开 | 调制解调器或终端线路失去信号，或终端窗口被关闭 | 34 |
| terminal driver | 终端驱动 | 内核中处理终端 I/O、信号生成与前后台记录的软件层 | 34 |
| terminal emulator | 终端仿真器 | 在图形环境中模拟终端的程序，如 xterm | 34 |
| terminal line | 终端线路 | 连接到系统的终端设备通道 | 40 |
| terminal output stop (TOSTOP) | 终端输出停止 | 终端标志，置位时后台作业写终端会收到 SIGTTOU | 34 |
| terminal window | 终端窗口 | 窗口系统中的终端仿真窗口，其控制终端为伪终端 | 34 |
| thread attributes object | 线程属性对象 | pthread_attr_t，创建线程时指定栈、调度、分离状态等 | 29 |
| thread safety | 线程安全性 | 多线程并发调用同一函数时的正确性保证 | 29 |
| thread signal mask | 线程信号掩码 | 由 pthread_sigmask() 操纵，每线程独立 | 33 |
| thread stack | 线程栈 | 每线程私有、创建时固定大小的栈 | 33 |
| thread-directed signal | 线程定向信号 | 指向特定线程的信号 | 33 |
| thread-safe | 线程安全的 | 函数可被多个线程并发调用而不出错的性质 | 29 |
| thread-specific data | 线程特有数据 | 每个线程各自私有的一份数据，见 31.3 节 | 29 |
| thread-specific data (TSD) | 线程特定数据 | 为每个调用线程维护独立变量副本、且不改变函数接口的技术 | 31 |
| thread-specific data block | 线程特定数据块 | 为单个线程的某个键分配的存储块 | 31 |
| thread-specific data key | 线程特定数据键 | 标识某项 TSD 的 pthread_key_t 值 | 31 |
| time slice | 时间片 | 进程一次获得的 CPU 时间，又称 quantum | 35 |
| time-of-check, time-of-use race condition | 检查时-使用时竞争条件 | 检查之后环境被改变，程序仍依据失效的假设行事 | 38 |
| try-and-back-off | 尝试并退避 | 先用 trylock 依次加锁，任一失败即全部释放后重试 | 30 |
| turn-key application | 开箱即用应用程序 | 可解包到任意目录直接运行的应用程序包 | 41 |
| two-level model | 两级模型 | M:N 线程实现模型的别称 | 33 |
| unrepresentable limit value | 不可表示的限值 | rlim_t 无法容纳的资源限值，用 RLIM_SAVED_CUR、RLIM_SAVED_MAX 表示 | 36 |
| user-level thread | 用户级线程 | M:1 模型中由用户空间库调度的线程 | 33 |
| utmp file | utmp 文件 | 记录当前已登录用户 | 40 |
| utmpx structure | utmpx 结构 | utmp/wtmp 记录的结构体，定义于 <utmpx.h> | 40 |
| version node | 版本节点 | 版本脚本中由版本标签与花括号分组的符号列表 | 42 |
| version script | 版本脚本 | 传给链接器、控制符号可见性与版本的文本指令文件 | 42 |
| version tag | 版本标签 | 版本脚本中标识版本节点的名称，如 VER_1 | 42 |
| vfork() | vfork() | 不复制地址空间的 fork 变体，保留原文 | 33 |
| virtual console | 虚拟控制台 | 同一物理终端上的多个逻辑控制台 | 37 |
| virtual device | 虚拟设备 | 如 /dev/null，写入的数据被丢弃 | 37 |
| virtual kernel | 虚拟内核 | 虚拟化实现中与同一硬件上其他内核相互隔离的内核实例 | 38 |
| virtual server | 虚拟服务器 | 建立在虚拟内核之上的服务器，隔离性强于 chroot 监牢 | 38 |
| voluntary context switch | 自愿上下文切换 | 进程在时间片用完前主动让出 CPU | 36 |
| wait morphing | wait morphing | 把被唤醒线程直接从条件变量等待队列移入互斥量等待队列、避免多余上下文切换的技术 | 30 |
| watchdog process | 看门狗进程 | 以高实时优先级运行、监视其他进程的进程 | 35 |
| wtmp file | wtmp 文件 | 全部登录与注销的审计线索 | 40 |
| zombie thread | 僵尸线程 | 未分离且未被连接的已终止线程 | 32 |

<h2 id="g-vol-5">第五卷　进程间通信</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| absolute timeout | 绝对超时 | timespec 形式、自纪元起算的截止时间，用于 mq_timedsend()/mq_timedreceive() | 52 |
| alter permission | 修改权限 | 信号量的写权限别称 | 45 |
| associated data structure | 关联数据结构 | 内核为每个 IPC 对象维护的信息结构 | 45 |
| attach | 附加 | 把共享内存段纳入进程的虚拟地址空间 | 48 |
| backing store | 后备存储 | 为共享区域提供持久保存的底层存储，通常是磁盘文件 | 54 |
| binary semaphore | 二值信号量 | 取值仅限 0 或 1 的信号量 | 43 |
| binary semaphore protocol | 二值信号量协议 | 仅取可用/已预留两种状态的简化信号量协议 | 47 |
| BSD file lock | BSD 文件锁 | flock() 所加锁的别称，源于 BSD | 55 |
| byte stream | 字节流 | 无定界、以连续字节序列传递的数据模型 | 43 |
| client message queue | 客户端消息队列 | 客户-服务器模型中每个客户端自建的消息队列 | 46 |
| concurrent server | 并发服务器 | 为每个客户端派生新进程（或线程）并行处理的服务器 | 44 |
| connectionless | 无连接 | 内核不记录哪些进程打开了 IPC 对象 | 45 |
| copy-on-write mapping | 写时复制映射 | 私有映射的别称，修改时才复制页 | 49 |
| creator ID | 创建者 ID | 创建对象的进程的有效用户/组 ID，不可变 | 45 |
| ctl call | ctl 调用 | 对 IPC 对象执行控制操作的系统调用（msgctl()/semctl()/shmctl()） | 45 |
| data-transfer facility | 数据传输设施 | 通过写入与读取在进程间传递数据的 IPC 设施 | 43 |
| destructive read | 破坏性读取 | 读取即消耗数据，其他进程无法再读到 | 43 |
| destructive semantics | 破坏性语义 | Linux 上 `MADV_DONTNEED` 丢弃页修改的语义 | 50 |
| edge-triggered I/O notification | 边沿触发 I/O 通知 | 仅在状态发生变化时通知的 I/O 通知方式（第 63 章） | 52 |
| eventfd object | eventfd 对象 | 由 eventfd() 创建、内核维护 8 字节无符号整数的对象 | 43 |
| exclusive lock | 独占锁 | flock() 的 LOCK_EX 锁，同一时刻仅一个进程可持有 | 55 |
| fault in | 调入 | 页面因被引用而装入物理内存 | 48 |
| FIFO | FIFO | 命名管道，文件系统中具名的字节流 IPC，任意进程可按权限打开；首次出现作「FIFO（命名管道）」 | 44 |
| file lock | 文件锁 | 协调多进程对同一文件（或区域）访问的锁 | 43 |
| file locking | 文件锁定 | 用文件上的锁来同步进程对文件访问的技术 | 55 |
| file server | 文件服务器 | 按客户端请求返回文件内容的服务器程序 | 46 |
| file-based mapping | 基于文件的映射 | 文件映射的别称 | 49 |
| file-system persistence | 文件系统持久性 | IPC 对象信息在系统重启后仍然保留 | 43 |
| flow control | 流量控制 | 写快读慢时内核自动阻塞写者的机制 | 43 |
| get call | get 调用 | 创建或打开 IPC 对象的系统调用（msgget()/semget()/shmget()） | 45 |
| guard page | 保护页 | 标记为 PROT_NONE、用于捕获越界访问的页 | 49 |
| huge page | 大页 | 远大于常规页的内存页，如 x86-32 的 4 MB 页 | 48 |
| IPC close call | IPC 关闭调用 | mq_close()/sem_close() 的统称，共享内存用 munmap() | 51 |
| IPC facility | IPC 设施 | 实现进程间通信功能的具体机制 | 43 |
| IPC identifier | IPC 标识符 | 程序中引用 System V IPC 对象的句柄 | 43 |
| IPC key | IPC 键 | 标识 System V IPC 对象的整数键值 | 43 |
| IPC object name | IPC 对象名 | 以斜杠开头、后跟若干非斜杠字符的 IPC 对象标识，如 /myobject | 51 |
| IPC open call | IPC 打开调用 | mq_open()/sem_open()/shm_open() 的统称，类似传统 open() | 51 |
| IPC unlink call | IPC 解除链接调用 | mq_unlink()/sem_unlink()/shm_unlink() 的统称 | 51 |
| ipc_perm structure | ipc_perm 结构 | 关联数据结构中记录键、属主与权限的子结构 | 45 |
| iterative server | 迭代服务器 | 同一时刻只处理一个客户端请求、处理完再接受下一个的服务器 | 44 |
| kernel persistence | 内核持久性 | IPC 对象存在至被显式删除或系统关闭 | 43 |
| lazy swap reservation | 惰性交换空间预留 | 仅在页实际被访问时才预留交换空间 | 49 |
| linear mapping | 线性映射 | 文件页与内存页一一顺序对应 | 49 |
| lock conflict | 锁冲突 | 两个进程所持或请求的锁互不兼容的情形 | 55 |
| lock conversion | 锁转换 | 把已有的共享锁改为独占锁或反之的操作 | 55 |
| lock file | 锁文件 | 以文件存在与否表示锁状态的约定文件，常为 PID 锁文件 | 55 |
| lock inheritance | 锁继承 | fork() 后子进程是否继承父进程所持文件锁的语义 | 55 |
| lock list | 锁列表 | 内核为单个文件维护的、记录所有记录锁的数据结构 | 55 |
| lock release | 锁释放 | 解锁文件使其他进程可以加锁的操作 | 55 |
| lock starvation | 锁饥饿 | 排队锁请求因后来请求不断插队而长期得不到满足 | 55 |
| mandatory locking | 强制锁定 | 内核强制 I/O 遵守已有文件锁的机制，区别于劝告性加锁 | 55 |
| memory lock | 内存锁 | 对一组页建立的锁定状态，不可嵌套 | 50 |
| memory locking | 内存锁定 | 把虚拟内存页固定在物理内存中以防止换出 | 50 |
| memory residency | 内存驻留性 | 页当前是否位于物理内存中的状态 | 50 |
| memory-based file system | 基于内存的文件系统 | 驻留内存的文件系统，Linux 上以 tmpfs 实现 POSIX 共享内存对象 | 54 |
| memory-based semaphore | 基于内存的信号量 | 匿名信号量的别称，sem_t 变量存放在应用分配的内存中 | 53 |
| memory-mapped file | 内存映射文件 | 被映射到进程虚拟地址空间的文件 | 49 |
| memory-mapped I/O | 内存映射 I/O | 通过对映射内存的读写代替 read()/write() 完成文件 I/O | 49 |
| memory-resident | 驻留内存 | 页面当前位于物理内存中 | 48 |
| message boundary | 消息边界 | 字节流中区分独立消息的定界概念，管道与 FIFO 均不提供 | 44 |
| message notification | 消息通知 | 队列由空变非空时向已注册进程发出的异步通知 | 52 |
| message priority | 消息优先级 | 消息携带的非负整数，决定其在队列中的次序；0 为最低 | 52 |
| message queue | 消息队列 | 进程间传递带类型字段消息的 IPC 机制 | 45 |
| message queue description | 消息队列描述 | 内核中记录一个已打开消息队列状态（如 O_NONBLOCK 标志）的结构 | 52 |
| message queue descriptor | 消息队列描述符 | mqd_t 类型的值，IPC 打开调用为消息队列返回的句柄 | 51 |
| message queue file system | 消息队列文件系统 | mqueue 类型的虚拟文件系统，通常挂载于 /dev/mqueue | 52 |
| message queue limits | 消息队列限制 | 限制 mq_maxmsg、mq_msgsize 取值及队列总数的内核参数 | 52 |
| message type | 消息类型 | 消息队列中每条消息携带的整数类型字段 mtype | 46 |
| mq_attr structure | mq_attr 结构 | 描述消息队列标志、消息数上限、消息大小上限与当前消息数的结构 | 52 |
| msgbuf structure | msgbuf 结构 | 消息队列消息的模板结构，含 mtype 与 mtext 成员 | 46 |
| msginfo structure | msginfo 结构 | IPC_INFO 操作返回的、含消息队列各项限制值的结构 | 46 |
| msqid_ds structure | msqid_ds 结构 | 消息队列的关联数据结构，记录权限、大小与时间等信息 | 46 |
| named semaphore | 命名信号量 | 以名称标识、可由具备权限的任意进程访问的 POSIX 信号量 | 51 |
| nonlinear mapping | 非线性映射 | 文件页在连续内存中以不同顺序出现 | 49 |
| notification registration | 通知注册 | 进程经 mq_notify() 登记接收某队列的消息通知 | 52 |
| obvious overcommit | 明显过量提交 | 新映射大小超过当前可用空闲内存的情形 | 49 |
| open message queue description | 打开的消息队列描述 | 消息队列描述符所指的内核结构，类似打开文件描述 | 52 |
| out-of-memory killer | 内存耗尽杀手 | OOM killer，内存耗尽时选择并杀死进程 | 49 |
| owner ID | 属主 ID | 对象属主的有效用户/组 ID，可经 IPC_SET 修改 | 45 |
| page-aligned | 页对齐 | 地址为系统页大小的整数倍 | 49 |
| pass phrase | 口令短语 | gpg 等程序放入锁定内存以免写入交换空间的敏感数据 | 50 |
| per-process limit | 每进程限制 | `mlock()`/`mlockall()`/`mmap()` 的锁定记账粒度 | 50 |
| per-user limit | 每用户限制 | `shmctl()` `SHM_LOCK` 按实际用户 ID 记账的粒度 | 50 |
| permissions mask | 权限掩码 | 规定属主/组/其他用户权限的位掩码 | 43 |
| pipe | 管道 | 单向字节流 IPC，仅可用于相关进程之间；注意与 pipeline（shell 管道线）区分 | 44 |
| POSIX IPC | POSIX IPC | POSIX.1b 定义的消息队列、信号量与共享内存三类 IPC 机制的总称 | 51 |
| POSIX IPC pathname | POSIX IPC 路径名 | 标识 POSIX IPC 对象的路径名 | 43 |
| POSIX message queue | POSIX 消息队列 | POSIX IPC 之一，以完整消息为单位交换数据，消息带优先级；支持异步通知 | 52 |
| POSIX shared memory | POSIX 共享内存 | POSIX.1b 定义的共享内存 API，无需创建磁盘文件即可共享映射区域 | 54 |
| POSIX.1b realtime extensions | POSIX.1b 实时扩展 | 定义 POSIX IPC 机制的标准扩展 | 51 |
| private anonymous mapping | 私有匿名映射 | 为零填充的进程私有内存分配，如 malloc() 大块分配 | 49 |
| private file mapping | 私有文件映射 | 从文件内容初始化私有内存区域 | 49 |
| private mapping | 私有映射 | MAP_PRIVATE，修改不对外可见、不写回文件 | 49 |
| process persistence | 进程持久性 | IPC 对象在至少一个进程持有其打开时才存在 | 43 |
| process-shared semaphore | 进程共享信号量 | pshared 非零时置于共享内存区供多个进程共享 | 53 |
| read (shared) lock | 读（共享）锁 | 可被任意多个进程同时持有的文件锁 | 43 |
| read end of pipe | 管道读端 | pipe() 返回的 fd[0]，读取数据的描述符 | 44 |
| read-behind | 后读 | 与预读相对，提前读入当前位置之前的页 | 50 |
| realtime library | 实时库 | librt，Linux 上使用 POSIX IPC 时需要链接的库 | 51 |
| record lock | 记录锁 | fcntl() 在文件某一区域上放置的锁 | 55 |
| record locking | 记录锁定 | fcntl() 对文件区域（记录）加锁的机制 | 43 |
| reference count | 引用计数 | 内核记录某对象正被多少个进程打开使用的计数 | 43 |
| registered process | 注册进程 | 已登记接收某队列消息通知的唯一进程；一次通知后注册即被移除 | 52 |
| RLIMIT_MEMLOCK | RLIMIT_MEMLOCK | 限制进程可锁定内存字节数的资源限制，保留原文 | 50 |
| SEM_FAILED | SEM_FAILED | sem_open() 出错时返回的哨兵值，保留原文 | 53 |
| SEM_NSEMS_MAX | SEM_NSEMS_MAX | 进程可拥有的 POSIX 信号量最大数目，SUSv3 要求至少 256，保留原文 | 53 |
| sem_t | sem_t | POSIX 信号量类型，保留原文 | 53 |
| SEM_VALUE_MAX | SEM_VALUE_MAX | POSIX 信号量可到达的最大值，SUSv3 要求至少 32767，保留原文 | 53 |
| semadj value | 信号量调整值 | SUSv3 将 semadj 译为 semaphore adjustment，即撤销总量 | 47 |
| semaphore set | 信号量集 | semget() 一次创建的一组信号量 | 47 |
| semaphore set identifier | 信号量集标识符 | semget() 返回的 semid | 47 |
| semaphore undo feature | 信号量撤销特性 | System V 信号量 SEM_UNDO 提供的特性，POSIX 信号量不提供对应机制 | 53 |
| semaphore undo structure | 信号量撤销结构 | 存放 semadj 值的内核结构 | 47 |
| sembuf structure | sembuf 结构 | semop() 中描述单个信号量操作的结构 | 47 |
| semid_ds structure | semid_ds 结构 | 信号量集的关联数据结构，记录权限、时间与信号量个数 | 47 |
| seminfo structure | seminfo 结构 | IPC_INFO/SEM_INFO 操作返回的限制与使用信息结构 | 47 |
| semncnt value | semncnt 值 | 当前等待该信号量值增加的进程数 | 47 |
| sempid value | sempid 值 | 最后一个对该信号量执行 semop() 的进程 ID | 47 |
| semun union | semun 联合体 | semctl() 第四个参数所用的联合体，需程序自行定义 | 47 |
| semzcnt value | semzcnt 值 | 当前等待该信号量值变为 0 的进程数 | 47 |
| SEQ_MULTIPLIER | SEQ_MULTIPLIER | 标识符计算常数 32768，内核源码中的 IPCMNI | 45 |
| sequence number | 序号 | 计算 IPC 标识符时使用的递增计数值 | 45 |
| shared anonymous mapping | 共享匿名映射 | fork() 后父子进程共享的匿名内存 | 49 |
| shared anonymous memory mapping | 共享匿名内存映射 | 无对应文件、可在进程间共享的匿名映射 | 48 |
| shared file mapping | 共享文件映射 | 多进程共享同一文件区域并可写回文件 | 49 |
| shared lock | 共享锁 | flock() 的 LOCK_SH 锁，可被多个进程同时持有 | 55 |
| shared mapping | 共享映射 | MAP_SHARED，修改对其他进程可见并写回文件 | 49 |
| shared memory | 共享内存 | 多个进程映射同一 RAM 页面从而共享数据的通信方式 | 43 |
| shared memory identifier | 共享内存标识符 | `shmget()` 返回、供后续 `shmat()`/`shmctl()` 使用的句柄 | 48 |
| shared memory low boundary address | 共享内存低边界地址 | SHMLBA，指定附加地址时需按此常数对齐 | 48 |
| shared memory object | 共享内存对象 | POSIX 对进程间共享内存区域的称谓，对应 System V 的共享内存段 | 54 |
| shared memory segment | 共享内存段 | 多个进程共享同一物理内存页的段 | 48 |
| shm_info structure | shm_info 结构 | `SHM_INFO` 操作返回的实际资源使用信息 | 48 |
| shmid_ds structure | shmid_ds 结构 | 共享内存段的关联数据结构 | 48 |
| shminfo structure | shminfo 结构 | `IPC_INFO` 操作返回的共享内存限制信息 | 48 |
| signal notification | 信号通知 | 以信号递送实现的消息通知方式，对应 SIGEV_SIGNAL | 52 |
| sparse array | 稀疏数组 | 只使用少量分散元素的大数组 | 49 |
| strict overcommitting | 严格过量提交 | overcommit_memory 为 2 时对所有 mmap() 分配严格记账 | 49 |
| suspend mode | 挂起模式 | 把系统 RAM 的内容保存到磁盘的节电状态，不受内存锁影响 | 50 |
| swap space overcommitting | 交换空间过量提交 | 允许分配的虚拟内存总量超过 RAM 与交换空间之和 | 49 |
| System V IPC | System V IPC | 消息队列、信号量、共享内存三类机制的总称 | 45 |
| thread notification function | 线程通知函数 | SIGEV_THREAD 方式下在新线程中调用的通知函数 | 52 |
| thread-shared semaphore | 线程共享信号量 | pshared 为 0 时由同一进程的多个线程共享，具进程持久性 | 53 |
| translation look-aside buffer | 转换后备缓冲器 | TLB，缓存虚拟地址到物理地址的转换项 | 48 |
| undo entry | 撤销条目 | 记录 SEM_UNDO 操作的条目 | 47 |
| unified virtual memory | 统一虚拟内存 | 映射的页与缓冲区高速缓存共享同一批物理页 | 49 |
| unnamed semaphore | 匿名信号量 | 无关联标识符、置于共享内存区供进程或线程共享的 POSIX 信号量 | 51 |
| virtual memory area | 虚拟内存区域 | VMA，内核对一段连续映射的描述结构 | 49 |
| well-known address | 众所周知地址 | 服务器公开的固定标识（如 FIFO 路径名），客户端据此建立连接 | 44 |
| write (exclusive) lock | 写（独占）锁 | 排他性的文件锁，与任何其他锁互斥 | 43 |
| write end of pipe | 管道写端 | pipe() 返回的 fd[1]，写入数据的描述符 | 44 |
| XSI IPC | XSI IPC | SUSv3 XSI 一致性所要求的 System V IPC 的别称 | 45 |
| zero-length message | 零长度消息 | mtext 长度为 0 的消息，用于纯信号用途 | 46 |

<h2 id="g-vol-6">第六卷　套接字与终端</h2>

| English | 中文 | 说明 | 章 |
|---|---|---|---|
| 4-tuple | 四元组 | {本地 IP, 本地端口, 对端 IP, 对端端口}，唯一标识一条 TCP 连接 | 61 |
| abstract binding | 抽象绑定 | 把 UNIX 域套接字绑定到抽象名称 | 57 |
| abstract name | 抽象名称 | 抽象命名空间中的套接字名称，整个 sun_path 按字节解释 | 57 |
| abstract namespace | 抽象命名空间 | abstract socket namespace 的简称 | 57 |
| abstract socket namespace | 抽象套接字命名空间 | Linux 特有，名称不出现在文件系统中 | 57 |
| acknowledgement | 确认 | 接收方通知发送方数据已正确到达的报文 | 58 |
| acknowledgement number | 确认号 | TCP 段中指明期望接收的下一字节序号的字段 | 61 |
| active close | 主动关闭 | 首先调用 close() 的一方所执行的关闭 | 61 |
| active open | 主动打开 | 客户端用 connect() 发起连接 | 56 |
| active socket | 主动套接字 | 由 socket() 默认创建，用 connect() 发起主动打开 | 56 |
| address family | 地址族 | AF_ 常量指定套接字地址格式 | 56 |
| Address Resolution Protocol | 地址解析协议 | ARP，把 Internet 地址映射到硬件地址 | 58 |
| addrinfo structure | addrinfo 结构 | getaddrinfo() 动态分配的链表节点类型 | 59 |
| alias | 别名 | 主机名或服务名的替代名称 | 59 |
| ancillary data | 辅助数据 | 经 sendmsg()/recvmsg() 传递的特定域控制信息，亦称 control information | 61 |
| anonymous root | 匿名根 | DNS 层次顶端的未命名节点 | 59 |
| application layer | 应用层 | 使用传输层服务的最高层 | 58 |
| authoritative name server | 权威名称服务器 | DNS 中负责某区域、把域名映射到 IP 的服务器 | 60 |
| backlog | backlog | listen() 的参数，限制待决连接数；保留原文 | 56 |
| bcopy() | bcopy() | BSD 来源的字节复制函数，SUSv3 标记为 LEGACY，保留原文 | 57 |
| best effort | 尽力而为 | IP 的传输语义，不保证送达或顺序 | 58 |
| big endian | 大端 | 最高有效字节存储在最低内存地址的字节序 | 59 |
| bzero() | bzero() | BSD 来源的结构清零函数，SUSv3 标记为 LEGACY，保留原文 | 57 |
| canonical hostname | 规范主机名 | 主机的正式或主要名称 | 59 |
| canonical mode | 规范模式 | 逐行处理输入并启用行编辑的终端输入模式 | 62 |
| chroot environment | chroot 环境 | 经 chroot() 改变根目录后形成的运行环境 | 57 |
| communication domain | 通信域 | 决定套接字的标识方式与通信范围 | 56 |
| congestion avoidance | 拥塞避免 | 达到阈值后把拥塞窗口增长由指数改为线性的算法 | 58 |
| congestion control | 拥塞控制 | 防止快速发送方压垮网络的机制 | 58 |
| congestion window | 拥塞窗口 | 限制未被确认可发送数据量的发送方窗口 | 58 |
| connected datagram socket | 已连接数据报套接字 | 对数据报套接字调用 connect() 记录对端地址后的状态 | 56 |
| connection incarnation | 连接实例 | 一条 TCP 连接从建立到终止的一次具体存在 | 61 |
| connection-oriented | 面向连接的 | 通信前须先建立连接，如流套接字 | 56 |
| control information | 控制信息 | ancillary data 的别称 | 61 |
| conventional socket name | 传统套接字名 | 以 null 字节结尾的普通 UNIX 域套接字路径名 | 57 |
| country TLD | 国家顶级域名 | 按 ISO 3166-1 分配的两字符地理顶级域名 | 59 |
| data checksum | 数据校验和 | UDP/TCP 用于检测传输数据错误的 16 位简单校验和 | 58 |
| data-link layer | 数据链路层 | 设备驱动与硬件接口所在的层，负责物理链路上的数据传输 | 58 |
| datagram | 数据报 | IP 传输数据的基本单元，各数据报独立选路 | 58 |
| Datagram Congestion Control Protocol (DCCP) | 数据报拥塞控制协议（DCCP） | 提供拥塞控制但不保证可靠/有序交付的传输层协议 | 61 |
| datagram socket | 数据报套接字 | SOCK_DGRAM，保留消息边界、无连接、传输不可靠 | 56 |
| delayed ACK | 延迟确认 | 接收方稍作等待以便把确认捎带在回送数据中的技术 | 58 |
| DNS round-robin load sharing | DNS 轮转负载分担 | 权威名称服务器把同一域名映射到多个 IP 并轮流返回 | 60 |
| domain name | 域名 | DNS 层次中从某节点到根的所有标签以点连接而成 | 59 |
| dotted-decimal notation | 点分十进制记法 | 把 IP 地址 4 字节写成以点分隔的十进制数 | 58 |
| dynamic or private port | 动态或私有端口 | IANA 指定 49152～65535 范围，供本地应用及临时端口使用 | 58 |
| echo service | 回显服务 | RFC 862 定义的回显服务，监听 UDP/TCP 端口 7 | 60 |
| edge-triggered notification | 边沿触发通知 | 仅在文件描述符状态变化时通知一次 | 63 |
| encapsulation | 封装 | 下层把上层传来的信息当作不透明数据，加上本层头部后向下传递 | 58 |
| ephemeral port | 临时端口 | 内核为未显式绑定的 Internet 域套接字自动选取的端口 | 56 |
| epoll instance | epoll 实例 | 由 epoll_create() 创建、保存兴趣列表的内核对象 | 63 |
| extended network ID | 扩展网络 ID | 网络 ID 与子网 ID 的组合 | 58 |
| file descriptor set | 文件描述符集合 | select() 用于指定待监视描述符的 fd_set | 63 |
| format prefix | 格式前缀 | IPv6 地址开头用于指示地址类型的若干位 | 58 |
| frame | 帧 | 数据链路层封装网络层数据报形成的传输单元 | 58 |
| fully qualified domain name (FQDN) | 完全限定域名 | FQDN，以句点结尾、可唯一标识层次中的主机 | 59 |
| generic socket address structure | 通用套接字地址结构 | struct sockaddr，供各域地址结构强制转换为统一类型 | 56 |
| generic TLD | 通用顶级域名 | 如 com、edu、net、org 等 | 59 |
| getpeername() | getpeername() | 取得套接字对端地址，保留原文 | 61 |
| getsockname() | getsockname() | 取得套接字本地地址，保留原文 | 61 |
| h_errno | h_errno | 旧名称解析函数出错时设置的全局变量，保留原文 | 59 |
| half-close | 半关闭 | 用 shutdown() 只关闭双向通信的一个方向 | 61 |
| header length | 首部长度 | TCP 段首部长度字段 | 61 |
| hints argument | hints 参数 | 指向 addrinfo 结构、指定返回地址筛选条件的输入参数 | 59 |
| host byte order | 主机字节序 | 特定机器采用的整数字节序 | 59 |
| host ID | 主机 ID | IP 地址中标识网络内主机的部分 | 58 |
| hostent structure | hostent 结构 | gethostbyname()/gethostbyaddr() 返回的静态分配结构 | 59 |
| hostname | 主机名 | 连网系统的符号标识符，可能对应多个 IP 地址 | 59 |
| I/O multiplexing | I/O 多路复用 | 用单个进程同时监视多个文件描述符的 I/O 模型 | 63 |
| initial sequence number | 初始序列号 | ISN，TCP 流起始序列号，按算法递增且难以猜测 | 58 |
| interest list | 兴趣列表 | epoll 实例中记录的被监视文件描述符集合 | 63 |
| internet | 互联网 | 小写 i，泛指任意网络互连；大写 Internet 指全球 TCP/IP 互联网 | 58 |
| Internet Assigned Numbers Authority | 互联网编号分配机构 | IANA，分配众所周知端口等编号的权威机构 | 58 |
| Internet Control Message Protocol | 互联网控制报文协议 | ICMP，传送差错与控制信息 | 58 |
| Internet domain socket | Internet 域套接字 | AF_INET/AF_INET6 域中的套接字；函数名与常量保留原文 | 59 |
| Internet domain sockets library | Internet 域套接字库 | 本章 59.12 节封装 inetConnect() 等函数的库 | 59 |
| Internet Engineering Task Force | 互联网工程任务组 | IETF，制定互联网标准的开放社区 | 58 |
| Internet Group Management Protocol | 互联网组管理协议 | IGMP，支持 IP 数据报组播 | 58 |
| Internet Protocol | 网际协议 | IP，TCP/IP 协议族的网络层协议 | 58 |
| Internet Society | 互联网协会 | ISOC，资助 RFC Editor 的组织 | 58 |
| Internet superserver | 因特网超级服务器 | inetd 的别称，因其监管多种服务并按需启动其他服务器 | 60 |
| internetwork | 互联网络 | 由多个计算机网络互连而成的网络，小写 internet 同义 | 58 |
| IP fragmentation | IP 分片 | 把超过 MTU 的 IP 数据报拆成若干片段并在目的地重组 | 58 |
| IPv4-mapped IPv6 address | IPv4 映射的 IPv6 地址 | 形如 ::FFFF:204.152.189.116，用于与仅支持 IPv4 的主机通信 | 58 |
| iterative request | 迭代请求 | 服务器逐级查询其他 DNS 服务器以完成解析的请求 | 59 |
| iterative resolution | 迭代解析 | 本地服务器沿 DNS 层次逐级查询的过程 | 59 |
| jumbogram | 超大包 | IPv6 支持的大于默认最大长度的数据报选项 | 58 |
| least significant byte | 最低有效字节 | LSB，保留缩写 | 59 |
| level-triggered notification | 水平触发通知 | 只要文件描述符处于就绪状态就持续通知 | 63 |
| line discipline | 线路规程 | 终端驱动中对输入输出进行处理的规则，Linux 上通常沿用终端驱动的说法 | 62 |
| line speed | 线路速度 | 终端线路的位速率 | 62 |
| listening socket | 监听套接字 | 被动套接字的别称 | 56 |
| little endian | 小端 | 最低有效字节存储在最低内存地址的字节序 | 59 |
| load-balancing server | 负载均衡服务器 | 对外呈现单一 IP、负责分发请求并检测故障的服务器 | 60 |
| loopback address | 回环地址 | 如 127.0.0.1，发往它的数据报不发到网络而直接回送本机 | 58 |
| marshalling | 编组 | 把数据编码成适合异构系统间传输的标准格式的过程 | 59 |
| maximum segment lifetime (MSL) | 最大段生存期（MSL） | 段在网络中可存活的最长时间假设值 | 61 |
| maximum transmission unit | 最大传输单元 | MTU，数据链路层对帧大小施加的上限 | 58 |
| most significant byte | 最高有效字节 | MSB，保留缩写 | 59 |
| multihomed host | 多宿主主机 | 具有多个网络接口的主机，不一定是路由器 | 58 |
| multistream support | 多流支持 | SCTP 在单条连接上承载多个逻辑数据流的特性 | 61 |
| name resolution | 名称解析 | 把主机名或服务名转换为数字形式的过程 | 59 |
| name server | 名称服务器 | 管理 DNS 区域中名称数据库的服务器 | 59 |
| netstat | netstat | 网络状态查看命令，保留原文 | 61 |
| network byte order | 网络字节序 | 网络上传输整数所用的标准字节序，即大端 | 59 |
| network ID | 网络 ID | IP 地址中标识主机所在网络的部分 | 58 |
| network interface | 网络接口 | 主机连接子网所需的接口，每个接口有独立网络地址 | 58 |
| network layer | 网络层 | 负责把包从源主机送到目的主机的协议层 | 58 |
| network mask | 网络掩码 | 二进制形式左侧为 1、右侧为 0 的 32 位掩码，标识网络 ID 部分 | 58 |
| networking protocol | 网络协议 | 规定信息如何跨网络传输的一组规则 | 58 |
| noncanonical mode | 非规范模式 | 不把输入聚集成行的终端输入模式 | 62 |
| null byte | null 字节 | 值为 0 的字节，写作 \0 | 57 |
| numbers-and-dots notation | 点号分隔数字记法 | inet_aton() 支持的比点分十进制更一般的地址写法 | 59 |
| offered window | 通告窗口 | 接收方通过确认报文告知的可发送字节数 | 58 |
| packet | 包 | 通用分组术语；与 data-gram（数据报）区分使用 | 58 |
| partial read | 部分读 | 流套接字上 read() 返回的字节数少于请求数的情形；总表已有 partial write（部分写） | 61 |
| passing file descriptors | 传递文件描述符 | 经 UNIX 域套接字把打开文件描述的引用传给另一进程的技术 | 61 |
| passive close | 被动关闭 | 响应对端 FIN 的一方所执行的关闭 | 61 |
| passive open | 被动打开 | 服务器用 listen()/accept() 接受连接 | 56 |
| passive socket | 被动套接字 | 经 listen() 标记以接受传入连接，亦称监听套接字 | 56 |
| path MTU | 路径 MTU | 源到目的路径上所有数据链路层 MTU 的最小值 | 58 |
| path MTU discovery | 路径 MTU 发现 | TCP 探测路径 MTU 以避免 IP 分片的算法 | 58 |
| peer socket | 对端套接字 | 连接另一端的套接字；peer address/peer application 作对端地址/对端应用 | 56 |
| pending connection | 待决连接 | 客户端已调用 connect()、服务器尚未 accept() 的连接 | 56 |
| piggyback | 捎带 | 把确认信息附在反方向发送的数据段中 | 58 |
| port number | 端口号 | TCP/UDP 中区分主机上应用的 16 位数字 | 58 |
| preforked server | 预派生服务器 | 启动时预先创建固定数量子进程的服务器 | 60 |
| presentation format | 表示格式 | 人类可读的地址字符串形式，inet_pton() 中的 p | 59 |
| prethreaded server | 预创建线程服务器 | 启动时预先创建固定数量线程的服务器 | 60 |
| primary master name server | 主名称服务器 | 区域的主要名称服务器 | 59 |
| privileged port | 特权端口 | 0～1023 范围内仅特权进程可绑定的端口，亦称保留端口 | 58 |
| protocol family | 协议族 | PF_ 常量，实践中与对应 AF_ 常量同义 | 56 |
| protocol layering | 协议分层 | 各层在下层之上增加功能供上层使用的组织方式 | 58 |
| protocol stack | 协议栈 | 实现各网络协议层的代码的统称 | 58 |
| pseudoterminal master | 伪终端主设备 | 伪终端对的 master 端，通常由驱动终端导向程序的进程持有 | 64 |
| pseudoterminal slave | 伪终端从设备 | 伪终端对的 slave 端，表现为终端设备 | 64 |
| pty pair | 伪终端对 | 由主设备与从设备构成的成对设备 | 64 |
| queue of pending connections | 待决连接队列 | 内核为监听套接字保存待决连接请求的队列 | 56 |
| raw socket | 原始套接字 | SOCK_RAW，需指定非零 protocol，如 IPPROTO_RAW | 56 |
| readiness | 就绪 | 文件描述符可进行 I/O 操作而不会阻塞的状态 | 63 |
| reassembly buffer size | 重组缓冲区大小 | IP 实现必须支持的最小数据报长度阈值 | 58 |
| recursive request | 递归请求 | 请求服务器完成整个解析任务的 DNS 请求 | 59 |
| recursive resolution | 递归解析 | 由解析器要求服务器完成全部解析工作的过程 | 59 |
| recv() | recv() | 带 flags 参数的套接字接收调用，保留原文 | 61 |
| recvmmsg() | recvmmsg() | 一次系统调用接收多个数据报，Linux 2.6.33 新增，保留原文 | 61 |
| registered port | 注册端口 | IANA 以较宽松条件登记、范围 1024～41951 的端口 | 58 |
| Request for Comments | 请求注解 | RFC，互联网协议正式规范的发布形式 | 58 |
| reserved port | 保留端口 | 特权端口的别称 | 58 |
| resolver | 解析器 | 执行名称解析的库代码 | 59 |
| resolver library | 解析器库 | 与本地 DNS 服务器通信以解析域名的一组库函数 | 59 |
| retransmission | 重传 | 超时未收到确认时重新发送段的行为 | 58 |
| retransmission timeout | 重传超时 | RTO，TCP 动态调整的重传定时器时长 | 58 |
| router | 路由器 | 连接不同子网并在其间转发数据的计算机 | 58 |
| RST segment | RST 段 | 复位段，用于拒绝无效连接或报告错误 | 61 |
| second-level domain | 二级域名 | 顶级域名之下的域名层级 | 59 |
| Secure Sockets Layer | 安全套接字层 | SSL，提供安全通信与严格差错检测的协议 | 58 |
| send() | send() | 带 flags 参数的套接字发送调用，保留原文 | 61 |
| sender credentials | 发送方凭据 | UNIX 域套接字辅助数据中携带的用户 ID、组 ID 与进程 ID | 61 |
| sendfile() | sendfile() | 在内核缓冲区与套接字间直接复制数据的系统调用，保留原文 | 61 |
| sendmmsg() | sendmmsg() | 一次系统调用发送多个数据报，保留原文 | 61 |
| sequenced-packet socket | 顺序包套接字 | SOCK_SEQPACKET，兼具面向连接与保留消息边界的套接字 | 61 |
| servent structure | servent 结构 | getservbyname()/getservbyport() 返回的静态分配结构 | 59 |
| server affinity | 服务器亲和性 | 把同一客户端的请求序列定向到同一服务器以保持状态 | 60 |
| server farm | 服务器群 | 由多台服务器系统组成、用于应对高客户端负载的集群 | 60 |
| server load balancing | 服务器负载均衡 | 由单一负载均衡服务器把客户端请求分发到服务器群成员 | 60 |
| server pool | 服务器池 | 预创建的一组子进程（或线程）的集合 | 60 |
| service name | 服务名 | 端口号的符号表示 | 59 |
| shutdown() | shutdown() | 半关闭连接系统调用，保留原文 | 61 |
| slave name server | 从名称服务器 | 为主名称服务器提供备份的名称服务器 | 59 |
| sliding window | 滑动窗口 | 流量控制算法，允许一定量未确认数据同时在途 | 58 |
| slow start | 慢启动 | 连接开始时以低速发送、随确认到达指数增长的算法 | 58 |
| SO_REUSEADDR | SO_REUSEADDR | 允许绑定到处于 TIME_WAIT 的本地地址的套接字选项，保留原文 | 61 |
| SOCK_SEQPACKET | SOCK_SEQPACKET | 顺序包套接字类型常量，保留原文 | 61 |
| sockaddr_in structure | sockaddr_in 结构 | IPv4 套接字地址结构 | 59 |
| sockaddr_in6 structure | sockaddr_in6 结构 | IPv6 套接字地址结构 | 59 |
| sockaddr_storage structure | sockaddr_storage 结构 | 足够容纳任意类型套接字地址的通用结构 | 59 |
| sockaddr_un | sockaddr_un | UNIX 域套接字地址结构，保留原文 | 57 |
| socket | 套接字 | 通信端点抽象；socket() 等函数名保留原文 | 56 |
| socket option | 套接字选项 | 经 getsockopt()/setsockopt() 检索与修改的套接字属性 | 56 |
| socket pair | 套接字对 | 由 socketpair() 创建的两个已连接套接字 | 57 |
| socketcall() | socketcall() | 多数 Linux 体系结构上复用各套接字系统调用的单一系统调用，保留原文 | 56 |
| socketpair() | socketpair() | 创建已连接套接字对的系统调用，保留原文 | 57 |
| special character | 特殊字符 | c_cc 数组定义的在输入/输出中触发特定动作的字符 | 62 |
| state transition diagram | 状态转换图 | 描述 TCP 状态之间转换的图 | 61 |
| Stream Control Transmission Protocol (SCTP) | 流控制传输协议（SCTP） | 可靠、面向连接、保留消息边界、支持多流的传输层协议 | 61 |
| stream pipe | 流管道 | SOCK_STREAM 套接字对的别称，双向管道 | 57 |
| stream socket | 流套接字 | SOCK_STREAM，可靠、双向、字节流、面向连接 | 56 |
| subnet | 子网 | subnetwork 的简称 | 58 |
| subnet broadcast address | 子网广播地址 | 主机 ID 全为 1 的地址，如 204.152.189.255 | 58 |
| subnet ID | 子网 ID | 把主机 ID 再划分后用于标识子网的位 | 58 |
| subnet mask | 子网掩码 | 子网划分后标识扩展网络 ID 的掩码 | 58 |
| subnetting | 子网划分 | 把 IP 地址的主机 ID 部分再分为子网 ID 与主机 ID | 58 |
| subnetwork | 子网 | 组成互联网的网络；subnet 为简称 | 58 |
| sun_family | sun_family | sockaddr_un 中的地址族字段，保留原文 | 57 |
| sun_path | sun_path | sockaddr_un 中存放套接字路径名的字段，保留原文 | 57 |
| SYN-flooding | SYN 洪泛 | 通过伪造源地址发起的 TCP 拒绝服务攻击 | 58 |
| TCP daemon wrapper | TCP 守护进程包装器 | tcpd(8)，在 exec 真正服务程序前做日志与访问控制检查 | 60 |
| TCP endpoint | TCP 端点 | 内核为 TCP 连接一端维护的信息，含收发缓冲区与状态信息 | 58 |
| TCP pseudoheader | TCP 伪首部 | 校验和计算中把 IP 首部字段纳入的虚拟首部 | 61 |
| TCP segment | TCP 段 | TCP 传输层的数据单元 | 61 |
| TCP state machine | TCP 状态机 | TCP 连接的有限状态自动机 | 61 |
| TCP_CORK | TCP_CORK | Linux 专有套接字选项，塞住输出以聚合成单个 TCP 段，保留原文 | 61 |
| tcpdump | tcpdump | 网络报文抓取命令，保留原文 | 61 |
| terminal attribute | 终端属性 | termios 结构中描述的终端设置 | 62 |
| terminal flag | 终端标志 | termios 的输入、输出、控制和本地四种标志字段中的设置 | 62 |
| terminal identification | 终端标识 | 确定与文件描述符关联的终端设备的名称与类型 | 62 |
| terminal-oriented program | 面向终端的程序 | 期望连接到终端设备的程序，如 vi | 64 |
| TIME_WAIT state | TIME_WAIT 状态 | 主动关闭方在连接终止后停留的状态，持续 2MSL | 61 |
| top-level domain (TLD) | 顶级域名 | TLD，紧跟匿名根之下的域名节点 | 59 |
| Transmission Control Protocol | 传输控制协议 | TCP，Internet 域流套接字通常所用协议 | 56 |
| transparency | 透明性 | 各协议层对上层屏蔽下层操作与复杂性的性质 | 58 |
| transport layer | 传输层 | 为主机上的应用提供端到端通信服务的协议层 | 58 |
| unconnected datagram socket | 未连接数据报套接字 | 未调用 connect() 的数据报套接字，新建数据报套接字的默认状态 | 56 |
| UNIX domain socket | UNIX 域套接字 | 同一主机上进程间通信的套接字域；本章统一译法 | 57 |
| urgent mode | 紧急模式 | TCP 实现带外数据的机制 | 61 |
| urgent pointer | 紧急指针 | TCP 首部中指示紧急数据位置的字段 | 61 |
| User Datagram Protocol | 用户数据报协议 | UDP，Internet 域数据报套接字所用协议 | 56 |
| value-result argument | 值-结果参数 | 调用前指定缓冲区大小、返回时写入实际字节数的参数，如 accept() 的 addrlen | 56 |
| virtual circuit | 虚电路 | 面向连接网络中的连接概念；IP 不提供 | 58 |
| well-known port | 众所周知端口 | 由 IANA 集中分配、范围 0～1023 的端口 | 58 |
| wildcard address | 通配地址 | 如 IPv4 的 0.0.0.0，用于绑定多宿主主机上的全部 IP 地址 | 58 |
| window size | 窗口大小 | TCP 段中用于流量控制的字段 | 61 |
| zone | 区域 | DNS 树中由某个名称服务器负责管理的一个分支 | 59 |

