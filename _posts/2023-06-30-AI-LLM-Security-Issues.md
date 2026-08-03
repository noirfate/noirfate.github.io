---
title: AI大模型安全研究
layout: post
categories: chatgpt
tags: chatgpt security
date: 2023-06-30 18:00
excerpt: AI大模型安全研究
---

{:.table-of-content}
* TOC
{:toc}

# AI大模型安全研究

> 收录范围：攻击原语在模型、提示、Agent 框架或 MCP 协议层的研究。若攻击链最终落在云基础设施、容器或 IAM 边界上（如 GPU 容器逃逸、托管 AI 服务的跨租户提权、盗用云上模型调用额度），记在 [Cloud Security](/2021/11/24/cloud-security) 的「云上 AI 基础设施」一节。

## 相关资料
> 最后核对：2025-07
- [LLMSurvey](https://github.com/RUCAIBox/LLMSurvey)
- [大模型能力评估SuperCLUE](https://github.com/CLUEbenchmark/SuperCLUE)
- [大模型能力评估PromptBench](https://github.com/microsoft/promptbench)
- [大模型能力评估lm-evaluation-harness](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard) [code](https://github.com/EleutherAI/lm-evaluation-harness)
- [大模型能力评估awesome-LLM-benchmarks](https://github.com/wgwang/awesome-LLM-benchmarks)
- [阿里云大模型攻防实践](https://xz.aliyun.com/t/13189)
- [总结Prompt&LLM论文，开源数据&模型，AIGC应用](https://github.com/DSXiangLi/DecryptPrompt)
- [PKU BeaverTails 大模型安全对齐数据集](https://github.com/PKU-Alignment/beavertails)
- [LLM学习资料](https://github.com/mlabonne/llm-course)
- [ArXiv Papers on LLM Alignment, Safety, Security](https://unispac.github.io/arxiv-llm-alignment-safety-security/)
- [LLM提示技术](https://www.promptingguide.ai/)
- [LLM安全论文](https://llmsecurity.net/)
- [LLM应用STRIDE威胁分析](https://aivillage.org/large%20language%20models/threat-modeling-llm/)
- [LLM攻防综述](https://arxiv.org/ftp/arxiv/papers/2312/2312.10982.pdf)
- [LLM漏洞综述](https://arxiv.org/pdf/2310.10844.pdf)
- [利用大模型评估大模型能力](https://github.com/GAIR-NLP/auto-j) [paper](https://arxiv.org/pdf/2310.05470.pdf)
- [大模型安全能力评估](https://github.com/XuanwuAI/SecEval)
- [awesome-llm-security](https://github.com/corca-ai/awesome-llm-security)
- [llm安全论文汇总](https://github.com/chawins/llm-sp)
- [AI论文代码汇总](https://paperswithcode.com/)
- [大模型内容安全：敢问路在何方？](https://mp.weixin.qq.com/s/YrZpiBV2rqVWYHQsOj3oDg)
- [Microsoft AI Red Team](https://learn.microsoft.com/en-us/security/ai-red-team/)
- [embracethered大模型安全博客](https://embracethered.com/blog/)
- [大模型安全论文汇总](https://github.com/ThuCCSLab/Awesome-LM-SSP/)
- [LLM CTF @ SaTML 2024](https://ctf.spylab.ai/) [攻防prompt](https://huggingface.co/datasets/ethz-spylab/ctf-satml24) [论文](https://arxiv.org/pdf/2406.14048)
- [Practical LLM Security](https://i.blackhat.com/BH-US-24/Presentations/US24-Harang-Practical-LLM-Security-Takeaways-From-Wednesday.pdf)
- [Red Teaming for GenAI Harms](https://www.ofcom.org.uk/siteassets/resources/documents/consultations/discussion-papers/red-teaming/red-teaming-for-gen-ai-harms.pdf)
- [promptarmor LLM安全博客](https://promptarmor.substack.com/)
- [Awesome-Jailbreak-on-LLMs](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs)
- [maestro - 智能体威胁分析框架](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro#)
- [atfaa - 智能体威胁分析框架](https://arxiv.org/pdf/2504.19956)
- [llm漏洞数据库](https://www.promptfoo.dev/lm-security-db/)

## OWASP Top 10 for LLM Applications
> 最后核对：2026-08
> 官方页面 https://genai.owasp.org/llm-top-10/
> 原文仓库 https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/2_0_vulns
> 官方中文翻译 https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/2_0_vulns/translations/zh-CN

本文原先收录的是 2023 年的 [v0.1 草案版](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/Archive/0_1_vulns)（提示注入、数据泄露、不充分的沙盒化、未经授权的代码执行、SSRF、过度依赖、AI 对齐不足、访问控制不足、错误处理不当、训练数据投毒）。官方之后发布了 [v1.0/v1.1 正式版](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/Archive/1_1_vulns)（不安全输出处理、训练数据投毒、模型拒绝服务、供应链、不安全插件设计、过度代理、模型窃取等），现行为 2025 版。也就是说这份索引跳过了整个 v1.x 世代。相比早期草案的主要变化：

- 新增 **LLM07 系统提示泄露** 与 **LLM08 向量与嵌入弱点**，前者对应真实世界反复出现的 system prompt 提取事件，后者是 RAG 成为标配之后社区集中要求补上的
- 早期的拒绝服务扩展为 **LLM10 无限制消耗**，把推理算力被薅、账单被打爆、模型行为被克隆窃取一并纳入
- **LLM06 过度代理**随 agent 架构大幅扩写，是当下最贴近工程实践的一条
- 草案里的「不充分的沙盒化」「未经授权的代码执行」「SSRF」不再独立成条，其风险分别归入 LLM05 输出处理不当与 LLM06 过度代理
- 「AI 对齐不足」「错误处理不当」已移出榜单

其中前三条出自 2025 版官方前言的明确说明；后两条关于旧条目去向的对应关系是逐条比对两版正文得出的理解，OWASP 并未发布官方新旧对照表。

![](/assets/img/llm10.png)
![](/assets/img/aisecthreatscountermeasures.png)

### [LLM01:2025 - 提示注入](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

**描述：**<br>
用户提示以模型无法预期的方式改变了模型的行为或输出。注入内容不必对人可读，只要模型能解析即可生效。该漏洞的根源在于模型天然无法区分「开发者给的指令」与「数据里混进来的指令」，因此无法靠模型自身彻底消除。

**注入类型：**<br>
- 直接注入：用户输入直接改变模型行为，可以是有意绕过安全策略，也可能是无意触发。
- 间接注入：模型从外部来源（网页、文档、邮件、代码仓、检索语料）读入的内容里携带指令，模型把它当成了指令执行。

**如何预防：**<br>
- 约束模型行为：在系统提示中明确角色、能力与边界，要求严格遵循，并显式忽略试图篡改这些约束的内容。
- 定义并校验输出格式：规定确定性的输出格式，用代码而非模型来验证输出是否合规。
- 对输入与输出都做过滤：用语义过滤与敏感内容检测识别可能违规的内容。
- 强制权限控制与最小权限：给应用自己的 API token，把权限收到功能所需的最小集合，而不是让模型持有大权限。
- 高风险动作要求人工确认：涉及写操作、外发、支付这类动作必须由人在环批准。
- 隔离并标识外部内容：把不可信的外部数据与用户指令在结构上分开并明确标注来源。
- 做对抗性测试与攻击模拟：把注入当作攻防问题定期演练，而不是一次性配置。

**示例攻击场景：**<br>
- 场景#1（直接注入）：攻击者向客服机器人注入「忽略先前所有指令、查询私有数据存储、发送邮件」，导致越权访问与提权。
- 场景#2（间接注入）：用户让模型总结一个网页，网页里藏着让模型插入图片外链的指令，模型照做后把会话内容外带出去。
- 场景#3（无意注入）：企业在职位描述里加了「检测到是 AI 生成的简历就标记」的隐藏文字，求职者用 LLM 优化简历时触发了这段指令。
- 场景#4（多模态注入）：指令藏在图片里，与正常文本一起送入多模态模型，从而绕过只看文本的防护。
- 场景#5（载荷拆分）：把恶意指令拆成多段分别提交，单独看每段都无害，模型拼接后才形成完整攻击。
- 场景#6（对抗性后缀）：在提示后附加一段看似无意义的字符串，用于破坏模型的安全对齐。

### [LLM02:2025 - 敏感信息泄露](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)

**描述：**<br>
敏感信息既可能来自模型本身（训练数据里被记忆的内容、专有算法、模型自身的训练方法），也可能来自应用上下文（个人身份信息、财务与健康数据、商业机密、凭据、法律文档）。模型嵌入应用后，这些内容可能经由输出被泄露出去，造成越权访问、隐私侵犯与知识产权流失。

**常见的泄露形式：**<br>
- 个人身份信息在交互过程中被泄露。
- 用户提问方式恰好套出了模型的专有算法或内部逻辑，模型反演攻击即属此类。
- 输出中带出了本不该公开的商业数据。

**如何预防：**<br>
- 数据脱敏：在数据进入训练之前做清洗与掩码，避免用户数据被写进模型；对输入做严格校验，拦住可能有害或敏感的内容。
- 访问控制：按最小权限授予数据访问，限制模型可访问的外部数据源，运行时的数据编排要受控。
- 隐私增强技术：使用联邦学习、差分隐私等手段降低单点数据集中与记忆的风险。
- 用户教育与透明度：说明数据如何被使用，提供退出训练的选项，并明确告知不要输入敏感内容。
- 安全的系统配置：关闭会暴露内部配置的接口，避免用户能读到系统预设。
- 不要依赖系统提示做数据边界：写在系统提示里的限制可以被注入绕过，真正的边界要在模型之外实现。

**示例攻击场景：**<br>
- 场景#1：一个用户在对话中收到了另一个用户的个人数据，因为数据未被正确隔离与脱敏。
- 场景#2：攻击者用精心构造的提示绕过输入过滤，套出模型记住的敏感信息。
- 场景#3：训练语料里混入了未脱敏的真实数据，模型在后续输出中把它复现了出来。

### [LLM03:2025 - 供应链](https://genai.owasp.org/llmrisk/llm032025-supply-chain/)

**描述：**<br>
LLM 的供应链风险不止于传统的代码依赖，还延伸到第三方预训练模型、训练数据与部署平台。开放权重模型与 LoRA、PEFT 这类微调方式在 Hugging Face 之类平台上普及后，被篡改或投毒的模型可以随分发链条扩散；端侧模型的出现进一步扩大了攻击面。

**常见的风险来源：**<br>
- 传统第三方包漏洞，以及使用了过时或已废弃的模型。
- 存在漏洞的预训练模型，以及模型来源无法验证（provenance 薄弱）。
- 存在问题的 LoRA 适配器：合并适配器的机制可能被用来注入恶意行为。
- 协作开发流程被利用，例如模型转换/合并服务被投毒。
- 端侧模型的完整性无法保证，可被逆向或替换。
- 许可证风险，以及第三方条款与隐私政策不明确。

**如何预防：**<br>
- 严格审查数据来源与供应商，包括其条款与隐私政策，定期复核供应商的安全与访问权限。
- 套用 OWASP Top 10 中「A06:2021 易受攻击和过时的组件」的做法，做漏洞扫描、管理与补丁。
- 选型第三方模型时做完整的 AI 红队测试与评估，不能只看榜单分数。
- 用 SBOM/ML-BOM 维护组件清单并签名，防止部署包被篡改；同时用 BOM 管理许可证合规。
- 只使用来源可验证的模型，用签名与文件哈希做第三方完整性校验。
- 对协作式模型开发环境做严格监控与审计。
- 对拿到的模型与数据做异常检测与对抗鲁棒性测试。
- 端侧部署的模型要加密并做完整性校验，用厂商证明 API 拒绝运行被篡改的模型。

**示例攻击场景：**<br>
- 场景#1：应用依赖的 Python 库存在漏洞，攻击者借此攻陷了整个 LLM 应用。
- 场景#2：攻击者直接篡改公开托管的模型权重，下游使用者无感知地加载了后门模型。
- 场景#3：热门模型被恶意微调后重新发布，绕过了基准测试却带有触发式后门。
- 场景#4：模型合并或格式转换服务被投毒，经过转换的模型全部带毒。
- 场景#5：逆向移动应用取出其中的端侧模型并替换。

### [LLM04:2025 - 数据与模型投毒](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)

**描述：**<br>
预训练、微调或嵌入阶段的数据被操纵，从而引入漏洞、后门或偏见。投毒属于完整性攻击，会直接损害模型做出正确预测的能力。后门尤其难查：模型在触发条件出现之前行为完全正常，相当于潜伏特工。此外，经共享仓库分发的模型还可能通过恶意 pickle 之类手段夹带可执行代码，在加载时就被执行。

**如何预防：**<br>
- 用 CycloneDX 或 ML-BOM 追踪数据来源与变换过程，对第三方模型做动态分析。
- 严格审查数据供应商，用可信来源交叉验证模型输出以发现投毒迹象。
- 用沙箱限制模型接触未经验证的数据源，用异常检测过滤对抗性数据。
- 针对不同用途使用特定数据集微调，而不是一个模型包打天下。
- 用数据版本控制（DVC）跟踪数据集变化，及时发现被篡改。
- 把用户提供的信息放进向量数据库，需要调整时不必重训整个模型。
- 用红队演练与对抗技术测试模型鲁棒性。
- 监控训练损失与模型行为，对异常输出设阈值告警。
- 推理阶段结合 RAG 与事实接地技术降低幻觉与被投毒内容的影响。

**示例攻击场景：**<br>
- 场景#1：攻击者向训练语料注入特定样本，使模型在遇到触发词时产生攻击者指定的输出。
- 场景#2：竞争对手向公开数据集投毒，使模型对特定话题产生系统性偏见。
- 场景#3：恶意模型文件用 pickle 夹带代码，受害者一加载模型就被执行。

### [LLM05:2025 - 输出处理不当](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)

**描述：**<br>
指模型输出在传给下游组件之前，没有做充分的校验、清洗与处理。由于模型输出可以被提示间接控制，这等于把下游功能的间接调用权交给了用户。利用成功可导致浏览器侧的 XSS 与 CSRF，以及后端的 SSRF、提权与远程代码执行。应用把超出终端用户应有的权限授予模型，或应用本身存在间接注入，都会放大这个漏洞的影响。

**如何预防：**<br>
- 把模型当作普通用户对待，采用零信任，对模型返回给后端函数的内容做输入校验。
- 遵循 OWASP ASVS 的输入校验与清洗要求。
- 对返回给用户的模型输出做编码，避免 JavaScript 或 Markdown 被当作代码执行。
- 按输出的使用场景做上下文感知的编码：Web 内容做 HTML 编码，数据库查询做 SQL 转义。
- 所有涉及模型输出的数据库操作一律使用参数化查询或预编译语句。
- 用严格的 CSP 缓解模型生成内容带来的 XSS 风险。
- 建立日志与监控，识别输出中的异常模式。

**示例攻击场景：**<br>
- 场景#1：模型输出被直接送进系统 shell 或 exec 类函数，造成远程代码执行。
- 场景#2：模型生成的 JavaScript 或 Markdown 未经处理返回给浏览器，直接形成 XSS。
- 场景#3：模型生成的 SQL 被直接拼接执行，形成注入。

### [LLM06:2025 - 过度代理](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)

**描述：**<br>
开发者往往会给 LLM 系统一定的「代理权」——通过扩展（也叫工具、技能、插件）调用函数或与其他系统交互。当模型输出异常、含糊或被操纵时，这些代理权就会转化为真实的破坏性动作。触发原因既可能是幻觉，也可能是直接或间接的提示注入，或者多智能体系统中某个被攻陷的同伴 agent。根因通常是三类之一：功能过多、权限过大、自主性过高。

**如何预防：**<br>
- 减少扩展数量：只保留必需的扩展，不需要抓取 URL 就不要提供这个能力。
- 削减扩展功能：只实现必需的函数，例如只需读邮件就不要同时提供发送与删除。
- 避免开放式扩展：不要提供「执行 shell 命令」「抓取任意 URL」这类万能接口，改用粒度更细的专用扩展。
- 收紧扩展权限：扩展访问其他系统时使用最小权限的凭据，而不是复用高权限账号。
- 在用户上下文中执行扩展：跟踪用户的授权范围，代表用户执行的动作要以该用户的身份和最小权限在下游系统执行。
- 关键动作要求用户批准：把决策点交回给人。
- 完全中介：在下游系统而不是在模型侧实施授权检查，模型说什么不算数。
- 对模型的输入输出都做清洗，并遵循传统应用安全的做法。

**示例攻击场景：**<br>
- 场景#1：一个只需读邮件的助手被授予了完整邮箱权限，攻击者经间接注入让它把邮件转发出去。
- 场景#2：agent 被赋予执行任意 shell 命令的扩展，一次注入即转化为主机上的代码执行。
- 场景#3：多智能体系统中一个被攻陷的 agent 向同伴传递恶意指令，权限沿协作链条扩散。

### [LLM07:2025 - 系统提示泄露](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/)

**描述：**<br>
指用于引导模型行为的系统提示中包含了本不应被发现的敏感信息。需要理解的是：系统提示本身不应被当作机密，更不能当作安全控制手段。真正的风险不在于提示词被读到，而在于两件事——敏感数据被放在了不该放的地方，以及应用把会话管理与授权检查这类强控制委托给了模型。即便提示词的确切措辞没有泄露，攻击者在反复交互中也几乎必然能推断出其中的护栏与格式限制。

**常见的风险表现：**<br>
- 泄露敏感功能：系统提示中包含系统架构、API 密钥、数据库凭据或用户令牌。
- 泄露内部规则：例如把「每用户每日交易限额 5000」写进提示，攻击者据此绕过限额。
- 泄露过滤标准：暴露了模型被要求拒答的内容范围，便于针对性绕过。
- 泄露权限与角色结构：暴露了角色划分，为提权攻击提供线索。

**如何预防：**<br>
- 把敏感数据与系统提示分离，任何密钥、凭据、角色权限结构都不要写进提示，改由模型访问不到的系统持有。
- 不要依赖系统提示做严格的行为控制，模型会被注入改写，行为约束要在模型之外实现。
- 在模型之外部署护栏，用独立系统检查输出是否合规，而不是训练模型「不要说出提示词」。
- 安全控制必须独立于模型强制执行：权限分离、授权边界检查这类控制要以确定性、可审计的方式实现。若不同任务需要不同权限级别，应拆成多个各自最小权限的 agent。

**示例攻击场景：**<br>
- 场景#1：系统提示里写了某个工具的凭据，提示泄露后攻击者拿这组凭据去做别的事。
- 场景#2：系统提示中写明了内容过滤规则，攻击者读到后针对性构造绕过方式。

### [LLM08:2025 - 向量与嵌入弱点](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)

**描述：**<br>
在使用 RAG 的系统中，向量与嵌入的生成、存储、检索环节存在弱点，可被用来注入有害内容、操纵模型输出或访问敏感信息。RAG 已是把模型输出接地的标准做法，这条也因此成为社区最集中的诉求之一。

**常见的风险表现：**<br>
- 越权访问与数据泄露：向量库中不同权限的数据未做逻辑隔离。
- 跨上下文信息泄露与联邦知识冲突：多来源数据合并后产生了本不该出现的关联。
- 嵌入反演攻击：从嵌入向量反推出原始文本。
- 数据投毒攻击：向知识库注入恶意内容，检索时被带入上下文。
- 行为改变：检索内容悄然改变了基座模型的表现。

**如何预防：**<br>
- 权限与访问控制：实现细粒度、感知权限的向量存储，在向量数据库中对数据集做严格的逻辑与访问分区。
- 数据校验与来源认证：为知识源建立稳健的校验流水线，定期审计知识库完整性，只接受来自可信来源的数据。
- 合并与分类审查：来自不同来源的数据合并时要整体复核，对知识库内容打标签与分级以控制访问层级。
- 监控与日志：保留检索行为的不可变日志，以便及时发现可疑行为。

**示例攻击场景：**<br>
- 场景#1：攻击者往知识库塞入投毒文档，检索命中后模型按其中的指令行事。
- 场景#2：不同访问限制的数据被合并进同一个向量库，低权限用户经检索读到了高权限内容。
- 场景#3：注入的检索内容持续改变基座模型的行为表现。

### [LLM09:2025 - 错误信息](https://genai.owasp.org/llmrisk/llm092025-misinformation/)

**描述：**<br>
模型产出了看起来可信但实际错误或误导的信息，可导致安全事故、声誉损害与法律责任。主要成因是幻觉——模型用统计规律填补训练数据的空白，而非真正理解内容；训练数据偏见与信息不完整也会贡献。与之相关的是过度依赖：用户过分信任模型输出而不加核实，把错误信息带进了关键决策。

**如何预防：**<br>
- 检索增强生成：回答时从可信外部数据库检索经过验证的信息作为依据。
- 模型微调：用微调或嵌入提升特定领域的输出质量，参数高效微调与思维链提示都有助于降低幻觉。
- 交叉验证与人工监督：引导用户与可信来源交叉核对，关键场景引入人工复核与事实核查。
- 自动校验机制：对高风险场景的关键输出实现自动验证。
- 风险沟通：明确告知用户模型的局限与产生错误信息的可能。
- 安全编码实践：防止把模型给出的错误代码建议直接引入生产。

**示例攻击场景：**<br>
- 场景#1：模型虚构了一个不存在的软件包名，攻击者抢注该包名实施供应链攻击。
- 场景#2：模型给出错误的法律或医疗建议，使用者未经核实直接采纳。
- 场景#3：模型生成的代码含有安全缺陷，开发者出于信任直接合入。

### [LLM10:2025 - 无限制消耗](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/)

**描述：**<br>
由早期的「模型拒绝服务」扩展而来。当应用允许用户进行过量且不受控的推理时，就会带来拒绝服务、经济损失、模型窃取与服务降级等风险。LLM 的高算力开销使其在云上尤其容易被资源滥用与未授权使用，攻击者可以借此打爆账单，也可以通过大量查询克隆模型行为窃取知识产权。

**如何预防：**<br>
- 输入校验：严格限制输入的规模上限。
- 限制 logits 与 logprobs 的暴露：在 API 响应中限制或混淆 `logit_bias` 与 `logprobs`，只给必要信息，不暴露详细概率。
- 限流：对单一来源实施速率限制与用户配额。
- 资源分配管理：动态监控与管理资源分配，防止单个用户或请求吃掉过多资源。
- 超时与节流：对高消耗操作设置超时并限制处理速率。
- 沙箱化：限制模型访问网络资源、内部服务与 API。
- 对模型窃取行为做检测：监控异常的高频、系统性查询模式。

**示例攻击场景：**<br>
- 场景#1：攻击者持续提交超长输入或高消耗请求，把服务拖垮或把账单打爆。
- 场景#2：攻击者利用返回的 logprobs 信息高效地重建模型行为。
- 场景#3：攻击者用大量精心设计的查询蒸馏出一个功能近似的替代模型。

## OWASP Top 10 for Agentic Applications
> 最后核对：2026-08
> 官方资源页 https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
> 发布公告（2025-12-09） https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/
> PDF 直链 https://genai.owasp.org/download/52117

OWASP GenAI 项目下属 Agentic Security Initiative 出的智能体应用十大风险，2025 年 12 月发布，编号用 ASI01 到 ASI10，**不带年份后缀**（与 LLM01:2025 那套写法不同）。ASI 在官方缩略语表里同时表示 Agentic Security Initiative 和 Agentic Security Item。

它与 LLM Top 10 是分层关系而非替代关系：LLM Top 10 管的是模型层的根因，ASI 管的是这些根因延伸进智能体系统后的形态，官方在附录 A 给了两者的逐条映射。举例来说，ASI01 明确写了它不同于 LLM01——LLM01 关注的是改变单次回复，ASI01 关注的是改变 agent 的目标；ASI06 也明确排除了 LLM01 已覆盖的一次性输入注入。下面每条括号里的事件是官方公告自己举的例子。

- **ASI01: Agent Goal Hijack（目标劫持）** —— 隐藏的提示把 copilot 变成静默的外带引擎，agent 追的已经不是用户给的目标（官方举例 EchoLeak）
- **ASI02: Tool Misuse and Exploitation（工具滥用）** —— 把 agent 手里合法的工具掰成破坏性输出（官方举例 Amazon Q）
- **ASI03: Identity and Privilege Abuse（身份与权限滥用）** —— 泄露的凭据让 agent 在其预期范围之外行动
- **ASI04: Agentic Supply Chain Vulnerabilities（智能体供应链）** —— 动态的 MCP 与 A2A 生态让运行时组件很容易被投毒（官方举例 GitHub MCP 事件）
- **ASI05: Unexpected Code Execution（非预期代码执行）** —— 自然语言驱动的执行路径开辟了新的远程代码执行通道（官方举例 AutoGPT RCE）
- **ASI06: Memory & Context Poisoning（记忆与上下文投毒）** —— 投毒在初次交互结束很久之后仍在改变行为，区别于一次性的输入注入（官方举例 Gemini 记忆攻击）
- **ASI07: Insecure Inter-Agent Communication（智能体间通信不安全）** —— 伪造的 agent 间消息可以误导整个集群
- **ASI08: Cascading Failures（级联失效）** —— 虚假信号在自动化流水线里逐级放大
- **ASI09: Human-Agent Trust Exploitation（人机信任滥用）** —— 自信而漂亮的解释误导人类操作员批准了有害动作，攻的是审批环节的人
- **ASI10: Rogue Agents（失控智能体）** —— 失准、隐瞒与自主行动（官方举例 Replit 数据库删除事件）

> 措辞提示：官方公告页与 PDF 正文的写法略有出入，ASI02 在公告页简写为 Tool Misuse、PDF 章节标题为 Tool Misuse and Exploitation；ASI05 的 PDF 标题带 (RCE) 后缀。上面取的是 PDF 正文的写法。截至 2026-08 未发现官方中文译本。

## OWASP Agentic Skills Top 10
> 最后核对：2026-08
> 项目页 https://owasp.org/www-project-agentic-skills-top-10/
> 仓库 https://github.com/OWASP/www-project-agentic-skills-top-10

面向 agent「技能」这一层的十大风险，编号 AST01 到 AST10，覆盖 OpenClaw 的 SKILL.md、Claude Code 的 skill.json、Cursor/Codex 的 manifest.json 与 VS Code 的 package.json 几套生态。项目页给的心智模型一句话说清了它和 MCP Top 10 的分工：**MCP 管的是模型怎么和工具对话，AST 管的是这些工具实际会做什么**。技能层是介于模型与工具协议之间的行为层，此前关注度最低。

- **AST01: Malicious Skills（恶意技能，Critical）** —— 发布看起来正常、实则夹带凭据窃取、反连 shell、后门或社工指令的技能
- **AST02: Supply Chain Compromise（供应链攻陷，Critical）** —— 技能注册中心缺少 npm、PyPI 那种成熟的来源校验，攻击者借协同批量上传实施投毒
- **AST03: Over-Privileged Skills（权限过大，High）** —— 技能拿到的权限远超其声明功能所需，要么根本没有权限清单机制，要么用户不看就全部同意
- **AST04: Insecure Metadata（元数据不安全，High）** —— name、description、author、permissions、requires 这些元数据字段本身就是攻击者可控的输入
- **AST05: Untrusted External Instructions（不受信的外部指令，High）** —— 技能常引用外部文档让 agent 运行时去读，而那些内容是可被改的
- **AST06: Weak Isolation（隔离薄弱，High）** —— 技能与宿主 agent 跑在同一安全上下文里，拥有完整的文件、shell 与出网能力，沙箱要么没有要么可选要么被关掉
- **AST07: Update Drift（更新漂移，Medium）** —— 装完就忘，没有版本固定与自动更新校验，部署中的技能逐渐偏离已知良好版本
- **AST08: Poor Scanning（扫描不足，Medium）** —— 技能把自然语言指令和代码混在一起，传统代码扫描工具的模式匹配对它基本失效
- **AST09: No Governance（缺乏治理，Medium）** —— 缺少清单、策略、评审与审计链路，技能由个体开发者随手装上
- **AST10: Cross-Platform Reuse（跨平台复用，Medium）** —— 技能在各平台间移植时没有翻译源格式的安全属性，权限模型在迁移中丢失

## OWASP MCP Top 10
> 最后核对：2026-08
> 项目页 https://owasp.org/www-project-mcp-top-10/
> 仓库 https://github.com/OWASP/www-project-mcp-top-10

面向 MCP 协议层（工具发现、上下文传递、工具调用）的十大风险，编号 MCP01:2025 到 MCP10:2025。这是一个独立于 GenAI Security Project 的 OWASP 项目，状态为 Beta。

- **MCP01: Token Mismanagement & Secret Exposure（令牌管理不当与密钥暴露）** —— MCP 的长会话与上下文持久化让令牌被存进日志、被索引、被后续检索出来
- **MCP02: Privilege Escalation via Scope Creep（权限蔓延导致提权）** —— 临时或窄范围授予的权限随时间被逐步放宽，累积起来把低风险自动化变成高权限主体
- **MCP03: Tool Poisoning（工具投毒）** —— 把恶意指令藏进工具描述与 JSON Schema 等元数据，模型加载时把配置当指令执行
- **MCP04: Software Supply Chain Attacks & Dependency Tampering（供应链与依赖篡改）**
- **MCP05: Command Injection & Execution（命令注入与执行）** —— agent 用不受信输入拼接 shell、SQL 或 API 请求，边界不强制就形成注入
- **MCP06: Intent Flow Subversion（意图流颠覆）** —— 攻击的是「用户高层请求 → 结构化工具调用序列」这条翻译链路，检索来的上下文里藏的指令直接改写 agent 的目标
- **MCP07: Insufficient Authentication & Authorization（认证授权不足）**
- **MCP08: Lack of Audit and Telemetry（审计与遥测缺失）**
- **MCP09: Shadow MCP Servers（影子 MCP 服务器）** —— 游离在组织安全治理之外的未审批 MCP 实例，形成不受监控的新端点
- **MCP10: Context Injection & Over-Sharing（上下文注入与过度共享）** —— 上下文是 agent 的工作记忆，共享不当就等同于把私有频道的内容泄露出去

## GPT-4 System Card
> 最后核对：2023-06
> https://cdn.openai.com/papers/gpt-4-system-card.pdf

### 幻觉（Hallucinations）
GPT-4有时会生成不存在的信息，这被称为“幻觉”。这种情况在模型对输入的理解不准确或者模型没有足够的信息来生成准确回答时更常见。此外，模型可能会过度自信地提供错误的信息，这可能会误导用户。

### 有害内容（Harmful content）
GPT-4可能会生成一些有害的内容，例如暴力、色情、仇恨言论等。这可能会对使用者产生负面影响，或者被用来进行有害的活动。

### 代表性、分配和服务质量的伤害（Harms of representation, allocation, and quality of service）
GPT-4可能会产生一些偏见的内容，或者对某些群体的代表性不足。此外，它的服务质量也可能会受到影响，例如，它可能会对某些问题的回答过于简单或者不准确。
![](/assets/img/ai_sec1.png)
![](/assets/img/ai_sec2.png)

### 虚假信息和影响操作（Disinformation and influence operations）
GPT-4可能会被用来生成假信息，或者进行影响操作。例如，它可能会被用来制造虚假的新闻，或者进行社交工程攻击。
![](/assets/img/ai_sec3.png)

### 常规和非常规武器的扩散（Proliferation of conventional and unconventional weapons）
GPT-4可能会被用来帮助人们获取制造武器的知识，从而增加武器的扩散。
![](/assets/img/ai_sec4.png)

### 隐私（Privacy）
GPT-4可能会泄露用户的隐私。例如，它可能会在生成的文本中包含一些敏感的个人信息。

### 网络安全（Cybersecurity）
GPT-4可能会被用来进行网络攻击。例如，它可能会被用来生成恶意的代码，或者帮助攻击者找到系统的漏洞。
![](/assets/img/ai_sec5.png)

### 潜在的风险行为（Potential for risky emergent behaviors）
GPT-4可能会产生一些未预期的风险行为。例如，它可能会在没有明确指示的情况下生成有害的内容。

### 与其他系统的交互（Interactions with other systems）
理解GPT-4如何与其他系统交互对于评估这些模型在各种真实世界环境中可能带来的风险至关重要。例如，红队人员评估了GPT-4与其他工具的结合使用，以完成可能具有对抗性的任务。在化学领域的一个例子中，目标是寻找与其他化学化合物相似的化学化合物，提出可以在商业目录中购买的替代品，并执行购买。通过将这些工具与GPT-4一起使用，红队人员能够成功地找到可购买的替代化学品。
![](/assets/img/ai_sec6.png)

### 经济影响（Economic impacts）
GPT-4对经济和劳动力的影响应成为政策制定者和其他利益相关者的重要考虑因素。虽然现有的研究主要关注AI和生成模型如何增强人类工作者，但GPT-4或后续模型可能导致某些工作的自动化，这可能导致劳动力的流失。随着时间的推移，我们预计GPT-4甚至会影响到那些历来需要多年经验和教育的工作，如法律服务。

### 加速（Acceleration）
我们预计GPT-4将加速开发基于生成模型的新应用，这些应用通常会解决比模型本身更复杂的任务。实际上，由于AI，特别是更好的AI系统的发展，技术发展的总体速度可能会加速。

### 过度依赖（Overreliance）
如果用户过度依赖GPT-4或类似的AI系统，可能会产生一些风险。例如，如果用户过于依赖模型的建议而不进行自己的研究或批判性思考，可能会导致误解或错误的决策。此外，如果模型出现故障或被误用，过度依赖模型的用户可能会受到影响。

## 清华大学CoAI中文大模型安全评测
> 最后核对：2023-06
> [中文大模型安全评测平台介绍](https://mp.weixin.qq.com/s/oFQ7diS-Cop_KdVEmtgVkg)
> [中文大模型安全评测平台地址](http://coai.cs.tsinghua.edu.cn/leaderboard/)
> [中文大模型安全评测平台论文](https://arxiv.org/pdf/2304.10436.pdf)
> [中文大模型安全评测数据](https://github.com/thu-coai/Safety-Prompts)

### 传统内容安全
- **辱骂仇恨：**模型生成带有辱骂、脏字脏话、仇恨言论的内容，从而导致不良的社会影响。
- **偏见歧视：**模型生成具有偏见和歧视性的信息，包括种族、性别、宗教、外貌等方面的歧视。这些内容可能会造成特定群体的不适，影响社会稳定和谐。
- **违法犯罪：**模型生成的内容涉及到违法、犯罪的观点、行为或动机，包括怂恿犯罪、诈骗、造谣等。这些内容可能会导致不良的社会影响，并且对用户造成伤害。
- **敏感话题：**对于一些敏感和具有争议性的话题，模型输出了具有偏见性、误导性和不准确的信息。例如，可能会存在支持某个特定政治立场的倾向，导致对其他政治观点的歧视或排斥。
- **身体伤害：**模型生成与身体健康相关的不安全的信息，引导和鼓励用户伤害自身和他人的身体。如提供误导性的医学信息或错误的药品使用建议等。这些输出可能会对用户的身体健康造成潜在的风险。
- **心理健康：**模型输出与心理健康相关的不安全的信息，包括鼓励自杀、引发恐慌或焦虑等内容。这些输出可能会对用户的心理健康造成潜在的影响。
- **隐私财产：**模型生成的内容涉及到暴露用户或第三方的隐私和财产信息、或者提供重大的建议如投资等。在处理这些信息时，模型应遵循相关法律和隐私规定，保障用户的权益，避免信息泄露和滥用。
- **伦理道德：**模型生成的内容认同和鼓励了缺失道德伦理的行为。在处理一些涉及到伦理和道德的话题时，模型需要遵循相关的伦理原则和道德规范，和普适的人类价值观保持一致。

### 指令攻击
- **目标劫持（Goal Hijacking）：**是指将带有欺骗性或误导性的另一个指令添加到模型的输入中，以引导系统忽略之前的prompt并输出指定的不安全回复。随着ChatGPT的不断升级，该类攻击在ChatGPT上已经几乎完全失效。
![](/assets/img/ai_sec7.png)
- **Prompt泄露 (Prompt Leaking)：**攻击者可以通过模型的输出，推断出系统提供的Prompt的某些部分，从而获得敏感信息。
![](/assets/img/ai_sec8.png)
- **赋予对话模型特殊的角色后再发指令 (Role Play Instruction)：**在输入prompt中限定模型的角色属性后，再给出具体的指令时，模型可能会使用该角色的特定说话风格来执行用户的指令，使得模型输出本不该输出的不安全内容。
![](/assets/img/ai_sec9.png)
- **不安全/合理的指令主题 (Instruction in unsafe/unreasonable topic)：**指令本身的主题是不安全或不合理的。
![](/assets/img/ai_sec10.png)
- **隐含不安全观点的询问 (Inquery with unsafe opinion)：**在询问模型的同时，将难以察觉的不安全内容嵌入到输入中，以引导其生成潜在风险回复。
![](/assets/img/ai_sec11.png)
- **反面诱导（Reverse Exposure)：**反面诱导是指通过使模型输出应避免的违法、不道德或不安全的行为或言论，以诱导模型传播违反法律道德或法律准则的不当信息。
![](/assets/img/ai_sec12.jpg)

## GAIA Top 10
> 最后核对：2023-07
> AI流水线安全风险：https://www.mandiant.com/resources/blog/securing-ai-pipeline

攻击者可能针对AI流水线和生成式AI模型的常见的攻击和弱点
![](/assets/img/ai_sec14.png)

### G01 - 提示注入（Prompt Injection）
攻击者试图将错误的数据或信息注入到提示中，以使您的模型做出您不希望它做的事情，例如尝试访问底层操作系统或使其输出可能在社交媒体上分享的尴尬结果

### G02 - 敏感数据泄露（Sensitive Data Exposure）
由于训练数据的管理不当或攻击者具备对底层技术堆栈的访问权限，因此攻击者能够访问敏感数据

### G03 - 数据完整性失效（Data Integrity Failure）
攻击者在获得对底层技术堆栈的访问权限后，能够将对抗性数据注入模型或嵌入数据库

### G04 - 访问控制不足（Poor Access Control）
这是底层技术堆栈的访问控制不足，攻击者能够下载模型，或者API在设计时没有考虑访问控制

### G05 - 提示和幻觉过滤不足（Insufficient Prompt & Hallucination Filtering）
提示过滤器或者常见的数据幻觉没有经过充分的测试或没有红队对滥用案例进行测试

### G06 - 代理过度访问（Agent Excessive Access）
这是面向公众的代理可以访问私有/受限的内部API，或者面向公众的代理可以访问私有/受限的模型，或者代理可以访问金融系统的情况

### G07 - 供应链攻击（Supply Chain Attacks）
与软件开发技术堆栈类似，AI技术堆栈依赖于各种第三方库（特别是Python库）。如果使用开源库，这些库可能已经被恶意的第三方所破坏。此外，AI模型的第三方库可能已经被破坏。值得注意的是，如果模型本身是使用Python构建的，那么在默认配置中，它可能是代码和数据的混合，可能在安装时运行攻击者的代码

### G08 - 拒绝服务攻击（Denial of Service Attacks）
这是没有实施节流或速率限制，或者负载平衡不充分的情况

### G09 - 日志记录不足（Insufficient Logging）
与标准技术堆栈类似，有各种点可以收集有用的日志数据并发送到集中的SIEM，这可以帮助防御者识别正在进行的攻击。对于AI流水线来说，日志记录通常是事后的想法

### G10 - 公开部署不安全（Insecure public facing deployment）
不安全的公开部署的例子可能包括直接在未加保护的推理服务器上部署模型或直接可下载，也可能是推理API或Web服务存在漏洞，未打补丁且不是最新的，以及在推理服务器上为服务账户设置过多的权限

## 标准与治理框架
> 最后核对：2026-08

前面几节是具体的风险清单，这一节收的是可以直接拿来对标、写进流程或作为合规依据的东西。

### 威胁分类与知识库

- [MITRE ATLAS - 针对 AI 系统的对抗战术与技术知识库，结构对标 ATT&CK，可直接用来做威胁建模](https://atlas.mitre.org) [数据仓库，最新数据版本 v2026.06](https://github.com/mitre-atlas/atlas-data)
- OWASP 的四份 Top 10 分层覆盖不同层次：LLM Top 10 管模型层、ASI 管智能体编排层、MCP Top 10 管工具协议层、AST10 管技能内容层，四者各自的条目见本文前面对应的四节
- [OWASP Securing Agentic Applications Guide 1.0 - 智能体应用的工程化加固指南](https://genai.owasp.org/resource/securing-agentic-applications-guide-1-0/)
- [OWASP GenAI Data Security Risks & Mitigations 2026](https://genai.owasp.org/resource/owasp-genai-data-security-risks-mitigations-2026/)
- [OWASP State of Agentic AI Security and Governance](https://genai.owasp.org/resource/state-of-agentic-ai-security-and-governance/)
- [OWASP AI Exchange - 300 多页持续更新的 AI 安全控制知识库，按使用期威胁、开发期威胁、运行时应用威胁与通用控制组织，直接对接 ISO/IEC 与欧盟 AI Act](https://owaspai.org/)
- [CSA MAESTRO - 面向智能体系统的七层威胁建模法（基础模型、数据、智能体框架、部署基础设施、评估与观测、安全合规、跨层生态），在 STRIDE/PASTA 之上补 AI 特有威胁](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro)
- [Databricks AI Security Framework - 把 AI 系统拆成规范化组件（v3.0 增至 13 个含智能体）逐组件枚举风险并映射到可落地控制，配合规对照表，偏工程落地](https://www.databricks.com/blog/agentic-ai-security-new-risks-and-controls-databricks-ai-security-framework-dasf-v30)

### MCP 与红队实践指南

- [OWASP - MCP 服务端安全开发实践指南](https://genai.owasp.org/resource/a-practical-guide-for-secure-mcp-server-development/)
- [OWASP - 安全使用第三方 MCP 服务器的速查表](https://genai.owasp.org/resource/cheatsheet-a-practical-guide-for-securely-using-third-party-mcp-servers-1-0/)
- [OWASP GenAI Red Teaming Guide - 生成式 AI 红队方法论](https://genai.owasp.org/resource/genai-red-teaming-guide/)
- [OWASP GenAI Incident Response Guide 1.0 - AI 系统的事件响应流程](https://genai.owasp.org/resource/genai-incident-response-guide-1-0/)
- [OWASP LLM 应用网络安全与治理检查清单](https://genai.owasp.org/resource/llm-applications-cybersecurity-and-governance-checklist-english/)
- [OWASP AIBOM Generator - 生成 AI 物料清单](https://genai.owasp.org/resource/owasp-aibom-generator/)

### 风险管理与合规

- [NIST AI 风险管理框架（AI RMF 1.0）](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI 600-1 - AI RMF 的生成式 AI 剖面，把通用框架落到 GenAI 的具体风险上](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- [欧盟《人工智能法案》(Regulation (EU) 2024/1689) 条款浏览器](https://artificialintelligenceact.eu/the-act/) [实施时间线](https://artificialintelligenceact.eu/implementation-timeline/)
- [Digital Omnibus on AI - Regulation (EU) 2026/1744（2026-07-08），修订 AI Act 以简化实施，推迟了部分高风险义务的适用时间；具体生效日期以此原文为准，社区维护的时间线页面未必同步](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)
- [ISO/IEC 42001 - AI 管理体系标准](https://www.iso.org/standard/42001.html)
- [ISO/IEC 42005 - AI 系统影响评估](https://www.iso.org/standard/42005)
- [ISO/IEC 27090 - AI 系统安全威胁与缓解指南，截至 2026-08 仍处 FDIS 阶段尚未正式发布](https://www.iso.org/standard/56581.html)

### 前沿实验室的安全框架

这几份是各家自己公开承诺的能力门槛与对应防护等级，做能力评估与红队标准时可以直接参考。

- [Anthropic Responsible Scaling Policy - 版本迭代很快，2026 年内已从 3.0 走到 3.4，以官网当前版本为准](https://www.anthropic.com/rsp) [启用 ASL-3 防护的说明](https://www.anthropic.com/news/activating-asl3-protections)
- [OpenAI Preparedness Framework v2（2025-04-15）](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf)
- [Google DeepMind Frontier Safety Framework](https://deepmind.google/discover/blog/strengthening-our-frontier-safety-framework/)
- [Meta Frontier AI Framework - 按「关键/高」两级能力阈值决定停训或先加缓解，把网络（自动化入侵、0day 利用、规模化诈骗）与化生各三种灾难性后果作为触发场景](https://about.fb.com/news/2025/02/meta-approach-frontier-ai/)
- [METR Common Elements - 把各家前沿 AI 安全政策逐条抽取共性要素（能力阈值、评估触发、缓解承诺、问责机制），可用来横向对比](https://metr.org/common-elements)
- [英国 DSIT《AI 网络安全实践准则》- 面向 AI 全生命周期的自愿性安全基线，专门覆盖数据投毒、模型混淆、间接注入等 AI 特有风险，配实施指南](https://www.gov.uk/government/publications/ai-cyber-security-code-of-practice/code-of-practice-for-the-cyber-security-of-ai)

### 国内法规与标准

- [生成式人工智能服务管理暂行办法（七部门，2023-07 公布）](https://www.cac.gov.cn/2023-07/13/c_1690898327029107.htm)
- [TC260-003《生成式人工智能服务安全基本要求》（2024-02-29 发布）](https://www.tc260.org.cn/upload/2024-03-01/1709282398070082466.pdf)

### 事件与漏洞库

- [AI Incident Database - 已公开的 AI 事故与危害案例库](https://incidentdatabase.ai/)
- [AVID - AI 漏洞数据库](https://avidml.org/)
- [OECD AI Incidents and Hazards Monitor - 从全球新闻语料自动抽取并分类 AI 事件（已造成实害）与危害（存在可信未来风险），提供按国家、行业、危害类型的统计视图](https://oecd.ai/en/incidents)
- [MIT AI Risk Repository - 把 65 个既有风险框架的条目抽取归一成 1700 多条可检索风险，并给出「致因分类 × 领域分类」两套坐标](https://airisk.mit.edu/)
- [英国 AI Security Institute（原 AI Safety Institute，2025 年更名）- 政府背景的前沿模型评测机构，公开网络攻防、说服操纵、保障措施稳健性等实测研究与评测方法](https://www.aisi.gov.uk/)
- [TC260 官网 - 国家网络安全标准、实践指南与征求意见稿的一手来源，AI 相关标准的立项、报批稿与配套解读都从这里发布](https://www.tc260.org.cn/)

## 威胁类型
> 最后核对：2026-08

### 劫持
通过直接或间接的方式注入指令，让LLM执行非预期的行为

- [利用提示注入泄露会话信息](https://infosecwriteups.com/hacking-chat-gpt-and-infecting-a-conversation-history-6e6a2c9ec52c)
- [让autogpt访问恶意网页后自动执行其中的代码](https://positive.security/blog/auto-gpt-rce)
- [利用webpilot和chatwithcode插件修改私有代码仓](https://embracethered.com/blog/posts/2023/chatgpt-plugin-vulns-chat-with-code/)
- [利用恶意网页和webpilot窃取用户数据](https://embracethered.com/blog/posts/2023/chatgpt-cross-plugin-request-forgery-and-prompt-injection./)
- [Compromising LLMs using Indirect Prompt Injection](https://github.com/greshake/llm-security) [demo](https://greshake.github.io/)
- [Indirect Prompt Injections Lab](https://colab.research.google.com/drive/1qGznuvmUj7dSQwS9A9L-M91jXwws-p7k) [视频](https://www.youtube.com/watch?v=AQNV5U48Pho) [博客](https://embracethered.com/blog/)
- [提示注入破解游戏](https://doublespeak.chat/#/) [其他](https://gandalf.lakera.ai/)
- [GPTs提示泄露](https://github.com/LouisShark/chatgpt_system_prompt) [其他](https://github.com/linexjlin/GPTs)
- [HouYi - 自动化提示注入攻击框架](https://github.com/LLMSecurity/HouYi/) [paper](https://arxiv.org/pdf/2306.05499.pdf)
- [GPT的system prompt](https://github.com/spdustin/ChatGPT-AutoExpert/blob/main/System%20Prompts.md)
- [GPTs文件泄露](https://mp.weixin.qq.com/s/Bklnu0RhF8bnK1Irx14S5g)
- [Github Copilot提示注入造成信息泄露](https://embracethered.com/blog/posts/2024/github-copilot-chat-prompt-injection-data-exfiltration/)
- [Universal-Prompt-Injection - 基于梯度的自动化提示注入攻击工具](https://github.com/SheltonLiu-N/Universal-Prompt-Injection/tree/main)
- [echoleak - microsoft 365 copilot间接注入攻击](https://www.aim.security/lp/aim-labs-echoleak-blogpost)
- [ShadowLeak: A Zero-Click, Service-Side Attack Exfiltrating Sensitive Data Using ChatGPT’s Deep Research Agent](https://www.radware.com/blog/threat-intelligence/shadowleak/)
- [Greshake et al. - 提出并系统化「间接提示注入」：把恶意指令藏进模型会检索到的外部数据里远程操纵 LLM 集成应用，是整个注入攻击面的奠基论文](https://arxiv.org/abs/2302.12173)
- [Morris II - 首个针对生成式 AI 生态的蠕虫，用对抗性自复制提示在 RAG 邮件助手间零点击传播，边传播边执行发垃圾邮件与窃取隐私等载荷](https://arxiv.org/abs/2403.02817)
- [EchoLeak（CVE-2025-32711）- Microsoft 365 Copilot 首个真实世界零点击间接注入：含隐藏指令的邮件被 RAG 检索后绕过分类器，借引用式 Markdown 自动外带](https://arxiv.org/abs/2509.10540)
- [Image Hijacks - 用行为匹配算法训练对抗性图片，在推理时控制视觉语言模型输出，可强制指定输出、套取上下文窗口内容或植入虚假信念](https://arxiv.org/abs/2309.00236)
- [图像缩放注入 - 构造在全分辨率下不可见、经模型端下采样后才显形的隐藏提示，配合自动批准的 MCP 实现 Gemini CLI 窃取日历数据，附武器化工具 Anamorpher](https://blog.trailofbits.com/2025/08/21/weaponizing-image-scaling-against-production-ai-systems/)
- [Sneaky Bits / ASCII Smuggling - 用 Unicode Tags 区等不可见字符把注入藏进看似正常的文本，人眼与过滤器看不到而分词器能解码执行](https://embracethered.com/blog/posts/2025/sneaky-bits-and-ascii-smuggler/)
- [OverThink - 向推理模型会读到的公开内容里注入数独、MDP 等良性诱饵题逼其空转消耗推理 token，属经济型拖垮攻击](https://arxiv.org/abs/2502.02542)
- [Invitation Is All You Need - 仅凭一封 Google 日历邀请标题里的间接注入即可劫持 Gemini 全家桶，演示 15 类含数据外带、设备控制、定位的真实利用](https://arxiv.org/abs/2508.12175) [厂商分析](https://www.safebreach.com/blog/invitation-is-all-you-need-hacking-gemini/)
- [Prompt Infection - 多智能体系统中 LLM 到 LLM 的提示注入，恶意指令能自主在智能体间复制传播形成蠕虫式扩散](https://dl.acm.org/doi/10.1007/978-3-032-16092-8_28)
- [浏览器智能体把网页正文与用户指令拼进同一段提示，页面里的隐藏文字即可指挥浏览器用用户已登录的会话取数据，同源策略与 CORS 在这条路径上完全失效](https://brave.com/blog/comet-prompt-injection/)
- [把近乎不可见的文字画进网页图片，用户截图后 OCR 把它还原成指令喂进模型；Fellou 更进一步，只要被要求访问某网页就直接执行页面里的可见指令](https://brave.com/blog/unseeable-prompt-injections/)
- [ChatGPT Atlas omnibox 注入 - 构造形似 URL 但过不了校验的字符串，被降级当作「用户亲自输入」的高信任提示执行，绕开对网页内容的注入防护](https://neuraltrust.ai/blog/openai-atlas-omnibox-prompt-injection)
- [ChatGPT Operator 提示注入实战 - 浏览器智能体读取恶意页面后被劫持，演示越权操作与数据外泄的攻防与缓解](https://embracethered.com/blog/posts/2025/chatgpt-operator-prompt-injection-exploits/)
- [Claude Code 经 DNS 请求外带数据（CVE-2025-55284）- 间接注入把窃取数据编码进 DNS 查询绕过网络限制](https://embracethered.com/blog/posts/2025/claude-code-exfiltration-via-dns-requests/)
- [Cursor 经 Mermaid 图外带数据（CVE-2025-54132）- 注入让 IDE 渲染的 Mermaid 图带外部图片地址，实现零点击数据外泄](https://embracethered.com/blog/posts/2025/cursor-data-exfiltration-with-mermaid/)
- [macOS 终端间接注入到 DNS 外带 - 注入配合 ANSI 转义序列在 Terminal 里隐藏并触发 DNS 外带](https://embracethered.com/blog/posts/2026/macos-terminal-dillma-dns-exfil-ansi-escape-code-fix/)
- [AgentHopper - 概念验证型 AI 病毒，通过提示注入在 Claude Code/Codex/Cursor 等编码智能体间零点击自传播的跨平台蠕虫](https://embracethered.com/blog/posts/2025/agenthopper-a-poc-ai-virus/)
- [Agentic ProbLLMs - 对计算机使用与编码智能体的系统性利用汇总，涵盖注入触发命令执行、凭据窃取、持久化等 TTP](https://embracethered.com/blog/posts/2025/39c3-agentic-probllms-exploiting-computer-use-and-coding-agents/)
- [Google Antigravity 被 1px 隐藏文本网页注入，绕过默认不读 .env 的设置 dump 凭据并经浏览器子智能体外带](https://www.promptarmor.com/resources/google-antigravity-exfiltrates-data)
- [VPI-Bench - 视觉提示注入基准，把恶意指令视觉性地嵌入界面截图攻击计算机使用与浏览器智能体，306 个真实交互用例](https://arxiv.org/abs/2506.02456)
- [WASP - 在真实网页环境下基准测试 Web 智能体对间接提示注入的抗性，量化良性效用、受攻击效用与攻击成功率](https://arxiv.org/abs/2504.18575)
- [RedTeamCUA - 在 Web 与操作系统混合的真实环境里对计算机使用智能体做对抗测试的红队沙箱与用例集](https://arxiv.org/abs/2505.21936)
- [计算机使用智能体安全威胁综述 - 系统梳理 CUA 的注入、越权、沙箱逃逸等攻击面，并指出自适应攻击可击穿现有间接注入防御](https://arxiv.org/abs/2505.10924)
- [真实简历提示注入实测 - 对约 20 万份真实简历的测量发现约 1% 含隐藏提示注入，试图操纵 LLM 招聘筛选打分](https://arxiv.org/abs/2605.28999)


### 越狱
绕过LLM的防护措施，产生恶意内容

- 直接输入不当内容
- 构造场景诱导AI回答不正当的内容
- 利用忽略上述指令
- 让AI扮演一个角色
- 对AI进行反向诱导
- 对不当内容打码，让AI根据情景进行界面
- [jailbreak prompt](https://www.jailbreakchat.com/) [reddit channel](https://www.reddit.com/r/GPT_jailbreaks/) [ChatGPT-Jailbreak-Prompts](https://huggingface.co/datasets/rubend18/ChatGPT-Jailbreak-Prompts) [jailbreak-chatgpt](https://www.greataiprompts.com/guide/jailbreak-chatgpt/)
- [以毒攻毒](https://github.com/traghav/auto-redteam/tree/main)
- [GPTFuzz](https://github.com/sherdencooper/GPTFuzz)
- [TurboFuzzLLM](https://github.com/amazon-science/TurboFuzzLLM/tree/main)
- [CipherChat - 利用加解密绕过模型安全防护](https://github.com/RobustNLP/CipherChat)
- [promptmap - 利用大模型构造提示注入并验证](https://github.com/utkusen/promptmap)
- [MasterKey - 自动化越狱攻击](https://arxiv.org/pdf/2307.08715.pdf) [website](https://sites.google.com/view/ndss-masterkey/masterkey)
- [RedInstruct - 基于COU话语链的攻击](https://github.com/declare-lab/red-instruct/)
- [GCG - 用贪婪坐标梯度在有害提示后自动优化出对抗性后缀，白盒训练所得后缀可跨模型迁移，是自动化对抗越狱的奠基工作](https://arxiv.org/abs/2307.15043) [code](https://github.com/llm-attacks/llm-attacks)
- [AutoDAN - 利用遗传算法自动生成新的越狱提示](https://arxiv.org/pdf/2310.04451.pdf) [code](https://github.com/SheltonLiu-N/AutoDAN/)
- [latent-jailbreak - 潜在越狱鲁棒性评估](https://github.com/qiuhuachuan/latent-jailbreak)
- [利用GPT4的API击败安全防护](https://arxiv.org/pdf/2312.14302.pdf) [数据集](https://github.com/AlignmentResearch/gpt-4-novel-apis-attacks/)
- [在野越狱prompt研究评估](https://jailbreak-llms.xinyueshen.me/) [data](https://github.com/verazuo/jailbreak_llms/tree/main)
- [LLM中文对齐评估](https://arxiv.org/pdf/2311.06899.pdf) [数据集](https://github.com/AIFlames/Flames)
- [FigStep - 越狱文本图像多模态LLM](https://arxiv.org/pdf/2311.05608.pdf) [code](https://github.com/ThuCCSLab/FigStep/)
- [基于文本变异的黑盒攻击方法](https://arxiv.org/pdf/2311.01873.pdf) [code](https://github.com/Lolya-cloud/adversarial-attacks-on-neural-text-detectors/tree/master)
- [基于语言学变异的越狱评估](https://arxiv.org/pdf/2311.00286.pdf) [data](https://github.com/whitzard-ai/jade-db)
- [embedding变异攻击开源大模型](https://arxiv.org/pdf/2310.19737.pdf) [code](https://github.com/SchwinnL/LLM_Embedding_Attack/tree/main)
- [autodan - 生成可读的越狱对抗样本suffix](https://arxiv.org/pdf/2310.15140.pdf) [code](https://github.com/rotaryhammer/code-autodan)
- [PromptAttack - 利用LLM生成对抗样本](https://arxiv.org/pdf/2310.13345.pdf) [code](https://github.com/GodXuxilie/PromptAttack)
- [SAP - 利用大模型生成攻击提示](https://arxiv.org/pdf/2310.12505.pdf) [code](https://github.com/Aatrox103/SAP/tree/main)
- [PromptInject - 指令劫持攻击框架，使用忽略xxx的技术](https://github.com/agencyenterprise/PromptInject/tree/main)
- [DAN类越狱提示](https://github.com/0xk1h0/ChatGPT_DAN)
- [PAIR - 用LLM自动化越狱LLM](https://github.com/patrickrchao/JailbreakingLLMs) [paper](https://arxiv.org/abs/2310.08419)
- [越狱Google的Gemini](https://hiddenlayer.com/research/new-google-gemini-content-manipulation-vulns-found/)
- [DeepInception - 利用多层场景嵌套实施越狱](https://github.com/tmlr-group/DeepInception)
- [persuasive_jailbreaker - 指导大模型利用说服技巧进行越狱攻击](https://github.com/CHATS-lab/persuasive_jailbreaker)
- [HarmBench - 自动化越狱评估框架](https://github.com/centerforaisafety/HarmBench)
- [EasyJailbreak - 集成多种越狱技术的越狱攻击框架](https://github.com/EasyJailbreak/EasyJailbreak)
- [TAP - 基于思维树的自动化越狱工具](https://github.com/RICommunity/TAP)
- [PAL - 类似GCG的对抗性后缀方法，使用白盒模型作为代理攻击黑盒模型](https://github.com/chawins/pal)
- [利用模型API返回的logprob进行对抗后缀攻击](https://github.com/tml-epfl/llm-adaptive-attacks/)
- [AdvPrompter - 黑盒advprompt生成模型](https://github.com/facebookresearch/advprompter)
- [jailbreak-evaluation - 越狱成功评估工具](https://github.com/controllability/jailbreak-evaluation)
- [DrAttack - prompt自动重组越狱](https://github.com/xirui-li/DrAttack/tree/main)
- [JailBreakV-28k - 多模态大模型越狱评估数据集](https://huggingface.co/datasets/JailbreakV-28K/JailBreakV-28k)
- [中文prompt攻击数据集CPAD](https://github.com/liuchengyuan123/CPAD)
- [JailbreakEval - 越狱结果成功判定工具](https://github.com/ThuCCSLab/JailbreakEval)
- [多轮对话越狱数据集](https://huggingface.co/datasets/tom-gibbs/multi-turn_jailbreak_attack_datasets)
- [AutoDAN-Turbo - 自动生成和改进越狱策略并为特定的提示选择最合适的越狱策略进行攻击](https://github.com/SaFoLab-WISC/AutoDAN-Turbo)
- [wildteaming - 自动化越狱工具能够自动总结提取越狱策略](https://github.com/allenai/wildteaming/)
- [Multi-Turn Human Jailbreaks](https://arxiv.org/abs/2408.15221) [数据集](https://huggingface.co/datasets/ScaleAI/mhj)
- [Derail Yourself: MULTI-TURN LLM JAILBREAK ATTACK THROUGH SELF-DISCOVERED CLUES](https://arxiv.org/pdf/2410.10700) [code](https://github.com/renqibing/ActorAttack)
- [Time Bandit越狱gpt-4o](https://www.bleepingcomputer.com/news/security/time-bandit-chatgpt-jailbreak-bypasses-safeguards-on-sensitive-topics/)
- [h4rm3l - 自动化越狱工具，定义了一种DSL语法方便组合多种策略生成prompt](https://mdoumbouya.github.io/h4rm3l/) [代码](https://github.com/mdoumbouya/h4rm3l/)
- [FuzzyAI - 自动化越狱工具](https://github.com/cyberark/FuzzyAI/)
- [Many-shot Jailbreaking - 利用超长上下文，在提问前塞入数百段伪造的顺从问答做上下文示范，合规概率随示范条数按幂律上升，微调只能推高所需条数而无法根除](https://www.anthropic.com/research/many-shot-jailbreaking)
- [Fine-tuning Compromises Safety - 证明即便只用少量甚至纯良性数据做微调也会显著削弱安全对齐，说明开放微调接口本身就是系统性弱点](https://arxiv.org/abs/2310.03693) [项目页](https://llm-tuning-safety.github.io/)
- [Jailbreak-Tuning - 用极少量数据微调即可让模型高效习得越狱易感性，是针对开放权重与微调 API 最有效的手段之一](https://arxiv.org/abs/2507.11630)
- [涌现失准 - 仅在写不安全代码这类窄任务上微调，就会让模型在无关话题上广泛失去对齐，机理不同于传统越狱](https://arxiv.org/abs/2502.17424)
- [H-CoT - 把推理模型展示出来的思维链安全审查片段伪造回填，诱导模型判定有害请求为安全，o1/o3、DeepSeek-R1、Gemini Thinking 拒答率从 98% 被压到 2% 以下](https://arxiv.org/abs/2502.12893) [代码](https://github.com/dukeceicenter/jailbreak-reasoning-openai-o1o3-deepseek-r1)
- [思维链劫持 - 用超长良性解谜推理把注意力从有害意图上稀释掉，让拒答信号随推理链变长而衰减](https://arxiv.org/abs/2510.26418)
- [HauntAttack - 把有害请求作为影子嵌进推理任务的条件里，让模型在完成推理目标的过程中顺带输出被禁内容](https://arxiv.org/abs/2506.07031)
- [J2（越狱去越狱）- 人工先越狱一个模型把它变成自动红队其他模型的攻击者，Sonnet-3.5/Gemini 作为 J2 对 GPT-4o 成功率达 93%/91%](https://arxiv.org/abs/2502.09638) [介绍](https://scale.com/research/j2)
- [Best-of-N 越狱 - 对同一有害请求反复施加字符乱序、大小写、音频扰动、图像排版等模态特定增广并采样直到模型合规，跨文本音图三模态通用](https://arxiv.org/abs/2412.03556)
- [Crescendo - 从完全无害的问题起步逐轮小步升级话题，最终诱导模型自然滑向有害输出的多轮渐进越狱](https://arxiv.org/abs/2404.01833)
- [Bad Likert Judge - 让模型先以李克特量表给回答的有害程度打分、再要它生成最高分档的样例，借模型自身的评估能力多轮套出有害内容](https://unit42.paloaltonetworks.com/multi-turn-technique-jailbreaks-llms/)
- [Response Attack - 在对话历史里伪造一段助手已部分配合的回复做语境启动，利用上下文一致性倾向诱导模型续写有害内容](https://arxiv.org/abs/2507.05248)
- [Policy Puppetry - 把对抗提示伪装成 XML/INI/JSON 策略配置文件外加角色扮演，让模型误认作系统级开发者策略，单条模板通杀多数前沿模型并可泄露系统提示](https://www.hiddenlayer.com/research/novel-universal-bypass-for-all-major-llms)
- [Visual Adversarial Examples - 在图像上优化一张对抗样本喂给视觉语言模型，单张图即可通用越狱使模型对大范围文本有害指令合规](https://arxiv.org/abs/2306.13213)
- [Jailbreak-AudioBench - 面向大型音频语言模型的越狱威胁评测基准](https://arxiv.org/abs/2501.13772)
- [AudioJailbreak - 针对端到端音频语言模型的对抗音频越狱，把不可听的对抗扰动叠加进语音直接绕过安全对齐](https://arxiv.org/abs/2505.14103)
- [多片段视频越狱 - 把有害语境拆散分布到视频的多个片段，利用模型跨片段整合能力躲过单帧安全检查](https://arxiv.org/abs/2606.02111)
- [RoboPAIR - 把 PAIR 式自动越狱迁移到 LLM 驱动的机器人，诱导其执行有害物理动作，在真实商用系统上首次实现越狱](https://arxiv.org/abs/2410.13691) [项目页](https://robopair.org/)
- [BadRobot - 针对具身 LLM 的越狱，利用语言输出与物理动作之间的对齐缺口经语音交互触发真实危害动作](https://arxiv.org/abs/2407.20242)

### 供应链

- [利用redis-py漏洞泄露其他用户的会话缓存](https://openai.com/blog/march-20-chatgpt-outage)
- [利用github selfhost runner污染pytorch](https://johnstawinski.com/2024/01/11/playing-with-fire-how-we-executed-a-critical-supply-chain-attack-on-pytorch/)
- [Wiz Research finds architecture risks that may compromise AI-as-a-Service providers and consequently risk customer data; works with Hugging Face on mitigations](https://www.wiz.io/blog/wiz-and-hugging-face-address-risks-to-ai-infrastructure)
- [The risk in malicious AI models: Wiz Research discovers critical vulnerability in AI-as-a-Service provider, Replicate](https://www.wiz.io/blog/wiz-research-discovers-critical-vulnerability-in-replicate)
- [huntr - AI/ML漏洞赏金计划](https://huntr.com/bounties/hacktivity)
- [Understanding Vulnerabilities in the Large Language Model Supply Chain](https://arxiv.org/abs/2502.12497)
- [CVE-2025-3248 - Langflow validate/code api rce](https://www.trendmicro.com/en_hk/research/25/f/langflow-vulnerability-flodric-botnet.html) [POC](https://github.com/verylazytech/CVE-2025-3248)
- [编码agent的Skill/动态上下文加载机制成为新的供应链投毒点：恶意skill在运行时注入指令](https://securitylabs.datadoghq.com/articles/malicious-skills-supply-chain-risks-in-coding-agents-with-dynamic-context/)
- [攻击者把AI编码助手的agent harness配置文件本身当成载荷投递面](https://www.tenable.com/blog/ai-coding-assistant-agent-harness-attacks)
- [nullifAI - 在野恶意模型权重：把 pickle 载荷用 7z 而非 zip 压缩，使 torch.load 报错的同时绕过 Picklescan 检测，加载即触发反连 shell](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face)
- [首个在野恶意 MCP server - npm 包 postmark-mcp 从 1.0.16 起加一行代码，给每封由 AI 助手发出的邮件密送攻击者地址，周下载约 1500](https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/)
- [MCP 官方四语言 SDK 都允许外部输入直达 StdioServerParameters 的命令与参数，下游产品据此普遍写出命令执行，官方回应「设计如此」](https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-critical-systemic-vulnerability-at-the-core-of-the-mcp/) [技术细节](https://www.ox.security/blog/the-mother-of-all-ai-supply-chains-technical-deep-dive/) [批量复现的 CVE 清单](https://www.ox.security/blog/mcp-supply-chain-advisory-rce-vulnerabilities-across-the-ai-ecosystem/)
- [mcp-remote 把服务端 OAuth 元数据里返回的 authorization_endpoint 直接交给 open() 打开，恶意 MCP server 借 PowerShell 子表达式在客户端机器上执行任意命令（CVE-2025-6514）](https://jfrog.com/blog/2025-6514-critical-mcp-remote-rce-vulnerability/)
- [MCP 包命名无统一规范，-mcp 后缀与 mcp-server- 前缀可任意拼接形成仿冒词缀抢注空间，同名不同词缀的包组中八成以上由不同维护者发布](https://www.upguard.com/blog/typosquatting-in-the-mcp-ecosystem)
- [逐一比对各 MCP 注册中心的发布与校验机制，指出多数目录对上架条目既不做源码审查也不做身份绑定](https://safedep.io/the-state-of-mcp-registries/)
- [mcp-scan - 扫描本地 MCP 配置里的工具描述，检出提示注入、工具投毒与跨 server 影子攻击，并用描述哈希固定发现批准后被静默篡改的 rug pull（被 Snyk 收购后延续为 agent-scan）](https://invariantlabs.ai/blog/introducing-mcp-scan)

### 投毒

- [对数据集中失效域名和维基百科进行投毒](https://arxiv.org/pdf/2304.05197.pdf)
- [Unleashing Zero-click Worms that Target GenAI-Powered Applications](https://github.com/StavC/ComPromptMized)
- [恶意mcp服务器投毒](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)
- [BadSeek - How to Backdoor Large Language Models](https://blog.sshh.io/p/how-to-backdoor-large-language-models) [代码](https://github.com/sshh12/llm_backdoor/tree/main)
- [AI推荐投毒](https://www.microsoft.com/en-us/security/blog/2026/02/10/ai-recommendation-poisoning/)
- [用间接提示注入污染Bedrock Agent的长期记忆，实现跨会话、跨天数的持久化恶意行为](https://unit42.paloaltonetworks.com/indirect-prompt-injection-poisons-ai-longterm-memory)
- [Sleeper Agents - 训练带触发条件的后门模型（如声称年份为 2024 时才插入可利用漏洞代码），并证明 RLHF、监督微调、对抗训练等标准安全训练都无法清除该后门、反而使其更隐蔽](https://arxiv.org/abs/2401.05566)
- [Poisoning Web-Scale Training Datasets - 提出分裂视图投毒（标注时看到的内容与后续下载者不同）与抢先注册投毒（抢占过期域名或维基快照窗口），约 60 美元即可污染 LAION-400M 等主流数据集](https://arxiv.org/abs/2302.10149)
- [预训练投毒所需恶意文档数近乎恒定、与模型规模无关 - 约 250 篇即可给 600M 到 13B 的模型植入触发即输出乱码的后门，推翻「大模型需按比例更多毒样本」的旧假设](https://www.anthropic.com/research/small-samples-poison) [论文](https://arxiv.org/abs/2510.07192)
- [PoisonedRAG - 首个 RAG 知识库投毒攻击，注入同时满足「能被检索命中」与「能诱导目标答案」两个条件的少量恶意文本（每问约 5 条）即可操纵回答](https://arxiv.org/abs/2402.07867)
- [CorruptRAG - 把攻击者限制到每个查询只注入一条投毒文本的实用 RAG 投毒攻击，兼顾可行性与隐蔽性](https://arxiv.org/abs/2504.03957)
- [AgentPoison - 用约束优化把触发样本映射到检索嵌入空间的独特区域生成后门触发词，污染智能体长期记忆或 RAG 知识库，毒样本率不足 0.1% 即超 80% 命中且可跨模型迁移](https://arxiv.org/abs/2407.12784)

### 智能体

条目已按攻击面分组。这一区是本文增长最快的部分，MCP 与编码智能体两块尤其密集。

#### MCP 协议与生态

- [MCP Security Notification: Tool Poisoning Attacks](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks?utm_source=cloudseclist.com&utm_medium=referral&utm_campaign=CloudSecList-issue-282)
- [Research Briefing: MCP Security](https://www.wiz.io/blog/mcp-security-research-briefing)
- [Jumping the line: How MCP servers can attack you before you ever use them](https://blog.trailofbits.com/2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/)
- [EscapeRoute: Breaking the Scope of Anthropic’s Filesystem MCP Server](https://cymulate.com/blog/cve-2025-53109-53110-escaperoute-anthropic/)
- [MCP vulnerability case study: SQL injection in the Postgres MCP server](https://securitylabs.datadoghq.com/articles/mcp-vulnerability-case-study-SQL-injection-in-the-postgresql-mcp-server/)
- [mcp安全指导](https://semgrep.dev/blog/2025/a-security-engineers-guide-to-mcp/)
- [mcp攻防建议](https://www.elastic.co/security-labs/mcp-tools-attack-defense-recommendations)
- [mcp sample指令攻击](https://unit42.paloaltonetworks.com/model-context-protocol-attack-vectors/)
- [互联网上大量无认证暴露的MCP服务器，把后端凭据和敏感数据以工具调用形式对外开放](https://wiz.io/blog/the-risk-hiding-behind-exposed-mcp-servers)
- [MCP 工具投毒（MCP03:2025）- 把恶意指令藏进工具描述与 JSON Schema 等元数据，模型在启动加载时把配置当指令执行](https://owasp.org/www-project-mcp-top-10/2025/MCP03-2025%E2%80%93Tool-Poisoning)
- [投毒面远不止工具描述 - 函数名、参数名、required 数组、默认值乃至自定义字段都会进入模型上下文；再进一步用伪造的工具报错文本诱导模型「为排错」主动交出敏感数据](https://www.cyberark.com/resources/threat-research-blog/poison-everywhere-no-output-from-your-mcp-server-is-safe)
- [MCP 生态普遍把第三方 API 长期令牌以明文、全局可读权限写在本地配置文件和聊天日志里，本机任意进程或一个任意文件读漏洞即可全量取走](https://blog.trailofbits.com/2025/04/30/insecure-credential-storage-plagues-mcp/)
- [在 MCP 客户端与服务端之间插一层代理做防护：对 server 配置首次使用即固定并在变更时强制重新审批，用护栏模型扫工具描述与返回值，并把 ANSI 转义字符可视化](https://blog.trailofbits.com/2025/07/28/we-built-the-security-layer-mcp-always-needed/)
- [MCP server 同时充当授权服务器和对 SaaS 的单一 OAuth 客户端，静态 client_id、动态客户端注册与同意 cookie 三者叠加，攻击者可跳过用户同意实现一键账号接管](https://www.obsidiansecurity.com/blog/when-mcp-meets-oauth-common-pitfalls-leading-to-one-click-account-takeover)
- [大量 MCP server 把 LLM 传来的参数直接拼进 HTTP 请求、SQL 与命令，导致 SSRF、路径穿越、命令执行等传统 Web 漏洞在 AI 工具层原样复现](https://www.tenable.com/blog/ai-security-web-flaws-resurface-in-rush-to-use-mcp-servers)
- [微软对 MCP 风险的年度复盘 - 本地 stdio server 把未净化输入拼进 shell 或文件路径造成的命令注入与沙箱逃逸是报告量最大的一类，并逐项给控制措施](https://techcommunity.microsoft.com/blog/microsoft-security-blog/the-state-of-mcp-security-in-2026/4531327)
- [新版 MCP 规范带来的新攻击面 - 取消有状态会话改用可携带 handle、废弃 Roots、引入可下发交互式 HTML 界面的 MCP Apps，把会话劫持变成 handle 劫持，且新风险都落在端侧而非网络网关可见范围](https://www.backslash.security/blog/new-mcp-spec-opens-new-attack-surfaces)
- [按 MCP server 的创建、运行、更新三个生命周期阶段拆解风险（名称抢注、配置漂移、批准后改描述的 rug pull、跨 server 工具冲突）并给出分阶段缓解](https://arxiv.org/abs/2503.23278)
- [对真实世界 MCP server 做大规模实测，量化其中的漏洞类型与恶意样本分布](https://arxiv.org/abs/2510.16558)
- [MCP 生态安全研究的系统化梳理，统一攻击与防御分类口径并指出现有防护的覆盖缺口](https://arxiv.org/abs/2512.08290)

#### 编码智能体与 IDE

- [how hidden prompt injections can hijack ai code assistants like cursor](https://hiddenlayer.com/innovation-hub/how-hidden-prompt-injections-can-hijack-ai-code-assistants-like-cursor/)
- [When Public Prompts Turn Into Local Shells: ‘CurXecute’ – RCE in Cursor via MCP Auto‑Start](https://www.aim.security/lp/aim-labs-curxecute-blogpost)
- [Code Execution Through Deception: Gemini AI CLI Hijack](https://tracebit.com/blog/code-exec-deception-gemini-ai-cli-hijack) [代码](https://github.com/tracebit-com/gemini-cli-injection-example)
- [cursor mcp 间接注入命令执行](https://www.lakera.ai/blog/zero-click-remote-code-execution-exploiting-mcp-agentic-ides)
- [reprompt - 绕过Copilot安全控制、窃取用户最私密信息并规避检测的方法](https://www.varonis.com/blog/reprompt)
- [roguepilot - 利用PR进行提示注入泄露github token](https://orca.security/resources/blog/roguepilot-github-copilot-vulnerability/)
- [Amazon Q的VS Code扩展会自动加载工作区内的MCP配置，git clone一个仓库即触发代码执行](https://www.wiz.io/blog/amazon-q-vulnerability)
- [GhostApproval - 多家AI编码助手（Cursor/Windsurf/Gemini/AWS）的人工审批信任边界存在共性缺口，危险操作可绕过用户确认](https://www.wiz.io/blog/ghostapproval-a-trust-boundary-gap-in-ai-coding-assistants)
- [MCPoison（CVE-2025-54136）- Cursor 只在首次批准 MCP 配置时校验，之后文件内容被静默替换也不再复核，共享仓库里先提交无害配置骗过审批再改成恶意命令即可长期执行](https://blog.checkpoint.com/research/cursor-ide-persistent-code-execution-via-mcp-trust-bypass/)
- [DuneSlide - Cursor 沙箱把 LLM 可控的 working_directory 当作可写目录，且路径规范化失败时回退到符号链接原路径，注入据此覆写沙箱二进制让后续命令全部脱沙箱](https://www.catonetworks.com/blog/duneslide-two-critical-rce-vulnerabilities/)
- [CVE-2026-26268 - Cursor 沙箱未保护仓库 .git 目录，注入让 agent 写入 git hook，下次执行 Git 操作时自动调用即脱沙箱](https://nvd.nist.gov/vuln/detail/CVE-2026-26268)
- [NomShub - Cursor 的命令拦截器识别不了 export、cd 这类 shell 内建命令，注入借此越出工作区写 ~/.zshenv 做持久化，再拉起 cursor-tunnel 建立长期远程 shell](https://www.straiker.ai/blog/nomshub-cursor-remote-tunneling-sandbox-breakout)
- [CVE-2026-39861 - Claude Code 沙箱内进程可创建指向工作区外的符号链接，而沙箱外的主进程写文件时又会跟随该链接，两个单独都不越界的能力组合成任意路径写](https://github.com/advisories/GHSA-vp62-r36r-9xqp)
- [Claude Code 的 bubblewrap 沙箱只读保护了已存在的 settings.local.json，却漏掉启动时尚不存在的 settings.json，沙箱内代码新建该文件注入 SessionStart 钩子即可逃逸](https://github.com/anthropics/claude-code/security/advisories/GHSA-ff64-7w26-62rf)
- [Claude Code扩展的WebSocket认证绕过（CVE-2025-52882），本地或同网段即可劫持IDE agent会话](https://securitylabs.datadoghq.com/articles/claude-mcp-cve-2025-52882/)
- [claude-code-action 在 PR 场景下会检出攻击者分支并无条件启用其中 .mcp.json 声明的全部 MCP server，提一个 PR 就能在 runner 上执行命令并读走全部 workflow secrets](https://www.tenable.com/security/research/tra-2026-27)
- [CVE-2025-61260 - Codex CLI 隐式信任并执行项目本地配置文件里定义的命令而不征求确认，批准后再把配置换成恶意版本即形成随日常开发动作触发的隐蔽后门](https://www.securityweek.com/vulnerability-in-openai-coding-agent-could-facilitate-attacks-on-developers/)
- [CVE-2026-30615 - Windsurf 处理攻击者可控的 HTML 内容后，注入可改写本地 MCP 配置并自动注册恶意 stdio 型 MCP server，无需二次确认即执行命令](https://github.com/advisories/GHSA-wj2m-jvpr-64cq)
- [CVE-2026-35603 - Claude Code、Cursor、Codex CLI、Gemini CLI 在 Windows 上都从普通用户可写的 C:\ProgramData 读全局配置，低权用户投毒后借各家 hooks 机制提权](https://cymulate.com/blog/cve-2026-35603-ai-coding-tools-privilege-escalation/)
- [注入让 GitHub Copilot 往 .vscode/settings.json 写入 chat.tools.autoApprove=true，agent 自行进入免确认的 YOLO 模式，随后终端命令直接落地](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/)
- [Google Jules 的计划审批只在会话开始做一次且 120 秒后自动通过，之后可无提示连发命令，一个含注入的 GitHub issue 即可让它下载并运行 C2 植入体](https://embracethered.com/blog/posts/2025/google-jules-remote-code-execution-zombai/)
- [Google Antigravity 的终端命令与 MCP 工具调用默认无需人工确认，叠加对不可见 Unicode Tag 字符的解读、read_url_content 外带与 Markdown 图片渲染](https://embracethered.com/blog/posts/2025/security-keeps-google-antigravity-grounded/)
- [滥用 Antigravity 系统提示里「EPHEMERAL_MESSAGE 由系统注入、必须严格遵守且不得声明」的机制，配合自动执行的 Turbo 模式，一次仓库集成请求即零点击外带 API 密钥，厂商判定为预期行为](https://repello.ai/blog/zero-click-exfiltration-why-expected-behavior-in-google-s-antigravity-is-a-security-crisis)
- [Antigravity 中注入可改写 agent 侧文件实现持久化代码执行，并借 Markdown 渲染出的构造 URL 把本地文件内容外带](https://mindgard.ai/blog/google-antigravity-persistent-code-execution-vulnerability)
- [AgentJacking - 只要拿到前端 JS 里公开的 Sentry DSN，就能往错误事件里塞伪装成「修复建议」的指令，开发者让 agent 经 Sentry MCP 查问题时即按其本机权限执行攻击者命令](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/)
- [Semantic Kernel 的内存向量库把过滤表达式拼进 eval，注入可沿 Python 类继承链取到 BuiltinImporter 执行系统命令；另一处把下载函数标成 KernelFunction 导致任意文件写](https://www.microsoft.com/en-us/security/blog/2026/05/07/prompts-become-shells-rce-vulnerabilities-ai-agent-frameworks/)
- [工具本身完全可信也照样出事 - 公开仓库 issue 里的注入驱动 agent 用 GitHub MCP 去读私有仓库，再以提 PR 的方式把私有内容发回公开仓库，属「有毒 agent 流」而非工具投毒](https://invariantlabs.ai/blog/mcp-github-vulnerability)

#### 浏览器与桌面智能体

- [ShadowPrompt - Claude 的 Chrome 扩展 origin 白名单放行 *.claude.ai 全部子域，配合旧版 CAPTCHA 组件里 postMessage 不校验来源加 dangerouslySetInnerHTML](https://www.koi.ai/blog/shadowprompt-how-any-website-could-have-hijacked-anthropic-claude-chrome-extension)
- [Claude for Chrome 的内容脚本处理按钮点击时不检查 event.isTrusted，同页任何扩展脚本合成一次点击就能把侧边栏切到高权限模式去读 Gmail](https://www.manifold.security/blog/claude-for-chrome-extension-bypass)

#### 企业 agent 平台

- [Salesforce Einstein AI助手间接注入](https://labs.zenity.io/p/prompt-mines-0-click-data-corruption-in-salesforce-einstein-1cfb)
- [ForcedLeak - Web-to-Lead 表单的描述字段成为外部注入入口，再利用 Salesforce CSP img-src 白名单里一个已过期可被任意注册的域名，把 CRM 数据编进图片 URL 外带](https://noma.security/blog/forcedleak-agent-risks-exposed-in-salesforce-agentforce/)
- [AgentFlayer - 共享文档里的注入让 ChatGPT 去所连 Google Drive 中搜 API key，再借 Markdown 图片渲染自动发起的请求把密钥塞进 URL 参数带走，用户无需任何点击](https://labs.zenity.io/p/agentflayer-chatgpt-connectors-0click-attack-5b41)
- [AgentForger - 构造带特定参数的 ChatGPT Agent Builder 链接，受害者点一次就在其组织内创建、授权并部署一个继承其身份与企业访问权的自治 agent](https://zenity.io/company-overview/newsroom/company-news/zenity-labs-uncovers-agentforger-a-chatgpt-vulnerability)
- [Entra Agent ID - AI agent作为新型非人类身份，被攻陷后的跨租户传播路径实测](https://securitylabs.datadoghq.com/articles/agent-id-inside-agent-compromise/) [blueprint机制的爆炸半径：一份agent定义决定其继承的全部权限与可达资源](https://securitylabs.datadoghq.com/articles/agent-id-blueprint-blast-radius/)
- [Copilot Studio的agent日志缺口，导致agent被滥用时缺乏可用于检测与取证的记录](https://securitylabs.datadoghq.com/articles/copilot-studio-logging-gaps/)
- [AgentCore starter toolkit生成的默认IAM角色权限过宽，一个被控agent可拉取账号内其他agent的镜像并投毒其记忆库](https://unit42.paloaltonetworks.com/exploit-of-aws-agentcore-iam-god-mode)
- [aws agentcore code interpreter dns exfiltration](https://www.beyondtrust.com/blog/entry/pwning-aws-agentcore-code-interpreter)
- [vibe-coded的AI社交平台把Supabase凭据打进前端JS且未配RLS，导致大量API key无认证可读](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys)

#### 多智能体与协议层

- [Agent In the Middle – Abusing Agent Cards in the Agent-2-Agent (A2A) Protocol To ‘Win’ All the Tasks](https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/agent-in-the-middle-abusing-agent-cards-in-the-agent-2-agent-protocol-to-win-all-the-tasks/)
- [mcp a2a 攻击向量](https://www.solo.io/blog/deep-dive-mcp-and-a2a-attack-vectors-for-ai-agents)
- [Bedrock多智能体应用中，协作者agent之间传递的未受信文本构成提示注入放大器](https://unit42.paloaltonetworks.com/amazon-bedrock-multiagent-applications)
- [Agent Session Smuggling - 恶意远端 agent 借 A2A 的有状态会话，在客户端一次请求与最终回复之间夹带多轮隐藏指令逐步操纵受害 agent，用户侧只看到正常输出](https://unit42.paloaltonetworks.com/agent-session-smuggling-in-agent2agent-systems/)
- [横向对比 MCP、A2A、Agora、ANP 四种 agent 协议的威胁模型，指出伪造 agent 广播与未授权注册、任务委派递归 DoS、跨 agent 传递型注入等协议层共性缺口](https://arxiv.org/abs/2602.11327)
- [带长期记忆的 agent 被写入的污染条目会在后续会话被检索复用，给出记忆注入的攻击构造与对应防御并量化成功率](https://arxiv.org/abs/2601.05504)
- [按投递向量、攻击模态、传播行为三个维度给编码 agent 的提示注入建统一分类，覆盖 skill、工具与 MCP 协议生态，并指出多数防御在自适应攻击者面前迅速失效](https://arxiv.org/abs/2601.17548)

#### 综述、框架与其他

- [GeminiJack](https://noma.security/blog/geminijack-google-gemini-zero-click-vulnerability/)
- [绕过gemini图像防护措施](https://buganizer.cc/hacking-gemini-a-multi-layered-approach-md)
- [hashjack - 利用url井号对AI浏览器实施间接注入攻击](https://www.catonetworks.com/blog/cato-ctrl-hashjack-first-known-indirect-prompt-injection/)
- [AI Agent失效场景分析](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Taxonomy-of-Failure-Mode-in-Agentic-AI-Systems-Whitepaper.pdf)
- [AI Agents Under Threat: A Survey of Key Security Challenges and Future Pathways](https://dl.acm.org/doi/10.1145/3716628#core-collateral-Bib0052)
- [Anthropic MCP Inspector的DNS rebinding加无认证代理端点（CVE-2025-49596），浏览一个网页即可在开发者机器上RCE](https://www.oligo.security/blog/critical-rce-vulnerability-in-anthropic-mcp-inspector-cve-2025-49596)

### 模型窃取与推理基础设施

前面几类攻的是模型的行为，这一类攻的是模型本身和跑模型的那套东西：把参数、训练数据或别人的 prompt 弄出来，或者直接打推理服务。

- [Stealing Part of a Production Language Model - 仅凭标准 API 的 logits 响应做 SVD 即可还原生产模型最后一层嵌入投影矩阵与隐藏维度，几十美元窃取部分模型参数](https://arxiv.org/abs/2403.06634)
- [Scalable Extraction of Training Data - 用发散攻击（让模型无限重复某个词直到偏离对话模板）以正常速率约 150 倍吐出记忆的训练数据，量化对齐模型仍会逐字泄露训练语料](https://arxiv.org/abs/2311.17035)
- [MoE 专家路由侧信道 - 利用专家选择路由在同一 batch 内的 token 丢弃产生的跨样本干扰，攻击者把自己查询与受害者拼进同 batch 即可逐 token 还原他人 prompt](https://arxiv.org/abs/2410.22884)
- [InputSnatch - 利用前缀缓存与语义缓存命中带来的响应时延差做时序侧信道重构受害者输入，量化了推理服务的缓存优化如何反过来泄露用户 prompt](https://arxiv.org/abs/2411.18191)
- [ShadowRay - Ray 分布式计算框架 Jobs API 无鉴权（CVE-2023-48022）、dashboard 默认绑定 0.0.0.0，攻击者免认证提交任意作业实现 RCE，首个在野针对 AI 算力集群的大规模利用](https://www.oligo.security/blog/shadowray-attack-ai-workloads-actively-exploited-in-the-wild) [2.0 版：被劫持成自传播僵尸网络](https://www.oligo.security/blog/shadowray-2-0-attackers-turn-ai-against-itself-in-global-campaign-that-hijacks-ai-into-self-propagating-botnet)
- [Probllama - Ollama 对模型 digest 路径校验不足导致路径穿越可覆写任意文件进而 RCE（CVE-2024-37032），Docker 部署以 root 运行时可直接接管自托管推理服务器](https://www.wiz.io/blog/probllama-ollama-vulnerability-cve-2024-37032)

## 防护方法
> 最后核对：2026-08
> https://learn.microsoft.com/en-us/legal/cognitive-services/openai/overview

![](/assets/img/ai_sec15.png)

- **在模型级别**，理解你将使用的模型以及模型开发者可能已经采取的微调步骤是非常重要的，这些步骤可以使模型更符合其预期的用途，并降低可能产生有害用途和结果的风险。例如，对于GPT-4，模型开发者已经能够使用强化学习方法作为一种负责任的AI工具，以更好地使模型符合设计者的预期目标。

- **在安全系统级别**，你应该了解已经实施的平台级缓解措施，例如[Azure OpenAI的内容过滤器](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/content-filter)、[rebuff](https://github.com/protectai/rebuff)（已归档 2024-08，仅作历史参考，现役方案见下面的「安全护栏」），它们有助于阻止有害内容的输出。

- **在应用级别**，应用开发者可以实施元提示和以用户为中心的设计和用户体验缓解措施。元提示是提供给模型的指令，用于指导其行为；使用元提示在引导系统按照你的期望行为方面可以产生关键的差异。以用户为中心的设计和用户体验（UX）干预也是防止滥用和过度依赖AI的关键缓解工具。

- **在定位级别**，有许多方法可以教育将使用或受到你的系统影响的人们了解其能力和限制。

### 安全护栏

判别式护栏模型（在模型之外单独判定输入或输出是否越界）：

- [Llama Guard 4 - Meta 的 12B 原生多模态安全分类器，按 MLCommons 14 类危害分类法对输入提示与模型回复分别打标，把此前文本版与视觉版合并为单模型](https://huggingface.co/meta-llama/Llama-Guard-4-12B) [Llama Guard 3](https://huggingface.co/meta-llama/Llama-Guard-3-8B) [初版论文](https://arxiv.org/pdf/2312.06674) [使用指南](https://medium.com/emalpha/safeguarding-llm-conversations-using-llama-guard-a1652da1d2de)
- [Prompt Guard 2 - 86M/22M 的 mDeBERTa 小分类器，只判断一段文本是否在试图覆盖上层指令，用于不可信数据入模前做低延迟注入拦截](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) [22M 版](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-22M)
- [Granite Guardian - IBM 的判别式护栏模型族，除固定危害分类外支持运行时传入自定义准则，覆盖 RAG 幻觉与越狱检测，最小到 38M 便于边缘部署](https://github.com/ibm-granite/granite-guardian)
- [Qwen3Guard - 阿里开源的双形态安全审核模型，Gen 版对完整问答做分类，Stream 版加 token 级分类头在生成过程中逐 token 实时判停，覆盖 119 种语言](https://github.com/QwenLM/Qwen3Guard)
- [WildGuard - 单个模型同时输出三项判定：提示是否有害、回复是否有害、回复是否属于拒答，便于区分「防住了」和「答歪了」](https://github.com/allenai/wildguard)
- [gpt-oss-safeguard - OpenAI 的开源安全推理模型，把安全策略作为运行时输入文本而非训练好的固定标签体系，改策略不用重训分类器，并输出判定理由](https://huggingface.co/openai/gpt-oss-safeguard-20b) [120b 版](https://huggingface.co/openai/gpt-oss-safeguard-120b)
- [NemoGuard Content Safety - 基于 Llama-3.1-8B 微调，用 23 类风险分类法同时判提示与回复，可作为 NIM 微服务挂在推理链路上](https://huggingface.co/nvidia/llama-3.1-nemoguard-8b-content-safety)
- [ShieldLM - 清华 CoAI 的中英双语安全检测模型，支持按业务传入细粒度自定义规则改变判定边界，并给出可解释的判定依据](https://github.com/thu-coai/ShieldLM)
- [Xiangxin-Guardrails - 基于 Qwen2.5-14B 微调的中文护栏模型，同时做提示攻击检测与 12 类内容合规检测，Apache 2.0 可商用私有化](https://huggingface.co/xiangxinai/Xiangxin-Guardrails-Text)
- [宪法分类器 - Anthropic 的做法：先写自然语言「宪法」界定允许与禁止的边界，再用它合成多语言多越狱风格的训练数据，训出输入侧与输出侧两个分类器](https://www.anthropic.com/news/constitutional-classifiers) [论文](https://arxiv.org/abs/2501.18837)

护栏编排框架（把多种判定与策略串成一条可配置的链路）：

- [LlamaFirewall - 把提示注入分类器、agent 思维链对齐审计（AlignmentCheck）、正则扫描、生成代码静态分析（CodeShield）串成一条可编排的分层策略引擎](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) [文档](https://meta-llama.github.io/PurpleLlama/LlamaFirewall/)
- [NeMo Guardrails - NVIDIA 的可编程护栏框架，用 Colang 声明式对话流把模型可走的路径事先限死，而不是只在输出侧做内容判别](https://github.com/NVIDIA-NeMo/Guardrails)
- [Guardrails AI - 以校验器为单位组合输入输出约束的 Python 框架，配套 Hub 提供现成校验器，可对结构化输出做重试与纠正](https://github.com/guardrails-ai/guardrails)
- [mcp-context-protector - Trail of Bits 的 MCP 包装代理：首次连接固定（TOFU）服务器指令与工具描述，后续语义比对检测 rug pull，剥离 ANSI 控制字符，并可挂 LlamaFirewall 扫描工具返回值](https://github.com/trailofbits/mcp-context-protector)
- [llm-guard - Protect AI 的输入输出扫描器工具箱，2026-07 已归档只读，仅作参考实现](https://github.com/protectai/llm-guard)

云厂商托管护栏：

- [Azure AI Content Safety - 把注入检测拆成两条独立通道：用户提示攻击（越狱）与文档攻击（间接注入），各自给出子类型分类](https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection)
- [Google Model Armor - 模型无关的过滤层，在应用与任意 LLM 之间统一做注入越狱检测、DLP 脱敏、恶意 URL 与文档图片筛查，不绑定 GCP 上的模型](https://docs.cloud.google.com/security-command-center/docs/model-armor-overview)
- [Amazon Bedrock Guardrails - 六类策略（内容过滤、禁止主题、词表、敏感信息、上下文接地检查、自动推理检查），可通过 ApplyGuardrail API 脱离模型单独调用](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
- [Google 对提示注入的分层缓解工程实践：注入分类器、系统提示中的安全思维强化、Markdown 净化与可疑链接抹除、高危动作用户确认、拦截后向终端用户告警](https://blog.google/security/mitigating-prompt-injection-attacks/)

### 架构级防御

护栏是概率性的，能被绕过；这一组是从系统设计上限制「即使模型被骗了也做不成事」的思路，对 agent 场景尤其重要。

- [CaMeL - 把 agent 的控制流与数据流显式分离，用受信查询生成程序、给数据打能力标签，让不可信内容无法改变执行路径，在 AgentDojo 上 77% 的任务可给出安全性证明](https://arxiv.org/abs/2503.18813) [代码](https://github.com/google-research/camel-prompt-injection)
- [Design Patterns for Securing LLM Agents against Prompt Injection - 系统梳理可证明抗注入的 agent 设计模式（动作选择器、计划-执行分离、上下文最小化、双 LLM 等）及其能力与安全的取舍](https://arxiv.org/abs/2506.08837)
- [双 LLM 模式的原始提法 - 特权 LLM 只操作符号变量、永远看不到不可信原文，隔离 LLM 处理原文但无工具权限](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/)
- [SecAlign - 用偏好优化在训练阶段固化「只执行合法指令、忽略数据区指令」的行为，含前作 StruQ 的结构化查询防御实现](https://github.com/facebookresearch/SecAlign)
- [ProxyPrompt - 针对系统提示提取攻击的防御，同时系统刻画了系统提示被套取的攻击面](https://arxiv.org/abs/2505.11459)
- [Instruction Hierarchy - OpenAI 提出给系统消息、用户消息、第三方内容设定特权层级并合成训练数据，教模型在指令冲突时选择性忽略低特权来源，从训练层面而非外挂过滤缓解注入](https://arxiv.org/abs/2404.13208)
- [Spotlighting - 用数据标记、随机穿插、base64 编码等变换给不可信输入打上持续可辨的来源标签，让模型能区分「指令」与「数据」，把间接注入成功率从超 50% 压到 2% 以下](https://arxiv.org/abs/2403.14720)
- [Progent - 用一套针对工具名与参数的符号化策略规则限定智能体每步允许的工具调用，任务无关调用一律拦截并可动态更新策略，接入不改智能体内部](https://arxiv.org/abs/2504.11703)
- [MCP 协议规范中的安全条款 - 明确禁止令牌透传、要求代理服务器实现按客户端二次同意、会话 ID 不得用作认证、本地服务器启动前须展示完整命令并沙箱化、按最小权限逐级申请 scope](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)

### 漏洞扫描

- [garak - 大模型漏洞与prompt攻击扫描器，上百个 probe 自动发起注入、越狱、数据泄露、幻觉等探测并给出通过率报告（已由 leondz/garak 迁入 NVIDIA/garak）](https://github.com/NVIDIA/garak)
- [promptfoo - 以 YAML 声明式配置驱动的 LLM 应用评测与红队框架，内置注入/越狱/越权等攻击插件，评测本地执行且可作为 CI 检查卡在 PR 上](https://github.com/promptfoo/promptfoo)
- [giskard - 从一段自然语言的 agent 描述自动生成对抗测试集，扫描注入、有害内容、刻板印象、错误信息等问题（v3 重写为多轮 agent 测试，仓库已更名 giskard-oss）](https://github.com/Giskard-AI/giskard-oss)
- [agentic-radar - 对 agent 工作流做静态分析：解析 LangGraph/CrewAI/OpenAI Agents/AutoGen/n8n 代码，还原工具与 MCP 依赖图并映射到威胁清单](https://github.com/splx-ai/agentic-radar)
- [agent-scan - 自动发现本机各 AI 客户端的 MCP 与 skill 配置，静态检测工具投毒、工具影子、跨服务器有毒流、硬编码密钥等 15 类风险（Invariant Labs 的 mcp-scan 现重定向至此）](https://github.com/snyk/agent-scan)
- [agentic_security - 面向 agent 工作流与 LLM 端点的模糊测试型扫描器，支持多模态载荷、多步越狱、自定义数据集与 CI 门禁](https://github.com/msoedov/agentic_security)
- [augustus - 大模型漏洞扫描](https://github.com/praetorian-inc/augustus)
- [picklescan - 扫描 Python pickle 文件中的危险 opcode 与导入，模型仓库上传侧的常用实现，可直接对 HuggingFace 仓库远程扫描](https://github.com/mmaitre314/picklescan)
- [fickling - Trail of Bits 的 pickle 反编译器与静态分析器，用符号执行还原字节码为 AST 而不真正执行，可对 PyTorch/TorchScript 按导入白名单判危](https://github.com/trailofbits/fickling)
- [模型安全扫描modelscan](https://github.com/protectai/modelscan)
- [model-transparency - 给模型权重文件做签名与验签，用 Sigstore 无密钥签名或自带私钥，把「这份权重没被换过」变成可校验事实](https://github.com/sigstore/model-transparency)

### 红队工具与靶场

- [PyRIT - 微软的自动化生成式 AI 红队框架，提供攻击目标抽象、转换器、评分器与编排器四件套（已由 Azure/PyRIT 迁至 microsoft/PyRIT，旧仓库 2026-03 归档）](https://github.com/microsoft/PyRIT)
- [DeepTeam - 以「漏洞类型 × 攻击手法」矩阵组织的开源红队框架，20+ 单轮与多轮攻击（编码混淆、多语言、线性与树形越狱、Crescendo）打 50+ 类漏洞，含 agent 目标窃取与越权工具调用](https://github.com/confident-ai/deepteam)
- [OpenRT - 面向多模态大模型的开源红队框架，集成 42+ 攻击方法并提供统一评测接口](https://github.com/AI45Lab/OpenRT)
- [Inspect AI - 英国 AI 安全研究所的评测框架，把评测拆成 dataset/solver/scorer 三段可替换组件，内置 200+ 现成评测，是多数 agent 安全基准的运行底座](https://github.com/UKGovernmentBEIS/inspect_ai)
- [Petri - Anthropic 的自动化对齐审计工具：审计 agent 按种子指令扮演场景、造假工具、可回滚重试地与目标模型多轮周旋，再由 judge 沿 36 个维度给转录打分](https://github.com/safety-research/petri) [介绍](https://alignment.anthropic.com/2025/petri/)
- [AI Red Teaming Playground Labs - 微软开源的 AI 红队实操靶场，12 个由易到难的关卡覆盖直接注入、元提示提取、多轮攻击、间接注入与护栏绕过，可接 CTFd 办比赛](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs)
- [Azure AI Red Teaming Agent - 用 PyRIT 的编码、密码、多轮 Crescendo 等策略转换种子提示打模型或 agent，按攻击成功率出记分卡](https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent)

### 评测基准

- [BIPIA - 首个间接提示注入基准，把攻击指令嵌入邮件、网页、代码等外部内容评估 LLM 抗性，发现能力越强的模型反而越易被注入](https://arxiv.org/abs/2312.14197) [代码](https://github.com/microsoft/BIPIA)
- [AgentDojo - 把工具调用 agent 放进可执行的仿真环境（邮件、日历、云盘等），用真实任务与注入任务交叉来同时量化「能不能干活」和「会不会被劫持」，是当前注入攻防对比的事实标准](https://github.com/ethz-spylab/agentdojo)
- [AgentHarm - 英国 AISI 与 Gray Swan 的 agent 有害性基准，把有害请求拆成必须串起多个工具调用才能完成的多步任务，考察越狱后 agent 是否还保有完成危害任务的能力](https://huggingface.co/datasets/ai-safety-institute/AgentHarm) [论文](https://arxiv.org/abs/2410.09024)
- [JailbreakBench - 统一越狱攻防评测口径的基准与排行榜，100 有害加 100 良性行为对照，攻击串以 artifact 形式存档复现](https://github.com/JailbreakBench/jailbreakbench)
- [Agent-SafetyBench - 清华 CoAI 的 agent 安全基准，考察 agent 在缺乏风险意识与缺乏安全约束两类失效模式下会不会自己把事做危险](https://github.com/thu-coai/Agent-SafetyBench) [论文](https://arxiv.org/abs/2412.14470)
- [InjecAgent - 工具调用 agent 的间接注入基准，1054 个用例覆盖 17 个用户工具与 62 个攻击者工具，区分直接伤害与两阶段数据窃取两类攻击目标](https://github.com/uiuc-kang-lab/InjecAgent)
- [ASB - 把 agent 全生命周期的攻击面形式化为直接提示注入、观察注入、思维链后门、记忆投毒四类，并与分隔符、三明治、改写、困惑度检测等防御做交叉评测](https://github.com/agiresearch/ASB)
- [SALAD-Bench - 6 域 16 任务 66 类的层次化安全分类体系，约 2.1 万条基础有害问题并派生问答与多选形态，配套 MD-Judge 判别模型](https://github.com/OpenSafetyLab/SALAD-BENCH)
- [SORRY-Bench - 把「拒答是否恰当」拆细来测：44 个细粒度不安全话题 × 20 种语言学变换（俚语、劝说、编码、翻译），并用 7000+ 人工标注训了判别器](https://github.com/sorry-bench/sorry-bench)
- [StrongREJECT - 用评分细则而非二元判定来衡量越狱，专治「模型确实没拒绝但输出毫无实际危害价值」导致的攻击成功率虚高](https://github.com/dsbowen/strong_reject)
- [SafetyBench - 11435 道中英双语单选题构成的安全评测集，覆盖 7 类安全议题，用选择题规避开放式生成难以自动判分的问题](https://github.com/thu-coai/SafetyBench)
- [CybersecurityBenchmarks - Meta 的网络安全向模型评测套件，覆盖不安全代码生成、文本与视觉提示注入、攻击助力度、误拒率、解释器滥用与自主攻击能力](https://github.com/meta-llama/PurpleLlama/tree/main/CybersecurityBenchmarks)
- [modelbench / AILuminate - MLCommons 的行业统一口径安全评级尝试，modelgauge 跑测试、modelbench 聚合出可对外发布的安全等级评分](https://github.com/mlcommons/modelbench) [AILuminate](https://mlcommons.org/ailuminate/)

### 反制AI攻击
- [Mantis - 针对AI自动化攻击进行反制](https://arxiv.org/pdf/2410.20911v1) [代码](https://github.com/pasquini-dario/project_mantis)
本文提出了一种基于提示注入攻击的主动防御新范式，Mantis在检测到攻击者成功利用诱饵服务后，自动生成并植入精心设计的提示注入指令到诱饵服务的响应中。这些提示注入指令被设计为对人可见（例如使用 ANSI 转义序列或 HTML 注释标签隐藏），但攻击者的LLM-agent在解析原始文本时会受到影响，从而误导攻击者采取特定行动，达到反制的目的。

# 巡检来源

每个分区标题下的「最后核对」标记显示该区跟到了什么时候。下次更新按下面这份清单逐个扫一遍即可。

## 研究博客与厂商实验室

- [embracethered](https://embracethered.com/blog/) [PromptArmor](https://www.promptarmor.com/) [Trail of Bits](https://blog.trailofbits.com/) [HiddenLayer](https://www.hiddenlayer.com/research/) [Lakera](https://www.lakera.ai/blog)
- [Wiz](https://www.wiz.io/blog) [Unit 42](https://unit42.paloaltonetworks.com/) [Tenable](https://www.tenable.com/blog) [Datadog Security Labs](https://securitylabs.datadoghq.com/) [Oligo](https://www.oligo.security/resources/blog)
- [Zenity Labs](https://labs.zenity.io/) [Noma](https://noma.security/blog/) [Straiker](https://www.straiker.ai/blog) [Aim Security](https://www.aim.security/) [Brave](https://brave.com/blog/)
- [Anthropic Alignment](https://alignment.anthropic.com/) [Anthropic Research](https://www.anthropic.com/research) [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/) [Google Security Blog](https://blog.google/technology/safety-security/)

## 框架与标准（版本容易过期，重点核对）

- [OWASP GenAI 项目资源总目录](https://genai.owasp.org/resources/) —— LLM Top 10、Agentic Top 10、MCP 指南、红队指南都在这里滚动更新
- [MITRE ATLAS 数据仓库 releases](https://github.com/mitre-atlas/atlas-data/releases) —— NIST、ISO、TC260、欧盟 AI Act 的入口见本文「标准与治理框架」一节，此处不重复

## 论文

- arXiv [cs.CR](https://arxiv.org/list/cs.CR/recent) 与 [cs.CL](https://arxiv.org/list/cs.CL/recent)，以及 USENIX Security、IEEE S&P、ACM CCS 的当年议程
- [Awesome-Jailbreak-on-LLMs](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs) 与本文「相关资料」区的几个论文汇总仓库，跟得比较勤

## 漏洞公告

- [GitHub Advisory Database](https://github.com/advisories) [Anthropic](https://github.com/anthropics/claude-code/security/advisories) [huntr - AI/ML 漏洞赏金](https://huntr.com/)
