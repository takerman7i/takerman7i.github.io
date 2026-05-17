# takerman7i.github.io

yusuke taniguchi のポートフォリオサイトです。GitHub Pages でホスティングしています。

## GitHub Pages 公開手順

1. このリポジトリを GitHub に push します
2. リポジトリの **Settings → Pages** を開きます
3. Source: **Deploy from a branch** を選択
4. Branch: `main` / フォルダ: `/ (root)` を選択して **Save**
5. 数分後に `https://takerman7i.github.io/` で公開されます

## アプリを追加するには

`index.html` の以下のコメントで囲まれたブロックに `<article class="app-card">` を追加します。

```html
<!-- APPS:START -->
<article class="app-card">
  <img
    class="app-card__icon"
    src="assets/icons/your-app.svg"
    alt="アプリ名 アイコン"
    width="56"
    height="56"
  >
  <div class="app-card__body">
    <h3 class="app-card__name">アプリ名</h3>
    <p class="app-card__desc">一言説明</p>
    <div class="app-card__tags">
      <span class="tag">iOS</span>
      <span class="tag">Swift</span>
    </div>
  </div>
</article>
<!-- APPS:END -->
```

アイコン画像は `assets/icons/` に配置してください（56×56px 推奨）。
`section-count` の件数（`01` など）も合わせて更新してください。

## ローカル確認

```bash
python3 -m http.server 8000
# → http://localhost:8000 で確認
```

## カラー / フォントの変更

[assets/style.css](assets/style.css) の `:root` セクションに CSS 変数として定義されています。

```css
:root {
  --ink:     #221d18;  /* 本文色 */
  --ink-2:   #4a4138;  /* 副本文色 */
  --paper:   #f4efe6;  /* 背景色（ベージュ） */
  --paper-2: #ebe4d7;  /* カード背景色 */
  --muted:   #9a8f80;  /* ラベル・補助色 */
  --accent:  #c2410c;  /* アクセント色 */
  --sans:    "Zen Kaku Gothic New", system-ui, sans-serif;
  --mono:    "JetBrains Mono", ui-monospace, monospace;
}
```
