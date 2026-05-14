# generate-rules / generate-frontend-rules

プロジェクトを解析し、Claude Code 向けのプロジェクト固有ルール（`.claude/rules/`）を自動生成する Skill 集。  
バックエンド版とフロントエンド版の2つを用意。

---

## 構成

```
.claude/
└── skills/
    ├── generate-rules/              # バックエンド版
    │   └── SKILL.md
    └── generate-frontend-rules/     # フロントエンド版
        └── SKILL.md
```

---

## 使い分け

| Skill | 対象 | 主な検出対象 |
|---|---|---|
| `generate-rules` | バックエンド | Python / Go / Rust / Java / Ruby / PHP / Elixir など |
| `generate-frontend-rules` | フロントエンド | React / Vue / Svelte / Angular / Next.js / Nuxt / Astro など |

フルスタックなプロジェクトの場合は両方を実行する（`.claude/rules/` の同名ファイルは後から実行した方で上書きされるので注意）。

---

## 生成されるファイル

### バックエンド版（`generate-rules`）

```
.claude/rules/
├── 00_overview.md          # 技術スタック・アプリ概要
├── 01_directory.md         # ディレクトリ構成（ツリー＋役割）
├── 02_architecture.md      # コンポーネント構成・依存の方向
├── 03_coding_standards.md  # フォーマット・命名規則
└── 04_testing_standards.md # テスト実行コマンド・配置ルール
```

### フロントエンド版（`generate-frontend-rules`）

```
.claude/rules/
├── 00_overview.md            # フレームワーク・ビルドツール
├── 01_directory.md           # ディレクトリ構成
├── 02_architecture.md        # ルーティング・状態管理・データフェッチ
├── 03_component_design.md    # コンポーネント設計・スタイリング
├── 04_coding_standards.md    # ESLint / Prettier・命名規則
└── 05_testing_standards.md   # 単体・E2E・Storybook
```

---

## インストール

### Claude Code

スキルフォルダをプロジェクトの `.claude/skills/` 以下に配置する。

```bash
cp -r generate-rules           /path/to/your-project/.claude/skills/
cp -r generate-frontend-rules  /path/to/your-project/.claude/skills/
```

### Claude.ai

各スキルフォルダを個別に ZIP 圧縮し、Claude.ai → 設定 → Capabilities → Skills →「Upload skill」からアップロード。

---

## 使い方

ルールを生成したいプロジェクトのルートで Claude Code を起動し、以下のいずれかで呼び出す。

```
/generate-rules              # バックエンド版
/generate-frontend-rules     # フロントエンド版
```

自然言語でも起動できる：

```
rulesを生成して               → generate-rules
フロントのルールを作って       → generate-frontend-rules
```

---

## 動作の流れ（両Skill共通）

```
1. プロジェクトをスキャン
   └── 依存関係ファイル・ディレクトリ構成・コマンド定義・テスト構成を読み取る

2. 不整合・欠落を確認
   └── 判断が必要な場合はユーザーに確認
       例）テストが見つからない / スタイリング手法の混在 / 状態管理ライブラリの併存

3. .claude/rules/ を生成
   └── 読み取れた事実のみを記載。不明な箇所は TODO として残す

4. 完了報告
   └── 生成ファイル一覧と、TODO が残っている箇所を列挙
```

---

## 対応技術

### バックエンド

| ファイル | 対応言語/FW |
|---|---|
| `pyproject.toml` / `requirements.txt` | Python |
| `package.json` | Node.js / TypeScript |
| `go.mod` | Go |
| `Cargo.toml` | Rust |
| `pom.xml` / `build.gradle` | Java / Kotlin |
| `Gemfile` | Ruby |
| `composer.json` | PHP |
| `mix.exs` | Elixir |

### フロントエンド

| 設定ファイル | 対応FW |
|---|---|
| `next.config.*` | Next.js |
| `nuxt.config.*` | Nuxt |
| `vite.config.*` | Vite ベース（React / Vue / Svelte / Solid） |
| `astro.config.*` | Astro |
| `remix.config.*` | Remix |
| `svelte.config.*` | SvelteKit |
| `angular.json` | Angular |

加えて、`package.json` の dependencies から状態管理・データフェッチ・UI ライブラリ・スタイリング手法を自動判定する。

---

## 注意事項

- 生成は既存の `.claude/rules/` を**上書き**する
- 既存ルールを更新したい場合も同じコマンドで再実行できる
- `<!-- TODO -->` が残っている箇所はチームで内容を確認・記入すること
- BE/FE 両方を1つのプロジェクトで使う場合、後から実行した方が同名ファイルを上書きするため、運用ルールを決めること（例: モノレポでは `apps/api/.claude/rules/` と `apps/web/.claude/rules/` に分ける）
