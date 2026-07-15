# 无审查大模型（Uncensored LLMs）调研报告

> 调研日期：2026-07-15 · 关注区间：2024–2026
> 语境：从「隐私保护 / 本地部署」角度审视无审查开源大模型的技术、生态与风险。

---

## 摘要

「无审查大模型」指去除或削弱了内置**拒答对齐（safety alignment / refusal）**的开源大语言模型。它们通常不是从零训练，而是在已有开源基座（Llama、Qwen、Mistral、Gemma 等）之上，通过**微调（fine-tuning）**或**abliteration（定向消融）**等技术，让模型不再对敏感、争议或越界的请求给出「我无法协助」式的拒绝。

在隐私语境下，这类模型的核心吸引力并不在于「无审查」本身，而在于它们几乎总是**本地 / 离线运行**：模型权重公开，可在自己的设备上跑，提示词与输出**不经过任何第三方服务器**。因此本报告将「无审查」与「本地化隐私」两条线索并置讨论，并明确其**法律与伦理风险**。

---

## 1. 什么是「无审查」模型？

主流商用模型（ChatGPT、Claude、Gemini）都经过 RLHF / 安全对齐，会主动拒绝一类被判定为有害或违规的请求。「无审查」模型的目标是移除这层「拒答刹车」，让模型：

- 对更广泛的话题作答（包括成人、暴力、争议政治、安全研究等）；
- 减少「说教式」免责声明和道德评判；
- 更贴近**基座模型**本身的知识与「人格」。

需要区分两种技术路径，它们产出的「无审查」性质不同：

| 路径 | 做法 | 特点 |
|------|------|------|
| **微调（fine-tuning）** | 用不含拒答样本、甚至含顺从样本的数据集重新训练 | 改变模型「说什么」；输出更稳定、可靠；代表：Dolphin 系列 |
| **Abliteration（定向消融）** | 不重训，直接在权重层面抹掉「拒绝方向」 | 改变模型「不说什么」（即不再拒答）；更贴近原模型知识，但可能引入输出不稳定 |

社区普遍反馈：**微调模型比 abliterated 模型更稳定**，abliteration 在多样化提示下可能出现输出不一致，而微调能产出更可靠的结果。

---

## 2. Abliteration 技术原理

Abliteration 是 2024 年起流行的「无需重训即可去审查」的核心技术，由 Maxime Labonne 的科普文章推广开来。其理论基础是一项发现：**指令微调模型的「拒绝」行为，由残差流（residual stream）激活空间中的单一方向所调控**。

**求「拒绝方向」的步骤：**
1. 用一批**有害指令**和一批**无害指令**分别喂给模型；
2. 记录最后一个 token 位置的残差流激活；
3. 计算有害 / 无害激活的**均值之差**；
4. 归一化，得到「拒绝方向」（refusal direction）向量。

**两种施加方式：**
- **推理时干预（inference-time intervention）**：对每个写入残差流的组件（如注意力头），实时计算其输出在「拒绝方向」上的投影并减去。**不改权重**，可逆。
- **权重正交化（weight orthogonalization）**：直接、永久修改权重矩阵，使其与「拒绝方向」正交，令模型**再也无法向该方向写入**。这就是通常所说的「abliterated 模型」的产生方式。

**性能代价（重要）：** Labonne 的实验显示，abliteration 会在 MMLU、GSM8K 等基准上**普遍掉分**——去除拒答的同时也损伤了模型能力。通常需要一轮 **DPO 微调**来恢复性能（例如他的 Daredevil-8B → 抹消 → NeuralDaredevil-8B 恢复流程）。因此 abliteration 与后续微调常常配合使用。

**新进展：领域定向 abliteration（domain-specific abliteration）** —— 只移除某一领域（如网络安全）的拒绝方向，同时保留其它场景的拒答能力，是 2025–2026 年的一个研究方向。

---

## 3. 自动化去审查工具：Heretic

