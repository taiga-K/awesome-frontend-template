# FSD Placement Guide

このガイドは「どこに置くべきか」を具体例付きで判断するための詳細版。

## 1. まず決めること

実装前に次の 3 問を順に確認する。

1. これはアプリ全体の初期化・統合か
2. これは特定の画面だけの都合か、複数画面で再利用されるか
3. これはユーザー操作か、業務概念か、ただの基盤コードか

## 2. Layer の判断基準

### `app` に置くもの

アプリ全体を組み立てる責務。

- `app/routes`: ルート定義、ネストレイアウト、ページ接続
- `app/providers`: QueryClientProvider、ThemeProvider、AuthProvider の組み立て
- `app/store`: グローバルストアの生成
- `app/styles`: グローバル CSS
- `app/entrypoint`: フレームワーク依存の起動コード

置かないもの:

- 特定ページ専用の UI
- 単一機能のフォームロジック
- 汎用 API クライアント

### `pages` に置くもの

その画面でしか使わない実装。

- `pages/sign-in/ui/SignInPage.tsx`
- `pages/article-edit/api/action.ts`
- `pages/article-edit/model/parse-as-article.ts`
- `pages/profile/ui/ProfileTabs.tsx`

ページ専用なら、まずは page に置く。
分解が必要になったら widget や feature へ切り出す。

### `widgets` に置くもの

複数ページで使う大きな自己完結 UI ブロック。

- ヘッダー
- フッター
- グローバルナビゲーション
- コメントサイドパネル
- 検索結果ヘッダー

判断基準:

- 複数ページで使う
- UI の塊として意味がある
- 内部で feature/entity/shared を組み合わせてよい

置かないもの:

- ボタンや input のような小さい汎用部品
- ユーザー価値を持つ操作そのもの

### `features` に置くもの

ユーザーが行う操作を表す再利用単位。

- `features/auth/sign-in`
- `features/article/favorite-article`
- `features/product/add-to-cart`
- `features/search/set-search-filters`

判断基準:

- 「ユーザーが何をしたいか」で説明できる
- 複数ページで再利用される
- UI だけでなく model/api を含んでよい

置かないもの:

- 業務概念そのもの
- 単なる見た目だけの再利用 UI

### `entities` に置くもの

プロダクトが扱う業務概念の再利用ロジック。

- `entities/article/model/article.ts`
- `entities/order/model/apply-discount.ts`
- `entities/user/ui/UserAvatar.tsx`

判断基準:

- ドメインの名詞で呼べる
- 複数 feature/page から参照される
- 表示や操作ではなく、概念とその周辺ルールが中心

注意点:

- entity を先に作りすぎない
- CRUD だけなら `shared/api` で十分なことが多い
- auth 専用 user 情報は `shared/auth` の方が自然なことが多い

### `shared` に置くもの

特定スライスに所属しない基盤。

- `shared/api/client.ts`
- `shared/api/endpoints/*.ts`
- `shared/ui/button`
- `shared/config/env.ts`
- `shared/routes`
- `shared/lib/date`

注意点:

- 目的の狭いライブラリ単位で置く
- `shared/lib` を便利箱にしない
- 業務判断は置かない

## 3. Segment の判断基準

### `ui`

表示責務。

- React/Vue/Svelte コンポーネント
- レイアウト
- スタイル
- props に近い小さな表示専用型

### `api`

通信責務。

- request 関数
- loader / action
- DTO
- mapper
- OpenAPI 生成コードへの窓口

### `model`

状態とルール。

- Zod スキーマ
- フォーム解釈
- バリデーション
- ローカル状態
- ストレージ同期
- ビジネスルール

### `lib`

そのスライス内部で使う小さい補助ロジック。

- 日付整形
- 変換関数
- 条件判定

`utils.ts` のように 1 ファイルへ混ぜず、目的名を付ける。

### `config`

設定。

- feature flag
- slice 固有定数
- 表示モード定義

## 4. 実装テーマ別の推奨配置

### 認証

- ログイン/登録ページ: `pages/sign-in`
- 共通の auth API client や session 処理: `shared/api` または `shared/auth`
- 認証トークン保存: `shared/auth` を優先
- 認証済み viewer 情報: `shared/auth` または `shared/api`

`entities/user` を auth 専用の置き場として乱用しない。

### API Requests

- 共通 API client: `shared/api/client.ts`
- 共通 endpoint 関数: `shared/api/endpoints/*`
- ページ専用 request: `pages/<page>/api/*`
- feature 専用 request: `features/<feature>/api/*`
- OpenAPI 生成物: `shared/api/openapi`

### 型

- DTO 型: request の近く、通常は `api`
- mapper: DTO の近く、通常は `api`
- バリデーションスキーマ: 使う場所の近く、`model` または `api`
- props 型: コンポーネント同ファイルか `ui` 近傍
- 汎用型: `shared/lib/<focused-library>`

避けるもの:

- `shared/types`
- 何でも詰め込む `types.ts`

### ページレイアウト

- シンプルで汎用的: `shared/ui`
- ルーターや provider と密結合: `app`
- entity/feature/widget を組み合わせる大きな塊: `widgets`

### フォーム

- ページ専用フォーム UI: `pages/<page>/ui`
- 入力解釈や下書き保存: `pages/<page>/model`
- 再利用するフォーム操作: `features/<action>`

### サーバー状態

- キャッシュキーや query option の共通定義: `shared`
- その画面だけの query: その slice の `api`

## 5. 公開 API と import ルール

### 公開 API

各 slice は外部に見せる最小限だけを `index.ts` で公開する。

良い例:

- `pages/profile/index.ts` から `ProfilePage` と `loader` だけ公開
- `features/favorite-article/index.ts` から `FavoriteArticleButton` だけ公開

悪い例:

- `export *` で内部実装を丸ごと公開
- 別 slice から `./ui/internal-component` を直接 import

### import

- 同一 slice 内: 相対 import
- 別 slice 間: 公開 API 経由の絶対 import
- entity 間クロス import: 原則禁止、必要最小限で `@x`

## 6. アンチパターン

### Desegmentation

避けるもの:

- `components/`
- `hooks/`
- `types/`
- `utils/`
- `helpers/`

これらは「何か」は示すが「何のためか」を示さない。

### Excessive Entities

避けるもの:

- API の CRUD ごとに entity を作る
- auth の都合だけで `entities/user` を肥大化させる
- まだ再利用されていない domain を先回りで entity 化する

### Shared Dump

避けるもの:

- 1 回しか使わないロジックを `shared` に置く
- 業務ルールを `shared/lib/utils.ts` に集める

## 7. 命名ルール

- レイヤー名は FSD 標準に従う
- セグメント名は `ui` `api` `model` `lib` `config` を優先する
- ファイル名は目的を表す

良い例:

- `parse-as-article.ts`
- `apply-discount.ts`
- `favorite-article.ts`

悪い例:

- `utils.ts`
- `types.ts`
- `helpers.ts`
- `common.ts`

## 8. 迷ったときのデフォルト

迷ったら次で始める。

1. 画面専用なら `pages`
2. 基盤なら `shared`
3. 再利用が実際に発生したら `widgets` / `features` / `entities` へ切り出す

早すぎる抽象化より、後から責務に沿って持ち上げる方が安全。
