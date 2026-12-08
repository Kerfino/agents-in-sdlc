---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：自定义说明][previous-lesson]

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或长期留在待办列表中的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码和添加功能等任务。完成后，它会创建草稿拉取请求，供开发者审查。这样可以将繁琐任务交给智能体，加快开发进度，并让开发者专注于更重要的工作。

本课将使用 Copilot cloud agent：

- 自定义代码生成环境。
- 了解如何安全地执行操作。
- 学习清晰定义任务范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初开发网站的承包商没有为代码添加文档。首先，团队希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现功能。他们想在每款游戏的详情页显示相关游戏（即同一类别中的其他游戏），以便开展用户体验探索和验收测试。目前这项工作受其他高优先级事项阻塞。

这类任务很容易被推迟，因此适合分配给 Copilot cloud agent。它可以异步工作，让开发者处理其他事项，然后再回来审查 Copilot 的方案。

## 了解 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像开发者一样在后台执行任务。你可以通过多种方式启动工作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始工作。会话进行中或完成后，都可以查看它的过程。方案准备好供审查时，Copilot 会在拉取请求中通知你。

## 明确任务范围的重要性

GitHub Copilot 并非魔法，使用它并不能省去思考。即使看似简单的操作，也可能包含复杂细节，因此要谨慎确定 Copilot cloud agent 的任务范围。将其视为 AI 结对编程伙伴：分阶段工作、学习、尝试并不断调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

之前的练习介绍了自定义说明及其如何引导 Copilot。如果已完成自定义说明练习，就已经见过 `.github/copilot-instructions.md` 的作用；否则可借此机会快速查看。分配任务前，先只读查看存储库中的说明文件，之后便能观察它们的影响。

在 GitHub Web 界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 规范和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将说明限定为 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给 cloud agent。审查生成的拉取请求时，留意 TSDoc 文档注释、TypeScript 规范和文件头注释，这些要求来自上述说明文件。后续练习会再次介绍审查 PR 的方法。

## 设置 Copilot cloud agent 的开发环境

无论由谁编写代码，通常都需要配置开发环境并运行一些设置脚本。将任务分配给 Copilot 时也一样，因为它会以类似软件工程师的方式工作。

Cloud agent 使用 [GitHub Actions][github-actions] 环境。可以创建特殊设置工作流 `.github/workflows/copilot-setup-steps.yml`，在它开始工作前运行，以便安装必要的开发工具和依赖项。项目已预先配置此工作流，为本实验提供 Node.js、项目依赖项、端到端测试所需的浏览器，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你在存储库的 "Actions" 选项卡中测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为这些步骤所需的最低级别。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流类似，但有几个关键点：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发器允许你在存储库的 **Actions** 选项卡中手动运行工作流。这有助于验证设置步骤是否成功，无需等待 Copilot 启动。

## 添加文档

大多数项目都存在文档过时或缺少文档的问题。这类技术债务常常被忽视，降低工作效率，也让维护代码库或引入新开发者变得更加困难。Copilot 擅长生成文档，因此很适合将此类任务交给 Copilot cloud agent。它会在后台生成文档，之后可以回来审查。

1. 在新浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡，再选择 **New issue**。
3. 选择 **Blank issue**。
4. 将 **Title** 设置为 `Code lacks documentation`。
5. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. 选择 **Create** 创建 issue。
7. 在右侧选择 **Assign to Copilot**，然后选择 **Assign**。

   ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

   ![Copilot issue 分配详细信息](../../../_images/ex4-assign-copilot-details.png)

8. 打开 **Pull Requests** 选项卡，找到新生成的 PR，标题可能类似于 `[WIP]: Code lacks documentation`。如果暂时没有看到 PR，请稍等片刻并刷新页面。
9. 几分钟后，Copilot 应会在 PR 中创建待办列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办列表。它需要创建环境（运行前面介绍的工作流）、分析项目并确定处理方案。

10. 审查任务列表和计划执行的工作。
11. 向下滚动 PR 时间线，查看 Copilot 已开始处理 issue 的更新。
12. 选择 **View session** 按钮，查看会话。可能需要刷新页面才能看到更新后的状态。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

13. 查看 Copilot 的实时会话，了解它如何探索代码、理解当前状态、暂停思考并确定方案，然后创建代码。

这可能需要几分钟。Copilot cloud agent 的主要优势之一是能够异步工作，让我们处理其他任务。接下来会利用这一点，将另一个任务分配给 cloud agent，同时为应用添加功能。

## 在游戏详情页添加相关游戏

GitHub Copilot cloud agent 的优势之一是可以分配并行任务，让你处理其他工作。即使设计团队要求的相关游戏功能用不了太久，也可以将这项工作委派给 cloud agent。

1. 返回 github.com 上的存储库。
2. 选择 **Issues**，再选择 **New issue**，然后选择 **Blank issue**。
3. 将 **Title** 设置为 `Show related games on the game details page`。
4. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. 选择 **Create** 创建 issue。
6. 在右侧选择 **Assign to Copilot**，打开分配对话框，然后选择 **Assign**。

   ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

不久后，issue 的第一条评论旁会出现 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求！与软件工程师类似，Copilot cloud agent 无需一直监视；等待完成后再审查即可。现在可以转向创建和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。可以将 issue 分配给它，让它异步工作。Copilot 可以帮助处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课中，你了解了：

- 如何自定义代码生成环境。
- 如何确保安全地执行操作。
- 清晰定义任务范围的重要性。
- 如何将 issue 分配给 Copilot。

Cloud agent 正在后台工作。接下来可以学习如何创建和使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，并会读取之前课程中介绍的自定义说明。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
