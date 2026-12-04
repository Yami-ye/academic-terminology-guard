# academic-terminology-guard

An Agent Skill (`SKILL.md`) for auditing and rewriting Chinese/English economics, management, and international business papers, LaTeX thesis drafts, and defense PPT slides (including speaker notes and bibliographies).

专门针对经管/国际商务学位论文、LaTeX 初稿与答辩 PPT 的 **学术术语验真、去大模型味（去 AI 味）与参考文献真实性核验** Agent Skill。

## 核心能力

- **四类高危 AI 造词与非学术表达拦截**：覆盖代码/数据工程黑话（如 `活跃主样本`、`冻结东道国`、`饱和三重 FE`、`扩展审计`）、概念越界与 AI 自造词（如 `反事实对照`、`产权弹性`、`技术生态邻近性`）、公众号/咨询比喻（如 `脆弱性放大器`、`护城河`、`核心悬念`）以及 AI 句式套话。
- **三级文献白名单锚定**：结合本地核心中英文文献与《管理世界》《经济研究》《中国工业经济》《世界经济》《数量经济技术经济研究》《科学学研究》等 CSSCI 顶刊规范表达。
- **参考文献与正文引用零造假闸门**：逐条核验作者、篇名、期刊、卷期页码与正文引用内容是否一致，严防 AI 编造虚假文献或张冠李戴。
- **改写防呆与数值保真**：支持只诊断（Mode A）与安全改写（Mode B），改写时强制执行整句动宾复查、实证原文口径核验、缩写与限定词对齐，并确保全部实证系数、样本量、p 值与变量符号零变动。

## 安装与使用

将本仓库中的 `SKILL.md` 放入你的 Agent Skill 目录（支持 Gemini、Claude Code、Codex、Cursor 等兼容 Agent Skills 规范的工具），在写论文、改 LaTeX 或做完答辩 PPT 后直接触发即可。

示例提示词：

- `用 academic-terminology-guard 对我的答辩 PPT 做模式 A 逐页体检，检查术语和参考文献真实性`
- `用 academic-terminology-guard 对第 5 章 .tex 做模式 B 去 AI 味安全改写`

## License

MIT
