# dotfiles

個人用の dotfiles 設定集です。Zsh、Vim、Wezterm、その他開発ツールの設定ファイルを管理しています。

## 主要な設定ファイル

- `.zshrc`: Zsh の設定（zplug、キーバインド、各種言語環境）
- `wezterm.lua`: Wezterm ターミナルエミュレータの設定（宇宙火星風テーマ）
- `vimrc`: Vim エディタの設定
- `base_aliases`: シェルエイリアスの定義
- `.tmux.conf`: tmux の設定
- `atuin.toml`: atuin（シェル履歴管理）の設定
- `.myclirc`: mycli の設定

## セットアップ

### 基本的なシンボリックリンクの作成

```bash
# Zsh（エイリアスは .zshrc から ~/.aliases として読み込む）
ln -s $PWD/.zshrc $HOME/.zshrc
ln -s $PWD/base_aliases $HOME/.aliases

# tmux
ln -s $PWD/.tmux.conf $HOME/.tmux.conf

# Vim
ln -s $PWD/vimrc $HOME/.vimrc

# Wezterm
mkdir -p $HOME/.config/wezterm
ln -s $PWD/wezterm.lua $HOME/.config/wezterm/wezterm.lua

# atuin
mkdir -p $HOME/.config/atuin
ln -s $PWD/atuin.toml $HOME/.config/atuin/config.toml

# mycli
ln -s $PWD/.myclirc $HOME/.myclirc
```

### Vim プラグインのインストール

シンボリックリンク作成後、Vim を起動して以下のコマンドを実行してください：

```vim
:call dein#install()
```

### Rust クレートのインストール

```bash
./install-crate.sh
```

以下のツールがインストールされます：
- bat（cat の代替）
- jaq（jq の代替）
- atuin（履歴管理）
- just（タスクランナー）
- cargo-generate
- cargo-pretty-build（cargo pretty：ビルド/テストの進捗表示）

### 外部ライブラリのインストール

```bash
./install-libraries.sh
```

以下がインストールされます：
- Scala CLI
- AWS EKS CLI (eksctl)
- Helm
- Stripe CLI
- PostgreSQL クライアント
- Shell 開発ツール（shellcheck、shfmt）
- データベース CLI（mycli、pgcli）
- zoxide（cd の代替）
- fzf（あいまい検索）
- eza（ls の代替、`ll` エイリアスで使用）
- ripgrep（grep の代替）
- lazygit（git の TUI）
- yazi（ファイルマネージャ）

### bun のインストール

```bash
./install-bun.sh
```

bun（JavaScript/TypeScript ランタイム）がインストールされます。

### 通知音のインストール

```bash
./install-notify-sound.sh
```

Wezterm のベル（Claude Code のタスク完了時など）で鳴らす通知音を `sounds/notify.mp3` に配置します。
音源は Slack.app から複製するため、リポジトリには含めていません（Slack 社の著作物であり、このリポジトリは公開されているため）。
別の音を使いたい場合は、任意の mp3 を `sounds/notify.mp3` として置いてください。

## アーキテクチャ

### 環境管理
- 複数言語環境の管理（pyenv、nodenv、jenv、asdf、SDKMAN）
- Rust ツールチェーンのサポート
- Homebrew ベースのツール管理

### シェル設定
- zplug によるプラグイン管理
- atuin による高度な履歴管理

### ターミナル設定
- Wezterm で宇宙火星風ファンタジーサイバーパンクテーマを実装
- Cica フォントの使用

## 重要なパス設定

- `/usr/local/opt/libpq/bin`: PostgreSQL クライアント
- `/opt/homebrew/opt/mysql-client/bin`: MySQL クライアント
- `/opt/homebrew/opt/openjdk@17/bin`: OpenJDK 17
- `$HOME/.cargo/bin`: Rust ツール
- `$HOME/.local/bin`: Poetry など Python ツール

## 対応言語とツール

- **Rust**: cargo、各種 Rust クレート
- **Python**: pyenv、poetry
- **Node.js**: nodenv
- **Java**: jenv、SDKMAN
- **Scala**: Scala CLI
- **Shell**: shellcheck、shfmt
- **Infrastructure**: AWS CLI、kubectl、helm、terraform

## フォント

- [Cica](https://github.com/miiton/Cica)
