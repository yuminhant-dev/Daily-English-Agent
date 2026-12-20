# Daily English Agent

**基于 Dify 的 AI 英语新闻学习助手**

## 1. 项目简介

Daily English Agent 是一个面向英语学习者的 AI 新闻阅读助手，旨在将英文新闻检索与英语精读学习结合，帮助用户通过真实新闻材料提升英语阅读能力。

用户可以根据自身英语水平和感兴趣的新闻主题获取英文新闻推荐，并选择文章进行进一步精读分析。

## 2. 核心功能

### 新闻推荐
- 根据用户输入的新闻主题生成多个英文搜索关键词。
- 通过 Tavily Search API 检索近期英文新闻。
- 使用 LLM 对搜索结果进行筛选。
- 推荐具有英语学习价值的英文新闻。

### 英文新闻精读
- 根据用户提供的新闻链接提取文章正文。
- 结合用户英语水平进行内容分析。
- 生成英文新闻精读学习报告。

## 3. 工作流架构

项目由两个独立的 Dify 工作流组成：

**Daily English Agent**
- 用户需求输入
- 新闻搜索关键词生成
- 多关键词新闻检索
- 新闻筛选与推荐
- 任务类型判断
- 调用精读工作流

**Daily English Reading**
- 接收文章标题、URL 和英语水平
- 调用 Tavily Extract 提取文章正文
- 使用 LLM 生成精读报告
- 返回学习结果

两个工作流通过 Dify Workflow API 进行连接。

## 4. 技术栈

| 工具 | 用途 |
|---|---|
| Dify | AI 工作流搭建与编排 |
| DeepSeek | 大语言模型与文本分析 |
| Tavily Search API | 英文新闻检索 |
| Tavily Extract API | 新闻正文提取 |
| Python | 工作流中的 JSON 数据解析 |

## 5. 项目文件

```text
Daily-English-Agent/
├── daily-english-agent-public.ifpkg
├── daily-english-reading-public.ifpkg
├── README.md
└── screenshots/
```

- `daily-english-agent-public.ifpkg`：新闻推荐主工作流配置
- `daily-english-reading-public.ifpkg`：文章精读工作流配置
- `screenshots/`：项目运行及工作流截图

## 6. 使用说明

1. 在 Dify 中导入两个 `.ifpkg` 工作流配置文件。
2. 根据工作流节点配置对应的 API Key。
3. 检查主工作流调用精读工作流时使用的 API 配置。
4. 运行主工作流，输入新闻主题和英语水平。
5. 根据推荐结果选择新闻，将文章标题和 URL 提交至精读分支。
6. 获取英文新闻精读报告。

**注意：** 公开配置文件中的 API Key 已替换为占位符，导入后需要自行配置有效密钥。

## 7. 项目说明

本项目为个人搭建的 AI Agent 工作流 MVP，重点探索多关键词检索、LLM 内容筛选、工作流编排以及多工作流 API 调用等应用场景。

## 8. 项目截图

### 主工作流
![Daily English Agent 主工作流](screenshots/agent.png)

### 精读工作流
![Daily English Reading 精读工作流](screenshots/02-reading-workflow.png)

### 新闻推荐运行结果
![新闻推荐结果](screenshots/03-news-recommendation.png)

### 英文新闻精读报告
![英文新闻精读报告](screenshots/04-reading-report.png)
