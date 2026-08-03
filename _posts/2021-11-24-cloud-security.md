---
title: Cloud Security
layout: post
categories: redteaming
tags: cloud security
date: 2021-11-24 18:00
excerpt: Cloud Security
---

{:.table-of-content}
* TOC
{:toc}

# 云原生

## 云安全博客
> 最后核对：2026-08

- [intezer](https://www.intezer.com/blog/cloud-security/)
- [rhinosecuritylabs](https://rhinosecuritylabs.com/blog/)
- [wiz](https://www.wiz.io/blog)
- [champtar](https://blog.champtar.fr/)
- [Cloud Service Provider security mistakes](https://github.com/SummitRoute/csp_security_mistakes)
- [Azure RedTeam](https://github.com/rootsecdev/Azure-Red-Team#stealing-tokens-from-az-powershell)
- [orca](https://orca.security/resources/blog/)
- [netspi](https://www.netspi.com/blog/technical/cloud-penetration-testing/)
- [awesome cloud security](https://github.com/teamssix/awesome-cloud-security)（停更 2024-10）
- [从0开始k8s攻防](https://github.com/neargle/my-re0-k8s-security)
- [云安全知识库](https://cloudsec.huoxian.cn/docs/information)
- [OffensiveClou - AWS、AZure、GCP渗透技巧](https://github.com/lutzenfried/OffensiveCloud)
- [lightspin](https://blog.lightspin.io/)
- [oligo](https://www.oligo.security/resources/blog?category=All)
- [Hacking the Cloud](https://github.com/Hacking-the-Cloud/hackingthe.cloud)
- [The Open Cloud Vulnerability & Security Issue Database](https://www.cloudvulndb.org/)
- [kubenomicon - k8s ATT&CK](https://kubenomicon.com/Kubenomicon.html)
- [Datadog Security Labs](https://securitylabs.datadoghq.com/)
- [Unit 42 云安全](https://unit42.paloaltonetworks.com/category/cloud/)
- [Google Cloud 威胁情报（Mandiant）](https://cloud.google.com/blog/topics/threat-intelligence)
- [tenable](https://www.tenable.com/blog)
- [sysdig](https://www.sysdig.com/blog)
- [aqua](https://www.aquasec.com/blog/)
- [specterops - Azure/Entra ID 攻防](https://specterops.io/blog/)
- [binarysecurity - Azure 深度研究](https://binarysecurity.no/)
- [sweet security](https://sweet.security/blog)

## 开源情报
> 最后核对：2026-08

- [hacking8](https://i.hacking8.com/)
- [osv - 开源软件漏洞库](https://osv.dev/)
- [漏洞信息搜索](https://sca.analysiscenter.veracode.com/vulnerability-database/search)
- [漏洞利用搜索](https://sploitus.com/)
- [云服务商漏洞搜索引擎](https://www.cloudvulndb.org/results?q=)
- [CWE Top 25 最危险的软件缺陷（最新为 2025 版）](https://cwe.mitre.org/top25/archive/2025/2025_cwe_top25.html)
- [osint框架](https://osintframework.com/)
- [从git commit信息中发现隐藏漏洞](https://github.com/cve-search/git-vuln-finder)（停更 2023-10）
- [AWS、AZure漏洞](https://github.com/CyberSecurityUP/Cloud-Security-Attacks)
- [leakix - 数据泄露查询](https://leakix.net/)
- [breached - 数据泄露市场](https://breached.to/)
- [cracking - 数据泄露等](https://cracking.org/forums/databases.31)
- [oss fuzz vulns](https://github.com/google/oss-fuzz-vulns)
- [hackernews - 安全快讯](https://hackernews.cc/)
- [dayzerosec - 安全资讯](https://dayzerosec.com)
- [synk漏洞库](https://security.snyk.io/)
- [数据泄露分析报告](https://github.com/BushidoUK/Breach-Report-Collection)
- [wiz云威胁情报](https://threats.wiz.io/all-incidents)
- [wiz云漏洞库](https://www.wiz.io/vulnerability-database)
- [CISA KEV - 已确认被在野利用的漏洞目录，排优先级用](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) [JSON feed](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)
- [GitHub Advisory Database](https://github.com/advisories)
- [Google Cloud 安全报告与威胁情报索引](https://cloud.google.com/security/resources)

## 云原生知识
> 最后核对：2024-07

- 漏洞信息
	- [kubernetes历史漏洞 - git issue](https://github.com/kubernetes/kubernetes/issues?q=label%3Aarea%2Fsecurity+is%3Aclosed)
	- [kubernetes历史漏洞 - git cve](https://github.com/kubernetes/kubernetes/issues?q=is%3Aclosed+label%3Aofficial-cve-feed+)
	- [kubernetes历史漏洞 - git changelog](https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG)
	- [kubernetes历史漏洞 - git sig](https://github.com/kubernetes/kubernetes/issues?q=label%3Asig%2Fsecurity+)
	- [kubernetes历史漏洞 - hackerone](https://hackerone.com/kubernetes/hacktivity?type=team)
	- [kubernetes历史漏洞 - 官方feed](https://kubernetes.io/docs/reference/issues-security/official-cve-feed/)
	- [docker/moby安全公告](https://github.com/moby/moby/security/advisories)
	- [2022 k8s相关重点漏洞梳理](https://www.armosec.io/blog/kubernetes-vulnerabilities-2022/)
- k8s架构
![](/assets/img/cs2.png)
![](/assets/img/cs3.png)
- [Kubernetes指南](https://feisky.gitbooks.io/kubernetes)
- [kubernetes中文指南](https://jimmysong.io/kubernetes-handbook)
- [kubernetes图书](https://lib.jimmysong.io/)
- [kubernetes RBAC介绍](https://www.cncf.io/wp-content/uploads/2020/08/2020_04_Introduction-to-Kubernetes-RBAC.pdf) [AuthN](http://arthurchiao.art/blog/cracking-k8s-authn/) [AuthZ](http://arthurchiao.art/blog/cracking-k8s-authz-rbac/)
- k8s pod安全策略
	- [security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
	- [pod安全配置介绍](https://medium.com/kubernetes-tutorials/defining-privileges-and-access-control-settings-for-pods-and-containers-in-kubernetes-2cef08fc62b7) [其他](https://fuckcloudnative.io/posts/security-best-practices-for-kubernetes-pods/)
- [linux capability](https://fuckcloudnative.io/posts/linux-capabilities-why-they-exist-and-how-they-work/) [文章1](https://fuckcloudnative.io/posts/linux-capabilities-in-practice-1/) [文章2](https://fuckcloudnative.io/posts/linux-capabilities-in-practice-2/) [利用](https://book.hacktricks.xyz/linux-unix/privilege-escalation/linux-capabilities)
- [docker的init进程](https://shareinto.github.io/2019/01/30/docker-init(1)/)
- [k8s审计工具介绍](https://fuckcloudnative.io/posts/tools-and-methods-for-auditing-kubernetes-rbac-policies/)
- [利用user namespace增强安全性](https://kinvolk.io/blog/2020/12/improving-kubernetes-and-container-security-with-user-namespaces/)
- [云原生安全书的相关源码](https://github.com/Metarget/cloud-native-security-book)
- [云原生术语](https://glossary.cncf.io/abstraction/)
- [通过k8s软件物料清单查询漏洞](https://security.googleblog.com/2022/06/sbom-in-action-finding-vulnerabilities.html)
- [kubeconfig执行命令及读取文件安全隐患](https://banzaicloud.com/blog/kubeconfig-security/)
- [golang安全审计](https://www.elttam.com/blog/golang-codereview/)
- [k8s安全最佳实践](https://sysdig.com/learn-cloud-native/kubernetes-security/kubernetes-security-101/)
- [arthurchiao](http://arthurchiao.art/)
- [moelove](https://moelove.info/)
- [datadoghq - 云平台安全配置规则](https://docs.datadoghq.com/security_platform/default_rules/)
- [kubelet认证流程](https://www.jianshu.com/p/bb973ab1029b)
- [bridgecrew - 云平台安全配置规则](https://docs.bridgecrew.io/docs)
- [kubernetes wiki](https://wiki.shileizcc.com/confluence/display/KUB/Kubernetes)
- [NSA k8s加固指南](https://media.defense.gov/2022/Aug/29/2003066362/-1/-1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF)
- [kubctl top15安全插件](https://malware.news/t/top-15-kubectl-plugins-for-security-engineers/66452)
- [GCP cloud storage威胁建模](https://research.nccgroup.com/2023/01/31/threat-modelling-cloud-platform-services-by-example-google-cloud-storage/)
- [k8s源码分析](https://github.com/rfyiamcool/notes)
- [k8s安全博客](https://raesene.github.io/)

## 云原生攻击
> 最后核对：2026-08
> 收录范围：攻击链最终落在云基础设施、容器、Kubernetes 或 IAM 边界上的研究。模型、提示、Agent 框架与 MCP 协议层的攻击（提示注入、记忆投毒、编码助手投毒等）记在 [AI大模型安全研究](/2023/06/30/AI-LLM-Security-Issues) 一文中。

### 容器与 Kubernetes 逃逸

- user namespace逃逸问题
	- k8s默认没有用docker的seccomp规则,在启动的容器中可以通过unshare -mr bash获得全部的cap,再通过mount cgroup逃逸
	- 可用 seccomp.security.alpha.kubernetes.io/pod: runtime/default 配置禁用unshare [参考](https://snyk.io/blog/kernel-privilege-escalation/)
	- 可通过禁用user namespace来防止逃逸`echo 0 > /proc/sys/user/max_user_namespaces` [参考](https://www.stigviewer.com/stig/red_hat_enterprise_linux_8/2020-11-25/finding/V-230548)
	- [user namespace man](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)
- [通过伪造节点的证书签名请求获取证书访问集群（有csr权限）](https://www.4armed.com/blog/hacking-kubelet-on-gke/) [另一篇](https://rhinosecuritylabs.com/cloud-security/kubelet-tls-bootstrap-privilege-escalation/) [参考](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
![](/assets/img/cs1.png)
- [红蓝对抗中的云原生漏洞挖掘及利用实录](https://mp.weixin.qq.com/s/Aq8RrH34PTkmF8lKzdY38g)
- [A Compendium of Container Escapes](https://capsule8.com/assets/ug/us-19-Edwards-Compendium-Of-Container-Escapes.pdf)
- [Container Escape in 2021](https://conference.hitb.org/hitbsecconf2021sin/materials/D2T2%20-%20Ccntainer%20Escape%20in%202021%20-%20Li%20Qiang.pdf)
- [win silo容器逃逸](https://unit42.paloaltonetworks.com/what-i-learned-from-reverse-engineering-windows-containers/) [其他1](https://unit42.paloaltonetworks.com/windows-server-containers-vulnerabilities/) [其他2](https://unit42.paloaltonetworks.com/siloscape/)
- [利用Linux内核漏洞实现Docker逃逸](https://paper.seebug.org/1602/)
- [kata逃逸](https://wohin.me/kata-containerstao-yi-yan-jiu/) [POC](https://github.com/Metarget/cloud-native-security-book/tree/main/code/0304-%E8%BF%90%E8%A1%8C%E6%97%B6%E6%94%BB%E5%87%BB/02-%E5%AE%89%E5%85%A8%E5%AE%B9%E5%99%A8%E9%80%83%E9%80%B8)
- [Kubernetes Pod Escape Using Log Mounts](https://blog.aquasec.com/kubernetes-security-pod-escape-log-mounts) [POC](https://github.com/danielsagi/kube-pod-escape)
- [在容器中偷取主机runc](https://github.com/twistlock/whoc)
- [利用ebpf逃逸](https://drivertom.blogspot.com/2022/01/ebpfdocker.html) [代码](https://github.com/TomAPU/bpfcronescape/) [文章](https://security.tencent.com/index.php/blog/msg/206)
- [利用内核模块进行逃逸](https://github.com/xcellerator/linux_kernel_hacking/tree/master/3_RootkitTechniques/3.8_privileged_container_escaping)
- [普罗未授权访问](https://jfrog.com/blog/dont-let-prometheus-steal-your-fire/)
- [部署后门api-server pod](https://www.cdxy.me/?p=839)
- [在有创建pod权限时，即使没有查看secrets的权限，也可以在pod中挂载任意secret](https://suraj.io/post/2021/05/access-k8s-secrets/)
- [k8s kubelet nodes/proxy权限命令执行](https://grahamhelton.com/blog/nodes-proxy-rce)
- [IngressNightmare：ingress-nginx admission webhook 注解注入导致未认证 RCE，可读全命名空间 Secret，等同集群接管](https://securitylabs.datadoghq.com/articles/ingress-nightmare-vulnerabilities-overview-and-remediation)
- [ingress-nginx 项目退役的安全含义：大量托管集群将长期运行无人维护的入口控制器](https://securitylabs.datadoghq.com/articles/kubernetes-ingress-nginx-retirement-warning)
- [K8s"不可修复"缺陷系列：ExternalIP 抢占、apiserver webhook 重定向 SSRF、TOCTOU DNS 重绑定、跨命名空间 Endpoint 引用四篇](https://securitylabs.datadoghq.com/articles/unpatchable-kubernetes-vulnerabilities-cve-2020-8554)
- [常见默认 RBAC 组合即可从普通 ServiceAccount 走到节点 RCE 的通用提权链](https://sweet.security/blog/almost-everybody-is-affected-kubernetes-privilege-escalation-can-lead-to-rce)
- [kro（Kube Resource Orchestrator）CVE-2025-48710：CRD 抽象层未校验用户提交的自定义资源导致 RCE](https://orca.security/resources/blog/kubernetes-crd-abstraction-risks-kro)
- [真实入侵中攻击者把 /var/run/secrets 的 ServiceAccount token 当多云跳板，配合 VoidLink 横跨 AWS/GCP/Azure](https://unit42.paloaltonetworks.com/modern-kubernetes-threats)
- [LLM 驱动的自动化攻击链：marimo notebook RCE → Docker socket 逃逸 → nsenter 突破命名空间 → 重放 SA token 拖走集群 Secret](https://www.sysdig.com/blog/agentic-threat-actor-hits-the-orchestration-plane-ai-agent-driven-container-escape)

### AWS

- [cloudformation injection](https://rhinosecuritylabs.com/aws/cloud-malware-cloudformation-injection/)
	- 服务从S3桶下载执行模板或代码
	- 攻击者为具有S3桶读写权限的IAM子用户
	- 攻击者创建函数，当其他用户上传模板和代码时触发
	- 在触发函数中修改其他用户上传的文件，只有修改的操作早于服务从S3桶下载，即可完成注入攻击
- AWS IAM提权
	- [privilege escalation in aws](https://labs.bishopfox.com/tech-blog/privilege-escalation-in-aws)
	- [aws iam privilege escalation playground](https://labs.bishopfox.com/tech-blog/iam-vulnerable-an-aws-iam-privilege-escalation-playground)
	- [iam-vulnerable](https://github.com/BishopFox/iam-vulnerable)
	- [Pmapper](https://github.com/nccgroup/PMapper)
	- [aws privilege escalation methods mitigation](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/)
	- [cloudsplaining](https://github.com/salesforce/cloudsplaining/ )
	- [aws-assessment-tools](https://labs.bishopfox.com/tech-blog/iam-vulnerable-assessing-the-aws-assessment-tools)
- [AWS跨账号读写桶](https://www.wiz.io/blog/black-hat-2021-aws-cross-account-vulnerabilities-how-isolated-is-your-cloud-environment) [PPT](https://i.blackhat.com/USA21/Wednesday-Handouts/us-21-Breaking-The-Isolation-Cross-Account-AWS-Vulnerabilities.pdf)
- [Amazon WorkSpaces Eltima SDK win提权漏洞](https://www.sentinelone.com/labs/usb-over-ethernet-multiple-privilege-escalation-vulnerabilities-in-aws-and-other-major-cloud-services/)
- [AWS SageMaker Jupyter Notebook Instance Takeover](https://blog.lightspin.io/aws-sagemaker-notebook-takeover-vulnerability)
- [AWS exploit lambda trigger via S3 filename](https://sysdig.com/blog/exploit-mitigate-aws-lambdas-mitre/)
- [AWS CloudFormation XXE](https://orca.security/resources/blog/aws-cloudformation-vulnerability/)
- [AWS S3桶利用方法](https://mp.weixin.qq.com/s/2TVG58L_thQoGb2e9jpKMA)
- [AWS RDS PostgreSQL log_fdw插件任意文件读](https://blog.lightspin.io/aws-rds-critical-security-vulnerability)
- [AWS VPN Client TOCTOU任意文件写](https://rhinosecuritylabs.com/aws/cve-2022-25165-aws-vpn-client/) [POC](https://github.com/RhinoSecurityLabs/CVEs/tree/master/CVE-2022-25166) [pritunl vpn](https://rhinosecuritylabs.com/penetration-testing/cve-2022-25372-local-privilege-escalation-in-pritunl-vpn-client/)
- [AWS VPN Client Information Disclosure Via UNC Path](https://github.com/RhinoSecurityLabs/CVEs/tree/master/CVE-2022-25165)
- [AWS log4shell热补容器逃逸](https://unit42.paloaltonetworks.com/aws-log4shell-hot-patch-vulnerabilities/)
- [Exploitation of an SSRF vulnerability against EC2 IMDSv2](https://www.yassineaboukir.com//blog/exploitation-of-an-SSRF-vulnerability-against-EC2-IMDSv2/)
- [AWS Cognito错误配置，允许创建新用户，从而获取AWS凭证](https://notsosecure.com/hacking-aws-cognito-misconfigurations)
- [AWS workspace client 命令注入RCE CVE-2021-28112](https://rhinosecuritylabs.com/aws/cve-2021-38112-aws-workspaces-rce/)
- [AWS EKS服务k8s集群IAM认证越权](https://blog.lightspin.io/exploiting-eks-authentication-vulnerability-in-aws-iam-authenticator)
- [AWS AppSync 跨租户assume role执行任意API](https://thehackernews.com/2022/11/researchers-detail-appsync-cross-tenant.html)
- [AWS ECR Public服务可使用Cognito临时凭证访问未公开API修改任意租户的公开镜像](https://blog.lightspin.io/aws-ecr-public-vulnerability)
- [AWS 使用内部API绕过cloudtrail监控](https://securitylabs.datadoghq.com/articles/iamadmin-cloudtrail-bypass/)
- [AWS EKS集群从Pod提权到集群管理员](https://blog.calif.io/p/privilege-escalation-in-eks)
- [flowfixation：利用AWS的MWAA在未认证的情况下可获得session cookie的漏洞和cookie tossing利用技术劫持MWAA服务](https://www.tenable.com/blog/flowfixation-aws-apache-airflow-service-takeover-vulnerability-and-why-neglecting-guardrails)
- [AWS多个云服务在自动创建存储桶时未检查是否已经存在，可被攻击者抢占实施攻击；Breaching AWS Accounts Through Shadow Resources](https://i.blackhat.com/BH-US-24/Presentations/US24-Kadkoda-Breaching-AWS-Accounts-Through-Shadow-Resources-Wednesday.pdf)
- [aws amplify服务错误配置导致账户接管](https://securitylabs.datadoghq.com/articles/amplified-exposure-how-aws-flaws-made-amplify-iam-roles-vulnerable-to-takeover/)
- [通过构造名称相似的虚机镜像获取AWS服务资源](https://securitylabs.datadoghq.com/articles/whoami-a-cloud-image-name-confusion-attack/)
- [ECScape - aws ecs容器利用ecs agent获取IAM凭据](https://www.sweet.security/blog/ecscape-understanding-iam-privilege-boundaries-in-amazon-ecs) [代码](https://github.com/naorhaziz/ecscape/tree/main) [ECS 的 agent、任务 IAM 角色下发与任务隔离机制拆解](https://sweet.security/blog/under-the-hood-of-amazon-ecs-on-ec2-agents-iam-roles-and-task-isolation)
- [CodeBreach: Infiltrating the AWS Console Supply Chain and Hijacking AWS GitHub Repositories via CodeBuild](https://www.wiz.io/blog/wiz-research-codebreach-vulnerability-aws-codebuild)
- [云存储桶全局命名空间抢注：抢占受害者日志/数据导出的目标桶名，无需接触受害账号即可跨租户接管数据通道](https://unit42.paloaltonetworks.com/cloud-bucket-hijacking-risks)
- [AWS 多个服务自动创建的默认 service role 权限过宽（含 s3:* 通配），可被低权限主体链式提权到服务接管](https://www.aquasec.com/blog/shadow-roles-aws-defaults-lead-to-service-takeover)
- [用 Resource Explorer 做全账号资源枚举，绕过 CloudTrail 管理事件记录形成侦察盲区](https://securitylabs.datadoghq.com/articles/enumerating-aws-the-quiet-way-cloudtrail-free-discovery-with-resource-explorer/)
- [把 AWS IAM 提权与横向路径整理成可检索的攻击路径知识库，系统化描述服务间信任传递](https://securitylabs.datadoghq.com/articles/introducing-pathfinding.cloud/) [配套可部署的脆弱环境](https://securitylabs.datadoghq.com/articles/introducing-pathfinding-labs/)
- [S3 兼容对象存储（第三方 S3 克隆）继承了桶名全局唯一与签名语义缺陷，却缺少 AWS 侧的补偿控制](https://wiz.io/blog/s3-clones-in-the-neoclouds)

### Azure / Entra ID

- [Royal Flush: Privilege Escalation Vulnerability in Azure Functions（debugfs利用）](https://www.intezer.com/blog/cloud-security/royal-flush-privilege-escalation-vulnerability-in-azure-functions/)
- [ChaosDB Explained: Azure's Cosmos DB Vulnerability](https://www.wiz.io/blog/chaosdb-explained-azures-cosmos-db-vulnerability-walkthrough)
- [Azure 容器逃逸](https://unit42.paloaltonetworks.com/azure-container-instances/)
- [Azure cloudshell xterm RCE](https://twitter.com/_fel1x/status/1083085715565621250?lang=tr)
- [Azure omi agent rce](https://www.wiz.io/blog/secret-agent-exposes-azure-customers-to-unauthorized-code-execution)
- [Azure omi LPE](https://www.wiz.io/blog/omi-returns-lpe-technical-analysis/)
- [Azure利用service principal提权](https://posts.specterops.io/azure-privilege-escalation-via-service-principal-abuse-210ae2be2a5 )
- [Azure虚机上的普通用户可以访问VM extenstion中的敏感信息](https://www.intezer.com/blog/cloud-security/cve-2021-27075-microsoft-azure-vulnerability-allows-privilege-escalation-and-leak-of-data/)
- [A review of Azure Sphere vulnerabilities](https://blog.talosintelligence.com/2021/11/a-review-of-azure-sphere.html)
- [Azure privilege escalation via azure api permissions abuse](https://posts.specterops.io/azure-privilege-escalation-via-azure-api-permissions-abuse-74aee1006f48)
- [Azure app service source code leak](https://www.wiz.io/blog/azure-app-service-source-code-leak)
- [Azure Automation Service窃取其他租户凭证](https://orca.security/resources/blog/autowarp-microsoft-azure-automation-service-vulnerability/)
- [Azure hybrid workers part1 runas提权](https://www.netspi.com/blog/technical/cloud-penetration-testing/abusing-azure-hybrid-workers-for-privilege-escalation/)
- [Azure hybrid workers part2 跨租户信息窃取](https://www.netspi.com/blog/technical/cloud-penetration-testing/abusing-azure-hybrid-workers-part-2/)
- [azure攻击手法](https://cloudbrothers.info/en/azure-dominance-paths/)
- [如何寻找Azure上的越权攻击](https://docs.google.com/presentation/d/1vVpNezQ1uVS3_PQ_beYH-cQR6qrvGcMP8MWV7LA-nKU/mobilepresent?slide=id.p)
- [Azure PostgreSQL服务跨租户数据窃取](https://www.wiz.io/blog/wiz-research-discovers-extrareplica-cross-account-database-vulnerability-in-azure-postgresql/)
- [Azure synapse sudo提权](https://medium.com/tenable-techblog/microsoft-azure-synapse-pwnalytics-87c99c036291) [另一种方法](https://orca.security/resources/blog/synapse-local-privilege-escalation-vulnerability-spark/)
- [Azure Synapse Analytics ODBC RCE](https://orca.security/resources/blog/synlapse-critical-azure-synapse-analytics-service-vulnerability/)
- [Azure 利用docker remote api逃逸dynamics container sandbox](https://hencohen10.medium.com/microsoft-dynamics-container-sandbox-rce-via-unauthenticated-docker-remote-api-20-000-bounty-7f726340a93b)
- [Azure Fabric服务利用其数据收集agent的读写文件TOCTOU漏洞写入主机任意文件导致容器逃逸](https://unit42.paloaltonetworks.com/fabricscape-cve-2022-30137/)
- [Azure site recovery tool dll hijacking](https://medium.com/tenable-techblog/microsoft-azure-site-recovery-dll-hijacking-cd8cc34ef80c)
- [Azure SFX XSS](https://orca.security/resources/blog/fabrixss-vulnerability-azure-fabric-explorer/)
- [Azure Function容器逃逸](https://unit42.paloaltonetworks.com/azure-serverless-functions-security/)
- [Azure 使用CA证书进行驻留](https://posts.specterops.io/passwordless-persistence-and-privilege-escalation-in-azure-98a01310be3f)
- [使用azure outlook作为C2](https://github.com/boku7/azureOutlookC2)
- [Azure 4个服务的ssrf漏洞](https://orca.security/resources/blog/ssrf-vulnerabilities-in-four-azure-services/)
- [Azure AD B2C使用RSA公钥进行加密，若能获取用户公钥即可进行凭据伪造](https://www.praetorian.com/blog/azure-b2c-crypto-misuse-and-account-compromise/)
- [Azure Super FabriXss](https://orca.security/resources/blog/super-fabrixss-azure-vulnerability/)
- [Azure 使用Storage Account Contributor角色和共享密钥进行提权](https://orca.security/resources/blog/azure-shared-key-authorization-exploitation/)
- [利用Azure泄露的私钥伪造认证token](https://www.wiz.io/blog/storm-0558-compromised-microsoft-key-enables-authentication-of-countless-micr)
- [Azure HDinsight XSS漏洞](https://orca.security/resources/blog/cross-site-scripting-vulnerabilities-in-apache-services-azure-hd-insight/)
- [微软员工使用SAS Token分享Azure Storage中的数据，由于token权限过大导致泄露了38T隐私数据](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers)
- [通过爆破攻入Azure租户并渗透进其企业账户](https://posts.specterops.io/microsoft-breach-what-happened-what-should-azure-admins-do-da2b7e674ebc)
- [azure WireServer和HostGAPlugin中的敏感信息](https://cybercx.co.nz/blog/azure-ssrf-metadata/) [从 VM 内解密 VM 扩展的 protectedSettings 取出明文凭据](https://www.netspi.com/blog/technical-blog/cloud-pentesting/decrypting-vm-extension-settings-with-azure-wireserver)
- [利用azure WireServer和HostGAPlugin中的敏感信息从pod中进行逃逸](https://cloud.google.com/blog/topics/threat-intelligence/escalating-privileges-azure-kubernetes-services)
- [CosmosEscape: Taking Over Every Database in Azure Cosmos DB](https://www.wiz.io/blog/cosmosescape-taking-over-every-database-in-azure-cosmos-db)
- [Azure API Connections 背后是全球共享的 APIM 实例，ARM 令牌对所有连接具超级权限](https://binarysecurity.no/posts/2025/03/api-connections) [经未文档化的 DynamicInvoke 端点做路径穿越横跨到全球任意租户的连接凭据](https://www.binarysecurity.no/posts/2025/08/azures-weakest-link-part2)
- [滥用微软预授权第一方应用的权限链，从普通身份提权到 Entra ID 全局管理员](https://securitylabs.datadoghq.com/articles/i-spy-escalating-to-entra-id-global-admin)
- [Entra ID 管理单元处理缺陷可造出无法删除/修改的"不可变用户"，形成隐蔽持久化](https://securitylabs.datadoghq.com/articles/creating-immutable-users-entra-id-administrative-units)
- [CoPhish：把 Copilot Studio 当作 OAuth 同意钓鱼的合法外壳，授权页显示为微软可信域名](https://securitylabs.datadoghq.com/articles/cophish-using-microsoft-copilot-studio-as-a-wrapper)
- [仅凭 Storage 数据面权限对 Azure Blob 实施四种勒索（改密钥、改不可变策略、版本删除、生命周期规则）](https://securitylabs.datadoghq.com/articles/azure-blob-storage-ransomware-four-methods)
- [Entra Connect Sync 换新认证方式后，攻击者改为给同步 service principal 加凭据，条件访问对 SP 不生效导致攻击面反而扩大](https://specterops.io/blog/2025/06/09/update-dumping-entra-connect-sync-credentials)
- [用 Entra Connect 同步账号改写设备对象 userCertificate，伪造设备身份绕过条件访问并取回 Intune 下发证书](https://specterops.io/blog/2025/07/30/entra-connect-attacker-tradecraft-part-3)
- [利用嵌套应用认证（NAA）的代理换票机制，把管理门户令牌换成任意其他资源的访问令牌实现跨应用横向](https://specterops.io/blog/2025/08/13/going-for-brokering-offensive-walkthrough-for-nested-app-authentication) [用同一机制绕过条件访问，合规设备/MFA/位置限制全部失效](https://www.netspi.com/blog/technical-blog/cloud-pentesting/bypassing-microsoft-entra-conditional-access-policies-via-nested-app-authentication)
- [Azure Seamless SSO 的 Kerberos 票据在 cookie 失效后仍可换取云端令牌，把域内立足点变成持久云访问](https://specterops.io/blog/2025/12/11/azure-seamless-sso-when-cookie-theft-doesnt-cut-it)
- [支持 Entra ID 认证的 Azure 资源在未认证响应中泄露 tenant ID，可大规模把云资源归属到具体组织](https://www.netspi.com/blog/technical-blog/cloud-pentesting/azure-resource-attribution-via-tenant-id-enumeration)
- [Azure Load Testing 支持 JMeter JSR223/BeanShell 与 Locust Python，等于托管节点上任意代码执行，可读 IMDS 与 Key Vault](https://www.netspi.com/blog/technical-blog/cloud-pentesting/extracting-sensitive-information-azure-load-testing)
- [一条凭据穿透 Azure 五套互不相通的权限系统（ARM RBAC / Entra 角色 / 资源 ACL / 扩展 / 数据面）](https://www.sysdig.com/blog/no-single-pane-of-glass-anatomy-of-an-azure-permission-takeover)

### GCP

- [gcp dhcp takeover code exec](https://github.com/irsl/gcp-dhcp-takeover-code-exec)
- [GCP AppSheet SSRF](https://nechudav.blogspot.com/2021/12/ssrf-vulnerability-in-appsheet-google.html)
- [GCP metadata MITM escape](https://blog.champtar.fr/Metadata_MITM_root_EKS_GKE/)
- [GKE Autopilot Vulnerabilities](https://unit42.paloaltonetworks.com/gke-autopilot-vulnerabilities/)
- [EverNote SSRF leak GCP metadata](https://blog.neolex.dev/13/)
- [GCP IAM提权利用脚本](https://github.com/RhinoSecurityLabs/GCP-IAM-Privilege-Escalation)
- [GCP IAP认证绕过，攻击者使用被害者的Oauth Client ID和任意Secret创建IAP，当被害者访问攻击者的URL时在中间一次redirect时会泄露被害者的token](https://www.seblu.de/2021/12/iap-bypass.html)
- [GCP Dataflow虚机上JMX服务RCE](https://mbrancato.github.io/2021/12/28/rce-dataflow.html)
- [GCP ASM Istio多集群部署时，control plane会使用istio-system中的secret，其中保存了集群的kubeconfig，通过修改kubeconfig增加exec即可在control plane执行任意代码](https://lf.lc/vrp/203177829/)
- [GCP Cloud Shell命令注入](https://docs.google.com/document/d/1-TTCS6fS6kvFUkoJmX4Udr-czQ79lSUVXiWsiAED_bs/edit#) [另一个](https://bugra.ninja/posts/cloudshell-command-injection/)
- [利用Google客户端的APIKey访问隐藏API](https://www.ezequiel.tech/p/75k-google-services-mix-up.html)
- [GCP mysql数据库导出注入代码实现RCE](https://www.ezequiel.tech/2020/08/dropping-shell-in.html)
- [GCP redteam notes](https://gitlab.com/gitlab-com/gl-security/threatmanagement/redteam/redteam-public/red-team-tech-notes/-/tree/master/)
- [GCP SSH-in-browser sshkey注入](https://blog.stazot.com/ssh-key-injection-google-cloud/)
- [GCP cloud workstation窃取用户jwt token](https://blog.stazot.com/auth-bypass-in-google-cloud-workstations/)
- [GCP cloudbuild纵向提权](https://rhinosecuritylabs.com/gcp/iam-privilege-escalation-gcp-cloudbuild/) [另一种方法](https://orca.security/resources/blog/bad-build-google-cloud-build-potential-supply-chain-attack-vulnerability/)
- [GKE默认安装的日志服务fluentbit挂载了主机路径，可获取其他Pod的token进而提权](https://unit42.paloaltonetworks.com/google-kubernetes-engine-privilege-escalation-fluentbit-anthos/)
- [Google OAuth2 multilogin token无限续期](https://www.cloudsek.com/blog/compromising-google-accounts-malwares-exploiting-undocumented-oauth2-functionality-for-session-hijacking)
- [GKE权限配置错误（system:authenticated）导致集群被控](https://orca.security/resources/blog/sys-all-google-kubernetes-engine-risk-example/)
- [GCP Dataproc使用default vpc导致可被同vpc的虚机访问泄露数据](https://orca.security/resources/blog/unauthenticated-access-to-google-cloud-dataproc/)
- [GCP - LookOut: Discovering RCE and Internal Access on Looker](https://www.tenable.com/blog/google-looker-vulnerabilities-rce-internal-access-lookout) [looker git rce](https://flatt.tech/research/posts/remote-command-execution-in-google-cloud-with-single-directory-deletion/)
- [LeakyLooker：Looker Studio 九个跨租户漏洞，借"查看者凭据"数据源与计算字段实现 0-click 跨组织读写 BigQuery/Sheets](https://www.tenable.com/blog/leakylooker-google-cloud-looker-studio-vulnerabilities)
- [ImageRunner：只有 Cloud Run revision 编辑权限、没有 registry 权限的身份可借部署流程拉取账号内私有镜像](https://www.tenable.com/blog/imagerunner-a-privilege-escalation-vulnerability-impacting-gcp-cloud-run)
- [ConfusedComposer：Composer 安装自定义 PyPI 包时后台自动挂载高权限 Cloud Build 默认服务账号，环境更新权限即可提权](https://www.tenable.com/blog/confusedcomposer-a-privilege-escalation-vulnerability-impacting-gcp-composer)
- [Gemini Cloud Assist 可被云日志内容做提示注入，云审计日志成为向 AI 助手投毒的输入通道](https://www.tenable.com/blog/the-trifecta-how-three-new-gemini-vulnerabilities-in-cloud-assist-search-model-and-browsing)
- [自建多智能体系统在 GCP 沙箱内自主完成 SSRF→元数据窃取凭据→服务账号模拟→BigQuery 外泄的完整链路](https://unit42.paloaltonetworks.com/autonomous-ai-cloud-attacks)
- [公网暴露的 Cloud Functions/serverless 端点真实攻击场景与加固清单](https://cloud.google.com/blog/topics/threat-intelligence/exposed-cloud-functions-harden)

### 云上 AI 基础设施

- [使用恶意Pickle模型文件攻击huggingface并获取k8s集群权限](https://www.wiz.io/blog/wiz-and-hugging-face-address-risks-to-ai-infrastructure)
- [Azure microsofts ai healthcare chatbot service SSRF漏洞从metadata中获取token](https://www.tenable.com/blog/compromising-microsofts-ai-healthcare-chatbot-service)
- [Hijacking Azure Machine Learning Notebooks (via Storage Accounts)](https://www.netspi.com/blog/technical-blog/cloud-pentesting/hijacking-azure-machine-learning-notebooks/)
- [Azure Machine Learning (AML) 在训练任务时从存储桶拉取脚本可能存在权限提升漏洞](https://orca.security/resources/blog/azure-machine-learning-privilege-escalation/)
- [NVIDIAScape（CVE-2025-23266）：NVIDIA Container Toolkit 的 OCI hook 继承容器环境变量，三行 Dockerfile 即可逃逸拿宿主 root，影响所有 GPU 云](https://www.wiz.io/blog/nvidia-ai-vulnerability-cve-2025-23266-nvidiascape)
- [CVE-2024-0132 及其补丁绕过 CVE-2025-23359：NVIDIA Container Toolkit 挂载路径处理让恶意镜像读写宿主全盘](https://www.wiz.io/blog/nvidia-ai-vulnerability-deep-dive-cve-2024-0132)
- [NVIDIA Triton 推理服务器漏洞链（CVE-2025-23319/23320/23334），未认证远程接管模型推理服务](https://www.wiz.io/blog/nvidia-triton-cve-2025-23319-vuln-chain-to-ai-server)
- [ShadowMQ：不安全的 ZeroMQ+pickle 反序列化经代码复制扩散到 Llama Stack、TensorRT-LLM、vLLM、SGLang 等主流推理服务，形成系统性 RCE](https://www.oligo.security/blog/shadowmq-how-code-reuse-spread-critical-vulnerabilities-across-the-ai-ecosystem)
- [ShadowRay 2.0：暴露的 Ray 集群被 CVE-2023-48022 劫持成自传播僵尸网络](https://www.oligo.security/blog/shadowray-2-0-attackers-turn-ai-against-itself-in-global-campaign-that-hijacks-ai-into-self-propagating-botnet)
- [SGLang 推理框架多个 RCE（CVE-2026-3059/3060）：msgpack 与绑定地址缺陷](https://orca.security/resources/blog/sglang-llm-framework-rce-vulnerabilities)
- [Vertex AI SDK 用项目 ID+region 拼出可预测的暂存桶名且不校验归属，抢注该桶替换模型文件即可经 pickle 反序列化在托管租户内跨租户 RCE](https://unit42.paloaltonetworks.com/hijacking-vertex-ai-model)
- [模型命名空间复用：Hugging Face 上被删除/转让的 org 名可重新注册，Vertex AI、Azure AI Foundry 等按名称拉取模型的托管服务因此被投毒](https://unit42.paloaltonetworks.com/model-namespace-reuse)
- [LLMjacking 转向 DeepSeek：盗用云账号的模型调用权限转售算力，并先探测调用日志是否关闭](https://www.sysdig.com/blog/llmjacking-targets-deepseek)
- [Base44 vibe-coding 平台：凭非机密的 app_id 打未文档化的注册/验证端点即可绕过含 SSO 在内的全部认证](https://www.wiz.io/blog/critical-vulnerability-base44)

### 供应链与 CI/CD

- [针对azure的npm包供应链攻击](https://jfrog.com/blog/large-scale-npm-attack-targets-azure-developers-with-malicious-packages/)
- [大于3/4的app内置了AWS的aksk](https://symantec-enterprise-blogs.security.com/blogs/threat-intelligence/mobile-supply-chain-aws)
- [Azure CI/CD pipelines通过修改代码提交信息改变流水线环境变量的值](https://www.legitsecurity.com/blog/remote-code-execution-vulnerability-in-azure-pipelines-can-lead-to-software-supply-chain-attack)
- [github ci/cd构建产出物和日志中泄露token](https://unit42.paloaltonetworks.com/github-repo-artifacts-leak-tokens/)
- [利用GCP CloudBuild使用的pip安装参数--extra-index-url的安全缺陷实施供应链攻击 - The GCP Jenga Tower: Hacking Millions of Google’s Servers With a Single Package](https://vimeo.com/998899530)
- [OIDC 工作负载身份联合的三类致命错配：sub 通配、依赖用户可控 claim、PPE 与宽松联合策略叠加导致跨仓库越权取云凭据](https://unit42.paloaltonetworks.com/oidc-misconfigurations-in-ci-cd)
- [tj-actions/changed-files 事件复盘：从 reviewdog action 的 PPE 偷到 PAT，再改写全部 git tag 指向恶意 commit](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack)
- [GitHub Actions 安全实战：触发器与 pull_request_target、可写 token 与云 OIDC 信任的组合风险](https://www.binarysecurity.no/posts/2025/08/securing-gh-actions-part1) [下篇](https://www.binarysecurity.no/posts/2025/09/securing-gh-actions-part2)
- [大规模协同的 GitHub API 枚举与令牌滥用：泄露 token 从被扫描到被使用的时间窗](https://securitylabs.datadoghq.com/articles/coordinated-github-api-enumeration)
- [依赖冷却期（cooldown）作为对抗 npm/PyPI 抢注与账号劫持型投毒的工程化防御](https://securitylabs.datadoghq.com/articles/dependency-cooldowns)
- [Shai-Hulud：首个自我传播的 npm 蠕虫，专门劫持 CI/CD 流水线与密钥](https://www.sysdig.com/blog/shai-hulud-the-novel-self-replicating-worm-infecting-hundreds-of-npm-packages) [2.0 版：自复制包窃取 GitHub/npm/云凭据并自动建仓外带，波及数万仓库](https://securitylabs.datadoghq.com/articles/shai-hulud-2.0-npm-worm/)
- [AsyncAPI 经 GitHub Actions 的供应链攻陷路径复现](https://www.wiz.io/blog/m-red-team-asyncapi-supply-chain-compromise-via-github-actions) [被投毒 npm 包的凭据外泄链路](https://securitylabs.datadoghq.com/articles/compromised-asyncapi-npm-packages)

### 其他云与跨云技术

- [jwt token伪造](https://medium.com/@sajan.dhakate/exploiting-json-web-token-jwt-73d172b5bc02)
- [JWT token攻击手法](https://redhuntlabs.com/wp-content/uploads/2022/02/A-Practical-Guide-to-Attacking-JWT-JSON-Web-Tokens.pdf)
- [digitalocean k8s逃逸](https://www.4armed.com/blog/hacking-digitalocean-kubernetes/)
- [VMWare Workspace One Access SSRF](https://blog.assetnote.io/2022/01/17/workspace-one-access-ssrf/)
- [Hunting for bugs in VMware: View Planner and vRealize Business for Cloud](https://swarm.ptsecurity.com/hunting-for-bugs-in-vmware-view-planner-and-vrealize-business-for-cloud/)
- [Apiary SSRF to get Oracle Cloud Metadata](https://orca.security/resources/blog/oracle-server-side-request-forgery-ssrf-attack-metadata/)
- [Oracle Cloud Infrastructure (OCI) Code Editor CSRF文件上传](https://www.tenable.com/blog/remote-code-execution-on-oracle-cloud-shell-and-code-editor-integrated-services)
- [IBM cloud postgresql提权并控制集群](https://www.wiz.io/blog/hells-keychain-supply-chain-attack-in-ibm-cloud-databases-for-postgresql)
- [阿里云数据库服务容器逃逸](https://www.wiz.io/blog/brokensesame-accidental-write-permissions-to-private-registry-allowed-potential-r)
- [GCP Azure postgresql vulnerabilities](https://www.wiz.io/blog/the-cloud-has-an-isolation-problem-postgresql-vulnerabilities)
- [postgresql使用security definer提权](https://www.cybertec-postgresql.com/en/abusing-security-definer-functions/)
- [使用CDN绕过原站防护](https://blog.ryanjarv.sh/2022/03/16/bypassing-wafs-with-alternate-domain-routing.html)
- [bypass facebook 2FA](https://medium.com/pentesternepal/two-factor-authentication-bypass-on-facebook-3f4ac3ea139c)
- [云上VM攻击路径](https://unit42.paloaltonetworks.com/cloud-virtual-machine-attack-vectors/)
- [aws和azure默认安全比较](https://securitycafe.ro/2024/09/03/aws-vs-azure-a-secure-by-default-comparison/)
- [AWS、GCP、Azure无服务函数凭据窃取攻击](https://unit42.paloaltonetworks.com/serverless-authentication-cloud/)

### 威胁情报与真实入侵

- [Cloud security breaches and vulnerabilities 2021 in review](https://blog.christophetd.fr/cloud-security-breaches-and-vulnerabilities-2021-in-review/)
- [SCARLETEEL: Operation leveraging Terraform, Kubernetes, and AWS for data theft](https://sysdig.com/blog/cloud-breach-terraform-data-theft/)
- [AI 辅助的 AWS 入侵：从公开 S3 桶捡到 IAM 凭据起 8 分钟拿到管理员，改 Lambda 代码提权后转向 Bedrock 做 LLMjacking](https://www.sysdig.com/blog/ai-assisted-cloud-intrusion-achieves-admin-access-in-8-minutes)
- [JavaGhost：长期利用受害者 AWS 的过宽 IAM 权限白嫖 SES/WorkMail 发钓鱼，几乎不留恶意软件痕迹](https://unit42.paloaltonetworks.com/javaghost-cloud-phishing)
- [Jingle Thief：完全在 Microsoft 365 内活动的欺诈团伙，注册设备做长达 10 个月的持久化](https://unit42.paloaltonetworks.com/cloud-based-gift-card-fraud-campaign)
- [ROADtools 被国家级团伙纳入云攻击工具链：Entra ID 枚举、设备注册与令牌交换的实战 TTP](https://unit42.paloaltonetworks.com/roadtools-cloud-attacks)
- [2025 云告警趋势：攻击重心转向 IAM 滥用与数据外泄](https://unit42.paloaltonetworks.com/2025-cloud-security-alert-trends)
- [Cloud Threat Horizons H2 2025：UNC4899 用 SSH key 与长期 AK 打进 AWS/GCP，被 MFA-for-STS 挡住后转向窃取会话 cookie 改 CloudFront/S3 上的 JS](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h2-2025) [H1 2026](https://cloud.google.com/security/report/resources/cloud-threat-horizons-report-h1-2026)
- [针对 AWS 控制台的 AiTM 钓鱼活动跟踪](https://securitylabs.datadoghq.com/articles/behind-the-console-aws-aitm-phishing-campaign) [钓鱼套件与变现链路拆解](https://securitylabs.datadoghq.com/articles/behind-the-console-aws-aitm-phishing-kit-and-beyond)
- [云入侵一线记录：攻击者在 AWS 中建立多重持久化（新 IAM 用户、信任策略、Lambda 后门）的手法与检测点](https://securitylabs.datadoghq.com/articles/tales-from-the-cloud-trenches-the-attacker-doth-persist-too-much)

## 云原生工具
> 最后核对：2026-08

- [trivy - 云原生扫描工具](https://github.com/aquasecurity/trivy)
- [trivy-operator - k8s集群扫描（starboard 已被官方声明取代，不再接受新特性）](https://github.com/aquasecurity/trivy-operator)
- [tracee - 入侵检测](https://github.com/aquasecurity/tracee)
- [CDK - 容器逃逸](https://github.com/cdk-team/CDK)
- [ctrsploit - 容器逃逸](https://github.com/ctrsploit/ctrsploit)
- [kubesploit - k8s渗透远控](https://github.com/cyberark/kubesploit)
- [metarget - 云原生靶场](https://github.com/brant-ruan/metarget) [介绍](https://mp.weixin.qq.com/s/EULJgDrCvuq3DwUpGUskfQ)
- [kubernetes-goat - k8s靶场](https://github.com/madhuakula/kubernetes-goat)
- [kubeletctl](https://github.com/cyberark/kubeletctl)
- [kube-bench - 按 CIS Kubernetes Benchmark 检查集群配置](https://github.com/aquasecurity/kube-bench)
- [whaler - 从docker镜像推导出dockerfile](https://github.com/P3GLEG/Whaler) [dfimage](https://github.com/LanikSJ/dfimage)
- [runlike - 从运行的容器反推出启动命令](https://github.com/lavie/runlike)
- [dive - docker镜像分析工具](https://github.com/wagoodman/dive) [docker镜像分析](https://theartofmachinery.com/2021/03/18/reverse_engineering_a_docker_image.html)
- [krew - kubectl插件管理工具](https://github.com/kubernetes-sigs/krew/)
- [rakkess - kubectl权限检查工具](https://github.com/corneliusweig/rakkess)（停更 2023-04）
- [pacu - AWS后渗透工具](https://rhinosecuritylabs.com/aws/pacu-open-source-aws-exploitation-framework/)
- [gcphound - GCP渗透工具](https://desi-jarvis.medium.com/gcphound-a-swiss-army-knife-offensive-toolkit-for-google-cloud-platform-gcp-fb9e18b959b4)
- [cloudgoat - aws靶场](https://github.com/RhinoSecurityLabs/cloudgoat) [使用样例](https://dhiyaneshgeek.github.io/cloud/security/2022/06/15/aws-misconfigurations/)
- 云资源关系可视化
	- [awspx](https://github.com/FSecureLABS/awspx)（停更 2022-10）
	- [Stormspotter](https://github.com/Azure/Stormspotter)（停更 2024-01）
	- [Cartography - CNCF 项目，用 Neo4j 把云资产与其关系建成图，可替代已停更的 awspx / Stormspotter](https://github.com/cartography-cncf/cartography)
- [kubectl-trace - 在k8s集群中执行bpf](https://github.com/iovisor/kubectl-trace)
- [kube-prompt - kubectl交互式工具](https://github.com/c-bata/kube-prompt)
- [TerraformGoat - 利用terraform构建公有云靶场环境](https://github.com/HXSecurity/TerraformGoat)（停更 2022-11）
- [k9s - k8s终端UI工具](https://github.com/derailed/k9s/)
- [kuboard-spray - k8s图形化安装](https://github.com/eip-work/kuboard-spray)
- [kubeeye - k8s审计工具](https://github.com/kubesphere/kubeeye)
- 镜像 SBOM 分析与漏洞扫描（kubeclarity 与其接班的 openclarity 均已归档，改用下面两个）
	- [syft - 生成容器镜像/文件系统的 SBOM](https://github.com/anchore/syft)
	- [grype - 基于 SBOM 的漏洞扫描](https://github.com/anchore/grype)
- [rbac-police - k8s提权检查](https://github.com/PaloAltoNetworks/rbac-police)（已归档 2025-03，同类见下方 KubiScan 与 rbac-tool）
- [ScoutSuite - 云安全审计工具，支持亚马逊、微软、谷歌、阿里](https://github.com/nccgroup/ScoutSuite)
- [contrast - 机密计算容器（Constellation 已归档 2026-01，开发转入本项目）](https://github.com/edgelesssys/contrast)
- [cloudfox - 云环境攻击面分析](https://github.com/BishopFox/cloudfox)
- [prowler - aws安全检查监控工具](https://github.com/prowler-cloud/prowler)
- [cf - 云环境渗透框架](https://github.com/teamssix/cf)
- [vesta - 云原生漏洞扫描工具](https://github.com/kvesta/vesta)
- [docker-qemu - run qemu in docker](https://github.com/tianon/docker-qemu)
- [kubeletmein - 利用云厂商的metadata服务获取kubelet凭证](https://github.com/4ARMED/kubeletmein)
- [KubiScan - k8s安全扫描工具](https://github.com/cyberark/KubiScan)
- [veinmind - 容器安全工具集](https://github.com/chaitin/veinmind-tools)（停更 2024-01）
- [tetragon - 基于ebpf的安全监控工具](https://github.com/cilium/tetragon)
- [GATOR - GCP利用工具](https://github.com/anrbn/GATOR)（停更 2024-06）
- [rbac-tool - rbac分析可视化工具](https://github.com/alcideio/rbac-tool)
- [RedCloud-OS - AWS,Azure,GCP渗透虚机](https://github.com/RedTeamOperations/RedCloud-OS)
- [Azure JWT token工具](https://github.com/rvrsh3ll/TokenTactics)
- [云原生靶场](https://github.com/iknowjason/Awesome-CloudSec-Labs)
- [vArmor - 字节开源的云原生加固组件](https://github.com/bytedance/vArmor)
- [libkrun - 为oci runtime提供微虚机隔离支持](https://github.com/containers/libkrun)
- [KubeHound - k8s集群攻击路径图](https://github.com/DataDog/KubeHound) [介绍](https://securitylabs.datadoghq.com/articles/kubehound-identify-kubernetes-attack-paths/)
- [DockerRegistryGrabber - 列出docker registry中的镜像](https://github.com/Syzik/DockerRegistryGrabber)（停更 2024-04）
- [MTKPI - k8s渗透镜像](https://github.com/r0binak/MTKPI)
- [kubetcd - 通过修改etcd中的记录实施攻击](https://github.com/nccgroup/kubetcd) [文章](https://research.nccgroup.com/2023/11/07/post-exploiting-a-compromised-etcd-full-control-over-the-cluster-and-its-nodes/)（停更 2024-05）
- [auger - 解码etcd中的存储数据（已迁到 etcd-io 组织）](https://github.com/etcd-io/auger)
- [kubefuzz - 通过对资源yaml变异来验证admission controller（原仓库已归档，迁至 kolteq）](https://github.com/kolteq/kubefuzz)
- [ADOKit - Azure DevOps渗透工具](https://github.com/rvrsh3ll/ADOKit)
- [kyverno - k8s细粒度安全规则配置插件](https://github.com/kyverno/kyverno)
- [cloudsploit - 云安全态势分析工具，根据账户凭证分析在使用云服务时出现的不安全配置](https://github.com/aquasecurity/cloudsploit)
- [kubesec - k8s资源安全扫描](https://github.com/controlplaneio/kubesec)
- [ebpf-attacks - 绕过云原生安全检测](https://github.com/Vali-Cyber/ebpf-attacks/) [video](https://cloudnativesecurityconna24.sched.com/event/1dCUy/evasive-maneuvers-strategies-to-overcome-runtime-detection-tools-amit-schendel-armo)（停更 2024-01）
- [cncf fuzzer - 云原生fuzzer](https://github.com/cncf/cncf-fuzzing) [blog](https://www.cncf.io/blog/2022/06/28/improving-security-by-fuzzing-the-cncf-landscape/)
- [camblet - 基于内核模块的进程间mtls实现](https://github.com/cisco-open/camblet)（已归档 2024-06，无接班项目）
- [mint - 镜像自动化裁剪工具](https://github.com/mintoolkit/mint)
- [Stratus Red Team - 云上的 Atomic Red Team，每个技术对应 MITRE ATT&CK for Cloud，可在 AWS/Azure/GCP/K8s 上一键复现攻击行为](https://github.com/DataDog/stratus-red-team)
- [Peirates - 从 Pod 内发起的 K8s 后渗透交互式框架，MITRE ATT&CK 已将其收录为 S0683](https://github.com/inguardians/peirates)
- [kdigger - 容器内上下文发现与逃逸面探测](https://github.com/quarkslab/kdigger)
- [BloodHound CE - 攻击路径分析，已支持 Azure / Entra ID](https://github.com/SpecterOps/BloodHound)
- [ROADtools - Entra ID 枚举与令牌操作的事实标准工具](https://github.com/dirkjanm/ROADtools)
- [Cloud Console Cartographer - 把 AWS 控制台产生的海量 API 日志还原成人类实际做了什么，用于取证](https://github.com/Permiso-io-tools/CloudConsoleCartographer)
- [KubeArmor - CNCF 沙盒项目，基于 BPF-LSM/AppArmor 做运行时强制（而非仅检测），与 Falco/Tetragon/Tracee 互补](https://github.com/kubearmor/KubeArmor)
- [security-profiles-operator - K8s SIG 官方项目，自动录制并下发 seccomp/SELinux/AppArmor profile](https://github.com/kubernetes-sigs/security-profiles-operator)
- 凭据与密钥泄露检测
	- [TruffleHog - 扫描代码与历史提交中的活跃凭据并验证有效性](https://github.com/trufflesecurity/trufflehog)
	- [Gitleaks - git 仓库密钥扫描](https://github.com/gitleaks/gitleaks)
	- [detect-secrets - 以基线方式管理仓库中的密钥告警](https://github.com/Yelp/detect-secrets)
- AI 模型文件与序列化攻击检测
	- [fickling - pickle 反编译与恶意 payload 静态检测](https://github.com/trailofbits/fickling)
	- [picklescan - Hugging Face 在用的 pickle 扫描器](https://github.com/mmaitre314/picklescan)
	- [modelscan - 检测 H5/Pickle/SavedModel 等模型格式中的序列化攻击](https://github.com/protectai/modelscan)
	- [garak - LLM 漏洞扫描器](https://github.com/NVIDIA/garak)
- 供应链与镜像
	- [Copacetic - CNCF 沙盒项目，不重新构建即可直接给容器镜像打补丁](https://github.com/project-copacetic/copacetic)
	- [cosign - 容器镜像与制品签名验签](https://github.com/sigstore/cosign)
	- [osv-scanner - osv.dev 官方扫描器](https://github.com/google/osv-scanner)
	- [OpenSSF Scorecard - 评估开源依赖的供应链安全实践](https://github.com/ossf/scorecard)
	- [witness - in-toto 生态的构建证明生成与校验框架](https://github.com/in-toto/witness)

## CVE
> 最后核对：2026-08

- [CVE-2015-2925: 利用kernel bind mount漏洞逃逸](https://github.com/kagami/docker_cve-2015-2925)
- [CVE-2018-6574: go get rce](https://github.com/neargle/Go-Get-RCE-CVE-2018-6574-POC)
- [CVE-2017-1002101: k8s subpath mount符号链接逃逸](http://blog.nsfocus.net/cve-2017-1002101/) [POC](https://github.com/bgeesaman/subpath-exploit)
- [CVE-2018-15664: docker cp symlink-race attack](http://mayoterry.com/index.php/archives/69.html) [POC](https://github.com/Metarget/cloud-native-security-book/tree/main/code/0302-%E5%BC%80%E5%8F%91%E4%BE%A7%E6%94%BB%E5%87%BB/02-CVE-2018-15664/symlink_race)
- [CVE-2018-1002100 CVE-2019-1002101: kubectl cp路径穿越](https://unit42.paloaltonetworks.com/disclosing-directory-traversal-vulnerability-kubernetes-copy-cve-2019-1002101/) [CVE-2018-1002100](https://hansmi.ch/articles/2018-04-openshift-s2i-security)
- [CVE-2018-1002105: k8s apiserver <=> kubelet连接保持提权漏洞](https://paper.seebug.org/757/#1)
- [CVE-2019-5736: docker runc覆盖逃逸](https://unit42.paloaltonetworks.com/breaking-docker-via-runc-explaining-cve-2019-5736/) [POC](https://github.com/BBRathnayaka/POC-CVE-2019-5736)
- [CVE-2019-9512: HTTP/2 DOS](https://github.com/Metarget/cloud-native-security-book/tree/main/code/0404-K8s%E6%8B%92%E7%BB%9D%E6%9C%8D%E5%8A%A1%E6%94%BB%E5%87%BB)
- [CVE-2019-9946: k8s 利用hostport进行中间人攻击](http://blog.champtar.fr/CVE-2019-9946/)
- [CVE-2019-13139: docker build exec](https://staaldraad.github.io/post/2019-07-16-cve-2019-13139-docker-build/)
- [cve-2019-11247: 通过访问namespace api endpoint，越权增删改查全局CRD资源](https://www.stackrox.io/blog/how-to-remediate-kubernetes-security-vulnerability-cve-2019-11247/)
- [CVE-2019-11250: Bearer tokens are revealed in logs](https://github.com/kubernetes/kubernetes/issues/81114) [后续](https://hackerone.com/reports/952771)
- [CVE-2019-11253: Kubernetes API Server YAML Parsing Remote DOS](https://gist.github.com/bgeesaman/0e0349e94cd22c48bf14d8a9b7d6b8f2)
- [CVE-2019-14271: docker cp libnss_files.so escape](https://unit42.paloaltonetworks.com/docker-patched-the-most-severe-copy-vulnerability-to-date-with-cve-2019-14271/) [POC](https://github.com/Metarget/cloud-native-security-book/tree/main/code/0302-%E5%BC%80%E5%8F%91%E4%BE%A7%E6%94%BB%E5%87%BB/03-CVE-2019-14271)
- [CVE-2019-16884: AppArmor bypass via malicious image](https://github.com/opencontainers/runc/issues/2128)
- [CVE-2019–18801: envoy heap overflow](https://blog.envoyproxy.io/exploiting-an-envoy-heap-vulnerability-96173d41792)
- [CVE-2019-1002101: kubectl cp没有处理好符号链接导致任意文件写](https://unit42.paloaltonetworks.com/disclosing-directory-traversal-vulnerability-kubernetes-copy-cve-2019-1002101/) [POC](https://github.com/brompwnie/CVE-2019-1002101-Helpers)
- [CVE-2020-8554: k8s service流量劫持](https://unit42.paloaltonetworks.com/cve-2020-8554/) [POC](https://hackerone.com/reports/764986)
- [CVE-2020-8555: k8s controller SSRF](https://medium.com/@BreizhZeroDayHunters/when-its-not-only-about-a-kubernetes-cve-8f6b448eafa8) [其他](https://hackerone.com/reports/776017)
- [CVE-2020-8557: Node disk DOS by writing to container /etc/hosts](https://github.com/kubernetes/kubernetes/issues/93032) [其他](https://hackerone.com/reports/867699)
- [CVE-2020-8558: route_localnet漏洞](https://github.com/tabbysable/POC-2020-8558)
- [CVE-2020-8559: 恶意kubelet返回302给apiserver，控制node的攻击者可在任意pod中执行代码](https://github.com/tdwyer/CVE-2020-8559) [分析](http://blog.nsfocus.net/cve-2020-8559/)
- [CVE-2020-8561: k8s apiserver SSRF](https://hackerone.com/reports/941178) [公告](https://groups.google.com/g/kubernetes-security-announce/c/RV2IhwcrQsY)
- [CVE-2020-10749: 利用ipv6路由广播实施k8s中间人攻击](https://github.com/knqyf263/CVE-2020-10749)
- [CVE-2020-14343: k8s test-infra yaml.load exec](https://hackerone.com/reports/1051192)
- [CVE-2020-15157: container image SSRF](https://darkbit.io/blog/cve-2020-15157-containerdrip)
- [CVE-2020-15257: containerd-shim abstract namespace unix socket](https://research.nccgroup.com/2020/12/10/abstract-shimmer-cve-2020-15257-host-networking-is-root-equivalent-again/) [POC1](https://github.com/nccgroup/abstractshimmer) [POC2](https://www.cdxy.me/?p=837)
- [CVE-2021-3121: Out Of Bounds in protobuf unmarshalling](https://hackerone.com/reports/1073363)
- [CVE-2021-3847: overlayfs文件安全属性拷贝问题](https://www.openwall.com/lists/oss-security/2021/10/14/3)
- [CVE-2021-21284: docker使用--userns-remap时，容器中的root用户如果能够修改`/var/lib/docker/<remapping>`则可以提权](https://github.com/moby/moby/security/advisories/GHSA-7452-xqpj-6rpc)
- [CVE-2021-25738: k8s java client parse yaml exec](https://j0vsec.com/post/cve-2021-25738/) [POC](https://github.com/jordyv/poc-snakeyaml)
- [CVE-2021-25741: k8s subpath mount符号链接条件竞争逃逸](https://github.com/Betep0k/CVE-2021-25741) [文章1](https://sysdig.com/blog/cve-2021-25741-kubelet-falco/) [文章2](https://security.googleblog.com/2021/12/exploring-container-security-storage.html)
- [CVE-2021-25742: k8s ingress-nginx read local file](https://hackerone.com/reports/1249583) [文章](https://blog.lightspin.io/kubernetes-nginx-ingress-controller-vulnerabilities)
- [CVE-2021-30465: docker runc mount TOCTOU](https://www.kingkk.com/2021/06/runc%E5%AE%B9%E5%99%A8%E9%80%83%E9%80%B8%E6%BC%8F%E6%B4%9E%E5%88%86%E6%9E%90%EF%BC%88CVE-2021-30465%EF%BC%89/) [其他](https://hackmd.io/@mauilion/By2CV2MtO)
- [CVE-2021-41091: 利用/var/lib/docker下setuid程序提权](https://nvd.nist.gov/vuln/detail/CVE-2021-41091) [公告](https://github.com/moby/moby/security/advisories/GHSA-3fwx-pjgw-3558) [利用](https://www.cyberark.com/resources/threat-research-blog/how-docker-made-me-more-capable-and-the-host-less-secure)
- [CVE-2021-43784: runc netlink message int16 overflow](https://bugs.chromium.org/p/project-zero/issues/detail?id=2241)
- [CVE-2022-0492: 利用unshare+cgroup逃逸](https://unit42.paloaltonetworks.com/cve-2022-0492-cgroups/) [分析](http://terenceli.github.io/%E6%8A%80%E6%9C%AF/2022/03/06/cve-2022-0492)
- [CVE-2022-0847: dirty-pipe container escape](https://securitylabs.datadoghq.com/articles/dirty-pipe-container-escape-poc/) [POC](https://github.com/DataDog/security-labs-pocs/tree/main/proof-of-concept-exploits/dirtypipe-container-breakout)
- [CVE-2022-21701: istio gateway提权不完全分析之模板覆盖](http://noahblog.360.cn/abuse-gateway-api-attack-kubernetes/) [yaml多行注释](https://yaml-multiline.info/)
- [CVE-2022-23648: containerd cri plugin容器镜像路径穿越漏洞](https://bugs.chromium.org/p/project-zero/issues/detail?id=2244)
- [CVE-2022-39253: 利用git漏洞实现docker build读取宿主机任意文件](https://github.com/noirfate/docker-cve-2022-39253-poc)
- [CVE-2022-4886: k8s ingress-nginx-controller pec.rules.http.paths.path RCE](https://hackerone.com/reports/1620702)
- [CVE-2023-5044: k8s nginx.ingress.kubernetes.io/permanent-redirect RCE](https://hackerone.com/reports/2039464)
- [CVE-2024-21626: runc leak fd workdir escape](https://github.com/opencontainers/runc/security/advisories/GHSA-xr7r-f8xq-vfvv)
- [gitRepo容器逃逸漏洞](https://irsl.medium.com/sneaky-write-hook-git-clone-to-root-on-k8s-node-e38236205d54)
- [CVE-2024-23651: Leaky Vessels之一，BuildKit `RUN --mount=type=cache` 在校验source目录与真正mount之间存在TOCTOU，恶意Dockerfile竞态植入符号链接即可把宿主任意路径挂进构建容器](https://github.com/moby/buildkit/security/advisories/GHSA-m3r6-h7wv-7xxv) [检测工具](https://github.com/snyk/leaky-vessels-static-detector)
- [CVE-2024-23652: BuildKit清理`RUN --mount`临时挂载点时不校验路径中的符号链接，可诱导其沿链接删除宿主任意文件](https://github.com/moby/buildkit/security/advisories/GHSA-4v98-7qmw-rqr8)
- [CVE-2024-23653: BuildKit交互式容器API未校验`StartRequest.SecurityMode`的entitlement，自定义LLB frontend可在构建期拉起特权容器逃逸](https://github.com/moby/buildkit/security/advisories/GHSA-wr6v-9f75-vh2g) [分析](https://www.wiz.io/blog/leaky-vessels-container-escape-vulnerabilities)
- [CVE-2024-3154: CRI-O允许经Pod annotation注入任意systemd属性（`org.systemd.property.*`），在节点上以root触发命令执行](https://github.com/cri-o/cri-o/security/advisories/GHSA-2cgq-h8xw-2v5j)
- [CVE-2024-5154: CRI-O生成挂载信息时跟随容器内`etc`符号链接，恶意镜像可在宿主创建或覆写mtab等文件](https://github.com/cri-o/cri-o/security/advisories/GHSA-j9hf-98c3-wrm8)
- [CVE-2024-3177: ServiceAccount准入插件未校验`envFrom`，Pod可绕过enforce-mountable-secrets策略引用不允许挂载的Secret](https://discuss.kubernetes.io/t/security-advisory-cve-2024-3177-bypassing-mountable-secrets-policy-imposed-by-the-serviceaccount-admission-plugin/27905)
- [CVE-2024-5321: k8s Windows节点容器日志目录权限过宽，BUILTIN\Users可读、Authenticated Users可改容器日志](https://github.com/kubernetes/kubernetes/issues/126161)
- [CVE-2024-41110: Docker Engine在2019年修复的AuthZ绕过于v19.03+回归，`Content-Length: 0`请求让daemon把无body的请求转给授权插件导致鉴权绕过](https://github.com/moby/moby/security/advisories/GHSA-v23v-6jw2-98fq)
- [CVE-2024-7646: ingress-nginx注解校验可被回车符绕过，能创建Ingress者可注入任意NGINX配置并窃取controller的ServiceAccount凭据](https://groups.google.com/g/kubernetes-security-announce/c/a1__cKjWkfA) [分析](https://www.armosec.io/blog/cve-2024-7646-ingress-nginx-annotation-validation-bypass)
- [CVE-2024-45310: runc的`os.MkdirAll`在两容器共享volume时存在竞态，可在宿主任意位置创建空文件或目录](https://github.com/opencontainers/runc/security/advisories/GHSA-jfvp-7x6p-h2pv)
- [CVE-2024-0132: NVIDIA Container Toolkit挂载文件进容器时存在TOCTOU，特制镜像可让宿主目录被挂进容器实现完整逃逸](https://github.com/NVIDIA/nvidia-container-toolkit/security/advisories/GHSA-mjjw-553x-87pq)
- [CVE-2024-0133: NVIDIA Container Toolkit默认模式下特制镜像可在宿主文件系统创建空文件，构成数据篡改原语](https://github.com/NVIDIA/nvidia-container-toolkit/security/advisories/GHSA-f748-7hpg-88ch)
- [CVE-2024-10220: kubelet的in-tree gitRepo卷未校验仓库路径与revision，有建Pod权限者可在节点上以kubelet权限执行任意命令](https://discuss.kubernetes.io/t/security-advisory-cve-2024-10220-arbitrary-command-execution-through-gitrepo-volume/30571)
- [CVE-2024-8676: CRI-O恢复CRIU checkpoint时未校验归档结构，恶意checkpoint可获得节点任意访问权](https://github.com/cri-o/cri-o/security/advisories/GHSA-7p9f-6x8j-gxxp)
- [CVE-2024-9042: k8s Windows节点`nodes/*/logs/query`接口把pattern参数拼进PowerShell `Where-Object -Match '%s'`，可用单引号闭合实现命令注入](https://github.com/advisories/GHSA-vv39-3w5q-974q) [复现](https://blog.amberwolf.com/blog/2025/january/reproducing-cve-2024-9042---command-injection-in-windows-kubernetes-nodes/)
- [CVE-2024-40635: containerd对`UID:GID`做32位有符号解析，超INT32_MAX的User整数回绕成UID 0，容器以root运行](https://github.com/containerd/containerd/security/advisories/GHSA-265r-hfxg-fhmg)
- [CVE-2024-25621: containerd以0711/0755创建`/var/lib/containerd`与CRI运行目录，宿主本地用户可读metadata/content store造成提权](https://github.com/containerd/containerd/security/advisories/GHSA-pwhc-rpq9-4c8w)
- [CVE-2025-0426: 向kubelet未鉴权只读端点大量发送checkpoint请求写满节点磁盘，造成节点级拒绝服务](https://github.com/advisories/GHSA-jgfp-53c3-624w)
- [CVE-2025-23359: NVIDIA Container Toolkit对CVE-2024-0132的补丁不完整，同样的TOCTOU竞态仍可被利用](https://github.com/advisories/GHSA-4hmh-pm5p-9j7j)
- [CVE-2025-24965: crun的krun handler处理`.krun_config.json`时跟随符号链接逃出容器rootfs，恶意镜像可在宿主创建或覆写文件](https://github.com/containers/crun/security/advisories/GHSA-f42g-r5jj-qh4j)
- [CVE-2025-1767: kubelet的gitRepo卷未限制仓库来源为远程URL，可克隆同节点其他Pod的本地git仓库读取内容](https://github.com/advisories/GHSA-3wgm-2gw2-vh5m) [issue](https://github.com/kubernetes/kubernetes/issues/130786)
- [CVE-2025-1974: IngressNightmare核心，ingress-nginx admission controller未鉴权且会用`nginx -t`校验注入的配置，未认证攻击者可远程RCE接管整个集群](https://github.com/advisories/GHSA-mgvx-rpfc-9mpv) [POC](https://github.com/hakaioffsec/IngressNightmare-PoC)
- [CVE-2025-1097 CVE-2025-1098 CVE-2025-24514: ingress-nginx的`auth-tls-match-cn`、mirror类注解、`auth-url`三处未净化导致NGINX配置注入](https://www.wiz.io/blog/ingress-nginx-kubernetes-vulnerabilities)
- [CVE-2025-24513: ingress-nginx的auth secret文件路径处理存在目录穿越，可读取controller容器内非预期路径的文件](https://github.com/advisories/GHSA-242m-6h72-7hgp)
- [CVE-2025-47290: containerd 2.1.0镜像pull解包阶段存在TOCTOU，特制镜像可任意修改宿主文件系统](https://github.com/containerd/containerd/security/advisories/GHSA-cm76-qm8v-3j95)
- [CVE-2025-47291: containerd CRI未把user-namespaced容器放进Kubernetes cgroup层级，资源限制失效可拖垮节点](https://github.com/containerd/containerd/security/advisories/GHSA-cxfp-7pvr-95ff)
- [CVE-2025-4563: NodeRestriction只在Pod status更新时校验DRA resource claim，创建阶段漏校验，被控节点可用mirror Pod访问未授权动态资源](https://groups.google.com/g/kubernetes-security-announce/c/Zv84LMRuvMQ)
- [CVE-2025-53547: Helm更新依赖时把Chart.yaml字段写入Chart.lock，若Chart.lock是指向`.bashrc`的符号链接即可写入并触发本地代码执行](https://github.com/helm/helm/security/advisories/GHSA-557j-xg8c-q2mm)
- [CVE-2025-23266: NVIDIAScape，NVIDIA Container Toolkit的`enable-cuda-compat` OCI hook继承容器环境变量，三行Dockerfile设`LD_PRELOAD`即可让特权hook加载恶意so拿宿主root](https://github.com/advisories/GHSA-vmg3-7v43-9g23)
- [CVE-2025-23267: NVIDIA Container Toolkit的`update-ldcache` hook未做链接解析防护，特制镜像可跟随符号链接篡改宿主文件](https://github.com/advisories/GHSA-67jc-hmvg-q4c7) [分析](https://zeropath.com/blog/cve-2025-23267-nvidia-container-toolkit-link-following-vulnerability)
- [CVE-2025-9074: Docker Desktop把未鉴权的Engine API暴露在容器可达的内网地址（默认192.168.65.7:2375），容器内一次HTTP请求即可挂载宿主盘接管主机，开启ECI也无效](https://nvd.nist.gov/vuln/detail/CVE-2025-9074) [POC](https://github.com/PtechAmanja/CVE-2025-9074-Docker-Desktop-Container-Escape)
- [CVE-2025-31133: runc实现maskedPaths时把`/dev/null`当遮蔽源，用符号链接替换后可让runc以读写方式挂载`core_pattern`、`sysrq-trigger`等procfs文件实现逃逸](https://github.com/opencontainers/runc/security/advisories/GHSA-9493-h29p-rfm2) [技术综述](https://www.cncf.io/blog/2025/11/28/runc-container-breakout-vulnerabilities-a-technical-overview/)
- [CVE-2025-52565: runc把`/dev/pts/$n`挂到`/dev/console`时校验不足，且该挂载早于maskedPaths生效，可重定向到受保护的procfs文件获得写权限](https://github.com/opencontainers/runc/security/advisories/GHSA-qw9x-cqr3-wc7r)
- [CVE-2025-52881: runc写LSM标签等操作可被共享挂载竞态重定向到攻击者控制的procfs路径，既绕过SELinux/AppArmor又构成任意写原语](https://github.com/opencontainers/runc/security/advisories/GHSA-cgrx-mc8f-2prm) [分析](https://www.sysdig.com/blog/runc-container-escape-vulnerabilities)
- [CVE-2025-64329: containerd CRI Attach实现存在goroutine泄漏，反复`kubectl attach`即可耗尽宿主内存](https://github.com/containerd/containerd/security/advisories/GHSA-m6hq-p25p-ffr2)
- [CVE-2026-26308: Envoy RBAC header匹配在多值header场景下拼接求值，构造多值请求头即可绕过基于header的授权策略（Istio同步受影响）](https://github.com/envoyproxy/envoy/security/advisories/GHSA-ghc4-35x6-crw5)
- [CVE-2026-31837: Istio的JWKS Resolver解析失败时回退到硬编码默认密钥，JWT校验可被伪造令牌绕过](https://github.com/istio/istio/security/advisories/GHSA-v75c-crr9-733c)
- [CVE-2026-33413: etcd多个API存在认证与授权绕过，可在对外暴露gRPC的集群中被未授权调用](https://github.com/etcd-io/etcd/security/advisories/GHSA-q8m4-xhhv-38mg)
- [CVE-2026-33747: BuildKit的恶意自定义frontend可诱导文件操作逃出BuildKit存储根目录，读写宿主非预期路径](https://github.com/moby/buildkit/security/advisories/GHSA-4c29-8rgm-jvjj)
- [CVE-2026-34040: Moby对CVE-2024-41110的修复不完整，超大请求体同样能让daemon绕过AuthZ插件的鉴权决策](https://github.com/moby/moby/security/advisories/GHSA-x744-4wpc-v9h2)
- [CVE-2026-46680: containerd把无法解析为32位整数的数字型User当用户名处理，镜像自带的`/etc/passwd`可把它映射到root，从而绕过runAsNonRoot](https://github.com/containerd/containerd/security/advisories/GHSA-fqw6-gf59-qr4w)
- [CVE-2026-53488: containerd CRI把镜像config里的LABEL未经校验传播到容器标签，消费标签的插件以宿主root执行其中内容，拉一个恶意镜像即拿宿主](https://github.com/containerd/containerd/security/advisories/GHSA-xhf5-7wjv-pqxp)
- [CVE-2026-53492: containerd在CRI checkpoint恢复时信任checkpoint元数据里的CDI注解，有建Pod权限者可借此把宿主设备走私进容器](https://github.com/containerd/containerd/security/advisories/GHSA-33vj-92qq-66hc)

## OWASP Kubernetes Top 10 and CNCF projects
> 最后核对：2026-08
> https://owasp.org/www-project-kubernetes-top-ten/
> https://www.cncf.io/project-metrics/
> https://www.cncf.io/reports/

以下按 2025 版编号整理。相比 2022 版的主要变化：原 K03（过宽 RBAC）升到 K02、原 K08（Secrets）升到 K03、原 K07（网络分段）升到 K05、原 K06（认证）降到 K09、原 K05（日志）降到 K10；原 K09 与 K10 合并为新 K07；新增 K06（组件过度暴露）与 K08（从集群横移到云）；原 K02（供应链）整条移出 Top 10，相关项目挪到本节末尾单列。

### [K01: Insecure Workload Configurations](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K01-Insecure-Workload-Configurations)
#### 安全配置建议
- 不以root运行
- 使用只读根文件系统
- 不使用特权容器
- 使用资源限制
- 不允许提权
#### CNCF相关项目
- [Kyverno](https://github.com/kyverno/kyverno)
CNCF毕业项目（2026-03毕业），是一个为云原生平台工程团队设计的策略引擎。它通过策略即代码实现安全性、自动化、合规性和治理
- [Falco](https://github.com/falcosecurity/falco)
CNCF毕业项目，是一个针对Linux操作系统的云原生运行时的安全工具。旨在实时检测和警报异常行为和潜在安全威胁
- [OPA](https://github.com/open-policy-agent/opa)
CNCF毕业项目，是一个开源的通用策略引擎，能够在整个技术栈中实现统一的、上下文感知的策略执行
- [Kubescape](https://github.com/kubescape/kubescape)
CNCF孵化项目（2025-01由沙盒升入孵化），是一个开源的Kubernetes安全平台，提供从左到右覆盖整个开发和部署生命周期的全面安全保障。它提供加固、态势管理和运行时安全功能
- [Kubewarden](https://github.com/kubewarden)
CNCF沙盒项目，是一个Kubernetes的策略引擎。策略可以使用常规编程语言或DSL编写，编译成WebAssembly模块后通过传统的容器注册表分发
- [KubeArmor](https://github.com/kubearmor/KubeArmor)
CNCF沙盒项目，基于BPF-LSM/AppArmor在运行时对工作负载做强制约束（而非仅检测），与Falco这类检测型工具互补
- [Confidential Containers](https://github.com/confidential-containers)
CNCF孵化项目，利用可信执行环境运行Pod，使宿主机管理员也无法读取工作负载内存

### [K02: Overly Permissive Authorization Configurations](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K02-Overly-Permissive-Authorization-Configurations)
#### 安全配置建议
- 尽可能减少最终用户对集群的直接访问
- 不要在集群外使用`Service Account Token`
- 避免自动挂载默认`Service Account Token`
- 审计与已安装的第三方组件的RBAC配置
- 部署中心化的策略管理以检测和阻止风险RBAC权限
- 利用`Rolebindings`将权限范围限制在特定命名空间，而不是`cluster-wide`RBAC政策
- 遵循Kubernetes官方[RBAC最佳实践](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- 遵循最小权限原则
#### CNCF相关项目
- Kyverno
- Falco
- OPA
- [Keycloak](https://github.com/keycloak/keycloak)
CNCF孵化项目，为应用程序添加身份验证并以最小的努力保护服务，提供用户联邦认证、强身份验证、用户管理、细粒度授权等功能

### [K03: Secrets Management Failures](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K03-Secrets-Management-Failures)
#### 安全配置建议
- 使用RBAC限制对`secrets`的访问
- 加密存储`secrets`
- 对`secrets`访问进行审计
- 定期轮转`secrets`
#### CNCF相关项目
- [cert manager](https://github.com/cert-manager/cert-manager)
CNCF毕业项目，为k8s集群提供证书管理功能，可以颁发/吊销证书，支撑微服务间的mTLS双向认证
- [spire](https://github.com/spiffe/spire)
CNCF毕业项目，是SPIFFE统一身份认证标准的官方实现，为服务间通信提供安全的身份认证和加密通道，实现零信任网络

### [K04: Lack Of Cluster Level Policy Enforcement](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K04-Lack-Of-Cluster-Level-Policy-Enforcement)
#### 安全配置建议
- 定义清晰的策略
- 禁止未授权访问
- 持续审计和监控
- 持续改进
#### CNCF相关项目
- Kyverno
- Falco
- OPA
- [argo](https://github.com/argoproj/argo-cd)
CNCF毕业项目，用于Kubernetes的声明式的、GitOps持续集成部署工具
- [flux](https://github.com/fluxcd/flux2)
CNCF毕业项目，用于保持Kubernetes集群与配置源（如 Git 仓库和OCI组件）同步的工具，并在有新代码要部署时自动更新配置

### [K05: Missing Network Segmentation Controls](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K05-Missing-Network-Segmentation-Controls)
#### 安全配置建议
- 使用`Network Policies`
- 使用`Service Meshes`
- 部署多集群
- 使用CNI插件
#### CNCF相关项目
- [istio](https://github.com/istio/istio)
CNCF毕业项目，开源服务网格，提供了一种统一且更高效的方式来保护、连接和监控服务
- [cilium](https://github.com/cilium/cilium)
CNCF毕业项目，是一个基于eBPF的，用于提供、保护和观察容器工作负载（云原生）之间网络连接的解决方案
- [linkerd](https://github.com/linkerd/linkerd2/)
CNCF毕业项目，是一个超轻量、以安全为首的Kubernetes服务网格

### [K06: Overly Exposed Kubernetes Components](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K06-Overly-Exposed-Kubernetes-Components)
2025版新增。托管Kubernetes发行版默认把apiserver直接暴露到公网且不限制来源IP，导致互联网上有超过百万个apiserver可直接访问，另有部分kubelet与etcd同样暴露。除了让拿到凭据的攻击者可以无限制使用之外，暴露本身还泄露信息：`/version`端点默认无需认证即可返回精确版本号，服务证书的SAN字段也常带有内网地址等特征信息。
#### 安全配置建议
- 把所有Kubernetes API的访问限制到可信主机与网段，托管集群一般都提供apiserver授权网段配置，应逐个集群开启
- kubelet端口不要暴露到公网，只允许apiserver和确有需要的特定主机访问
- 不要把etcd暴露到集群网络之外
- 定期用外部视角扫描自己的集群端点，确认暴露面与预期一致
#### 参考
- [Kubernetes Census](https://raesene.github.io/blog/2024/02/17/a-final-kubernetes-censys/)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [Kubelet认证授权文档](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/)

### [K07: Misconfigured And Vulnerable Cluster Components](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K07-Misconfigured-And-Vulnerable-Cluster-Components)
由2022版的K09（组件配置错误）与K10（组件过时且存在漏洞）合并而来。
#### 安全配置建议
- 禁止匿名访问
- 配置强认证
- 限制网络访问
- 遵从安全配置实践
- 跟踪漏洞库
- 持续进行漏洞扫描
- 减少三方依赖
- 做好补丁管理
#### CNCF相关项目
- Kyverno
- Keycloak
- Falco
- OPA
- Kubescape
- argo
- flux
- [Copacetic](https://github.com/project-copacetic/copacetic)
CNCF沙盒项目，不重新构建镜像即可直接给容器镜像打补丁，缩短漏洞修复的窗口

### [K08: Cluster To Cloud Lateral Movement](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K08-Cluster-To-Cloud-Lateral-Movement)
2025版新增，也是本文「云原生攻击」一节里 EKS/AKS/GKE 相关研究最集中的方向。集群跑在云上时，节点与工作负载往往被授予访问对象存储、数据库、元数据服务等云服务的权限；攻陷一个容器后即可顺着这些权限从集群横移进云账号。三条主要路径：
- **节点角色权限过宽**：默认配置下worker节点绑定一个宽泛的IAM角色，节点上的每个Pod都继承这份权限，在任意容器里拿到执行即可取得节点凭据
- **静态云凭据**：把长期有效的AK/SK或service principal密钥塞进Secret、ConfigMap或镜像里，一旦泄露就是持久访问
- **元数据服务不受限**：Pod默认可以访问`169.254.169.254`，直接取走节点IAM角色的临时凭据
#### 安全配置建议
- 用工作负载级云身份取代节点级角色：EKS用[Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)或[IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)、GKE用[Workload Identity](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)、AKS用[Workload Identity](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview)，把细粒度IAM角色绑到具体ServiceAccount上，Pod自动拿到短期且限定范围的凭据
- 用NetworkPolicy封掉Pod到元数据服务IP的出向流量做纵深防御（注意部分云厂商有额外的元数据地址）
- 不要在集群里存放任何静态长期云凭据，一律改用可自动轮转的短期凭据

### [K09: Broken Authentication Mechanisms](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K09-Broken-Authentication-Mechanisms)
#### 安全配置建议
- 避免在最终用户侧使用证书访问集群
- 开启MFA
- 不要在集群外使用`Service Account Token`
- 使用RBAC进行权限配置管理
#### CNCF相关项目
- Falco
- Keycloak
- cert manager

### [K10: Inadequate Logging And Monitoring](https://owasp.org/www-project-kubernetes-top-ten/2025/en/src/K10-Inadequate-Logging-And-Monitoring)
#### 安全配置建议
- 开启详细日志
- 集中化日志管理
- 日志轮转
- 对日志进行监控和分析
- 开启审计日志
- 使用日志工具
#### CNCF相关项目
- [OpenTelemetry](https://github.com/open-telemetry)
CNCF毕业项目（2026-05毕业），用于软件的性能和行为进行仪表化、生成、收集和导出遥测数据（指标、日志和追踪）
- [Prometheus](https://github.com/prometheus/prometheus)
CNCF毕业项目，用于监控系统和服务，以设定的时间间隔从配置的目标收集监控指标，利用规则表达式进行评估并显示结果，满足指定条件时触发警报
- [Jaeger](https://github.com/jaegertracing/jaeger)
CNCF毕业项目，分布式全链路追踪平台
- [cortex](https://github.com/cortexproject/cortex)
CNCF孵化项目，是一个水平可扩展、高可用性、多租户的 Prometheus 长期存储解决方案

### 供应链（2022版K02，2025版已移出Top 10）
条目虽然不在榜上了，但这些项目本身仍在维护，且本文「供应链与 CI/CD」一节的攻击面持续在扩大，故保留。
#### 安全配置建议
- 镜像完整性校验
- 使用SBOM
- 使用镜像签名
- 使用最小化镜像
- 镜像漏洞扫描
#### CNCF相关项目
- [TUF](https://github.com/theupdateframework/python-tuf)
CNCF毕业项目，是一个安全更新软件包的框架，提供一套标准的、可验证的机制来确保软件包的完整性和来源真实性，防御中间人与回滚等攻击
- [Harbor](https://github.com/goharbor/harbor)
CNCF毕业项目，是一个开源的可信云原生仓库项目，用于存储、签名和扫描镜像
- [in-toto](https://github.com/in-toto/in-toto)
CNCF毕业项目（2025-02毕业），提供保护软件供应链完整性的框架，验证链中每个任务是否按计划执行、仅由授权人员进行，以及产品在运输过程中未被篡改
- [Notary Project](https://github.com/notaryproject)
CNCF孵化项目，为容器镜像与OCI制品提供签名与验签规范和实现

# QEMU/HyperV/VMWare

## 知识
> 最后核对：2022-09

- [QEMU 源码分析](https://airbus-seclab.github.io/qemu_blog/)
- [QEMU 博客](https://airbus-seclab.github.io/qemu_blog/)
- [HyperV攻击面](https://i.blackhat.com/USA21/Wednesday-Handouts/us-21-Mobius-Band-Explore-Hyper-V-Attack-Interface-Through-Vulnerabilities-Internals.pdf)
- [QEMU issues](https://gitlab.com/qemu-project/qemu/-/issues)
- [HyperV vGPU漏洞](https://i.blackhat.com/USA-22/Thursday/US-22-Hong-DirectX-The-New-Hyper-V-Attack-Surface.pdf)
- [windows容器通信](https://www.cyberark.com/resources/threat-research-blog/understanding-windows-containers-communication)
- [firecracker内存破坏漏洞](https://www.graplsecurity.com/post/attacking-firecracker)
- [使用virt-manager启动参数独立启动qemu](https://developers.redhat.com/blog/2020/03/06/configure-and-run-a-qemu-based-vm-outside-of-libvirt)

## 漏洞
> 最后核对：2026-08

- [QEMU Heap Overflow in SDHCI Component](https://starlabs.sg/advisories/21-3409/)
- [QEMU Misuse Error Handling逃逸](https://github.com/hustdebug/scavenger)
- [QEMU Virglrenderer逃逸](https://i.blackhat.com/asia-20/Thursday/asia-20-Shao-3D-Red-Pill-A-Guest-To-Host-Escape-On-QEMUKVM-Virtio-Device-wp.pdf)
- [QEMU vGPU逃逸](https://i.blackhat.com/USA21/Wednesday-Handouts/us-21-Another-Road-Leads-To-The-Host-From-A-Message-To-VM-Escape-On-Nvidia-VGPU.pdf)
- [QEMU QMP migrate任意命令执行](https://cxsecurity.com/issue/WLB-2022020039)
- [Matryoshka Trap: Recursive MMIO Flaws](https://qiuhao.org/Matryoshka_Trap.pdf) [poc](https://github.com/QiuhaoLi/CVE-2021-3929-3947) [blackhat](https://i.blackhat.com/Asia-22/Thursday-Materials/AS-22-Qiuhao-Recursive-MMIO-final.pdf)
- [CVE-2022-31705: vmware ehci漏洞](https://github.com/s0duku/cve-2022-31705)
- [CVE-2023-20869 CVE-2023-20870: VMware Workstation/Fusion蓝牙设备共享的栈溢出加未初始化变量越界读，组合完成Pwn2Own Vancouver 2023的guest-to-host逃逸](https://www.thezdi.com/blog/2023/5/17/cve-2023-2086920870-exploiting-vmware-workstation-at-pwn2own-vancouver)
- [CVE-2023-21987: VirtualBox的TPM 2.0 MMIO处理器不校验访问长度，把响应缓冲memcpy进栈上uint64造成栈越界写（Pwn2Own 2023）](https://qriousec.github.io/post/vbox-pwn2own-2023/)
- [CVE-2023-2861: QEMU的9pfs passthrough未禁止在导出目录中打开特殊文件，恶意客户机可创建并打开设备文件从而逃出9p导出树](https://nvd.nist.gov/vuln/detail/CVE-2023-2861)
- [CVE-2024-22252 CVE-2024-22253: VMware ESXi/Workstation/Fusion的XHCI与UHCI USB控制器use-after-free，客户机管理员可以VMX进程身份在宿主执行代码](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/24266)
- [CVE-2024-22267: VMware Workstation/Fusion的vbluetooth设备use-after-free，Pwn2Own Vancouver 2024上Theori与STAR Labs同时命中](https://nvd.nist.gov/vuln/detail/CVE-2024-22267)
- [CVE-2024-21121 CVE-2024-21114: VirtualBox的BusLogic MMIO读回调泄漏宿主指针，加上VirtIO队列缺少长度校验导致的溢出，组合完成完整VM逃逸](https://www.reversetactics.com/docs/conf/2024/202411_grehack_AttackingHypervisors.pdf)
- [CVE-2024-6519: QEMU的LSI53C895A SCSI HBA模拟存在use-after-free](https://nvd.nist.gov/vuln/detail/CVE-2024-6519)
- [CVE-2024-49117: Windows Hyper-V错误返回状态码处理不当，客户机内低权限已认证用户可在宿主上执行任意代码](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-49117)
- [CVE-2025-22224: VMware ESXi/Workstation的VMCI存在TOCTOU导致越界写，被微软威胁情报发现在野0-day利用](https://www.rapid7.com/blog/post/2025/03/04/etr-multiple-zero-day-vulnerabilities-in-broadcom-vmware-esxi-and-other-products/)
- [CVE-2025-41236: VMware ESXi/Workstation/Fusion的VMXNET3虚拟网卡整数溢出，Pwn2Own Berlin 2025上ESXi史上首次被单洞攻破](https://www.thezdi.com/blog/2025/5/16/pwn2own-berlin-2025-day-two-results)
- [CVE-2025-41238: VMware PVSCSI半虚拟化SCSI控制器堆溢出，Synacktiv用它绕过Windows 11 LFH缓解完成Workstation逃逸](https://www.synacktiv.com/en/publications/on-the-clock-escaping-vmware-workstation-at-pwn2own-berlin-2025)
- [CVE-2026-1386: AWS Firecracker的jailer在特定条件下跟随符号链接，可覆写宿主任意文件，突破microVM的第二道隔离防线](https://github.com/firecracker-microvm/firecracker/security/advisories/GHSA-36j2-f825-qvgc)
- [CVE-2026-5747: Firecracker virtio-pci传输层越界写，客户机内root可篡改virtio队列配置寄存器越界写宿主VMM内存](https://github.com/firecracker-microvm/firecracker/security/advisories/GHSA-776c-mpj7-jm3r)
- [CVE-2026-57092: Windows VMSwitch（Hyper-V宿主网络栈）use-after-free，客户机内可执行代码者经特制网络请求提权到宿主分区，CVSS 9.9](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-57092)

# KERNEL

## 知识
> 最后核对：2021-11

- [kvm安全](https://github.com/rafaeldtinoco/howtos)

## 博客
> 最后核对：2022-09

- [project zero](https://googleprojectzero.blogspot.com/)
- [Aleph Research](https://alephsecurity.com/)
- [Alexander Popov](https://a13xp0p0v.github.io/)
- [pwn2own 2021 ubuntu lpe](https://flatt.tech/assets/reports/210401_pwn2own/whitepaper.pdf)
- [modprobe内核利用方法](https://sam4k.com/like-techniques-modprobe_path/)
- [uprobe原理及绕过方法](https://blog.quarkslab.com/defeating-ebpf-uprobe-monitoring.html)
- [linux dirty-pipe通用利用方法](https://github.com/veritas501/pipe-primitive)

## CVE
> 最后核对：2026-08

- [CVE-2016-5195: Dirty Cow](https://github.com/dirtycow/dirtycow.github.io/wiki/PoCs)
- [CVE-2017-0781： blueborne - 蓝牙漏洞](https://github.com/ArmisSecurity/blueborne)
- [CVE-2017-5123： linux waitid系统调用提权漏洞](https://github.com/nongiach/CVE)
- [CVE-2019-13272: ptrace_link漏洞本地提权](https://github.com/jas502n/CVE-2019-13272)
- [CVE-2017-13281： bluedroid - 蓝牙漏洞](https://github.com/JiounDai/Bluedroid)
- [CVE-2020-8835: 利用ebpf verification漏洞提权](https://github.com/noirfate/bpf-lpe) [文章](https://www.zerodayinitiative.com/blog/2020/4/8/cve-2020-8835-linux-kernel-privilege-escalation-via-improper-ebpf-program-verification)
- [CVE-2020-12351/CVE-2020-12352: BleedingTooth: Linux Bluetooth Zero-Click Remote Code Execution](https://github.com/google/security-research/tree/master/pocs/linux/bleedingtooth)
- [CVE-2021-3178: nfs leak](https://bugzilla.redhat.com/show_bug.cgi?id=1918179)
- [CVE-2021-3490: ebpf内核提权](https://github.com/chompie1337/Linux_LPE_eBPF_CVE-2021-3490) [文章](https://www.graplsecurity.com/post/kernel-pwning-with-ebpf-a-love-story)
- [CVE-2021-20226: a reference counting bug which leads to local privilege escalation in io_uring](https://flattsecurity.medium.com/cve-2021-20226-a-reference-counting-bug-which-leads-to-local-privilege-escalation-in-io-uring-e946bd69177a)
- [CVE-2021-22543: KVM VM_IO,VM_PFNMAP vma mishandling](https://github.com/google/security-research/security/advisories/GHSA-7wq5-phmq-m584)
- [CVE-2021-22555: Heap Out-Of-Bounds Write in xt_compat_target_from_user](https://github.com/google/security-research/tree/master/pocs/linux/cve-2021-22555)
- [CVE-2021-23134: NFC UAF](https://ruia-ruia.github.io/NFC-UAF/)
- [CVE-2021-26708: vsock本地提权](https://github.com/hardenedvault/vault_range_poc) [文章](https://a13xp0p0v.github.io/2021/02/09/CVE-2021-26708.html)
- [CVE-2021-29657: AMD KVM Guest Escape](https://googleprojectzero.blogspot.com/2021/06/an-epyc-escape-case-study-of-kvm.html)
- [CVE-2021-33909: fs/seq_file提权](https://www.qualys.com/2021/07/20/cve-2021-33909/sequoia-local-privilege-escalation-linux.txt) [POC](https://github.com/Liang2580/CVE-2021-33909)
- [CVE-2021-34886: ebpf类型混淆漏洞](https://github.com/HexRabbit/CVE-writeup/tree/master/CVE-2021-34886)
- [CVE-2021-41073: io_uring类型混淆漏洞提权](https://github.com/chompie1337/Linux_LPE_io_uring_CVE-2021-41073)
- [CVE-2021-42008: 6pack driver提权](https://syst3mfailure.io/sixpack-slab-out-of-bounds)
- [CVE-2021-43267: tipc eop](https://haxx.in/posts/pwning-tipc/)
- [CVE-2022-0185: fsconfig heap overflow](https://github.com/Crusaders-of-Rust/CVE-2022-0185) [文章](https://www.willsroot.io/2022/01/cve-2022-0185.html)
- [CVE-2022-0847: 利用管道越权写文件](https://github.com/Arinerron/CVE-2022-0847-DirtyPipe-Exploit) [覆盖容器镜像文件](https://blog.aquasec.com/cve-2022-0847-dirty-pipe-linux-vulnerability) [覆盖runc](https://github.com/DataDog/dirtypipe-container-breakout-poc) [自动提权](https://github.com/EagleTube/CVE-2022-0847)
- [CVE-2022-0995: watch_queue OOB本地提权](https://github.com/Bonfee/CVE-2022-0995)
- [CVE-2022-2588: route4_change uaf本地提权](https://github.com/Markakd/CVE-2022-2588)
- [CVE-2022-2602: io_uring uaf本地提权](https://github.com/kiks7/CVE-2022-2602-Kernel-Exploit) [POC1](https://github.com/LukeGix/CVE-2022-2602)
- [CVE-2022-2639: openvswitch reserve_sfa_size越界访问](https://github.com/veritas501/CVE-2022-2639-PipeVersion)
- [CVE-2022-4543: KASLR Leakage Achievable even with KPTI through Prefetch Side-Channel](https://www.openwall.com/lists/oss-security/2022/12/16/3)
- [CVE-2022-23222: ebpf verify本地提权漏洞](https://github.com/tr3ee/CVE-2022-23222)
- [CVE-2022-25636：netfilter netdev OOB漏洞提权](https://github.com/Bonfee/CVE-2022-25636)
- [CVE-2022-27666：ipsec esp6 OOB漏洞提权](https://github.com/plummm/CVE-2022-27666) [文章](https://etenal.me/archives/1825)
- [CVE-2022-29968: io_uring子系统未初始化内存漏洞](https://github.com/jprx/CVE-2022-29968)
- [CVE-2022-32250: netfilter uaf漏洞](https://blog.exodusintel.com/2022/12/19/linux-kernel-exploiting-a-netfilter-use-after-free-in-kmalloc-cg/) [POC1](https://github.com/theori-io/CVE-2022-32250-exploit) [POC2](https://github.com/ysanatomic/CVE-2022-32250-LPE)
- [CVE-2022-34918 - netfilter类型混淆提权漏洞](https://github.com/trhacknon/CVE-2022-34918-LPE-PoC) [USMA利用方法](https://tttang.com/archive/1706/) [USMA利用代码](https://github.com/veritas501/CVE-2022-34918/tree/master/poc_fs_context_cred_common/src)
- [CVE-2023-0386 - overlayfs setuid file copy bug](https://github.com/xkaneiki/CVE-2023-0386)
- [CVE-2023-32233 - Netfilter nf_tables batch requests uaf](https://github.com/Liuk3r/CVE-2023-32233)
- [CVE-2023-31248: nf_tables的`nft_chain_lookup_byid()`未检查链是否处于active状态，事务竞态把链引用计数降到0造成UAF提权](https://nvd.nist.gov/vuln/detail/CVE-2023-31248) [POC](https://kaligulaarmblessed.github.io/post/nftables-adventures-2)
- [CVE-2023-35001: nf_tables的`nft_byteorder`未正确处理虚拟机寄存器内容造成越界读写，Pwn2Own Vancouver 2023用它拿下Ubuntu](https://www.synacktiv.com/en/publications/old-bug-shallow-bug-exploiting-ubuntu-at-pwn2own-vancouver-2023)
- [CVE-2023-3269: StackRot，maple tree在栈扩展路径上不持mm写锁就替换节点，业界首个被证明可利用的use-after-free-by-RCU](https://seclists.org/oss-sec/2023/q3/4) [POC](https://github.com/lrh2000/StackRot)
- [CVE-2023-2640 CVE-2023-32629: GameOver(lay)，Ubuntu版OverlayFS复制security.capability时不做namespace限制，非特权用户unshare后一行命令提权](https://www.wiz.io/blog/ubuntu-overlayfs-vulnerability) [POC](https://github.com/g1vi/CVE-2023-2640-CVE-2023-32629)
- [CVE-2023-4004: netfilter在元素缺少`NFT_SET_EXT_KEY_END`时触发`nft_pipapo_remove`造成use-after-free](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2023-4004_lts_cos_mitigation)
- [CVE-2023-4622: af_unix的`unix_stream_sendpage()`不加队列锁就往对端recv队列末尾的skb追加数据，与垃圾回收竞态形成UAF](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2023-4622_lts)
- [CVE-2023-4623: sch_hfsc中带link-sharing曲线的class挂在无该曲线的父节点下时，`init_vf()`对父节点执行`vttree_insert()`导致UAF](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2023-4623_lts_cos)
- [CVE-2023-6817: nf_tables的`nft_pipapo_walk`遍历集合时未跳过inactive元素，导致PIPAPO元素被二次deactivate产生UAF](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2023-6817_lts_cos)
- [CVE-2023-6931: perf_event的`read_size`可整数溢出，在`perf_read_group()`中造成堆越界自增与越界写](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2023-6931_lts_cos)
- [CVE-2024-0582: io_uring用`IORING_REGISTER_PBUF_RING`注册buffer ring并mmap后再释放，用户态映射仍存活，等于获得对已释放物理页的读写](https://blog.exodusintel.com/2024/03/27/mind-the-patch-gap-exploiting-an-io_uring-vulnerability-in-ubuntu/) [POC](https://github.com/ysanatomic/io_uring_LPE-CVE-2024-0582)
- [CVE-2024-1085: nf_tables的`nft_setelem_catchall_deactivate()`按当前代而非下一代判断catch-all元素是否active，造成UAF提权](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2024-1085_lts)
- [CVE-2024-1086: nf_tables的`nft_verdict_init()`允许把正值当NF_DROP的errno，`nf_hook_slow()`对同一skb二次释放；作者用Dirty Pagedirectory技术在含缓解措施的内核上以93%以上成功率拿root，已被勒索软件在野利用](https://pwning.tech/nftables) [POC](https://github.com/Notselwyn/CVE-2024-1086)
- [CVE-2024-26809: nft_set_pipapo在destroy路径外也释放clone中的元素造成双重释放，OtterRoot借此写出跨发行版免适配的通用root利用](https://osec.io/blog/netfilter-universal-root-1-day) [POC](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2024-26809_lts_cos)
- [CVE-2024-26925: nf_tables在abort路径上于`nft_gc_seq_begin/end`临界区内提前释放commit mutex，异步GC worker回收已过期对象造成UAF](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2024-26925_lts_cos)
- [CVE-2024-27397: nf_tables用当前时间而非事务时间戳判断set元素超时，元素可在事务未结束时被过期释放形成UAF](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-27397_mitigation/docs/exploit.md)
- [CVE-2024-36972: af_unix更新`oob_skb`时未持`sk_receive_queue`锁，与`__unix_gc()`竞态导致MSG_OOB skb二次释放](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2024-36972_lts_cos)
- [CVE-2024-41010: eBPF的`tcx_entry`在共享tc block的ingress/clsact qdisc场景下被过早释放，产生use-after-free](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2024-41010_lts)
- [CVE-2024-41003: eBPF校验器对寄存器取值范围的跟踪存在缺陷，可绕过verifier的边界检查](https://github.com/google/security-research/security/advisories/GHSA-hfqc-63c7-rj9f)
- [CVE-2024-50264: vsock/virtio在loopback通信时把`vsk->trans`留成悬垂指针，`connect()`与信号竞态触发UAF；无需user namespace，可用SLUBStick加Dirty Pagetable提权](https://a13xp0p0v.tech/2025/09/02/kernel-hack-drill-and-CVE-2024-50264.html)
- [CVE-2024-53141: netfilter ipset的`bitmap_ip_uadt`在只给`IPSET_ATTR_CIDR`而不给`IPSET_ATTR_IP_TO`时漏做范围检查，造成越界写](https://u1f383.github.io/linux/2025/01/07/cve-2024-53141-an-oob-write-vulnerability-in-netfilter-ipset.html) [POC](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2024-53141_lts)
- [CVE-2025-21756: vsock在transport重指派时把socket从bind表摘除且不重新插入，引用计数失衡导致UAF；可用EntryBleed绕KASLR后ROP提权](https://hoefler.dev/articles/vsock.html) [POC](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2025-21756_lts_cos)
- [CVE-2025-21836: io_uring的`IORING_REGISTER_PBUF_RING`复用旧的legacy `io_buffer_list`对象，破坏了发布后字段不可变的假设，形成可利用的内存破坏](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2025-21836_lts)
- [CVE-2025-22056: netfilter的`nft_tunnel`处理多个GENEVE选项属性时指针递增用错结构体类型，造成类型混淆式越界写](https://dawnslab.jd.com/CVE-2025-22056/)
- [CVE-2025-37947: ksmbd的`ksmbd_vfs_stream_write()`未校验写偏移是否落在已有流数据长度内导致越界写，可被远程SMB客户端触发](https://blog.doyensec.com/2025/10/08/ksmbd-3.html) [POC](https://github.com/doyensec/KSMBD-CVE-2025-37947)
- [CVE-2025-38001: net_sched中hfsc与netem组合时enqueue会重入并把同一class二次加入eltree（此前补丁可被绕过），形成UAF提权](https://syst3mfailure.io/rbtree-family-drama/) [POC](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf/CVE-2025-38001_lts_cos_mitigation)

# APP
> 最后核对：2022-03

- [利用sudo程序在logrotate.d目录下产生coredump，从而提权](https://www.openwall.com/lists/oss-security/2021/10/20/2)
- [ubuntu apport提权](https://flattsecurity.medium.com/cve-2020-15702-race-condition-vulnerability-in-handling-of-pid-by-apport-4047f2e00a67) [其他](https://alephsecurity.com/2021/02/16/apport-lpe/)
- [CVE-2021-21220: chrome v8 pwn2own 2021](https://www.zerodayinitiative.com/blog/2021/12/6/two-birds-with-one-stone-an-introduction-to-v8-and-jit-exploitation) [Part2](https://www.zerodayinitiative.com/blog/2021/12/8/understanding-the-root-cause-of-cve-2021-21220-a-chrome-bug-from-pwn2own-2021)
- [JDBC RCE](http://tttang.com/archive/1462/)

# DEVELOP
> 最后核对：2022-06

- GCC 11 内存检测
	- [part1](https://developers.redhat.com/blog/2021/04/30/detecting-memory-management-bugs-with-gcc-11-part-1-understanding-dynamic-allocation/)
	- [part2](https://developers.redhat.com/blog/2021/05/05/detecting-memory-management-bugs-with-gcc-11-part-2-deallocation-functions/)
	- [static analysis](https://developers.redhat.com/blog/2021/01/28/static-analysis-updates-in-gcc-11/)
- JAVA沙箱
	- [沙箱逃逸](https://tersesystems.com/blog/2015/12/29/sandbox-experiment/) [其他1](https://c0d3p1ut0s.github.io/%E6%94%BB%E5%87%BBJava%E6%B2%99%E7%AE%B1/) [其他2](https://www.mi1k7ea.com/2020/05/03/%E6%B5%85%E6%9E%90Java%E6%B2%99%E7%AE%B1%E9%80%83%E9%80%B8/)
	- [黑名单扩展](http://pro-grade.sourceforge.net/)
	- [权限风险说明]( https://docs.oracle.com/javase/8/docs/technotes/guides/security/permissions.html)
	- [java cgroup](https://github.com/haosdent/jcgroup)
	- 黑名单示例
	```
	{
    (java.io.FilePermission "<<ALL FILES>>" "read,write,delete,execute")
    (java.net.SocketPermission "*:1-" "connect,accept,listen,resolve")
    (java.net.URLPermission "http:*" "*:*")
    (java.net.URLPermission "https:*" "*:*")
    (java.net.NetPermission "*")
    (java.lang.RuntimePermission "createClassLoader")
    (java.lang.RuntimePermission "setContextClassLoader")
    (java.lang.RuntimePermission "closeClassLoader")
    (java.lang.RuntimePermission "setSecurityManager")
    (java.lang.RuntimePermission "createSecurityManager")
    (java.lang.RuntimePermission "loadLibrary.*")
    (java.lang.RuntimePermission "exitVM.*")
    (java.lang.RuntimePermission "shutdownHooks")
    (java.lang.RuntimePermission "setIO")
    (java.lang.RuntimePermission "modifyThread")
    (java.lang.RuntimePermission "stopThread")
    (java.lang.RuntimePermission "modifyThreadGroup")
    (java.lang.RuntimePermission "readFileDescriptor")
    (java.lang.RuntimePermission "writeFileDescriptor)
    (java.lang.RuntimePermission "defineClassInPackage.*")
    (java.lang.RuntimePermission "setDefaultUncaughtExceptionHandler")
    (java.lang.RuntimePermission "usePolicy")
    (java.lang.RuntimePermission "accessDeclareMembers")
    (java.lang.RuntimePermission "getProtectionDomain")
    (java.lang.RuntimePermission "getenv.*")
    (java.lang.RuntimePermission "setFactory")
    (java.lang.reflect.ReflectPermission "suppressAccessChecks")
    (java.util.PropertyPermission "*" "read,write")
    (java.awt.AWTPermission "*")
  }
	```
- Go语言
	- [go books](https://github.com/dariubs/GoBooks)
	- [go语言设计与实现](https://draveness.me/golang/)

# ATTACK
> 最后核对：2026-08

- [ATT&CK](https://attack.mitre.org/) [Containers 矩阵](https://attack.mitre.org/matrices/enterprise/containers/) [Cloud 矩阵](https://attack.mitre.org/matrices/enterprise/cloud/)
- [Microsoft Enterprise Cloud Red Teaming](https://download.microsoft.com/download/C/1/9/C1990DBA-502F-4C2A-848D-392B93D9B9C3/Microsoft_Enterprise_Cloud_Red_Teaming.pdf)
- [Fireeye Redteam Operations](https://www.fireeye.com/content/dam/fireeye-www/services/pdfs/pf/ms/ds-red-team-operations.pdf)

# 巡检来源

每个分区标题下的「最后核对」标记显示该区内容跟到了什么时候。下次更新时按下面这份清单逐个扫一遍即可，不用再重新找来源。

## 厂商漏洞研究博客
见本文开头的「云安全博客」一节，那里就是这份清单，不在此重复。「云原生攻击」区 2025 年以后的条目基本都出自其中的 Wiz、Orca、Unit 42、Tenable、Datadog Security Labs、Sysdig、NetSPI、SpecterOps 几家。

## 安全公告（CVE 分区的主要来源）
- [runc](https://github.com/opencontainers/runc/security/advisories) [containerd](https://github.com/containerd/containerd/security/advisories) [moby](https://github.com/moby/moby/security/advisories) [buildkit](https://github.com/moby/buildkit/security/advisories) [cri-o](https://github.com/cri-o/cri-o/security/advisories)
- [kubernetes 官方 CVE feed](https://kubernetes.io/docs/reference/issues-security/official-cve-feed/) [kubernetes-security-announce](https://groups.google.com/g/kubernetes-security-announce) [NVIDIA Container Toolkit](https://github.com/NVIDIA/nvidia-container-toolkit/security/advisories)
- [envoy](https://github.com/envoyproxy/envoy/security/advisories) [istio](https://github.com/istio/istio/security/advisories) [etcd](https://github.com/etcd-io/etcd/security/advisories) [helm](https://github.com/helm/helm/security/advisories) [firecracker](https://github.com/firecracker-microvm/firecracker/security/advisories)

## 内核与虚拟化
- [kernelCTF 提交记录（带可用 PoC 的内核提权）](https://github.com/google/security-research/tree/master/pocs/linux/kernelctf) [ZDI 博客](https://www.thezdi.com/blog) [Synacktiv](https://www.synacktiv.com/en/publications) [Broadcom VMware 安全公告](https://support.broadcom.com/web/ecx/security-advisory)

## 会议
- [fwd:cloudsec](https://fwdcloudsec.org/) [Black Hat](https://www.blackhat.com/) [CloudNativeSecurityCon](https://events.linuxfoundation.org/cloudnativesecuritycon-north-america/)
