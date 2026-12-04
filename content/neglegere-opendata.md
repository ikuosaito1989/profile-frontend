#### 概要

デジタル庁のアドレス・ベース・レジストリ（ABR）を、アカウント登録や API キーなしで取得できる JSON API です。都道府県、市区町村、町字、街区、住居、地番などの行政データを公開しています。OpenAPI で仕様を定義し、Swagger UI からリクエストを試せます。

#### アーキテクチャ

![デジタル庁の CSV を取得・変換・分割・検証し、Cloudflare Workers と Static Assets で配信するシステム構成](/architecture/neglegere-opendata.png)

公式 CSV を JSON に変換し、大きなデータは Cloudflare Static Assets の上限である 1 ファイル 25 MiB 以下に分割します。ビルド時に独立したパーサーで読み込んだ原本と全件照合し、列名、行順、空欄、コードの先頭ゼロを含む全セルの値を検証します。取得・変換・検証に失敗した場合は、公開済みのデータを維持します。

GitHub Actions が配布元の更新を定期的に確認し、差分があればリポジトリを更新します。Cloudflare Workers Builds がデプロイし、ポータルと住居・地番の専用 Worker から API を配信します。Docker Compose によるセルフホスティングにも対応しています。

#### 使用技術

- データ変換・検証 … Node.js、TypeScript、Python
- API・ドキュメント … OpenAPI、Swagger UI
- 配信・更新 … Cloudflare Workers、Cloudflare Static Assets、GitHub Actions
- セルフホスティング … Docker Compose、Nginx

[ソースコードと仕様（GitHub）](https://github.com/ikuosaito1989/neglegere-opendata)
