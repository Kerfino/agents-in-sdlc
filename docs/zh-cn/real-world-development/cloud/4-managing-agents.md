---
title: "练习 4 - 监视和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot cloud agent 执行了三个独立任务，用于改善用户体验并添加功能。Cloud agent 虽然可以异步自主工作，但监视这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有拥有未关闭拉取请求（PR）的智能体任务、了解它们执行的操作，甚至在会话进行中引导工作方向。

本课将：

- 使用智能体页面监视 cloud agent 任务。
- 在会话运行期间引导智能体添加额外功能。

## 场景

团队在分配高对比度模式任务后，意识到最好也添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，因此增加浅色模式很合理。现在需要引导智能体，同时实现浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

先查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 当前的工作状态和采用的方案而异。

4. 另外查看右侧显示的 PR 面板，以便监视 PR 和已更改文件。

## 引导 cloud agent

现在选择高对比度模式任务，并要求 Copilot 在实现过程中同时添加浅色模式。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现与示例类似的消息时，就说明已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot agents 页面上的 cloud agent 任务，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务！收到新消息时，它会先完成当前步骤，然后将新要求加入工作流程。

这需要几分钟，正好可以暂停一下，回顾之前的学习和探索内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，这是监视和引导 GitHub Copilot cloud agent 任务的中心位置。通过任务控制中心，可以跟踪所有正在进行和已完成的任务、审查已执行的工作，也可以调整正在运行的任务范围或提供额外指导。

本课中，你：

- 使用任务控制中心和智能体页面监视了 cloud agent 任务。
- 引导正在运行的会话添加了额外功能。

Copilot 正在完成无障碍功能，接下来可以[迭代改进它创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
