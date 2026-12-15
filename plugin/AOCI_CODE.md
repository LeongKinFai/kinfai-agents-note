# AOCI-CODE 应用笔记



## 1、概述

相较于`CodeGraph` 为进行代码调用链的图谱，建立`AOCI-CODE`主要作用是让`Agent`能够清晰的知道每个文件是干什么的、和什么相关、怎么改不会出岔子。这在团队协作开发的项目中尤为重要，团队中的伙伴在使用自己的`Agent`工具时，也无需重新建立知识体系。它可以和`CodeGraph`搭配使用，先索引相关知识，然后通过`CodeGraph`在干活过程中找到准确的代码调用链。

项目地址： https://github.com/aoci-spec/aoci-code



## 2、使用步骤

- 通过下面这句话，让 Agent 自己安装 aoci-code 。任务结束后，重启 Agent 工具

``` text
AOCI-CODE 项目地址：https://github.com/aoci-spec/aoci-code

请从 https://github.com/aoci-spec/aoci-code/releases 下载适合当前操作系统和 CPU 架构的最新发布包，并按照发布页的安装说明完成校验。如果没有适合当前系统的发布包，或者我明确要求使用最新源码，请从官方仓库构建。

解压后，请把 aoci（Windows 为 aoci.exe）放在稳定的绝对路径中，然后用这个绝对路径为我的项目完成以下任务：

1. 运行 init，完成初始化并接入当前宿主的 MCP；如果这个宿主不写入项目配置（例如 Cursor），请把需要我手工粘贴的配置给我
2. 运行 scan

   scan 按 git 的忽略权威取文件，所以不要把 init 写入的认知资产（aoci.txt、aoci.meta.txt、aoci.code.txt、AGENTS.md）加进 .gitignore 或 .git/info/exclude —— 被忽略的会被静默跳过，索引建不起来。init 自己写的宿主配置忽略项保持原样。

3. 提示我重启 Agent，让新写入的 MCP server 生效

这三步做完就停下，先不要建立索引 —— 重启后我会让你继续。
```



- 重启后再将下面这句话抛给 Agent 。

```text
先确认 AOCI MCP 已接入，然后请为这个项目建立 AOCI 索引，建立完成后给出 AOCI 面板链接。
```



- 如果项目有自己的数据库，最好再构建一下数据库索引。

```
请建立这个项目的数据库AOCI索引。
```

  

- **注意：**如果上下文已经压缩，或者你需要 Agent 重新召回对系统的认知，可以输入下面一段：

```
请仅调用AOCI建立对本项目系统的整体框架认知，告诉我你对本项目的各项掌握程度百分比，你可以接手开发了吗？
```

  

