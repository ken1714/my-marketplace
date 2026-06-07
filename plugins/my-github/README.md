# my-github

Claude Code 向け GitHub ワークフロー自動化プラグイン。

コミットメッセージの prefix 決定・安全なコミット・PR 作成の3スキルを提供します。

## スキル一覧

| スキル | トリガー例 | 概要 |
|--------|-----------|------|
| `prefix` | 「コミットprefixを決めて」 | ステージ済み変更を分析してコミット prefix を提案 |
| `commit` | 「コミットして」 | 保護ブランチへのコミットを阻止し、安全にコミット実行 |
| `create-pr` | 「PRを作って」 | リポジトリの PR テンプレートを読み込み `gh` CLI で PR 作成 |

## 必要条件

- `gh` CLI がインストール済み・認証済みであること（`gh auth login`）
- GitHub にリモートが設定された Git リポジトリ

## インストール

### Claude Code

```sh
/plugin install my-github@ken1714/my-marketplace
```

### Codex

```sh
codex plugin marketplace add .agents/plugins
```

## 各スキルの詳細

### prefix

リポジトリの `git log` からコミットスタイル（`[feat]`、`fix:` など）を検出し、ステージ済みの差分に合った prefix を提案します。

### commit

安全なコミットフロー:

1. 保護ブランチ（`main`、`master`、`develop`、`trunk`、`production`）ではコミットを停止
2. ステージ済み変更がなければ、ステージするファイルを確認
3. `prefix` スキルでコミットメッセージを提案
4. 確認後に `git commit` を実行

### create-pr

1. `.github/PULL_REQUEST_TEMPLATE.md`（または同等のファイル）を自動検出
2. ブランチのコミット履歴をもとに各セクションを記入
3. `gh pr create` を実行して PR の URL を返す

## ライセンス

MIT
