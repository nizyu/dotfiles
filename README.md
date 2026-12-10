# dotfiles

Chezmoi や Mise を利用した開発環境構築用のリポジトリ。

## 初期セットアップ手順

### 1. Chezmoi のインストール

#### Mac

Mac では **Homebrew** と **Mise**（brew でのインストール想定）が既にインストールされていることを前提としています。Mise で chezmoi をインストールします。

```bash
mise use -g chezmoi
```

#### Linux (Ubuntu, Arch, etc...)

Linux では後続のセットアップスクリプトが Mise や基本パッケージのインストールを自動で行います。まず Chezmoi バイナリをインストールします。

```bash
sh -c "$(curl -fsLS get.chezmoi.io)"
```

### 2. 初期化と設定の適用

リポジトリを指定して Chezmoi を初期化・適用します（Linux でバイナリをカレントディレクトリにダウンロードした場合は `./bin/chezmoi` を使用してください）。

```bash
chezmoi init --apply https://github.com/nizyu/dotfiles.git
```

実行時に以下の初期設定項目の入力が求められます。

- **`email`**: Git などで使用するメールアドレス
- **`profile`**: 利用環境の区分（Mise で導入する AI Agent ツールを切り替えます）
  - `private`: 個人環境向け（`npm:@openai/codex`、`aqua:google-antigravity/antigravity-cli`）
  - `work`: 会社環境向け（`aqua:anthropics/claude-code`）

適用後、OS ごとのパッケージ導入と `mise install` が自動で実行されます。

## 管理・運用

設定を追加・変更する場合は、Chezmoi のコマンドを使用します。

- 設定の追加: `chezmoi add ~/.config/xxx`
- 設定の編集: `chezmoi edit ~/.zshrc`
- 変更の適用: `chezmoi apply`
- 初期設定（`email` / `profile`）の再設定: `chezmoi init --prompt --apply`
- リポジトリへの反映: `chezmoi cd` して git manage