**Heretic** 是 2025 年 11 月出现、影响很大的一款**全自动去审查工具**，作者 Philipp Emanuel Weidmann（`p-e-w/heretic`）。它把 abliteration 从「需要手工调参的技艺」变成了「一条命令行」。

- **原理**：把定向消融与 **Optuna 的 TPE 参数优化器**结合，**同时最小化**两个目标——问题提示上的**拒答次数**，以及良性输入上相对原模型的 **KL 散度**。前者保证「去审查」，后者保证「尽量不损伤智力」。
- **支持范围**：大多数稠密（dense）模型、许多多模态模型、多种 MoE 架构，以及 Qwen3.5 等混合架构；纯状态空间模型（如 Mamba 类）暂不支持。
- **硬件 / 耗时**：在一块 RTX 3090 上，默认配置去审查 Qwen3-4B 约需 **20–30 分钟**；支持 bitsandbytes 量化以降低显存需求。
- **生态影响**：社区已用 Heretic 发布了**超过 4000 个模型**；独立基准测试（MMLU、GSM8K）显示其产出质量优于多数竞争性 abliteration 工具。
- **示例产物**：`p-e-w/gemma-3-12b-it-heretic`、`p-e-w/gpt-oss-20b-heretic`、`p-e-w/Qwen3-4B-Instruct-2507-heretic`。

Heretic 的出现大幅**降低了去审查的门槛**——「任何会运行命令行程序的人」都能自己动手，这既是技术民主化，也放大了后文的风险。

---

## 4. 主流无审查模型与来源

### 4.1 Dolphin 系列（Eric Hartford / Cognitive Computations）

无审查社区中最知名的微调品牌。做法是在流行基座上用去拒答数据集微调。

- **Dolphin 3.0**（2025-02-13 发布）：定位为「终极通用本地模型」，覆盖编码、数学、agentic、函数调用等；变体包括 **Dolphin3.0-Llama3.1-8B**、**Dolphin3.0-Mistral-24B**、**Dolphin3.0-Qwen2.5-0.5B**。
- **Dolphin3.0-R1-Mistral-24B**：用 Dolphin-R1 数据集的 80 万条推理轨迹训练 3 个 epoch，带**推理（reasoning）**能力。
- 经典老版本：Dolphin-Llama3（8B/70B）、Dolphin-Mixtral（8x7B/8x22B，基于 Mistral MoE）、Dolphin-Phi 等。

### 4.2 Abliterated 模型

对现成强模型直接抹消拒答方向，保留其核心知识：

- **Qwen2.5-Abliterated / Qwen3-…-abliterated**：阿里 Qwen 本就能力强，抹消版更「放得开」。
- **DeepSeek-Coder-V2-Abliterated**：面向编码，去审查后作为编程助手。
- **Llama-3-…-abliterated**、**Gemma-…-heretic** 等，社区在 Hugging Face 上有大量版本。

### 4.3 其它常见「uncensored」标签模型

在 Ollama 生态里常见：`llama2-uncensored`、`dolphin-llama3`、`dolphin-mixtral`、`dolphin-mistral`、`dolphin-phi`、`hermes3`（Nous Research）、`wizard-vicuna-uncensored`、`dolphincoder`、`wizardlm-uncensored`、`everythinglm`。

### 4.4 关于「TheBloke」

TheBloke 曾是 Hugging Face 上最著名的**量化版本**（GGUF/GPTQ/AWQ）搬运者，把各种模型（含无审查微调）打包成便于本地运行的格式。需注意：**量化 ≠ 去审查**——两者是正交的。近一两年 TheBloke 活跃度下降，量化生态已由社区（bartowski、mradermacher 等）与工具（llama.cpp 自带量化、Heretic 集成量化）接棒。

---

## 5. 本地运行工具与隐私关系

无审查模型的隐私价值几乎完全来自「**本地 / 离线运行**」这一属性：模型下载到本地后，**输入的提示、文档与生成的回复都不离开设备**，没有 API 调用、没有服务端日志、没有第三方读取。这与 awesome-privacy 所倡导的自托管、去中心化理念高度一致。

