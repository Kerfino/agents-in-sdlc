---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。作業の方法や Copilot が知っておくべき背景情報がある場合、そのコンテキストにアクセスできるようにします。[命令ファイル][instruction-files]を使うと、コード生成の指針を Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスで対象を限定した命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメントの規約が Copilot に伝わる方法を確認します。
- `src/lib/publishers.ts` に、絞り込み機能で使う最初のデータ処理を現在の命令で生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する規約を追加します。
- 同じプロンプトを再度実行し、生成コードが新しい規約に従うことを確認します。
- 命令と絞り込み機能の基盤を `main` にコミットし、次の演習で Copilot が使えるようにします。

> [!CAUTION]
> 生成コードが指定した規約の一部に従わない場合があります。Copilot は確率的に動作します。この演習では、出力が文字単位で一致するかではなく、命令を更新した後の動作の傾向を確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データレイヤーでは常にユニット テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- コードのドキュメントには TSDoc コメントを使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

命令ファイルを使って、Copilot がこれらの開発手法に沿って作業できるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝え、適切なコード候補を提案できるようにします。リポジトリ全体、または特定のファイルの種類やタスクに対して、規約、ライブラリ、コメントの書き方などを設定できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリのすべてのリクエストで Copilot に送信されます。技術スタック、プロジェクトの概要、共通のガイダンスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に適用する命令です。TypeScript などの言語や、UI コンポーネントやユニット テストを作成する作業に対してガイダンスを追加できます。

> [!NOTE]
> IDE で命令ファイルが使われるのは Copilot Chat のコード生成です。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの形式の命令ファイルにも対応しています。

### 命令ファイルを管理するためのベスト プラクティス

サンプル プロジェクトには、代表的な命令ファイルの構成例が含まれています。基本的には、次のように使います。

- `copilot-instructions.md` には、作成するもの、プロジェクトの構造、全体に適用するコーディング規約など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データレイヤーなど、ファイルの種類や特定のタスクに関する命令を記載します。
- 自然な言葉で、わかりやすい例を使ってガイダンスを説明します。

命令ファイルや AI の使い方に唯一の正解はありません。プロジェクトに合う方法は試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、用途を広くカバーする命令ファイルを用意すると便利です。プロジェクトの例には、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に命令ファイルを生成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、利用する環境によって方法が異なります。必要な場合は、各レッスンで手順を説明します。
>
> テンプレートや出発点を探す場合は、命令ファイル、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令を確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルが用意されています。エディターまたは GitHub の Web UI で確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明や、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob です。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象になります。
5. このプロジェクトでユニット テストを作成するときの命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルやプロジェクト内のファイルへのリンクがあります。大きな命令を再利用可能な小さなファイルに分け、既存の例を参照できます。パスはリポジトリのルートではなく命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約がありますが、コード内のドキュメントに関する規則はまだありません。次に、TSDoc コメントとファイル先頭のコメントを追加する規則を設定します。

## 変更用のブランチを作成する

まず、変更用のブランチを作成します。

1. 前の演習から Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 次のコマンドを実行し、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム命令の効果を確認するために、現在の命令ファイルを使って最初のプロンプトを送信します。後で命令を更新し、同じプロンプトをもう一度送信して違いを見ます。

1. 前の演習のエディター タブをすべて閉じ、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に伝えます。
3. Chat ビューのエージェント ドロップダウンから **Agent** を選び、ファイルを編集できるようにします。

   ![Chat ビューでエージェントを選択する画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、ヘルパー ファイルとテストを更新します。
6. 提案されたヘルパーが、最初の引数として `db` クライアントを受け取り、型付きの発行者の配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に沿っています。
7. 提案されたコードに TSDoc コメントとファイル先頭のコメントがないことを確認します。

> [!CAUTION]
> 確率的な動作のため、命令がなくても Copilot がコメントを追加することがあります。その場合も問題ありません。ここでは命令更新後に規約への一貫性が高まることを確認します。

## リポジトリ全体に適用する規約を追加する

`.github/copilot-instructions.md` にプロジェクト全体の情報を追加し、コード提案を改善します。

1. `.github/copilot-instructions.md` を開き直します。
2. **Code formatting requirements** セクションを見つけます。およそ 27 行目にあります。コーディング規約の説明はありますが、コード内のドキュメントに関する規則はありません。
3. 既存の規約の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルはリポジトリ全体向けの `.github/copilot-instructions.md` にも、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` にも配置できます。今回追加したドキュメント規約のようなプロジェクト共通の規則には、リポジトリ レベルのファイルを使います。

## 同じプロンプトを再度実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` をもう一度開き、Copilot に対象ファイルを伝えます。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. ファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト規約を Copilot に伝え、次の演習の基礎となるコードに適用できました。

## 命令をコミットしてブランチをプッシュする

命令ファイルもほかのアセットと同じようにソース管理で扱います。変更をコミットし、ブランチをリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. ターミナルで変更を確認します。

   ```bash
   git status
   ```

3. 命令の更新とヘルパーの基盤として Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示されたら、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント規約の issue に関連付けてプルリクエストを作成します。手動で行う代わりに、すでにプロジェクトに接続されている GitHub ツールを使って Copilot に依頼します。issue を探し、issue をクローズする PR を作成し、マージします。

> [!NOTE]
> この演習では、初めて Copilot に GitHub 上の操作を依頼します。プロジェクトのテンプレートでは GitHub ツールがすでにワークスペースに設定されているため、追加のセットアップは必要ありません。Copilot がツールを初めて使うときに、VS Code から GitHub へのサインインを求められることがあります。画面の指示に従ってください。後の演習で、この接続に使われる Model Context Protocol について説明します。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選ばれていることを確認します。
3. 命令ファイルの更新と発行者ヘルパーの基盤を説明する PR を現在のブランチから作成するよう、Copilot に依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. Copilot が GitHub 操作の実行を許可するよう求めたら、コマンドを確認して適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR をマージし、ローカル ブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作やシェル コマンドの実行を許可するよう求めたら、コマンドを確認して適切な場合に **Allow** を選択します。

GitHub Copilot のサポートを使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が命令ファイルからコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の命令でコード生成のプロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加しました。
- 同じプロンプトを再度実行し、生成コードが新しい規約に従うことを確認しました。
- 命令とヘルパーの基盤を `main` にコミットし、次の演習で使えるようにしました。

次は [agent mode][next-lesson] を使い、Copilot にコードベース全体に及ぶ新機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタム命令][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
