# AI Employee Center

一个岗位化 AI 工作台的前端 Demo。围绕经营分析、增长运营和用户研究，把三个岗位各自的输入、分析依据和输出做成可逐步体验的工作流。

[在线 Demo](https://zzz-qwq.github.io/ai-employee-center/) · [作品集案例](https://zzz-qwq.github.io/projects/ai-employee) · [PRD v2](https://zzz-qwq.github.io/portfolio/ai-employee-center-prd-v2.pdf)

## 三个岗位

### AI 数据分析师 · AI Business Analyst（8 步）

选择任务 → 分析问题 → 上传数据 → 确认目标 → AI 扫描 → 诊断结果 → 继续追问 → 复盘报告

支持人力投入与效率分析、活动复盘和渠道效果分析等任务。人效分析分支使用工时数据，展示字段映射、投入结构和效率信号，最后生成分析报告。活动复盘可上传运营数据和用户反馈 CSV，查看异常指标、规则证据和复盘建议。报告支持复制和导出 Markdown。人效分析结果用于观察工作投入与工作模式，个人绩效评价超出范围。

### AI 增长运营师 · AI Growth Manager（7 步）

选择增长目标 → 业务现状 → 智能诊断 → 增长机会 → 实验方案 → 增长决策 → 行动计划

可用业务现状、上传的 CSV 或模拟数据推进工作流，从漏斗瓶颈和反馈中寻找增长机会。选择机会后可以查看实验方案、决策依据和待补证据，并整理行动计划。

### AI 用户洞察师 · AI User Researcher（4 步）

选择任务 → AI 洞察分析 → 洞察结果 → 追问深挖

在任务步骤上传反馈 CSV、粘贴文本或生成模拟反馈，查看主题、情感和争议项。可以在最后一步继续追问，并生成、复制或导出 Markdown 洞察报告。

## Demo 的实现与边界

- 三个工作台都提供模拟数据，可直接体验流程。样例数据和基于样例得出的结论仅用于演示。
- 数据解析和分析在浏览器端运行。经营分析见 [businessRules.ts](src/utils/businessRules.ts) 和 [peopleEngine.ts](src/utils/peopleEngine.ts)，增长分析见 [growthEngine.ts](src/utils/growthEngine.ts)，用户反馈分析见 [insightEngine.ts](src/utils/insightEngine.ts)。
- 界面中的「AI 扫描」、追问回复和报告由本地规则、预设逻辑和模板驱动，**未接入真实 LLM API**。诊断与决策建议用于展示工作流，实际业务结论需要核验数据与依据。

## 本地运行

项目使用 React、TypeScript 和 Vite。

```bash
npm install
npm run dev
```

在浏览器打开终端显示的地址。运行 `npm run build` 可生成静态构建产物。