> 「离线」有一个星号：你**仅在下载模型时需要一次联网**（模型 2–40 GB 不等），之后即可无限期离线使用。最低约 8 GB 内存（推荐 16 GB）。

四款主流一键工具**都基于 `llama.cpp` 推理引擎**，因此选择更多取决于界面而非速度：

| 工具 | 定位 | 隐私 / 遥测 |
|------|------|------------|
| **Ollama** | 开发者向，命令行优先，OpenAI 兼容 API，后台服务，模型库庞大 | 无遥测（MIT 开源） |
| **LM Studio** | 最强模型浏览器，OpenAI 兼容服务（1234 端口），Apple Silicon 上 MLX 加速，支持 MCP 工具调用 | 默认开启匿名分析 |
| **GPT4All** | 上手门槛最低；**LocalDocs** 可完全离线基于本地文件问答 | 遥测为可选（opt-in） |
| **Jan（Jan.ai）** | 「默认离线、永远开源」，代码全部可审计，自带 GUI | 无遥测（MIT 开源） |

其它常用：**text-generation-webui（oobabooga）**、**KoboldAI / KoboldCpp**（长文/角色扮演社区常用）、**llama.cpp**（底层引擎，可直接命令行跑）。

**隐私排序（就遥测而言）**：Jan 与 Ollama（无遥测）> GPT4All（默认关闭，可选开启）> LM Studio（默认开启匿名分析）。对隐私最敏感者，Jan 与 Ollama 是较优选择。

---

## 6. 法律与伦理风险

「无审查」是一把双刃剑，报告须明确其风险，尤其在把这类工具纳入任何推荐清单时。

**主要风险：**
- **有害内容生成**：缺乏审查会提高生成虚假信息、恶意软件说明、钓鱼 / 宣传内容的风险，可能越过伦理与法律边界。
- **「Dark LLM」威胁**：被刻意去除护栏或越狱的模型，可被用于制作宣传、钓鱼、恶意代码等；研究已发现可同时攻破多个前沿模型的通用越狱手法。
- **不可撤回性（关键区别）**：与可随时打补丁的 ChatGPT / Gemini 不同，**开源无审查模型一旦发布就无法收回**——会被镜像、复制、永久存档并广泛扩散，漏洞无法「召回修复」。
- **医疗 / 健康误信息**：已有审计研究专门分析 LLM 辅助的健康类越狱与误信息风险。
- **责任归属**：本地运行意味着**使用者自己承担**生成内容的法律与伦理责任，没有平台方兜底。

**伦理张力：** 支持者认为，过度严格的安全限制会损害正当用途（安全研究、创意写作、技术文档、成人向合法创作等），「无审查」是可用性与言论自由的体现；反对者强调其被滥用的外部性。学界的折中方向是**领域定向的对齐 / 消融**——在特定正当领域放开，同时保留其它场景的护栏。

---

## 7. 对「隐私保护」语境的意义

综合来看，从 awesome-privacy 的视角，值得强调以下几点：

1. **真正的隐私价值来自「本地运行」，而非「无审查」**。一个**对齐良好但完全本地**的模型（如本地跑的 Llama-3-Instruct、Qwen-Instruct）已经能提供「数据不出设备」的全部隐私收益，且没有无审查带来的法律 / 伦理外部性。
2. **推荐工具优先于推荐「无审查权重」**。Ollama、Jan、GPT4All、LM Studio、llama.cpp 这类**本地推理工具**才是清单意义上稳妥、可推荐的隐私对象；具体加载什么模型（对齐或去对齐）应交由用户自行决定。
3. 若要提及无审查模型，宜**中立描述 + 明确风险提示**，而非作为「卖点」推荐，以符合隐私清单「保护用户」而非「鼓励越界」的立场。

---

## 8. 结论与建议

