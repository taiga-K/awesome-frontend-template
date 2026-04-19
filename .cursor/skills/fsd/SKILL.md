---
name: fsd
description: Guides Feature-Sliced Design decisions for this repository. Use when implementing frontend features and deciding whether code belongs in app, pages, widgets, features, entities, or shared, or when defining segments, public APIs, naming, and import boundaries under FSD.
---

# Feature-Sliced Design

このリポジトリではフロントエンドのアーキテクチャとして FSD を採用する。
実装時は常に、高凝集・低結合を保ちながら「今追加しようとしているコードは誰の責務か」を先に判断する。

## Quick Start

新しい実装を始めるときは、次の順で判断する。

1. まずユーザー価値または責務を一文で言語化する。
2. その責務が `app` / `pages` / `widgets` / `features` / `entities` / `shared` のどこに属するかを決める。
3. 次に `ui` / `api` / `model` / `lib` / `config` のどのセグメントかを決める。
4. 外部公開が必要なものだけを `index.ts` で公開する。
5. 同一スライス内は相対 import、別スライス間は公開 API 経由の絶対 import にする。

## Layer Decision

### `app`

アプリ全体の初期化や統合に置く。

- ルーティング定義
- Provider の組み立て
- グローバルスタイル
- エントリーポイント
- アプリ全体のレイアウト統合

### `pages`

1 ページだけで閉じる画面実装に置く。

- ページ本体
- ページ専用の loader / action / fetch
- そのページだけのフォーム状態
- そのページだけのバリデーション

まずはここから始める。再利用が明確になるまでは無理に分解しない。

### `widgets`

大きい UI ブロックを複数ページで再利用するときに置く。

- ヘッダー
- サイドバー
- コメント一覧パネル
- ダッシュボードの大きなカード群

ページの大部分を占めるが、そのページ専用なら `pages` に残す。

### `features`

ユーザーに価値を返す再利用可能な操作を置く。

- ログインする
- 商品をカートに入れる
- 記事にいいねする
- 条件で絞り込む

「ユーザーが何をしたいか」で名前を付ける。単なる表示部品は feature にしない。

### `entities`

アプリが扱う業務概念の再利用ロジックだけを置く。

- `user`
- `article`
- `order`
- `product`

ただし、最初から entity を大量に作らない。薄いクライアントなら entity を作らない選択もよい。
認証トークンやログインレスポンスの保存先として安易に `entities/user` を作らず、まず `shared/auth` や `shared/api` を検討する。

### `shared`

特定の業務スライスに属さない基盤コードを置く。

- API クライアント
- UI キット
- ルート定数
- 環境設定
- 日付処理や文字列処理の小さな内部ライブラリ

`shared` は再利用の受け皿だが、何でも置く場所ではない。目的が曖昧な共通化は避ける。

## Segment Decision

レイヤーを決めたら、次にセグメントを決める。

- `ui`: 表示、見た目、UI コンポーネント
- `api`: リクエスト、DTO、mapper、loader/action に近い通信処理
- `model`: 状態、スキーマ、ビジネスルール、フォーム解釈、永続化
- `lib`: そのスライス内部で使う小さな補助ライブラリ
- `config`: フラグ、定数、設定

迷ったら「これは表示か」「通信か」「状態とルールか」で切り分ける。

## Placement Rules

- まず `pages` と `shared` を中心に始め、必要になったら `widgets` / `features` / `entities` を追加する。
- API 呼び出しは `shared/api` か、そのスライスの `api` に置く。 CRUD だけで entity を作らない。
- 型は「型だから」という理由で集約しない。用途の近くに置く。
- `shared/types` やスライス内の `types.ts` / `utils.ts` / `helpers.ts` の濫用を避ける。
- `components` `hooks` `types` のような本質名ではなく、目的名で命名する。
- スライス外に見せる必要があるものだけ公開 API から export する。
- 同一スライス内のファイルは必ず相対 import を使う。
- 別スライスを直接深いパスで参照しない。公開 API だけを使う。
- entity 間クロス import は本当に必要なときだけ `@x` を使う。

## Default Judgments

- ページ専用フォーム: `pages/<page>/ui` と `pages/<page>/model`
- ページ専用取得処理: `pages/<page>/api`
- 複数ページで使う大きい表示ブロック: `widgets`
- 複数ページで使うユーザー操作: `features`
- 業務概念の再利用ルール: `entities/<domain>/model`
- API クライアント、OpenAPI 生成物、共通 endpoint: `shared/api`
- 認証セッション、トークン、viewer: `shared/auth` または `shared/api`
- グローバル provider や router: `app`

## Review Checklist

実装やレビューでは次を確認する。

- 責務を一文で説明できるか
- 同じスライス内の関心が散っていないか
- 上位レイヤーから下位レイヤーへの import だけになっているか
- 公開 API を迂回していないか
- 再利用予定が曖昧なのに抽象化しすぎていないか
- generic な名前で domain を隠していないか
- `shared` に業務ロジックを流し込んでいないか

## When To Refactor Upward

次の兆候が出たら、配置を上位レイヤーへ見直す。

