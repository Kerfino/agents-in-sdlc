---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

多くの組織が技術的負債に取り組んでいます。未解決のセキュリティ課題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能の要望などがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加といったタスクを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を委任し、開発者がより大きな課題に集中できるようにします。

Copilot cloud agent では、次のことを確認します。

- コード生成環境のカスタマイズ。
- 安全に操作を実行する方法。
- 明確に範囲を定めた issue の重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には、対処したい技術的負債があります。最初の Web サイトを作成した委託先はドキュメントを整備しておらず、ほとんど存在しません。まず、アプリケーションのエクスポートされたすべての関数に TSDoc コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示します。完成度の高い実装ではなく、ユーザー エクスペリエンス (UX) の受け入れテストに使える状態を目指します。この作業は現在のブロッカーですが、優先度の高い別の issue もあります。

どちらも、優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てると、非同期で処理している間に別の作業を進められます。後から Copilot の成果をレビューし、要件を満たしていることを確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様に、バックグラウンドでタスクを実行します。[GitHub issue を Copilot に割り当てる][assign-issue]など、複数の方法で作業を依頼できます。割り当てると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を準備して作業を始めます。実行中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作でも、詳しく調べると複雑な部分が見つかります。[Copilot cloud agent に依頼するタスクの範囲を明確に][cloud-agent-best-practices]してください。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI が加わっても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習ではカスタム命令と、その働きを確認しました。カスタム命令を実際に試した場合は `.github/copilot-instructions.md` が機能することを確認しています。まだの場合は、このタイミングで内容を簡単に見ておきましょう。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる命令ファイルを読み取り専用で確認すると、後で影響を見つけやすくなります。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc コメントの要件を読みます。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter を確認します。この命令は `**/*.test.ts` ファイルに適用されます。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てたら、プルリクエストで TSDoc コメント、TypeScript 規約、ファイル先頭のコメントが追加されているか確認してください。後の演習でも、これらの命令を使った結果をレビューします。

## Copilot cloud agent の開発環境を設定する

誰が作業する場合でも、コードを作成するには開発環境とセットアップが必要です。Copilot にタスクを割り当てる場合も同様です。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップ ワークフロー][setup-workflow]を使い、作業前に必要なツールや依存関係をインストールできます。演習のため、必要な設定はすでに用意されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー、単一 Astro アプリ用に移行とシードを済ませた SQLite データベースを準備します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップをテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要最小限の権限を設定します。Copilot は操作用のトークンを別途受け取ります。
    permissions:
      # セットアップでリポジトリをクローンする場合は contents: read が必要です。クローンしない場合は、セットアップ完了後に Copilot が自動的に実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ: Node.js (アプリは Astro + Drizzle/libSQL)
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

      # ビルドとテスト用にローカル SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフローと同じように見えますが、次の点を確認してください。

- `copilot-setup-steps` という 1 つのジョブがあり、Copilot が PR で作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動で実行できます。Copilot が実行するのを待つ代わりに、ワークフローをテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、古いままになっていたり、存在しなかったりするプロジェクトもあります。技術的負債を放置すると、作業効率が下がり、コードベースの保守や新しい開発者の参加が難しくなります。Copilot はドキュメントの作成を得意とするため、cloud agent に依頼するのに適した作業です。後の演習で、その成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選び、割り当て画面を開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを開きます。
11. 新しく作成されたプルリクエストを開きます。タイトルは `[WIP]: Code lacks documentation` のような名前になります。表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が TODO リストを作成したことを確認します。

> [!NOTE]
> Copilot が PR に TODO リストを表示するまで、数分かかる場合があります。Copilot は前述のワークフローを実行して環境を作成し、プロジェクトを分析して、問題に取り組む方法を検討しています。

13. TODO リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッション ビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示を更新しないと、状態の変更が表示されない場合があります。

16. ライブ セッションをスクロールして、Copilot の作業を確認します。コードを調べて状態を理解し、適切な計画を考え、コードを作成する様子を確認できます。

この作業には数分かかることがあります。Copilot cloud agent の主な利点は、非同期で作業し、開発者が別のタスクに集中できることです。別の作業を Copilot に依頼しながら、アプリケーションの機能追加にも取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

Copilot cloud agent を使うと、作業を分けて、開発者は別のタスクに取り組めます。デザイン チーム向けの関連ゲーム機能は時間がかからないかもしれませんが、その時間をほかの作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. 空のテンプレートとして **Blank issue** を選びます。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択します。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

issue の最初のコメントに 👀 が表示され、Copilot が作業中であることがわかります。

![issue で作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent は SWE と同様に動作するため、常に監視する必要はありません。作業が完了したらレビューできます。次はカスタム エージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使い、issue を割り当てて非同期に作業を依頼する方法を確認しました。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などに使えます。

次の概念を学びました。

- コード生成環境をカスタマイズする。
- 操作を安全に実行する。
- 範囲を明確にした issue の重要性を理解する。
- issue を Copilot に割り当てる。

Copilot がバックグラウンドで作業を続ける間に、次はカスタム エージェントを作成して使います。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]とカスタム命令も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
