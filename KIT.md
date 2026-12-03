# 記事の部品一式（dojo-article-kit）

検索で見つけてもらう記事を、**1つの型と1つの決まり**で書くための部品です。
SAA DOJO「バイブコーディング講座」第3回で使います。テンプレート（dojo-vibe-starter）から作ったサイトに入れる前提です。

| 部品 | 置き場所 | 何をするか | ハーネスの層 |
|---|---|---|---|
| 記事の決まり | `docs/article-rules.md` | 題の字数・最初の段落で答える・根拠は自分の経験だけ・強調の使い方、などを毎回読ませる。書いたあとに通す手順（検査 → 別の目の点検 → 検索した人になりきった採点）もここにある | 読ませる |
| 記事のページの型 | `app/articles/`・`app/sitemap.ts` | 1件のデータから、結論の囲み・この記事でわかること・番号つきの目次と見出し・蛍光ペンと下線の強調・ポイントの囲み・表・よくある質問・ボタンのそろったページを作る。記事の一覧と Google 用の目次（/sitemap.xml）も | 型にはめる |
| 検査 | `scripts/check-articles.mjs` | 数えられる決まり（題・説明文・見出し・表・よくある質問・ボタン・字数・強調の数）を全部の記事で数え、外れたら理由を出す | 確かめる |
| /article | `.claude/commands/article.md` | 「/article キーワード」の1語で、同じ型・同じ決まり・同じ点検を通って次の1本を書く | 繰り返す |

記事のページの並び・強調・囲みは、全部のサイトで同じです。色と余白は、そのサイトの `app/globals.css` の変数から取るので、サイトの見た目にそろいます。

---

## 入れ方（Claude Code 向け）

### 1. 部品を取ってきて置く

`BASE` は、この KIT.md のアドレスの `KIT.md` を `files` に置き換えたものです（ふつうは下のとおり）。

```bash
BASE=https://raw.githubusercontent.com/ryotatera/dojo-article-kit/main/files
mkdir -p docs scripts .claude/commands "app/articles/[slug]"
curl -fsSL "$BASE/docs/article-rules.md"               -o docs/article-rules.md
curl -fsSL "$BASE/scripts/check-articles.mjs"          -o scripts/check-articles.mjs
curl -fsSL "$BASE/.claude/commands/article.md"         -o .claude/commands/article.md
curl -fsSL "$BASE/app/articles/data.ts"                -o app/articles/data.ts
curl -fsSL "$BASE/app/articles/rich-text.tsx"          -o app/articles/rich-text.tsx
curl -fsSL "$BASE/app/articles/articles.css"           -o app/articles/articles.css
curl -fsSL "$BASE/app/articles/page.tsx"               -o app/articles/page.tsx
curl -fsSL "$BASE/app/articles/%5Bslug%5D/page.tsx"    -o "app/articles/[slug]/page.tsx"
curl -fsSL "$BASE/app/sitemap.ts"                      -o app/sitemap.ts
```

- 同じ名前のファイルが既にあれば、上書きせずに違いを見せて聞く
- `.claude/` に書くときに許可を求められたら、何を書くのか（`/article` の手順書）を伝えて、許可を待つ
- 取ってきたファイルは、2・3 で決めたところ以外は書き換えない（並び・強調・囲み・検査は、全員で同じにするため）

### 2. 「（入れるときに埋める）」を埋める

`docs/article-rules.md` の2章と3章に4か所、`app/articles/data.ts` に1か所あります。全部を書き換え、`<!-- 入れるときに埋める … -->` の注釈の行は消します。

| 場所 | 何を書くか | どこから取るか |
|---|---|---|
| 記事の決まり 2章「私の経験」 | 会話で受け取った「私の経験」を1行で。言い換えない・足さない | 会話（頼んだ文のいちばん下） |
| 記事の決まり 2章「サイトにあること」 | 画面に出ていること・できることの箇条書きと、「書いてはいけない（画面に無い）」ことの箇条書き | `app/page.tsx`（と、そこから読んでいる部品）を読む。推測で足さない |
| 記事の決まり 3章「お客さんが使う言葉」 | 使う言葉を読点「、」区切りで | `CLAUDE.md` の「使う言葉」。無ければ会話の戦略メモの言葉 |
| 記事の決まり 3章「使わない言葉」 | 使わない言葉を読点「、」区切りで（検査がこの行を読む） | `CLAUDE.md` の「使わない言葉」 |
| `app/articles/data.ts` の `__SITE_URL__` | 公開しているアドレス（`https://` から。最後の `/` は付けない） | 会話（「公開しているアドレス」） |

### 3. 記事の色を、サイトにそろえる

`app/articles/articles.css` は、`app/globals.css` の変数だけを使います（色や px を直に書いていません）。

1. `app/globals.css` に、次の変数があるかを確かめる: `--text` `--text-sub` `--border` `--surface` `--surface-2` `--accent` `--accent-hover` `--accent-weak` `--on-accent` `--warn` `--warn-weak` `--s1`〜`--s12` `--t-xs` `--t-sm` `--radius` `--radius-sm`
2. 無い変数があれば、`articles.css` のいちばん上の「記事で使う色」の行だけを、サイトにある近い変数に書き換える。`DESIGN.md` があれば、その色の決まりに合う変数を選ぶ
3. `articles.css` のほかの行と、記事のページ（`page.tsx`）の並びは変えない

### 4. CLAUDE.md のいちばん最後に、章「記事の決まり」を足す

```markdown
## 記事の決まり

- 記事は `data/articles.json` の1件から、`app/articles`（記事の部品一式から入れた型）で1ページになる。トップページの決まり（ルーティングを増やさない・ボタンや営業文を作らない など）は、トップページだけの決まりで、記事には当てはまらない
- 記事を書くときは `docs/article-rules.md` に従う。強調（==蛍光ペン==・__下線__・**太字**）は4章の数と使い方を守る。ボタンは記事の最後に1つだけ
- 記事の見た目を変えたいときは、`app/articles/articles.css` のいちばん上の色の行だけを変える。記事ごとに見た目を変えない
- 2本目からは「/article キーワード」で書く
```

章の番号は、CLAUDE.md のほかの章に合わせて付けてよい。ほかの章は変えない。

### 5. 入ったかを確かめる

`node scripts/check-articles.mjs` を動かす。まだ記事が無ければ「まだ記事がありません」と出るのが正しい（記事が無いうちは、記事のページは組み上がらない。1本目を `data/articles.json` に入れてから `npm run build` で確かめる）。

最後に、次の表を出す。全部 OK なら入っています。

| # | 確かめること | 結果 |
|---|---|---|
| 1 | `docs/article-rules.md` がある | OK / NG |
| 2 | `docs/article-rules.md` に「（入れるときに埋める）」が、`app/articles/data.ts` に `"__SITE_URL__"` が残っていない | OK / NG |
| 3 | `scripts/check-articles.mjs` が動く | OK / NG |
| 4 | `.claude/commands/article.md` がある | OK / NG |
| 5 | `app/articles/` に5つ（`data.ts` `rich-text.tsx` `articles.css` `page.tsx` `[slug]/page.tsx`）と `app/sitemap.ts` がある | OK / NG |
| 6 | `app/globals.css` に、`articles.css` が使う変数が全部ある（無かったものは、色の行を書き換えた） | OK / NG |
| 7 | CLAUDE.md の最後に章「記事の決まり」がある | OK / NG |
