# 《企业级多智能体设计实战》学习仓库

这是我基于 `crewai_mas_demo` 做的学习与练习仓库，用来记录《企业级多智能体设计实战》的学习过程、代码实验和阶段性产出。

这个仓库的目标不是完整复刻上游项目，而是按照自己的学习节奏，逐步沉淀：

- 每一阶段的学习代码
- 对应的实验结果或报告
- 可复用的 `LLM` / `Tool` 封装
- 随学习推进不断扩展的多智能体实践内容

目前仓库刚开始学习，当前进度对应：

- `m1l2` -> 本仓库的 [`001`](./001)

后续会随着课程推进，继续追加新的学习目录与实验内容。

## 参考来源

- 上游项目仓库：<https://github.com/kid0317/crewai_mas_demo>
- 上游 README：<https://github.com/kid0317/crewai_mas_demo/blob/main/README.md>

## 仓库定位

这个仓库是一个“长期更新的学习仓库”，重点是把课程学习过程组织清楚，方便后续持续追加，而不是只服务于某一个单独示例。

我希望它能同时承担这几件事：

- 记录当前学到了哪一节
- 保存每一节对应的练习代码
- 抽离通用组件，减少后续重复代码
- 为后面的多 Agent、Tool、Memory、Workflow、Skill 等内容预留清晰结构

## 当前学习进度

| 状态 | 本仓库目录 | 课程进度 | 说明 | 当前产出 |
| --- | --- | --- | --- | --- |
| 进行中 | `001/` | `m1l2` | 当前阶段的第一个学习示例 | `001_agent.py`、`极客时间-最终报告.md` |

后续每新增一个学习节点，都在这里补一行，方便快速查看整个仓库的进展。

## 当前仓库结构

```text
.
├─ 001/                # 当前学习内容，对应 m1l2
├─ llm/                # 可复用的自定义 LLM 实现与测试
├─ tools/              # 可复用的自定义 Tool 实现与测试
├─ requirements.txt    # 当前主示例的核心依赖
└─ README.md
```

### 目录说明

- [`001`](./001)
  当前学习目录，保存本阶段的主示例代码和阶段性输出。
- [`llm`](./llm)
  存放后续学习中可复用的 LLM 适配实现。目前主要是阿里云通义千问接入。
- [`tools`](./tools)
  存放后续学习中可复用的工具封装，比如搜索、图片、本地读写、中间结果保存等。

## 目录更新约定

为了方便后续持续追加，仓库约定如下：

### 1. 学习内容按编号目录递增

每完成一个新的学习节点，就新增一个编号目录，例如：

```text
001/
002/
003/
...
```

这样做的好处是：

- 不受上游目录命名限制
- 可以严格按自己的学习顺序推进
- README 中的进度表更容易维护

### 2. 每个学习目录尽量只关注一个阶段主题

例如一个目录只聚焦：

- 一个 Lesson 的核心概念验证
- 一个 Agent 设计实验
- 一个 Tool 封装练习
- 一个阶段性结果产出

这样后面回看时会更清楚。

### 3. 通用能力尽量抽到公共目录

如果某段代码后续还会复用，就尽量抽到：

- [`llm`](./llm)
- [`tools`](./tools)

避免每个学习目录都复制一份。

### 4. README 作为总导航持续更新

以后每次新增学习内容时，优先同步更新这份 `README`：

- 在“当前学习进度”表里补一行
- 在“最近更新”里补一条
- 如有必要，补充新的公共模块说明

## 推荐的后续目录模板

后续新增目录时，建议尽量保持类似结构：

```text
00x/
├─ xxx.py              # 当前阶段主示例
├─ notes.md            # 学习笔记，可选
├─ output.md           # 结果产出，可选
└─ assets/             # 图片、样例输入等，可选
```

不是必须完全一致，但尽量让目录的职责清晰。

## 当前阶段说明：001

[`001`](./001) 是当前起步阶段，对应我当前学习中的 `m1l2`。

这个目录目前包含：

- [`001/001_agent.py`](./001/001_agent.py)
  当前阶段的主示例，演示如何组织一个基础的调研 Agent。
- [`001/极客时间-最终报告.md`](./001/极客时间-最终报告.md)
  当前示例运行后得到的阶段性结果。

## 环境准备

### 1. 创建虚拟环境

Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Linux / macOS:

```bash
python -m venv venv
source venv/bin/activate
```

### 2. 安装依赖

先安装当前主示例所需的核心依赖：

```bash
pip install -r requirements.txt
```

如果后续要运行测试或扩展更多工具，还可能需要额外安装：

```bash
pip install -r llm/requirements-test.txt
pip install Pillow PyYAML
```

## 环境变量

当前示例主要依赖：

- 通义千问 API Key
- 百度搜索 API Key

Windows PowerShell:

```powershell
$env:QWEN_API_KEY="your-qwen-api-key"
$env:BAIDU_API_KEY="your-baidu-api-key"
```

Linux / macOS:

```bash
export QWEN_API_KEY="your-qwen-api-key"
export BAIDU_API_KEY="your-baidu-api-key"
```

可选变量：

| 变量名 | 说明 |
| --- | --- |
| `QWEN_API_KEY` | 当前默认使用的通义千问 API Key |
| `DASHSCOPE_API_KEY` | `AliyunLLM` 中可替代 `QWEN_API_KEY` |
| `BAIDU_API_KEY` | 百度搜索工具所需 Key |
| `LLM_RETRY_COUNT` | 自定义 LLM 的重试次数 |

## 当前示例运行方式

运行当前阶段主示例：

```powershell
python .\001\001_agent.py
```

如果你希望保存日志：

```powershell
python .\001\001_agent.py 1> agent.log 2> agent.log.wf
```

## 公共模块说明

随着学习推进，仓库里逐渐抽出了一些可复用模块：

- [`llm/aliyun_llm.py`](./llm/aliyun_llm.py)
  自定义阿里云通义千问 `LLM` 适配层。
- [`tools/baidu_search.py`](./tools/baidu_search.py)
  百度搜索工具封装。
- [`tools/add_image_tool_local.py`](./tools/add_image_tool_local.py)
  本地图片读取工具。
- [`tools/intermediate_tool.py`](./tools/intermediate_tool.py)
  中间结果保存工具。
- [`tools/fixed_directory_read_tool.py`](./tools/fixed_directory_read_tool.py)
  修复后的目录读取工具。
- [`tools/skill_loader_tool.py`](./tools/skill_loader_tool.py)
  更偏扩展方向的 Skill Loader 工具。

这些模块后续会随着学习继续完善。

## 最近更新

- 初始化学习仓库结构
- 增加当前起步阶段目录 [`001`](./001)
- 沉淀可复用的 [`llm`](./llm) 和 [`tools`](./tools) 模块
- 重构根 `README`，改为适合长期追加学习内容的导航文档

## 后续更新方式

后面每学完一个新节点，建议按这个顺序更新仓库：

1. 新增下一个编号目录，例如 `002/`
2. 写入该阶段的主示例代码、笔记或结果文件
3. 如有可复用能力，抽到 `llm/` 或 `tools/`
4. 更新本 README 的“当前学习进度”
5. 更新本 README 的“最近更新”

这样后续这个仓库会越来越像一份清晰的学习地图，而不是一堆零散示例。
