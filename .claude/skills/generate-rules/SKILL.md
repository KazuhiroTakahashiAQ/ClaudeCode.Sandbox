---
name: generate-rules
description: プロジェクトを読み取り .claude/rules/ 配下にルールファイルを生成・更新する。「rulesを生成して」「プロジェクトのルールを作って」「/generate-rules」と言われたときに使用する。既存ルールの更新・追記にも対応する。
---

# generate-rules

現在のプロジェクトを読み取り、`.claude/rules/` 配下に5つのルールファイルを生成する。

## Step 1: プロジェクトをスキャンする

存在するファイルだけを読む。存在しないファイルはスキップする。

**依存関係・設定ファイル（言語・FWを問わず検出）**

```bash
find . -maxdepth 2 \( \
  -name "pyproject.toml" -o -name "setup.py" -o -name "requirements.txt" -o \
  -name "package.json" -o -name "go.mod" -o -name "Cargo.toml" -o \
  -name "pom.xml" -o -name "build.gradle" -o -name "Gemfile" -o \
  -name "composer.json" -o -name "mix.exs" -o -name "*.cabal" \
\) -not -path "*/node_modules/*" -not -path "*/.venv/*"
```

見つかったファイルから言語・FW・主要ライブラリを読み取る。

**ディレクトリ構造**

```bash
find . -maxdepth 3 \
  -not -path "*/\.*" \
  -not -path "*/node_modules/*" \
  -not -path "*/__pycache__/*" \
  -not -path "*/.venv/*" \
  -not -path "*/venv/*" \
  -not -path "*/dist/*" \
  -not -path "*/build/*" \
  -not -path "*/target/*" \
  -not -path "*/vendor/*" \
  | sort
```

**コマンド定義（存在するものだけ読む）**

- `Makefile`
- `Taskfile.yml` / `Taskfile.yaml`
- `package.json` の `scripts` セクション
- `justfile`

**テスト構成（存在するものだけ読む）**

- テスト設定ファイル（`pytest.ini`・`jest.config.*`・`vitest.config.*`・`phpunit.xml` 等）
- テストディレクトリの場所と構成

**既存ドキュメント（存在するものだけ読む）**

- `README.md` / `README`
- `CONTRIBUTING.md`

---

## Step 2: 不整合・欠落を確認する

スキャン後、以下の状態を検出したらユーザーに確認を取ってから進む。

**確認が必要なケース**

| 検出内容 | 確認メッセージ例 |
|---|---|
| テストディレクトリ・設定が見つからない | 「テストが見当たりませんでした。`04_testing_standards.md` はTODOのみにしますか？それとも省略しますか？」 |
| コマンド定義ファイルが複数あり内容が重複・矛盾している | 「MakefileとTaskfileの両方にビルドコマンドがあります。どちらを正として記載しますか？」 |
| ソースコードのディレクトリ構成から一貫したパターンが読み取れない | 「ディレクトリ構成から配置ルールが読み取れませんでした。`01_directory.md` はスキャン結果のみ記載してよいですか？」 |

確認後、ユーザーの回答に従って生成を続ける。

---

## Step 3: ルールファイルを生成する

`.claude/rules/` ディレクトリを作成し、以下の5ファイルを生成する。

**書き方の原則**

- 読み取った事実だけを書く。一般論・汎用アドバイスは書かない
- 読み取れなかった項目は `<!-- TODO: 確認して記入 -->` を置く
- 1ファイルあたり30〜60行を目安にする

---

### `00_overview.md`

```markdown
# プロジェクト概要

## 技術スタック
- 言語/バージョン: （読み取った値）
- フレームワーク: （読み取った値、なければ省略）
- DB: （読み取った値、不明なら TODO）
- 主要ライブラリ: （読み取った値）

## アプリケーションの役割
<!-- TODO: このアプリが何をするものか1〜2行で記入 -->
```

---

### `01_directory.md`

```markdown
# ディレクトリ構成

（find結果をもとにツリー形式で記述。各ディレクトリに役割を1行で付ける）

## 新規ファイルを置く場所の判断基準
（構成から読み取れるルールを記述。不明なら TODO）
```

---

### `02_architecture.md`

```markdown
# アーキテクチャ

## コンポーネント構成
（ディレクトリ・ファイル構成から推定して記述）

## 依存の方向
（import関係や命名から読み取れる場合は記述。不明なら TODO）

## 禁止パターン
<!-- TODO: レイヤー違反など、やってはいけない実装パターンを記入 -->
```

---

### `03_coding_standards.md`

```markdown
# コーディング規約

## フォーマット・リント
（設定ファイルから読み取った内容を記述）

## 命名規則
（既存コードから読み取れる場合は記述。不明なら TODO）

<!-- TODO: プロジェクト固有のルールがあれば記入 -->
```

---

### `04_testing_standards.md`

```markdown
# テスト

## テスト実行コマンド
（Makefile・package.json scripts 等から読み取った値を記述）

## テストの配置
（テストディレクトリの構成から記述）

## 方針
（設定ファイルから読み取れる内容を記述。不明なら TODO）
```

---

## Step 4: 完了報告

```
✅ .claude/rules/ を生成しました

生成ファイル:
  - 00_overview.md
  - 01_directory.md
  - 02_architecture.md
  - 03_coding_standards.md
  - 04_testing_standards.md

要確認（TODO が残っている箇所）:
  - （TODO を含むファイル名と内容を列挙）
```
