---
name: generate-frontend-rules
description: フロントエンドプロジェクトを読み取り .claude/rules/ 配下にルールファイルを生成・更新する。「フロントのrulesを生成して」「FEのルールを作って」「/generate-frontend-rules」と言われたときに使用する。React・Vue・Svelte・Angular・Next.js・Nuxt など SPA/SSR フレームワーク全般に対応。
---

# generate-frontend-rules

現在のフロントエンドプロジェクトを読み取り、`.claude/rules/` 配下に6つのルールファイルを生成する。

## Step 1: プロジェクトをスキャンする

存在するファイルだけを読む。

**依存関係・設定ファイル**

```bash
find . -maxdepth 2 \( \
  -name "package.json" -o -name "tsconfig.json" -o \
  -name "next.config.*" -o -name "nuxt.config.*" -o \
  -name "vite.config.*" -o -name "astro.config.*" -o \
  -name "remix.config.*" -o -name "svelte.config.*" -o \
  -name "angular.json" -o -name "vue.config.*" \
\) -not -path "*/node_modules/*"
```

`package.json` から以下を読み取る：
- フレームワーク（react / vue / svelte / @angular/core / next / nuxt / astro / remix）
- 状態管理（redux / zustand / jotai / recoil / pinia / mobx）
- データフェッチ（@tanstack/react-query / swr / apollo / urql / axios）
- フォーム（react-hook-form / formik / vee-validate）
- UIライブラリ（@mui / @chakra-ui / shadcn / antd / vuetify / mantine など）

**スタイリング設定**

```bash
find . -maxdepth 2 \( \
  -name "tailwind.config.*" -o -name "postcss.config.*" -o \
  -name "*.module.css" -o -name "*.module.scss" \
\) -not -path "*/node_modules/*" | head -20
```

CSS Modules / Tailwind / styled-components / emotion / Sass のどれを使っているか判定。

**Lint・フォーマット設定**

- `.eslintrc.*` / `eslint.config.*`
- `.prettierrc.*` / `prettier.config.*`
- `biome.json`

**テスト・Storybook 設定**

- `jest.config.*` / `vitest.config.*`
- `playwright.config.*` / `cypress.config.*`
- `.storybook/`

**ディレクトリ構造**

```bash
find . -maxdepth 4 -type d \
  -not -path "*/\.*" \
  -not -path "*/node_modules*" \
  -not -path "*/dist*" \
  -not -path "*/build*" \
  -not -path "*/.next*" \
  -not -path "*/.nuxt*" \
  | sort
```

`components/` `pages/` `app/` `hooks/` `stores/` `lib/` `styles/` `types/` `public/` などの配置を把握する。

**コマンド定義**

`package.json` の `scripts` セクション（`dev` / `build` / `test` / `lint` / `format` / `typecheck`）。

---

## Step 2: 不整合・欠落を確認する

以下を検出したらユーザーに確認を取ってから進む。

| 検出内容 | 確認メッセージ例 |
|---|---|
| テスト設定・テストファイルが見つからない | 「テストが見当たりませんでした。`05_testing_standards.md` はTODOのみにしますか？」 |
| スタイリング手法が混在（Tailwind と CSS Modules が共存等） | 「Tailwind と CSS Modules が混在しています。標準とする手法はどちらですか？」 |
| 状態管理ライブラリが複数（Redux + Zustand 等） | 「Redux と Zustand が両方インストールされています。使い分けのルールはありますか？」 |
| `pages/` と `app/` が両方ある（Next.js 移行中） | 「Pages Router と App Router が併存しています。新規追加はどちらに置きますか？」 |
| コンポーネントの配置が一貫していない（`components/` 直下と `features/*/components/` の混在等） | 「コンポーネント配置に複数パターンがあります。標準配置はどれですか？」 |

---

## Step 3: ルールファイルを生成する

`.claude/rules/` を作成し、以下の6ファイルを生成する。

**書き方の原則**

