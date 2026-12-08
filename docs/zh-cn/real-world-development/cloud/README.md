---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud agent"
description: "了解如何使用 GitHub Copilot cloud agent 在后台处理 issue、审查智能体会话并迭代拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可在云端异步运行。你在 GitHub 上分配工作后，cloud agent 会在后台接手任务、探索存储库、进行更改并创建拉取请求；与此同时，你可以继续处理其他工作。

本系列课程将介绍如何添加 cloud agent 会遵循的自定义说明、分配 GitHub issue 并让它实现需求；审查和使用自定义智能体来引导它的工作；从智能体页面监视并引导会话；最后审查其拉取请求并迭代结果。

## 课程

| 课程 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 自定义说明][ex1] | 上下文 | 添加 cloud agent 会遵循的自定义说明 |
| [2. GitHub Copilot cloud agent][ex2] | 异步智能体 | 将 issue 分配给 Copilot cloud agent |
| [3. 自定义智能体][ex3] | 专业智能体 | 审查并使用自定义智能体 |
| [4. 监视和管理智能体][ex4] | 监视 | 监视并引导智能体会话 |
| [5. 迭代改进][ex5] | 审查 | 审查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本工作坊前，请确保具备以下条件：

- [ ] 拥有 GitHub 账户，并已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为账户或组织启用 Copilot cloud agent

> [!TIP]
> 没有付费计划？已验证学生可以通过 [GitHub Education][student-plan] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可以完成所有练习。

[student-plan]: https://github.com/education/students

> [!NOTE]
> Copilot cloud agent 在 **Copilot Student、Pro、Pro+、Business 和 Enterprise** 计划中均可用，只有 Copilot Free 除外。使用 Copilot Business 或 Enterprise 时，管理员必须为组织启用该功能。

> [!NOTE]
> 本工作坊不介绍 MCP。要了解如何将 MCP 服务器与 Copilot 配合使用，请参阅 [CLI 工作坊](../cli/)或 [VS Code 工作坊](../vscode/)。

## 开始

**[从第 0 课：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