- 同じ UI ブロックが複数ページで複製された
- 同じユーザー操作が複数ページで必要になった
- 同じ業務概念のルールを複数 feature/page で共有したい
- ページが巨大化し、責務の境界が見えなくなった

ただし、早すぎる抽象化は避ける。まず近くに置き、再利用の事実が出てから持ち上げる。

## Detailed References

- 配置判断の詳細: [placement-guide.md](./placement-guide.md)
- よくある実装パターン: [examples.md](./examples.md)
---
name: fsd
description: Decide where frontend code belongs in a Feature-Sliced Design codebase. Use when designing or reviewing file placement, layers, slices, segments, public APIs, import boundaries, auth placement, route structure, DTOs, validation schemas, layouts, or when the user mentions FSD, app/pages/widgets/features/entities/shared, slices, or segments.
---

# Feature-Sliced Design

このリポジトリではアーキテクチャとして FSD を採用する。
実装やレビューで「どこに置くべきか」を決めるときは、まずこのスキルを使う。

## Core Principles

- ビジネスや利用目的に沿って配置する。技術分類だけで `components` `hooks` `types` `utils` のような汎用名に逃げない。
- 高凝集・低結合を優先する。1 ファイル・1 モジュール・1 スライスは責務を一文で説明できる状態を目指す。
- 先に細かく分けすぎない。まず最小の妥当な場所に置き、再利用や安定性が出てから抽出する。
- 同一スライス内は相対 import、別スライスは公開 API 経由の absolute import を基本にする。
- 同一レイヤーの別スライスを直接参照しない。例外は `entities` 間の `@x` 公開 API のみ。

## Decision Order

実装前に、次の順で判断する。

1. これは何の課題を解くコードか。ユーザー価値や業務概念で言い換える。
2. その責務はアプリ全体、1 ページ、大きな UI ブロック、再利用可能な操作、業務エンティティ、技術基盤のどれか。
3. 今本当に再利用されるか。まだ局所的なら上位レイヤーへ早く持ち上げない。
4. UI、API、状態/検証、内部ライブラリ、設定のどの目的か。
5. 外部へ公開すべきものだけを `index.ts` で公開する。

## Layer Guide

### `app`

アプリ全体の起動・統合に置く。

- ルーティング
- Provider
- グローバルスタイル
- ストア初期化
- アプリ全体のレイアウト構成

### `pages`

1 つのルートや画面単位のコードに置く。

- そのページでしか使わない UI
- route loader / action
- ページ固有のフォーム
- まだ再利用が見えていない状態管理

### `widgets`

複数ページで使う大きな UI ブロックやレイアウト単位に置く。

- ヘッダー
- サイドバー
- ダッシュボードの大きなパネル
- 複数の features / entities を組み合わせた再利用ブロック

再利用しないなら page 内に置く。

### `features`

ユーザーに価値を出す再利用可能な操作に置く。

- ログイン
- いいね
- コメント投稿
- 商品をカートに追加
- フィルタ条件を変更

「ユーザーが何をしたいか」で命名する。

### `entities`

安定した業務概念の再利用ロジックに置く。

- `user`
- `article`
- `product`
- `order`

ただし乱用しない。単純 CRUD や認証トークン保存のためだけに entity を作らない。

### `shared`

ビジネス文脈に依らない基盤や横断的な再利用に置く。

- API クライアント
- UI キット
- 環境設定
- 日付や文字列などの焦点が明確な内部ライブラリ
- ルート定数
- 認証インフラ

## Segment Guide

### `ui`

- コンポーネント
- 表示専用整形
- 小さな UI 向け hook
- スタイル

### `api`

- request function
- DTO
- mapper
- response schema
- query / mutation の入出力

### `model`

- 状態
- バリデーション
- ドメインロジック
- selector
- local persistence

### `lib`

- そのスライスや共有基盤のための小さな内部ライブラリ
- 汎用 `utils` ではなく目的が分かる名前で切る

### `config`

- feature flag
- 環境依存設定
- 定数群のうち設定として扱うべきもの

## Default Heuristics

- 迷ったら `pages` / `widgets` / `features` の最も局所な場所から始める。
- 迷ったら `entities` を作らない。業務概念として再利用が明確になってから抽出する。
- 迷ったら API リクエストは `shared/api` から始める。明確に局所ならスライスの `api` に置く。
- 迷ったら認証データは `shared/auth` か `shared/api` に置く。
- 迷ったら型は使う場所の近くに置く。`shared/types` や `types.ts` 集約は避ける。

## Required Checks

実装やレビューでは必ず確認する。

- レイヤー違反 import がないか
- 同一レイヤーの sibling slice を直接 import していないか
- 汎用名フォルダやファイルが増えていないか
- 公開 API を飛ばした直接 import がないか
- entity 抽出が早すぎないか
- shared が「何でも置き場」になっていないか

## When Unsure

次のどちらかで進める。

- まず最小の局所配置で実装し、再利用が 2 回以上見えた時点で抽出する
- 2 つ以上の有力候補がある場合は、候補ごとの責務・再利用範囲・依存方向を比較してから実装する

## Reference

迷いやすい配置判断と具体例は [REFERENCE.md](REFERENCE.md) を参照する。
