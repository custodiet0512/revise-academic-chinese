# 中文论文去模板化修订

`revise-academic-chinese` 是一个 Codex 技能，用于修订中文课程论文、学位论文、读书心得和案例分析。它优先检查主张、证据和推理，再处理空泛评价、重复表达和模板化句式。

- **只诊断**。指出原句、具体问题和修改办法。
- **修订正文**。按指定范围改写，保留作者声音、术语、数字和引文。
- **结合检测报告**。把标记与原稿对齐，用于定位优先检查的段落。实际检测读数以复测报告为准。

## 安装

下载并解压源码，将包含 `SKILL.md` 的整个 `revise-academic-chinese` 文件夹放入当前项目的 `.agents/skills/` 目录。保留 `references/` 的相对位置。安装方式见 [Codex Skills 官方文档](https://developers.openai.com/codex/skills)。

## 使用

在 Codex 中打开项目，用 `$revise-academic-chinese` 调用技能，并附上草稿或原稿与检测报告。

> 使用 $revise-academic-chinese 修订下面的引言。保留原有引用、数字和核心观点，给出可直接替换的正文，并指出还需核对的证据。

[章节与案例](references/academic-examples.md)包含四个练习示例。技能的完整工作流程见 [SKILL.md](SKILL.md)。

## 许可证

[MIT](LICENSE)
