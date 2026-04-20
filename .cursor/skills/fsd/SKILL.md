---
name: fsd
description: Decide where frontend code belongs in this Next.js + Feature-Sliced Design codebase. Use when designing or reviewing placement under root `app`/`pages` versus `src/app`/`src/pages`/`widgets`/`features`/`entities`/`shared`, choosing segments, public APIs, import boundaries, App Router adapters, metadata files, layouts, or server and client boundaries.
---

# Feature-Sliced Design for Next.js

このリポジトリでは、Next.js を採用したうえで FSD を適用する。
判断の軸は常に「これは Next.js の都合で必要な配線か」「アプリの責務として再利用される実装か」で分ける。

## Core Rule

- ルート直下の `app/` は Next.js App Router のためのフォルダ。FSD の `app` レイヤーではない。
- FSD の各レイヤーは `src/` 配下に置く。
- ルート直下の `pages/` は Next.js Pages Router 用の予約領域。使わない場合でも予約名として扱う。
- ルートの `app/**/page.tsx` `layout.tsx` `loading.tsx` `error.tsx` には、配線とフレームワーク都合の最小ロジックだけを書く。
- 画面本体、UI、状態、業務ロジック、再利用コードは `src/` 配下の FSD レイヤーへ置く。

## Recommended Structure

```text
.
├── app/                  # Next.js App Router
│   ├── layout.tsx
│   ├── page.tsx
│   ├── sitemap.ts
│   └── robots.ts
├── pages/                # Next.js Pages Router 用の予約領域
└── src/
    ├── app/              # FSD app layer
    ├── pages/            # FSD pages layer
    ├── widgets/
    ├── features/
    ├── entities/
    └── shared/
```

## Quick Start

新しい実装を始めるときは、次の順で判断する。

1. まず責務を一文で言語化する。
2. それが Next.js のルート定義やメタデータなどの配線か、アプリ本体の実装かを分ける。
3. アプリ本体なら `src/app` / `src/pages` / `widgets` / `features` / `entities` / `shared` のどこに属するかを決める。
4. 次に `ui` / `api` / `model` / `lib` / `config` のどのセグメントかを決める。
5. 外部公開が必要なものだけを `index.ts` で公開する。

## Next.js Mapping

### ルート直下の `app/`

Next.js のルーティングとフレームワーク連携に使う。

- `page.tsx`, `layout.tsx`, `template.tsx`
- `loading.tsx`, `error.tsx`, `not-found.tsx`
- `route.ts`
- `sitemap.ts`, `robots.ts`, `icon.*`, `manifest.*`
- ルートグループ、並列ルート、インターセプトルート

ここには配線だけを書く。業務ロジックや大型 UI は置かない。

### `src/app`

FSD の `app` レイヤーとして使う。

- Provider の組み立て
- グローバルスタイル
- アプリ全体設定
- ルートで共有するレイアウト部品
- 依存注入や初期化

### `src/pages`

FSD の `pages` レイヤーとして使う。画面単位の実装本体を置く。

- ページ本体
- ページ専用 UI
- ページ専用の取得処理
- ページ専用の状態とバリデーション

ルートの `app/**/page.tsx` から import される主役は基本的にここ。

## Layer Guide

### `src/app`

アプリ全体の起動・統合に置く。

- providers
- styles
- config
- root layout で使う共通ラッパー

### `src/pages`

1 つの URL に閉じる画面実装に置く。

- `src/pages/home`
- `src/pages/sign-in`
- `src/pages/dashboard`

まずはここから始める。再利用が明確になるまで無理に分解しない。

### `widgets`

複数ページで使う大きな UI ブロックやレイアウト単位に置く。

- header
- sidebar
- profile-summary
- dashboard-panels

ページ専用なら `src/pages/<page>` に残す。

### `features`

ユーザーに価値を返す再利用可能な操作に置く。

- sign-in
- sign-out
- change-theme
- filter-articles

表示だけの部品は feature にしない。

### `entities`

安定した業務概念の再利用ロジックに置く。

- user
- article
- product
- order

ただし乱用しない。単純 CRUD や画面固有の都合だけでは作らない。

### `shared`

ビジネス文脈に依らない基盤や横断的な再利用に置く。

- api client
- ui kit
- config
- routes
- auth infrastructure
- date/string helpers

`shared` を何でも置き場にしない。

## Segment Guide

- `ui`: 表示、見た目、UI コンポーネント
- `api`: リクエスト、DTO、mapper、サーバー通信
- `model`: 状態、スキーマ、バリデーション、ビジネスルール
- `lib`: そのスライス内部で使う小さな補助ライブラリ
- `config`: フラグ、定数、設定

迷ったら「これは表示か」「通信か」「状態とルールか」で切り分ける。

## Placement Rules

- まず `src/pages` と `shared` を中心に始め、必要になったら `widgets` / `features` / `entities` を追加する。
- 同一スライス内は相対 import、別スライス間は公開 API 経由の import を使う。
- 別スライスの深いパスを直接 import しない。
- 型は使う場所の近くに置く。`shared/types` のような集約を避ける。
- `components` `hooks` `types` `utils` のような汎用名だけで区切らない。
- Next.js ルートファイルから直接深い内部実装を掘らず、FSD の公開 API を経由する。

## Next.js Specific Judgments

- `app/**/page.tsx`: ルートと画面の接続
- `app/**/layout.tsx`: Next.js layout の宣言と薄い配線
- `app/sitemap.ts`, `app/robots.ts`: フレームワーク都合なのでルート直下
- `generateMetadata`: ルートファイル側に置いてよいが、値の組み立ては `src/shared` や `src/pages/<page>/model` から参照してよい
- Server Component 固有の配線はルート側でよいが、再利用ロジックは `src/` に逃がす
- Client Component だからといって `app/` 直下に置かず、責務に応じて FSD レイヤーへ置く

## Thin Route Pattern

Next.js ルートは薄く保つ。

```tsx
// app/dashboard/page.tsx
import { DashboardPage } from "@/src/pages/dashboard";

export default function Page() {
  return <DashboardPage />;
}
```

画面本体は `src/pages/dashboard` 側で持つ。

## Default Heuristics

- 迷ったら `src/pages` から始める
- 迷ったら `entities` を作らない
- 迷ったら API リクエストは `shared/api` から始める
- 迷ったら認証まわりの基盤は `shared/auth`
- 迷ったら URL 固有の配線はルート `app/`、画面本体は `src/pages`

## Review Checklist

- これは Next.js の配線か、アプリ本体の責務かを分けられているか
- ルート直下の `app/` に業務ロジックを置いていないか
- `src/app` と ルート `app/` の役割が混ざっていないか
- `src/pages` の画面実装をルートファイルが薄く接続しているか
- 公開 API を迂回した import がないか
- 汎用名フォルダやファイルが増えていないか
- `shared` に業務ロジックを流し込んでいないか

## When To Refactor Upward

次の兆候が出たら配置を上位レイヤーへ見直す。

- 同じ UI ブロックが複数ページで複製された
- 同じユーザー操作が複数ページで必要になった
- 同じ業務概念のルールを複数 feature/page で共有したい
- ルートファイルが肥大化し、配線以上の責務を持ち始めた

まず近くに置き、再利用の事実が出てから持ち上げる。

## Reference

- Next.js との併用指針: https://feature-sliced.design/ja/docs/guides/tech/with-nextjs
