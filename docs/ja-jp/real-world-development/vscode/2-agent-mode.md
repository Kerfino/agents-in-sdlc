---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの単純な変更でも、通常は複数のファイルとテストを更新します。開発者は必要なファイルを探し、変更を行い、テストを実行し、デバッグし、見落としたファイルを特定して、さらに更新することがあります。こうした作業は繰り返し続きます。

ここで役立つのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内でより自律的に動作します。開発者と同様に、まずプロジェクトの構造を調べ、必要なファイルを更新し、テストなどのタスクを実行して、見つかった問題を自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。Agent mode は IDE 内で動作し、すばやいフィードバックとやり取りができます。Cloud agent はチームの一員のように非同期で作業し、issue とプルリクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを見つけて、複数の変更を調整する方法。
- GitHub Copilot Agent Mode で UI とデータレイヤーにわたる新機能を実装する方法。
- Copilot Agent Mode が生成した変更とテストをレビューしてからコードベースにマージする方法。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと発行者で絞り込めるようにします。前の演習では発行者のヘルパーを追加しました。残りのデータレイヤー、UI、テストの作業を Copilot Agent Mode で完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者向けのテーマを扱うボードゲームのクラウドファンディング プラットフォームです。ゲームを一覧表示し、詳細を表示します。Astro アプリケーションはビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースに直接問い合わせます。個別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

Web サイトを実行するために、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習から `main` に戻っているはずです。
2. Codespace 内のターミナルを開きます。ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. 絞り込み作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示されたら、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。Codespace が Web サーバーをホストし、プライベート トンネルを通じてアクセスできます。

### Web サイトを確認する

サイトを起動したら、利用できる機能を確認します。

- **ホーム ページ**: タイトル、画像、説明とともにボードゲームを一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行者、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善します。まずバックログを確認しましょう。テンプレートからプロジェクトを設定したときに issue のバックログも自動作成されています。GitHub Copilot に項目を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します。Agent は自律的に計画を立て、複数のファイルを変更し、ターミナル コマンドとツールを実行できます。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。提案されるコードに一貫性を持たせて、作業しやすくすることを意図しています。ただし、大規模言語モデル (LLM) は確率的に動作するため、例と異なる提案が出る場合があります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使うことがありますが、タスクは完了できるはずです。

3. 次のプロンプトを送信し、GitHub リポジトリの issue を Copilot に表示してもらいます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot が利用者にとって役立つ順に issue を優先順位付けしたことを確認します。

## 命令ファイルを確認する

コードの生成を始める前に、Copilot にコンテキストを与える命令ファイルを確認します。Web サイトの機能追加に取り組む方法が記載された [ユーザー インターフェイス (UI)][ui-instructions] ファイルを使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能を追加する際の全体的なガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネントの設計、テスト可能性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などのファイルごとの命令へのリンク。

> [!TIP]
> 命令ファイルから、ほかの命令ファイルやプロジェクト内のファイルを参照できます。パスは命令ファイルの場所からの相対パスです。命令を再利用しやすい小さな単位に分けたり、例やテンプレートを参照したりできます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## 絞り込み機能を実装する

絞り込みを完成するには、少なくとも次の 3 つを更新します。

- データレイヤー (`src/lib/`) に残りの絞り込みロジックを追加または調整します。
- 絞り込みの動作をテストするテストを追加または更新します。
- ゲーム一覧ページに絞り込み UI を追加します。

さらに、コードをマージする前にテストが成功することを確認します。Copilot Agent Mode にこれらの作業を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して、命令ファイルを追加します。

   ![UI 命令ファイルを選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、Copilot に次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関係するファイルを探す様子を確認します。データレイヤーのヘルパー、UI、テストの位置を特定して変更し、テストを実行します。

   ![プロジェクト ファイルを確認する Copilot の画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調べ、ファイルを変更し、テストを実行します。タスクとコードベースの複雑さによっては、数分かかることがあります。処理中にコード エディターで **Keep** と **Undo** が表示される場合があります。Copilot の処理が終わると、すべての変更に対して **Keep** または **Undo** を選べるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![テストの実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はタスクを完了し、エラーがないと判断するまでコード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに機能を追加しました。この演習では、次の方法を学びました。

- GitHub Copilot Agent Mode で UI とデータレイヤーにわたる機能を実装する。
- プロジェクトを調べ、関連ファイルを特定して複数の変更を調整する。
- 生成されたコードとテストをレビューしてから、コードベースにマージする。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習 - ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだ方法を使って、Copilot にページネーションを実装してもらいましょう。次の点を検討してください。

- 既存の命令ファイルを使うなど、既存のベスト プラクティスに従います。
- ページサイズを利用者が選択できるようにするか、固定にするかを決めます。
- 希望する実装に必要なガイダンスが Copilot に伝わるよう、プロンプトを作成します。
- Copilot に変更を依頼してコンテキストを伝えるなど、反復が必要な場合があります。これは Copilot と作業するときの通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
