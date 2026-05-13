# 驛道新能源株式会社 公式サイト 静的ファイル

このフォルダは、驛道新能源株式会社の公式サイト用静的HTMLパッケージです。

## ファイル構成

- `index.html`：トップページ
- `products.html`：製品一覧
- `company.html`：会社情報
- `contact.html`：お問い合わせ
- `privacy.html`：プライバシーポリシー
- `assets/css/style.css`：共通CSS
- `assets/images/`：ロゴ、製品画像、導入実績画像など

## 公開方法

サーバーまたはレンタルサーバーの公開ディレクトリに、このフォルダ内のファイルをそのままアップロードしてください。

## 注意

`contact.html` のフォームは現在 `mailto:idaojapan@gmail.com` 形式です。
正式運用では、サーバー側フォーム送信機能、自動返信メール、スパム対策の実装を推奨します。

会社情報：
驛道新能源株式会社
〒231-0033 神奈川県横浜市中区長者町5-75-1 スクエア長者町307室
TEL：090-8100-8666
MAIL：idaojapan@gmail.com


## 多言語切り替えについて

ヘッダーに JP / CN / EN の言語切り替え入口を追加しています。
現在は日本語版ページを正式版として制作済みです。
中文版は `zh/`、英語版は `en/` 配下に今後ページを追加する想定です。


## SEO・公開設定

以下のファイルを追加しました。

- favicon.ico
- apple-touch-icon.png
- assets/images/ogp-ekido.png
- robots.txt
- sitemap.xml

現在のサイトURLは `https://ekido.hhw31.com` として設定しています。
もし正式公開先を `https://ekido.hhw31.com` にする場合は、HTML内の canonical / OGP / sitemap / robots のURLを置換してください。


## 公開予定URL

正式公開先は `https://ekido.hhw31.com` として設定済みです。

以下もこのURLに合わせて更新済みです。

- 各HTMLの canonical URL
- OGP / Twitter Card URL
- お問い合わせ完了ページ `_next`
- robots.txt
- sitemap.xml


## 多言語ページ

以下の多言語ページを追加しました。

- `zh/`：中文ページ
- `en/`：English pages

ヘッダー右上の言語ドロップダウンから JP / CN / EN を切り替えられます。
