# 記事の部品一式（dojo-article-kit）

検索で見つけてもらう記事を、**1つの型と1つの決まり**で書くための部品です。
SAA DOJO「バイブコーディング講座」第3回で使います。テンプレート（dojo-vibe-starter）から作ったサイトに入れる前提です。

| 部品 | 置き場所 | 何をするか | ハーネスの層 |
|---|---|---|---|
| 記事の決まり | `docs/article-rules.md` | 題の字数・最初の段落で答える・根拠は自分の経験だけ、などを毎回読ませる。書いたあとに通す手順（検査 → 別の目の点検 → 検索した人になりきった採点）もここにある | 読ませる |
| 検査 | `scripts/check-articles.mjs` | 数えられる決まり（題・説明文・見出し・表・よくある質問・ボタン・字数）を全部の記事で数え、外れたら理由を出す | 確かめる |
| /article | `.claude/commands/article.md` | 「/article キーワード」の1語で、同じ型・同じ決まり・同じ点検を通って次の1本を書く | 繰り返す |

記事のページ（`app/articles`）は、サイトごとに見た目が違うので、この一式には入れていません。`docs/article-rules.md` の4章の形に合わせて、そのサイトの見た目で作ります。

---

## 入れ方（Claude Code 向け）

### 1. 3つのファイルを取ってきて置く

```bash
BASE=https://raw.githubusercontent.com/ryotatera/dojo-article-kit/main/files
mkdir -p docs scripts .claude/commands
curl -fsSL "$BASE/docs/article-rules.md"         -o docs/article-rules.md
curl -fsSL "$BASE/scripts/check-articles.mjs"    -o scripts/check-articles.mjs
curl -fsSL "$BASE/.claude/commands/article.md"   -o .claude/commands/article.md
```

- 同じ名前のファイルが既にあれば、上書きせずに違いを見せて聞く
- `.claude/` に書くときに許可を求められたら、何を書くのか（`/article` の手順書）を伝えて、許可を待つ

### 2. 記事の決まりの「（入れるときに埋める）」を埋める

`docs/article-rules.md` の2章と3章に、「（入れるときに埋める）」が4か所あります。全部を書き換え、`<!-- 入れるときに埋める … -->` の注釈の行は消します。

| 場所 | 何を書くか | どこから取るか |
|---|---|---|
| 2章「私の経験」 | 会話で受け取った「私の経験」を1行で。言い換えない・足さない | 会話（頼んだ文のいちばん下） |
| 2章「サイトにあること」 | 画面に出ていること・できることの箇条書きと、「書いてはいけない（画面に無い）」ことの箇条書き | `app/page.tsx`（と、そこから読んでいる部品）を読む。推測で足さない |
| 3章「お客さんが使う言葉」 | 使う言葉を読点「、」区切りで | `CLAUDE.md` の「使う言葉」。無ければ会話の戦略メモの言葉 |
| 3章「使わない言葉」 | 使わない言葉を読点「、」区切りで（検査がこの行を読む） | `CLAUDE.md` の「使わない言葉」 |

### 3. CLAUDE.md のいちばん最後に、章「記事の決まり」を足す

```markdown
## 記事の決まり

- 記事は `app/articles` に、`data/articles.json` の1件から1ページを作る。トップページの決まり（ルーティングを増やさない・ボタンや営業文を作らない など）は、トップページだけの決まりで、記事には当てはまらない
- 記事を書くときは `docs/article-rules.md` に従う。ボタンは記事の最後に1つだけ
- 2本目からは「/article キーワード」で書く
```

章の番号は、CLAUDE.md のほかの章に合わせて付けてよい。ほかの章は変えない。

### 4. 入ったかを確かめる

`node scripts/check-articles.mjs` を動かす。まだ記事が無ければ「まだ記事がありません」と出るのが正しい。

最後に、次の表を出す。全部 OK なら入っています。

| # | 確かめること | 結果 |
|---|---|---|
| 1 | `docs/article-rules.md` がある | OK / NG |
| 2 | `docs/article-rules.md` に「（入れるときに埋める）」が残っていない | OK / NG |
| 3 | `scripts/check-articles.mjs` が動く | OK / NG |
| 4 | `.claude/commands/article.md` がある | OK / NG |
| 5 | CLAUDE.md の最後に章「記事の決まり」がある | OK / NG |
