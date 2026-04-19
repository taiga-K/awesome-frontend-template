# awesome-frontend-template

## 概要

フロントエンド開発用のテンプレートリポジトリです。

## FSD Linter

Feature-Sliced Design の構成チェック用に `steiger` を導入しています。

### セットアップ

```bash
npm install
```

### 実行

```bash
npm run lint:fsd
```

監視モード:

```bash
npm run lint:fsd:watch
```

設定ファイルは `steiger.config.js` にあります。Lint 対象は `src` ディレクトリです。
