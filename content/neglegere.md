#### 概要

「地味に時間を取られる作業を少しだけ任せて、大事なところに力を残す」がコンセプトの Web ツール集です

- AI ボイス / 鬼ボイス
- 背景メーカー
- 画像変換
- 音読アシスト
- 手書き電子サイン
- ことばレンズ
- 騒音チェック（beta）
- コンディションチェック（beta）

#### 使用技術

- Hosting
  - Cloudflare Workers(OpenNext)
- Framework
  - Next.js 16
- Program
  - React 19
  - TypeScript
  - Tailwind CSS 4
- Storage
  - Cloudflare R2
- DB
  - Cloudflare D1
- AI
  - OpenAI GPT
  - Qwen3-TTS
  - Tesseract.js
  - IMG.LY Background Removal
- Other
  - PDF.js
  - pdf-lib
  - Playwright
  - Vitest
  - Sentry
  - Better Stack

#### アーキテクチャ

![Neglegere・ぽす・チビ四駆 -セイラン-・OpenData のシステム構成](/architecture/neglegere-miniyonku.png)

[構成図を拡大して見る](/architecture/neglegere-miniyonku.png)

Neglegere、スマホレジ「ぽす」、ブラウザゲーム「チビ四駆 -セイラン-」、公開 API「OpenData」の全体構成です。音声生成の Qwen3-TTS は Kaggle で実行し、Neglegere の Web アプリと共通認証・API、ジョブ処理は Cloudflare Workers、Durable Objects、D1、R2 で構成しています。

ぽすとセイランはそれぞれ独立した Web アプリです。ぽすは共通 API を介して共有店舗の商品・在庫・売上を管理し、端末内の IndexedDB と Service Worker によりオフライン会計にも対応します。セイランは認証付き記録 API を介してレース記録・ランキングを保存し、ゲーム進行は端末内に保持します。アプリごとに D1 のデータベースを分離しています。

OpenData は Neglegere 本体から独立した公開 API サービスです。公式データを取得・検証した静的 JSON を Cloudflare Workers Static Assets で配信し、ぽすは商品バーコードや住所の検索にこの公開 API を利用します。図の赤線は HTTPS/API 通信、点線は非同期処理やデータ更新・通知などを表します。

#### 技術選定の背景

ざっくりですがここに書いています

https://zenn.dev/ikuosaito1989/articles/47a9b4d4177d87
