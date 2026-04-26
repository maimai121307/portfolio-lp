# LP制作ポートフォリオ

副業で行う**ランディングページ制作**の営業材料／ポートフォリオサイト。
3業種（美容・飲食・AI系SaaS）の想定シナリオで、商談の場でそのまま見せられるサンプルLPを揃えています。

## 制作ポートフォリオ一覧

| 業種 | プロジェクト | コンセプト | 想定ターゲット |
| --- | --- | --- | --- |
| 美容 | [`projects/beauty-lp/`](projects/beauty-lp/index.html) | Luce Beauty Salon｜30代向けフェイシャル専門エステ | 30代女性／美容意識の高い層 |
| 飲食 | [`projects/restaurant-lp/`](projects/restaurant-lp/index.html) | 煌-kirameki-｜炭火と旬の隠れ家ダイニング | 30〜50代／記念日利用 |
| AI系SaaS | [`projects/ai-saas-lp/`](projects/ai-saas-lp/index.html) | Minutely｜AI議事録自動化SaaS | 中堅企業の経営企画・営業企画 |

## 技術スタック

- **HTML / Vanilla JS**（ビルドツール不要・単一HTMLファイルで完結）
- **Tailwind CSS** ([Play CDN](https://tailwindcss.com/docs/installation/play-cdn))
- **Google Fonts**（Noto Sans JP / Shippori Mincho / Inter）
- 画像は [unsplash.com](https://unsplash.com/) の無料素材を URL 直リンクで使用

### 技術要件（3LP共通）

- レスポンシブ対応（**SP優先**でデザイン）
- セクション間の**スムーズスクロール**
- 予約／CTAボタンを**固定フッターにも常時配置**
- ビルド・依存関係なし。`index.html` をブラウザで開けば動作

## ディレクトリ構成

```
LP制作ポートフォリオ/
├── README.md
├── .gitignore
├── .editorconfig
├── projects/
│   ├── beauty-lp/index.html       # 美容サロン
│   ├── restaurant-lp/index.html   # 飲食店
│   └── ai-saas-lp/index.html      # AI系SaaS
└── shared/
    └── template/base.html         # 3LP共通の骨格テンプレート（参考用）
```

## 閲覧方法

各 `index.html` をブラウザで直接開くだけです。

```sh
open projects/beauty-lp/index.html
open projects/restaurant-lp/index.html
open projects/ai-saas-lp/index.html
```

## ステータス

雛形のセクション構成・配色・コピー方向性まで実装済み。
今後、業種ごとにコピー・画像・微調整を順次ブラッシュアップしていきます。
