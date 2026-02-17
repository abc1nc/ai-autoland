# Autoland

バイブコーディングでPR作成後の修正・マージワークフローを自動化するCLIツール

## 概要

Autolandは、プルリクエストのレビュー後ワークフローを完全自動化します。CodeRabbitやClaude Code ReviewなどのAIレビューツールをCIに組み込んでおくと、レビュー完了後に指摘内容を自動で修正し、マージまで実行します。

## 主な機能

- 自動修正: CodexやClaude Codeを使用してレビュー指摘を自動修正
- 自動マージ: 修正完了後、自動的にマージを実行
- OpenなPRの自動検出と処理
- GitHub checksの完了待機
- 修正内容の自動コミット・プッシュ
- マージ可否の自動判定とマージ実行
- ループ開始/終了で任意コマンドを実行できるプロジェクトフック
- 2つの動作モード:
  - 単発モード: 1つのPRのみを処理
  - Watchモード: 継続的に新しいPRを監視・処理

## 前提条件

- CIで何らかのAIコードレビューツール（CodeRabbit、Claude Code Reviewなど）が実行されていること
- バイブコーディングでの使用を想定した設計
- `gh` (GitHub CLI)
- `claude` または `codex` コマンドが設定済みであること
- Gitリポジトリでの実行

## 注意事項

- 本ツール自体にはコードレビュー機能は含まれていません。外部のCIレビューツールと組み合わせて使用してください
- 無償公開版にはコード品質向上機能は含まれていません
- コード品質向上機能が必要な場合は、今後リリース予定の商用版をご利用ください

## インストール

```bash
pipx install autoland
```

pipxについては <https://pipx.pypa.io/latest/installation/> を参考にしてください。


## 使用方法

対象リポジトリのディレクトリで実行：

```bash
autoland
```

## リポジトリ固有の指示

対象リポジトリに `AUTOLAND.md` を配置すると、プロジェクト固有の方針（コーディング規約、注意すべきケース、必要な確認事項など）を修正依頼時にエージェントへ渡せます。レビューコンテキストと一緒に送信されます。

## プロジェクトフック

リポジトリルートに `AUTOLAND.hooks.toml` を配置すると、ループ境界で追加コマンドを実行できます。

- `hooks_enabled`: このプロジェクトでフック全体を有効/無効にする
- `event = "loop_start"`: 各処理ループ開始前に実行
- `event = "loop_end"`: 各処理ループ終了後に実行（`finally` で必ず実行）
- `on_error = "continue" | "abort"`: フック失敗時に継続するか停止するか

```toml
version = 1
hooks_enabled = true

[[hooks]]
name = "pre-loop"
event = "loop_start"
enabled = true
command = ["./scripts/pre_loop.sh"]
timeout_sec = 30
on_error = "continue"

[[hooks]]
name = "post-loop"
event = "loop_end"
enabled = true
command = ["./scripts/post_loop.sh"]
timeout_sec = 30
on_error = "continue"
```

フックコマンドには以下の環境変数が渡されます。
- `AUTOLAND_HOOK_EVENT`
- `AUTOLAND_HOOK_LOOP_INDEX`
- `AUTOLAND_HOOK_RESULT` (`started`, `pushed`, `no_change`, `merged`, `unexpected_response`, `error`)
- `AUTOLAND_HOOK_PR_NUMBER`

## 動作フロー

1. **PR検出**: 最も古いOpenなPRを選択し、対応ブランチにcheckout
2. **Checks待機**: GitHub checksの完了を待機
3. **自動修正**: AIエージェントがレビューコメントを解析し、必要な修正を実行
4. **変更プッシュ**: 修正をコミットし、処理レポートをコメント投稿
5. **再チェック**: 新しいコメントの確認と再修正
6. **マージ実行**: 問題がなければ自動マージ

```mermaid
flowchart TD
  Start(["開始"]) --> Use[["使用方法<br>対象リポジトリで実行: <code>autoland</code>"]]

  subgraph CLI["CLIツールが行う処理"]
    direction TB
    C0{"OpenなPRは存在するか"}
    C1["最も古いOpen PRを選び<br>対応ブランチに checkout"]
    C2["github checksが終わるまで待機"]
    C3["修正エージェントを起動し<br>PRコンテキストを渡す"]
    C6["エージェントが生成したレポートを<br>PRにコメント投稿"]
    C4{"エージェントがcommitを加えた？"}
    C5["push"]
    C8["PRをマージ"]
  end

  subgraph AG["コーディングエージェント"]
    direction TB
    A1["コンテキストを解析"]
    A2{"問題はあるか"}
    A3["必要な修正を実施してcommit"]
    A5["スコープ外の問題についてissueを作成<br>(--create-issueが有効な場合)"]
    A4_fix["結果レポート（修正内容の詳細）を出力"]
    A4_ok["結果レポート（問題なし）を出力"]
    A_OUT["レポート"]
  end

  Use --> C0
  C0 -- はい --> C1 --> C2
  C0 -- いいえ --> End(["終了"])

  C2 --> C3 --> A1 --> A2
  A2 -- はい --> A3 --> A5 --> A4_fix --> A_OUT
  A2 -- いいえ --> A5 --> A4_ok --> A_OUT

  A_OUT --> C6

  C6 --> C4
  C4 -- いいえ（マージ可能） --> C8 --> End
  C4 -- はい（pushするものがある） --> C5 --> C2
```

## 設計方針

- CLIは認証情報を管理せず、既存ツールを活用
- 複雑な判定はAIに委譲し、機械的な判定のみCLI側で実装
- 長時間実行のためタイムスタンプ付きログ出力
