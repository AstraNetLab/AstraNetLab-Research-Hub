# AstraNet Research Hub

AstraNet Research Hub 是共同整理和分享科研资料的知识库，关注网络、计算与人工智能等研究方向。

## 研究方向

- [智能体网络](directions/agentic-networking/README.md)
- [KVCache与大模型推理](directions/kvcache-inference/README.md)
- [计算感知网络](directions/computing-aware-networking/README.md)

进入方向页面，可查看该方向的论文列表、发表信息和一句话介绍。点击论文标题进入笔记，先阅读快速概览，再按需了解详细设计和实验。

## 添加论文

每篇论文对应一份笔记，并在相关方向列表中添加入口。贡献者可选择姓名、昵称或匿名。第一次参与请先阅读[新同学图文贡献指南](docs/contributing.md)，按步骤完成Fork、整理和PR。

1. 找到论文PDF或链接，在仓库内搜索标题、DOI或arXiv编号，检查是否已有记录。
2. 在本项目首页点击 Fork 创建副本。后续贡献前，在自己的Fork首页使用 Sync fork 同步上游更新，并检查冲突。
3. 将论文和仓库地址提供给ChatGPT或Codex，让AI读取 [AGENTS.md](AGENTS.md)、[研究方向](directions/README.md)、相关论文列表及[论文模板](templates/paper.md)。工具无法访问时，可复制或上传相关内容。
4. 使用下方提示词整理，人工核对论文标题、发表信息、链接和关键结论。只有摘要时应标明阅读范围，无法核实的内容标记待补充。

> 请阅读仓库的AGENTS.md、研究方向、相关论文列表和论文模板。阅读我提供的论文，先在全库查重，再生成或更新单篇笔记和相关方向论文列表。笔记先给出快速了解，再介绍具体设计和实验，注明原文链接、阅读范围和无法核实的信息。完成后列出修改，先不要提交或推送。

**使用ChatGPT对话整理后手动提交**

1. 在自己的Fork首页点击 Add file → Create new file，输入 papers/notes/年份-简称.md，粘贴笔记并点击 Commit changes 保存。
2. 打开相关方向目录下的README.md，点击铅笔图标，在论文列表中增加一行，填写标题、年份、发表来源、一句话介绍和贡献者。标题链接到笔记，链接格式请参考下方示例。保存修改。
3. 返回Fork首页，点击 Contribute → Open pull request，确认目标是本仓库的main分支，填写说明并创建PR。维护者合并后，内容会出现在本项目中。

方向列表中的论文标题链接示例：

`[论文标题](../../papers/notes/年份-简称.md)`

**使用Codex协助修改**

在Codex可访问的环境中打开自己的Fork或本地副本，提供论文并使用上述提示词。核对修改后提交并推送自己的分支，在GitHub创建指向本仓库main的PR。也可使用GitHub Desktop提交和推送。工具对文件和GitHub的访问取决于当前环境的权限。

## 扩展方向

按[研究方向导航](directions/README.md)中的步骤创建方向目录、论文列表并更新导航。

## 项目文件

- [研究方向与扩展方法](directions/README.md)
- [论文笔记模板](templates/paper.md)
- [AI维护规则](AGENTS.md)

遇到问题可通过[Issues](../../issues)联系维护者。请勿上传未经授权的论文全文、未公开的研究方案或敏感数据。
