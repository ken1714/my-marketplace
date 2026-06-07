---
name: commit
description: 保護ブランチへのコミットを阻止しながら、prefix 付きコミットを安全に実行する
argument-hint: "[コミットメッセージ]"
allowed-tools: [Bash]
disable-model-invocation: true
---

# 安全なコミット

## 手順

### 1. ブランチ確認

`git branch --show-current` を実行する。

**保護対象ブランチ**（大文字小文字問わず）: `main`, `master`, `develop`, `trunk`, `production`

該当する場合は**即座に停止**し、作業用ブランチの作成を提案する。例:

```sh
git checkout -b feat/作業内容を表す名前
```

### 2. ステージ済み変更の確認

`git status --short` を実行し、ステージ済みの変更がなければ `git add` を提案してから次へ進む。

### 3. Prefix の決定

`prefix` スキルを適用する。ステージ済み差分とリポジトリの既存コミットスタイルをもとに prefix を決定する。

### 4. コミットメッセージの作成

引数 `$ARGUMENTS` が指定されていればそれをメッセージ本文として使う。なければ差分から生成する。

形式: `[prefix] <説明>` （件名72文字以内、リポジトリと同じ言語で）

コミット前にユーザーへメッセージを確認する。

### 5. コミット実行

```bash
git commit -m "[prefix] 説明"
```

コミット後、ハッシュと件名を報告する。
