# Plainspell · 大白话炼神提示词

大白话炼神提示词 · Prompt Alchemy

把一句口语需求整理成能交给 AI 的任务说明。每份提示词交代角色、背景、任务、约束、输出格式和自检。默认只生成提示词。

## 试一次

> 帮我把“写周报”整理成提示词，给主管看，限 200 字。本周修了 3 个显示问题，其他数字没统计。别追问。

生成的提示词应保留 3 个问题和 200 字限制，让未统计的数据留空，不能凭空补出效率提升比例。你可以改完再交给模型执行。

## 使用

- 支持 Agent Skills 的客户端可将下载的目录命名为 prompt-alchemy，按客户端说明放入技能目录。保持 SKILL.md 和 references 文件夹相邻。
- 普通聊天可直接复制 [技能正文](SKILL.md) 中的工作流程和输出模板，再附上自己的需求。需要例子时一并复制对应段落。
- [使用说明](references/usage.md) 介绍如何保留未知事实、控制输出范围。[十组中文示例](references/templates-and-examples.txt) 覆盖写作、绘画、代码、分析、学习和旅行。

原根目录的用法和示例已整合到 references。原独立转换器的手动使用方式见上文。转换本身无需脚本。实际效果取决于输入和宿主模型。

## 授权与署名

© 2026 xiaoyuhe12-dev。本版 README.md、SKILL.md、references/usage.md 和 references/templates-and-examples.txt 中作者有权许可的文字按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 开放。允许复制、改编和商用。分享时请保留署名与许可说明，提供来源，标明修改。完整条款见 [LICENSE](LICENSE)。

署名示例可写作「大白话炼神提示词，xiaoyuhe12-dev，[原项目](https://github.com/xiaoyuhe12-dev/prompt-alchemy-skill)，CC BY 4.0，已作修改」。按实际情况调整修改说明。

授权仅覆盖上述文件。许可原文、第三方标识、用户输入及未列出的其他资料各自保留其权利状态。
