# プロジェクト概要・基本方針
- **概要:** [システムの概要・目的を1〜2行で記載]
- **言語・FW:** [使用言語・フレームワークを記載]
- **ビルド:** Gradle (マルチプロジェクト構成)
- **テスト:** [テストフレームワークを記載]
- 回答、コード内コメント、レビュー指摘はすべて日本語で記述すること。

## サブプロジェクト構成と依存ルール
実装・テスト・レビュー時は以下の責務と依存方向を厳守すること（許可された方向以外の参照は禁止）。

| サブプロジェクト | 責務 | 依存許可 |
|---|---|---|
| `:domain` | ビジネスロジック、エンティティ、リポジトリIF | なし |
| `:application` | ユースケース、トランザクション制御 | `:domain` |
| `:infrastructure` | DBアクセス実装、外部API連携 | `:domain`, `:application` |
| `:presentation` | Controller、リクエスト/レスポンス定義 | `:application`, `:domain` |

※全モジュール構成の詳細は `settings.gradle.kts`（または `settings.gradle`）を参照すること。

## コマンド実行ルール
- **Git (`--no-pager` の位置):** 出力を伴うGitコマンド（`diff`, `log`, `show` 等）は必ず `--no-pager` を付与し、**`git` の直後（サブコマンドの前）**に配置すること。
  - ❌ `git diff --no-pager` / `git log --no-pager`
  - ⭕ `git --no-pager diff` / `git --no-pager log -n 5`
- **Gradle:** テストやビルドは `./gradlew` を使用すること（例: `./gradlew test`、`./gradlew :domain:test`）。

## タスク別スキルの適用ルール
以下の作業を行う際は、**作業前に必ず該当の `SKILL.md` を読み込み、手順と観点に従うこと。** 実行時は冒頭で「`〇〇/SKILL.md` を確認しました」と報告すること。

| 作業内容（トリガー） | スキルファイル |
|---|---|
| テストクラスの作成・修正・ケース追加 | `.github/skills/[テスト用フォルダ名]/SKILL.md` |
| コードレビュー・差分チェック | `.github/skills/[レビュー用フォルダ名]/SKILL.md` |
