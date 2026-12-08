---
title: "练习 1 - 自定义说明（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：GitHub Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或 Copilot 需要了解背景信息，就应确保它能够获取这些上下文。[说明文件][instruction-files]可以提供这些指导，让 Copilot 不仅了解你想要什么，也了解希望如何完成。

本练习将：

- 了解项目上下文、编码指南和文档标准如何通过存储库自定义说明及路径范围说明文件提供给 Copilot。
- 向 `.github/copilot-instructions.md` 添加一项新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作流不同，本练习不会比较更新说明前后的提示结果。Copilot cloud agent 会异步处理 GitHub issue，因此难以实时并排展示效果。稍后审查 cloud agent 创建的拉取请求时，可以看到说明文件的影响。

## 说明文件

### 场景

Tailspin Toys 有一套开发指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用暗色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加说明。
- 每个文件开头都应添加一段注释，说明文件用途。

使用说明文件可以确保 Copilot 了解这些实践要求，并据此完成任务。

### 自定义说明

自定义说明为 Copilot 提供上下文和偏好，帮助它理解编码风格和要求。你可以指定编码规范、库以及希望添加的注释类型。说明既可以应用于整个存储库，也可以应用于特定类型的文件。

说明文件有两类：

- `.github/copilot-instructions.md`：每次请求都会发送给 Copilot 的单个说明文件。它应包含适用于大多数聊天或 CLI 请求的项目级信息，例如技术栈、项目概况、最佳实践和全局指南。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型提供指南，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中，这些说明文件仅用于 Copilot Chat 代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 还支持其他标准的说明文件，例如 AGENTS.md 和 CLAUDE.md，详情见[说明文件支持参考][custom-instructions-support]。

### 管理说明文件的最佳实践

完整讨论如何创建说明文件超出了本练习的范围，但示例项目展示了一种有代表性的方法：

- 将 `copilot-instructions.md` 限定为项目级指南，例如项目说明、目录结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供详细指南。
- 使用自然语言，保持说明清楚，并提供正反示例。

说明文件没有唯一的正确写法。与使用 AI 的其他方面一样，需要通过尝试找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有一组完善的说明文件。查看本项目的文件时，可以看到 UI 更新和 Astro 等任务也有对应的说明。
>
> Copilot 也可以帮助生成说明文件。不同界面的操作方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。对应课程会在相关位置介绍这些操作。
>
> 如需模板或入门示例，可查看包含说明文件、自定义智能体和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

花些时间阅读此存储库提供的说明文件，其中包括核心 `copilot-instructions.md` 和多个针对不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub Web 界面中查看。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还有 **GitHub Actions Workflows** 子部分。这些内容适用于与 Copilot 的各种交互。
3. 打开 `.github/instructions` 文件夹查看内容。这里有 Astro、Drizzle 数据层、测试等说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它使用相对于存储库根目录的 glob 来指定适用文件，例如匹配 `**/*.test.ts` 的 TypeScript 测试文件。
5. 查看为本项目编写单元测试的专门说明。
6. 打开 `.github/instructions/drizzle.instructions.md` 并查看文件末尾。留意它指向其他说明文件（例如 `unit-tests.instructions.md`）和项目文件的链接。这种方式可将大型说明拆分成较小、可复用的文件，并提供可参考的示例。链接路径相对于说明文件所在目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但目前尚未要求添加代码内文档。接下来会添加 TSDoc 文档注释和文件头注释规则。

## 添加存储库级标准

接下来只需编辑一个文件：为 `.github/copilot-instructions.md` 添加项目级规则，要求代码使用 TSDoc 文档注释和文件头注释。之后的练习中，cloud agent 会遵循这项规则。

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加编码标准可以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，大约位于第 27 行。留意其中记录了项目编码标准，但尚未包含代码内文档规则。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件头注释和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 说明文件可以放在存储库级别（`.github/copilot-instructions.md`），以提供全局指南；也可以使用 `*.instructions.md` 文件为特定语言、文件类型或任务提供说明。刚才添加的文档注释规则属于项目级标准，因此放在存储库级文件中。

## 提交、推送并合并说明更新

Cloud agent 会读取 issue 目标分支中的说明文件。下一练习中，将 issue 分配给 Copilot 时，它会从 `main` 分支创建新分支。因此，必须先将说明更改合并到 `main`，cloud agent 才能使用它。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求并将其合并。之后的练习中，cloud agent 就能读取这些说明。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，可以跳过分支步骤并直接提交到 `main`。此处创建分支是为了模拟真实项目中的工作方式。

## 总结和后续步骤

你已了解 Copilot 如何使用项目说明文件中的上下文，并向 `.github/copilot-instructions.md` 添加了新的存储库级标准。后续练习中，可以在 cloud agent 生成的拉取请求中看到该标准的作用。

接下来，[将第一个 issue 分配给 Copilot cloud agent][next-lesson]。

## 资源

- [自定义 GitHub Copilot 的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更有效 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：说明文件和其他资源集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
