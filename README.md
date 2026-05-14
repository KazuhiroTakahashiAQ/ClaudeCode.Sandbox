# generate-rules

バックエンドプロジェクトを解析し、Claude Code 向けのプロジェクト固有ルール（`.claude/rules/`）を自動生成する Skill。

---

## 構成

```
.claude/
└── skills/
    └── generate-rules/
        └── SKILL.md   # Skill 本体
```

生成されるファイル：

```
.claude/rules/
├── 00_overview.md          # 技術スタック・アプリ概要
├── 01_directory.md         # ディレクトリ構成（ツリー＋役割）
├── 02_architecture.md      # コンポーネント構成・依存の方向
├── 03_coding_standards.md  # フォーマット・命名規則
└── 04_testing_standards.md # テスト実行コマンド・配置ルール
```

---

## インストール

### Claude Code

`generate-rules` フォルダをプロジェクトの `.claude/skills/` 以下に配置する。

```bash
# このリポジトリをクローンしてコピーする場合
cp -r generate-rules /path/to/your-project/.claude/skills/
```

配置後の構成：

```
your-project/
└── .claude/
    └── skills/
        └── generate-rules/
            └── SKILL.md
```

### Claude.ai

1. `generate-rules` フォルダを ZIP 圧縮する
2. Claude.ai → 設定 → Capabilities → Skills →「Upload skill」
3. ZIP ファイルをアップロードして有効化

---

## 使い方

ルールを生成したいプロジェクトのルートで Claude Code を起動し、以下のように話しかける。

```
/generate-rules
```

または自然言語でも起動できる：

```
rulesを生成して
プロジェクトのルールを作って
```

---

## 動作の流れ

```
1. プロジェクトをスキャン
   └── 依存関係ファイル・ディレクトリ構成・コマンド定義・テスト構成を読み取る

2. 不整合・欠落を確認
   └── テスト未検出・コマンド矛盾など、判断が必要な場合はユーザーに確認

3. .claude/rules/ を生成
   └── 読み取れた事実のみを記載。不明な箇所は TODO として残す

4. 完了報告
   └── 生成ファイル一覧と、TODO が残っている箇所を列挙
```

---

## 生成されるルールの内容

各ファイルには「このプロジェクトで読み取れた事実」だけを書く。  
一般論や汎用アドバイスは含まれない。

| ファイル | 記載内容 |
|---|---|
| `00_overview.md` | 言語・FW・DBなど技術スタック |
| `01_directory.md` | ツリー形式のディレクトリ構成と各フォルダの役割 |
| `02_architecture.md` | レイヤー構成・依存方向・禁止パターン |
| `03_coding_standards.md` | リンター設定・命名規則 |
| `04_testing_standards.md` | テスト実行コマンド・ファイル配置ルール |

読み取れなかった項目は `<!-- TODO: 確認して記入 -->` として残る。  
生成後にチームで確認・加筆することを想定している。

---

## 対応言語・FW

依存関係ファイルが存在すれば言語・FWを問わず動作する。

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

---

## 注意事項

- 生成は既存の `.claude/rules/` を**上書き**する
- 既存ルールを更新したい場合も同じコマンドで再実行できる
- `<!-- TODO -->` が残っている箇所はチームで内容を確認・記入すること
