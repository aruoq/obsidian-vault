# Agent 记忆：记得更多 ≠ 做得更好

> 2026-12-11 深挖笔记。两个同期出现的新证据刚好互补：一个测「记忆有没有让长任务做得更好」（DejaVuBench），一个测「记忆工具能不能把答案找回来」（recall-eval）。合起来看，记忆系统的难点不在存，而在**存什么、怎么验、找回来时带多少上下文**。

## 核心概念

- **经验迁移的两种形态**（DejaVuBench）：持续学习（相关任务流中把经验带到下一个任务）与自我改进（同一任务反复尝试、从失败里学）。
- **记忆检索 ≠ 聊天检索**（recall-eval）：编码 Agent 的会话主要是 tool call / tool result，答案常与问题不在同一条消息、甚至不共享词汇；用聊天历史构建的 LongMemEval 测不出这类失败。
- **路径依赖**：早期存下的一条错误或过窄的「经验」，会被后续许多任务反复复用，把一次偶然变成系统性偏差。

## 关键论点

### 1. DejaVuBench（NVIDIA，arXiv 2026-12-07）：记忆降成本，不保成功率

- 规模：6 个超长程任务套件（数据科学、金融/API 工作流、运维工单、算法优化、软件工程），单次运行处理 6–35M 新 token，远超 1M 上下文窗口；任务流中途有策略变更与无关干扰。9 个前沿与开源权重模型，对比 in-context learning 与外部记忆系统。
- 结论一：**种子间方差巨大**。存下哪些经验不同，成功率就持续分叉——作者原话是所评记忆机制对长任务流「unreliable」。
- 结论二：**外部记忆降低探索成本，但不稳定提升任务成功率**。少探索 ≠ 答得对；按 token/成本计价会显得记忆在赚钱，按完成任务计价则未必。
- 结论三：**记忆式自我改进不保证优于独立采样**，收益取决于模型能力，以及 verifier 反馈的详细程度与频率。
- 边界：预印本，未同行评审；代码与任务尚未发布（作者称 soon），数字为作者自报。

### 2. recall-eval（Hugging Face，2026-12-09）：先把「找回来」测准

- 676 个问题、6 个数据集（英/中/葡），4 个来自真实编码 Agent 转录（Claude Code、Codex、pi、OpenCode、Gemini CLI 等），2 个 ShareGPT 聊天集作对照。问题分三类：decision（用户定的选择）、investigation（让 Agent 查过的事）、verdict（测试/构建/基准的结论）。
- 出题纪律：问题按「几周后会怎么问」写，不带答案，且与含答案的消息不共享连续 4 个词（中文 6 字）——堵死靠词面匹配蒙对。
- 评分纪律：hit@1 / hit@5 / found@8 / MRR 之外**必须同时报 median reply size**，否则把整段转录塞进上下文就能刷高召回。
- 基线结果：在聊天对照集上 BM25 top-30 几乎总含答案；在编码转录上 **BM25 top-30 对 19%–33% 的问题根本不含答案**，reranker 再强也救不回候选集里没有的东西——瓶颈在候选准入，不在排序。
- funes（作者自家记忆工具，明确声明在该数据集上调过、属主场作战）的有效件：混合语义+关键词检索、exchange framing（把命中段落连同开启该轮的 prompt、收尾消息、下一条 prompt 一起返回）、本地 cross-encoder rerank、按 block 类型（text/thinking/tool_use/tool_result）等额分配候选池，避免 tool_result 挤占对话。

## 工程取舍

| 取舍 | 倾向 | 理由 |
|---|---|---|
| 记忆写入 | 少而精、带出处与失效条件 | 错误经验的复用成本随任务流长度放大（路径依赖） |
| 记忆评估 | 先报种子方差，再报均值 | 单次成功率对记忆系统近乎无信息 |
| 计价指标 | 按完成任务，不按省下的 token | DejaVuBench 显示两者会背离 |
| 检索流水线 | 候选准入 > 排序 > 上下文扩张，分段测 | BM25 漏检发生在 rerank 之前 |
| 召回呈现 | 原文段落 + 精确出处 + 交换框架 | 短回复（「用第二个方案」）脱离上下文不可读 |
| 自我改进投资 | 先投 verifier 反馈质量，再投存储层 | 收益随反馈详细度走，不随记忆容量走 |

一个可复用的判断框架：**记忆层是方差的入口，verifier 是收益的决定者。** 上记忆之前先问：我的 verifier 能多细、多频地告诉 Agent 对错？答不上来，记忆大概率只是在放大早期偶然。

## 可动手探索的点

1. **跑 recall-eval 基线**：`uv run baseline.py` 一条命令跑六集 BM25 + rerank，对照 19%–33% 漏检率，感受候选准入瓶颈长什么样。
2. **给自己的笔记/Agent 会话做迷你 recall-eval**：挑 20 个过去定过的决策，按「不共享连续 4 词」纪律出题，测现有检索（关键词/向量/混合）found@8 与 median reply size。
3. **种子方差实验**：同一长任务、开/关记忆各跑多次，只看成功率方差与探索 token 两个数，复现 DejaVuBench 的核心张力（小规模版）。
4. **exchange framing 移植**：在自己的 RAG/素材检索里，命中段落附带前后交换，测召回与上下文体积的交换比。

## 原文链接

- DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?（arXiv:2612.10884，2026-12-07）— https://arxiv.org/abs/2612.10884
- Can Your Agent's Memory Find the Answer? Introducing recall-eval（Hugging Face Blog，2026-12-09）— https://huggingface.co/blog/recall-eval
- 解读：NVIDIA's DejaVuBench: Agent Memory Cut Exploration Cost, Not Task Success（Automater，2026-12-08）— https://automater.ai/news/nvidia-dejavubench-agent-memory-long-horizon/
