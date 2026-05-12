# App Portfolio

自作Webアプリへのリンクをまとめたポートフォリオサイトです。

## 公開サイト

> https://portfolio-9xc.pages.dev/

---

## 掲載アプリ

### 集中タイマー × BGM
タイマーをスタートすると、設定時間に合った作業用BGMをYouTubeから自動検索・再生するWebアプリ。  
ローファイ・チル・自然音など6カテゴリから選択でき、タイマー終了と同時にBGMも自動停止します。

- **技術**: SvelteKit / YouTube Data API v3 / YouTube IFrame Player API / Vercel
- **URL**: https://timer-automusic-mtxxh5ks9-kaikai-kitans-projects.vercel.app

### ヤリクリ
チラシの特売品と冷蔵庫の在庫を入力するだけで、その日いちばん安く作れるレシピをAIが提案するスマホ向けWebアプリ。  
ユーザー登録不要・端末ローカル保存で完結します。

- **技術**: Vite / Tailwind CSS / Claude API (Haiku) / Vercel
- **URL**: https://yarikuri-amber.vercel.app/

---

## ファイル構成

```
app-homepage/
├── index.html   # メインページ
└── style.css    # スタイル
```

## デプロイ

フレームワーク不要の静的サイトです。GitHubにプッシュ後、Vercelでインポートするだけでデプロイできます（ビルド設定不要）。
