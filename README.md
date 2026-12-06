# CS146S 学习笔记与实践

记录 [CS146S: The Modern Software Developer](https://themodernsoftware.dev) 的学习过程：中文课程笔记、课堂资料，以及编程智能体与 MCP 的作业实践。

目前整理了 **14 篇课程笔记（第 1–7、10–11、15、17、21–22 节，第 10 节含两篇配套笔记）**，作业目录覆盖 **Week 1–5**。可以从下面的课程导航开始阅读，也可以直接进入作业目录运行实践代码。

这是个人学习仓库。中文笔记包含个人理解与延伸资料，课程安排、要求和原始材料以课程方发布的内容为准。

## 课程笔记

日期以[课程官网的 Fall 2026 Syllabus](https://themodernsoftware.dev/)为准。仓库按周二和周四的课表档期编号，保留停课档期的位置。文件名采用 `CS146S_第NN节课_日期_主题.md`；节次是仓库按课表档期编排的序号，并非课件上的官方编号。

| 节次 | 日期 | 主题 | 笔记 |
| --- | --- | --- | --- |
| 01 | 2026-09-22 周二 | 现代软件开发者、最小可用编程 Agent | [阅读笔记](<CS146S_第01节课_2026-09-22_现代软件开发者与最小可用编程Agent.md>) |
| 02 | 2026-09-24 周四 | 编码智能体解剖：系统提示、工具、配置、计划与上下文压缩 | [阅读笔记](<CS146S_第02节课_2026-09-24_现代编码智能体解剖.md>) |
| 03 | 2026-09-29 周二 | 高级提示与上下文工程 | [阅读笔记](<CS146S_第03节课_2026-09-29_高级提示与上下文工程.md>) |
| 04 | 2026-10-01 周四 | MCP、工具调用与 Agent Skills | [阅读笔记](<CS146S_第04节课_2026-10-01_MCP工具调用与AgentSkills.md>) |
| 05 | 2026-10-06 周二 | Agent Skills 实战与最佳实践 | [阅读笔记](<CS146S_第05节课_2026-10-06_AgentSkills实战与最佳实践.md>) |
| 06 | 2026-10-08 周四 | 常驻智能体如何工作（Lee Robinson 嘉宾讲座） | [阅读笔记](<CS146S_第06节课_2026-10-08_常驻智能体工作原理.md>) |
| 07 | 2026-10-13 周二 | 定制 Agent 配置：AGENTS.md、Hooks、Skills 与子智能体 | [阅读笔记](<CS146S_第07节课_2026-10-13_定制Agent配置.md>) |
| 10 | 2026-10-22 周四 | 代码库就绪、后台编码 Agent 与可验证性（Eno Reyes 嘉宾讲座） | [代码库与后台 Agent](<CS146S_第10节课_2026-10-22_代码库就绪与后台编码Agent.md>) · [Agent Readiness 与可验证性](<CS146S_第10节课_2026-10-22_AgentReadiness与可验证性.md>) |
| 11 | 2026-10-27 周二 | 智能体式代码审查：Claude Code / Greptile / Cloudflare 实践与评测 | [阅读笔记](<CS146S_第11节课_2026-10-27_智能体式代码审查.md>) |
| 15 | 2026-11-10 周二 | 后台编码智能体：异步任务、沙箱与多智能体协作 | [阅读笔记](<CS146S_第15节课_2026-11-10_后台编码智能体.md>) |
| 17 | 2026-11-17 周二 | 软件工厂（The Software Factory）：交付编排、验证与持续改进 | [阅读笔记](<CS146S_第17节课_2026-11-17_软件工厂.md>) |
| 21 | 2026-12-01 周二 | AI 原生团队：模型网关、工具门户、组织知识与成本治理 | [阅读笔记](<CS146S_第21节课_2026-12-01_AI原生团队.md>) |
| 22 | 2026-12-03 周四 | 软件品味与工程的未来：架构判断、智能体评估与人的角色 | [阅读笔记](<CS146S_第22节课_2026-12-03_软件品味与工程的未来.md>) |

第 8–9、12、14、16、18–20 个档期暂无笔记。第 13 个档期（11 月 3 日）因校方假日停课。第 10 节的两篇笔记分别侧重代码库与后台 Agent 的整体实践，以及 Eno Reyes 嘉宾讲座中的 Agent Readiness（智能体就绪度）与可验证性，可结合 Week 4–5 作业阅读；第 11 节讲 Agentic Code Review（智能体式代码审查）。

建议先从智能体的工具循环、上下文、MCP 和 Skills 入手。读完第 15 节的异步任务和沙箱后，可以接着读第 17 节，了解如何把自动执行、人工审查、质量评估和反馈接成一条交付流程；再读第 21、22 节，理解团队治理、成本衡量与人的工程判断。

想边读边做，可以使用[学习路线与验收清单](LEARNING_GUIDE.md)：按节次连接阅读、最小练习和作业，先跑无需校园账号的本地测试，再按条件进入真实集成。

## 课堂资料

[课堂资料目录](<CS146S The Modern Software Developer/>) 按日期保留第 1–7、11 节的课件与相关材料，第 1、2 节另含示例与中文补充材料。

- 第 1 节：[课件 PDF](<CS146S The Modern Software Developer/CS146S_第01节课_2026-09-22/官方资源/Lecture 9_22_26.pdf>) · [最小编程 Agent 示例](<CS146S The Modern Software Developer/CS146S_第01节课_2026-09-22/官方资源/coding_agent_from_scratch_lecture.py>) · [逐段拆解](<CS146S The Modern Software Developer/CS146S_第01节课_2026-09-22/个人补充/blog_coding_agent.md>)
- 第 2 节：[课件 PDF](<CS146S The Modern Software Developer/CS146S_第02节课_2026-09-24/官方资源/Lecture 9_24_26.pdf>) · [配置与提示材料](<CS146S The Modern Software Developer/CS146S_第02节课_2026-09-24/官方资源/>) · [延伸阅读](<CS146S The Modern Software Developer/CS146S_第02节课_2026-09-24/官方资源/reading.md>)
- 第 11 节：[课件 PPTX](<CS146S The Modern Software Developer/CS146S_第11节课_2026-10-27/官方资源/Lecture 10_27_26.pptx>)

## 作业实践

作业原文保存在各周的 `assignment.md`，`writeup.md` 保留作答提纲；代码与运行说明另列如下。

| 周次 | 主题 | 当前内容 | 入口 |
| --- | --- | --- | --- |
| Week 1 | 捕获并分析 Claude Code 会话 | Windows 下的 mitmproxy / CC Switch 中继脚本与抓包说明 | [作业要求](CS146s课程作业/week1/assignment.md) · [抓包配置](CS146s课程作业/week1/CAPTURE-SETUP.md) · [作答提纲](CS146s课程作业/week1/writeup.md) |
| Week 2 | MCP Server 与认证 | 只读教务 MCP 实现、配置模板与测试 | [作业要求](CS146s课程作业/week2/assignment.md) · [运行说明](CS146s课程作业/week2/README.md) · [作答提纲](CS146s课程作业/week2/writeup.md) |
| Week 3 | 编写一个 Agent Skill | 上游作业原文与作答提纲；技能目录尚未开始写 | [作业要求](CS146s课程作业/week3/assignment.md) · [作答提纲](CS146s课程作业/week3/writeup.md) |
| Week 4 | 让陌生代码库适合 Agent 工作 | 上游作业原文与作答提纲；探索代码库、编写 AGENTS.md / CLAUDE.md，并用两个小任务验证 | [作业要求](CS146s课程作业/week4/assignment.md) · [作答提纲](CS146s课程作业/week4/writeup.md) |
| Week 5 | Agent Readiness 报告与对比分析 | 上游作业原文与作答提纲；评估三个开源仓库，比较就绪度、失败项与改进建议 | [作业要求](CS146s课程作业/week5/assignment.md) · [作答提纲](CS146s课程作业/week5/writeup.md) |

Week 4–5 当前仅同步要求与未填写的上游模板，尚未提交作业成果或生成评估报告。同步来源版本见[作业目录说明](CS146s课程作业/README.md#作业导航与同步来源)。

### Week 2：EAMS MCP

通过 stdio 向智能体提供只读教务工具，支持课表、成绩、培养计划，以及空教室和开课查询。每位使用者需要在自己的电脑上完成学校 SSO 登录，服务随后使用本地缓存的会话。

使用 Python 3.12 和 Poetry，在仓库根目录执行：

```bash
cd CS146s课程作业
poetry install
poetry run pytest -q
```

以上测试使用本地样例和 mock，无需学校账号、浏览器安装或模型 API 密钥。测试通过仅代表本地解析与 MCP 协议检查通过。需要真实教务查询时，再安装浏览器并登录：

```bash
poetry run playwright install chromium
cd week2
poetry run python -m hunnu_mcp login
poetry run python -m hunnu_mcp
```

将 [`.mcp.json.example`](CS146s课程作业/week2/.mcp.json.example) 复制为 `.mcp.json`，把 `cwd` 改为本机 `week2` 目录的绝对路径，再交给支持 MCP 的智能体客户端加载。详细说明见 [Week 2 README](CS146s课程作业/week2/README.md)；基础 Python 环境配置见 [作业目录 README](CS146s课程作业/README.md)。

工具调用不会自动打开登录浏览器。遇到 `auth_required` 或 `auth_expired` 时，在 `week2` 目录重新运行登录命令。

当前实现采用学校 SSO Cookie，提供只读查询；Week 2 原作业另外要求 OAuth 授权码交换、令牌刷新和写工具。两者的对应关系见 [Week 2 运行说明](CS146s课程作业/week2/README.md)。

### 本地配置与数据

抓包内容可能包含 API 密钥、请求正文和个人信息；教务会话缓存也属于敏感数据。不要提交 `.env`、`.mcp.json`、`.claude/`、`*.flows` 或会话缓存，仓库已有相应忽略规则。公开配置使用 `.example` 模板。

## 仓库结构

```text
.
├── README.md
├── CS146S_第01节课_2026-09-22_….md
├── CS146S_第02节课_2026-09-24_….md
├── CS146S_第03节课_2026-09-29_高级提示与上下文工程.md
├── CS146S_第04节课_2026-10-01_MCP工具调用与AgentSkills.md
├── CS146S_第05节课_2026-10-06_AgentSkills实战与最佳实践.md
├── CS146S_第06节课_2026-10-08_常驻智能体工作原理.md
├── CS146S_第07节课_2026-10-13_定制Agent配置.md
├── CS146S_第10节课_2026-10-22_AgentReadiness与可验证性.md
├── CS146S_第10节课_2026-10-22_代码库就绪与后台编码Agent.md
├── CS146S_第11节课_2026-10-27_智能体式代码审查.md
├── CS146S_第15节课_2026-11-10_后台编码智能体.md
├── CS146S_第17节课_2026-11-17_软件工厂.md
├── CS146S_第21节课_2026-12-01_AI原生团队.md
├── CS146S_第22节课_2026-12-03_软件品味与工程的未来.md
├── CS146S The Modern Software Developer/
│   ├── CS146S_第01节课_2026-09-22/
│   ├── CS146S_第02节课_2026-09-24/
│   └── …                      第 3–7 节课堂资料
└── CS146s课程作业/
    ├── pyproject.toml
    ├── poetry.lock
    ├── week1/                 作业原文、抓包说明与中继脚本
    ├── week2/
    │   ├── README.md          MCP 运行说明
    │   ├── hunnu_mcp/         MCP 服务实现
    │   └── tests/             解析、会话与 MCP 协议测试
    ├── week3/                 Agent Skill 作业原文与作答提纲
    ├── week4/                 代码库 Agent 配置作业原文与作答提纲
    └── week5/                 就绪度报告作业原文与作答提纲
```

## 来源与版权

- [课程页面](https://themodernsoftware.dev)
- [作业上游仓库](https://github.com/mihail911/modern-software-dev-assignments)

课件、课堂材料和作业原文的版权归课程方及各自作者。个人笔记仅供学习参考，发现理解偏差或链接问题欢迎通过 Issue 指出。
