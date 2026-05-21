# Life Simulation Skill · 人生推演

一个 [Claude Code](https://claude.com/claude-code) 的引导式 Skill：通过多轮提问收集你在 **个人 / 家庭 / 职业 / 财务 / 感情 / 健康** 六大维度的关键信息，输出一份结构化的人生推演报告（含未来 5/10/30 年路径、三情景对比、伴侣画像、长辈养老、定居城市、子女抚养、关键决策点）。

> **不是算命，是一份理性的、概率性的、可被推翻的规划草稿。**

---

## ✨ 特性

- 🧭 **引导式提问** — 用 `AskUserQuestion` 工具循序渐进，不甩问卷
- 📊 **结构化报告** — 12 个标准章节，覆盖人生主要决策面
- 🌈 **三情景对比** — 乐观 / 中性 / 悲观，每条都有传导链
- 🎨 **可选可视化** — 调用 `frontend-design` 生成 HTML 仪表盘
- 🛡️ **反偏见 + 反虚构** — 不假设结婚、不假设买房、不预测具体人、信息不足绝不瞎编
- 🔒 **隐私优先** — 所有数据只在本次对话，不写 memory，不上传

---

## 🚀 安装

```bash
# Linux / macOS
git clone https://github.com/<your-username>/life-simulation-skill.git \
  ~/.claude/skills/life-simulation

# Windows (PowerShell)
git clone https://github.com/<your-username>/life-simulation-skill.git `
  "$env:USERPROFILE\.claude\skills\life-simulation"
```

重启 Claude Code，确认 skill 已加载。

---

## 🎯 使用

直接对 Claude 说任意触发词：

- "推演我的人生"
- "帮我规划未来 10 年"
- "我该去哪个城市定居"
- "我能否养得起孩子"
- `/life-simulation`（如果配置了 slash 别名）

Claude 会先问你**快速推演**（约 10 分钟，3 轮提问）还是**深度推演**（约 30 分钟，6–8 轮），然后按维度依次提问，最后输出报告。

任何时候你都可以说"**够了，开始推演**"，Skill 会立刻用已有信息生成报告。

---

## 📂 项目结构

```
.
├── SKILL.md                   # Claude Code 加载的核心文件
├── README.md / README_EN.md   # 中 / 英文说明
├── LICENSE                    # MIT
├── docs/
│   ├── question-bank.md       # 六大维度问题库
│   ├── scenario-models.md     # 乐观 / 中性 / 悲观建模
│   └── design-principles.md   # 反偏见 + 边界
├── templates/
│   ├── report-template.md     # 12 章节报告模板
│   ├── timeline-template.md   # 时间线模板
│   └── dashboard-prompt.md    # 调用 frontend-design 的 prompt
└── examples/
    ├── sample-report.md       # 虚构主角的完整示例报告
    └── sample-dashboard.html  # 仪表盘占位示例
```

---

## 📝 示例输出

见 [examples/sample-report.md](examples/sample-report.md)，主角"L 同学"为完全虚构人物。

报告包含：

1. 画像摘要
2. 未来 5 年路径
3. 未来 10 年路径
4. 中长期展望（30 年）
5. 三情景对比
6. 伴侣与家庭
7. 财务规划建议
8. 长辈养老安排
9. 定居城市推荐（2–3 个候选 + tradeoff）
10. 子女抚养评估
11. 风险提示
12. 关键决策点清单

---

## 🧭 设计原则

- **不预测点估计** — 数字用区间，时间用窗口
- **不替你做价值观决定** — 结婚/生育/买房/留城 都只列 tradeoff
- **反偏见** — 不假设性别、户籍、学历、行业、婚育的高低优劣
- **信息不足就承认** — 该章节明确写"信息不足"，绝不编造
- **拒绝命理预测** — 不算八字、不算星盘、不预测具体伴侣身份

详见 [docs/design-principles.md](docs/design-principles.md)。

---

## ❓ FAQ

**Q：我的隐私安全吗？**
A：Skill 不会把你的家庭收入、感情史等敏感信息写入 `~/.claude/memory/`。所有数据只存在于本次对话窗口和你本地生成的报告文件中。报告默认保存在你的当前工作目录，不会自动上传任何地方。

**Q：推演准确吗？**
A：不准确。这是一份概率性的规划草稿，建议每 6–12 个月重做一次。Skill 提供的是**结构化思考框架**而非预言。

**Q：可以为别人（朋友、父母、孩子）推演吗？**
A：不建议。Skill 设计上只服务用户本人，因为为他人推演会引入大量你不了解的细节并可能造成伤害。

**Q：可以接入八字 / 占星 API 吗？**
A：不会。本项目坚持基于真实信息的理性推演，拒绝引入任何命理元素。

**Q：报告会包含具体的股票/基金推荐吗？**
A：不会。Skill 只描述大类资产配置原则，具体标的请咨询持牌财务顾问。

---

## 🤝 贡献

欢迎贡献新的问题维度、新的情景模板、英文翻译、可视化方案改进。

见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## 📜 License

MIT — 见 [LICENSE](LICENSE)

---

## 🙏 致谢

本 Skill 受到以下思考的启发：

- 人生不是被算出来的，是被一次次决策走出来的
- 但提前演练决策，比临到头才想要从容得多
