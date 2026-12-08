---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の数回の演習では、ユーザー エクスペリエンスを改善し、機能を追加する 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクの状態を監視することも重要です。

[GitHub.com の agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。この mission control では、オープンなプルリクエスト (PR) があるエージェント タスクを確認できます。エージェントが行った操作を調べ、進行中のセッションに方向付けを行えます。

このレッスンでは、次のことを行います。

- agents ページを確認し、cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を更新しているため、同じタイミングで実装するのが適切です。ハイ コントラスト モードに加えてライト モードも追加するよう、エージェントに指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインの両方に表示されるタスクの一覧を確認します。次のようなタスクが含まれます。
   - コードベースのドキュメントの更新。
   - ゲーム変更用 API の生成。
   - Web サイトへのハイ コントラスト モードの追加。
3. 実行中のタスクを選択し、Copilot が実行した手順を確認します。コードのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクの完了に向けた各種操作などがあります。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認し、進行状況を監視できます。

## Cloud agent に追加の指示を出す

実行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

    ![Mission control にあるアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェントの作業中にセッションへ指示するダイアログを示す agents ページ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加することを確認します。

## Copilot に作業を続けてもらう

更新されたタスクに Copilot が取り組みます。メッセージを送信した時点で実行中だった手順を完了した後、新しい依頼が作業に加えられます。

この作業にも数分かかります。休憩して、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して方向付ける中心的な場所である、Copilot agents ページを確認しました。アクティブなタスクと完了済みタスクを追跡し、作業をレビューして、進行中のタスクに追加の指示を送ることができます。

このレッスンでは、次のことを学びました。

- mission control と agents ページで cloud agent のタスクを監視する。
- 進行中のセッションに追加の機能を依頼する。

Copilot がアクセシビリティ機能に取り組んでいる間に、[Copilot のプルリクエストを反復的に改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復的に改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
