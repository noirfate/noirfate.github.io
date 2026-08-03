---
title: Useful Git Repository (攻防篇)
layout: post
categories: git
tags: git
date: 2021-04-23 18:00
excerpt: useful git repository (攻防篇)
---

# Useful Git Repository (攻防篇)

> 最后核对：2026-08（本次逐个查证了文中全部 GitHub 仓库的存续状态，已归档、已删除、已改名与停更超三年的均已就地标注）

> 学习记录存档，不定时更新

{:.table-of-content}
* TOC
{:toc}

## 渗透

### 网络扫描工具

- [masscan - 高性能端口扫描工具](https://github.com/robertdavidgraham/masscan)
- [wifite2 - wifi扫描攻击工具](https://github.com/derv82/wifite2)
- [dirmap - web目录扫描工具](https://github.com/H4ckForJob/dirmap)
- [feroxbuster - web文本扫描工具](https://github.com/epi052/feroxbuster)
- [xray - web漏洞扫描工具](https://github.com/chaitin/xray) [破解](https://github.com/TryGOTry/xray_free_crack)（xray_free_crack 停更 2022-05）
- [masscan-nmap - masscan扫描端口并用nmap识别服务](https://github.com/7dog7/masscan_to_nmap)（停更 2022-01）
- [nuclei - 漏洞扫描工具](https://github.com/projectdiscovery/nuclei) [指南](https://blog.projectdiscovery.io/ultimate-nuclei-guide/)
- [tsunami - 漏洞扫描工具](https://github.com/google/tsunami-security-scanner)
- [cotopaxi - iot协议扫描工具](https://github.com/Samsung/cotopaxi)
- [rengine - 网站漏洞扫描工具](https://github.com/yogeshojha/rengine)
- [escapture - 使用ebpf uprobe抓取ssl流量](https://github.com/gojue/ecapture)
- [jfscan - 集成masscan,nmap,nuclei的扫描工具](https://github.com/nullt3r/jfscan)（已归档 2026-02）
- [dirsearch - 发现webserver路径](https://github.com/maurosoria/dirsearch)
- [nuclei模板集合](https://github.com/emadshanab/Nuclei-Templates-Collection)
- [naabu - 网络扫描工具并集成了nmap](https://github.com/projectdiscovery/naabu)
- [ffuf - http fuzzer](https://github.com/ffuf/ffuf) [字典](https://github.com/danielmiessler/SecLists/) [使用](https://codingo.io/tools/ffuf/bounty/2020/09/17/everything-you-need-to-know-about-ffuf.html)
- [nuclei burpsuit插件ui](https://github.com/bit4woo/Fiora)
- [fscan - 网络扫描工具](https://github.com/shadow1ng/fscan)
- [burpgpt - 使用chatgpt检测网络流量](https://github.com/aress31/burpgpt)
- [AutoRecon - 自动网络扫描利用工具](https://github.com/AutoRecon/AutoRecon)
- [scan4all - 集成vscan、nuclei的自动化扫描工具](https://github.com/GhostTroops/scan4all)
- [wordpress nuclei模板](https://github.com/topscoder/nuclei-wordfence-cve)
- [nuclei-plus - java实现的nuclei图形化界面](https://github.com/Yong-An-Dang/nuclei-plus)
- [Scanner-and-Patcher - web漏洞扫描与修复工具](https://github.com/Malwareman007/Scanner-and-Patcher)
- [Burp-GAP - Burp的url路径、参数扫描插件](https://github.com/xnl-h4ck3r/GAP-Burp-Extension)
- [cariddi - 网站敏感信息扫描工具](https://github.com/edoardottt/cariddi)
- [kscan - 快速的网络扫描工具](https://github.com/lcvvvv/kscan)
- [baddns - dns域名劫持扫描工具](https://github.com/blacklanternsecurity/baddns)
- [hexstrike-ai - AI渗透MCP](https://github.com/0x4m4/hexstrike-ai)
- [HTTP 探测工具，批量做存活、状态码、标题、TLS/JARM 指纹、CDN 与技术栈识别，是 subfinder 到 nuclei 之间的标准中间件；索引里已有 naabu、nuclei、katana，唯独这个衔接件缺了](https://github.com/projectdiscovery/httpx)
- [被动子域名枚举的事实标准，聚合几十个数据源并支持自建 API key 配置；和 httpx 一起构成 ProjectDiscovery 流水线的头两步](https://github.com/projectdiscovery/subfinder)
- [YAML 规则驱动的漏洞扫描器，PoC 库偏向国内常见的中间件、OA 与 Java 框架漏洞，规则语法自带表达式引擎和反连（OOB）支持。和 nuclei 定位重叠但规则生态和误报控制更贴近国内攻防演练与甲方自查场景。](https://github.com/zan8in/afrog)
- [Praetorian 开源的服务指纹识别 CLI，支持 TCP/UDP/SCTP 上 170 多种协议和 76 个 HTTP 指纹（含 AI/LLM 推理服务这类新目标），并能直接标出未认证 API、明文协议等配置问题。定位是接在 naabu 这类端口扫描器之后做协议识别，也可作为 Go 库嵌进自动化流水线。](https://github.com/praetorian-inc/nerva)
- [面向红队打点阶段的扫描引擎，强调最小发包与可控启发式：主动加被动指纹识别、自定义正则提取信息、通过 neutron 引擎兼容 nuclei PoC，纯原生 Go 无第三方依赖（连 Windows 2003 上都能跑完整功能）。与面向 SRC 的资产扫描器不同，设计目标是内网低噪声环境下的隐蔽和效率。](https://github.com/chainreactors/gogo)

### 本地扫描工具

- [linenum - 主机敏感文件扫描](https://github.com/rebootuser/LinEnum)
- [roothelper - 提权辅助工具](https://github.com/NullArray/RootHelper)（停更 2021-07）
- [trufflehog - git仓库敏感信息扫描](https://github.com/trufflesecurity/trufflehog)
- [vulmap - 扫描本机漏洞，从vulmon.com上获取漏洞信息](https://github.com/vulmon/Vulmap)（已归档 2024-09）
- [kernelpop - linux&mac内核漏洞扫描利用工具](https://github.com/spencerdodd/kernelpop)（停更 2018-08）
- [mimipenguin - dump linux桌面用户密码](https://github.com/huntergregal/mimipenguin)
- [rpcview - win下查看rpc的工具](https://github.com/silverf0x/RpcView)
- [docker-bech-security - docker安全配置检查，类似CIS Docker Benchmark](https://github.com/docker/docker-bench-security)
- [openssh-seseeion-key-recovery - openssh会话密钥恢复](https://github.com/fox-it/OpenSSH-Session-Key-Recovery)
- [al-khaser - 使用各种病毒技术测试杀毒软件的检测能力](https://github.com/ayoubfaouzi/al-khaser)
- [pspy - 仅用非root权限监控linux进程创建](https://github.com/DominicBreuker/pspy)
- [slither - 智能合约代码安全扫描工具](https://github.com/crytic/slither)
- [snyk - 开源组件漏洞扫描工具](https://github.com/snyk/cli)
- [floss - 恶意软件字符串提取](https://github.com/mandiant/flare-floss)
- [detect-secrets - 扫描文件中的密码](https://github.com/Yelp/detect-secrets)
- [osv供应链漏洞扫描工具](https://github.com/google/osv-scanner)
- [sudo_killer - sudo漏洞扫描](https://github.com/TH3xACE/SUDO_KILLER)
- [敏感信息正则库 - 支持trufflehog和gitleaks](https://github.com/mazen160/secrets-patterns-db) [使用](https://mazinahmed.net/blog/secrets-patterns-db/)
- [SharpWeb - 导出浏览器密码cookie](https://github.com/StarfireLab/SharpWeb)
- [ELFieScanner - 进程内存扫描检测恶意行为](https://github.com/JanielDary/ELFieScanner)

### 远控工具

- [serval - 反弹shell工具](https://github.com/tgadola/serval)（停更 2020-11）
- [salsa-tools - win反弹shell工具](https://github.com/Hackplayers/Salsa-tools)（停更 2020-01）
- [merlin - 跨平台c2工具](https://github.com/Ne0nd0g/merlin)
- [namedpipepth - 利用用户的NTLM-Hash以用户的身份执行命令](https://github.com/S3cur3Th1sSh1t/NamedPipePTH)（停更 2021-05）
- [ligolo - 反向代理内网穿透工具](https://github.com/sysdream/ligolo)（停更 2023-01）
- [reverse-tunnel - 反向代理内网穿透工具](https://github.com/snsinfu/reverse-tunnel)
- [fileless-xec - 无文件执行RAT](https://github.com/ariary/fileless-xec)
- [dns-shell - dns反弹shell工具](https://github.com/Eenki/DNS-Shell-Pro)（仓库已删除）
- [gmailc2 - 利用gmail作为C2](https://github.com/machine1337/gmailc2)
- [google_socks - 利用google drive作为C2](https://github.com/lukebaggett/google_socks)（已归档 2023-08）
- [sshimpanzee - ssh反弹shell](https://github.com/lexfo/sshimpanzee)
- [GCR-Google-Calendar-RAT - 利用google日历做远控通信](https://github.com/MrSaighnal/GCR-Google-Calendar-RAT)
- [reverse_ssh - 基于ssh的远控](https://github.com/NHAS/reverse_ssh)
- [Sukoshi - 利用MQTT协议作C2](https://github.com/shogunlab/Sukoshi)（停更 2022-03）
- [PingRAT - ICMP远控](https://github.com/umutcamliyurt/PingRAT)
- [2024 年 8 月出现的模块化 C2：服务端 Go、GUI 客户端 C++/Qt 三平台可用，监听器与 Agent 都做成插件，自带 AxScript 脚本引擎、BOF 与异步 BOF 支持、Socks 与端口转发、KillDate/WorkingTime 控制。形态最接近 Cobalt Strike 且完全开源，2025 年起已被多个真实攻击团伙使用。](https://github.com/Adaptix-Framework/AdaptixC2)
- [国内 chainreactors 团队 IoM 项目的控制面（server/client/listener 分离），配套 implant 由 Rust 项目 malefic 编译。目标是把 Cobalt Strike 的基础设施能力（多监听器、profile 化构建、MAL 插件生态、自定义 pipeline）在开源框架里补齐，是少数持续迭代的国产新一代 C2。](https://github.com/chainreactors/malice-network)
- [把 Microsoft Teams 聊天当 C2 信道：指令藏在消息的隐藏 span 元素里，执行结果从 Teams 本地日志文件回传，全部流量只发往 teams.microsoft.com。出网限制、域名信誉和 TLS 检查都拦不住，是滥用可信 SaaS 做 C2 这一路的代表实现。](https://github.com/cxnturi0n/convoC2)
- [B/S 架构的 webshell 管理器「游魂」，可同时接管一句话 webshell 和冰蝎 webshell，还能把任意 webshell 包装成蚁剑可连的形式，于是能用蚁剑插件生态去操作冰蝎加密流量。管理端部署在跳板服务器上、本地只开浏览器，规避了管理工具自身被反打的老问题。](https://github.com/Marven11/EtherGhost)
- [ligolo-ng 的多人协作版：拆成 server/client 架构，自动管理 TUN 与路由恢复，支持无限并发中继、目标机 loopback 直连、mTLS 证书体系和带混淆的 agent 动态编译。解决的是团队做内网穿透时每人各起一个 ligolo 实例、路由互相打架的问题。](https://github.com/ttpreport/ligolo-mp)
- [专门收录滥用合法云服务（Teams、Slack、Google Drive、Notion、Telegram 等）做 C2 信道的项目，目前覆盖 53 个被滥用服务、132 个 C2 实现和 529 条检测规则，每条都附网络 IOC 与 APT 实战样本。要查某个可信域名外联是否已有公开利用实现，先翻这里。](https://github.com/lolc2/lolc2.github.io)

### 渗透工具/框架

- [fsociety - 渗透测试框架，包含多种渗透工具](https://github.com/Manisso/fsociety)
- [commando-vm - win渗透虚拟机](https://github.com/mandiant/commando-vm)
- [bloodhound - 域渗透与攻击路径分析，现役版本为 SpecterOps 维护的 CE，已支持 Azure/Entra ID](https://github.com/SpecterOps/BloodHound) [旧版已改名为 BloodHound-Legacy](https://github.com/SpecterOps/BloodHound-Legacy)
- [autobloody - 根据bloodhound发现的路径自动利用](https://github.com/CravateRouge/autobloody)
- [monkey - 扫描渗透框架](https://github.com/guardicore/monkey)
- [nullsecurity的渗透工具集](https://github.com/nullsecuritynet/tools)
- [metasploit - 渗透框架](https://github.com/rapid7/metasploit-framework)
- [linux-exploit-suggester - linux漏洞利用工具](https://github.com/jondonas/linux-exploit-suggester-2)（停更 2023-01）
- [hadoop-attack-library - hadoop渗透工具](https://github.com/wavestone-cdt/hadoop-attack-library)（停更 2021-09）
- [红队工具集](https://github.com/infosecn1nja/Red-Teaming-Toolkit)
- [winpwn - 基于powershell的win渗透工具](https://github.com/S3cur3Th1sSh1t/WinPwn)
- [springbootvulexploit - sprintboot框架渗透](https://github.com/LandGrey/SpringBootVulExploit)（停更 2021-03）
- [jmet - java jms渗透工具](https://github.com/matthiaskaiser/jmet)（已归档 2026-03）
- [mjet - java jmxrmi利用工具](https://github.com/mogwailabs/mjet)（已归档 2023-03）
- [discover - 基于bash的渗透框架](https://github.com/leebaird/discover)
- [mimikatz - win渗透工具](https://github.com/gentilkiwi/mimikatz)
- [marshalsec - java远程利用工具，如jndi](https://github.com/mbechler/marshalsec)
- [kubesploit - k8s渗透工具](https://github.com/cyberark/kubesploit)
- [dwn - docker渗透工具集](https://github.com/sensepost/dwn)（停更 2021-06）
- [hopla - burpsuite补全插件](https://github.com/synacktiv/HopLa)
- [java rmi利用工具](https://github.com/qtc-de/remote-method-guesser)
- [Nebula - 公有云渗透框架](https://github.com/gl4ssesbo1/Nebula)
- [faraday - 集成式渗透框架](https://github.com/infobyte/faraday)
- [yakit - 网络安全单兵工具](https://github.com/yaklang/yakit)
- [hetty - burpsuit开源替代](https://github.com/dstotijn/hetty)
- [jsf - jenkins渗透框架](https://github.com/Accenture/jenkins-attack-framework)
- [shennina - 利用AI进行自动化渗透](https://github.com/mazen160/shennina)（停更 2022-11）
- [PentestGPT - 利用chatgpt指导渗透](https://github.com/GreyDGL/PentestGPT/)
- [承影 - 一款安全工具箱,集成了目录扫描、JWT、Swagger 测试、编/解码、轻量级 BurpSuite、杀软辅助功能](https://github.com/yhy0/ChYing)
- [Periscope - C2平台](https://github.com/malcomvetter/Periscope)（仓库已删除）
- [curlshell - 利用curl反弹shell](https://github.com/SkyperTHC/curlshell)
- [cspm-gpt - 云上智能安全分析工具](https://github.com/samvas-codes/cspm-gpt/tree/main)
- [sliver - redteam framework](https://github.com/BishopFox/sliver)
- [hackingBuddyGPT - 渗透LLM](https://github.com/ipa-lab/hackingBuddyGPT/) [paper](https://arxiv.org/pdf/2310.11409.pdf)
- [SaaS app ATT&CK](https://github.com/pushsecurity/browser-identity-attacks-matrix)
- [cai - 网络安全AI框架](https://github.com/aliasrobotics/cai)
- [开源 AI 渗透 agent：在沙箱里自己起工具、写并执行 PoC 做动态验证再报结论，避免纯静态推理的幻觉；2025 年后 star 增长最猛的攻击侧 AI 项目，和候选清单里偏工具编排的 hexstrike-ai、CAI 是不同路线](https://github.com/usestrix/strix)
- [LLMNR/NBT-NS/mDNS 投毒配合伪造 SMB/HTTP/LDAP/MSSQL 服务抓 NetNTLM 哈希，也可做中继链路的前置；内网打点二十年不变的起手式，候选清单里 NetExec、Certipy 都在，它却漏了](https://github.com/lgandx/Responder)
- [John the Ripper jumbo 版，支持数百种哈希与加密格式（KeePass、Kerberos 票据、各类文档与密钥库），CPU 侧格式覆盖比 hashcat 广，两者互补；索引里只有 hashcat](https://github.com/openwall/john)
- [把 .NET 程序集、PE、DLL、VBS/JS 转成位置无关 shellcode 并可加密压缩，是绝大多数 C2 与加载器项目的载荷生成底座；候选清单收了 AdaptixC2、LitterBox，这一层反而缺](https://github.com/TheWover/donut)
- [按 ATT&CK 技术逐条组织的原子测试用例（YAML 加可直接执行的命令），配 Invoke-AtomicRedTeam 一键触发再看告警有没有出；候选清单里 stratus-red-team 是云版本，主机与域侧对应的这套没有](https://github.com/redcanaryco/atomic-red-team)
- [CrackMapExec 停更后由社区接手重写的版本，把 SMB/LDAP/WinRM/MSSQL/RDP/SSH/FTP/NFS/VNC 等协议的批量凭据校验、密码喷洒和后渗透模块收进同一个命令行，模块体系与 BloodHound、Kerberos 的集成一直在更新，目前是内网横向的默认起手工具。](https://github.com/Pennyw0rth/NetExec)
- [用一个 bash 脚本把 impacket、certipy、bloodhound、netexec 等几十个 AD 工具串成固定流程：匿名枚举、密码喷洒、Kerberoast、ADCS 与委派检查依次跑完并归档结果。价值不在于新手法，而在于从 Linux 攻击机做 AD 初期侦察时不用逐个记参数。](https://github.com/lefayjey/linWinPwn)
- [SpecterOps 出品的后渗透战利品处理流水线：把 dump 下来的文件、注册表配置单元、内存镜像丢进去，自动做类型识别、密钥与凭据提取、Yara 匹配和全文索引再统一检索。解决的是采集工具只管拿、拿回来堆在磁盘上没人分析的问题。](https://github.com/SpecterOps/Nemesis)
- [AD 证书服务（ADCS）攻击的事实标准工具，覆盖 ESC1 到 ESC16 全部已公开的证书模板与 CA 配置滥用路径，可直接申请伪造证书并做 UnPAC-the-hash 与影子凭据。2024-2025 年新披露的 ESC13/14/15/16 基本都是先在这里落地实现。](https://github.com/ly4k/Certipy)

### 持久化工具

- [reptile - 基于linux内核模块的rootkit](https://github.com/f0rb1dd3n/Reptile)（仓库已删除）
- [rootkits集合](https://github.com/skyw4tch3r/RootKits-List-Download)
- [rootkit培训](https://github.com/NoviceLive/research-rootkit)（停更 2021-12）
- [brootkit - 使用bash实现的rootkit工具](https://github.com/cloudsec/brootkit)（停更 2017-09）
- [免杀webshell](https://github.com/LandGrey/webshell-detect-bypass)（停更 2020-11）
- [Diamorphine - 基于linux内核模块的rootkit](https://github.com/m0nad/Diamorphine)
- [pe_to_shellcode - 把pe文件变成shellcode](https://github.com/hasherezade/pe_to_shellcode)
- [memit - run elf from memory](https://github.com/liamg/memit)（停更 2023-04）
- [mimic - 通过重命名进程进行隐藏](https://github.com/emptymonkey/mimic)
- [TripleCross - ebpf rootkit](https://github.com/h3xduck/TripleCross)
- [pamspy - 利用uprobe hook pam获取密码](https://github.com/citronneur/pamspy)
- [reveng_rtkit - linux 5.11 rootkit](https://github.com/reveng007/reveng_rtkit) [介绍](https://reveng007.github.io/blog/2022/03/08/reveng_rkit_detailed.html)
- [go-memexec - run binary in memory](https://github.com/amenzhinsky/go-memexec)（停更 2023-03）
- [Freeze - 绕过edr执行shellcode](https://github.com/optiv/Freeze)（已归档 2023-08）
- [run embedded elf from memory](https://github.com/AXDOOMER/run-embedded-elf-from-memory)（停更 2019-04）
- [ulexecve - 无需执行exec系统调用执行ELF](https://github.com/anvilsecure/ulexecve)
- [MemoryModule - 在内存中加载或向进程注入DLL](https://github.com/YuriSizuku/win-MemoryModule)
- [laZzzy - win shellcode loader](https://github.com/capt-meelo/laZzzy)（停更 2023-01）
- [Nidhogg - win rootkit](https://github.com/Idov31/Nidhogg)
- [BlackLotus - win UEFI bootkit](https://github.com/ldpreload/BlackLotus/tree/main)
- [自动生成指定binary的无文件执行脚本](https://github.com/nnsee/fileless-elf-exec) [参考PyLoose](https://www.wiz.io/blog/pyloose-first-python-based-fileless-attack-on-cloud-workloads)
- [Forensia - win痕迹清除](https://github.com/PaulNorman01/Forensia)（停更 2023-06）
- [PythonMemoryModule - 内存加载/运行DLL或EXE](https://github.com/naksyn/PythonMemoryModule)
- [nysm - 隐藏ebpf,sockets,pid等](https://github.com/eeriedusk/nysm)
- [elf - 不依赖libc的elf loader](https://github.com/MikhailProg/elf/)
- [把 Linux 持久化手法做成可执行清单：at/cron、authorized_keys、UID 0 后门用户、init.d 与 rc.local、systemd、PAM、LD_PRELOAD、capabilities、内核模块等几十种各封成独立模块，可带参数逐个部署再清理。作者是 Elastic 的检测工程师，同步写了配套检测规则，很适合验证 EDR 覆盖率。](https://github.com/Aegrah/PANIX)
- [io_uring rootkit 的 PoC：读写文件、创建符号链接、网络回连全部通过 io_uring 提交，攻击相关的系统调用一个都不走，因此对只挂钩 syscall 的 Linux EDR 和容器安全产品（包括基于 eBPF 的 Falco）完全隐形。这个演示直接推动了 2025 年一批厂商补 io_uring 监控。](https://github.com/armosec/curing)

### OSINT(开源情报)工具

- [cve-search - cve数据库](https://github.com/cve-search/cve-search)
- [vulncode-db - cve数据库](https://github.com/google/vulncode-db)（已归档 2023-03）
- [hackertarget - ip/域名信息收集工具](https://github.com/abaykan/53R3N17Y)
- [findsploit - 利用查找脚本](https://github.com/1N3/Findsploit)（停更 2021-09）
- [google-hacking-database - 使用google搜索脆弱服务的技巧](https://www.exploit-db.com/google-hacking-database)
- [数据泄露、供应链攻击事件整理](https://github.com/ffffffff0x/Dork-Admin)（已归档 2022-05）
- [opencve - cve订阅预警工具](https://github.com/opencve/opencve)
- [threatingestor - 情报收集工具](https://github.com/pedramamini/ThreatIngestor)
- [photon - 爬虫工具](https://github.com/s0md3v/Photon)
- [linux kernel cve列表](https://github.com/nluedtke/linux_kernel_cves) [网站](https://linuxkernelcves.com/cves)（已归档 2024-05）
- [cve-pylib - 从redhat数据库中获取cve信息](https://github.com/RedHatProductSecurity/rhsecapi)（停更 2022-05）
- [每日安全信息](https://github.com/xqx12/daily-info)
- [BugBountyScanner - 子域名、服务扫描](https://github.com/chvancooten/BugBountyScanner)
- [开源情报工具收集汇总](https://dhiyaneshgeek.github.io/red/teaming/2022/04/28/reconnaissance-red-teaming/)
- [osint框架](https://osintframework.com/)
- [安全rss](https://github.com/brant-ruan/infosec-feeds)（停更 2022-05）
- [从git commit信息中发现隐藏漏洞](https://github.com/cve-search/git-vuln-finder)
- [dnsReaper - 子域名接管工具](https://github.com/punk-security/dnsReaper)
- [leakix - 数据泄露查询](https://leakix.net/)
- [breached - 数据泄露市场](https://breached.to/)
- [cracking - 数据泄露论坛](https://cracking.org/forums/databases.31)
- [nali - 离线ip地址地理信息查询工具](https://github.com/zu1k/nali)
- [天际友盟威胁情报资讯](https://redqueen.tj-un.com/AllInfoIntel.html)
- [中文安全RSS](https://github.com/zhengjim/Chinese-Security-RSS)
- [hacker search engines](https://github.com/edoardottt/awesome-hacker-search-engines)
- [git-hound - github敏感信息收集工具](https://github.com/tillson/git-hound)
- [中文ATT&CK矩阵](https://www.ddosi.org/att/)
- [安全相关情报集合](https://github.com/euphrat1ca/Security-List)
- [hackdig安全信息流](http://www.hackdig.com/)
- [f5.pm安全信息流](http://f5.pm/)
- [oss fuzz vulns](https://github.com/google/oss-fuzz-vulns)
- [hackernews - 安全快讯](https://hackernews.cc/)
- [dayzerosec - 安全资讯](https://dayzerosec.com)
- [osv - 开源软件漏洞库](https://osv.dev/)
- [漏洞信息搜索](https://sca.analysiscenter.veracode.com/vulnerability-database/search)
- [漏洞利用搜索](https://sploitus.com/)
- [云服务商漏洞搜索引擎](https://www.cloudvulndb.org/results?q=)
- [reconftw - 域名漏洞自动收集扫描工具](https://github.com/six2dez/reconftw)
- [数据泄露分析报告](https://github.com/BushidoUK/Breach-Report-Collection)
- [uncover-turbo - 利用chatgpt生成fofa等网络空间测绘的查询语句](https://github.com/zt2/uncover-turbo)
- [cisa公布的已知被利用漏洞列表](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [centos软件补丁](https://gitlab.com/redhat/centos-stream/rpms)
- [网络安全GPTs](https://github.com/fr0gger/Awesome-GPT-Agents)
- [网络安全类公众号](https://github.com/DropsOfZut/awesome-security-weixin-official-accounts)
- [在pypi仓库中搜索aws凭证](https://github.com/pypi-data/pypi-aws-secrets/) [文章](https://tomforb.es/blog/aws-keys-on-pypi/)（仓库已删除）
- [wiz云威胁情报](https://threats.wiz.io/all-incidents)
- [gsd漏洞库](https://github.com/cloudsecurityalliance/gsd-database/)（已归档 2025-03）
- [puncia - 漏洞利用搜索工具](https://github.com/ARPSyndicate/puncia) [API](https://api.exploit.observer/?keyword=CVE-2024-21626)
- [vulnrichment - cisa漏洞补完](https://github.com/cisagov/vulnrichment)
- [每日安全资讯](https://github.com/Vu1nT0tal/yarb/blob/main/today.md)
- [源码搜索](https://sourcegraph.com/search)
- [snyk漏洞信息检索](https://security.snyk.io/vuln)
- [玄武每日安全资讯](https://sectoday.tencent.com/)
- [漏洞库vulert](https://vulert.com/vuln-db/) [例如：语言和github地址中的/改为-](https://vulert.com/vuln-db/go/github-com-prometheus-prometheus)
- [年度安全风险总结报告合集](https://github.com/jacobdjwilson/awesome-annual-security-reports)
- [osinter - 威胁情报平台](https://github.com/OSINTer-Platform/OSINTer) [ppt](https://sansorg.egnyte.com/dl/qa34El7va9)
- [govulncheck - go官方漏洞检测工具](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck)
- [供应链组件版本依赖查询](https://socket.dev/)
- [递归式资产测绘框架：子域名枚举、端口/Web 探测、云资产、邮箱与凭据泄露等 100+ 模块串成自动喂料的递归链（一个模块的输出直接触发下一轮扫描），比 amass/subfinder 这类单点工具覆盖面宽，一条命令铺开整个攻击面](https://github.com/blacklanternsecurity/bbot)
- [ProjectDiscovery 的漏洞检索 CLI（前身 cvemap）：把 CVE 与 CISA KEV、EPSS 分值、是否有公开 PoC、是否有 nuclei 模板等标记合到一张表，可用 is_kev:true && epss_score:>0.8 这类表达式筛出真正该先修的洞](https://github.com/projectdiscovery/vulnx)
- [CIRCL 做的多源漏洞聚合服务：不只收 CVE，还并入 GHSA、PySec、CSAF 等各家编号并做交叉关联，同时支持提交 sighting（在野观测记录），补上 CVE 编号体系覆盖不到的部分](https://github.com/vulnerability-lookup/vulnerability-lookup)
- [只用 GitHub 公开 REST API 对组织/仓库/账号做取证：找出被强推覆盖但仍可取回的 commit、fork 中泄露的密钥、贡献者可疑时间线与伪造的 GPG 签名身份，做供应链尽调而不是代码扫描](https://github.com/kulkansecurity/gitxray)
- [国内企业信息一键聚合：从各企业信息 API 拉控股关系、ICP 备案、APP、小程序、公众号并导出，解决国内做资产归属时最费手的那一段，已支持 MCP 接入 AI 客户端](https://github.com/wgpsec/ENScan_GO)
- [runZero 在 DEF CON 32(2024) 放出的 SSH 专项探测工具：针对 SSH 实现层的非常规状态（认证前可用的 channel、可跳过认证的服务端、暴露的 agent 转发）做主动测试，普通端口扫描只能看 banner，它能测出实现缺陷](https://github.com/runZeroInc/sshamble)
- [以 STIX 2.1 为原生数据模型的威胁情报平台，情报按知识图谱存储（组织—工具—漏洞—战术互相关联）；与 MISP 偏 IOC 分发的定位不同，更适合长期威胁建模与溯源，connector 生态可对接 MISP/MITRE/各家商业源](https://github.com/OpenCTI-Platform/opencti)
- [IOC 富化的编排层：给一个域名/IP/哈希/文件，并发调度 200+ 分析器（沙箱、信誉库、静态分析、YARA）并把结果归一化输出，省掉人工在各家网站之间来回查](https://github.com/intelowlproject/IntelOwl)
- [2024 年起步的开源 SOAR：用 YAML 定义响应剧本（告警富化、封禁、取证采集），定位是 Tines/Splunk SOAR 的开源替代，比 Shuffle 更偏工程化的工作流引擎](https://github.com/TracecatHQ/tracecat)

### APT情报
- [奇安信APT组织情报](https://ti.qianxin.com/apt/?type=map) [红雨滴](https://github.com/RedDrip7/APT_Digital_Weapon)
- [APT攻击事件信息流](https://www.vx-underground.org/malware.html)
- [APT报告合集](https://github.com/blackorbird/APT_REPORT) [合集1](https://github.com/aptnotes/data)
- [APT事件合集](https://github.com/CyberMonitor/APT_CyberCriminal_Campagin_Collections)
- [APT样本](https://github.com/vxunderground/MalwareSourceCode) [样本1](https://github.com/cyber-research/APTMalware) [样本2](https://bazaar.abuse.ch/browse)（APTMalware 停更 2022-11）
- [APT组织开源列表](https://docs.google.com/spreadsheets/d/1H9_xaxQHpWaa4O_Son4Gx0YOIzlcBWMsdvePFX68EKU/edit#gid=1864660085)
- [微软APT响应报告](https://www.microsoft.com/en-us/security/blog/author/microsoft-security-threat-intelligence/)
- [利用AI提取报告中的TTP](https://github.com/Qihoo360/Luwak) [文章](https://blog.nsfocus.net/chatgptattck/) [tram](https://github.com/center-for-threat-informed-defense/tram/) [rcATT](https://github.com/vlegoy/rcATT) [MitreMap](https://github.com/Azure/Azure-Sentinel-Notebooks/tree/master/mitremap-notebook)（Luwak 停更 2023-07）
- [checkpoint发布的每周威胁报告](https://research.checkpoint.com/intelligence-reports/)
- [cisa dev - 在野漏洞利用列表](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [按勒索团伙逐个列出其实际用过的合法工具与开源工具（RMM、隧道、凭据窃取、数据外带），并给出对应检测与封禁建议，比泛泛的 TTP 报告更直接能落到黑白名单上](https://github.com/BushidoUK/Ransomware-Tool-Matrix)
- [持续抓取上百个勒索团伙的暗网泄露站，把受害者公告、时间线、被点名企业整理成可查询数据集与 API，用于判断某行业或某供应商是否已被点名](https://github.com/JMousqueton/ransomware.live)
- [威胁组织、恶意软件家族、勒索团伙的命名对照库：把各厂商给同一主体起的不同代号（APT41 / Barium / Wicked Panda）聚成一个 cluster，读多家报告时用来对齐主体](https://github.com/MISP/misp-galaxy)

### 云原生渗透工具

- [trivy - 容器镜像漏洞扫描工具](https://github.com/aquasecurity/trivy)
- [kube-hunter - k8s弱点扫描](https://github.com/aquasecurity/kube-hunter)
- [cloudgoat - aws渗透工具](https://github.com/RhinoSecurityLabs/cloudgoat)
- [ScoutSuite - 云安全审计工具，支持亚马逊、微软、谷歌、阿里](https://github.com/nccgroup/ScoutSuite)
- [云安全工具集](https://cloudberry.engineering/tool/)
- [cdk - docker&k8s利用工具](https://github.com/cdk-team/CDK)
- [s3-account-search - 通过可访问的s3桶暴力破解出aws账户id](https://github.com/WeAreCloudar/s3-account-search)
- [ccat - 各大云服务厂商容器渗透工具](https://github.com/RhinoSecurityLabs/ccat)（停更 2019-11）
- [kubstriker - k8s安全扫描工具](https://github.com/vchinnipilli/kubestriker)
- [whaler - 从docker镜像推导出dockerfile](https://github.com/P3GLEG/Whaler)
- [dive - docker镜像分析工具](https://github.com/wagoodman/dive) [docker镜像分析](https://theartofmachinery.com/2021/03/18/reverse_engineering_a_docker_image.html)
- [kubescape - k8s安全扫描基于nsa最佳实践](https://github.com/kubescape/kubescape)
- [pacu - awk后渗透工具](https://github.com/RhinoSecurityLabs/pacu)
- [Nebula - 云后渗透工具框架](https://github.com/gl4ssesbo1/Nebula)
- [aws IAM提权漏洞利用靶场](https://github.com/BishopFox/iam-vulnerable)
- [PMapper - aws IAM权限风险排查](https://github.com/nccgroup/PMapper)
- [whoc - 在容器中偷取主机runc的镜像](https://github.com/twistlock/whoc)（停更 2022-10）
- [nsenter to container](https://github.com/jpetazzo/nsenter)（已归档 2020-05）
- [从容器内落脚点出发的 Kubernetes 渗透工具：枚举挂载的 ServiceAccount 令牌与云元数据、试各种 pod 逃逸与特权挂载、切换身份直接调 kubelet 和 API Server；候选清单的 KubeHound、k8spider 解决的是测绘，实际动手这一段缺工具](https://github.com/inguardians/peirates)
- [拿到一组云凭据后回答「我现在到底能干什么」：批量枚举 AWS/Azure/GCP 的实例、存储、密钥、角色与权限，输出可直接复制粘贴的后续命令和攻击面清单。定位是渗透测试期间的态势感知，而不是给防守方看的合规基线扫描。](https://github.com/BishopFox/cloudfox)
- [云上攻击技术的模拟器，按 MITRE ATT&CK 云矩阵实现了上百个可一键 detonate 的技术（AWS、Azure、GCP、Kubernetes、EKS），自带前置资源创建与事后清理。用途是验证云审计日志和检测规则对某个具体 TTP 是否真的告警，已成为紫队做云检测验证的默认工具。](https://github.com/DataDog/stratus-red-team)
- [GCP 与 Google Workspace 的渗透框架，枚举各服务资源后把权限关系导入图数据库分析提权路径，并支持数据下载。AWS 有 Pacu、Azure 有 ROADtools 的时候 GCP 侧长期缺一个成体系的攻击框架，这是补位的那个。](https://github.com/NetSPI/gcpwn)
- [拿到 Azure/Entra、GCP 或 AWS 的某个身份后，只读地枚举它实际拥有的全部权限（各云用不同的枚举技巧），再对照 HackTricks Cloud 的权限目录标出哪些可用于提权或读敏感数据，按 critical/high/medium/low 分级。省掉手工比对几千条 IAM 动作。](https://github.com/peass-ng/CloudPEASS)
- [在只有一个普通 Pod、没有任何 RBAC 权限的前提下，靠遍历集群 DNS 的 SRV 与 PTR 记录把全集群的 Service 及其暴露端口摸出来。解决的是拿不到 API Server 访问权时集群内测绘无从下手的问题，思路来自 k8slanparty 的 dnscan 挑战。](https://github.com/Esonhugh/k8spider)
- [GitHub Actions 攻击面的扫描与利用工具：静态分析找 Pwn Request、表达式注入、TOCTOU 和 self-hosted runner 接管，能跨仓库追踪可复用 workflow 和 composite action，单个 PAT 一两小时可扫三四万仓库，并实现了 Runner-on-Runner 的实际接管手法。](https://github.com/AdnaneKhan/gato-x)

### 其他

- [渗透工具收集](https://github.com/dloss/python-pentest-tools)
- [kali常用命令](https://github.com/NoorQureshi/kali-linux-cheatsheet)
- [payloadallthethings - 渗透工具、漏洞利用集合](https://github.com/swisskyrepo/PayloadsAllTheThings)
- [evilginx2 - 钓鱼工具](https://github.com/kgretzky/evilginx2)
- [leprechaun - netstat图像化工具](https://github.com/vonahisec/leprechaun)（停更 2021-10）
- [car hacking tools](https://github.com/jgamblin/CarHackingTools)（已归档 2023-08）
- [trape - 钓鱼社工工具](https://github.com/jofpin/trape)
- [blind-bash - bash脚本混淆工具](https://github.com/Nullbyte0x/Blind-Bash)（已归档 2025-03）
- [octopus - 区块链合约分析工具](https://github.com/FuzzingLabs/octopus)（已归档 2024-03）
- [pcileech - 内存dump工具](https://github.com/ufrisk/pcileech)
- [vmx-overloader - 利用vmware漏洞为win虚机内核加载无签名内核模块](https://github.com/ivildeed/vmw_vmx_overloader)（停更 2017-04）
- [vulhub - 漏洞靶场](https://github.com/vulhub/vulhub)
- [pwin - 逃逸pin沙箱](https://github.com/zhechkoz/PwIN)（停更 2018-09）
- [kdu - win内核驱动工具](https://github.com/hfiref0x/KDU)
- [hashcat - hash破解工具](https://github.com/hashcat/hashcat) [主页](https://hashcat.net/hashcat/)
- [数据库相关渗透利用方法](https://github.com/nixawk/pentest-wiki/tree/master/2.Vulnerability-Assessment/Database-Assessment)
- [BruteShark - 网络流量分析工具，可提权凭证、文件等](https://github.com/odedshimon/BruteShark)（停更 2023-04）
- [针对不同代理解析特性进行的攻击](https://github.com/GrrrDog/weird_proxies)
- [domain borrow](https://xlab.tencent.com/cn/2021/05/14/domain-borrowing/)
- [L0phtCrack密码爆破工具](https://gitlab.com/l0phtcrack/l0phtcrack)
- [hydra密码爆破工具](https://github.com/vanhauser-thc/thc-hydra)
- [hacktricks - 渗透技巧合集](https://github.com/HackTricks-wiki/hacktricks)
- [ADenum - 域用户枚举](https://github.com/SecuProject/ADenum)（停更 2023-07）
- [log4j burp扫描插件](https://github.com/pochubs/Log4j2Scan-1)（停更 2021-12）
- [jndi扫描工具](https://github.com/EmYiQing/JNDIScan)（仓库已删除）
- [缓存投毒漏洞挖掘介绍](https://youst.in/posts/cache-key-normalization-denial-of-service/) [Part2](https://youst.in/posts/cache-poisoning-at-scale/)
- [蓝牙BLE协议抓包篡改工具](https://github.com/virtualabs/btlejack)
- [使用ssrf漏洞攻击java rmi](https://blog.tneitzel.eu/posts/01-attacking-java-rmi-via-ssrf/)
- [jenkins密码破解工具](https://github.com/rabbitmask/Jenkins_Credentials_Crack)（停更 2020-09）
- [恶意mysql server](https://github.com/rmb122/rogue_mysql_server) [高级版](https://github.com/4ra1n/mysql-fake-server)（rogue_mysql_server 停更 2022-12；mysql-fake-server 已归档 2025-03）
- [Linux内核保护机制绕过](https://mp.weixin.qq.com/s/gSTbXW6M72QYtVPoZswhyw)
- [各种语言反弹shell生成器](https://github.com/0dayCTF/reverse-shell-generator) [网站](https://www.revshells.com/)
- [Awesome-Redteam](https://github.com/Threekiii/Awesome-Redteam)
- [CyberChef - 编解码、加解密工具](https://github.com/gchq/CyberChef) [在线](https://gchq.github.io/CyberChef)
- [MSSQL 渗透指南](https://github.com/Ignitetechnologies/MSSQL-Pentest-Cheatsheet)
- [Groovy注入](https://xz.aliyun.com/t/8231)
- [url path parser漏洞](https://i.blackhat.com/us-18/Wed-August-8/us-18-Orange-Tsai-Breaking-Parser-Logic-Take-Your-Path-Normalization-Off-And-Pop-0days-Out-2.pdf)
- [GTFOBins - 可用于提权的命令](https://gtfobins.github.io/)
- [Browser-Powered Desync Attacks: A New Frontier in HTTP Request Smuggling](https://portswigger.net/research/browser-powered-desync-attacks)
- [红队渗透日记](https://github.com/ihebski/A-Red-Teamer-diaries)
- [python安全](https://github.com/bit4woo/python_sec)（停更 2020-08）
- [以太坊合约安全实验环境](https://capturetheether.com/)
- [springboot actuator heapdump解析工具](https://github.com/wyzxxz/heapdump_tool)
- [使用h2c协议绕过ACL](https://github.com/BishopFox/h2csmuggler)（停更 2022-05）
- [tty2web - 把终端映射到网页上，支持反代](https://github.com/kost/tty2web)
- [curl上传文件指定包含..的文件名](http://blog.nsfocus.net/curl/)
- [DDOS工具](https://github.com/MatrixTM/MHDDoS)
- [jwt利用工具](https://github.com/ticarpi/jwt_tool)
- [redteam tools合集](https://github.com/A-poc/RedTeam-Tools)
- [jar-analyzer - jar包分析工具](https://github.com/jar-analyzer/jar-analyzer-v1-gui)（已归档 2023-11）
- [hackEmbedded - 生成多种嵌入式设备处理器架构的payload](https://github.com/doudoudedi/hackEmbedded)（已归档 2026-07）
- [evilclippy - vba宏脚本混淆](https://github.com/outflanknl/EvilClippy)
- [checkhooks-n-load - 动态绕过杀软检测](https://github.com/reveng007/CheckHooks-n-load)（仓库已删除）
- [mqtt-pwn - mqtt攻击工具](https://github.com/akamai-threat-research/mqtt-pwn)
- [APTRS - 渗透测试报告系统](https://github.com/APTRS/APTRS)
- [attack-flow - 使用TTP绘制攻击流程](https://github.com/center-for-threat-informed-defense/attack-flow)
- [patchelf - 修改elf文件的动态链接库配置](https://github.com/NixOS/patchelf)
- [databasetools - 数据库利用工具](https://github.com/Hel10-Web/Databasetools)
- [drawio威胁建模图库](https://github.com/michenriksen/drawio-threatmodeling) [文章](https://michenriksen.com/blog/drawio-for-threat-modeling/)（停更 2020-11）
- [python代码混淆](https://github.com/billythegoat356/Hyperion)
- [安全攻防工具合集](https://github.com/guchangan1/All-Defense-Tool)
- [TTPForge - ttp模拟工具](https://github.com/facebookincubator/TTPForge)
- [520apkhook - 重新打包app并植入后门](https://github.com/ba0gu0/520apkhook)
- [pwntools - ctf利用工具箱](https://github.com/Gallopsled/pwntools) [教程](https://github.com/Gallopsled/pwntools-tutorial)
- [pmdump - dump linux进程堆内存](https://github.com/friendlyJLee/pmdump/)（停更 2018-05）
- [TransferAttack - 对抗样本迁移学习攻击](https://github.com/Trustworthy-AI-Group/TransferAttack)
- [counterfit - 机器学习自动化攻击框架](https://github.com/Azure/counterfit)
- [使用ART进行对抗样本攻击](https://www.cnblogs.com/bonelee/p/17797484.html)
- [安全会议合集](https://github.com/cryptax/confsec)
- [静态工具static binary](https://serverless.industries/2023/07/02/static-binaries.en.html)
- [将网络流量还原成openapi接口文档](https://github.com/alufers/mitmproxy2swagger)
- [年度安全报告](https://github.com/jacobdjwilson/awesome-annual-security-reports)
- [NVIDIA 维护的 LLM 漏洞扫描器，内置几十类探针（提示注入、越狱、训练数据泄露、编码绕过、有害内容、包幻觉）与自动判定器，可直接对接自建模型端点；LLM 侧扫描的事实标准，索引里目前没有任何一款](https://github.com/NVIDIA/garak)
- [LLM 应用的评测与红队框架，能对 RAG 与 agent 自动生成对抗用例并回归跑分，把一次性越狱尝试变成可持续的测试集；和 garak 的探针库互补，一个偏扫描一个偏评测流水线](https://github.com/promptfoo/promptfoo)
- [可编程的 TLS 拦截代理，mitmdump 无界面跑、mitmweb 看流量、Python 插件改写请求响应；分析移动 App 与私有 API 时的默认抓包工具，索引里只收了它的衍生项目 mitmproxy2swagger](https://github.com/mitmproxy/mitmproxy)

## POC

### 合集

- [渗透漏洞利用收集](https://github.com/Mr-xn/Penetration_Testing_POC)
- [github上的poc收集](https://github.com/nomi-sec/PoC-in-GitHub)
- [exploitdb](https://github.com/offensive-security/exploitdb)（已归档 2022-11）
- [cve poc列表](https://github.com/qazbnm456/awesome-cve-poc)（停更 2022-01）
- [web poc列表](https://github.com/EdgeSecurityTeam/Vulnerability)（仓库已删除）
- [sploitus - exploit搜索引擎](https://sploitus.com/)
- [区块链poc列表](https://github.com/Rivaill/CryptoVulhub)（停更 2022-04）
- [win内核漏洞集合](https://github.com/Ascotbe/Kernelhub)（停更 2023-02）
- [cve poc自动收集workflow(trickest)](https://github.com/trickest/cve)
- [各类POC合集](https://github.com/Threekiii/Awesome-POC)
- [Win提权POC合集](https://github.com/ycdxsb/WindowsPrivilegeEscalation)
- [年度TOP30合集](https://github.com/GhostTroops/TOP)
- [google研究POC](https://github.com/google/security-research)
- [TOP50 RCE漏洞](https://redteamrecipe.com/top-50-vulnerabilities-rce/)
- [Poc-Monitor - 持续更新github上的poc](https://github.com/sari3l/Poc-Monitor)
- [puncia - 漏洞利用搜索工具](https://github.com/ARPSyndicate/puncia)
- [cvereports - CVE分析报告](https://cvereports.com/)
- [cvemapping - CVE POC自动收集](https://github.com/rix4uni/cvemapping)
- [SOC 检测用的黑名单素材库：可疑命名管道、可疑 Windows 服务名与计划任务名、可疑 UA、可疑证书签名者、可疑 ASN/TLD/USB ID 等几十份自动更新的 CSV，可直接塞进 SIEM 做匹配](https://github.com/mthcht/awesome-lists)
- [把主流 EDR（Defender、CrowdStrike、SentinelOne、Elastic、Sysmon 等）的逐项遥测能力做成对照表：哪家采不采命名管道创建、驱动加载、WMI 事件，选型和评估检测盲区时用](https://github.com/tsale/EDR-Telemetry)

### win

- [CVE-2020-0796 - smbghost - win下smb协议漏洞](https://github.com/jamf/CVE-2020-0796-RCE-POC)（已归档 2023-05）
- [win下符号链接测试工具](https://github.com/googleprojectzero/symboliclink-testing-tools)（已归档 2024-02）
- [CVE-2020-0683 - wmi提权](https://github.com/padovah4ck/CVE-2020-0683)（停更 2021-12）
- [CVE-2019-0708 - bluekeep - win rdp漏洞](https://github.com/Ekultek/BlueKeep)
- [win内核漏洞列表](https://github.com/SecWiki/windows-kernel-exploits)（停更 2021-06）
- [ms17-010 - eternalblue](https://github.com/worawit/MS17-010)（停更 2023-06）
- [CVE-2021-1665 - 使用winafl挖gdi漏洞](https://www.mcafee.com/blogs/other-blogs/mcafee-labs/analyzing-cve-2021-1665-remote-code-execution-vulnerability-in-windows-gdi/)
- [CVE-2021-31955 - win信息泄露](https://github.com/mavillon1/CVE-2021-31955-POC)（仓库已删除）
- [CVE-2021-40444 - word rce](https://github.com/klezVirus/CVE-2021-40444)
- [ms-officecmd命令注入RCE](https://positive.security/blog/ms-officecmd-rce)
- [nopac - CVE-2021-42287/CVE-2021-42278 Scanner & Exploiter](https://github.com/cube0x0/noPac)（停更 2021-12）
- [CVE-2021-31166 - win http协议栈RCE](https://github.com/ZZ-SOCMAP/CVE-2021-31166)（停更 2021-11）
- [CVE-2022-21907 - win http协议栈RCE](https://github.com/ZZ-SOCMAP/CVE-2022-21907)（停更 2022-01）
- [CNVD-2022-10270 - win提权](https://github.com/Ryze-T/CNVD-2022-10270-LPE)（停更 2022-02）
- [7z本地提权](https://github.com/kagancapar/CVE-2022-29072)（停更 2022-04）
- [Follina word命令执行](https://github.com/chvancooten/follina.py) [说明](https://gist.github.com/tothi/66290a42896a97920055e50128c9f040)（停更 2023-02）
- [利用callback执行shellcode](https://github.com/aahmad097/AlternativeShellcodeExec) [文章](https://marcoramilli.com/2022/06/15/running-shellcode-through-windows-callbacks/)（停更 2022-11）
- [warbird-hook - 使用warbird执行加密的shellcode，绕过patchguard](https://github.com/KiFilterFiberContext/warbird-hook)（停更 2022-08）
- [CVE-2022-44666 - Windows Contacts (VCF/Contact/LDAP) syslink control href attribute escape](https://github.com/j00sean/CVE-2022-44666)（停更 2023-06）
- [CVE-2023-23397 - outlook用户凭证窃取](https://github.com/vlad-a-man/CVE-2023-23397)（停更 2023-05）
- [Entra ID/Azure AD 的基础设施工具集：roadrecon 把整个租户目录离线拉成 SQLite 再用自带界面分析，roadtx 覆盖各种认证流、设备注册与 PRT 操作；候选清单里 GraphSpy、SOAPy 都建立在这套认知上，基座本身反而漏了](https://github.com/dirkjanm/ROADtools)
- [纯 Microsoft Graph API 的 M365 后渗透工具集：搜索并外带 SharePoint/OneDrive/邮件内容、部署邮件规则与 OAuth 应用做持久化、枚举租户配置，全程只走 graph.microsoft.com](https://github.com/dafthack/GraphRunner)
- [BloodHound Community Edition 的 Rust 采集器，编译成单个静态二进制，不依赖 .NET 或 Python，既能从 Linux 攻击机远程采集也能落地到目标机跑。SharpHound 因为 .NET 特征越来越难在 EDR 下落地时，这是主要的替代采集方案。](https://github.com/g0h4n/RustHound-CE)
- [用纯 Python 重写了访问 ADWS（AD Web Services，9389 端口）所需的 NNS、NMF、NBFSE 三套微软私有协议，因此可以从 Linux 经 SOCKS5 代理走 ADWS 做 AD 枚举，以及写 SPN、userAccountControl、RBCD、影子凭据和 DNS 记录。相比直接打 LDAP 389 端口，ADWS 通道的检测覆盖明显更薄。](https://github.com/logangoins/SOAPy)
- [BadSuccessor 的武器化实现。Windows Server 2025 引入的 dMSA（委派托管服务账户）带有迁移属性，普通用户只要能在某个 OU 里建对象，就能新建一个 dMSA 指向域管账户并继承其 Kerberos 密钥。这是 2025 年最有代表性的 AD 提权原语，且当时无补丁可打。](https://github.com/logangoins/SharpSuccessor)
- [SCCM/MECM 攻击的一站式工具：从 LDAP 识别站点服务器与管理点、判断角色归属、抓取 NAA 凭据、做 SCCM 层面的提权与跨站点接管。大型内网里 SCCM 往往等同于第二套域管理平面，2024 年以来是横向移动的重点目标。](https://github.com/garrettfoster13/sccmhunter)
- [Synacktiv 出的 SCCM 策略分发利用工具，不止取 NAA 凭据，而是注册（或滥用自动审批）一台设备后把所有 secret policy、任务序列、collection variable 里的凭据整体导出，并实现了绕过 mTLS 要求的备用认证端点。DEF CON 33 上公布的 SCCM 攻击路径都在里面。](https://github.com/Synacktiv/SCCMSecrets)
- [从 SYSVOL 拉取全部 GPO 并结构化解析，识别被加进本地管理员组的成员、危险注册表项、GPP 与 VNC 明文口令、特权分配，再把结论作为新的边和节点属性写回 BloodHound 的 Neo4j。补的是 BloodHound 只读 LDAP 对象、不解析 GPO 实际内容这个盲区。](https://github.com/cogiceo/GPOHound)
- [Go 写的 Windows 远程执行多工具，覆盖 DCOM、WMI、SCMR、TSCH、WinRM 等方法，重点放在 OPSEC：实现了若干 impacket 里没有的执行方式，并尽量避免落地服务二进制、写 ADMIN$ 共享和留下残留对象。](https://github.com/FalconOpsLLC/goexec)
- [直接从 .vmsn 内存快照和 .vmdk 虚拟磁盘里离线抠 Windows 凭据：NTLM hash、DPAPI master key、Kerberos 票据、缓存域凭据、LSA secrets、NTDS.dit、BitLocker 密钥，覆盖 mimikatz 实现的全部 9 个 SSP。单个 3MB 静态二进制可直接丢到 ESXi、Proxmox 或 NAS 上就地跑，避免把上百 GB 镜像拖回来。](https://github.com/nikaiw/VMkatz)
- [把 DCOM 对象的 RunAs 配置改成交互用户后再触发激活，让目标以当前已登录用户的身份向攻击者发起 NTLM 认证，从而在不触碰 LSASS、不落 dump 文件的前提下拿到 NetNTLM。是 Internal Monologue 之后新出现的一类无接触凭据获取原语。](https://github.com/3lp4tr0n/RemoteMonologue)
- [Entra ID / M365 的初始访问与后渗透平台，浏览器界面里统一管理设备码钓鱼、access 与 refresh token、FOCI 家族令牌互换，以及 SharePoint/OneDrive/Outlook/Teams 的数据翻查。把原先散在 TokenTactics、AADInternals、roadtx 等一堆脚本里的操作整合成了带会话管理的工作台。](https://github.com/RedByte1337/GraphSpy)
- [设备码钓鱼的自动化改良版：受害者一点链接，后端 headless 浏览器立刻发起 device code flow 并自动把码填进微软官方页面，受害者全程只看到原版登录页。绕开了 10 分钟有效期和需要受害者手动输码这两个限制，FIDO 也防不住。微软已对普通租户修复，联合身份租户仍受影响。](https://github.com/denniskniep/DeviceCodePhishing)
- [自建的载荷检测沙箱：上传样本后并行跑静态特征、动态行为与 EDR 检测，给出检测分和触发指标明细，还能把样本派发到装了 Elastic Defend 或 Fibratus 的独立 Windows 虚机再把告警拉回结果页。目的是不把样本上传 VirusTotal 就能判断免杀是否达标。](https://github.com/BlackSnufkin/LitterBox)

### linux

- [chw00t - chroot逃逸](https://github.com/earthquake/chw00t)（停更 2019-06）
- [几个可用于提权的linux内核漏洞](https://github.com/bcoles/kernel-exploits)
- [16~17年的几个linux内核漏洞](https://github.com/xairy/kernel-exploits)
- [linux内核漏洞列表](https://github.com/SecWiki/linux-kernel-exploits)（停更 2020-07）
- [linux 内核漏洞利用合集](https://github.com/bsauce/kernel-exploit-factory)
- [linux dirty-pipe通用利用方法](https://github.com/veritas501/pipe-primitive)（停更 2022-04）
- [linux USMA通用利用方法](https://veritas501.github.io/2022_08_11_%E5%9F%BA%E4%BA%8EUSMA%E7%9A%84%E5%86%85%E6%A0%B8%E9%80%9A%E7%94%A8EXP%E7%BC%96%E5%86%99%E6%80%9D%E8%B7%AF%E5%9C%A8%20CVE-2022-34918%20%E4%B8%8A%E7%9A%84%E5%AE%9E%E8%B7%B5/)
- [linux pipe新原语利用思考](https://veritas501.github.io/2022_03_16-CVE_2022_0185%E5%88%86%E6%9E%90%E5%8F%8A%E5%88%A9%E7%94%A8%E4%B8%8Epipe%E6%96%B0%E5%8E%9F%E8%AF%AD%E6%80%9D%E8%80%83%E4%B8%8E%E5%AE%9E%E8%B7%B5/)
- [CVE-2016-5195 - dirtycow漏洞](https://github.com/scumjr/dirtycow-vdso) [官方](https://github.com/dirtycow/dirtycow.github.io)（dirtycow-vdso 停更 2022-03；dirtycow.github.io 停更 2019-08）
- [CVE-2017-0781 - blueborne - 蓝牙漏洞](https://github.com/ArmisSecurity/blueborne)（停更 2021-05）
- [CVE-2017-5123 - linux waitid系统调用提权漏洞](https://github.com/nongiach/CVE)（停更 2017-10）
- [CVE-2019-13272 - ptrace_link漏洞本地提权](https://github.com/jas502n/CVE-2019-13272)（停更 2019-08）
- [CVE-2017-13281 - bluedroid - 蓝牙漏洞](https://github.com/JiounDai/Bluedroid)（仓库已删除）
- [CVE-2020-8835 - 利用ebpf verification漏洞提权](https://github.com/noirfate/bpf-lpe) [文章](https://www.zerodayinitiative.com/blog/2020/4/8/cve-2020-8835-linux-kernel-privilege-escalation-via-improper-ebpf-program-verification)（停更 2021-11）
- [CVE-2020-12351/CVE-2020-12352 - BleedingTooth: Linux Bluetooth Zero-Click Remote Code Execution](https://github.com/google/security-research/tree/master/pocs/linux/bleedingtooth)
- [CVE-2020-27348 - snap命令注入和沙箱逃逸](https://blog.ret2.io/2021/08/04/snapcraft-injection/)
- [CVE-2020-11710 - kong admin api未授权访问](https://github.com/RandomRobbieBF/kong-pwn)（停更 2020-06）
- [CVE-2021-3178 - nfs leak](https://bugzilla.redhat.com/show_bug.cgi?id=1918179)
- [CVE-2021-3490 - ebpf内核提权](https://github.com/chompie1337/Linux_LPE_eBPF_CVE-2021-3490) [文章](https://www.graplsecurity.com/post/kernel-pwning-with-ebpf-a-love-story)（停更 2023-07）
- [CVE-2021-26708- vsock漏洞](https://github.com/jordan9001/vsock_poc) [bypass lkrg](https://a13xp0p0v.github.io/2021/08/25/lkrg-bypass.html)（停更 2021-02）
- [CVE-2021-3156 - linux sudo提权漏洞](https://github.com/worawit/CVE-2021-3156)（停更 2022-01）
- [CVE-2021-3493 - ubuntu overlayfs 提权](https://ssd-disclosure.com/ssd-advisory-overlayfs-pe/)
- [CVE-2021-4034 - pkexec提权](https://github.com/berdav/CVE-2021-4034) [文章](https://www.qualys.com/2022/01/25/cve-2021-4034/pwnkit.txt)
- [CVE-2021-20226 - a reference counting bug which leads to local privilege escalation in io_uring](https://flattsecurity.medium.com/cve-2021-20226-a-reference-counting-bug-which-leads-to-local-privilege-escalation-in-io-uring-e946bd69177a)
- [CVE-2021-22543 - KVM VM_IO,VM_PFNMAP vma mishandling](https://github.com/google/security-research/security/advisories/GHSA-7wq5-phmq-m584)
- [CVE-2021-22555 - Heap Out-Of-Bounds Write in xt_compat_target_from_user](https://github.com/google/security-research/tree/master/pocs/linux/cve-2021-22555) [dirty-pipe版本](https://github.com/veritas501/CVE-2021-22555-PipeVersion)（CVE-2021-22555-PipeVersion 停更 2022-05）
- [CVE-2021-23134 - NFC UAF](https://ruia-ruia.github.io/NFC-UAF/)
- [CVE-2021-26708 - vsock本地提权](https://github.com/hardenedvault/vault_range_poc) [文章](https://a13xp0p0v.github.io/2021/02/09/CVE-2021-26708.html)
- [CVE-2021-29657 - AMD KVM Guest Escape](https://googleprojectzero.blogspot.com/2021/06/an-epyc-escape-case-study-of-kvm.html)
- [CVE-2021-33909 - fs/seq_file提权](https://www.qualys.com/2021/07/20/cve-2021-33909/sequoia-local-privilege-escalation-linux.txt) [POC](https://github.com/Liang2580/CVE-2021-33909)（停更 2021-07）
- [CVE-2021-34886 - ebpf类型混淆漏洞](https://github.com/HexRabbit/CVE-writeup/tree/master/CVE-2021-34886)（停更 2021-12）
- [CVE-2021-41073 - io_uring类型混淆漏洞提权](https://github.com/chompie1337/Linux_LPE_io_uring_CVE-2021-41073)（停更 2022-03）
- [CVE-2021-42008 - 6pack driver提权](https://syst3mfailure.io/sixpack-slab-out-of-bounds)
- [CVE-2021-43267 - tipc eop](https://haxx.in/posts/pwning-tipc/)
- [CVE-2022-0185 - fsconfig heap overflow](https://github.com/Crusaders-of-Rust/CVE-2022-0185) [文章](https://www.willsroot.io/2022/01/cve-2022-0185.html) [dirty-pipe版本](https://github.com/veritas501/CVE-2022-0185-PipeVersion)（CVE-2022-0185 停更 2022-04；CVE-2022-0185-PipeVersion 停更 2022-04）
- [CVE-2022-0543 - redis沙箱逃逸只影响debian](https://github.com/z92g/CVE-2022-0543)（停更 2022-07）
- [CVE-2022-0847 - 利用管道越权写文件](https://github.com/Arinerron/CVE-2022-0847-DirtyPipe-Exploit) [覆盖容器镜像文件](https://blog.aquasec.com/cve-2022-0847-dirty-pipe-linux-vulnerability) [覆盖runc](https://github.com/DataDog/dirtypipe-container-breakout-poc) [自动提权](https://github.com/EagleTube/CVE-2022-0847)（CVE-2022-0847-DirtyPipe-Exploit 停更 2022-03；dirtypipe-container-breakout-poc 已归档 2022-04；CVE-2022-0847 停更 2022-08）
- [CVE-2022-0995 - watch_queue OOB本地提权](https://github.com/Bonfee/CVE-2022-0995)（停更 2022-03）
- [CVE-2022-2588 - route4_change uaf本地提权](https://github.com/Markakd/CVE-2022-2588)（停更 2023-03）
- [CVE-2022-2602 - io_uring uaf本地提权](https://github.com/kiks7/CVE-2022-2602-Kernel-Exploit) [POC1](https://github.com/LukeGix/CVE-2022-2602)（CVE-2022-2602-Kernel-Exploit 停更 2023-01；CVE-2022-2602 停更 2022-12）
- [CVE-2022-2639 - openvswitch reserve_sfa_size越界访问](https://github.com/veritas501/CVE-2022-2639-PipeVersion)（仓库已删除）
- [CVE-2022-4543 - KASLR Leakage Achievable even with KPTI through Prefetch Side-Channel](https://www.openwall.com/lists/oss-security/2022/12/16/3)
- [CVE-2022-23222 - ebpf verify本地提权漏洞](https://github.com/tr3ee/CVE-2022-23222)（停更 2022-06）
- [CVE-2022-25636 - netfilter netdev OOB漏洞提权](https://github.com/Bonfee/CVE-2022-25636) [dirty-pipe版本](https://github.com/veritas501/CVE-2022-25636-PipeVersion)（CVE-2022-25636 停更 2022-03；CVE-2022-25636-PipeVersion 停更 2022-04）
- [CVE-2022-27666 - ipsec esp6 OOB漏洞提权](https://github.com/plummm/CVE-2022-27666) [文章](https://etenal.me/archives/1825)（停更 2022-03）
- [CVE-2022-29799/29800 - Nimbuspwn，dbus提权](https://www.microsoft.com/security/blog/2022/04/26/microsoft-finds-new-elevation-of-privilege-linux-vulnerability-nimbuspwn/) [POC](https://github.com/Immersive-Labs-Sec/nimbuspwn) [检测](https://github.com/jfrog/nimbuspwn-tools)（nimbuspwn 停更 2022-05；nimbuspwn-tools 停更 2022-04）
- [CVE-2022-29968 - io_uring子系统未初始化内存漏洞](https://github.com/jprx/CVE-2022-29968)（停更 2022-08）
- [CVE-2022-32250 - netfilter UAF提权漏洞](https://github.com/theori-io/CVE-2022-32250-exploit) [POC1](https://github.com/ysanatomic/CVE-2022-32250-LPE)（CVE-2022-32250-exploit 停更 2023-06；CVE-2022-32250-LPE 停更 2023-02）
- [CVE-2022-34918 - netfilter类型混淆提权漏洞](https://github.com/randorisec/CVE-2022-34918-LPE-PoC) [USMA利用方法](https://tttang.com/archive/1706/) [USMA利用代码](https://github.com/veritas501/CVE-2022-34918/tree/master/poc_fs_context_cred_common/src)（CVE-2022-34918-LPE-PoC 仓库已删除；CVE-2022-34918 停更 2022-09）
- [CVE-2023-0386 - overlayfs setuid file copy bug](https://github.com/xkaneiki/CVE-2023-0386)（停更 2023-06）
- [CVE-2023-32233 - Netfilter nf_tables batch requests uaf](https://github.com/Liuk3r/CVE-2023-32233)（停更 2023-05）
- [CVE-2023-4911 - ld.so Looney Tunables本地提权漏洞](https://github.com/leesh3288/CVE-2023-4911/tree/main) [文章](https://www.qualys.com/2023/10/03/cve-2023-4911/looney-tunables-local-privilege-escalation-glibc-ld-so.txt)
- [CVE-2023-6546 - GSM LPE](https://github.com/zerozenxlabs/ZDI-24-020/) [POC1](https://github.com/jmpr4xp4xm4n/GSM_Linux_Kernel_LPE_Nday_Exploit/tree/main) [POC2](https://github.com/YuriiCrimson/ExploitGSM)
- [Linux 后渗透 agent，把 read/write/recv/send/connect 等操作全部换成 io_uring 异步提交，绕开 EDR 普遍挂钩的系统调用路径，内置文件收发、登录用户与 TCP 连接枚举、SUID 搜索，以及清 /sys/fs/bpf 并杀掉持有 bpf-map 进程的 killbpf。作者附了对多款 EDR 的实测记录。](https://github.com/MatheuZSecurity/RingReaper)
- [Theori 团队 2026 年披露的 Copy Fail 内核提权（潜伏九年），利用 AF_ALG 与 splice 的竞态破坏只读文件的页缓存内容，且污染对后续读取或执行该文件的所有进程可见。官方 PoC 已在 Ubuntu 24.04、Amazon Linux 2023、RHEL 10.1、SUSE 16 上验证。](https://github.com/theori-io/copy-fail-CVE-2026-31431)
- [sudo 的 --chroot/-R 选项在 1.9.14 到 1.9.17 之间存在缺陷（CVSS 9.3，Stratascale 的 Rich Mirch 发现）：sudo 会在切换到用户可控的 chroot 环境后再加载 /etc/nsswitch.conf 指定的 NSS 库，普通用户放一个恶意 .so 即可拿 root。仓库带 Dockerfile 可一键复现。](https://github.com/pr0v3rbs/CVE-2025-32463_chwoot)

### container

- [fdpasser - 容器外非root账户利用容器中的root账户进行提权](https://github.com/FSecureLABS/fdpasser)（停更 2020-07）
- [runc漏洞CVE-2019-5736](https://github.com/Frichetten/CVE-2019-5736-PoC) [另一个](https://github.com/q3k/cve-2019-5736-poc)（CVE-2019-5736-PoC 已归档 2022-08；cve-2019-5736-poc 停更 2019-02）
- [CVE-2015-2925 - bind mount escape](https://github.com/kagami/docker_cve-2015-2925)（停更 2015-06）
- [CVE-2017-1002101 CVE-2021-25741 - k8s subpath escape](http://blog.nsfocus.net/cve-2017-1002101/) [offical](https://kubernetes.io/blog/2018/04/04/fixing-subpath-volume-vulnerability/) [cve-2017-1002101](https://github.com/bgeesaman/subpath-exploit)（停更 2018-03）
- [用 CVE-2026-31431（Copy Fail，内核页缓存 CoW 路径上的 AF_ALG splice 竞态）实现的容器逃逸 PoC：完全无特权的 Pod 篡改共享镜像层里某个只读二进制的页缓存，等同节点上的特权 DaemonSet（如 kube-proxy）执行它，即拿到节点代码执行。已在阿里云 ACK、EKS、GKE 上验证，说明镜像层共享本身就是逃逸面。](https://github.com/Percivalll/Copy-Fail-CVE-2026-31431-Kubernetes-PoC)

### virtualization

- [vmware漏洞利用资料](https://github.com/xairy/vmware-exploitation)
- [vmare vgpu漏洞](https://github.com/Comsecuris/vgpu_shader_pocs)（停更 2017-07）
- [l1tf - guest读取host内存CVE-2018-3646](https://github.com/gregvish/l1tf-poc)（停更 2018-10）
- [virtualbox vgpu漏洞](https://github.com/niklasb/3dpwn)（停更 2019-01）
- [qemu nvme漏洞利用](https://github.com/hustdebug/scavenger)（停更 2021-06）
- [vcenter RCE - CVE-2021-22005](https://securityaffairs.co/wordpress/122686/hacking/cve-2021-22005-exploit-vmware-vcenter.html?utm_source=feedly&utm_medium=rss&utm_campaign=cve-2021-22005-exploit-vmware-vcenter)
- [vRealizeLogInsight - CVE-2022-31706](https://github.com/horizon3ai/vRealizeLogInsightRCE)（停更 2023-01）
- [CVE-2023-27326 - Parallels Desktop VM Escape](https://github.com/Impalabs/CVE-2023-27326)

### side channel

- [spectre swapgs - cpu侧信道攻击CVE-2019-1125](https://github.com/bitdefender/swapgs-attack-poc)（停更 2020-01）
- [igpu leak - gpu信息泄露CVE-2019-14615](https://github.com/HE-Wenjian/iGPU-Leak)（停更 2020-04）
- [ridl - cpu侧信道攻击](https://github.com/vusec/ridl)（停更 2020-06）
- [meltdown](https://github.com/paboldin/meltdown-exploit)（停更 2018-02）
- [saddns - 利用ICMP频率限制探测端口和TxID](https://github.com/seclab-ucr/SADDNS)（停更 2021-09）
- [Spectre-BHB](https://github.com/vusec/bhi-spectre-bhb)（停更 2022-04）
- [hertzbleed - 利用CPU动态升降频特性进行侧信道攻击](https://www.hertzbleed.com/)

### 其他

- [evilarc - 创建路径穿越压缩包](https://github.com/ptoomey3/evilarc)（停更 2021-06）
- [pwn-mbr - mbr利用工具](https://github.com/DavidBuchanan314/pwn-mbr)（停更 2022-10）
- [pwn2own2018 safari+macos](https://github.com/saelo/pwn2own2018)（停更 2018-11）
- [brokentooth - 蓝牙漏洞CVE-2018-4327](https://github.com/omerporze/brokentooth)（停更 2018-09）
- [clang cfi bypass](https://github.com/0xcl/clang-cfi-bypass-techniques)（停更 2018-03）
- [个人发现的安卓漏洞集](https://github.com/ScottyBauer/Android_Kernel_CVE_POCs)（停更 2020-12）
- [浏览器js引擎漏洞列表](https://github.com/tunz/js-vuln-db)（停更 2019-09）
- [off-path tcp协议栈漏洞CVE-2016-5696](https://github.com/Gnoxter/mountain_goat) [另一个](https://github.com/violentshell/rover)（mountain_goat 停更 2016-08；rover 停更 2016-08）
- [flink未授权rce](https://github.com/LandGrey/flink-unauth-rce)（停更 2019-11）
- [grimm收集的漏洞列表](https://github.com/grimm-co/NotQuite0DayFriday)（停更 2022-04）
- [qemu设备模拟利用模板](https://github.com/farazsth98/virtualbox-qemu-vuln-research-notes)
- [exiftool命令执行漏洞CVE-2021-22204](https://github.com/se162xg/CVE-2021-22204) [分析](https://blog.bricked.tech/posts/exiftool/)（停更 2021-05）
- [mysql任意文件读取](https://github.com/Gifts/Rogue-MySql-Server) [分析](https://paper.seebug.org/1112/)（停更 2013-09）
- [azure omi agent rce](https://github.com/horizon3ai/CVE-2021-38647)（停更 2021-09）
- [vscode命令执行CVE-2020-17148](https://www.shielder.it/advisories/remote-command-execution-in-visual-studio-code-remote-development-extension/)
- [npm cli路径穿越](https://robertchen.cc/blog/2021/09/20/npm-rce)
- [CVE-2021-22205 - Gitlab RCE](https://github.com/mr-r3bot/Gitlab-CVE-2021-22205) [无需登陆版1](https://github.com/projectdiscovery/nuclei-templates/blob/master/cves/2021/CVE-2021-22205.yaml) [无需登陆版2](https://github.com/XTeam-Wing/CVE-2021-22205/blob/master/CVE-2021-22205.py) [原理](https://devcraft.io/2021/05/04/exiftool-arbitrary-code-execution-cve-2021-22204.html) [靶场](https://github.com/vulhub/vulhub/tree/master/gitlab/CVE-2021-22205)（Gitlab-CVE-2021-22205 停更 2021-11；CVE-2021-22205 停更 2021-10）
- [python命令注入方式](https://semgrep.dev/docs/cheat-sheets/python-command-injection/)
- [CVE-2021-4061 - chrome v8类型混淆](https://github.com/msrkp/exploits/tree/main/CVE-2021-4061)（停更 2021-12）
- [CVE-2021-22337 - 华为手机touchscreen信息泄漏导致恢复出按键信息](https://labs.taszk.io/articles/post/ouchscreen/)
- [CVE-2021-46088 - zabbix admin用户rce](https://github.com/paalbra/zabbix-zbxsec-7)
- [CVE-2021-44521 - cassandra UDF命令执行](https://jfrog.com/blog/cve-2021-44521-exploiting-apache-cassandra-user-defined-functions-for-remote-code-execution/)
- [CVE-2021-44731 - snap-confine提权漏洞](https://www.qualys.com/2022/02/17/cve-2021-44731/oh-snap-more-lemmings.txt)
- [CVE-2022-22947 - Spring Cloud Gateway RCE](https://github.com/lucksec/Spring-Cloud-Gateway-CVE-2022-22947)（停更 2022-03）
- [10个不被注意的Python安全问题](https://blog.sonarsource.com/10-unknown-security-pitfalls-for-python)
- [JWT认证设计漏洞](https://medium.com/@sandh0t/the-bad-twin-a-peculiar-case-of-jwt-exploitation-scenario-1efa03e891c0)
- [CVE-2022-0337 - 浏览器泄漏系统环境变量](https://github.com/Puliczek/CVE-2022-0337-PoC-Google-Chrome-Microsoft-Edge-Opera)（停更 2022-09）
- [git相关漏洞](https://github.com/justinsteven/advisories)（停更 2023-04）
- [CVE-2021-21234 - springboot actuator logview任意文件读](https://github.com/xiaojiangxl/CVE-2021-21234)（停更 2021-10）
- [CVE-2022-22954 - VMware Workspace ONE Access Server-side Template Injection RCE](https://github.com/aniqfakhrul/CVE-2022-22954)（停更 2022-05）
- [Postgresql 渗透总结](https://tttang.com/archive/1547/)
- [mssql提权总结](https://tttang.com/archive/1545/)
- [CVE-2022-21449 - jdk15以上ECDSA签名验证漏洞，可任意伪造](https://github.com/notkmhn/CVE-2022-21449-TLS-PoC) [文章](https://neilmadden.blog/2022/04/19/psychic-signatures-in-java/)
- [CVE-2022-0543 - redis Lua沙盒绕过命令执行](https://github.com/0x7eTeam/CVE-2022-0543)
- [python uaf利用](https://github.com/kn32/python-buffered-reader-exploit) [文章](https://pwn.win/2022/05/11/python-buffered-reader.html)（停更 2022-05）
- [linux把内核页映射进用户态的利用方法](https://vul.360.net/archives/391?continueFlag=2065c4d6bed3a8e7a80c495d7066e013)
- [curl漏洞挖掘](https://haxatron.gitbook.io/vulnerability-research/vr2)
- [mysql利用](https://github.com/fnmsd/MySQL_Fake_Server) [读文件](https://m0d9.me/2021/04/20/Jdbc%E7%A2%8E%E7%A2%8E%E5%BF%B5/) [SSRF](https://blog.csdn.net/fnmsd/article/details/117436182) [反序列化](https://m0d9.me/2021/04/20/Jdbc-%E7%A2%8E%E7%A2%8E%E5%BF%B5%E4%BA%8C%EF%BC%9AMySQL-%E5%8F%8D%E5%BA%8F%E5%88%97%E5%8C%96/) [内存数据库](https://m0d9.me/2021/04/26/Jdbc%E7%A2%8E%E7%A2%8E%E5%BF%B5%E4%B8%89%EF%BC%9A%E5%86%85%E5%AD%98%E6%95%B0%E6%8D%AE%E5%BA%93/) [JDBC Attack](https://github.com/su18/JDBC-Attack)（MySQL_Fake_Server 停更 2021-11；JDBC-Attack 停更 2021-09）
- [java snakeyaml反序列化漏洞](https://tttang.com/archive/1591/)
- [pyyaml反序列化漏洞](https://github.com/bit4woo/code2sec.com/blob/master/Python%20PyYAML%E5%8F%8D%E5%BA%8F%E5%88%97%E5%8C%96%E6%BC%8F%E6%B4%9E%E5%AE%9E%E9%AA%8C%E5%92%8Cpayload%E6%9E%84%E9%80%A0.md)（停更 2023-04）
- [CVE-2021-43798 - grafana路径穿越漏洞](https://github.com/hupe1980/CVE-2021-43798)（停更 2022-10）
- [CVE-2022-21724 - PostgresQL JDBC Drive 任意代码执行漏洞](https://xz.aliyun.com/t/11812)
- [ActuatorExploit - springboot actuator未授权利用](https://github.com/LFYSec/ActuatorExploit)（停更 2020-12）
- [svg利用方法汇总](https://github.com/allanlw/svg-cheatsheet)（停更 2020-07）
- [CVE-2023-21608 - Adobe Reader UaF RCE](https://github.com/hacksysteam/CVE-2023-21608)
- [CVE-2022-44268 - ImageMagick任意文件读](https://github.com/agathanon/cve-2022-44268)（停更 2023-02）
- [sudo logrotate本地提权](https://joshua.hu/gaining-root-with-logrotate-sudo-ubuntu)
- [CVE-2023-4357 - chrome任意文件读XXE](https://github.com/xcanwin/CVE-2023-4357-Chrome-XXE)
- [CVE-2024-3661 - TunnelVision利用伪造的dhcp服务器获取vpn流量](https://github.com/leviathansecurity/TunnelVision)

## 研究资料

- [win漏洞利用资料](https://github.com/yeyintminthuhtut/Awesome-Advanced-Windows-Exploitation-References)（停更 2022-01）
- [linux漏洞利用资料](https://github.com/xairy/linux-kernel-exploitation)
- [安卓利用培训](https://github.com/cloudfuzz/android-kernel-exploitation)（停更 2022-02）
- [electron安全研究资料](https://github.com/doyensec/awesome-electronjs-hacking)
- [侧信道研究资料](https://github.com/Yossioren/AttacksonImplementationsCourseBook)
- [安卓安全研究资料](https://github.com/alphaSeclab/android-security)（停更 2020-03）
- [取证研究资料](https://github.com/alphaSeclab/awesome-forensics)（停更 2019-12）
- [web安全研究资料](https://github.com/CHYbeta/Web-Security-Learning) [另一个](https://github.com/qazbnm456/awesome-web-security)（Web-Security-Learning 停更 2021-10）
- [OSINT研究资料](https://github.com/jivoi/awesome-osint)
- [AI安全研究资料](https://github.com/DeepSpaceHarbor/Awesome-AI-Security)
- [ctf提权研究资料](https://github.com/Ignitetechnologies/Privilege-Escalation)
- [基带安全研究资料](https://github.com/lololosys/awesome-baseband-research)（停更 2020-03）
- [IOT安全研究资料](https://github.com/fkie-cad/awesome-embedded-and-iot-security) [另一个](https://github.com/V33RU/awesome-connected-things-sec)
- [win hook/rootkit开发资料](https://github.com/ExpLife0011/awesome-windows-kernel-security-development)（停更 2022-09）
- [cloudflare博客相关代码](https://github.com/cloudflare/cloudflare-blog)
- [linux rootkit工具资料](https://github.com/milabs/awesome-linux-rootkits)
- [linux trace资料](https://github.com/goldshtn/linux-tracing-workshop)（停更 2020-06）
- [kvm学习资料](https://github.com/david942j/kvm-kernel-example)
- [渗透学习资料](https://github.com/rutkai/pentest-bookmarks)（已归档 2024-03）
- [网络安全RSS](https://github.com/zer0yu/CyberSecurityRSS)
- [red teaming学习资料](https://github.com/yeyintminthuhtut/Awesome-Red-Teaming)
- [渗透学习资料](https://github.com/Ridter/Intranet_Penetration_Tips) [另一个](https://github.com/Techlord-RCE/Penetration-Testing)（Intranet_Penetration_Tips 停更 2023-02；Penetration-Testing 停更 2018-06）
- [恶意软件分析资料](https://github.com/rshipp/awesome-malware-analysis)
- [反汇编资料](https://github.com/nforest/awesome-decompilation)
- [对抗学习资料](https://github.com/yenchenlin/awesome-adversarial-machine-learning)（停更 2020-11）
- [移动安全学习资料](https://github.com/claud42/wiki.secmobi.com)（停更 2017-02）
- [蜜罐资料](https://github.com/paralax/awesome-honeypots)
- [IOS越狱资料](https://github.com/zhengmin1989/GreatiOSJailbreakMaterial)（停更 2018-06）
- [orangetw出的ctf web题](https://github.com/orangetw/My-CTF-Web-Challenges)
- [免费的编程教学资料](https://github.com/xiaoweiChen/free-programming-books-zh_CN)（停更 2018-04）
- [makefile学习](https://github.com/yyluoyong/Make-3.8-Chinese-Manuals)（停更 2017-01）
- [机器学习投毒研究](https://github.com/mitre/advmlthreatmatrix)（停更 2023-04）
- [linux kernel hacking学习](https://github.com/xcellerator/linux_kernel_hacking)
- [trailofbits发表的文章集](https://github.com/trailofbits/publications)
- [c++程序分析逆向调试资料](https://github.com/MattPD/cpplinks)
- [开源软件依赖查询](https://deps.dev/)
- [kvm安全介绍](https://github.com/rafaeldtinoco/howtos)（仓库已删除）
- [云原生安全资料](https://github.com/Metarget/awesome-cloud-native-security)
- [KCon会议ppt](https://github.com/knownsec/KCon)
- [macos/ios系统漏洞](https://github.com/houjingyi233/macOS-iOS-system-security)
- [域渗透cheat sheet](https://github.com/S1ckB0y1337/Active-Directory-Exploitation-Cheat-Sheet)
- [域名接管](https://www.hackerone.com/application-security/guide-subdomain-takeovers)
- [openssf公布的开源软件重要性分值](https://github.com/ossf/criticality_score)
- [mongodb nosql注入](http://ghostlulz.com/nosql-injection/)
- [漏洞信息搜索](https://sca.analysiscenter.veracode.com/vulnerability-database/search)
- [安全会议PPT集合](https://github.com/FeeiCN/Security-PPT)（已归档 2023-11）
- [NCCGroup Research](https://research.nccgroup.com/)
- [智能合约安全研究资料](https://github.com/saeidshirazi/Awesome-Smart-Contract-Security)
- [攻击者常用搜索引擎](https://github.com/edoardottt/awesome-hacker-search-engines)
- [利用go语言进行渗透](https://cfp.balccon.org/media/go-offensive-building-blocks-final.pdf)
- [各类数据库利用整理](https://github.com/safe6Sec/PentestDB)
- [API安全](https://github.com/arainho/awesome-api-security)（已归档 2026-05）
- [blackhat asia 2023](https://github.com/Mr-xn/BLACKHAT_Asia2023)（停更 2023-05）
- [内存马研究资料](https://github.com/Getshell/Mshell)
- [NSA和CISA发布的网络安全错误配置Top10](https://media.defense.gov/2023/Oct/05/2003314578/-1/-1/0/JOINT_CSA_TOP_TEN_MISCONFIGURATIONS_TLP-CLEAR.PDF)
- [Fuzz论文](https://github.com/wcventure/FuzzingPaper)
- [redteam guide](https://redteam.guide/) [pdf](/assets/pdf/Red Team Development and Operations A Practical Guide.pdf)
- [Fuzz入门及论文收集](https://github.com/secnotes/fuzzing-tutorial)

## 防护

### 主机防护

- [lkrg - linux kernel runtime guard](https://github.com/lkrg-org/lkrg)
- [vbh - 基于虚拟化技术的系统加固](https://github.com/intel/vbh)（已归档 2024-04）
- [bluespawn - 主机安全扫描监控工具](https://github.com/ION28/BLUESPAWN)
- [sysmonhunter - sysmon+attck监控](https://github.com/baronpan/SysmonHunter)（停更 2022-04）
- [tyton - linux内核rootkit检测](https://github.com/nbulischeck/tyton)（已归档 2021-11）
- [agentsmith - 主机信息收集工具](https://github.com/bytedance/Elkeid)
- [tracee - 基于ebpf的系统监控工具](https://github.com/aquasecurity/tracee)
- [wfh - win下进程dll、com劫持检测工具](https://github.com/ConsciousHacker/WFH)（停更 2022-08）
- [各平台利用缓解措施合集](https://github.com/nccgroup/exploit_mitigations)
- [win下防进程注入的内核模块](https://github.com/rajiv2790/FalconEye)（停更 2021-05）
- [alcatraz - hypervisor sandbox to prevent escapes from QEMU/KVM](https://github.com/kkamagui/alcatraz)（停更 2021-08）
- [sysmon - linux系统监控](https://github.com/microsoft/SysmonForLinux/) [微软配置](https://github.com/microsoft/MSTIC-Sysmon)
- [wazuh - 主机监控平台](https://github.com/wazuh/wazuh)
- [ehids - 使用ebpf进行监控](https://github.com/gojue/ehids-agent)
- [VED - 内核加固及漏洞利用防护](https://github.com/hardenedvault/ved)
- [OpenArk - win反rootkit工具](https://github.com/BlackINT3/OpenArk)（仓库已删除）
- [Elkeid - 字节跳动开源的主机防护软件](https://github.com/bytedance/Elkeid)
- [使用命令行发现可疑程序](https://sandflysecurity.com/linux-compromise-detection-presentation.pdf)
- [ebpf for windows](https://github.com/microsoft/ebpf-for-windows)
- [通用检测规则格式与主规则库，配 pySigma/sigma-cli 可转成各家 SIEM 与 EDR 的查询语法；候选清单里 hayabusa、Elastic protections-artifacts 都是规则的下游消费方，规则本身的事实标准漏了](https://github.com/SigmaHQ/sigma)
- [Volatility 3 是独立仓库，用 ISF 符号表替代了 2.x 的 profile 机制，Windows 侧插件与格式支持只在这条线更新；索引里收的还是已经停更的 volatility 2](https://github.com/volatilityfoundation/volatility3)
- [扫描运行中进程，识别被替换或注入的 PE、内联 hook、无文件 shellcode 与补丁过的模块并 dump 出来，配套 hollows_hunter 可全系统批量跑；判定一台机器是否被注入最直接的工具](https://github.com/hasherezade/pe-sieve)
- [Linux 上对标 Sysmon 的 eBPF 事件传感器（Rust + aya，单文件部署）：事件按发生顺序严格排序、在主机侧完成进程谱系关联与富化、原生识别 namespace 与容器；与 tracee/falco 侧重实时告警不同，它产出的是可直接喂 SIEM 做狩猎的结构化事件流](https://github.com/kunai-project/kunai)
- [Windows 上少见的开源 EDR：直接消费内核 ETW 事件，配行为规则引擎与内存 YARA 扫描，能拦进程注入、凭据窃取一类 tradecraft，填补 Sysmon 只采集不拦截的空档](https://github.com/rabbitstack/fibratus)
- [用 VQL 查询语言驱动的端点狩猎与取证平台：同一条查询可在上万台机器并发执行，按需拉注册表、事件日志、内存工件回来，不必预先把全量日志集中存储](https://github.com/Velocidex/velociraptor)
- [被用于 BYOVD（自带易受攻击驱动）攻击的驱动清单，收录哈希、签名信息与配套 Sigma/YARA 检测和阻断列表，是这两年对抗内核级关闭 EDR 手法的基础数据](https://github.com/magicsword-io/LOLDrivers)
- [被滥用作 C2 通道的合法远程运维软件（AnyDesk、ScreenConnect 之流）目录，每条给出安装路径、注册表/事件日志/网络痕迹与现成 Sigma 规则；勒索入侵里这类工具比恶意软件更常见](https://github.com/magicsword-io/LOLRMM)
- [把 Linux auditd 的多行零散日志合成一条带进程谱系、容器信息、可执行文件路径的 JSON 记录，解决 auditd 原始格式几乎无法直接进 SIEM 的问题](https://github.com/threathunters-io/laurel)
- [Windows 加固基线的核查与落地工具：内置 CIS、微软基线、DoD STIG 等多套清单，既能只审计打分，也能把配置直接应用下去并支持回滚](https://github.com/scipag/HardeningKitty)
- [SCAP/Ansible/Bash 三种形态的加固基线内容库，覆盖 RHEL/Ubuntu/SUSE/OpenShift 等目标与 CIS、STIG、PCI-DSS 等基准，是 OpenSCAP 及各家合规扫描背后的规则源](https://github.com/ComplianceAsCode/content)
- [YARA 的 Rust 重写版，2025 年发 1.0：修掉原实现里若干规则语义歧义与崩溃问题，扫描明显更快，并补上 fmt/lint/dump 等原来缺的工具链，官方计划以它替换 YARA 4.x](https://github.com/VirusTotal/yara-x)
- [自动从 45+ 个公开 YARA 规则仓库收集规则，统一元数据、去重、补齐私有规则依赖并做多级质量检查，每周产出 core/extended/full 三档可直接投产的规则包，省掉自己拼规则源的活](https://github.com/YARAHQ/yara-forge)
- [Elastic 把自家端点产品的检测逻辑整套开源：EQL 行为规则、恶意软件 YARA、勒索行为模型；少数由商业 EDR 直接放出的成体系检测内容，可移植到别的引擎上用](https://github.com/elastic/protections-artifacts)
- [Rust 写的 Windows 事件日志快速分诊工具：内置并持续维护一套 Sigma 规则，对 EVTX 目录扫一遍直接产出按时间排序、带可信度评分的告警时间线，取证时用来先定位可疑时间窗](https://github.com/Yamato-Security/hayabusa)
- [Fox-IT/NCC 的取证框架：把磁盘镜像、VM 磁盘、云快照、各种文件系统统一抽象成一层可编程接口，再用同一套解析器提取注册表、日志、浏览器痕迹，不必先挂载再逐个工具处理](https://github.com/fox-it/dissect)
- [把内存镜像（或经 PCILeech 直读的实时内存）挂成文件系统目录树，进程、句柄、网络连接、被注入的模块都变成可直接 cat 的文件，比 Volatility 的命令式分析上手快得多](https://github.com/ufrisk/MemProcFS)
- [Unix 类系统的应急取证采集脚本：无依赖单文件，覆盖 Linux/macOS/AIX/Solaris/FreeBSD/ESXi/NetScaler，按 artifact 清单声明式采集，适合装不了 agent 的设备（含网络设备与虚拟化平台）](https://github.com/tclahr/uac)

### 软件防护

- [antifuzz - 为c代码提供抵抗fuzz的功能](https://github.com/RUB-SysSec/antifuzz)（停更 2021-03）
- [kpatch - linux内核热补](https://github.com/dynup/kpatch)
- [sandboxed-api - 为c/c++库提供沙箱保护](https://github.com/google/sandboxed-api)
- [linux内核加固地图](https://github.com/a13xp0p0v/linux-kernel-defence-map)
- [nsjail - linux进程隔离工具](https://github.com/google/nsjail)
- [chestnut - linux进程动态sandbox工具](https://github.com/isec-tugraz/Chestnut)
- [支持多种语言的源码漏洞扫描工具](https://github.com/oxsecurity/codetotal)
- [扫 MCP server、agent 与 skill 的工具投毒、隐藏指令、越权工具定义和提示注入面，原名 invariantlabs-ai/mcp-scan（已被 Snyk 收购改名）；MCP 供应链这条 2025 年才出现的攻击面，索引里完全没有对应工具](https://github.com/snyk/agent-scan)
- [扫描模型文件里的反序列化恶意代码，覆盖 pickle、PyTorch、joblib、h5、PMML 等格式，可挂在模型下载或 CI 环节做准入；配合 mmaitre314/picklescan（Hugging Face 线上用的那套）一起用](https://github.com/protectai/modelscan)
- [SBOM 生成的事实标准，从容器镜像或文件系统提取各语言包清单并输出 SPDX/CycloneDX；候选清单在 CI 供应链侧收了 zizmor、poutine、oss-rebuild，制品侧的 SBOM 这一层却是空的](https://github.com/anchore/syft)
- [sigstore 的签名与验签工具，容器镜像和任意制品都能签，支持基于 OIDC 的无密钥签名（Fulcio 签发短期证书、Rekor 记透明日志）；准入侧校验镜像来源基本都靠它](https://github.com/sigstore/cosign)
- [IaC 静态扫描的事实标准，覆盖 Terraform、CloudFormation、Kubernetes 清单、Helm、Dockerfile 与 ARM 模板，也顺带做依赖和密钥检测；云上错配在部署前拦住的那一环](https://github.com/bridgecrewio/checkov)
- [MongoDB 开源的密钥扫描器（Rust + Hyperscan）：内置 1000+ 规则，关键差异是扫到后直接调对应云/服务 API 做在线有效性验证，只报还活着的凭据；自带报告查看器可导入 gitleaks/trufflehog 的结果一起分诊](https://github.com/mongodb/kingfisher)
- [用启发式加 Semgrep 规则检测 PyPI/npm/Go 包中的恶意行为（安装期执行、混淆代码、外连未知域名、窃取环境变量），针对的是投毒包而非已知 CVE，可挂在依赖引入前做拦截](https://github.com/DataDog/guarddog)

### 集群防护

- [cilium - k8s网络监控工具](https://github.com/cilium/cilium)
- [firecracker - 轻量级vm](https://github.com/firecracker-microvm/firecracker)
- [firekube - 基于firecracker的k8s](https://github.com/weaveworks/wks-quickstart-firekube)（已归档 2023-08）
- [kata-containers - 基于轻量级虚机的容器](https://github.com/kata-containers/kata-containers)
- [starboard - k8s安全扫描工具](https://github.com/aquasecurity/starboard)
- [kube-linter - k8s yaml安全检查工具](https://github.com/stackrox/kube-linter)
- [CNCF 毕业的容器运行时检测事实标准，内核侧采系统调用事件按规则告警，规则库覆盖逃逸、反弹 shell、敏感文件读取等常见 TTP；候选清单收了 Tetragon 和 KubeArmor 却漏了这条基线](https://github.com/falcosecurity/falco)
- [Kubernetes 原生策略引擎，用 YAML 而不是 Rego 写准入规则，能拦特权容器与危险挂载、强制校验镜像签名（对接 cosign）、自动生成或变更资源；集群侧事前阻断这一层索引里没有任何工具](https://github.com/kyverno/kyverno)
- [用 LSM（BPF-LSM/AppArmor/SELinux）在内核里对容器做最小权限强制：限制进程能执行什么、读写哪些路径、发起什么网络连接，属于事前阻断，与 Falco/Tetragon 侧重观测的路线互补](https://github.com/kubearmor/KubeArmor)
- [把 K8s 的 RBAC、Pod 配置、卷挂载、节点关系导入图数据库，自动算出从某个低权限入口到 cluster-admin 的攻击路径；防守方用来发现权限组合出来的风险，而不是逐条读 RBAC](https://github.com/DataDog/KubeHound)
- [不重新构建镜像、直接给已有 OCI 镜像打包管理器补丁：拿 Trivy 等扫描报告作输入，只增量替换有漏洞的系统包并生成新层，适合无法重走 CI 的历史镜像批量修复](https://github.com/project-copacetic/copacetic)

### 其他

- [linux加固手册](https://madaidans-insecurities.github.io/guides/linux-hardening.html)
- [linux版的procmon](https://github.com/microsoft/ProcMon-for-Linux)
- [gitleaks - 检测git敏感信息](https://github.com/gitleaks/gitleaks)
- [cvss 4.0介绍](https://csrc.nist.gov/csrc/media/Presentations/2023/update-on-cvss-4-0/jan-25-2023-ssca-dugal-rich.pdf)
- [多云安全评估平台，覆盖 AWS/Azure/GCP/Kubernetes/M365 共几百条检查并映射到 CIS、PCI、等保之类合规框架；候选清单里云侧全是攻击工具，防守方拿到一个租户先跑什么完全没有交代](https://github.com/prowler-cloud/prowler)
- [把 Entra ID 与 M365 的安全配置做成可 CI 跑的 Pester 测试，内置 CISA SCuBA 与 CIS 基线，改配置后立刻能回归；和 ROADtools、GraphRunner 正好形成攻防对照](https://github.com/maester365/maester)
- [IDS/IPS/NSM 引擎，多线程处理，规则兼容 ET/Snort 生态，EVE JSON 输出可直接进 SIEM 并支持协议解析与文件提取；候选清单主机侧检测很厚（kunai/tetragon/fibratus），网络侧一件没有](https://github.com/OISF/suricata)
- [网络分析框架，产出 conn/dns/http/ssl/files 等协议级结构化日志，脚本语言可编程做自定义检测；和 Suricata 的规则告警是两种范式，威胁狩猎里通常一起部署](https://github.com/zeek/zeek)