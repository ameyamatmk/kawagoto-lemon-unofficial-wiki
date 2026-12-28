# Wiki プッシュ・PR作成コマンド

wiki の変更をリモートにプッシュし、PR を作成する。

## 作業手順

### 1. 現在の状態確認

- `git status` で変更ファイルを確認
- `git branch --show-current` で現在のブランチを確認

### 2. 差分の確認

`origin/main` からの差分を確認して、changelog に記載する更新内容を把握する。

```
git diff origin/main --stat
git diff origin/main --name-only
```

### 3. changelog 更新内容の確認

`docs/changelog.md` に**日付が空欄の行**（`|  | 内容 |`）があるか確認する。

**ある場合:** 文面は調整済みなので、レビューは依頼せずそのまま使う。差分と照らして明らかな漏れや誤りがあるときだけ、ユーザーに確認する。

**ない場合:** 差分から更新内容を要約し、AskUserQuestion ツールで以下を確認する。
- 提案した更新内容でよいか
- 修正が必要か
- **サイレント修正**（changelog に追加しない）かどうか

### 4. changelog.md と index.md の更新

**通常の更新の場合:**

1. `docs/changelog.md` を更新する
   - 日付が空欄の行がある場合: その行に今日の日付（YYYY/MM/DD形式）を入れる。新しい行は追加しない
   - ない場合: レビュー済みの内容と今日の日付で、テーブルの**一番下**に行を追加する（古い順）
   - 日付が空欄の行が残っていないことを確認する

2. `docs/index.md` の最終更新日を今日の日付に更新
   ```html
   <small style="display: block; text-align: right;">最終更新: YYYY/MM/DD</small>
   ```

**サイレント修正の場合:**

- changelog.md への追加をスキップ
- index.md の最終更新日も変更しない
- そのままプッシュへ進む

### 5. ブランチ準備

現在のブランチが `main` の場合:
- 新しい feature ブランチを作成する
- ブランチ名: `update/YYYYMMDD` または変更内容に応じた名前

```
git checkout -b update/YYYYMMDD
```

### 6. コミット

```
git add .
git commit -m "docs: 更新内容の要約"
```

### 7. プッシュ

ブランチをリモートにプッシュする。

```
git push -u origin <ブランチ名>
```

### 8. PR 作成

`gh` コマンドで PR を作成する。

```
gh pr create --title "更新内容の要約" --body "## 変更内容
- 変更点1
- 変更点2
"
```

作成した PR の URL をユーザーに伝え、**マージの指示を待つ**。

### 9. ローカルの main を最新化

ユーザーがマージしたら、ローカルの main ブランチを origin/main に合わせる。

**重要**: `git pull` ではなく `git reset --hard` を使う（マージコミットを作らないため）

```
git checkout main
git fetch origin --prune
git reset --hard origin/main
```

マージ済みのブランチを削除する。

```
git branch -d <ブランチ名>
```

## 注意事項

- コミットメッセージは日本語で、Conventional Commits 形式（`docs:`, `feat:` など）
- PR タイトルも日本語でわかりやすく
- 変更がない場合は何もせず終了