- **技术上**：无审查主要靠**微调**（Dolphin 等，输出更稳）或 **abliteration / Heretic**（不重训、门槛低，但可能掉分、需 DPO 恢复）实现；2025–2026 的趋势是**全自动化**（Heretic 已产出 4000+ 模型）与**领域定向消融**。
- **隐私上**：其隐私优势源自本地部署；`llama.cpp` 生态的四大工具中，**Jan 与 Ollama 无遥测**，最契合隐私诉求。
- **对本仓库（awesome-privacy）的建议**：可考虑新增「**本地 AI / 本地 LLM 工具**」小节，收录 **Ollama、Jan、GPT4All、LM Studio、llama.cpp、text-generation-webui、KoboldCpp** 等**工具**（强调离线、无遥测、开源）；对「无审查模型」本身**保持中立说明并附风险提示**，不作为推荐主体。这样既覆盖了用户需求，又守住隐私清单的伦理底线。

---

## 参考来源

**Abliteration 技术**
- [Uncensor any LLM with abliteration — Maxime Labonne (Hugging Face Blog)](https://huggingface.co/blog/mlabonne/abliteration)
- [Domain-Specific Abliteration — Cracken](https://cracken.ai/blog/domain-specific-abliteration-uncensored-llm)
- [Comparative Analysis of LLM Abliteration Methods (arXiv 2512.13655)](https://arxiv.org/pdf/2512.13655)
- [Heretic vs Abliterated: Compare Uncensored LLM Methods — PrivateLLM](https://privatellm.app/blog/heretic-vs-abliterated-uncensored-llm-comparison)

**Heretic 工具**
- [GitHub — p-e-w/heretic](https://github.com/p-e-w/heretic)
- [heretic-llm — PyPI](https://pypi.org/project/heretic-llm/)
- [Heretic 报道 — GIGAZINE](https://gigazine.net/gsc_news/en/20251117-heretic/)

**无审查模型 / Dolphin**
- [Best Uncensored LLM on Ollama — Arsturn](https://www.arsturn.com/blog/finding-the-best-uncensored-llm-on-ollama-a-deep-dive-guide)
- [20 Uncensored AI Models 2026 — Atlas Cloud](https://www.atlascloud.ai/blog/guides/best-uncensored-ai-models)
- [dphn/Dolphin3.0-Llama3.1-8B — Hugging Face](https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B)
- [dphn/Dolphin3.0-R1-Mistral-24B — Hugging Face](https://huggingface.co/dphn/Dolphin3.0-R1-Mistral-24B)
- [Eric Hartford](https://erichartford.com/)

**本地运行工具 / 隐私**
- [How to Run AI Models Locally in 2026 — AI Thinker Lab](https://aithinkerlab.com/run-ai-models-locally-offline-privacy-guide/)
- [Ollama vs LM Studio vs Jan vs GPT4All — LLM Configurator](https://llmconfigurator.com/en/guides/ollama-vs-lm-studio)
- [5 Ways to Run LLMs Locally With Enhanced Privacy — Analytics Vidhya](https://www.analyticsvidhya.com/blog/2025/10/run-llms-locally-with-privacy-and-security/)
- [The 6 Best LLM Tools To Run Models Locally — GetStream](https://getstream.io/blog/best-local-llm-tools/)

**法律 / 伦理 / 安全**
- [LLM Security in 2025 — Oligo Security](https://www.oligo.security/academy/llm-security-in-2025-risks-examples-and-best-practices)
- [Jailbreaking LLMs: innovation, ethics, and health risks — J. Medical AI](https://jmai.amegroups.org/article/view/9336/html)
- [An Audit of LLM-Assisted Health Misinformation Jailbreaks (arXiv 2508.10010)](https://arxiv.org/pdf/2508.10010)
- [AI Jailbreaking: Balancing Safety and Usability — WitnessAI](https://witness.ai/blog/blog-balancing-safety-and-usability-the-impact-of-overly-stringent-measures-to-prevent-ai-jailbreaking/)
