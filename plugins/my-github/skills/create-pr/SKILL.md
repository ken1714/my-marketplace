---
name: create-pr
description: リポジトリの PR テンプレートを自動検出し、gh CLI で PR を作成する
argument-hint: "[PRタイトル]"
allowed-tools: [Bash, Read]
disable-model-invocation: true
---

# GitHub プルリクエスト作成

## 手順

### 1. ブランチ確認

`git branch --show-current` を実行する。

`main`、`master`、`develop`、`trunk`、`production` の場合は**停止**し、作業用ブランチからの実行を促す。

### 2. ブランチ情報の収集

```bash
git log $(git merge-base HEAD main)..HEAD --oneline
git diff $(git merge-base HEAD main)..HEAD --stat
```

（`main` がなければ `master` で代替）このブランチの変更内容を把握する。

### 3. PR テンプレートの検索

以下の優先順位で探す:

1. `.github/PULL_REQUEST_TEMPLATE.md`
2. `.github/pull_request_template.md`
3. `PULL_REQUEST_TEMPLATE.md`
4. `.github/PULL_REQUEST_TEMPLATE/` 配下（複数ある場合はユーザーに選択させる）

見つかったファイルを `Read` ツールで読み込む。

### 4. テンプレートへの記入

コミット履歴と差分をもとに各セクションを埋める。テンプレートと同じ言語で記載する。チェックボックス項目は `[ ]` のまま残す。テンプレートが見つからない場合は「概要・変更内容・動作確認」の最小構成で生成する。

### 5. PR タイトルの決定

引数 `$ARGUMENTS` が指定されていればそれをタイトルとして使う。なければブランチの目的を表す簡潔なタイトルをリポジトリのコミットスタイルに合わせて生成する（72文字以内）。

### 6. PR の作成

```bash
gh pr create --title "<タイトル>" --body "$(cat <<'EOF'
<記入済みテンプレート>
EOF
)"
```

作成後、PR の URL を報告する。
