# CLAUDE.md

このファイルは、Claude Code (claude.ai/code) がこのリポジトリのコードを扱う際のガイダンスを提供します。

## リポジトリの概要

GPT-5/GPT-5.2 が単一プロンプトから生成したデモアプリのショーケース。静的 HTML アプリ (`apps/`) と、それらをギャラリー表示する Next.js フロントエンドの2層構成。外部コントリビューションは受け付けていない。

## コマンド

```bash
# 開発 (front-end/ で実行)
cd front-end
npm install
npm run dev          # copy-docs.mjs を実行後、next dev --turbopack (localhost:3000)

# ビルド & リント
npm run build        # prebuild (copy-docs.mjs) 実行後、next build
npm run lint         # next lint (ESLint 9)
```

## アーキテクチャ

### リポジトリ構成

- **`examples/`** — YAML メタデータファイル（デモごとに1ファイル）。各 YAML は `id`、`title`、`prompt`、`tags`、`screenshot_url` を持つ。ファイル名のスラッグ（例: `tea-dunkability.yaml`）が正規 ID。
- **`apps/`** — 静的 HTML/CSS/JS アプリ（デモごとに1ディレクトリ）。生成された実際の出力で、iframe 経由で配信される。
- **`front-end/`** — Next.js 15 (App Router, Turbopack) ギャラリーアプリケーション。

### フロントエンドのデータフロー

1. **ビルド時コピー**: `scripts/copy-docs.mjs` が `apps/` の全サブディレクトリを `front-end/public/` にコピーし、静的ファイルとして配信。`dev` と `build` の前に自動実行される。
2. **YAML 読み込み**: `lib/load-yaml.ts` が `examples/` 配下の全 `*.yaml` ファイルを検出。`lib/code-examples.ts` がそれらを `CodeExample` オブジェクトにパースし、ポスター URL (CDN)、iframe URL (`/` 相対)、タグを付与。
3. **静的レンダリング**: ホームページ (`app/page.tsx`) は `force-static` を使用し、サーバーサイドで `loadApps()` を呼び出す。結果は `AppGrid`（クライアントコンポーネント）に渡され、`AppCard` コンポーネントとモーダルプレビュー (`AppModal`) がレンダリングされる。

### 新しいサンプルの追加方法

1. `examples/<slug>.yaml` を作成し、`id`、`title`、`prompt`、`tags` を記述。
2. 生成したアプリファイルを `apps/<slug>/` に配置（`index.html` が必須）。
3. 次回の build/dev で自動的に反映される。

### UI レイヤー

shadcn/ui コンポーネント (`front-end/components/ui/`)、Radix プリミティブ、Tailwind CSS v4 で構築。

## 遵守すること
- ソースコードのコメントは日本語で書いてください。
- TypeScriptのクラスを使わないこと。
- 既存のディレクトリ構成・命名・状態管理の流儀に揃えること
