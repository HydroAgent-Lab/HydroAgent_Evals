# HydroAgent-Evals

Open evaluation architecture/datasets for hydro AI agents, created by the community hydroagent-lab https://hydroagentlab.com/members/.

## Why

As hydro-engineering LLM applications and agents grow, reliable evaluation becomes essential infrastructure. HydroAgent-Evals builds realistic tasks to evaluate complete agent systems across calculation, forecasting, regulations, data, GIS, workflows, and safety.

## **Agent-Native Contribution**

> Human and AI-assisted contributors are both welcome. Start with a task idea, raw files, or an incomplete case; agents can structure the materials, while domain experts validate scientific and operational correctness.

No benchmark expertise is required. You can simply say:

> I have a hydro task and want to contribute it to HydroAgent-Evals. Please organize the materials in `xxx` and prepare a contribution.

AI tools must not publish private, sensitive, unlicensed, or unverified materials automatically.

## Contribute

Hydrologists, engineers, researchers, developers, and agent builders can contribute:

- task ideas or raw cases;
- expert reviews and scoring criteria;
- graders, baselines, adapters, or documentation.

This project is at an early, community-design stage. Please open an issue to share a task, discuss an evaluation principle, or help shape the first public suite.

## 问答（Q&A）

### 测试集和 benchmark 具体测什么？和流域数据有什么区别？

流域数据是评测任务的原材料，例如降雨、流量、流域属性和历史洪水过程；测试集会进一步说明“让智能体完成什么任务”，并提供参考结果和评分规则。Benchmark 则包含测试集、统一运行方法、评分器和基线结果。

例如，一个洪水预报任务可以提供前期雨量流量、预报降雨和流域参数，要求智能体完成洪水研判与预报。随后根据实测过程，评价洪峰、洪量和峰现时间误差，以及工具使用、风险说明和结果稳定性。我们会尽快公开一个从原始数据到评分结果的最小完整示例。

### 没有 GitHub，也可以参与贡献吗？

可以。你可以通过email [contact@hydroagentlab.com] or 微信 [dby15195876216] 联系我们，把任务想法、原始材料或案例发给我们，由社区维护者协助整理并上传。贡献不需要一开始就完整；但请确认材料可以共享，并提前说明其中是否包含敏感、受限或需要脱敏的信息。

### 是比较 DeepSeek、ChatGPT 等不同 LLM 的任务输出，并用测试集量化差异吗？

可以包含这种比较，但更准确地说，我们比较的是 hydro-related Agent 在不同任务上的表现，并用测试集量化差异。基础模型只是 Agent 的一部分；最终评价的是 Agent 结合模型、Skills、工具和上下文完成水利任务的能力。

### 不同水利方向差异很大，很难统一成一个 benchmark 吧？

确实不适合把所有方向强行合成一个任务或一个总分。我们可以从实际业务出发，按水文计算、洪水预报、水利规程检索等方向建立相对独立的评测套件，每类先收集十几到二十几个题目或任务，再逐步扩展。各方向采用适合自己的评分标准，同时共享基本的任务、数据来源和结果记录规范。
