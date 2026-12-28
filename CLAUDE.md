# 河琴れもん 非公式wiki

個人VTuber「河琴れもん」さんの活動（配信、びしょげ雑談、歌枠のセットリスト、活動履歴など）をまとめる、非公式のファンサイト。
初めて知った人が、最初から順を追って活動を理解できることを目指す。

- YouTube: https://www.youtube.com/@kawagoto_lemon
- X: https://x.com/lemonmon017
- 配信タグ: #れもすとりーむ

## 掲載ルール（厳守）

迷ったら載せずに、ユーザーに確認する。

**載せない**
- 歌詞（著作権侵害）
- 配信のスクリーンショットや切り出した映像（許可のない画像使用）
- メンバー限定の内容の詳細（有料コンテンツの価値を損なう）
- 質問や回答の全文転載
- 本人が嫌がる情報

**載せてよい**
- 配信日時、曲名、ゲームタイトルなどの事実
- 公式発表（マイルストーン、衣装など）
- YouTube へのリンク（タイムスタンプ付きも可）と、マクロによるサムネイル表示

## 編集の方針

- 並びは全ページ古い順。新しい項目は末尾に足す。例外はイラストのページ（`docs/illustrations/`）で、新しいものを上に置く
- 動画の埋め込みは、デビュー配信や記念配信など重要なものだけをトップページで使う。通常の配信はサムネイル付きリンクのテーブルにする
- 書式は、編集するページの既存の行に合わせる
- サムネイルや X の埋め込みは `main.py` のマクロを使う
- ページを追加したら `mkdocs.yml` の `nav` にも足す
- `twitter_embeds.json` は X の埋め込みのキャッシュで、ビルド時に自動で増える。手で編集せず、関連する変更と一緒にコミットする
- 改行コードは LF（`.gitattributes` で統一）

## 開発

MkDocs + Material for MkDocs。パッケージ管理は uv。

```powershell
uv sync
uv run mkdocs serve    # http://127.0.0.1:8000
uv run mkdocs build    # site/ に出力
```

- 編集後はビルドを通し、WARNING / ERROR がないことを確かめる。見た目に関わる変更は playwright MCP でも確認する
- GitHub に push すると Cloudflare Pages がビルドする。PR にはプレビューが付き、`main` へのマージで本番に公開される
- 姉妹 wiki: `E:\10_devel\10_projects\wiki-mashiro`（白玉餅ましろ 非公式wiki）。`main.py` と `scripts/check_links.py` は共通の仕組みなので、直したらもう一方にも要るか確認する

## 作業の流れ

新着の取り込みは `fetch-new-content` スキル、CI が見つけたリンク切れは `fix-broken-links` スキル、PR の作成とマージ後の片付けは `/update`（ユーザーが実行する）。
