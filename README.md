# dotfiles

[dotfile-installer](https://github.com/knokmki612/dotfile-installer) で管理している個人用の設定ファイルです。

## Windows

Windows では先にホスト側をセットアップします。Git や WSL が未導入でも、
ブラウザーで [configure.winget](configure.winget) と [scoopfile.json](scoopfile.json)
を同じフォルダーにダウンロードできます。

1. 保存先で PowerShell を開き、Git と WSL を含むアプリを導入します。

   ```powershell
   winget configure -f .\configure.winget
   ```

2. [Scoop](https://scoop.sh/) を導入し、同じフォルダーで新しい PowerShell を
   開いて実行します。セーブデータなど `~/scoop/persist` の内容は別途復元します。

   ```powershell
   scoop import .\scoopfile.json
   ```

3. WSL で使う Linux ディストリビューションが未導入なら、管理者権限の
   PowerShell でインストールします。以下は Debian の例です。

   ```powershell
   wsl --install -d Debian
   ```

   再起動を求められたら再起動し、ディストリビューションを起動して
   ユーザーを作成します。以降は Linux 側のホームディレクトリで作業します。

## Linux / WSL

### 前提条件

Linux 側に `git`、`curl`、POSIX 互換シェルを用意します。その他の開発ツールは mise で導入します。

### 設定ファイルの配置

1. [mise](https://mise.jdx.dev/) を `~/.local/bin` にインストールします。
   `bashrc` はこの場所の mise を有効にします。

   ```sh
   curl https://mise.run | sh
   ```

2. リポジトリをクローンし、dotfile-installer で設定ファイルへのリンクを作成します。
   mise の設定ファイルもリンクの対象なので、初回は `mise exec` で直接実行します。

   ```sh
   git clone https://github.com/knokmki612/dotfiles.git
   cd dotfiles
   ~/.local/bin/mise exec github:knokmki612/dotfile-installer@1.4.0 -- dotfile-installer
   ```

   2 回目以降は、リポジトリのルートで `dotfile-installer` を実行するだけで
   リンクを再作成できます。

dotfile-installer はリポジトリ内の各ファイルに対し、相対パスの先頭に
`.` を付けてホームディレクトリにシンボリックリンクを作成します。
例えば `bashrc` は `~/.bashrc`、`config/mise/config.toml` は
`~/.config/mise/config.toml` になります。

全端末でリンク対象から除外するパスは [`.dotfileignore`](.dotfileignore) に、
端末固有の除外パスは `~/.dotfileignore` に記載します。

### 開発環境のセットアップ

1. `config/mise/config.toml` で指定したバージョンのツールをインストールします。
   バージョン指定は Renovate で更新します。

   ```sh
   mise install
   ```

2. AI エージェントの設定（ルール、サブエージェント、権限）を生成し、
   スキルと Claude Code のプラグインをインストールします。

   ```sh
   mise run setup-agentic-ai
   mise run setup-agent-skills
   mise run setup-claude-plugins
   ```

## 主なファイルとディレクトリ

- `bashrc`、`profile`、`xprofile` — シェルと X セッションの設定
- `config/` — mise、bspwm、sxhkd などの XDG 設定（`~/.config/`）
- `config/agentic-ai/` — rulesync で Claude Code、Codex、Copilot、OpenCode の設定を生成するためのファイル。
  Claude Code と OpenCode の権限は `.rulesync/permissions.jsonc` で定義します。
- `claude/settings.override.json` — Claude Code のフック設定。
  `bashrc` が `~/.claude/settings.json` に統合します。フックのスクリプトは `claude/hooks/` にあります。
- `local/bin/` — ユーティリティスクリプト（`~/.local/bin/`）
- `var/app/` — Flatpak 版 VS Code の設定
