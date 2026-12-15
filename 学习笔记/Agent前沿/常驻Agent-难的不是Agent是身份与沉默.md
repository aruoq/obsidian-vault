# 常驻 Agent：难的不是 Agent，是身份与沉默

> 来源：LangChain《How we rebuilt LangSmith Chat into a persistent agent》（Vishnu Suresh、Tom Nguyen，2026-12-14）
> 原文镜像：https://todayforai.com/en/items/art-382ff136-e6d ；LangChain 博客索引：https://www.langchain.com/blog
> 整理日期：2026-12-15（Agent 前沿日报深挖）

## 一句话

LangChain 把一次问答的 LangSmith Chat 与 LangSmith Engine 合并成常驻 Agent：能定目标、主动跟进、进 Slack 和团队一起干活。整篇复盘最有意思的不是模型能力，而是四件工程事——先测检查器、工具只暴露一次、每轮以提问者身份运行、以及给 Agent 一个「不说话」的工具。

## 核心概念

- **常驻 Agent（persistent agent）**：目标导向、常开、多人多端。问题从「为什么这个工单被升级」升级到「帮支持 Agent 自己多解决工单」「每天给我最常见请求」这类跨会话目标。
- **Engine**：盯生产 trace、聚类失败、提改进建议的 Agent；重构后它同时是聊天入口、Slack 队友和持续调查循环。

## 关键论点

### 1. 先测检查器，再测 Agent

全量 TS→Python 重写、首个 PR 约 5 万行、一个月内上线且无负面用户影响，靠的是一套 61 个任务的 eval：

- 任务来自真实使用（用户原话、被点的推荐问题、生产失败——其中 5 个还是 Engine 自己先发现的、少量未被流量覆盖的设计用例），并按真实频率分布；
- 每次尝试在独立 Harbor 沙箱里跑完整后端、恢复同一份 pinned snapshot——分数变了只能是 Agent 变了，不是数据变了；
- 评分同时查结果与路径：LLM judge 读全轨迹做 yes/no 检查，代码 evaluator 查它实际改了什么，「嘴上说对、手上没做」过不了；
- **检查器先被验证**：每个任务配一个正确答案和一个看似合理的错误答案，检查必须放行前者、拦下后者，之后才跑 Agent。

### 2. 产品能力只暴露一次：MCP 是唯一工具面

Engine 的 LangSmith 工具全部来自 LangSmith MCP Server——和外部用户的 Agent、编码助手用同一个。它以提问者身份调用，只能做提问者能做的事。两个放大器：

- 工具搜索/延迟加载：约 100 个工具 schema 全塞进每次调用约多 2 万 token，只加载模型搜到的；
- 新工具免费获得：MCP server 上线在线评估、自动化规则工具当天 Engine 就能用，零改动。

结果：可调用工具接近原来的 3 倍，自己维护的只剩 16 个（切页面、Slack 回复这类只有聊天 Agent 能做的），删掉约 24,700 行手写工具代码。规则变成：Agent 需要的任何产品操作，先进 MCP server，所有 Agent 一起受益。

### 3. 每轮以提问者身份运行（Agent 没有自己的权限）

Slack 里一个 bot 面对权限各异的一群人。给 bot 一把 service key，bot 就成了绕过权限的通道。他们的规则只有一条：**Engine 没有自己的访问权，每一轮都以发消息的人身份运行。** 落地时撞上三件事：

- Slack 用户 ≠ LangSmith 用户：用 Agent Auth 把人建成 principal（provider + workspace + user ID 三元组），登录时选的 workspace 存成 grant，每轮换成 scoped OAuth token，API 按该用户权限执法；Engine 不存用户、不存凭证。自己造这层等于造用户映射表 + OAuth + 加密凭证存储 + 刷新撤销，全是与 Agent 无关的安全关键代码。
- 调查比凭证活得久：短 token 缩小泄露半径，但深调查跑得比 token 长。做法是不存 token、要用现取；快过期时 Agent 暂停自己，worker 取新 token 后原地恢复，一轮最多 20 次。长命的 Slack bot token 绝不进 Agent——输入会被 checkpoint 和 trace，进去就留痕；所有 Slack 读取在 Agent 外完成。
- 一个 thread、多个人：同一 Slack thread 下按 workspace+channel+thread+user 派生独立会话。权限高的人问出的生产数据，不会串进权限低的人的上下文；新查询各自按本人权限跑。

### 4. 给 Agent 一个「不说话」的工具

团队频道里话太多的 Agent 会被 mute。Engine 只在消息可能与它有关时介入：已参与的 thread 里没 @ 它的回复，先过一个小决策模型判断是不是对它说的，人与人的对话不打扰。真要发言时只能调用显式的 `slack_reply` 工具（描述里写死规则：一句结论 + 链接为默认），另有一个 sibling 工具专门决定「什么都不说」——工作笔记和「要不要我再……」这类话术被结构性挡在 thread 外。

### 5. 不是所有事都值得一次 Agent run

「盯着某件事」按最便宜的原语分流：阈值类（thumbs-down 超过 10% 告诉我）变普通 alert 规则、且用户点按钮确认后才建；每次需要判断的变 scheduled check；开放式结果变 goal，Engine 先在 thread 里访谈把指标钉死。定时任务绑定提问者与原 thread，以本人权限运行，失去权限就自删并在 thread 里说明；最后一次运行前先自删，防重试重复发。周报类任务跑在同一会话上、记得上周结果，触发时重读 thread，没新闻就用沉默工具不发。

## 工程取舍

- **沙箱无凭证、网络受限**：每会话一个沙箱跑代码、拉 trace、画图，碰不到服务器和密钥；定时检查同理按提问者权限。
- **运行时外包**：沙箱、子 Agent、长 thread 摘要、调度、随发布部署都用 Managed Agents，不自己维护——「能发的功能」而不是「要养的系统」。
- **自我观察**：Engine 自己的 trace 进一个它盯着的项目，筛异常、跨 trace 调查、聚成带证据的 issue，原因清楚时直接提 PR。例子：长回复在工具调用中间撞输出上限，parser 把半截参数闭合后照常执行，文件写一半却报成功——Engine 找到根因并起草修复。
- **没给的数字**：61 个任务的通过率、前后对比、覆盖率、成本与延迟都没公布；24,700 行、3 倍工具、2 万 token 都是厂商内部测量。模式可抄，数字要自己测。

## 可动手探索的点

1. 给自己的 Agent eval 加「检查器自检」：每个任务配一个 plausible wrong answer，先断言检查器能区分，再跑 Agent。
2. 把产品操作收敛到一个 MCP server，自己 Agent 做它的第一个客户端；数一数删掉多少手写工具代码、延迟加载省多少 token。
3. 多人入口（群聊/共享 thread）做 per-user 会话键 + 每轮换 scoped token，写一个越权串话的回归测试。
4. 给回复面加显式 `reply` / `stay_silent` 双工具，把回复规则写进工具描述，观察废话率变化。
5. 「帮我盯着 X」三路分流（alert / scheduled check / goal）的判定规则，及任务失去权限时的自删路径。

## 原文链接

- LangChain 博客（2026-12-14）：https://www.langchain.com/blog （条目 *How we rebuilt LangSmith Chat into a persistent agent*）
- 全文镜像：https://todayforai.com/en/items/art-382ff136-e6d
