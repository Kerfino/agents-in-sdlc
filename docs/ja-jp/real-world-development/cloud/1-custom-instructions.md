---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。作業を特定の方法で進める必要がある場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストにアクセスできるようにします。[命令ファイル][instruction-files]を使うと、Copilot に何を実装するかだけでなく、どのように実装するかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスで対象を限定した命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメントの規約が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい規約を追加します。

> [!NOTE]
> VS Code と CLI のハーネスとは異なり、この演習では命令の変更前後に同じプロンプトを実行しません。Copilot cloud agent は GitHub issue を非同期で処理するため、リアルタイムで並べて効果を示すことが難しいためです。このハーネスの後半で cloud agent が作成したプルリクエストをレビューするときに、命令ファイルの影響を確認できます。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データレイヤーでは常にユニット テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- コードのドキュメントには TSDoc コメントを使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

命令ファイルを使って、Copilot がこれらの開発手法に沿って作業できるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝え、より適切なコード候補を提案できるようにします。リポジトリ全体、または特定のファイルの種類やタスクに対して、規約、ライブラリ、コメントの書き方などを設定できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリのすべてのリクエストで Copilot に送信されます。技術スタック、プロジェクトの概要、共通のガイダンスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスクに適用する命令です。TypeScript などの言語や、UI コンポーネントやユニット テストを作成する作業に対してガイダンスを追加できます。

> [!NOTE]
> IDE で命令ファイルが使われるのは Copilot Chat のコード生成です。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用してコードを生成します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの形式の命令ファイルにも対応しています。

### 命令ファイルを管理するためのベスト プラクティス

この会話では命令ファイルを詳しく作成しませんが、サンプル プロジェクトには代表的な構成例があります。基本的には、次のように使います。

- `copilot-instructions.md` には、作成するもの、プロジェクトの構造、全体に適用する規約など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データレイヤーなど、ファイルの種類やタスクに関する命令を記載します。
- 自然な言葉で、わかりやすい例を使ってガイダンスを説明します。

命令ファイルや AI の使い方に唯一の正解はありません。プロジェクトに合う方法は試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、用途を広くカバーする命令ファイルを用意すると便利です。プロジェクトの例には、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に命令ファイルを生成してもらうこともできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境によって方法が異なります。必要な場合は、各レッスンで手順を説明します。
>
> テンプレートや出発点を探す場合は、命令ファイル、カスタム エージェント、その他のリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob です。たとえば `**/*.test.ts` に一致する TypeScript のテスト ファイルが対象になります。
5. このプロジェクトでユニット テストを作成するときの命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルや既存ファイルへのリンクがあります。大きな命令を再利用可能な小さなファイルに分け、例を参照できます。パスは命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約がありますが、コード内のドキュメントに関する規則はまだありません。次に、TSDoc コメントとファイル先頭のコメントを追加する規則を設定します。

## リポジトリ全体に適用する規約を追加する

次は、TSDoc コメントとファイル先頭のコメントを追加するプロジェクト全体の規則を設定します。後で issue を cloud agent に割り当てるときに、この命令が使われます。

1. 作業用のブランチを作成します。cloud agent は issue の対象ブランチにある命令を読み取ります。編集をコミットするため、ここではブランチを作ります。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Copilot のプロジェクト レベルの情報を記載する `.github/copilot-instructions.md` を開き直します。
3. **Code formatting requirements** セクションを見つけます。およそ 27 行目にあります。既存の規約はありますが、コード内のドキュメントについての規則はありません。
4. 規約の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体向けの `.github/copilot-instructions.md` や、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` に命令を追加できます。今回のドキュメント規約のような全体に適用する標準には、リポジトリ レベルのファイルを使います。

## 命令の変更をコミット、プッシュ、マージする

Cloud agent は issue の対象ブランチにある命令ファイルを読み取ります。次の演習で issue を割り当てると、Copilot は `main` からブランチを作成します。命令を適用するには、変更を `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で issue を割り当てると、cloud agent はこれらの命令を読み取ります。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチの作成とプルリクエストを省略して `main` にコミットしてもかまいません。ブランチを使う手順は、実際のプロジェクトに近い方法を体験できるようにしています。

## まとめと次のステップ

このプロジェクトの命令ファイルを通じて Copilot にコンテキストが伝わる仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の規約を追加しました。残りのハーネスで cloud agent が作成するプルリクエストをレビューすると、この規約が適用されていることを確認できます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の命令ファイル][instruction-files]
- [カスタム命令のベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
