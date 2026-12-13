# GitHub 项目实用指南

[English](README.md) · **简体中文** · [实战手册](docs/cookbook.zh-CN.md) · [结构化索引](projects.json)

![28 个精选项目，分为 7 类](assets/fieldguide.svg)


精选 28 个项目，分成 7 类。每个条目都回答两件事：**你可以先拿它做什么？用之前要留意什么？**

**新增：[实战手册](docs/cookbook.zh-CN.md)** 为每个项目提供安装步骤、可复制命令和 6 个组合工作流。

## 不知道从哪开始？

- 接手陌生代码库：用 **ripgrep** 找逻辑，用 **lazygit** 把改动分块检查。
- 验证网站是否真的能用：用 **Playwright** 跑关键路径，用 **MSW** 补接口超时或失败场景。
- 不想上传录音：先用 **whisper.cpp** 试一分钟，再决定是否处理整场。
- 想分析本地表格，不想搭数据库：用 **DuckDB** 查 CSV 或 Parquet。

## 分类导航

- [命令行与 Git](#cli)
- [测试与性能](#testing)
- [本地 AI 与文档提取](#ai)
- [分析与数据发布](#data)
- [自托管与设备同步](#self-host)
- [动手学习](#learning)
- [文档与图解](#docs)

<a name="cli"></a>
## 命令行与 Git

| 项目 | 先试什么 | 用之前留意 |
| --- | --- | --- |
| [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) | 拿一条现成的错误提示搜源码，找出是谁抛的。 | 默认尊重忽略规则；搜隐藏或被忽略的文件需显式打开。 |
| [sharkdp/fd](https://github.com/sharkdp/fd) | 按名称和扩展名快速定位文件，比手写复杂的 find 表达式更直接。 | 同样默认略过隐藏和忽略文件。 |
| [junegunn/fzf](https://github.com/junegunn/fzf) | 把历史命令、文件或分支列表接成模糊搜索选择器。 | 先接一条管道就能用；Shell 集成的配置因平台而异。 |
| [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) | 在终端里浏览 diff、分块暂存和处理分支。 | 看清当前分支再提交；重置和变基仍会改历史。 |

<a name="testing"></a>
## 测试与性能

| 项目 | 先试什么 | 用之前留意 |
| --- | --- | --- |
| [microsoft/playwright](https://github.com/microsoft/playwright) | 用真实浏览器回归登录、表单、购买前流程等关键路径。 | 需要安装对应浏览器，CI 里也要配齐系统依赖。 |
| [mswjs/msw](https://github.com/mswjs/msw) | 模拟慢接口和失败响应，验证前端加载、重试与错误提示。 | 模拟响应不能代替对真实后端契约的验证。 |
| [grafana/k6](https://github.com/grafana/k6) | 用脚本验证 API 在并发下是否达到延迟和错误率阈值。 | 只对自己或明确获授权的环境施测。 |
| [sharkdp/hyperfine](https://github.com/sharkdp/hyperfine) | 多次运行前后两条命令，对比真实耗时而不是凭体感。 | 先控住缓存、输入和机器负载，否则结果容易失真。 |

<a name="ai"></a>
## 本地 AI 与文档提取

| 项目 | 先试什么 | 用之前留意 |
| --- | --- | --- |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 在本机运行 GGUF 模型，把部署和模型选择分开验证。 | 各模型的权重许可、内存需求和效果不同。 |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | 拿一分钟录音试本地转写，再决定是否跑整场；中文要选多语言模型。 | 口音、多人串话和背景音会影响结果，重要段落要复听。 |
| [docling-project/docling](https://github.com/docling-project/docling) | 抽一份多栏 PDF 转成结构化文本，检查表格和阅读顺序。 | 扫描件和复杂表格要人工抽样核对。 |
| [simonw/llm](https://github.com/simonw/llm) | 用同一份脱敏样例从命令行比较不同模型输出。 | 选到远程模型时数据会发往服务商，也可能计费。 |

<a name="data"></a>
## 分析与数据发布

| 项目 | 先试什么 | 用之前留意 |
| --- | --- | --- |
| [duckdb/duckdb](https://github.com/duckdb/duckdb) | 对本地 CSV 或 Parquet 直接做 SQL 分析，无须先搭数据库。 | 适合分析查询，不是多用户事务服务的替代品。 |
| [jqlang/jq](https://github.com/jqlang/jq) | 筛选或重组 JSON，把 API 返回值变成可用数据。 | 先试小样本；Windows 的引号写法和 POSIX Shell 不同。 |
| [marimo-team/marimo](https://github.com/marimo-team/marimo) | 把探索性 Python 分析做成可交互、可版本管理的笔记本。 | 反应式执行与传统逐格笔记本不同；重计算可能拖慢交互。 |
| [simonw/datasette](https://github.com/simonw/datasette) | 把 SQLite 数据整理成可浏览、可查询的网页和 API。 | 发布前检查表、字段及权限，别把私有数据放上公开实例。 |

<a name="self-host"></a>
## 自托管与设备同步

| 项目 | 先试什么 | 用之前留意 |
| --- | --- | --- |
| [immich-app/immich](https://github.com/immich-app/immich) | 自建照片库，保留手机备份、时间线和搜索工作流。 | 做独立备份；不要把一个实例当唯一照片副本。 |
| [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | 将纸质扫描件 OCR 入库，分类检索账单和合同。 | 税务或身份材料要注意访问控制，并抽查 OCR。 |
| [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | 统一监控站点和服务可用性，集中看故障和告警。 | 从独立机器监控；监控器与被监控服务同机可能一起掉线。 |
| [syncthing/syncthing](https://github.com/syncthing/syncthing) | 先在两台设备间同步一个小型测试文件夹。 | 同步可能传播删除，不等于备份。 |

<a name="learning"></a>
## 动手学习

| 项目 | 先试什么 | 用之前留意 |
| --- | --- | --- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | 用小输入跟踪注意力层的张量形状，理解 Transformer 的实现。 | 可先做小样本实验；完整训练的硬件和时间需求更高。 |
| [krahets/hello-algo](https://github.com/krahets/hello-algo) | 读中文图解后关掉代码，自己实现一次二分查找。 | 看完图解后要自己实现并验证边界例子。 |
| [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) | 把计算机基础和面试复习拆成可以勾选的学习计划。 | 内容很多，按目标岗位选章节比从头全刷更有效。 |
| [rust-lang/rustlings](https://github.com/rust-lang/rustlings) | 用短小编译练习反复训练借用、所有权和错误处理。 | 需要 Rust 工具链；卡住时配合官方教程理解原因。 |

<a name="docs"></a>
## 文档与图解

| 项目 | 先试什么 | 用之前留意 |
| --- | --- | --- |
| [jgm/pandoc](https://github.com/jgm/pandoc) | 批量把 Markdown 转换成 Word、HTML 等交付格式。 | PDF 可能还需要单独装引擎；复杂版式要检查输出。 |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 画两版界面草图，对比完成同一任务需要几步。 | 重要草图保留可编辑源文件，不止导出图片。 |
| [drawdb-io/drawdb](https://github.com/drawdb-io/drawdb) | 交互式设计数据库表结构并生成 SQL 草稿。 | 先确认数据库方言，再检查索引和约束。 |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | 用 Markdown 中的文本代码画流程图、时序图和关系图。 | 各平台支持的 Mermaid 版本不同，交付前在目标平台预览。 |

## 收录标准

先考虑是否能解决常见问题、是否有清晰的上手路径、是否与同类条目有不同用途。核对原作者仓库和文档；不按星数排名。

截至 2026-12-13，目录中的项目均为公开、未归档、非 fork 仓库。结构化索引见 [projects.json](projects.json)。这是导读，不打包上游代码，也未做安装或安全审计；部署前按上游文档核对依赖与许可。