- 読み取った事実だけを書く
- 不明な項目は `<!-- TODO: 確認して記入 -->` を置く
- 1ファイルあたり30〜60行を目安にする

---

### `00_overview.md`

```markdown
# プロジェクト概要

## 技術スタック
- フレームワーク: （Next.js 15 / Vue 3 など）
- 言語: TypeScript / JavaScript
- ビルドツール: （Vite / Turbopack / webpack）
- パッケージマネージャ: （npm / pnpm / yarn / bun）
- UIライブラリ: （読み取った値、なければ省略）

## アプリケーションの役割
<!-- TODO: このアプリが何をするものか1〜2行で記入 -->
```

---

### `01_directory.md`

```markdown
# ディレクトリ構成

（ツリー形式で記述。各ディレクトリに役割を1行で付ける）

例:
src/
├── app/           # ルーティング（App Router）
├── components/    # 共通コンポーネント
├── features/      # 機能単位のコンポーネント・ロジック
├── hooks/         # カスタムフック
├── lib/           # 汎用ユーティリティ
└── styles/        # グローバルスタイル

## 新規ファイルを置く場所の判断基準
- 機能横断で再利用: `components/`
- 特定機能専用: `features/<feature>/components/`
- ロジックのみ: `hooks/` または `lib/`
<!-- 読み取れなければ TODO -->
```

---

### `02_architecture.md`

```markdown
# アーキテクチャ

## ルーティング
（file-based / declarative どちらか、設定ファイルを参照）

## 状態管理
- グローバル: （Zustand / Redux など、検出した値）
- サーバー状態: （React Query / SWR など）
- ローカル: useState / useReducer

## データフェッチ
（API クライアントの実装場所と方針）

## 禁止パターン
<!-- TODO: 例）コンポーネントから直接 fetch しない、など -->
```

---

### `03_component_design.md`

```markdown
# コンポーネント設計

## 命名・配置
- ファイル名: （PascalCase.tsx / kebab-case.vue など、既存から読み取る）
- 1ファイル1コンポーネント / 同階層に test・style を併置

## Props・型定義
（TypeScript の `Props` interface or `type` の使い分け）

## サーバー / クライアントの分け方
（Next.js App Router の場合、"use client" の付与基準）

## スタイリング手法
- 主要: （Tailwind / CSS Modules / styled-components など）
- 例外的に使うもの: （あれば記述）

<!-- TODO: 命名・粒度の独自ルールがあれば記入 -->
```

---

### `04_coding_standards.md`

```markdown
# コーディング規約

## Lint・フォーマット
- ESLint: 設定ファイルの場所と主要ルール
- Prettier / Biome: 設定値

## TypeScript
- `strict`: （tsconfig から読み取った値）
- `any` の扱い: <!-- TODO -->

## import 順序
（ESLint設定から読み取れる場合は記述）

## 命名
- コンポーネント: PascalCase
- フック: `use*` プレフィックス
- 定数: UPPER_SNAKE_CASE
<!-- 既存コードから読み取れる例外があれば記入 -->
```

---

### `05_testing_standards.md`

```markdown
# テスト

## テストの種類と配置
- 単体: （Jest / Vitest、`*.test.ts` の配置場所）
- E2E: （Playwright / Cypress、配置場所）
- コンポーネント: Storybook の有無

## 実行コマンド
（package.json scripts から読み取った値）

## 方針
- どのレイヤーまで単体テストを書くか
- モック方針（MSW など使っていれば記述）
<!-- TODO: カバレッジ基準があれば記入 -->
```

---

## Step 4: 完了報告

```
✅ .claude/rules/ を生成しました（フロントエンド版）

生成ファイル:
  - 00_overview.md
  - 01_directory.md
  - 02_architecture.md
  - 03_component_design.md
  - 04_coding_standards.md
  - 05_testing_standards.md

要確認（TODO が残っている箇所）:
  - （TODO を含むファイル名と内容を列挙）
```
