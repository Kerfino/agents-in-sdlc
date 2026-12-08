---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローにある特定のタスクや領域に合わせて、専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルでエージェントを定義し、対象を絞った命令、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を Copilot に伝えます。たとえば、[WCAG][wcag] への準拠を確認するアクセシビリティ エージェント、セキュア コーディング プラクティスに従うセキュリティ エージェント、テスト パターンを一貫させるテスト エージェントなど、チームの専門知識を再利用可能なエージェントとしてまとめられます。

カスタム エージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、命令を定義する Markdown プロンプトが必要です。

### カスタム エージェントと agent skill の比較

カスタム エージェントと [agent skill][agent-skills-concept]には、概念的に重なる部分があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。最もわかりやすい違いは、**カスタム エージェント**は作業者で、**スキル**はツールであることです。

カスタム エージェントは独自のコンテキスト ウィンドウを持ち、作業の一部としてスキルやほかのエージェントを調整するように設計されています。この演習では、アクセシビリティ用のカスタム エージェントがサイトをアクセシビリティ ガイドラインに照らして確認し、更新します。その際、プルリクエストのワークフロー用スキルやテストの実行と管理を行うスキルを呼び出すことがあります。

> [!NOTE]
> カスタム エージェントを作成する唯一の「正しい」方法はありません。AI を使うほかの作業と同様に、環境やシナリオに合わせてテストと反復を行ってください。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近のフィードバックによると、ダーク テーマでは文字と背景のコントラストが十分でなく、読みにくいと感じる利用者がいます。デザイン チームは、利用者がオンとオフを切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、できるだけ早く実装します。カスタム エージェントを使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ用カスタム エージェントを確認します。
- Copilot Chat でアクセシビリティ エージェントを使い、ハイ コントラスト モードを実装します。

## アクセシビリティ用カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントはすでに作成されています。Copilot への指示内容を理解するため、ファイルを確認します。

まず Codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しいブランチを作成します。演習 3 の絞り込み PR とは分けて作業します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、カスタム エージェントに必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成における中核的な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題とミス。

## Copilot Chat でカスタム エージェントを使う

VS Code の Copilot Chat ビュー下部にあるエージェント ドロップダウンには、`.github/agents` に定義したカスタム エージェントが表示されます。カスタム エージェントを選択すると、その命令とツールに合わせたチャット セッションを開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

1. Chat ビューのエージェント ドロップダウンで、まだ選ばれていない場合は **Agent** を選択します。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビューの下部にあるエージェント ドロップダウンを開きます。既定では、現在のエージェントに **default** と表示されています。
3. 一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ エージェントに送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat はコードベースを調べ、変更を提案してプロジェクト ファイルを編集します。編集内容は、ファイル パスと差分とともにチャット内に表示されます。
6. 変更されたファイルを示す **Files changed** の表示が更新され、エージェントが変更したファイルを確認できます。

> [!NOTE]
> この処理には数分かかることがあります。Copilot は Astro コンポーネント、CSS、関連テストなどを実際に変更します。

次の演習で、作業中のセッションをレビューして方向付けます。

## まとめと次のステップ

GitHub Copilot のカスタム エージェントを確認しました。カスタム エージェントは特定のタスクや領域に合わせた専門的な AI アシスタントです。チームの専門知識や規約を再利用可能なエージェントにまとめると、Copilot が特定の作業を効果的に進められます。

この演習では、次のことを行いました。

- カスタム エージェントの定義方法を確認しました。
- Copilot Chat の agent mode でカスタム エージェントを使いました。

次は、[エージェントの作業を監視して方向付け][next-lesson]、変更を確認し、同じセッションにライト モードの切り替え機能を追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの構成][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
