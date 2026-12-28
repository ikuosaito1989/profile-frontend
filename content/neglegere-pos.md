#### 概要

**スマホひとつで、今日からお店。**

フリーマーケット、学園祭、地域イベント、キッチンカーや小さなお店向けの無料スマホレジです。手持ちのスマホで QR コードやバーコードを読み取るだけで、商品の価格を自動計算してすばやく会計できます。計算の手間を減らし、一つひとつの商品を売りたい値段で販売できることを目指しました。

専用レジ端末は不要で、ひとりで使う場合はアカウント登録も不要です。ホーム画面に追加すれば、PWA としてアプリ感覚で利用できます。

[サービス紹介・読み取り体験（LP）](https://pos.neglegere.com/lp/)

#### 主な機能

- QR・バーコードによる会計、自動計算、値引き、返品
- 商品登録、商品画像のカスタマイズ、在庫管理、バーコードからの商品検索
- QR 付き値札・タグ・商品一覧の作成（PDF・画像出力）
- 売上集計、会計履歴、領収書・明細レシートの発行、CSV 出力
- 共有店舗とスタッフ招待、権限管理、複数端末での同期
- AI チャットによる操作案内と、権限のある店舗の売上・返品・商品・在庫分析
- 外部決済サービスの QR 画像表示（入金確認と決済処理は決済サービス側）

#### アーキテクチャ・設計

![Neglegere とぽすを含むサービス構成](/architecture/neglegere-miniyonku.png)

[構成図を拡大して見る](/architecture/neglegere-miniyonku.png)

端末内店舗では IndexedDB にデータを保存し、Service Worker と組み合わせてオフラインで会計できるようにしています。共有店舗では Cloudflare D1 をデータの保存先とし、端末内に同期済みデータを保持することで一時的な通信断にも対応します。

認証・共有店舗 API は Neglegere の共通バックエンドを利用し、店舗単位・権限単位でアクセスを制御します。商品バーコード・郵便番号・住所検索は独立した Neglegere OpenData の公開 API を活用しています。

AI チャットでは質問とスキーマから構造化された問い合わせ条件を生成し、許可された条件をシステム側で検証して端末内で集計します。店舗の取引データや集計結果は OpenAI に送信しない設計です。

#### 使用技術

- フロントエンド：Next.js / React / TypeScript / Tailwind CSS
- PWA・端末内データ：Service Worker / IndexedDB
- バックエンド：Cloudflare Workers / OpenNext / D1 / R2 / Durable Objects / Drizzle ORM
- AI：OpenAI API / Function Calling
- テスト・運用：Playwright / Vitest / GitHub Actions / Sentry

[ソースコード（GitHub）](https://github.com/ikuosaito1989/neglegere-pos)
