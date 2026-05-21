# Dashboard Prompt 模板

Phase 4 调用 `frontend-design` skill 时使用本 prompt 模板。**注入用户数据后整体作为 prompt 传给 frontend-design。**

---

## 调用方式

```
请通过 Skill 工具调用 frontend-design，传入下面的设计需求。
```

## Prompt 模板（注入数据后传给 frontend-design）

```
请生成一个单页 HTML 人生推演仪表盘，文件名 life-dashboard.html，要求：

【整体风格】
- 现代、克制、信息密度高，避免泛 AI 风格的紫色渐变
- 字体：系统默认无衬线 + 等宽（用于数字）
- 色板：深色背景 + 1 个强调色（蓝/绿/橙任选一），不要彩虹
- 响应式，桌面优先，最小宽度 1280px

【布局：4 个主要面板】

1. 左上：人生坐标卡片
   - 当前年龄：{age}
   - 当前阶段：{stage}
   - 所在城市：{city}
   - 核心诉求：{priority}

2. 右上：财务增长曲线（10 年）
   - X 轴：年份（{start_year} 到 {start_year+10}）
   - Y 轴：净资产（万元）
   - 3 条曲线：乐观 / 中性 / 悲观
   - 起点：{current_savings}
   - 中性年化收益率：8%；乐观：12%；悲观：3%
   - 每年新增本金：{annual_investment}

3. 左下：定居城市候选雷达图
   - 维度：职业机会 / 生活成本 / 家庭距离 / 教育资源 / 气候宜居
   - 候选：{city_candidates}（2–3 个）
   - 每个候选一种颜色，半透明叠加

4. 右下：未来 3 年决策时间线
   - 横向时间轴，从今天到 3 年后
   - 标出 {key_decisions} 列表中的每一项
   - 每项显示：时间窗口 + 简短描述 + 优先级标签

【交互】
- 雷达图：悬停高亮单个城市
- 时间线：悬停显示完整决策描述
- 财务曲线：悬停显示具体年份数值

【数据来源】
所有数据已通过 {variable_name} 占位符注入，渲染时替换。

【技术栈】
- 纯 HTML + CSS + 原生 JS，不引外部框架
- 图表可用 Chart.js（CDN）或 ECharts（CDN），二选一
- 避免使用任何需要构建的依赖

【底部】
- 一行小字免责声明："本推演为概率性规划草稿，不构成任何决策建议。"
- 生成时间戳
```

## 数据注入清单

调用前，SKILL 必须填充以下变量：

| 变量 | 数据类型 | 示例 |
|------|---------|------|
| `{age}` | int | 24 |
| `{stage}` | string | "硕士在读 / 即将秋招" |
| `{city}` | string | "上海" |
| `{priority}` | string | "技术成长 ≈ 收入 > WLB" |
| `{start_year}` | int | 2026 |
| `{current_savings}` | float (万) | 5.0 |
| `{annual_investment}` | float (万/年) | 5.2 |
| `{city_candidates}` | array of {name, scores: {career, cost, family, edu, climate}} | 见下 |
| `{key_decisions}` | array of {date_window, desc, priority} | 见下 |

### `{city_candidates}` 示例

```json
[
  {"name": "上海", "scores": {"career": 9, "cost": 3, "family": 5, "edu": 9, "climate": 7}},
  {"name": "杭州", "scores": {"career": 8, "cost": 5, "family": 6, "edu": 8, "climate": 8}},
  {"name": "西安", "scores": {"career": 6, "cost": 8, "family": 9, "edu": 7, "climate": 6}}
]
```

### `{key_decisions}` 示例

```json
[
  {"date_window": "2026 Q4", "desc": "确定第二段实习方向", "priority": "高"},
  {"date_window": "2027 春", "desc": "EMNLP 投稿 + 论文储备", "priority": "高"},
  {"date_window": "2027 秋", "desc": "秋招选 offer：大厂 vs 央国企 vs 外企", "priority": "关键"},
  {"date_window": "2028 夏", "desc": "毕业后第一年定居城市决策", "priority": "高"},
  {"date_window": "2028–2029", "desc": "是否启动稳定关系/相亲节奏", "priority": "中"}
]
```

## 降级方案

若 frontend-design 不可用，SKILL 自动降级为：

1. 在报告 Markdown 中嵌入 ASCII 时间线
2. 财务曲线用文字表格代替
3. 城市对比用 Markdown 表格代替
4. 决策清单已经在第 12 章
