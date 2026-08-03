---
title: Useful Git Repository (研究篇)
layout: post
categories: git
tags: git
date: 2021-04-19 18:00
excerpt: useful git repository (研究篇)
---

# Useful Git Repository (研究篇)

> 最后核对：2026-08（本次逐个查证了文中全部 GitHub 仓库的存续状态，已归档、已删除、已改名与停更超三年的均已就地标注）

> 学习记录存档，不定时更新

{:.table-of-content}
* TOC
{:toc}

## 逆向调试

### IDA插件

- [逆向go程序IDA辅助脚本golang_loader_assist](https://github.com/strazzere/golang_loader_assist)（停更 2020-06）
- [IDA C++ vtable插件](https://github.com/0xgalz/Virtuailor)（停更 2021-07）
- [IDA资源收集](https://github.com/xrkk/awesome-ida)（仓库已删除）
- [IDA插件 - 高亮反编译代码对应的汇编](https://github.com/patois/dsync)（停更 2021-01）
- [IDA diff插件diaphora](https://github.com/joxeankoret/diaphora)
- [IDA函数调用关系优化插件](https://github.com/hasherezade/ida_ifl)
- [IDA插件](https://github.com/grayhatacademy/ida)
- [IDA插件 - 导出dwarf格式的调试信息](https://github.com/ALSchwalm/dwarfexport)（停更 2022-08）
- [IDA插件 - 指令修改](https://github.com/keystone-engine/keypatch)
- [IDA插件 - 反汇编成c++代码](https://github.com/REhints/HexRaysCodeXplorer)
- [IDA覆盖度插件lighthouse - 支持DynamoRIO、Pin、Frida、sancov等格式](https://github.com/gaasedelen/lighthouse)
- [IDA插件 - 通过运行时信息恢复虚函数名称](https://github.com/murx-/devi)（停更 2022-04）
- [FIDL - 对IDA反汇编工具的脚本封装](https://github.com/mandiant/FIDL)（已归档 2024-06）
- [IDA MCP插件 - 利用大模型进行逆向分析](https://github.com/mrexodia/ida-pro-mcp)
- [IDA 插件，把 Hex-Rays 伪代码丢给大模型解释功能、批量重命名变量与结构体字段，支持多家云模型和本地推理端点；是目前最老牌也仍在维护的 IDA 侧 LLM 辅助插件](https://github.com/JusticeRage/Gepetto)
- [Hex-Rays 官方在 IDA 9.x 推出的 Python 领域 API，把函数、类型、交叉引用、段等封装成对象并统一命名，取代散在 idaapi/idautils/ida_funcs 几十个模块里的零散调用；配合 idalib 可脱离 GUI 写批量脚本，是官方明确的未来主入口](https://github.com/HexRaysSA/ida-domain)
- [用 Rust 封装 IDA 9.x 的 idalib（无界面版 IDA 库），把反汇编与 Hex-Rays 伪代码当作普通 crate 调用，写成独立可执行的批量分析程序，不必再用 IDAPython 脚本加命令行拼装；2024 年 IDA 插件大赛第三名](https://github.com/idalib-rs/idalib)
- [卡巴斯基开源的 IDA 综合插件，2024 年插件大赛第一名。把常量与字符串解密、控制流平坦化还原、微码层伪代码改写、库函数识别、结构体恢复放进同一套界面，覆盖以前要装七八个零散插件才能凑齐的日常反混淆动作](https://github.com/KasperskyLab/hrtng)
- [FLARE 团队的伪代码导航器：从入口点分析执行路径，把函数聚成相关功能的簇并给出路径图，还能吸收 capa 结果和 API trace 作为外部数据，再用 Gemini 给簇生成自然语言标签。解决的是几万个函数的大样本里找不到主线逻辑的问题](https://github.com/mandiant/xrefer)
- [eShard D-810 的重构续作，在 IDA 微码（microcode）层用可配置规则做去混淆：化简 MBA 表达式、消解不透明谓词、还原控制流平坦化。原版留在 GitLab 且不适配 IDA 9.x，这个分支补齐适配并重写了规则引擎](https://github.com/w00tzenheimer/d810-ng)
- [2025 年 IDA 插件大赛第一名，面向 Apple 平台二进制（dyld_shared_cache、Objective-C/Swift 元数据、kernelcache）的工具集，在微码层做变换以还原 objc_msgSend 背后真正被调用的方法和参数类型](https://github.com/yoavst/ida-ios-helper)
- [IDA 9.0 以上的特征码生成与搜索插件，零第三方依赖、Windows/Linux/macOS 通用，扫描可走 AVX2/NEON/SSE2；老牌 SigMaker 早已不适配 9.x，这是目前维护中的替代](https://github.com/mahmoudimus/ida-sigmaker)
- [Rust 二进制符号恢复：先从目标里识别 rustc 版本和依赖的 crate 清单，再按同样工具链把这些依赖重新编译一遍生成 FLIRT 签名导入 IDA。比单纯做名字 demangle 能多还原大量标准库与三方库函数](https://github.com/N0fix/rustbinsign)
- [微软 MSTIC 在 RECON 2025 发布的 Rust 恶意样本分析套件，提取编译元数据（编译器版本、commit hash、依赖）后批量生成 FLIRT 签名，先把 Rust 样本里占大头的库代码标掉，只留作者自己写的部分给人看](https://github.com/microsoft/RIFT)
- [基于 idalib 的无头 IDA MCP 服务，不用开着 IDA 界面就能让模型拉反汇编和伪代码，适合放进 CI 或批量样本流水线；与必须挂在运行中 IDA 实例上的 MCP 插件是两条不同路线](https://github.com/zboralski/ida-headless-mcp)

### Ghidra插件

- [把angr符号执行工具集成进Ghidra - AngryGhidra](https://github.com/Nalen98/AngryGhidra)
- [Ghidra覆盖度显示插件Dragon Dance-支持pin和Dynamorio](https://github.com/0ffffffffh/dragondance)
- [Ghidra脚本](https://github.com/PAGalaxyLab/ghidra_scripts)（停更 2021-11）
- [Ghidra脚本](https://github.com/kc0bfv/Saintcon2019GhidraTalk)（停更 2020-02）
- [Ghidra pathdiff插件](https://github.com/threatrack/ghidra-patchdiff-correlator)
- [Ghidra脚本](https://github.com/ghidraninja/ghidra_scripts)（停更 2020-10）
- [Ghidra插件 - 对象结构恢复](https://github.com/grimm-co/GEARSHIFT)（停更 2021-02）
- [使用ghidra生成cpg拱jorenio分析](https://github.com/joernio/ghidra2cpg) [joren是类似codeql的代码分析工具](https://joern.io/)（已归档 2021-10）
- [ghidra2frida - use frida to extend ghidra](https://github.com/federicodotta/ghidra2frida)
- [kaiju - CERT开发的插件](https://github.com/CERTCC/kaiju)
- [efiseek - efi分析插件](https://github.com/retrage/efiSeek/tree/efi-xplorer)
- [BinAbsInspector - 二进制漏洞挖掘插件](https://github.com/KeenSecurityLab/BinAbsInspector)
- [ghostrings - 恢复go字符串](https://github.com/nccgroup/ghostrings) [文章](https://research.nccgroup.com/2022/05/20/tool-release-ghostrings/)
- [用ghidra和semgrep对二进制做静态代码分析](https://security.humanativaspa.it/automating-binary-vulnerability-discovery-with-ghidra-and-semgrep/)
- [Ghidrathon - 为Ghidra提供python3支持](https://github.com/mandiant/Ghidrathon)（已归档 2026-04）
- [bindiff插件](https://github.com/ubfx/BinDiffHelper)
- [GhidraEmu - 模拟执行](https://github.com/Nalen98/GhidraEmu)
- [gpt-wpre - 使用gpt3分析二级制文件](https://github.com/moyix/gpt-wpre)（停更 2022-12）
- [ghidralligator - 基于ghidra进行模拟执行和fuzz](https://github.com/airbus-cyber/ghidralligator/tree/master)
- [Cartographer - 覆盖度插件](https://github.com/nccgroup/Cartographer)
- [Bsim - 根据数据库自动识别未知函数](https://www.pentestpartners.com/security-blog/fuzzy-matching-with-ghidra-bsim-a-guide/)
- [GhidraMCP - ghidra mcp插件](https://github.com/LaurieWired/GhidraMCP)
- [ghidra-mcp - Production-grade Ghidra MCP Server](https://github.com/bethington/ghidra-mcp)
- [Ghidra 的 WebAssembly 支持：加载器加 SLEIGH 定义，能对 wasm 模块做反汇编和反编译，把 wasm 拉进和其它架构一样的分析流程](https://github.com/nneonneo/ghidra-wasm-plugin)
- [给 Ghidra 写脚本用的 Pythonic 封装库，把 FlatProgramAPI 那套冗长的 Java 风格调用包成对象和属性，PyGhidra（Python 3）和 Jython（Python 2）都能用，目标是让一次性分析脚本真的写得快](https://github.com/msm-code/ghidralib)
- [用 Java 直接在 Ghidra 进程内实现的原生 MCP server，不经 Python 桥或外部转发进程；同作者的 GhidrAssist 提供界面内的 LLM 问答与批量重命名](https://github.com/symgraph/GhidrAssistMCP)
- [Ghidra 的 MCP 服务（ReVa），工具接口按逆向任务组织（查交叉引用、看反编译、改类型、写注释）而不是照搬 API，让模型能一步步推进分析并把结论写回 Ghidra 工程](https://github.com/cyberkaida/reverse-engineering-assistant)
- [Ghidra 分析 Go 二进制的扩展：识别 Go 版本、从 pclntab 恢复函数名与源码行号、修正 Go 特有调用约定和参数、把 runtime 类型注册进类型管理器，覆盖 go1.6 到 go1.26，比 Ghidra 内置的 Go 支持范围大](https://github.com/mooncat-greenpy/Ghidra_GolangAnalyzerExtension)

### GDB扩展

- [gdb webui](https://github.com/rohanrhu/gdb-frontend)
- [集成了angr符号执行工具的gdb](https://github.com/andreafioraldi/angrgdb)（停更 2020-07）
- [调试工具pwndbg](https://github.com/pwndbg/pwndbg)
- [gdb管道插件shell-pipe - 把gdb输出传给shell命令](https://github.com/hq6/GdbShellPipe)（停更 2018-07）
- [gdb堆分析插件salt](https://github.com/PaoloMonti42/salt)（停更 2018-09）
- [基于tcp的linux内核调试模块kgdboe](https://github.com/sysprogs/kgdboe)
- [gdb前端cgdb 适合源码调试](https://github.com/cgdb/cgdb)
- [gdb可利用性检测插件exploitable](https://github.com/jfoote/exploitable)（停更 2022-08）
- [gdb堆GUI工具](https://github.com/gand3lf/heappy)（停更 2021-05）
- [gdb使用技巧](https://wizardforcel.gitbooks.io/100-gdb-tips/content/show-version.html)
- [堆分析工具heapinspect](https://github.com/matrix1001/heapinspect)（停更 2021-05）
- [gdbgui - 基于浏览器的gdb界面](https://github.com/cs01/gdbgui)
- [seer - 基于qt5的图形化gdb](https://github.com/epasveer/seer)
- [libslub - 查看slub内存分配](https://github.com/nccgroup/libslub)
- [LLDB 版的 GEF/pwndbg：补上寄存器、栈、反汇编上下文面板、堆结构查看和 pattern 生成，让 macOS、iOS 以及只提供 LLDB 的嵌入式环境也能有和 GDB 一样的漏洞调试体验。](https://github.com/foundryzero/llef)
- [GEF 的重度分叉，重点补内核态调试：页表遍历、slab/slub 内存布局、per-CPU 变量、seccomp 与 capability 状态等命令，外加大量非 x86 架构支持，内核 pwn 场景下比原版实用得多。](https://github.com/bata24/gef)
- [同时封装 GDB 和 LLDB 的 MCP server，把断点、单步、读内存、看寄存器做成工具接口给 LLM 调用，让 agent 能真正跑起被调试进程去验证假设，而不是只对着反汇编猜。](https://github.com/smadi0x86/MDB-MCP)

### 逆向分析工具

- [内存取证框架volatility](https://github.com/volatilityfoundation/volatility)（已归档 2025-05）
- [固件分析工具binbloom](https://github.com/quarkslab/binbloom)
- [从头文件生成Frida trace配置](https://github.com/nowsecure/frida-trace)
- [linux内存提取模块LiME](https://github.com/jtsylve/LiME)
- [逆向调试框架cutter（已从 radare2 组织迁到 rizin 组织）](https://github.com/rizinorg/cutter)
- [把二进制程序转换成LLVM IR的工具mcsema - 支持patching、fuzzing、symbolic executing](https://github.com/lifting-bits/mcsema)（已归档 2022-08）
- [符号执行工具klee](https://github.com/lifting-bits/klee)（已归档 2021-01）
- [跨平台执行工具usercorn - 类似qemu-user](https://github.com/lunixbochs/usercorn)（停更 2023-06）
- [固件模拟运行框架firmadyne](https://github.com/firmadyne/firmadyne)
- [二进制静态分析框架pharos](https://github.com/cmu-sei/pharos)
- [二进制分析框架bap](https://github.com/BinaryAnalysisPlatform/bap)
- [路由器利用平台](https://github.com/threat9/routersploit)
- [基于Unicorn的二进制动态分析工具flare-emu](https://github.com/mandiant/flare-emu)
- [虚拟化二进制动态分析工具DECAF - 支持污点追踪、动态插桩等](https://github.com/decaf-project/DECAF)
- [逆向框架r2](https://github.com/radareorg/radare2)
- [二进制静态分析工具bincat](https://github.com/airbus-seclab/bincat)
- [基于QEMU的逆向动态分析工具pyrebox](https://github.com/Cisco-Talos/pyrebox)（已归档 2024-02）
- [二进制分析修改调试工具miasm](https://github.com/cea-sec/miasm)
- [二进制分析框架barf - 支持Z3和CVC4符号执行工具](https://github.com/programa-stic/barf-project)（停更 2019-11）
- [逆向分析工具panda](https://github.com/panda-re/panda)
- [二进制模拟执行框架qiling](https://github.com/qilingframework/qiling)
- [在docker里运行安卓程序](https://github.com/aind-containers/aind)（已归档 2021-10）
- [通过virtualbox虚机进行系统跟踪调试工具icebox](https://github.com/thalium/icebox) [getStart](https://thalium.github.io/blog/posts/getting_started/) [posts](https://thalium.github.io/blog/posts/)（停更 2022-02）
- [arm固件模拟平台工具armx](https://github.com/therealsaumil/emux)
- [s2e符号执行平台](https://github.com/S2E/qemu)
- [污点追踪工具taintgrind](https://github.com/wmkhoo/taintgrind)
- [在qemu里运行macOS](https://github.com/foxlet/macOS-Simple-KVM)
- [p-joker - IOS分析工具](https://github.com/lilang-wu/p-joker)（停更 2020-05）
- [vmhunt - 使用pin记录程序的trace并分析](https://github.com/s3team/VMHunt)（停更 2018-11）
- [使用z3和angr进行程序分析的示例](https://github.com/ReversecLabs/z3_and_angr_binary_analysis_workshop)（停更 2020-12）
- [跨平台插桩框架qbdi](https://github.com/QBDI/QBDI)
- [rvmi - 基于虚拟化的系统分析工具](https://github.com/mandiant/rvmi)（已归档 2021-09）
- [符号执行工具z3](https://github.com/Z3Prover/z3)
- [协议逆向工具netzob](https://github.com/netzob/netzob)
- [动态二进制分析框架triton，支持符号执行、污点追踪等](https://github.com/JonathanSalwan/Triton)
- [二进制分析框架angr](https://github.com/angr/angr)
- [firmware_slap - 固件漏洞挖掘工具](https://github.com/ChrisTheCoolHut/Firmware_Slap)（停更 2020-09）
- [nexmon - wifi固件调试修改工具](https://github.com/seemoo-lab/nexmon)
- [objection - android&ios应用逆向审计工具](https://github.com/sensepost/objection)
- [syscall-intercept - linux下用户态syscall hook工具](https://github.com/pmem/syscall_intercept)（已归档 2025-01）
- [angry-gadget - 使用angr列出执行/bin/sh的约束条件](https://github.com/ChrisTheCoolHut/angry_gadget)（停更 2020-05）
- [matt - 动态符号执行工具](https://github.com/trailofbits/maat)
- [ScyllaHide - 反反调试工具](https://github.com/x64dbg/ScyllaHide)
- [sems - 沙箱、虚拟化环境检测工具](https://github.com/AlicanAkyol/sems)（停更 2018-11）
- [imvirt - 虚拟化环境监测工具](https://github.com/DE-IBH/imvirt)（停更 2015-12）
- [emba - 固件漏洞分析工具](https://github.com/e-m-b-a/emba)
- [magnifier - 交互式逆向软件](https://github.com/trailofbits/magnifier) [介绍](https://blog.trailofbits.com/2022/08/25/magnifier-an-experiment-with-interactive-decompilation/)（已归档 2023-03）
- [medusa](https://github.com/Ch0pin/medusa)
- [vmlinux-to-elf - 把vmlinux转换成elf文件用于分析](https://github.com/marin-m/vmlinux-to-elf) [使用](https://github.com/batteryshark/writeups/wiki/Go-to-Shell---Reverse-Engineering-Kernel-Modifications-with-QEMU-gdb)（writeups 仓库已删除）
- [pefile - PE文件分析工具](https://github.com/erocarrera/pefile)
- [pyinstxtractor - 提取pyinstaller编译后的二进制中的pyc文件](https://github.com/extremecoders-re/pyinstxtractor)
- [GoReSym - go符号恢复工具](https://github.com/mandiant/GoReSym)
- [LLM4Decompile - 利用大模型进行反汇编](https://github.com/albertan017/LLM4Decompile)
- [跨反编译器的 LLM 插件，IDA/Ghidra/Binary Ninja/angr 用同一套后端做函数改名、变量类型推断和函数摘要，也支持本地模型（含 VarBERT 变量名模型），不用为每个反编译器各装一个 AI 插件](https://github.com/mahaloz/DAILA)
- [radare2 官方的 MCP stdio server，把 r2 的反汇编、反编译、交叉引用暴露给模型客户端；候选清单里 IDA、Ghidra、Binary Ninja、GDB 的 MCP 都有了，唯独 r2 这一支缺位](https://github.com/radareorg/radare2-mcp)
- [WASM 动态分析框架，对模块做二进制插桩后用 JavaScript 写分析逻辑，可以 hook 到指令、内存访问、函数调用与宿主 import 这一层，做污点跟踪或行为记录；wasm 恶意样本和游戏保护分析目前基本只有这一套](https://github.com/danleh/wasabi)
- [移动 App 安全分析平台，APK/IPA/AppX 静态扫描加 Frida 动态插桩一体，结果可通过 REST API 拉走做批量流水线；移动端事实标准的分析入口，索引里目前只有 appshark、GDA 这些单点工具](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- [Flutter 应用逆向：解析 Dart AOT 快照恢复类、方法名和对象池，直接生成 IDA/Ghidra 导入脚本和 frida hook 模板；Flutter 打包的 libapp.so 传统工具打开是一片空白，这是目前唯一成熟的解法](https://github.com/worawit/blutter)
- [Unity IL2CPP 应用的运行时分析桥：不依赖 global-metadata.dat 即可 dump 全部类与方法、trace 调用、直接改写字段和返回值；移动游戏与 Unity 客户端逆向绕不开的一环，索引里完全空白](https://github.com/vfsfitvnm/frida-il2cpp-bridge)
- [JADX 插件加 MCP server，让模型直接读取反编译出来的 Java 与 smali、按需展开类和方法做 Android 应用审计，而不是把整个 APK 塞进上下文；补上移动端在 AI 辅助逆向上的空缺](https://github.com/zinja-coder/jadx-ai-mcp)
- [UEFI 固件镜像解析与编辑器，按 FV/FFS/section 结构拆开镜像、按 GUID 或字符串定位并提取 PE 模块，改完可重新打包；做主板固件分析的第一把工具](https://github.com/LongSoft/UEFITool)
- [Galois 在 DARPA 项目下开源的二进制属性检查工具，用欠约束符号执行（under-constrained symbolic execution）从任意函数入口直接开跑查内存安全违例，不需要构造完整可运行环境；提供 CLI、Ghidra 插件、Haskell 库三种用法](https://github.com/GaloisInc/grease)
- [把 IDA（也支持 Ghidra/Binary Ninja）的完整反汇编结果一次性导出成单个紧凑文件，之后离线用 Python 反复查询，不必每次分析都重新启动反汇编器；面向大规模批量分析和 diff 流水线](https://github.com/quarkslab/quokka)
- [在 Triton 之上补齐工程化外壳的动态符号执行库：自带 ELF/PE 加载器、libc 桩函数、探索策略和覆盖率反馈，可以直接对整个程序做符号执行，不像裸 Triton 那样要自己搭执行循环](https://github.com/quarkslab/tritondse)
- [按格式规范解析头部、按声明长度精确切分再递归解包 30 多种压缩/归档/文件系统格式，同时把无法识别的区块单独切出来。相比 binwalk 的线性特征扫描误报少很多，用 Hyperscan 匹配可处理 4GB 以上固件](https://github.com/onekey-sec/unblob)
- [解包、分析、修改、重新打包一条龙的固件改写框架，能递归拆开 ISO 里的 CPIO 里的 XZ 里的 ELF，改完按原格式（含校验和）打回去；分析后端可挂 angr/Ghidra/Binary Ninja/IDA](https://github.com/redballoonsecurity/ofrak)
- [Rust 写的可组合多架构仿真框架，处理器核、外设、总线分开建模，目标是给一块具体嵌入式目标板快速搭出能跑的模拟器做动态调试，比直接改 QEMU 的定制成本低](https://github.com/styx-emulator/styx-emulator)
- [在 CPU 指令加系统调用这一层模拟 Windows 用户态程序，直接加载真实的 ntdll/kernel32 而不是重写桩函数，因此行为贴近真机；每条指令、内存访问、API 调用都可 hook 改写，运行确定性可复现，状态可快照恢复，CPU 后端可选 Unicorn/icicle/WHP/KVM](https://github.com/momo5502/sogen)
- [Binary Ninja 官方提出的跨工具函数签名与函数信息交换格式，用基本块结构算 GUID 来匹配，能识别 SigKit 必须剪掉的小函数；格式和匹配算法公开，其它反汇编器可以自行对接](https://github.com/Vector35/warp)
- [跨反编译器的统一 API 层（原名 libbs），同一份脚本在 IDA、Ghidra、Binary Ninja、angr 上都能跑（改名、改类型、遍历函数、弹 UI），是 BinSync 协作插件的底座，省掉给每个反编译器各写一遍插件](https://github.com/binsync/declib)
- [Binary Ninja 插件，在 MLIL SSA 上对变量做跨函数反向切片实现静态污点分析，自定义 source/sink 后列出可疑数据流路径并按调用序列分组，支持无头批量跑固件里成堆的二进制找命令注入类问题](https://github.com/cyber-defence-campus/mole)
- [Binary Ninja 侧的 MCP server，把反编译、重命名、定义类型、查交叉引用等操作暴露给模型客户端，补上了 IDA 和 Ghidra 都有成熟 MCP 方案而 BN 缺位的空白](https://github.com/fosdickio/binary_ninja_mcp)
- [iOS/macOS 固件研究的命令行框架：下载解包 IPSW/OTA、拆 dyld_shared_cache 并 dump ObjC/Swift 类、解析 kernelcache 与 syscall 表做符号化、分析 IMG4/iBoot/SEP 协处理器固件，还能跟设备交互](https://github.com/blacktop/ipsw)
- [分析被剥符号的 Go 二进制：从 pclntab 和运行时元数据重建包名、函数名、源码文件行号以及完整的结构体与接口类型定义；可独立运行，也可在 radare2 里经 r2pipe 调用，比只恢复函数名和用户包边界的方案多出类型重建这一层](https://github.com/goretk/redress)

### binary改写

- [PE编辑工具PEzor-注入、反调试等](https://github.com/phra/PEzor)
- [ELF修改工具-替换其中函数](https://github.com/lifting-bits/fennec)（已归档 2021-01）
- [把其他cpu架构的二进制转换为本机架构的工具](https://github.com/revng/revng)
- [二进制重写工具E9Patch](https://github.com/GJDuck/e9patch)
- [retrowrite - 为binary添加asan插桩，只支持x86_64、必须没有被strip](https://github.com/HexHive/retrowrite)
- [syzygy - win下插桩工具集](https://github.com/google/syzygy)（已归档 2023-07）
- [LIEF - 分析修改多平台的binary](https://github.com/lief-project/LIEF)
- [titan-dex - 安卓字节码修改工具](https://github.com/baidu/titan-dex)
- [SaBRe - 动态修改syscall、vdso和命名函数](https://github.com/srg-imperial/SaBRe)（停更 2022-08）
- [p3afl64 - pe静态插桩工具，支持winafl](https://github.com/Sentinel-One/peafl64)（已归档 2026-07）
- [angr Patcherex 的重写版，把静态打补丁抽象成插入指令、替换函数、加数据段等操作，跨 x86/ARM/MIPS/PowerPC 与 ELF/PE/裸固件通用，解决原版只服务 CGC/x86 且难以扩展的问题](https://github.com/purseclab/Patcherex2)
- [跨平台动态插桩框架（Windows/Linux/macOS × x86/x64/arm64），一套底座同时提供覆盖率采集、API 调用追踪、内存 dump、录制回放（可时间旅行）和声明式二进制打补丁，脚本层可用 Lua/JS](https://github.com/redthing1/w1tn3ss)
- [把 x86 汇编提升成 LLVM IR，再借 LLVM 的优化管线做去混淆与反虚拟化，思路是让编译器优化替人化简被 VM 保护膨胀开的指令流，而不是手写化简规则](https://github.com/NaC-L/Mergen)
- [Trail of Bits 的 MBA（混合布尔算术）表达式化简器，用系数重构而非穷举规则匹配来还原被 (x&y)+(x|y) 这类恒等式膨胀过的表达式，C++23 实现并带命令行，可接进反编译器或反混淆流水线](https://github.com/trailofbits/CoBRA)

### 反编译工具

- [java反编译工具jadx](https://github.com/skylot/jadx)
- [反汇编工具ddisasm - 可以准确的再编译回去](https://github.com/GrammaTech/ddisasm)
- [字节码反编译工具GDA - 支持apk、dex、jar等](https://github.com/charles2gan/GDA-android-reversing-Tool)
- [ILSpy - .net反编译工具](https://github.com/icsharpcode/ILSpy)
- [WABT 工具集，wasm-decompile 把 wasm 还原成类 C 的可读伪代码，wasm2c 转成 C 源码再用常规工具链分析，wasm-objdump 看段与重定位；分析 wasm 样本的第一站](https://github.com/WebAssembly/wabt)
- [OpenHarmony/HarmonyOS NEXT 方舟字节码工具包（Kotlin 实现），解析 .abc 并做反编译，带 GUI；和候选清单里京东的 arkdecompiler 是两条独立实现，鸿蒙分析建议两者对照用](https://github.com/Yricky/abcde)
- [Fraunhofer FKIE 的研究型反编译器，跑在 Binary Ninja 之上，重点做控制流结构化和变量命名，输出比 Hex-Rays/Ghidra 更接近人手写的 C，可用来对照不同反编译器的结构化算法差异](https://github.com/fkie-cad/dewolf)
- [CPython 字节码反编译器，支持 3.6 以来所有已发布版本（含 3.13/3.14），用序列模型预测源码结构再回编译校验正确性；填上了 uncompyle6/decompyle3 停在 3.8 之后长期无可用工具的空档，S&P 2025 论文配套实现](https://github.com/syssec-utd/pylingual)
- [京东开源的鸿蒙 NEXT 方舟字节码（.abc）反编译器，把 ArkCompiler 产物还原成可读代码，用于分析纯血鸿蒙应用，填补了 HarmonyOS NEXT 换掉 Android 运行时后没有成熟反编译工具的空白](https://github.com/jd-opensource/arkdecompiler)
- [CCS 2024 杰出论文的开源实现，用微调 LLM 从 stripped 二进制的反编译结果恢复局部变量名、变量类型和用户自定义结构体定义，再用 Prolog 规则对多次查询结果交叉校验来抑制幻觉；比只做函数改名的 LLM 插件多解决了复合类型这一层](https://github.com/lt-asset/resym)

### 分析工具

- [USB分析工具Hidviz](https://github.com/hidviz/hidviz)
- [检查可执行程序或内核的安全编译属性](https://github.com/slimm609/checksec)
- [win下通过hook ETW session来hook系统调用](https://github.com/everdox/InfinityHook)（停更 2023-05）
- [win下虚拟化驱动 用来监测系统各种运行信息](https://github.com/tandasat/HyperPlatform)（已归档 2026-05）
- [基于web的代码查看工具](https://github.com/KDAB/codebrowser)
- [win系统调用表](https://github.com/j00ru/windows-syscalls)
- [Linux内存扫描工具](https://github.com/rek7/mXtract)（停更 2021-11）
- [USB抓包工具usbpcap](https://github.com/desowin/usbpcap)
- [win内核研究工具](https://github.com/AxtMueller/Windows-Kernel-Explorer)
- [内存分析工具rekall](https://github.com/google/rekall)（已归档 2020-10）
- [IOS分析工具](https://github.com/chaitin/passionfruit)（已归档 2021-11）
- [IDA命令行工具](https://github.com/nccgroup/idahunt)
- [恶意程序分析沙箱speakeasy](https://github.com/mandiant/speakeasy)
- [固件提取工具binwalk](https://github.com/ReFirmLabs/binwalk)
- [安卓应用层抓包工具](https://github.com/r0ysue/r0capture)
- [协议逆向工具集](https://github.com/techge/PRE-list)
- [通过深度学习的方法猜测无符号信息二进制程序中的函数名](https://github.com/tech-srl/Nero)（停更 2021-05）
- [恶意程序检测工具capa](https://github.com/mandiant/capa)
- [虚拟机插桩库libvmi](https://github.com/libvmi/libvmi)
- [微软开发的攻击面分析工具](https://github.com/microsoft/AttackSurfaceAnalyzer)
- [membugtool - 使用pin检测程序的堆相关的内存错误](https://github.com/joxeankoret/membugtool)（已归档 2022-04）
- [kcov - 程序运行覆盖度收集工具](https://github.com/SimonKagstrom/kcov)
- [ehtrace - win下进程tracing工具](https://github.com/K2/EhTrace)
- [flare-vm - win虚机用来分析恶意软件](https://github.com/mandiant/flare-vm)
- [bpftrace - 基于ebpf的linux系统trace工具](https://github.com/bpftrace/bpftrace) [介绍](https://d1.awsstatic.com/events/reinvent/2019/REPEAT_1_BPF_performance_analysis_at_Netflix_OPN303-R1.pdf)
- [uftrace - linux下用户态进程函数调用跟踪，程序编译时需要-pg](https://github.com/namhyung/uftrace) [使用gdb或r2跟踪](https://reverseengineering.stackexchange.com/questions/19971/how-to-see-all-functions-that-called-with-debugger)
- [多平台固件提取工具BIOSUtilities](https://github.com/platomav/BIOSUtilities)
- [FACT - 固件分析工具](https://github.com/fkie-cad/FACT_core)
- [polytracker - 针对c/c++的数据流执行流分析工具](https://github.com/trailofbits/polytracker)
- [medusa - 安卓应用分析工具](https://github.com/Ch0pin/medusa)
- [appshark - 安卓应用污点追踪漏洞分析工具](https://github.com/bytedance/appshark)
- [Qu1cksc0pe - 恶意软件静态分析工具](https://github.com/CYB3RMX/Qu1cksc0pe)
- [nprintml - 根据标签自动学习和分类网络流量](https://github.com/nprint/nprintml)
- [autogluon - 自动化机器学习工具](https://github.com/autogluon/autogluon)
- [Intel 的平台固件安全评估框架，检查 SPI Flash 写保护、BIOS 保护位、SMM 与 SMI 处理、UEFI 变量和 Secure Boot 配置，也能解析并 fuzz UEFI 模块；固件侧的事实标准，索引里只有 efiseek、biosutilities 这类单点工具](https://github.com/chipsec/chipsec)
- [Binarly 的 UEFI 模块扫描器，用 FwHunt 规则匹配已知固件漏洞与后门模式，可以对整批固件镜像做规则化检测，把 UEFI 分析从纯手工拉到可批量](https://github.com/binarly-io/fwhunt-scan)
- [查壳与文件类型识别的事实标准，识别编译器、打包器、加壳器与安装包，签名用脚本写可自行扩展，diec 命令行适合样本入库前批量分流；跨 Windows/Linux/macOS](https://github.com/horsicq/Detect-It-Easy)
- [Google 2024 年把 BinDiff 完整开源（此前只有免费闭源版）。二进制补丁比对的事实标准：按调用图和基本块结构做函数同构匹配，跨版本、跨架构定位改动，是 1day 补丁分析的起点工具。](https://github.com/google/bindiff)
- [纯命令行的 Ghidra 补丁比对引擎，给两个版本的二进制自动出 markdown diff 报告（含反编译前后对照），能跑在 CI 里批量处理微软补丁日的一堆 dll，不需要开 GUI 手工点。](https://github.com/clearbluejar/ghidriff)
- [Windows 系统文件的全量索引，按版本和更新记录每个 exe/dll/sys 的哈希，并给出微软符号服务器的直链下载；做补丁比对时不用再装一堆虚拟机或翻 MSU 包去凑新旧两版文件。](https://github.com/m417z/winbindex)
- [把 Ghidra 的 P-Code 提升成 MLIR，在 IR 层做分析并对二进制打补丁再落回原文件，目标是给没有源码的固件和驱动打热修复；相比手工改字节，它能保证控制流和调用约定的正确性。](https://github.com/lifting-bits/patchestry)
- [针对 Windows 内核驱动的静默安全修复识别：在 Ghidra 反编译结果上按 58 条 YAML 语义规则找“ExFreePool 后补置空”“memcpy 前加长度校验”“新增 ProbeForRead”这类修复特征并按可利用性打分，解决厂商一年几百个驱动更新里挑出无 CVE 安全补丁的问题。](https://github.com/splintersfury/AutoPiff)
- [崩溃分诊与去重工具：解析 GDB、ASan、UBSan 以及 Go/Python 等多种崩溃产物，抽调用栈做聚类去重并按可利用性定级，输出统一报告；相比 exploitable/crashwalk 覆盖的语言和 sanitizer 类型多得多，且仍在持续维护。](https://github.com/ispras/casr)
- [固件文件系统制图：扫整个 rootfs 建立二进制之间的依赖关系、导入导出符号、setuid 属性等图谱，在 Sourcetrail 风格界面里可视化导航，用来在几千个文件的固件里快速定位攻击面入口和第三方组件。](https://github.com/quarkslab/pyrrha)
- [GitHub Actions workflow 的静态分析器，专查 pull_request_target 滥用、${{ }} 模板注入、artifact 投毒、可变 tag 引用等 CI 供应链问题；2024 年出现后迅速成为该领域最常用的工具。](https://github.com/zizmorcore/zizmor)
- [面向构建流水线的供应链漏洞扫描器，覆盖 GitHub Actions、GitLab CI、Azure Pipelines，能顺着 reusable workflow 和被依赖的 action 递归展开分析，也支持整组织批量扫，比只看单个 workflow 文件的工具更贴近真实攻击路径。](https://github.com/boostsecurityio/poutine)
- [Google 2025 年放出的开源包可重现构建验证：对 PyPI/npm/crates 上已发布的制品自动推断构建配方并重建、比对字节是否一致，从而在不改变生态发布流程的前提下发现“源码干净但发布件被投毒”的攻击。](https://github.com/google/oss-rebuild)
- [用能力（capability）视角检测软件包里的恶意代码：先把二进制或脚本的行为抽成一组能力标签，再比对同一个包相邻两个版本的能力差异，从而抓住“某个小版本突然多出网络外联和读凭据”这类投毒，而不依赖恶意样本特征。](https://github.com/chainguard-dev/malcontent)
- [Trail of Bits 参加 DARPA AIxCC 决赛的 Cyber Reasoning System，2025 年完整开源：把 fuzzing、静态分析和 LLM 补丁生成串成一条能自动发现并修复真实开源项目漏洞的流水线，是目前少见的能在自己项目上完整跑通的自动化挖洞加修复系统。](https://github.com/trailofbits/buttercup)

### 调试工具

- [python调试器pdbpp](https://github.com/pdbpp/pdbpp)
- [汇编调试器SASM](https://github.com/Dman95/SASM)
- [record-replay调试工具rr](https://github.com/rr-debugger/rr)
- [基于libvmi调试虚机中运行的程序](https://github.com/Wenzel/pyvmidbg)（已归档 2021-11）
- [python静态代码检查工具](https://github.com/python-security/pyt)（停更 2020-12）
- [ROP查找工具rp++](https://github.com/0vercl0k/rp)
- [python函数执行跟踪工具PySnooper](https://github.com/cool-RR/PySnooper)
- [Ghidra - NSA开源的逆向工具](https://github.com/NationalSecurityAgency/ghidra)
- [为gdb和vs调试提供webui](https://github.com/MicrosoftEdge/JsDbg)
- [xen虚拟化调试器xendbg](https://github.com/nccgroup/xendbg)（已归档 2020-11）
- [ROP查找工具ROPgadget](https://github.com/JonathanSalwan/ROPgadget)
- [动态插桩工具frida](https://github.com/frida/frida)
- [cisco asa调试工具](https://github.com/nccgroup/asatools)（停更 2018-08）
- [ROP查找工具Ropper](https://github.com/sashs/Ropper)
- [JOP查找工具](https://github.com/Bw3ll/JOP_ROCKET/)
- [bugid - win下bug分类工具，类似exploitable](https://github.com/SkyLined/BugId)
- [rex - crash分析工具](https://github.com/angr/rex)
- [cyberbrain - python调试工具](https://github.com/laike9m/Cyberbrain)（停更 2022-12）
- [ipcdump - linux下的ipc跟踪工具](https://github.com/guardicore/ipcdump)（停更 2021-03）
- [procdump - linux下的触发进程coredump的工具](https://github.com/microsoft/ProcDump-for-Linux)
- [jobexplorer - 查看win下所有job对象](https://github.com/zodiacon/JobExplorer)（停更 2019-09）
- [systemexplorer - win系统查看工具](https://github.com/zodiacon/SystemExplorer)
- [hyperdbg - win下基于虚拟化辅助的用户、内核态调试工具](https://github.com/HyperDbg/HyperDbg)
- [ropium - 通过语义查找rop](https://github.com/Boyan-MILANOV/ropium)（停更 2023-01）
- [btrace - 针对java的dtrace工具](https://github.com/btraceio/btrace)
- [安卓绕过root检测和ssl pinning](https://github.com/nicktplay/frida-for-android)（停更 2022-09）
- [rop_rocket - win rop工具](https://github.com/Bw3ll/ROP_ROCKET)
- [Windows 用户态调试器的事实标准，插件生态（ScyllaHide、xAnalyzer、Snowman）齐全，和 IDA 静态分析配合做动态跟踪；索引里只收了它的 ScyllaHide 插件，主体反而没有](https://github.com/x64dbg/x64dbg)
- [Process Hacker 的继任者，带内核驱动可以看到受保护进程的句柄、线程调用栈、内存区域与 token 详情，还能直接读写目标内存；Windows 动态分析和权限排查的默认工具](https://github.com/winsiderss/systeminformer)
- [2025 年开源的时间旅行调试器：录一次执行产出可分享的 trace 文件，之后任意前后跳转、按变量回溯来源、看完整调用树；不像 rr 绑死 Linux/x86 原生进程，它按语言做后端（Noir 为主，Ruby/Python 社区在推，原生程序走 RR 后端）。](https://github.com/metacraft-labs/codetracer)
- [Tenet（IDA 里的执行轨迹回放插件）的维护分叉，补上 IDA 9.0 兼容、arm64 支持、ASLR 重定位重写，并加了类似 LLDB 的交互调试逻辑；原版已多年停更，现在做 trace 回放分析用这个。](https://github.com/jiqiu2022/Tenet-IDA9.0)
- [时间旅行调试的资源清单，由 Binary Ninja 开发者维护，把 rr、WinDbg TTD、Pernosco、QEMU record-replay 等各路方案的工具、论文和 trace 格式解析器归到一处，是这个方向少见的系统性索引。](https://github.com/xusheng6/awesome-ttd)
- [Meta 出的可编程调试器：用 Python 按 C 类型直接访问内核或进程内存，写脚本遍历链表、红黑树、per-CPU 变量，既能连 live kernel 也能读 vmcore；内核源码树里已有多个基于它的调试脚本，正在取代 crash 工具的位置。](https://github.com/osandov/drgn)
- [virtme 的重写版，一条 vng 命令把刚编译的内核在当前根文件系统的快照里跑起来，秒级启动、共享宿主机文件、自带 gdb 连接，省掉为调试内核专门做镜像和 initramfs 的整套流程。](https://github.com/arighi/virtme-ng)
- [EuroSys 2025 的内核调试框架：在 GDB 之上用声明式 DSL 描述要观察的内核数据结构，自动把进程树、runqueue、地址空间、VFS 等状态渲染成可交互的图，把打印一堆指针再脑内建模变成直接看图。](https://github.com/icsnju/visualinux)
- [在 Linux 宿主机上直接调试 KVM/QEMU 里运行的 Windows 内核，靠读 guest 物理内存实现，不用在 guest 里开 kdnet、也不用第二台机器跑 WinDbg，命令风格贴近 WinDbg。](https://github.com/dmaivel/ntoseye)
- [Linux 内存取证工具，靠内核自带的 BTF 和 kallsyms 现场解析类型，不再依赖为每个内核版本预先构建 profile——这正是 Volatility 在 Linux 上最大的痛点，一个静态二进制就能对未知内核做类型感知的内存分析。](https://github.com/trailofbits/mquire)
- [把 WinDbg 接到 MCP 上，让 LLM 自己跑 !analyze、看调用栈、翻内存，对崩溃转储做初步定级和根因归类，适合面对一堆 fuzzing 产出的 crash dump 时批量做首轮分诊。](https://github.com/svnscha/mcp-windbg)

### 其他

- [内存运行ELF工具memrun](https://github.com/guitmz/memrun)（停更 2021-10）
- [Linux下改变进程内存权限的工具](https://github.com/perceptionpoint/suprotect)（停更 2018-11）
- [Linux下的调试器qira - 支持回溯](https://github.com/geohot/qira)（停更 2022-07）
- [angr扩展工具](https://github.com/axt/angr-utils)（停更 2019-03）
- [glibc利用技巧](https://github.com/shellphish/how2heap)
- [win10低碎片堆测试用例](https://github.com/corelan/win10_heap)（停更 2016-07）
- [win10低碎片堆堆喷示例](https://github.com/saaramar/Deterministic_LFH)（停更 2021-02）
- [anc侧信道攻击工具](https://github.com/vusec/revanc)（停更 2021-05）
- [glibc tcache利用方法](https://github.com/StarCross-Tech/heap_exploit_2.31)（停更 2020-12）
- [使用qemu运行macos](https://github.com/kholia/OSX-KVM)
- [obfuscator - 基于llvm pass的代码混淆工具](https://github.com/thebabush/dumb-obfuscator)（停更 2020-07）
- [fpvi-scsb侧信道攻击](https://github.com/vusec/fpvi-scsb) [文章](https://www.vusec.net/projects/fpvi-scsb/)（停更 2021-06）
- [jaeger - 代码埋点统计工具](https://github.com/jaegertracing/jaeger)
- [skywalking - 代码埋点统计工具](https://github.com/apache/skywalking)
- [hallucinate - 跨平台插桩流量解密工具](https://github.com/SySS-Research/hallucinate/)（停更 2022-08）
- [waydroid - 在docker中运行安卓](https://github.com/waydroid/waydroid)
- [reflutter - 逆向调试flutter app工具](https://github.com/ptswarm/reFlutter)（已归档 2022-04）
- [linux kernel hacking](https://github.com/xcellerator/linux_kernel_hacking)
- [自己编写bootloader](https://de-engineer.github.io/Understanding-booting-process-and-writing-own-os/)
- [检测是否使用了Hypervisor-assisted Hooking](https://github.com/momo5502/ept-hook-detection)
- [SHELF - 用户态加载执行静态ELF](https://github.com/ulexec/SHELF-Loading)（停更 2021-09）
- [取证工具集合](https://github.com/cugu/awesome-forensics)
- [leaven - conert c to go without cgo](https://github.com/andybalholm/leaven)（停更 2022-04）
- [DHook - java交互式自定义动态hook工具](https://github.com/keven1z/DHook)
- [libbpfgo - 使用go写bpf程序](https://github.com/aquasecurity/libbpfgo)
- [md5碰撞](https://github.com/corkami/collisions)
- [机器学习攻击](https://research.nccgroup.com/2022/07/06/whitepaper-practical-attacks-on-machine-learning-systems/)
- [使用lief进行二进制混淆](https://github.com/romainthomas/the-poor-mans-obfuscator) [文章](https://www.romainthomas.fr/publication/22-pst-the-poor-mans-obfuscator/)（停更 2022-07）
- [pyarmor - python代码混淆工具](https://github.com/dashingsoft/pyarmor)

## Fuzz

### AFL/LibFuzzer系

- [afl++ - 集成了多种对afl的改进](https://github.com/AFLplusplus/AFLplusplus)
- [winafl - afl的win版](https://github.com/googleprojectzero/winafl)
- [onefuzz - CI/CD fuzz服务](https://github.com/microsoft/onefuzz)（已归档 2023-11）
- [kafl - 使用intel pt加速](https://github.com/IntelLabs/kAFL)
- [redqueen - kafl+符号执行](https://github.com/RUB-SysSec/redqueen)（停更 2021-09）
- [symcc - 在编译时插入符号执行代码从而加快符号执行的速度，可以和afl结合使用](https://github.com/eurecom-s3/symcc)
- [symqemu - 基于symcc和qemu的符号执行和fuzz工具](https://github.com/eurecom-s3/symqemu)
- [memlock-fuzz - 基于内存使用指导的fuzzer](https://github.com/wcventure/MemLock-Fuzz)（停更 2021-12）
- [aflnet - 利用afl进行网络协议fuzz](https://github.com/aflnet/aflnet)
- [manul - 并行fuzzer](https://github.com/mxmssh/manul)（停更 2020-07）
- [periscope - fuzz硬件和OS之间的接口](https://github.com/securesystemslab/periscope)（停更 2019-03）
- [unicorefuzz - 基于UnicornAFL和AFL++的内核fuzzer，可针对单个函数或CFG进行fuzz](https://github.com/fgsect/unicorefuzz)（停更 2023-01）
- [qsym - 混合执行fuzzer，afl+符号执行](https://github.com/sslab-gatech/qsym)（已归档 2023-03）
- [autopwn - 为afl添加自动自动化样本精简功能](https://github.com/bannsec/autoPwn)（停更 2021-07）
- [janus - 基于afl的文件系统fuzzer](https://github.com/sslab-gatech/janus)（停更 2019-12）
- [phuzzer - 混合执行fuzzer，afl+driller](https://github.com/angr/phuzzer)
- [pe-afl - win版afl](https://github.com/wmliang/pe-afl)（停更 2020-09）
- [angora - 使用污点追踪的方法解决路径约束](https://github.com/AngoraFuzzer/Angora)（停更 2022-07）
- [drafl - 为afl增添DynamoRIO支持](https://github.com/mxmssh/drAFL)（停更 2019-10）
- [ptfuzzer - 为afl增加intel pt支持](https://github.com/hunter-ht-2018/ptfuzzer)（停更 2019-07）
- [afl-unicorn - 为afl增加unicorn支持](https://github.com/Battelle/afl-unicorn)（停更 2023-06）
- [kleefl - 使用符号执行为afl生成样本](https://github.com/julieeen/kleefl)（停更 2017-10）
- [aflgo - 可以指定要fuzz的程序路径的afl](https://github.com/aflgo/aflgo)
- [kafl - 基于qemu和intel pt的内核fuzzer](https://github.com/RUB-SysSec/kAFL)（停更 2019-01）
- [Nyx - 基于kafl支持快照的fuzzer](https://github.com/nyx-fuzz/Nyx)（停更 2023-05）
- [afl.rs - 使用afl来fuzz rust代码](https://github.com/rust-fuzz/afl.rs)
- [honggfuzz - 与afl类似的fuzzer](https://github.com/google/honggfuzz)
- [honeybee - 快速inter pt库，可集成进honggfuzz](https://github.com/trailofbits/Honeybee)（已归档 2023-03）
- [afl-sancov - afl覆盖度工具](https://github.com/bshastry/afl-sancov)（停更 2016-11）
- [driller-afl - afl混合执行fuzz](https://github.com/shellphish/driller-afl)（停更 2017-03）
- [shellphish-fuzz - 运行driller-afl的工具](https://github.com/shellphish/fuzzer)（已归档 2019-05）
- [android-afl - 利用afl fuzz安卓程序](https://github.com/ele7enxxh/android-afl)（停更 2018-03）
- [go-fuzz - fuzz go语言](https://github.com/dvyukov/go-fuzz) [go-fuzz-headers - 为go-fuzz提供随机结构的能力](https://github.com/AdaLogics/go-fuzz-headers)
- [aflpin - 为afl增加pin支持](https://github.com/mothran/aflpin)（停更 2015-01）
- [afl-utils - afl工具集](https://gitlab.com/rc0r/afl-utils)
- [afl-xen - afl+xen+libvmi实现内核fuzz](https://github.com/intel/kernel-fuzzer-for-xen-project)（已归档 2024-07）
- [efi-fuzz - afl+qiling实现uefi固件fuzz](https://github.com/Sentinel-One/efi_fuzz)（已归档 2026-05）
- [crashwalk - 遍历afl产生的crash，计算hash，写入db](https://github.com/bnagy/crashwalk)
- [afl_inmemory - 针对程序局部fuzz](https://github.com/s0i37/afl_inmemory)（停更 2018-12）
- [winafl_inmemory - win下afl_inmemory](https://github.com/s0i37/winafl_inmemory)（停更 2019-07）
- [perf-fuzz - 通过给内核增加snapshot功能为afl加快fuzz速度](https://github.com/sslab-gatech/perf-fuzz)（停更 2019-04）
- [caveman4 - 使用ptrace实现程序snapshot加快fuzz速度](https://github.com/h0mbre/Fuzzing/tree/master/Caveman4)（停更 2020-06）
- [fairfuzz - 引导afl去fuzz较少触发的分支](https://github.com/carolemieux/afl-rb)（停更 2019-02）
- [mopt-afl - 使用粒子群算法优化afl](https://github.com/puppet-meteor/MOpt-AFL)（停更 2021-01）
- [afl相关fuzzer整理](https://github.com/Microsvuln/Awesome-AFL)
- [jazzer - 基于libfuzzer的java fuzz工具](https://github.com/CodeIntelligenceTesting/jazzer)
- [libfuzzer培训](https://github.com/Dor1s/libfuzzer-workshop) [libfuzzer doc](https://llvm.org/docs/LibFuzzer.html)（停更 2023-06）
- [oss-fuzz - google的开源软件fuzz框架](https://github.com/google/oss-fuzz)
- [oss-fuzz-lite - google开源的CICD fuzzer](https://github.com/google/clusterfuzzlite)
- [oss-sydr-fuzz - oss-fuzz加符号执行](https://github.com/ispras/oss-sydr-fuzz)
- [clusterfuzz - google开源的分布式fuzz基础设施](https://github.com/google/clusterfuzz)
- [sockfuzzer - xnu网络协议栈fuzz](https://github.com/googleprojectzero/SockFuzzer)（已归档 2026-04）
- [afl_ghidra_emu - afl和ghidra模拟执行集成fuzz](https://github.com/airbus-cyber/afl_ghidra_emu)
- [manufuzzer - macos下二进制覆盖度反馈fuzz](https://github.com/ant4g0nist/ManuFuzzer)
- [autoharness - 自动生成测试用例](https://github.com/parikhakshat/autoharness)（停更 2021-11）
- [wtf - 具有跨平台、覆盖度反馈、快照等特性的fuzzer](https://github.com/0vercl0k/wtf) [用例1](http://blog.ret2.io/2021/07/21/wtf-snapshot-fuzzing/) [用例2](https://doar-e.github.io/blog/2021/07/15/building-a-new-snapshot-fuzzer-fuzzing-ida/) [用例3](https://www.usmacd.com/2022/07/21/2022-07-21-When-Hypervisor-Met-Snapshot-Fuzzing/)
- [hAFL1 - use kafl to fuzz hyper-v](https://github.com/SB-GC-Labs/hAFL1)（停更 2021-08）
- [hAFL2 - use kafl to fuzz hyper-v](https://github.com/SafeBreach-Labs/hAFL2)（停更 2021-07）
- [Igor - 利用fuzz的方法精简分类crash样本](https://github.com/HexHive/Igor)
- [stateafl - afl网络协议fuzzer](https://github.com/stateafl/stateafl)（停更 2023-05）
- [aflsmart - afl结合peach模板](https://github.com/aflsmart/aflsmart)（停更 2022-01）
- [StochFuzz - 动态二进制重写](https://github.com/ZhangZhuoSJTU/StochFuzz)
- [afl-dyninst - afl使用dyninst二进制重写](https://github.com/talos-vulndev/afl-dyninst)（停更 2021-05）
- [e9afl - afl使用e9patch二进制重写](https://github.com/GJDuck/e9afl)
- [fuzz-introspector - fuzz性能分析工具](https://github.com/ossf/fuzz-introspector)
- [fuzzware - 固件模拟fuzz](https://github.com/fuzzware-fuzzer/fuzzware) [路由器固件模拟分析教程](https://secnigma.wordpress.com/2022/01/18/a-beginners-guide-into-router-hacking-and-firmware-emulation/)
- [aflteam - 程序分解并行fuzzer](https://github.com/MelbourneFuzzingHub/aflteam)（停更 2022-09）
- [cargo-fuzz - 把libfuzzer集成进cargo子命令用于fuzz rust代码](https://github.com/rust-fuzz/cargo-fuzz)
- [honggfuzz-rs - 利用honggfuzz来fuzz rust代码](https://github.com/rust-fuzz/honggfuzz-rs)
- [beacon-fuzz - fuzz以太网区块链](https://github.com/sigp/beacon-fuzz) [文章](https://fuzzinglabs.com/wp-content/uploads/2022/02/Beaconfuzz_OffensiveCon2022_patrick_ventuzelo.pdf)（已归档 2024-06）
- [SNPSFuzzer - 利用snapshot记录网络协议的各个阶段，然后针对单个阶段进行fuzz，暂未开源](https://arxiv.org/pdf/2202.03643.pdf)
- [Fitm - 中间人覆盖度反馈fuzzer，可同时fuzz客户端和服务端](https://github.com/FGSect/FitM)（停更 2022-05）
- [K-Scheduler - afl样本选择优化](https://github.com/Dongdongshe/K-Scheduler) [文章](https://arxiv.org/pdf/2203.12064.pdf)（停更 2023-04）
- [GraphFuzz - library api fuzzer](https://github.com/hgarrereyn/GraphFuzz)
- [honggfuzz-rs - 利用honggfuzz来fuzz rust](https://github.com/rust-fuzz/honggfuzz-rs)
- [AlphaFuzzplusplus - 为afl++添加基于蒙特卡洛树搜索算法的种子选择策略](https://github.com/zzyyrr/AlphaFuzzplusplus)（仓库已删除）
- [libafl - 用rust实现的afl库](https://github.com/AFLplusplus/LibAFL) [论文](https://www.s3.eurecom.fr/docs/ccs22_fioraldi.pdf)
- [wasm runtime fuzzer](https://github.com/ha1vk/blackhat_wasm)（停更 2022-09）
- [cryptofuzz - fuzz加密库](https://github.com/guidovranken/cryptofuzz)（仓库已删除）
- [SystemSan - 检测命令注入漏洞](https://github.com/google/oss-fuzz/tree/master/infra/experimental/SystemSan) [介绍](https://security.googleblog.com/2022/09/fuzzing-beyond-memory-corruption.html)
- [SyzScope - 评估bug危害](https://github.com/plummm/SyzScope)
- [EMS - 利用历史变异策略优化fuzz](https://github.com/puppet-meteor/EMS) [论文](https://nesa.zju.edu.cn/download/lcy_pdf_ems_ndss22.pdf)（停更 2022-11）
- [afl-fuzz利用NFS并行fuzz](https://joshua.hu/fuzzing-multiple-servers-parallel-aflplusplus-nfs)
- [CarpetFuzz - 使用NLP技术分析程序文档指导afl对程序参数进行变异](https://github.com/waugustus/CarpetFuzz)
- [NestFuzz - 输入格式感知的fuzzer](https://github.com/fdu-sec/NestFuzz)
- [oss-fuzz-gen - 利用LLM生成c/c++语言的fuzz target](https://github.com/google/oss-fuzz-gen)
- [datAFLow - 基于afl的数据流覆盖度引导的fuzzer](https://github.com/HexHive/datAFLow)
- [Grammar-Mutator - 为afl++添加语法变异模块](https://github.com/AFLplusplus/Grammar-Mutator)
- [ProphetFuzz - 利用LLM解析工具的manpage并生成fuzz参数](https://github.com/NASP-THU/ProphetFuzz/)
- [afl-cov-fast - afl覆盖度生成工具](https://github.com/airbus-seclab/afl-cov-fast)
- [Google 用来接替 libFuzzer 的 C++ 属性测试框架，把 fuzz test 写成带类型化输入域的单元测试，同一份用例既能在 CI 里当普通测试跑几秒，也能挂上覆盖率引导长跑。仓库同时包含分布式 fuzzing 引擎 Centipede，是 libFuzzer 停止维护后 OSS-Fuzz 侧主推的方案](https://github.com/google/fuzztest)
- [AFL++ 官方给 afl-cov 做的替代品，改用现代 llvm-cov 工具链统计语料覆盖率，支持 AFL++、libFuzzer、LibAFL、honggfuzz 四种输出目录。比 afl-cov 多两个实用能力：两份覆盖率报告做 diff 看新增覆盖，以及反查某一行代码是被语料里哪个输入触达的](https://github.com/AFLplusplus/cov-analysis)
- [用 Rust 过程宏从数据结构定义直接长出语法 fuzzer，语法跟着代码走，改了结构体不用再同步维护一份独立语法文件。可以看作 rust-fuzz 的 arbitrary 的替代，但做的是真正的语法树变异而非字节流解释，并且能通过 AFL++ forkserver 去打 C/C++ 目标，自带 cmplog 支持](https://github.com/R9295/autarkie)
- [SRLabs 做的 Go 语言 fuzzing 方案，绕开 go test -fuzz 的进程级执行模型，用 Go 自带的 sancov_8bit 插桩把目标编译成库，再由 LibAFL 在同进程内驱动，因此能拿到比较跟踪（cmplog）反馈。README 给了 prometheus 等三个目标的 24 小时覆盖率对比](https://github.com/srlabs/golibafl)
- [Ruby 生态里第一个覆盖率引导的 in-process fuzzer，纯 Ruby 代码和 C 扩展都能测，引擎可选 libFuzzer 或 LibAFL，测 C 扩展时支持 ASan/UBSan。设计上对标 Python 侧的 Atheris，此前 Ruby 只有无覆盖率反馈的随机输入 gem](https://github.com/trailofbits/ruzzy)
- [JetBrains 官方给 Kotlin 做的 fuzzing 框架，底层仍用 Jazzer，但补上了 Gradle 插件、自定义 JUnit 引擎和报告生成，fuzz 目标可以像普通测试一样在 IDE 里跑。解决直接用 Jazzer 时 Kotlin 项目接入成本高、结果难以纳入日常测试流程的问题](https://github.com/JetBrains-Research/kotlinx.fuzz)
- [荷兰 TNO 基于 LibAFL 写的 REST API fuzzer，吃 OpenAPI 规范生成请求序列，黑盒/灰盒/白盒三种模式都支持，灰盒模式下从被测服务收集覆盖率反馈。相比 RESTler 更强调易用性和结果可解释，会把触发缺陷的完整请求序列还原出来给人看](https://github.com/TNO-S3/WuppieFuzz)
- [ESORICS 2025 的有状态协议 fuzzer，把 AFLNet 那套状态机加分状态语料的思路用 LibAFL 重新实现，从而拿到 LibAFL 的多核调度和更高执行速度。仓库里带了与 AFLNet、ChatAFL 在同一批 case study 上的对比数据](https://github.com/LibAFLstar/LibAFLstar)
- [NDSS 2024 的协议 fuzzer，用 LLM 补上 AFLNet 最缺的两件事：从 RFC 文本里问出协议的消息语法，以及在状态机卡住时让模型生成能推进到新状态的报文序列。适合在没有现成抓包种子的私有协议上做冷启动](https://github.com/ChatAFLndss/ChatAFL)
- [USENIX Security 2025 的定向灰盒 fuzzing 工作。AFLGo 一类工具只用距离做种子调度，变异本身仍是盲目的；IDFuzz 训练神经网络从历史变异记录里学哪些字节位置的改动真的把执行拉向目标点，把学到的经验用来指导变异算子的选择](https://github.com/vul337/IDFuzz)
- [CCS 2024 的 fuzz driver 自动生成工具，思路是把被变异的对象从「输入」换成「给 LLM 的 prompt」，用覆盖率反馈驱动 prompt 演化，让模型逐步写出调用序列更长、API 组合更复杂的 driver。论文里同批库上的分支覆盖率约为 OSS-Fuzz 人工 driver 的 1.6 倍](https://github.com/FuzzAnything/PromptFuzz)
- [同样做 harness 自动生成，但路线相反：先让 LLM 从头文件、文档和示例里抽出 API 的语义知识（参数约束、对象生命周期、调用顺序），再据此合成 harness，而不是让模型盲写代码再靠覆盖率反馈纠错。带 ACM 三枚 artifact 徽章，可复现](https://github.com/pvz122/PromeFuzz)
- [ICSE 2025 的 C 库 harness 生成器，完全不用 LLM：把编译报错、崩溃与覆盖率变化当作 oracle，迭代试探 API 的正确调用顺序和参数约束，逐步把 harness 长出来。对于不能把源码送进外部模型的场景，是 PromptFuzz 一类方案的替代品](https://github.com/FuturesLab/OGHarn)
- [IEEE S&P 2026 的工作，专门找 Rust 库里 unsafe 块引入的内存安全问题：先静态分析定位那些被安全 API 暴露出来的 unsafe 路径，再用 LLM 补出泛型参数、trait 实现和闭包这些 cargo-fuzz 自动生成 harness 时最容易卡住的部分](https://github.com/purseclab/deepSURF)

### Syzkaller系

- [syzkaller - 好用的内核fuzz工具](https://github.com/google/syzkaller)
- [Agamotto - 使用checkpoint提高虚机fuzz效率](https://github.com/securesystemslab/agamotto)（停更 2020-06）
- [harbian - 增加权重、状态和webui](https://github.com/hardenedlinux/harbian-qa)（停更 2020-12）
- [moonshine - 为syzkaller生成seed](https://github.com/shankarapailoor/moonshine)（停更 2019-05）
- [vaultfuzzer - 基于syzkaller改进，cov过滤、pc权重等、llvm编译](https://hardenedvault.net/2021/09/13/vaultfuzzer.html)
- [raw-gadget - use raw gadget to fuzz usb system](https://github.com/xairy/raw-gadget) [slides](https://docs.google.com/presentation/d/1sArf2cN5tAOaovlaL3KBPNDjYOk8P6tRrzfkclsbO_c/edit#slide=id.g1925acbbf3_0_0)
- [GREBE - 通过对bug report的分析引导fuzzer发现新的漏洞](https://github.com/markakd/GREBE)
- [healer - syzkaller改进版，使用syscall之间的影响关系生成call sequences](https://github.com/SunHao-0/healer)（已归档 2023-12）
- [syzkaller样本库，可以提高fuzz效率](https://github.com/cmu-pasta/linux-kernel-enriched-corpus)
- [KLAUS - 判断内核patch是否能够有效修复漏洞](https://github.com/wupco/KLAUS/tree/main)
- [SyzDescribe - 自动生成syzkaller需要的syscall描述](https://github.com/seclab-ucr/SyzDescribe)
- [SyzBridge - 自动把syzbot生成的POC适配到Linux发行版上](https://github.com/seclab-ucr/SyzBridge)
- [buzzer - ebpf fuzzer](https://github.com/google/buzzer)
- [ISSTA 2025 的工作，针对 syzkaller 长期覆盖不到的低频系统调用：先对 syzlang 描述做基于资源的静态分析抽出调用依赖，再用依赖信息做 RAG 提示 LLM 生成满足前置条件的调用序列当种子。和 KernelGPT 补描述文件不同，它补的是种子程序](https://github.com/QGrain/SyzGPT)
- [CCS 2024 的内核 fuzzer，换掉了反馈信号：不看覆盖率而看内核对象的引用计数，把共享同一 refcount 的系统调用组织成关系图来生成用例。原因是 UAF 这类时序型内存错误往往覆盖率上没有新增，却依赖特定的引用计数增减顺序](https://github.com/PSU-Security-Universe/countdown)
- [ASPLOS 2025 的 syzkaller 改造，用学出来的白盒变异器替换随机变异：先对内核做静态分析拿到分支条件，再训练模型预测改哪个字段能翻转哪条分支，减少无效变异。仓库里是完整可编译的 syzkaller 分支而非补丁片段](https://github.com/rssys/snowplow)
- [基于 PANDA 的全系统确定性录制回放工具，专门用来啃 syzbot 上那些 reproducer 不稳定的内核 bug：能从 syzbot 的 bug URL 直接拉内核树和 reproducer，自动编译、裁剪无关 sanitizer、造最小 rootfs、启动后打快照并录一遍执行，之后可反复无差别回放做逆向单步](https://github.com/FlorentRevest/syz-rrr)

### sanitizer

- [ktsan - kernel thread sanitizer](https://github.com/google/ktsan)（已归档 2022-06）
- [qasan - asan based on qemu](https://github.com/andreafioraldi/qasan)（已归档 2024-07）
- [centos-kasan - 为centos7内核提供asan支持](https://github.com/kernelim/centos-kasan)（停更 2019-03）
- [drsancov - 在DynamoRIO中实现asan功能](https://github.com/googleprojectzero/DrSancov)（已归档 2026-04）
- [cmpcov - c/c++插桩工具，用来提取程序中有关数据比较的信息](https://github.com/googleprojectzero/CompareCoverage)（已归档 2023-05）
- [bitype - 类型混淆检测](https://github.com/bin2415/Bitype)（停更 2018-12）
- [vzkernel - 集成asan的3.10内核](https://github.com/OpenVZ/vzkernel)
- [FuZZan - 比ASAN占用内存更小](https://github.com/HexHive/FuZZan)（停更 2021-03）
- [struct_sanitizer - 保护结构体中的函数指针不被篡改](https://github.com/YunDingLab/struct_sanitizer)（停更 2021-09）
- [BoKASAN - 二进制插桩](https://github.com/seclab-yonsei/BoKASAN)（停更 2023-06）
- [GWPScan - 低成本概率插桩](https://github.com/google/gwpsan)
- [KernelGPT - 利用大模型生成syzkaller的spec](https://github.com/ise-uiuc/KernelGPT/)
- [Rust MIR 解释器，跑 cargo miri test 就能抓出 unsafe 代码里的未定义行为：越界、悬垂指针、Stacked/Tree Borrows 别名违规、数据竞争、未对齐访问，是 Rust 生态事实上的 sanitizer](https://github.com/rust-lang/miri)
- [内存安全的 C/C++ 编译器：用胖指针加垃圾回收在运行时把越界、UAF、类型混淆一律变成确定性 panic，兼容度高到能编译 OpenSSH、CPython、SQLite 等真实项目，和只做近似检测的 ASan 路线完全不同。](https://github.com/pizlonator/fil-c)
- [用户态 eBPF 运行时：把 uprobe/USDT 插桩从内核搬到进程内做二进制改写，同样的 eBPF 程序不改一行就能跑，开销比内核 uprobe 低一个量级，适合对生产进程做非侵入的运行时行为观测与检测。](https://github.com/eunomia-bpf/bpftime)
- [RealtimeSanitizer 的上游仓库与配套工具，检测实时线程里不该出现的 malloc、加锁、系统调用等会引入不确定延迟的操作；本体已并入 LLVM 20，是继 ASan/TSan 之后新增的一类 sanitizer。](https://github.com/realtime-sanitizer/rtsan)

### LLM
- [CKGFuzzer - 基于大模型及代码知识图谱生成fuzz driver](https://arxiv.org/abs/2411.11532) [代码](https://github.com/security-pride/CKGFuzzer)

### 其他

- [intel PT工具](https://github.com/nyx-fuzz/libxdc)
- [magma - fuzzer性能评测工具](https://github.com/HexHive/magma)
- [FuzzGen - 通过分析对库函数api的使用，自动生成fuzz库函数的代码](https://github.com/HexHive/FuzzGen)（停更 2021-08）
- [fisy-fuzz - 文件系统fuzzer](https://github.com/0xricksanchez/fisy-fuzz)（停更 2023-07）
- [frankenstein - 为无线固件提供fuzz的虚拟环境](https://github.com/seemoo-lab/frankenstein)
- [vfuzz - 集成多种反馈机制的fuzzer](https://github.com/guidovranken/vfuzz)（仓库已删除）
- [二进制动态插桩资料收集](https://github.com/alphaSeclab/DBI-Stuff)（停更 2020-03）
- [fuzzer性能测试](https://github.com/google/fuzzbench)
- [ltp - linux内核自动化测试](https://github.com/linux-test-project/ltp)
- [atfuzzer - 安卓AT命令fuzzer](https://github.com/SysNetS/ATFuzzer)（停更 2021-03）
- [deepstate - 类似gtest的单元测试框架，支持符号执行、afl等](https://github.com/trailofbits/deepstate)
- [google的fuzz tutorials](https://github.com/google/fuzzing)（已归档 2025-12）
- [fuzzit - 集成测试框架](https://github.com/fuzzitdev/fuzzit)（已归档 2021-04）
- [fuzzing meetup会议资料](https://github.com/FuzzTesting/BayAreaMeetup)（停更 2019-12）
- [virtme - 轻量级内核虚拟化，方便测试内核](https://github.com/amluto/virtme)
- [grizzly - firefox出的浏览器fuzzer](https://github.com/MozillaSecurity/grizzly)
- [avalanche - 上下文无关的、基于自定义语法的样本生成器](https://github.com/MozillaSecurity/avalanche)（已归档 2026-05）
- [对内核历史bug进行分析找出出现最多的错误类型、bug最多的程序等](https://github.com/SergeyStaroletov/LinuxKernelAnalysis)（停更 2022-12）
- [codealchemist - 基于语法的js fuzzer](https://github.com/SoftSec-KAIST/CodeAlchemist)（停更 2019-11）
- [fuzzilli - 基于自定义的中间语言自动生成目标脚本代码，如js](https://github.com/googleprojectzero/fuzzilli)
- [fuzzjit - 基于fuzzilli的js fuzzer](https://github.com/SpaceNaN/fuzzjit)（停更 2022-11）
- [neuzz - 基于神经网络的fuzzer](https://github.com/Dongdongshe/neuzz)（停更 2020-05）
- [kitty - 模块化fuzz框架](https://github.com/cisco-sas/kitty)
- [halfempty - 样本精简工具](https://github.com/googleprojectzero/halfempty)（已归档 2026-04）
- [bochspwn - 使用bochs虚拟化工具进行内核fuzz](https://github.com/googleprojectzero/bochspwn-reloaded)（已归档 2026-03）
- [dharma - 基于语法生成测试样本](https://github.com/MozillaSecurity/dharma)（已归档 2021-08）
- [vusbf - 利用qemu的流量重定向功能实现usb协议fuzz](https://github.com/schumilo/vUSBf)（停更 2017-04）
- [osxfuzz - macos内核fuzz](https://github.com/ReversecLabs/OSXFuzz)（停更 2017-10）
- [domato - 基于语法生成的dom fuzz](https://github.com/googleprojectzero/domato)
- [用来测试fuzz benchmark的用例](https://github.com/google/fuzzer-test-suite)（已归档 2026-04）
- [crete - 混合执行框架](https://github.com/SVL-PSU/crete-dev)（停更 2020-06）
- [openxmolar - office openxml fuzzer](https://github.com/debasishm89/OpenXMolar)（停更 2018-04）
- [win下intel pt工具](https://github.com/intelpt/WindowsIntelPT)（停更 2018-04）
- [vuzzer - 基于pin的污点追踪工具](https://github.com/vusec/vuzzer)（停更 2019-10）
- [boofuzz - 基于sulley扩展的协议fuzz](https://github.com/jtpereyda/boofuzz)
- [fuzzowski - 基于boofuzz的网络协议fuzzer](https://github.com/nccgroup/fuzzowski)
- [gueb - 静态分析binary发现uaf漏洞](https://github.com/montyly/gueb)（停更 2018-05）
- [trinity - linux系统调用fuzz](https://github.com/kernelslacker/trinity)
- [aegg - 自动生成利用的工具，仅支持x86](https://github.com/YSc21/aegg)（停更 2016-06）
- [nosy-newt - 基于triton的混合执行fuzz](https://github.com/CIFASIS/nosy-newt)（停更 2017-08）
- [grinder - 浏览器fuzz](https://github.com/stephenfewer/grinder)（停更 2022-08）
- [fuzz相关资料](https://github.com/cpuu/awesome-fuzzing)
- [leak-kptr - linux内核信息泄露利用工具](https://github.com/haehyun/leak-kptr)（停更 2020-07）
- [bpf-fuzzer - 把bpf验证移到用户态进行fuzz](https://github.com/iovisor/bpf-fuzzer)（已归档 2023-04）
- [fuzz-lightyear - swagger api fuzzer](https://github.com/Yelp/fuzz-lightyear)
- [atheris - fuzz python code](https://github.com/google/atheris)
- [Frelatage - python覆盖度反馈fuzz](https://github.com/Rog3rSm1th/Frelatage)（停更 2022-11）
- [jsfuzz - fuzz js](https://github.com/fuzzitdev/jsfuzz)（已归档 2021-04）
- [JQF - fuzz java](https://github.com/rohanpadhye/JQF)
- [jackalope - win和mac下的覆盖度反馈黑盒fuzz](https://github.com/googleprojectzero/Jackalope)
- [formatfuzzer - 基于010editor模板生成样本进行fuzz](https://github.com/uds-se/FormatFuzzer)
- [bonsai - 编译器fuzz](https://github.com/vasumv/bonsai-fuzzing)（停更 2023-03）
- [regexploit - fuzz正则表达式解析引擎](https://github.com/doyensec/regexploit)
- [moflow - 混合执行fuzz工具](https://github.com/moflow/moflow)（停更 2021-03）
- [hyper-v漏洞fuzz研究资料](https://github.com/shogunlab/awesome-hyper-v-exploitation)
- [fuzz论文集](https://github.com/0xricksanchez/paper_collection)
- [loadlibrary - 把dll移植到linux下的工具](https://github.com/taviso/loadlibrary)
- [hyntrospect - hyper-v emulated device fuzzer](https://github.com/googleprojectzero/Hyntrospect)（已归档 2026-04）
- [osiris - 微处理器侧信道fuzz工具](https://github.com/cispa/osiris)
- [owfuzz - wifi protocol fuzzer](https://github.com/alipay/Owfuzz) [PPT](https://i.blackhat.com/EU-21/Wednesday/EU-21-Cao-Hongjian-Owfuzz-WiFi-Nightmare.pdf)（停更 2023-02）
- [restler-fuzzer - rest api fuzzer powered by microsoft](https://github.com/microsoft/restler-fuzzer)
- [基于kvm的内核快照实现](https://github.com/SmoothHacker/Tuscan-Leather)
- [javascript-raider - v8 fuzzer](https://github.com/freingruber/JavaScript-Raider)（停更 2022-01）
- [apicraft - 通过对SDK头文件和目标程序的分析，自动构建fuzz driver](https://github.com/occia/apicraft)（停更 2021-12）
- [GFuzz - 针对go并发channel的fuzzer](https://github.com/system-pclub/GFuzz) [论文](https://songlh.github.io/paper/gfuzz.pdf)（停更 2022-03）
- [wfuzz - web fuzzer](https://github.com/xmendez/wfuzz)
- [rewind - Snapshot-based coverage-guided windows kernel fuzzer](https://github.com/quarkslab/rewind)（停更 2021-12）
- [内核fuzz为何低效](https://www.cs.ucr.edu/~zhiyunq/pub/icse22_dependency_measurement.pdf)
- [sfuzz - 针对RISC-V二进制的覆盖度反馈fuzz](https://github.com/seal9055/sfuzz/) [blog](https://seal9055.com/blog/?p=sfuzz&d=fuzzing)
- [silifuzz - cpu fuzzer](https://github.com/google/silifuzz)
- [fuzzable - 使用静态分析判断程序的可fuzz性](https://github.com/ex0dus-0x/fuzzable)
- [statefuzz - 使用静态分析识别程序中的状态变量并反馈新覆盖度](https://www.usenix.org/system/files/sec22-zhao-bodong.pdf)
- [fuzzer数据库](https://github.com/SoftSec-KAIST/Fuzzing-Survey) [web](https://fuzzing-survey.org/) [data](https://github.com/SoftSec-KAIST/Fuzzing-Survey/blob/master/data/fuzzers.json)
- [fuzztruction - 通过对样本生成程序进行插桩来变异样本](https://github.com/fuzztruction/fuzztruction)
- [lica - linux内核commit分析](https://github.com/sam4k/lica)（停更 2023-02）
- [manticore - 符号执行工具](https://github.com/trailofbits/manticore)（已归档 2026-06）
- [snapchange - snapshot fuzzer](https://github.com/awslabs/snapchange)
- [gramfuzz - 根据定义的语法生成数据](https://github.com/d0c-s4vage/gramfuzz)（停更 2020-10）
- [fas - 安卓系统服务fuzzer](https://github.com/iromise/fans)（停更 2020-09）
- [漏洞挖掘论文集](https://github.com/0xricksanchez/paper_collection)
- [pbtk - protobuf逆向解析和fuzz工具](https://github.com/marin-m/pbtk)
- [MorFuzz - RISC-V处理器fuzz工具](https://github.com/sycuricon/MorFuzz)
- [SaGe-Browser-Fuzzer - 自动分析语义生成合法的html进行浏览器fuzz](https://github.com/ChijinZ/SaGe-Browser-Fuzzer)
- [Fuzz论文](https://github.com/wcventure/FuzzingPaper)
- [利用大模型反汇编、分析patch、生成fuzzer](https://fuzzing.io/Presentations/The%20DL%20on%20LLM%20Code%20Analysis%20-%20CanSecWest24%20-%20rjohnson.pdf)
- [EFuzz - 利用rr记录和重放，fuzz各种程序](https://github.com/GJDuck/EnvFuzz)
- [SLUBStick - 内核堆漏洞利用方法](https://github.com/isec-tugraz/SLUBStick) [论文](https://www.stefangast.eu/papers/slubstick.pdf)
- [AIxCC 决赛冠军 Team Atlanta 的完整参赛系统源码，包含 C 与 Java 两条独立分析流水线、LLM 驱动的 harness 生成与种子合成、以及从漏洞定位到补丁生成的编排服务。价值在于对照论文看一套工业级 CRS 怎么分工，不适合当开箱即用工具](https://github.com/Team-Atlanta/aixcc-afc-atlantis)
- [Shellphish 战队的 AIxCC 决赛 CRS，把该团队多年积累的 angr 符号执行、程序分析与 fuzzing 组件串成一条流水线。相比 Buttercup 更偏重静态分析与符号执行辅助定位，代码按 pipeline 组件拆分，便于单独抽出其中的分析模块复用](https://github.com/shellphish/artiphishell)
- [把 OSS-Fuzz 历史上已修复的内存安全漏洞批量还原成一键复现的 Docker 镜像，每条记录带漏洞版本、修复 commit 与触发输入。解决 fuzzing 和自动修复研究长期缺少既真实又可复现数据集的问题，规模比 Magma 这类人工注入漏洞的 benchmark 大两个数量级](https://github.com/n132/ARVO)
- [UC Berkeley 出的评测集，把上千个真实 OSS-Fuzz 漏洞包装成任务，要求 AI agent 从仓库和补丁信息出发自己写出能触发崩溃的 PoC。和只做代码问答的 benchmark 不同，判定标准是 PoC 在目标 harness 上真的复现，可以用来横评各家漏洞挖掘 agent](https://github.com/sunblaze-ucb/cybergym)
- [Intel 基于自家 SIMICS 全系统模拟器做的快照式覆盖引导 fuzzer，主打 UEFI 应用、BIOS、bootloader、内核模块这些既难插桩又难复现崩溃的目标。相比 kAFL/Nyx 依赖 Intel PT 与 KVM，它的覆盖率来自模拟器，因此不受宿主 CPU 特性限制](https://github.com/intel/tsffs)
- [以 Bochs 模拟器作执行引擎的快照 fuzzer，把 Bochs 编译成 static-pie 加载进自己的进程空间，并用改造过的 musl 让 Bochs 不发真实 syscall，全部走自建的 syscall 模拟层，从而做到完全确定性执行和极快的快照恢复。定位是可读的教学型实现，适合想搞懂快照 fuzzer 内部机制的人](https://github.com/h0mbre/Lucid)
- [德国 FKIE 做的 Windows 快照 fuzzer，自带能引导 Windows 11 的轻量 hypervisor、确定性的 x64 全系统 JIT 模拟器和 WinDbg 风格内置调试器三件套。快照既可在 hypervisor 里下断点生成，也可以直接吃 WinDbg 导出的内核内存转储；执行确定所以崩溃能百分百回放定位](https://github.com/fkie-cad/SNAFUzz)
- [Windows 内核驱动 fuzzer，基于 kAFL/Nyx 加 Intel PT 拿覆盖率，额外做的是对 IOCTL 分发函数的约束与依赖分析：先解出每个 IoControlCode 的输入结构约束以及彼此之间的全局变量依赖，再据此生成调用序列，避免请求在 IOCTL 校验第一关就被打回](https://github.com/0dayResearchLab/msFuzz)
- [针对 Android 原生（C/C++）系统服务的 fuzzer，先用动态二进制插桩把 binder 接口的事务码与参数结构枚举出来，再据此在真机上做覆盖引导 fuzzing。填的是现有工具大多只覆盖 Java 层 system_server、对 native service 接口一无所知的空白](https://github.com/HexHive/NASS)
- [USENIX Security 2024 的单体固件 fuzzer，核心改动是把外设输入拆成多个独立输入流分别变异，而不是像 Fuzzware 那样从一条字节流里顺序取值。这样固件反复轮询多个外设寄存器时不会因为一次读取错位就让整条输入失效；配置文件与 Fuzzware 兼容，已有目标可直接复用](https://github.com/MultiFuzz/MultiFuzz)
- [SRLabs 开源的高通基带 fuzzing 框架，用 QEMU 系统模式模拟 Hexagon DSP 跑基带固件，配合 LibAFL 做覆盖引导，并接了 Qualcomm SDK 的 LLDB 便于调试。此前公开可用的基带 fuzzing 环境基本只有针对三星 Shannon 的 FirmWire，高通侧一直空缺](https://github.com/srlabs/hexagon_fuzz)
- [NDSS 2026 的 IoT 固件漏洞挖掘系统，把 LLM agent 放在 fuzzing 的前后两端：前端从固件里解析出 Web/API 的参数定义生成有意义的请求，后端在 fuzz 触发异常后由 agent 沿污点路径把崩溃收敛成可用 PoC，减少人工筛 crash 的工作量](https://github.com/vul337/FirmAgent)
- [面向真机（COTS 设备）的有状态 IoT 协议 fuzzer，卖点是只需要少量正常通信抓包就能自动推出协议状态机，不用为每个协议手写状态定义。已在 5G NR、Zigbee、CoAP 上跑通，适合厂商固件闭源、拿不到覆盖率反馈的场景](https://github.com/asset-group/U-Fuzz)
- [面向比特币全节点的整机级 fuzzing 框架，用 Nyx 快照加 LibAFL 驱动，测的是完整节点进程而不是单个解析函数，因此能碰到组件组合才会出现的问题。同一套 scenario 可以分别跑 Bitcoin Core、btcd、libbitcoin 做实现间差分，仓库里列了已经找到的 bug](https://github.com/oss-garage/fuzzamoto)
- [Windows MS-RPC 攻击面自动化工具链：先用 NtObjectManager 从系统 DLL/EXE 里解出 RPC 接口、端点与过程签名并动态构造客户端，再逐个过程发送随机参数，最后把「哪个接口哪个过程返回了什么」导入 Neo4j 做图查询。RpcView 一类工具只能看不能调用，它补上了实际投递与结果分类环节，作者用它拿到了 CVE-2025-26651](https://github.com/warpnet/MS-RPC-Fuzzer)
- [同一作者把 MS-RPC-Fuzzer 的做法搬到 COM/DCOM：枚举注册的 CLSID 与接口方法，自动实例化并调用，结果同样入 Neo4j 分析，用来找本地提权和跨会话激活相关的问题](https://github.com/warpnet/COM-Fuzzer)
- [RISC-V 处理器级 fuzzer，不是随机撒指令流，而是让指令的写回值在运行时保持多样，以此驱动 CPU 进入更多微架构状态。用 spike 作参考模型做差分比对，可以挂到不同的 RISC-V 核上测](https://github.com/In2Sec/DiveFuzz)
- [把语法和约束分开写的输入生成器：语法用类 EBNF 描述结构，约束用 Python 表达式描述字段间关系（长度域等于实际长度、校验和必须正确之类），再用演化算法把随机种群逐步逼到同时满足两者。解决纯语法 fuzzer 生成的样本大量卡在协议自校验上的老问题，另外支持样本变异模式和收发交互的协议模式](https://github.com/fandango-fuzzer/fandango)
- [ICSE 2024 提出的通用 fuzzer，把 LLM 同时当成输入生成器和变异器，先用 autoprompting 从目标的文档与示例里蒸出一段描述再迭代生成用例。面向编译器、SMT 求解器、语言运行时这类输入本身就是程序、传统字节变异几乎必然产生语法错误的目标](https://github.com/fuzz4all/fuzz4all)
- [WebAssembly 官方工具链 crate 集，里面的 wasm-smith 是结构化的合法模块生成器、wasm-mutate 是模块变异器，wasmtime 和各家 WASM 运行时的 fuzzing 都建在它上面；整份候选清单没有任何 WASM 相关条目](https://github.com/bytecodealliance/wasm-tools)
- [跑在 TI CC1352/CC26x2 上的 BLE 5 嗅探固件加主机端脚本，支持信道跳变跟随、扩展广播、编码 PHY 与主动连接跟踪；索引里无线与近场协议方向整块空白，做 IoT 设备配网、认证抓包时这是最便宜的入口](https://github.com/nccgroup/Sniffle)

## static analysis

### codeql

- [codeql database](https://lgtm.com/)
- [codeql github course](https://lab.github.com/githubtraining/codeql-u-boot-challenge-\(cc++\))
- [codeql cons and tutorials](https://github.com/github/securitylab)
- [codeql document](https://codeql.github.com/docs/)
- [使用csa和codeql对mysql cluster进行分析1](https://www.zerodayinitiative.com/blog/2022/2/10/mindshare-when-mysql-cluster-encounters-taint-analysis)
- [使用csa和codeql对mysql cluster进行分析2](https://www.zerodayinitiative.com/blog/2022/2/22/clang-checkers-and-codeql-queries-for-detecting-untrusted-pointer-derefs-and-tainted-loop-conditions)
- [CodeQL 数据流分析/污点分析 笔记（上篇）](https://eternalsakura13.com/2022/02/08/codeql_flow_analyze/)
- [深入理解CodeQL](https://github.com/ASTTeam/CodeQL)
- [从java源码构建数据库无需编译](https://github.com/waderwu/extractor-java)（停更 2022-11）
- [使用codeql寻找CVE-2022-22980的利用路径](https://infosecwriteups.com/analyzing-cve-2022-22980-to-discover-a-real-exploitable-path-in-the-source-code-review-process-with-145d97717656)
- [CodeQLpy - java程序漏洞扫描工具](https://github.com/webraybtl/CodeQLpy)（停更 2023-07）
- [trailofbits发布的一些针对c和go的codeql](https://github.com/trailofbits/codeql-queries/tree/main)
- [通过补丁生成漏洞模式ql](https://arxiv.org/pdf/2401.12443.pdf) [codeql](https://github.com/fullwaywang/QlRules)
- [GitHub Security Lab 维护的社区版 CodeQL 包集合：把官方 query pack 里因误报率高而没纳入的实验性查询，以及针对具体框架的 source/sink 扩展（extension pack）单独打包，可直接 codeql pack download 叠加到已有扫描上，定位是人工审计而非 CI 门禁。](https://github.com/GitHubSecurityLab/CodeQL-Community-Packs)
- [把 MISRA C/C++、AUTOSAR、CERT 这些安全关键行业的编码规范逐条实现成 CodeQL 查询，每条规则自带偏差（deviation）机制和合规报告生成，用于汽车、工控代码的规范符合性审查，和常规漏洞查询包的目标不同。](https://github.com/github/codeql-coding-standards)
- [Synacktiv 的 CodeQL 查询集，用数据流在 Java/.NET 依赖里自动挖反序列化 gadget chain：先建 sink 库再反向搜可达 source，替代过去只能拿 ysoserial 现成链子碰运气的做法。](https://github.com/synacktiv/QLinspector)
- [神经符号漏洞检测：让 LLM 推断项目里第三方 API 的 taint source/sink 规格再喂给 CodeQL 跑污点分析，补上 CodeQL 只认内置模型、遇到陌生框架就断链的短板；ICLR 2025 论文配套实现，附 CWE-Bench-Java 评测集。](https://github.com/iris-sast/iris)
- [把苹果开源的 XNU 内核和 KEXT collection 真正编译起来的脚本集，顺带产出 CodeQL 数据库，让 macOS/iOS 内核漏洞挖掘可以直接跑 QL 查询，而不是只能对着源码读。](https://github.com/blacktop/darwin-xnu-build)

### 源码分析工具

- [gokart - go语言静态代码分析](https://github.com/praetorian-inc/gokart)（已归档 2024-04）
- [SVF - c/c++程序分析工具](https://github.com/SVF-tools/SVF)
- [tripledoggy - 基于clang static analyzer框架使用符号执行进行源码分析的工具](https://github.com/GoSSIP-SJTU/TripleDoggy)（停更 2019-05）
- [symbiotic - 使用符号执行对源码进行分析](https://github.com/staticafi/symbiotic)
- [静态分析工具收集](https://github.com/analysis-tools-dev/static-analysis)
- [weggli - c++源码分析工具](https://github.com/weggli-rs/weggli)
- [joern - 利用cpg进行源码分析](https://github.com/joernio/joern)
- [code2flow - 动态语言调用执行流，支持python、js、ruby、php](https://github.com/scottrogowski/code2flow)
- [GCatch - 通过静态分析找出go的并发bug](https://github.com/system-pclub/GCatch)（停更 2023-06）
- [codecat - 支持多语言的规则匹配代码扫描工具](https://github.com/CoolerVoid/codecat)（仓库已删除）
- [IncreLux - 发现linux内核UBI(Use Before Initialization)漏洞](https://github.com/seclab-ucr/IncreLux)（停更 2022-04）
- [tabby - java静态代码分析工具](https://github.com/tabby-sec/tabby)
- [mate - 根据c/c++程序代码属性图发现漏洞](https://github.com/GaloisInc/MATE)（停更 2022-10）
- [grepmarx - 多语言源码静态分析工具](https://github.com/Orange-Cyberdefense/grepmarx)
- [pycg - python函数调用图](https://github.com/vitsalis/PyCG)（已归档 2023-11）
- [AWS 出的 Rust 位精确模型检查器（CBMC 后端），用来证明 unsafe 块里没有越界、溢出、非法解引用和 panic，覆盖 cargo-fuzz 打不到的路径；候选清单的 Rust 只从二进制侧切入（deepSURF/rustbinsign），源码侧验证工具一个没有](https://github.com/model-checking/kani)
- [govulncheck 的实现仓库，基于调用图可达性判断 Go 项目是否真的调用到了漏洞函数，而不是像普通 SCA 那样只比对依赖版本号，误报量差一个数量级；Go 侧漏洞检测的事实标准](https://github.com/golang/vuln)
- [Semgrep 2024 年底收紧规则许可后，由 Endor Labs 等厂商联合从 OSS 版分叉出的引擎，保持 LGPL 并把此前 Pro 独占的部分能力放回开源，规则语法与 semgrep 兼容，是想规避许可风险时的替代选择。](https://github.com/opengrep/opengrep)
- [Marco Ivaldi 面向 C/C++ 漏洞挖掘写的 Semgrep 规则集，目标不是 CI 里的低误报告警，而是把 memcpy、sprintf、整数运算等可疑模式尽量全捞出来供人工复审，属于典型的 VR 用法。](https://github.com/0xdea/semgrep-rules)
- [同一作者积累的 weggli 查询模式库。weggli 做的是 C/C++ 语法树级搜索，比 grep 准、比 CodeQL 轻，这个仓库把栈溢出、格式化串、越界索引等常见模式写成现成命令行，省去自己拼 pattern。](https://github.com/0xdea/weggli-patterns)
- [Go 写的开源污点分析引擎，走形式化数据流而非 AST 模式匹配，定位是 Semgrep Pro / CodeQL 的可自托管替代；规则可由 LLM 从已知漏洞反推生成，再交给确定性引擎全量扫描，避免每次扫描都烧 token。](https://github.com/seqra/opentaint)
- [把 Joern 的代码属性图包装成 MCP server，让 agent 能直接查调用图、数据流和可达路径，而不是把源码整个塞进上下文；容器化交付，省掉 Joern 自身的 JVM 和环境配置。](https://github.com/Lekssays/codebadger)
- [Joern 之外另一套代码属性图实现，Kotlin 写的库形态而非交互式 shell，支持 C/C++/Java/Go/Python/TypeScript，还能从 LLVM IR 建图，适合嵌进自研分析工具里做跨语言统一表示。](https://github.com/Fraunhofer-AISEC/cpg)
- [Trail of Bits 做的 C/C++ 代码索引器，把 Clang AST、宏展开前后的 token、跨编译单元引用全存进可查询索引，解决大型 C++ 项目里宏和模板导致的跳不进去、引用找不全的问题。](https://github.com/trailofbits/multiplier)

### LLM
- [llm漏洞挖掘近期论文总结](https://blog.wohin.me/posts/recent-llm-for-vuln-detection/)
- [llm for security综述](https://github.com/tmylla/Awesome-LLM4Cybersecurity)
- [DeepAudit - AI代码审计漏洞挖掘工具](https://github.com/lintsinghua/DeepAudit/tree/v3.0.0)
- [用 LLM 沿调用链做 Python 项目的整链路审计（source 到 sink 逐跳补上下文），面向 RCE/SSRF/IDOR/XSS 这类需要跨文件推理的洞，公开报出过多个真实项目 0day；注意最后提交停在 2025-02，属于代表性实现而非活跃项目](https://github.com/protectai/vulnhuntr)
