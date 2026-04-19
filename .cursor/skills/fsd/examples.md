# FSD Examples

以下は、このリポジトリで判断しやすいようにした具体例。

## Example 1: ログインページ

要件:

- `/login` と `/register` を作る
- フォーム送信で認証 API を叩く
- エラーを表示する

配置:

- `pages/sign-in/ui`: `SignInPage`, `RegisterPage`
- `pages/sign-in/api`: `sign-in.ts`, `register.ts`
- `pages/sign-in/model`: ページ固有のフォーム解釈や schema が必要なら配置
- `shared/auth` or `shared/api`: session/token 保存

理由:

- 画面自体は page
- auth 保存はアプリ横断で使うため shared

## Example 2: 記事にいいねする

要件:

- 記事一覧でも詳細でも同じ操作を使う

配置候補:

- 複数画面で再利用するなら `features/article/favorite-article`
- 記事詳細でしか使わないなら `pages/article-read/api` と `ui`

理由:

- これはユーザー操作なので feature 候補
- 再利用がない段階では page に残してよい

## Example 3: Header

要件:

- 全画面に表示
- 現在ユーザーに応じて表示が変わる

配置:

- 単純なら `shared/ui/Header.tsx`
- feature や entity を多く組み合わせるなら `widgets/header`
- ルーターとの統合や配置は `app`

## Example 4: API Client

要件:

- base URL
- default headers
- `GET/POST/PUT/DELETE`

配置:

- `shared/api/client.ts`
- `shared/api/index.ts`

理由:

- 特定ページの責務ではない基盤コードだから

## Example 5: Page Loader

要件:

- プロフィールページ表示時だけデータ取得する

配置:

- `pages/profile/api/loader.ts`

理由:

- そのページ専用の取得処理だから

## Example 6: OpenAPI 生成型

要件:

- OpenAPI から API 型を自動生成する

配置:

- `shared/api/openapi/*`
- `shared/api/openapi/README.md`

理由:

- アプリ全体で共有される API 契約だから

## Example 7: DTO と Mapper

要件:

- backend の snake_case を frontend 用に camelCase へ変換したい

配置:

- 共通 request に紐づくなら `shared/api`
- ページ専用 request に紐づくなら `pages/<page>/api`

理由:

- DTO も mapper も通信責務に近い

## Example 8: Zod Schema

要件:

- 登録フォーム入力を検証したい

配置:

- 入力中に使う schema: `pages/sign-in/model`
- API response 検証: request の近くの `api`

## Example 9: UserAvatar

要件:

- 複数 feature/page で同じユーザー表示をしたい

配置:

- `entities/user/ui/UserAvatar.tsx`

理由:

- `user` は業務概念
- 表示が複数場所で再利用される

ただし auth のためだけに `entities/user` を作る必要はない。

## Example 10: カート追加ボタン

要件:

- 商品一覧、商品詳細、レコメンド枠で使う

配置:

- `features/cart/add-to-cart`

理由:

- ユーザー操作であり、複数画面で再利用するから

## Example 11: 割引計算

要件:

- 注文金額に対して割引ルールを適用する
- 複数 feature から使う

配置:

- `entities/order/model/apply-discount.ts`

理由:

- 業務概念 `order` のルールだから

## Example 12: 画面専用の小さな UI 分割

要件:

- `FeedPage` が大きくなったので `Tabs` `Pagination` `PopularTags` に分けたい

配置:

- まず `pages/feed/ui/*`

理由:

- まだ feed 専用なら widget に上げない

## Example 13: シンプルな共通レイアウト

要件:

- ヘッダー、フッター、中央の main を共通化したい

配置:

- `shared/ui/layout`

ただし route nested layout や page composition を伴うなら `app` で組み立てる。

## Example 14: 汎用文字列整形

要件:

- 複数スライスから日付や文字列を整形したい

配置:

- `shared/lib/date`
- `shared/lib/text`

避ける:

- `shared/lib/utils.ts`

## Example 15: 現在ユーザー Context

要件:

- app 全体で current user を参照したい

配置:

- Context の定義: `shared/auth` または `shared/api`
- Provider の組み立て: `app`

理由:

- データ源は shared、配線は app

## Example 16: entity を作らない判断

要件:

- バックエンドレスポンスをそのまま表示するだけの薄い管理画面

配置:

- `shared/api` に request
- 各 `pages/*` に page 実装

理由:

- entity を増やしても利益が少ない

## Example 17: 避けるべき命名

悪い例:

- `pages/profile/model/types.ts`
- `features/search/lib/helpers.ts`
- `shared/components/`

良い例:

- `pages/profile/model/profile-filter.ts`
- `features/search/lib/build-search-query.ts`
- `shared/ui/`

## Example 18: 公開 API

良い例:

```ts
// pages/profile/index.ts
export { ProfilePage } from "./ui/ProfilePage";
export { loader } from "./api/loader";
```

悪い例:

```ts
// pages/profile/index.ts
export * from "./ui/ProfilePage";
export * from "./ui/ProfileTabs";
export * from "./model/internal-store";
```

必要なものだけを公開し、内部構造を契約にしない。
