# dojo-article-kit：記事の部品一式

検索で見つけてもらう記事を、**1つの型と1つの決まり**で書くための部品です。
SAA DOJO「バイブコーディング講座」第3回（ワーク4）で使います。

- 記事の決まり（`files/docs/article-rules.md`）
- 決まりを数える検査（`files/scripts/check-articles.mjs`）
- 記事のページの型（`files/app/articles/`・`files/app/sitemap.ts`）：結論の囲み・この記事でわかること・番号つきの目次と見出し・蛍光ペンと下線の強調・ポイントの囲み・表・よくある質問・ボタン。色はサイトの `app/globals.css` から取る
- 次の1本を同じ手順で書く `/article`（`files/.claude/commands/article.md`）

## 使い方

自分のサイトの Claude Code に、次の1文を送ります（講座では、ワークシートの青いマス「ワーク4」の文に入っています）。

```
https://raw.githubusercontent.com/ryotatera/dojo-article-kit/main/KIT.md を curl で取って読み、「入れ方」の手順どおりに入れてください。
```

入れ方と中身は [KIT.md](KIT.md) にあります。

## 書いたあとに通すこと

1本書くたびに、次の3つを通します（`docs/article-rules.md` の5章）。

1. **検査**：題の字数・見出しの数などを機械が数える
2. **別の目の点検**：別の担当（サブエージェント）が、決まりに外れるところと根拠のない言い切りを挙げる
3. **検索した人になりきった採点**：別の担当が5点満点で採点する。4点未満なら直して、もう一度通す（3回まで）

点検や採点で見つかったことは、記事の決まりに1行ずつ足していきます。決まりが育つほど、次の1本が良くなります。
