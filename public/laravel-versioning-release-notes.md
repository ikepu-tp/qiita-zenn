---
title: Laravelアプリに「更新履歴ページ」を数分で追加するパッケージ laravel-versioning v2 を紹介する
tags:
  - PHP
  - Laravel
  - OSS
  - リリースノート
  - Packagist
private: true
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: true
---

<!-- 下書き: 公開前に private: false / ignorePublish: false へ変更し、スクリーンショットを追加してください -->

こんにちは，ご覧いただきありがとうございます。
以前[このパッケージを作ってみた記事](https://qiita.com/ikepu-tp/items/5bd0ece5df3112f5850c)を書いた `ikepu-tp/laravel-versioning` が，v2 系でかなり進化したので改めて紹介します。

https://github.com/ikepu-tp/laravel-versioning

https://packagist.org/packages/ikepu-tp/laravel-versioning

## laravel-versioning とは

Laravel アプリに **エンドユーザー向けのリリースノート（更新履歴）画面** を追加するパッケージです。
「アプリのここが変わりました」を利用者に見せたいけれど，

- そのためだけにテーブルや管理画面を作るのは大げさ
- Filament などの管理画面フレームワークを入れたくない
- 開発者向けの `CHANGELOG.md` とは別に，利用者向けの画面が欲しい

というときに向いています。リリースノートは `version.json` に保存するので **DB もマイグレーションも不要** で，Git で履歴管理できます。

対応環境は Laravel 11 / 12 / 13（PHP 8.2 以上。Laravel 13 は PHP 8.3 以上）です。

### 主な特徴

- `/version`（一覧）と `/version/{version}`（詳細）の画面が標準付属
- ブラウザで編集できるエディタ（`/versioning/editor`）
- 新機能・変更点・削除・お知らせ・セキュリティ・今後の予定など **12 項目** を区別して記録
- 対話式コマンドでバージョン番号（major / minor / patch）を自動採番
- Markdown 対応，下書き・予約公開，英語/日本語対応
- 読み取り専用 JSON API と Atom フィード
- 本番向けの DB キャッシュ（任意）

## インストール

```bash
# 1. インストール
composer require ikepu-tp/laravel-versioning

# 2. 初期ファイルを配置 (version.json / versions/ / GitHub Actions ワークフロー)
php artisan versioning:install

# 3. リリースノートを対話式で作成
php artisan versioning:make
```

アプリを起動して `/version` を開くと，リリースノートの一覧が表示されます。

## リリースノートを書く

### 対話式コマンド

`php artisan versioning:make` で，バージョン番号の決定から各項目の入力まで対話式で進められます。
バージョン種別はオプションでも指定できます。

```bash
php artisan versioning:make --minor   # --major / --minor / --patch
```

### `version.json` が正本

`version.json` は各バージョンの索引で，中身は `versions/{version}.json` に保存されます。

```json:version.json
[
  { "version": "1.0.0", "path": "versions/1.0.0.json" },
  { "version": "1.1.0", "path": "versions/1.1.0.json" }
]
```

```json:versions/1.1.0.json
{
  "version": "1.1.0",
  "releaseDate": "2026/12/15",
  "authors": {
    "1": { "name": "ikepu-tp", "homepage": "https://ikepu-tp.com" }
  },
  "newFeatures": ["ダークモードに対応しました。"],
  "changedFeatures": ["一覧の表示順を新しい順に変更しました。"],
  "notice": ["メンテナンスのため 12/20 02:00〜04:00 は利用できません。"],
  "security": ["依存ライブラリの脆弱性を修正しました。"],
  "futurePlans": ["次回は通知機能の追加を予定しています。"]
}
```

記録できる項目は `description` / `newFeatures` / `changedFeatures` / `deletedFeatures` / `notice` / `security` / `futurePlans` / `note` などです。`config/versioning.php` の `except` に書いた項目は画面に表示されません。

```php
"except" => [
    "authors",
    "futurePlans",
],
```

各項目では Markdown（太字・リンク・画像など）が使えます。生の HTML は除去され，`javascript:` などの危険なリンクも無効化されます。

### 下書き・予約公開

`draft: true` で非公開，`publishAt`（例 `2026/05/05 10:30`）でその日時まで非公開にできます。
非公開のバージョンは一覧に出ず，詳細は 404 になります。公開日時に達すると自動で表示されます。

## 画面で見る

### リリースノート一覧・詳細

`/version` が一覧，`/version/{version}` が各バージョンの詳細です。`list_view` を `version-list` / `version-with-detail` から選んで一覧の見せ方を切り替えられます。

<!-- TODO: docs/images/list.png と detail.png を貼る -->

### ブラウザエディタ

`/versioning/editor` でブラウザからリリースノートを作成・編集できます。下書き・予約中のバージョンもここでプレビューできます。

<!-- TODO: docs/images/editor.png を貼る -->

エディタは既定では **`local` 環境でのみ** 有効で，それ以外ではルート自体が登録されず 404 になります。本番で使いたい場合は，認証・認可付きのミドルウェアに差し替えます。

```php
// config/versioning.php
"editor_web_middleware" => [
    "web",
    "auth",
    "can:edit-release-notes",
],
```

## 本番では DB キャッシュで高速化（任意）

基本方針は **「`version.json` を正本として手元で編集し，Git で履歴管理する」** です。
本番では，それを **読み取り専用のキャッシュ** として DB テーブルに取り込めます（v2.1.0 で追加。既定はオフで，ファイルを直接読みます）。

```bash
# 1. マイグレーションを公開して実行
php artisan vendor:publish --tag=LaravelVersioning-migrations
php artisan migrate

# 2. config/versioning.php で有効化（または .env に VERSIONING_STORAGE=database）
#    "storage" => "database"

# 3. version.json の内容を DB に取り込む（何度実行しても同じ結果）
php artisan versioning:import
```

- `storage` は `file`（既定）か `database`
- `versioning:import` は毎回全件置き換えなので，デプロイフック（`migrate` の後）に組み込めます。`--if-empty` でテーブルが空のときだけ取り込めます
- DB モードでテーブルが空なら，最初のアクセス時に `version.json` から自動で取り込みます。テーブルが未作成ならファイルを読むため，画面は壊れません
- エディタと `versioning:make` は常にファイルにだけ書き込みます。DB への反映は `versioning:import` で行います

「編集はローカル，本番は DB から高速に読む」という分担です。

## JSON API

読み取り専用の API も用意しています（下書き・予約公開前は含まれません）。

| メソッド | パス | 内容 |
| --- | --- | --- |
| GET | `/api/version` | 一覧（新しい順）。`?per_page=`（最大100），`?page=` |
| GET | `/api/version/latest` | 最新の公開済みバージョン |
| GET | `/api/version/{version}` | 指定バージョンの詳細 |

成功レスポンスには `Cache-Control` と `ETag` が付き，`If-None-Match` が一致すれば `304` を返します。`api_enabled` や `api_prefix` で設定できます。

## Atom フィード（v2.2.0）

公開済みリリースノートを Atom フィードで配信できます。`/version` の `<head>` には購読用の `<link rel="alternate" type="application/atom+xml">` も出力されます。

- URL: `GET /version/feed`
- エントリ: タイトル=バージョン，更新日=`releaseDate`，本文=各項目（Markdown は安全に変換）
- 設定: `feed_enabled`（`false` で 404），`feed_limit`（既定20），`feed_title` / `feed_description`，`feed_cache_max_age`

RSS リーダーで「このアプリの更新」を購読してもらえます。

## GitHub Release の自動作成

`versioning:install` が配置する `.github/workflows/release.yml` は，`main` で `version.json` が更新されると，最新の公開済みバージョンのタグ `v{version}` で GitHub Release を作成します。予約公開の時刻を過ぎたバージョンも，毎時の実行で自動的にリリースされます。

## カスタマイズ

設定ファイル・ビュー・言語ファイルは publish して変更できます。

```bash
php artisan vendor:publish --tag=LaravelVersioning-config
php artisan vendor:publish --tag=LaravelVersioning-views
php artisan vendor:publish --tag=LaravelVersioning-lang
```

## まとめ

- DB 不要・管理画面フレームワーク不要で，利用者向けの更新履歴ページが手に入る
- `version.json` が正本。必要なら本番だけ DB キャッシュ（`storage=database` と `versioning:import`）
- ブラウザエディタ，JSON API，Atom フィード，下書き・予約公開に対応

Laravel アプリの「更新のお知らせ」をお手軽に出したい方は，ぜひ試してみてください。
Issue や PR もお待ちしています！

https://github.com/ikepu-tp/laravel-versioning
