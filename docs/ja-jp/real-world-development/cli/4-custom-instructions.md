---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメントの規約を追加して、絞り込み機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。作業を特定の方法で進める必要がある場合、そのガイダンスを Copilot が利用できるようにします。[命令ファイル][instruction-files]には、作成するコードだけでなく、その構成方法も記述できます。絞り込み機能を実装したので、Copilot が参照した命令を確認し、ドキュメントの規約を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの命令とパスで対象を限定した命令ファイルがエージェントに読み込まれる方法を確認します。
- コーディング規約を守るために命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のようなものです。

- コメントには、コードを言い換えるのではなく、意図と自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数では、`db` 引数を注入する場合はそれも含め、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を説明し、関連コードが変更されたときにはコメントも最新の状態にします。
- 既存の書式設定と lint のガイダンスを維持します。

命令ファイルを使って、Copilot がこれらの開発手法に沿って作業できるようにします。

## 命令ファイル

カスタム命令を使うと、コーディング スタイルや要件を Copilot に伝え、適切なコード候補を提案できるようにします。リポジトリ全体、または特定のファイルの種類やタスクに対して命令を作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリのすべてのリクエストで Copilot に送信される単一の命令ファイルです。技術スタック、プロジェクトの概要、共通のガイダンスなど、ほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスクに対するガイダンスを記載します。

> [!NOTE]
> ほかの命令形式と対応状況は、環境によって異なります。特定の形式を使う前に、[カスタム命令の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令を確認する

演習を始めるために、スターター プロジェクトには命令ファイルがいくつか用意されています。変更前に、それらを確認して影響を把握しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで `.github/copilot-instructions.md` を開きます。ターミナルではなくエディターで開いてください。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この命令は、リポジトリ内で Copilot を使うすべての操作に適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの命令ファイルや既存のプロジェクト ファイルへのリンクを確認します。命令を小さく再利用可能なファイルに分け、既存の例を参照できます。

## チームのガイダンスに合わせて命令を更新する

既存のファイルはよい出発点ですが、新しく生成される TypeScript に TSDoc コメントを追加するよう、`.github/copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクションを探します。およそ 35 行目にあります。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。更新した命令を適用するため、機能のコンテキストを保ったまま絞り込みの会話を終了し、再開します。

1. 絞り込みの会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリの `game-filters-cli` ブランチから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択画面が表示されたら、絞り込みの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## 命令をコミットしてブランチをプッシュする

命令ファイルもほかのアセットと同様に、ソース管理で管理します。変更をコミットしてブランチをリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナル ウィンドウを開きます。
2. ターミナルで命令の更新とヘルパーの変更を確認し、コミットしてブランチをプッシュします。以降の手順では、続きの作業で同じブランチを使います。

## まとめと次のステップ

Copilot が命令ファイルからコンテキストを取得する仕組みを確認し、新しい規約を追加して機能に適用しました。このレッスンでは、次のことを行いました。

- リポジトリの命令とパスで対象を限定した命令を確認しました。
- 命令ファイルを更新しました。
- 更新したガイダンスを絞り込み機能に適用しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行できるようにします。

## リソース

- [Copilot CLI 用のカスタム命令を追加する][instruction-files]
- [カスタム命令の対応状況][custom-instructions-support]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
