# CodeGraph 应用笔记

## 1. 概述
一个用于给 AI 编程工具使用的本地知识图谱工具，建立内联向量，告诉 AI 当前代码仓库下的符号关系、调用图、代码结构、路由关系等等。
当 Agent 面对大型项目的时候，能够快速检索，通常情况下无需逐个文件进行查询；节省 token 和 context， 用更少的钱和时间玩得更久更深入。

项目地址：https://github.com/colbymchenry/codegraph

## 2. 安装流程

- 安装 Node.js ，相关链接：https://nodejs.org/en/download。这里一般在安装 CLI 的 agent 工具的时候已经完成安装。

- 安装 CodeGraph
``` shell
npm i -g @colbymchenry/codegraph
```

- 执行命令检查自己用的agnet工具是否已经连接codegraph
``` shell
codegraph install
```

- 进入自己的工作仓库，并执行下述命令初始化图谱
``` shell
cd your-project
codegraph init
```

## 3. 使用过程中的问题

- Agent 不调用 `Codegraph` 工具，在全局命令中增加如下表述：
``` text
<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tools** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them. `codegraph_node` returns one symbol's source + callers, or reads a whole file with line numbers. If the tools are listed but deferred, load them by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` and `codegraph node <symbol-or-file>` print the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->
```

