# macOS と WSL Ubuntu の Nix 移行計画

## 概要

### 現在の状態（2026-12-11）

macOSの`~/.hermes/config.yaml`は通常ファイルとして手動管理する。`hosts/macos.nix`ではこのファイルの配置宣言を行わず、Git管理ソースを適用しない。macOSの他のHermes設定宣言は維持する。WSLではHermes YAMLのHome Manager宣言だけが移行済みだが、適用・実機状態は未検証である。

更新したmacOS宣言を含むNix-only temporary snapshotで`nix flake check --offline --no-write-lock-file`とmacOS activationPackage build（`--offline --no-link --no-write-lock-file`）が成功した。checkには`unknown homeManagerModules`出力warningがあった。生成generationでは`home-files/.hermes/config.yaml`は存在せず、`SOUL.md`は存在する。これはsnapshot検証であり、実repo全体のflake checkではない。Home Managerの実適用は行っていない。macOS/WSL hostのNix parseは成功し、WSL宣言の新パスは静的確認したが、WSL実機は未検証である。旧ソース、旧世代パス、復旧用の配置は維持する。

このリポジトリの設定を、macOSと実験用のWSL Ubuntuから同じソースで管理できるようにするための移行計画を記録する。

最初からすべてをNixへ置き換えず、次の構成を目標に段階的に移行する。

- macOSのユーザー環境: Home Manager
- macOSのシステム設定: Nix/nix-darwinでは管理しない
- WSL Ubuntuのユーザー環境: Home Manager
- macOSのGUIアプリ: Homebrewを継続利用
- Windows側のGUIアプリ: Windows側で管理
- 共通設定とホスト固有設定: 1つのNix Flakeで管理
- 認証情報、履歴、キャッシュ、生成ファイル: 管理対象外

ここでいう「一元管理」は、両方のOSを同じ内容にすることではない。共通部分の正本を1つにし、OS固有の差分を同じリポジトリ内で明示することを指す。

## 現在の構成

現在はGNU StowとHome Managerでパッケージごとに所有を分けている。WSLでは共通CLI・Git・Neovim・Bash・Zsh・AI設定、macOSでは共通CLI・Neovim・Zsh・lazygit・zeno・nb・termrain設定に加えてAI・GUI設定をHome Managerへ移行済みである。WSLのlazygit、zeno、nb、termrain設定は未移行である。Homebrewのパッケージ一覧は`homebrew/Brewfile`で管理している。2026-10-07にHomebrewの重複CLI 9種を削除し、`ripgrep`のみHomebrew `opencode`の依存として維持した。

主なパッケージは次のとおり。

追跡対象の共通設定ソースを`.config/nvim/`、`.config/lazygit/config.yml`、`.config/zeno/config.yml`、`.config/termrain/config.example.toml`、`.nbrc`へ集約し、プラグイン一覧を`docs/nvim-plugins.md`へ配置した。対応する旧追跡ソース48ファイルは、新配置の存在を確認して削除した。設定内容とロックファイルは変更せず、引き続きStowで管理するパッケージも変更していない。

以前の共通設定配置整理でgeneration 5となり、その後のAI・GUI切替と承認済み入力更新を経て、2026-10-19にgeneration 8が有効となった。generation 1〜8が利用可能で、最新の更新直前世代generation 7を保持している。その配置整理で変更したソース参照はNeovim、lazygit、zeno、termrainサンプル、`.nbrc`の5項目で、termrain実設定の参照は変更していない。切替後のヘッドレスNeovim起動も成功し、従来と同じ51個のプラグイン名と45個の画像フレームへのアクセスを確認した。WSLはNeovimソース参照の宣言を更新済みだが、新配置の適用・動作は未検証である。

ランタイムファイルとGit管理外のローカルファイルは従来パスを維持する。termrainの実設定は`termrain/.config/termrain/config.toml`のまま、内容を読み込まずNix storeにも取り込まない。Neovim画像も`nvim/.config/nvim/amadeus_frames`に残し、`.config/nvim/amadeus_frames`から`../../nvim/.config/nvim/amadeus_frames`へのGit管理外のローカルリンクで参照する。この画像リンクはHome Managerでは管理しない。

| パッケージ | 主な内容 | 移行候補 |
|---|---|---|
| `zsh/` | 旧Stow用`.zshrc`ソース | macOSは`modules/home/zsh/macos.zsh`、WSLはHome Managerで`~/go/bin`をPATHに追加する最小設定 |
| `.config/nvim/` | Neovimとlazy.nvimの設定（プラグイン管理はlazy.nvimを継続） | `xdg.configFile`（macOS適用済み、WSLは参照宣言更新済み・新配置の適用/動作未検証） |
| `wezterm/` | WezTerm設定 | macOSの個別leaf宣言で適用済み（旧source保持） |
| `git/` | `.gitconfig` | WSLのみHome Managerで管理。macOSでは対象外 |
| `.config/zeno/config.yml` | zeno.zsh設定 | `xdg.configFile` |
| `.nbrc` | nb設定 | `home.file` |
| `.config/claude/` | Claude Code非認証設定（旧`claude/`も保持） | macOSの`home.file`宣言で適用済み |
| `.claude/` | プロジェクト用Claude Code skills | 今回の移行対象外 |
| `ghostty/` | Ghostty設定 | macOSの個別leaf宣言で適用済み（旧source保持） |
| `herdr/` | herdr設定 | macOSの個別leaf宣言で適用済み（旧source保持） |
| `.config/opencode/` | OpenCode設定（旧`opencode/`も保持） | macOSの`xdg.configFile`宣言で適用済み |
| `.config/lazygit/config.yml` | lazygit設定（`lazygit/`にランタイムと`.gitignore`を保持） | `xdg.configFile` |
| `.config/termrain/config.example.toml` | termrainサンプル（`termrain/`にローカル実設定を保持） | `xdg.configFile` |
| `.config/codex/` | Codex設定と`launchd/`のplist（旧`codex/`も保持） | macOSの`home.file`宣言で適用済み |
| `.config/hermes/` | 共通SOUL、docs、skills（旧`hermes/`も保持） | macOSの`home.file`宣言で適用済み。Git追跡YAMLは従来パス |
| `homebrew/` | Formula、Cask、Cargo、uv、npmなど | Brewfileを維持。GUIアプリと既存のHomebrew項目を管理し、Formula整理は未決 |

Ghostty、WezTerm、herdrの追跡設定4ファイルは`.config/{ghostty,wezterm,herdr}/`へ旧sourceとバイト一致でコピーし、`hosts/macos.nix`の4個別leaf `xdg.configFile`宣言で適用済みである。GUIアプリ導入は既存のHomebrewを維持し、ディレクトリ全体は管理しない。旧ソースはWSL・他のStow利用者・復旧のため保持する。

## 現在の実装状況

`flake.nix`は`x86_64-linux`向けの`homeConfigurations."iori@wsl"`と、`aarch64-darwin`向けの`homeConfigurations."iori@macos"`を宣言する。共通モジュールは共通CLI（`bat`、`fd`、`fzf`、`gh`、`ghq`、`jq`、`lazygit`、`neovim`、`ripgrep`、`zoxide`）と、`dotfiles.nvimConfigPath`から`xdg.configFile."nvim"`へNeovim設定を配置する機能を提供する。Gitは独立モジュールで、WSLのみが従来どおり読み込む（`ghq.root = "~/src"`、既定ブランチ`main`、GitHub/Gistの認証helper、`~/.config/git/local` include）。WSLホスト設定はユーザー`iori`、ホームディレクトリ`/home/iori`、`stateVersion = "24.05"`を維持し、Neovim設定ソースをghq管理下の`/home/iori/src/github.com/iorinu/dotfiles/.config/nvim`に指定する。macOSホスト設定はユーザー`iori`、ホーム`/Users/iori`、同じstateVersion、Neovim設定ソース`/Users/iori/.dotfiles/.config/nvim`を指定し（generation 8で適用・参照確認済み）、Gitを管理しない。NeovimのVimTeXはmacOSでSkimを指定し、LinuxではVimTeXの既定設定に任せる。

Nixpkgsは`nixos-unstable`を指定し、具体的なリビジョンを`flake.lock`で固定している。WSL側では配置整理前のHome Managerの評価、ビルド、適用まで確認済みである。macOS arm64では2026-10-19にHome Managerの`iori@macos`へのswitchが成功し、generation 8が現在の世代、generation 1〜8が利用可能である。適用候補のdry-runは成功し、更新前と同じ管理対象31パスで追加・削除はなかった。`nix-command`、`flakes`（および`fetch-tree`）が有効である。CLIバージョンと限定的な隔離検証、検証制限は[2026-10-19更新適用と検証記録](#2026-10-19-更新適用と検証記録)に記録した。`~/.config/nvim`はHome Managerのリンクでリポジトリの`.config/nvim`を参照する。以前の配置整理後はヘッドレス起動に成功し、従来と同じ51個のプラグイン名と45個の画像フレームへのアクセスを確認した。以前の初期起動では23個のプラグインがロードされた。VimTeXの`view_method`は`skim`である。すべての遅延ロードプラグインの機能は未確認。以前のStowリンクは`~/.config/nvim.stow-backup`に保存されている。

macOSの`~/.config/lazygit`は実ディレクトリで、Home Managerは`xdg.configFile."lazygit/config.yml"`だけを、リポジトリの`.config/lazygit/config.yml`へのout-of-store symlinkとして管理する。Stow時代のディレクトリリンクは`~/.config/lazygit.stow-backup`に保存されている。`state.yml`と`github_pull_requests.json`はHome Manager管理外で、ライブディレクトリ内の個別リンクが元のリポジトリパスを参照している。ネイティブの`lazygit --print-config-dir`は`~/.config/lazygit`を示す。Nix版lazygit v0.65.1は実際の設定を使った一時リポジトリ上で起動し、日本語UIの表示後に`q`で終了した。設定のパーサーと実行時読み込みは確認済みだが、元のstateファイルには触れていない。

macOSではzenoの`config.yml`、`~/.nbrc`、termrainの`config.example.toml`と`config.toml`もHome Managerが個別のout-of-store symlinkとして配置する。zeno、termrainの設定ディレクトリは実ディレクトリ、`.nbrc`はHome Manager管理のリンクであり、追跡対象の3つは新配置のソース、termrainの実設定は従来の`termrain/.config/termrain/config.toml`を参照する。以前のStowリンクは`~/.config/zeno.stow-backup`、`~/.nbrc.stow-backup`、`~/.config/termrain.stow-backup`に保持している。termrainの実設定はGit管理外のローカルファイルで、内容を確認せずNix storeにも取り込んでいない（リンク先パスのみを指定）。追跡対象のzeno YAML、termrainサンプルTOML、`.nbrc`のzsh構文を確認済み。2026-10-07にzenoネイティブCLIでスニペット一覧と`gs`から`git status`への展開を確認し、nbは一時ノートブックでinit/add/show/searchを確認した。実ノート・実`.nbrc`を使ったノート操作、ZLE統合と補完UIは未確認。termrain実設定の内容・構文とネットワーク天気機能も未検証である。

Git設定とGit identityはmacOS Home Managerの対象外で、Stow管理を継続する。Homebrewの`bat`、`fd`、`fzf`、`gh`、`ghq`、`jq`、`lazygit`、`neovim`、`zoxide`は削除済みで、`ripgrep`はNix版をユーザーPATH用、Homebrew版をHomebrew `opencode`の依存用に維持する。その他のFormula/Cask整理は依頼対象外である。

### AI設定（旧ルート整理前の適用記録）

追跡済みの旧ソース14ファイルは残したまま、準備コピー14ファイルを`.config/claude/`、`.config/codex/`、`.config/hermes/`、`.config/opencode/`へ配置した。コピーはSOUL末尾のCodex参照パス変更を除き、現在の旧ソースとバイト一致する。Codexの後続変更も同期済みである。旧ソースは削除していない。

`hosts/macos.nix`の宣言は、14個の非認証ファイルと従来パスのHermes YAMLリンクを合わせたAI 15 leafとして適用済みである。アプリの参照先は`~/.claude`、`~/.codex`、`~/.hermes`、`~/.config/opencode`、`~/Library/LaunchAgents`のままで、ディレクトリ全体は管理しない。Hermesの`hermes/.hermes/config.yaml`はGit管理対象として従来パスに保持し、`~/.hermes/config.yaml`は絶対パスだけの`home.file`リンクである。このYAMLの値は変更していない。ファイルを直接読まず、ネイティブCLIでHermesの既定モデル`gpt-6.1-sol`、委譲モデル`gpt-6-luna`（両providerは`openai-codex`）を確認した。OpenCodeの既定モデル`openai/gpt-6-luna`もネイティブCLIで確認済みである。モデル設定は今回変更していない。`mkOutOfStoreSymlink`は実行時にリポジトリの実ファイルを参照するが、Git追跡済みのYAMLはGit-backed FlakeのソーススナップショットとしてNix storeにも含まれる。リンク先をパスだけで指定しても、このスナップショットへの収録は防げない。値はNixで宣言・生成しない。plistは`home.file`リンクのみで、サービス定義・スクリプト・ランタイム保存先は変更しない。認証情報、履歴、ログ、ランタイムデータ、他のプロファイルとプロジェクトの`.claude/skills`は対象外である。

2026-10-01にユーザー承認後、AI 15 leafとGUI 4 leafの計19リンクをHome Managerで実適用した。当時の有効世代はgeneration 6である。旧Stowリンク18件は、元リンクと同じ親ディレクトリに`<元の名前>.stow-backup-nix-20261001T154203`として退避した。相対リンクの解決先を変えないため、復旧記録のディレクトリへリンク自体を移動してはいない。復旧記録と非秘密ソースのバックアップは`/Users/iori/.local/state/dotfiles-backups/nix-ai-gui-20261001T154203/`に保存している。`cutover-manifest.json`には19対象・18退避先・旧新世代、`cutover-status.json`には検証結果を記録した。旧ソースは削除・変更していない。Stowの一括解除simulationでは無関係な`~/.nbrc.stow-backup`も解除対象になったため、実際の一括解除は行わず、承認済み18リンクだけを明示的に退避した。移行済み対象をStowで再適用しない。

WSLのAI設定は、macOSと共通の非認証設定を中心に13個の個別leafとしてHome Managerへ移行した。Claude Codeは共通設定内の絶対パスを`$HOME`参照へ変更し、CodexはWSL向けの`config-wsl.toml`で同じ既定モデル・推論強度・portable plugin設定を使う。macOS専用のCodex LaunchAgent、ChatGPT Desktop連携、RunCat定期処理は移植していない。認証情報、履歴、ログ、ランタイムデータは管理対象外である。

2026-10-05にユーザー承認後、WSLのAI 13 leafをHome Manager generation 13として適用した。競合した既存ファイル9件は`/home/iori/.local/state/dotfiles-backups/wsl-ai-20261005T013840/`へ退避し、全13 leafがリポジトリ内の意図したソースへ解決することを確認した。Claude Code設定のJSON、Codex設定のTOML、status lineのPython構文、Codexのstrict config、Hermesの既定・委譲モデル設定を検証済みである。OpenCode本体はWSLに未導入のため、設定配置とJSON構文のみ確認した。

### GUI設定（macOS適用済み）

Ghostty、WezTerm、herdrの追跡ファイル4件を`.config/ghostty/config`、`.config/wezterm/{wezterm.lua,keybinds.lua}`、`.config/herdr/config.toml`へコピーし、macOS構成に次の個別leaf宣言を追加した。絶対ソースは`/Users/iori/.dotfiles/.config/...`で、GUIアプリ導入は既存のHomebrewに残す。WSL設定は変更せず、設定ディレクトリ全体もHome Manager所有にしない。旧ソースは他のStow利用者と復旧のため保持する。

GUI設定4ファイルはAI設定15ファイルとともにHome Managerで適用済みで、計19リンクはNix storeのHome Managerリンクから意図したソースへ解決する。旧Stowリンク18件は各元パス末尾`.stow-backup-nix-20261001T154203`に退避した。WezTermのみ旧親ディレクトリリンク1件を退避し、実ディレクトリに設定2ファイルの個別リンクを配置した。GUI設定4ファイルは旧ソースとバイト一致する。

切り替え後のライブ設定で、次の検証が成功した。

- Ghostty: `+validate-config`による構文チェック
- herdr: `config check`による構文チェック
- WezTerm: `show-keys --lua`の結果が移行前後で完全一致

GUI画面の操作、Claudeの対話起動・hooks、AI API通信の動作確認用リクエスト、サービス再起動、実際のロールバックは行っていない。herdrのログ・socket・session.jsonなどのランタイム、AIの認証情報・ログ・他プロフィールは対象外である。Stowの一括解除simulationは実施したが、無関係なバックアップも解除する計画だったため、実際の一括解除には使っていない。

### 2026-09-30 WSLシェル設定の適用

WSL Ubuntu 24.04.4（x86_64）で`nix flake check path:.`、`home-manager build --flake path:.#iori@wsl`、`home-manager switch --flake path:.#iori@wsl`を実行し、成功を確認した。Nix/Home Managerは既に導入済みだったため再インストールしていない。既知の`unknown flake output 'homeManagerModules'`警告は出るが、Flake checkは成功する。

- Bash: `programs.bash`で`~/.bashrc`、alias、補完、Linuxbrew・Cargo・fzf・CUDA・WezTerm OSC 7の初期化を管理する。Ubuntuの`/etc/bash.bashrc`経由の標準設定も維持する。
- Zsh: `programs.zsh`で`~/.zshrc`を管理し、NixからZshを導入する。`~/go/bin`をPATHへ追加する。既定ログインシェルは引き続きBashであり、変更していない。
- `~/.profile`はNix installerの初期化を含む既存ファイルのためHome Managerから除外した。Home Manager生成の`.bash_profile`も無効にし、既存`.profile`から`.bashrc`を一度だけ読み込む。
- 適用前の`.bashrc`、`.bash_aliases`、`.zshrc`を`/home/iori/.local/state/dotfiles-backups/20260930T115523/`へ退避した。`.bash_aliases`のaliasはNix設定へ移した。
- `bash -n`、`zsh -n`、Bash login-shellのalias/function確認、Zsh login-shellのGo PATH確認を実施した。

Windows側のPATHがWSLへ混在する状態は別途残っており、PATHの優先順位と不要なWindowsエントリは今後確認する。WSLのlazygit、zeno、nb、termrainおよび`~/.profile`自体はHome Manager未管理である。

Stow設定とHome Manager設定は、`ghq.root`、既定ブランチ、GitHub/Gist向け認証helperの動作を共有している。StowはHomebrewの絶対パスで`gh`を呼び出し、Home ManagerはPATHから`gh`を解決するため、Home Manager設定ではHomebrew固有のパスを避けられる一方、PATH上に`gh`が必要となる。

## 未完了の作業

以下は現在の実装状況と今回の受入範囲を示す。「適用済み」はHome Managerの適用記録を指し、アプリケーションの完全な動作確認まで済んだことを意味しない。

### 今回の受入範囲の決定

追加の実環境検証（通常のZsh起動とKeychain、ZLE UI、残りのNeovimプラグイン/LSP/AI機能、GUI操作、実ノート・天気/ネットワーク）は今回の必須作業ではなく、未検証範囲として残す。既存の限定検証記録はそのまま有効な範囲で保持し、未実施の検証を成功扱いしない。実際のrollback roundtripも未実施で、今回の受入には不要である。generation、バックアップ、復旧上の注意とdry-run記録は保持し、実rollbackは別途ユーザーの明示依頼・承認がある場合に限る。

Neovimのプラグイン管理はlazy.nvimを継続し、Nixへの管理移行は予定しない。Neovimのバイナリと設定はHome Manager管理を継続できる。macOSのシステム設定はNix/nix-darwinで管理せず、nix-darwin導入予定もない。macOSユーザー環境はHome Manager、GUIアプリとBrewfileはHomebrewで管理し、範囲を拡大しない。その他のHomebrew Formula選択、macOS Git、WSLの残作業は任意の未決事項であり、実装承認ではない。WSLの未決作業はmacOS側の完了条件にしない。

### 未検証範囲（追加検証は今回行わない）

| 状態 | 次の作業 | 確認方法 |
|---|---|---|
| macOS Neovimの限定的な機能確認済み・一部未検証 | 残りのプラグイン、編集・GUI・描画・LSP・AI機能 | 2026-10-07、隔離したネイティブ起動で51宣言を読み込み、`kutoten-toggle.nvim`と`nvim-cmp`を強制ロードして確認。Zen/Han/Normalコマンド登録と句読点変換、cmp source登録を確認した。追加の個別機能検証は今回行わず、その他は未検証。 |
| 実環境の追加検証は今回の必須範囲外 | 通常のZsh起動とKeychain、ZLE UI、GUI操作、実ノート、termrain天気/ネットワーク | 既存記録の限定検証結果を維持する。これらは未検証であり、今回追加検証しない。 |
| macOSは世代1〜8が利用可能。generation 5/6/7およびgeneration 8候補のdry-run記録あり。実際の復帰は未実施 | 実際のrollback roundtrip | 今回は実施・受入要件ではない。dry-run、generation、バックアップと復旧上の注意は保持する。実rollbackには別途明示依頼・承認が必要。 |
| WSLの未移行設定・実行時確認 | Windows側PATHの整理と未移行アプリ設定 | 別途任意のWSL作業として扱い、macOSの完了条件にしない。 |

### 別途判断する設定・整理

| 状態 | 対象と次の作業 |
|---|---|
| macOS移行済み・WSL未移行 | macOSではlazygitの日本語TUI、zenoのネイティブCLI、一時ノートブックでのnb init/add/show/searchを確認済み。ZLE統合・補完UI、実ノートと実`.nbrc`を使う操作、termrain実設定の構文・ネットワーク機能は未検証で、今回追加検証しない。WSL側は任意の別作業とする |
| macOS適用済み・通常起動未検証、WSL基本Zsh設定適用済み | Home Manager generation 8が現在の世代。`~/.zshrc`はmacOSで`modules/home/zsh/macos.zsh`へのHome Managerリンク。WSLはNix Home Managerが最小の`.zshrc`を生成し、`~/go/bin`をPATHへ追加する。macOS側は切替時の履歴的検証として新エントリポイントの構文・旧設定との112個の実行文順序・Nix check/build・Stow unlink simulationを確認済み。新しいPATH prefixの隔離検証も済んでいるが、通常起動とKeychainを含む設定sourceは未確認で、今回追加検証しない。WSL側は`zsh -n`とlogin-shellでGo PATHを確認済み |
| macOS AI・GUI、WSL AI適用済み | macOSはAI 15 leafとGUI 4 leaf、WSLはAI 13 leafをHome Managerで管理する。CLI構文とライブlink検証は成功。GUI操作、Claude対話/hooks、AI推論、サービス再起動、実rollbackは未実施。旧sourceは保持する |
| 9種の重複CLI削除済み | `ripgrep`はNix版をユーザーPATH用、Homebrew版をHomebrew `opencode`の依存用に維持する。その他のFormula/Cask選択は未決で、実装承認されていない |

### 対象ごとに判断する事項

- WSLでsystemdを使うか、WezTermをWindowsとWSLのどちらで実行するかを実機で確認する。WezTermの移行前に実行ホストと設定の所有境界を決める。
- 将来NixOS-WSLへ移行するかを必要性に応じて判断する。
- Homebrew FormulaをNix、Homebrew、WSLでは不要、要調査に分類する。
- Neovimプラグイン管理はlazy.nvimを継続する（決定済み）。
- macOSのGit設定は引き続きStow所有とし、Home Managerの対象外とする。Git identity設定をWSLの`~/.config/git/local`方式とどう整合させるかは未決である。

## macOSでの更新

設定だけを変更した場合は、既存の`flake.lock`を使って構成を適用すればよく、入力の更新は不要である。`modules/home/common.nix`のNeovim設定はout-of-store symlinkでリポジトリを直接参照するため、対象ファイルの内容はswitch前でもライブファイルに反映される。

Nix入力のロック参照を更新するときは、リポジトリのルートでまず作業ツリーを確認する。既存変更は内容を確認して保存し、stashやresetで自動処理しない。

```sh
git status --short
# 表示された既存変更を確認して保存する
nix flake update
git diff -- flake.lock
nix flake check --no-write-lock-file
nix build '.#homeConfigurations."iori@macos".activationPackage' --no-link --no-write-lock-file
```

`nix flake update`は`nixpkgs`と`home-manager`の入力を、それぞれのFlakeが参照する更新先へ進める。個々のバイナリが必ず最新になるとは限らない。checkとbuildは検査だけで、設定を適用しない。`flake.lock`の変更は依頼があった場合だけコミットする。

### Home Managerでの適用

次のswitchはHome Manager設定を適用し、管理対象の設定やLaunchAgentsに影響することがある。エージェント作業では、checkとbuildの成功後、ユーザーの明示承認を得てから別途実行する。

```sh
home-manager switch --flake '.#iori@macos' --no-write-lock-file
```

### HomebrewとNeovimプラグイン

Nix管理外のFormula/Caskを更新する場合は、次を使う。`ripgrep`はHomebrew版がHomebrew版`opencode`の依存として残っており、Nix CLI自体もHomebrew管理ではない。

```sh
brew update && brew upgrade
```

Neovimプラグインの更新はNeovim内で`:Lazy update`を実行する。更新後は`lazy-lock.json`の差分を確認する。

2026-10-19: 承認済み入力更新を適用し、generation 8へswitchした。適用と限定検証の詳細は[更新適用と検証記録](#2026-10-19-更新適用と検証記録)を参照。2026-10-08以前の履歴記録は変更していない。

## WSL側での更新

当初はWSL Ubuntuから試し、その後macOSへ切り替えた。今後はmacOSを優先し、WSL上での検証を必須条件にしない。Nix/Home Managerの導入とFlake機能の有効化が済んだWSL環境では、ローカルGit flake `.`を使い、リポジトリのルートで次の非適用チェックとactivation packageのビルドを先に行う。問題がないことを確認し、明示的な承認を得た後に限ってswitchする。

Gitで共有した`flake.lock`はWSL側でも使われるが、WSL自身でcheck/buildとswitchが必要である。WSLの実行時動作は別途未検証であり、macOSの更新を進める条件にはしない。

```sh
nix flake check . --no-write-lock-file
nix build '.#homeConfigurations."iori@wsl".activationPackage' --no-link --no-write-lock-file
# 明示的な承認後にのみ実行
home-manager switch --flake .#iori@wsl --no-write-lock-file
```

ローカルGit flake `.`は、追跡対象ファイルの現在の内容を入力に含み、既存ファイルの未ステージ変更も反映する。既に追跡されているファイルの編集には、ステージもコミットも不要。新しく追加したNixモジュールをFlakeに含めるには、Gitの追跡対象にする必要があるため、別途ユーザー承認を得てGitへ登録する。この手順では登録しない。未追跡ファイルとignore対象の生成物は含まれない。一方、`github:...`などのリモートGit flake参照はローカル編集を含まず、リモートの参照先を入力にするため、`.`と混同しない。`path:.`はGitの追跡・ignoreによるフィルタリングを行わず、ignore対象の生成物なども取り込むので、この手順では推奨しない。過去に実行した`path:.`コマンドの記録は当時の実行履歴であり、今後の手順ではない。

WSLのNeovim参照宣言は更新済みだが、新配置の適用・動作は未検証である。ローカルのNeovim画像は管理対象外であり、そのホストでも必要に応じて旧画像パスへのリンクを用意する。

Git、Neovim、Bash、Zsh、AI設定はHome Managerへ移行済みなので、WSLでは対応するStowパッケージを再適用しない。WSLのlazygit、zeno、nb、termrainは未移行である。設定ファイルを追加で移す際も、受入条件に従って対象ごとにStowとの所有を切り替え、同一パスを両方で管理しない。macOSではZsh、Neovim、lazygit、zeno、nb、termrain、AI、Ghostty、WezTerm、herdrのStowパッケージを再適用しない。

旧`.zshrc`には、次のようなmacOS固有の記述がある。これをそのまま共通設定としてWSLへ配置してはいけない。macOS用Zshは`modules/home/zsh/`に分割してHome Managerへ適用済み。WSL用にはmacOS設定を流用せず、`~/go/bin`を追加する最小設定をHome Managerで管理している。

- `/opt/homebrew/bin/brew`
- `/Library/TeX/texbin`
- `/Applications/Android Studio.app/...`
- `$HOME/Library/Android/sdk`
- `~/Library`を前提にしたパス
- macOSのLaunchAgentやGUIアプリを前提にした処理

## Nixで管理する範囲

### 共通で管理するもの

macOSとWSL Ubuntuの両方に存在し、同じ動作を期待するものを共通モジュールへ置く。

- Zshの共通alias、関数、環境変数
- Neovim設定
- lazygit、zeno、nbなどの設定
- `ripgrep`、`fd`、`fzf`、`bat`、`jq`、`zoxide`などのCLI
- Rust、Python、Nodeなどの開発ツールの基本セット
- Claude Code、Codex、Hermesの非認証設定

### macOSだけで管理するもの

- macOSのユーザー設定（システム設定はNix/nix-darwinの管理対象外）
- Homebrew FormulaとCaskのうちmacOSでしか使わないもの
- MacTeX、Skim、Docker Desktop、Google ChromeなどのGUIアプリ
- Android Studioのパス
- macOS用のLaunchAgent
- macOS側で実行されるWezTerm設定

macOSのシステム設定はNix/nix-darwinで管理しない。macOSユーザー環境はHome Manager、GUIアプリとBrewfileはHomebrewで管理する。

### WSL Ubuntuだけで管理するもの

- Linux用のCLIと開発ツール
- WSL内のPATH設定
- WSL内のユーザーサービス
- Linux側の設定ファイル
- WSL固有の環境変数

WSLのHome Managerでは、ユーザー権限で週1回実行するNix GC timerを有効にする。標準のmulti-user NixではGC要求はdaemonに送られ、権限に応じて、どのユーザー所有かにかかわらずグローバルに到達不能なstore pathを回収する。一般にsudoが必須とは限らない。`nix-collect-garbage`は引数なしで実行し、参照されていないstore pathだけを回収する。

GCは古いprofileやHome Managerの世代を削除しない。`--delete-older-than`、`-d`、generation削除コマンドは使わない。GC timerにはsystemd user managerが利用できることが前提となる。

設定はHome Manager switchをユーザーが承認して実行するまで有効にならない。安全な手動GCも `nix-collect-garbage`（引数なし）を使う。問題があればHome Managerの以前の世代へ戻す。timerを止める場合はWSL設定の`nix.gc.automatic`を`false`にしてから、ユーザー承認のうえHome Managerを再適用する。GCによるVHDXファイルの縮小は別問題であり、store pathの回収だけではWindows側の仮想ディスクサイズは縮まらない。

既存のUbuntuを使い続ける場合、NixはUbuntuの中にインストールする。これはUbuntuをNixOSへ置き換える作業ではない。

### Nixの管理対象にしないもの

次のものは、Nixのファイル配置対象に含めない。

- APIキー、アクセストークン、パスワード
- `auth.json`などの認証ファイル
- セッション履歴、SQLiteデータベース、キャッシュ
- アプリが実行中に生成するJSONやログ
- パッケージマネージャーの作業ディレクトリ
- WSLの`/mnt/c`配下にあるWindows側の設定

## 目標ディレクトリ構成

最初は次のようなFlake構成を想定する。名前は実装時に確定する。

```text
flake.nix
flake.lock
hosts/
  macbook.nix
  wsl-ubuntu.nix
modules/
  home/
    common.nix
    macos.nix
    wsl.nix
  homebrew/
    macos.nix
```

役割は次のとおり。

- `flake.nix`: 入力、Home Manager、macOS用とWSL用の出力を定義する
- `flake.lock`: Nixpkgsなどの入力バージョンを固定する
- `modules/home/common.nix`: OSに依存しないユーザー設定とパッケージ
- `modules/home/macos.nix`: macOSのユーザー設定
- `modules/home/wsl.nix`: WSL Ubuntuのユーザー設定
- `modules/homebrew/macos.nix`: macOSで残すHomebrewの管理
- `hosts/*.nix`: ホストごとの組み合わせと差分

設定ファイルをそのまま配置するものは、次のどちらかを使う。

- `home.file`: ホーム直下のファイルや任意の相対パス
- `xdg.configFile`: `~/.config`配下の設定

GitやZshなど、Home Managerに適切なモジュールがあるものは、ファイルの直接配置よりもモジュールを優先する。ただし、既存設定を壊さずに移行する最初の段階では、`home.file`や`xdg.configFile`で動作を再現してから、必要なものだけモジュール化する。

## 移行方針

### 方針1: WSLを最初の試験対象にする

普段使うmacOSを最初に切り替えず、現在うまく整っていないWSL Ubuntuから始める。WSL側で問題が起きても、macOSの作業環境には影響しにくい。

### 方針2: 既存のUbuntuを残す

最初の移行ではNixOS-WSLへ移行しない。Ubuntu、WSL、Windowsとの連携を残したまま、WSL内のユーザー環境だけをNixで管理する。

NixOS-WSLは、Linux側のシステム設定まで完全に宣言管理したくなった段階で別途検討する。ディストリビューションの移行を、Home Manager導入と同時に行わない。

### 方針3: StowとNixで同じパスを同時に管理しない

例えば`~/.config/nvim`をHome Managerに移したら、NeovimについてはStowを適用しない。両方が同じパスを所有すると、リンクの競合や適用順序による上書きが起きる。

移行途中は、次のどちらかの状態にする。

```text
Stowが管理する
または
Home Managerが管理する
```

### 方針4: まずファイル配置、次に宣言的なモジュール化

最初からすべての設定をNixの属性へ書き換えない。次の2段階に分ける。

1. 既存設定をHome Managerから正しい場所へ配置する
2. 動作確認後、GitやZshなどをHome Managerのモジュールへ移す

この順番なら、Nix化による変更と設定内容の変更を分離できる。

## 段階的な移行手順

### Phase 0: 現在の状態を記録する

移行前に、macOSとWSL Ubuntuで次の情報を記録する。認証情報や個人情報の値は記録しない。

- OSとアーキテクチャ
- 使用しているシェル
- `command -v`で確認できる主要コマンドのパス
- Neovimがヘッドレス起動できるか
- Git、Zsh、lazygit、Neovimの設定ファイルの実体とリンク先
- WSLでsystemdを使うかどうか
- WezTermをmacOS、Windows、WSLのどこで実行しているか
- Homebrewのうち、macOS専用のFormulaとCask

この時点ではStowの適用状態を変更しない。

### Phase 1: WSL UbuntuへNixを導入する

WSL側の記録では、公式インストーラーによるNix 2.35.2のシングルユーザー構成を導入し、`nix-command`と`flakes`を有効にしてHome Managerを利用している。これはWSLの導入記録であり、このmacOSホストでの検証結果やFlakeが固定するNixのバージョンではない。systemd連携の有無は引き続き確認する。

リポジトリは、可能ならWSLのLinuxファイルシステム側に配置する。`/mnt/c`配下を正本にすると、ファイルアクセスや権限、改行コード、シンボリックリンクの扱いで問題が起きやすい。

この段階で確認すること:

- `nix`がWSL内で実行できる
- `nix flake`を利用できる
- Home Managerをユーザー単位で適用できる
- 既存のUbuntuのシェルやパッケージを壊していない
- Windows側のPATHが意図せず大量に混ざっていない

### Phase 2: Flakeの骨格を作る（実装済み・macOS適用済み）

`flake.nix`は共通モジュールと、`x86_64-linux`向けの`homeConfigurations."iori@wsl"`、`aarch64-darwin`向けの`homeConfigurations."iori@macos"`を公開する。macOS構成は共通CLI、Neovim設定、Zsh、lazygit、zeno、nb、termrainの設定配置を対象にし、Git設定・identityは対象外とする。macOS arm64で`nix flake check --no-write-lock-file`とmacOS activation packageのビルドが成功し、既存の`unknown flake output homeManagerModules`警告が出ることを確認した。配置整理後のHome Managerのswitchはgeneration 5として成功し、generation 4、3、2、1が利用可能である。Neovim設定はヘッドレス起動で読み込みを確認済みだが、遅延ロードされる個別プラグインの機能は未確認。設定済みプラグインディレクトリは51個、以前の初期起動時ロードは23個で、VimTeXの`view_method`は`skim`である。移行した各設定のStow時代のリンクは`.stow-backup`として保持している。Git設定はStow所有を継続し、その他のmacOSライブ設定も引き続きStow管理とする。

nix-darwin出力はない。Home ManagerのmacOS出力はcheck・activation package build済みで、ライブ環境への適用も完了している。generation 1は利用可能だが、ロールバック自体は検証していない。これはmacOSユーザー環境の移行であり、システム設定や他のStowパッケージを含む移行全体の完了を意味しない。

最初のFlakeでは、パッケージ数を絞る。

```text
common:
  zsh
  neovim
  ripgrep
  fd
  fzf
  jq
  bat
  zoxide

macOS only:
  HomebrewとGUIアプリ

WSL only:
  git
  Linux用の開発ツール
```

Git設定はWSL専用であり、共通モジュールやmacOS構成には含めない。

HomebrewのFormulaをすべてNixへ機械的に置き換えない。Formulaごとに、次のいずれかへ分類する。

- Nixで管理する
- macOSのHomebrewに残す
- WSLでは不要にする
- Nixで配布できるか確認してから判断する

### Phase 3: WSLで共通CLIを移行する（一部実装済み）

共通モジュールでは、次のCLIをWSL向けに宣言している。WSL側の記録では、Home Managerの評価、ビルド、適用まで確認済みである。この適用実績はWSLでの記録であり、ここでのmacOS環境からWSL上の実行時動作を再検証したものではない。

現在宣言しているパッケージ:

- `ripgrep`
- `fd`
- `fzf`
- `bat`
- `gh`
- `ghq`
- `jq`
- `lazygit`
- `neovim`
- `zoxide`

実行時の確認はWSL環境で別途行う。Python、Node、Rustのグローバルな実行環境は現在の共通モジュールでは宣言しておらず、今後必要性を確認して対象にする。プロジェクトごとの依存関係は各プロジェクトの`pyproject.toml`、`package.json`、`Cargo.toml`、ロックファイルを正本とし、Home Managerのグローバルパッケージに過剰に詰め込まない。

### Phase 4: 設定ファイルを1つずつ移行する（一部実装済み）

WSLではGit、Neovimに加えBashと基本的なZsh設定もHome Managerへ移行済みである。macOSでは共通CLI、Neovim、Zsh、lazygit、zeno、nb、termrainの設定に加え、AI 15 leafとGhostty・WezTerm・herdrのGUI 4 leafもHome Managerで適用済みである。Homebrewの重複CLI 9種は整理済み。WSLの未移行設定は別工程で扱い、macOS移行をWSLの検証待ちにしない。

macOS側の移行はWSL側の残作業を待たずに進める。未移行の設定は一度に全部切り替えず、次の順番を基本とする。

1. macOSのGUI設定・AI連携など残るアプリケーション動作の確認
2. WSLの未移行設定を対象ごとに所有切替

WSLのlazygit、zeno、nb、termrain設定は、配置先とStow所有状態を確認したうえで行う別個の後続確認とし、macOS側の移行を止める条件にしない。

各項目で次の手順を繰り返す。

1. 対象が未移行であることを確認し、現在のStowパッケージと配置先を確認する
2. 配置先の所有者、通常ファイル・リンクの別、アプリのランタイムファイルを確認する
3. 既存設定とロールバック用のStowリンクを保持できることを確認し、バックアップ先を記録する
4. Nix側の配置先を定義し、`nix flake check`とビルドを実行する
5. Stowのsimulationで競合を確認する。simulationだけでHome Managerが配置を引き継ぐとは判断しない。macOSのlazygitでは、`stow --no-folding --simulate --verbose=1 --delete lazygit`は`.config/lazygit`の解除を報告した。別途、Stowの親ディレクトリリンクが残った状態でHome Managerのdry-runを実行すると、`config.yml`は同じファイルへのリンクとして既存扱いになりskipされた。親リンクを解除した後のHome Manager dry-runでは、`config.yml`の配置が計画された
6. StowとHome Managerの二重所有を避けるため、切替対象の古いライブStowリンクだけを、ロールバック用リンクを別の場所に保持したうえで、ユーザーの承認を得て解除する。無関係なstateやランタイムファイルは維持する
7. Home Managerを適用し、実体パスと内容、アプリやシェルの動作を確認する
8. 問題がなければロールバック用バックアップを保持する

既存の正規ファイルを、確認なしにNixのリンクで上書きしない。解除は確認と承認の後に切替対象のライブリンクだけに行い、退避物を削除しない。Stowのリンク、通常ファイル、親ディレクトリのリンクを区別して確認する。

### Phase 5: Zshを共通部分とOS固有部分に分ける（macOS適用済み、WSL基本設定適用済み）

macOS用エントリポイントは`common-early`、`macos-environment`、`common-late`、`macos-tools`を順に読み込み、Home Managerの宣言的なsourceには`mkOutOfStoreSymlink`を使う。generation 4へのswitch、Flake check、activation package build、Stow unlink simulationを確認した。Stowの`~/.zshrc`が残る切替前のHome Manager dry-runは想定どおりblockedとなり、Stowリンクを退避して解放した後のdry-runとswitchは成功した。各ファイルとシンボリックリンクのZsh構文、および旧設定と新設定の112個の実行文の順序を確認済み。通常・対話シェル起動と`macos.zsh`のsourceは行っていない。既存の起動処理は`~/.local/bin/env`とKeychainを読むため、通常起動は未検証であり、秘密情報は読み取っていない。

旧Stowソースの`.zshrc`にはmacOS固有のPATHと共通設定が混在していた。macOSの有効なHome Managerエントリポイントは`modules/home/zsh/macos.zsh`で、設定を次のように分割している。WSLでは現時点でGoのPATHのみを設定し、共通設定への切り出しは今後進める。

```text
common:
  XDG_CONFIG_HOME
  ghq、peco、fzf、zoxideの設定
  共通aliasと関数
  zeno、sheldonの共通設定

macOS:
  Homebrewの初期化
  MacTeX
  Android Studio
  macOS専用のPATH

WSL:
  Linux用のPATH
  WSL固有の環境変数
  Linux側で必要な補完やサービス
```

Home Managerの`programs.zsh`を使う場合も、共通設定とOS固有設定を同じ文字列に埋め込まず、モジュールを分ける。シェルの起動時間とエラーの実環境確認は任意の追加検証であり、今回の受入範囲では未実施で必須としない。

### Phase 6: macOSへ同じFlakeを適用する（適用済み・確認継続）

当初の移行では既定の順序どおりWSLで共通部分を試した後、macOSへ同じFlakeを適用した。今後のmacOS側の移行はWSLの残作業を待たずに進める。macOSではHome Managerの適用とHomebrewの適用を分けて扱う。Home Managerの対象CLIとNeovim設定はNixから解決され、Neovimは初期設定読み込みに加えて特定pluginの限定的な機能を確認済みである。その他のlazy pluginとGUI・LSP・AI等の機能は未確認で、今回の必須検証ではない。

```text
Home Manager:
  ユーザー設定、共通CLI、設定ファイル

Homebrew:
  GUIアプリ、Cask、Nixに載せないFormula

```

macOSのHomebrew CaskをWSL用の設定へ持ち込まない。Homebrewの重複CLI 9種は削除済みで、`ripgrep`はHomebrew `opencode`の依存として維持する。`homebrew/Brewfile`はmacOS向けマニフェストとして維持し、nix-darwinのHomebrew設定へ移行しない。

### Phase 7: 残ったStowパッケージを整理する

すべての対象がHome Managerで安定した後に、不要になったStowパッケージを整理する。Stowからの削除は、対象が本当にHome Managerへ移ったことを確認してから行う。

残してよいStowパッケージの例:

- 頻繁に直接編集する設定
- Nix化するメリットが小さい設定
- Windows側へ配置する必要がある設定のソース
- アプリの形式に合わせてそのまま保持したい設定

## macOS、WSL、Windowsの境界

### WSL UbuntuはLinux側だけを管理する

Home ManagerをWSL内で適用しても、Windows本体の設定は変更されない。次のものは別の管理対象である。

- Windows Terminal
- Windows側のWezTerm
- Windows側にインストールしたGUIアプリ
- Windowsの環境変数
- Windows側のDocker Desktop
- WSLディストリビューションそのもの

### WezTermの扱いを先に決める

WezTermをWindows側で実行してWSLへ接続する場合、設定ファイルの所有者はWindows側になる。WSL内のHome ManagerだけでWindows側の設定を管理しようとしない。

候補は次のいずれかである。

- Windows側の設定ファイルを別の配置処理で管理する
- リポジトリにソースを置き、macOSとWindowsで別々に配置する
- WezTerm設定を共通部分とホスト固有部分に分ける

どれを採用するかは、実験用PCでWezTermをどのOSから起動しているかを確認してから決める。

### systemdはWSLで個別に確認する

WSL内でsystemdを使う場合、Ubuntu側のWSL設定、起動方法、ユーザーサービスの有無を確認する。macOSのLaunchAgentとLinuxのsystemd user serviceは同じものとして扱わない。

現在のCodex用LaunchAgentはmacOS専用であり、WSLへ移植しない。WSLで同じ定期処理が必要になった場合は、Linux側のサービスとして別に設計する。

## 検証方針

Nixの評価が成功しただけでは、アプリが実際に設定を読み込んだことを確認できない。次の検証を分けて行う。

### Flakeと設定の検証（今回の受入範囲）

```text
nix flake check
```

macOSを優先して対象構成をビルドする。WSLの検証はmacOS側の移行を進める必須条件にしない。実際の出力名はFlakeの定義に合わせる。

```text
home-manager build --flake .#<wsl-user>
home-manager build --flake .#<mac-user>
```

macOSのシステム設定とnix-darwinは管理対象外であり、nix-darwinのビルド手順は今回の計画に含めない。

### 配置先の検証

各ファイルについて、次を確認する。

- 期待したパスに存在する
- Nix storeまたはリポジトリの意図したソースへ解決される
- StowとHome Managerが同じパスを所有していない
- 認証ファイルやランタイムデータを参照していない
- 設定ファイルの内容が移行前と意図どおり一致する

### アプリケーションの検証（追加の実環境検証は今回行わない）

- `zsh -n`でZsh設定の構文を確認する
- 新しい対話シェルを起動し、エラーがないことを確認する（任意・今回未実施）
- Neovimをヘッドレス起動し、設定とプラグインの読み込みエラーがないことを確認する（記録済みの限定検証を超える確認は任意・未実施）
- lazygit、nb、termrainなどを実際に起動する（未検証分は任意・今回未実施）
- Claude Code、Codex、Hermesは認証状態や履歴を変更せず、設定の読み込みだけを確認する（任意・今回未実施）
- WezTermは実際にGUIを起動するOS側で確認する（任意・今回未実施）
- WSLではWindows側のPATHが不要なコマンドを優先していないか確認する

### 既存Stow構成の検証

移行しないパッケージについては、引き続きGNU Stowのsimulationを実行する。macOSではZsh、Neovim、lazygit、zeno、nb、termrainがHome Managerの管理下に移ったため、これらの`stow`適用やStow simulationを実行しない。WSL側は未移行のため、同環境でStow適用状態を別途確認する。

```text
stow --no-folding --simulate --verbose=1 <package>
```

移行したパッケージについては、Stowを再適用しない。macOSではZsh、Neovim、lazygit、zeno、nb、termrainが該当する。移行後にStowを実行する必要がある場合は、対象パスの所有者を先に確認する。

### 最終確認

```text
git diff --check
git status --short
```

Nixが生成するロックファイルや設定差分を確認し、意図しないパッケージ更新、認証情報、キャッシュ、生成ファイルが含まれていないことを確認する。

## 2026-10-07 検証と復旧記録

この節は当日のmacOSで確認した結果に限る。WSLの実行時検証は繰り返しておらず、適用・復旧の成否を示すものではない。共通CLIのNix宣言リストは変更していない。

- Homebrewのrecursive installed dependencyは`ripgrep`以外は空だった。承認済みの`bat`、`fd`、`fzf`、`gh`、`ghq`、`jq`、`lazygit`、`neovim`、`zoxide`をauto-remove/cleanup無効でアンインストールし、Brewfileから同じ9行を削除した。`ripgrep`はNix版をユーザーPATHに、Homebrew版を`opencode`依存に残す。Nixのパッケージ集合は変更なし。
- macos.zshはHomebrew shellenv直後に既存の`~/.nix-profile/bin`と`/nix/var/nix/profiles/default/bin`をprependする。4つのsource文は不変。新しいシェルでPATHが反映される。これはout-of-storeのライブソースであり、Home Manager switchは不要。通常の対話起動や全設定sourceは試していない。
- 新しいPATH prefixを隔離した`zsh -d -f`でテストし、よく使う10コマンドはすべて`~/.nix-profile/bin`から解決（uninstall前後）。bat/fd/fzf/jq/rg/zoxideはfixture動作、gh/ghqはversionのみ。通常のシェル起動全体での検証でもない。5つのZsh fragmentと`.nbrc`は個別に`zsh -n`成功。Neovim Lua 40ファイルは`loadfile`構文確認済み。
- ネイティブNix Neovimは実`init.lua`をsandbox下で起動し、51 plugin宣言、`kutoten-toggle.nvim`と`nvim-cmp`を確認。Zen/Han/Normal登録、`これは、検証です。`から`これは，検証です．`への変換、cmpのnvim_lsp/luasnip/buffer/path source登録、VimTeX Skimを確認。LuaSnipの一時ログ警告あり。その他のlazy plugin、全編集・GUI・描画・LSP・AI機能は未検証。Copilot認証には触れていない。
- Nix lazygitは隔離した一時repoで実設定の日本語TUIを表示し、`q`でexit 0。zenoはキャッシュ済みDeno moduleと原本YAMLを用い、snippet-listと`gs`→`git status`を確認（展開コマンドは実行せず）。ZLE統合・nb補完UIは未確認。nb init/add/show/searchは一時ノートブックで成功し、実ノート・実`.nbrc`は不使用。
- Ghostty `+validate-config`、WezTerm `show-keys --lua`（204行、ActivateCopyMode含む）、herdr `config check`は成功。GUI手動動作・サービス再起動は未確認。termrainは隔離HOMEで`--completion zsh`のみ成功。ローカル秘密設定の内容・構文、天気通信は未確認。
- Flake checkとmacOS activation package build（`--no-link --no-write-lock-file`）は成功し、generation 6のまま。`unknown flake output homeManagerModules`とdirty tree警告あり。generation 5/6のactivate scriptは各々`DRY_RUN=1 VERBOSE=1`で成功したが、これは実切り戻しではない。

AI/GUIの19 live linksと18 sibling Stow backupの存在・解決先は`/Users/iori/.local/state/dotfiles-backups/nix-ai-gui-20261001T154203/cutover-manifest.json`と一致した（秘密ソースの中身は読まず）。dry-runログ（`generation-5-dry-run.log`、`generation-6-dry-run.log`）とソース/Brewfileバックアップは`/Users/iori/.local/state/dotfiles-backups/nix-cleanup-20261007-ty9mli7g/`以下に保存されている。Zshソースの保存先は`/Users/iori/.local/state/dotfiles-backups/nix-cleanup-20261007-ty9mli7g/modules/home/zsh/macos.zsh`。世代5のdry-runはAI/GUI管理leaf 19件の削除を計画する。世代切替だけで旧Stowリンクは戻らず、WezTerm親ディレクトリは空の場合だけ除去可能。新runtimeファイルがあれば復旧を止めて確認する。

承認された場合の確認専用コマンド（実行済み。ライブ状態を変更しない）：

```sh
DRY_RUN=1 VERBOSE=1 /nix/store/icqrbql9pdv5ldhhirwnnvz1pmfyxs4g-home-manager-generation/activate
DRY_RUN=1 VERBOSE=1 /nix/store/bxscp72zwa2qr3cia8hm2av0c20xxl3y-home-manager-generation/activate
```

実際の切り戻しや旧リンクの復元は、対象・復元手順を再確認し、ユーザーの明示承認を得てから行う。dry-runの成功は実復旧の成功を保証しない。

世代5/6は同じ可変の`modules/home/zsh/macos.zsh`を参照するため、世代選択では現在のZsh PATHソースやBrewfile変更は戻らない。これらを戻す場合は承認後に保存済みバックアップを個別に復元する。削除したFormulaを再導入する場合のコマンドは`HOMEBREW_NO_AUTO_UPDATE=1 brew install bat fd fzf gh ghq jq lazygit neovim zoxide`だが、復元版が同一とは限らない。秘密・未追跡・runtimeファイルを復元したり、git resetやStow一括復元を行ったりしない。

## 2026-10-08 更新適用と検証記録

ユーザー承認のもと、`home-manager switch --flake '.#iori@macos' --no-write-lock-file`がexit 0で成功し、現在のgenerationは7（`/nix/store/0i2c6gb791qz4fqlrdmj2l4ngijzq3qp-home-manager-generation`）となった。generation 1〜7が利用可能で、更新直前のgeneration 6（`/nix/store/bxscp72zwa2qr3cia8hm2av0c20xxl3y-home-manager-generation`）を保持している。候補dry-runも成功し、generation 6と同じ管理対象31パスで追加・削除はなかった。未管理の`~/Library/Fonts/HomeManager`ディレクトリは空だった。

- 管理対象31リンクは新しいhome-filesを参照する。AI/GUI/Zshなど既存の可変ソースパスは変更していない。CodexのGitのステージ情報は保持されている。Codexの作業変更はstaged/unstagedのままだが、ファイル内容を検査したとは記録しない。
- Home ManagerネイティブのLaunchAgentsコレクションはgeneration 6、7の両方で空であり、手動でleaf管理されているCodex LaunchAgentは再起動していない。
- 現在のNix機能設定は`flakes`と`nix-command`（`fetch-tree`も有効）。CLIバージョンはbat 0.26.1、fd 10.5.0、fzf 0.74.4、gh 2.102.0、ghq 1.10.1、jq 1.8.2、lazygit 0.66.0、nvim 0.12.5、rg 15.2.0、zoxide 0.10.0。
- 一時HOMEを実際のNix profileへリンクし、macos.zshの安全なPATH prefixを`zsh -d -f`で実行したところ、10 CLIすべてがそのprofileから解決された。bat/fd/fzf/jq/rg/zoxideは一時ファイルで動作確認し、gh/ghqはversion確認のみ。Neovimは設定なしのバッファ操作、sandbox下でのinit読み込み（51宣言）、`kutoten-toggle.nvim`と`nvim-cmp`の限定確認を行った。句読点変換、句読点変換コマンドの登録、補完4ソースの設定を確認し、新世代・generation 6双方のNeovimバイナリで同じ限定テストに成功した。全プラグインの機能検証やプラグイン更新は行っていない。
- lazygitは実際の日本語YAMLを隔離した一時リポジトリで使い、擬似端末で日本語UI表示後に`q`でexit 0。文字列一致テストは日本語端末の余白・制御文字で失敗したが、出力記録と正常終了を確認した。完全な機能テストとは扱わない。
- ネットワークを拒否したのはNeovimとlazygitのsandboxテストのみで、基本CLIの一時ファイルテストはsandbox外で実施した。永続的な書き込みは一時領域に限定し、擬似端末用に`/dev/null`・`/dev/tty`へデバイス書き込みを行った。認証情報にはアクセスせず、テスト由来のサーバーやプロセスは残っていない。初期の一時環境テストにあったprofile link不足、`/dev/null`・`/dev/tty`権限、句読点変換コマンド名の誤りはテストハーネスの問題で、リポジトリ設定は変更していない。

通常のシェル初期化とKeychain、GUI操作、実LSP/AI推論、他のプラグイン、termrain実設定・ネットワーク、実ノートを使うnb、rollback実行は未検証。brew upgrade、Lazy update、WSL runtime検証は行っていない。適用前のリンク・世代の記録（metadataのみでソースファイルのバックアップではない）は`/Users/iori/.local/state/dotfiles-backups/nix-update-20261008T125905044688/preflight-manifest.json`にある。

## 2026-10-19 更新適用と検証記録

ユーザー承認のもと`nix flake update`を実行し、入力を更新した。Home Managerは`fae6e9e42c3b762ab47635cddcfaf6f52374a61b`から`640725978b99076e18e069f6e7d2959124584f8f`、nixpkgsは`151fa4e8ddfdd8dd25d945ad94ed54a13de9f6e4`から`fe13242281a67641c0102cdb1087f0ebe586c7df`へ更新され、両方の更新先は10月15日付である。check、build、候補activate dry-run、switchはいずれも成功した。現在のgenerationは8（`/nix/store/5l0had8i67ydcyxklhngyh4ywmcfa1d2-home-manager-generation`）、generation 1〜8が利用可能で、更新直前のgeneration 7（`/nix/store/0i2c6gb791qz4fqlrdmj2l4ngijzq3qp-home-manager-generation`）を保持している。

- `nix flake check --no-write-lock-file`は成功。既知の`unknown flake output 'homeManagerModules'`警告があった。activation packageの`nix build --no-link --no-write-lock-file`も成功した。
- 候補generationの`DRY_RUN=1 VERBOSE=1 activate`は成功し、適用前後で旧generationと既存リンクに変化はなかった。switch後、管理対象31リンクが候補を参照することを確認し、追加・削除の宛先や未管理ファイルとの衝突はなかった。
- Home ManagerネイティブのLaunchAgentsコレクションは適用前後とも空。leaf管理のCodex LaunchAgentは再起動していない。フォント同期先と候補フォントツリーも適用前に空だった。
- Codex設定の既存unstaged変更はそのまま残した。Git indexのメタデータは保持されている。作業ファイルの内容は読まず、内容の保持・検証は記録していない。
- `experimental-features`の出力は`fetch-tree flakes nix-command`。CLIはfzf 0.74.4から0.74.5、lazygit 0.66.0から0.66.1、nvim 0.12.5から0.12.6へ更新。bat 0.26.1、fd 10.5.0、gh 2.102.0、ghq 1.10.1、jq 1.8.2、rg 15.2.0、zoxide 0.10.0は変化なし。
- 一時HOME/XDGで10 CLIのバージョン確認を行い、bat/fd/fzf/jq/rg/zoxideのfixture動作と`nvim --headless -u NONE`のバッファ操作が成功した。これらはOS sandbox外の検証である。全シェル初期化、PATHを含む通常起動、Neovimのinit/plugin/LSP/UI、lazygitの完全なTUI、認証・remote動作を確認したものではない。

通常のシェル初期化とKeychain、Neovimの全機能、lazygitの完全なTUI、GUI操作、実rollback、Homebrew更新、Lazy更新、WSL runtime検証は行っていない。Codex設定ファイルの内容を読まず、Keychainにもアクセスしていない。バックアップ記録は`/Users/iori/.local/state/dotfiles-backups/nix-update-20261019-lomkfixq/`にあり、`flake.lock.before`とmetadata-onlyの`preflight.json`、`candidate-preflight.json`、`postflight.json`、`cli-verification.json`を含む。metadata manifestはソース内容のバックアップではない。generation 7への復帰だけでは可変のout-of-storeソースは戻らず、旧Stowリンクも復元されない。

## ロールバック

実際のrollback roundtripは未実施で、今回の受入には不要である。以下の世代・バックアップ・復元上の注意とdry-run記録は保持する。実切り戻しは別途ユーザーの明示依頼・承認を得てから行う。

### WSLでのロールバック

Home Managerの世代を確認し、問題が起きる前の世代を再度有効化する。世代の確認と有効化に使うコマンドは、Home Managerの導入方法に合わせて確定する。

Nixの適用前には、次を記録する。

- 適用前のFlakeリビジョン
- Home Managerの現在の世代
- 移行対象のファイルの実体とリンク先
- 移行前に退避した設定ファイルの場所

### macOSでのロールバック

macOSシステム設定はNix/nix-darwinの管理対象外である。Home Managerのユーザー設定の世代と、旧Stowリンク・ソースの復元は別々に扱う。

現在はgeneration 8が有効で、generation 1〜8が利用可能である。最新のrollback pointは2026-10-19更新前のgeneration 7で、2026-10-08更新前のgeneration 6も保持している。これらはAI/GUI適用前のgeneration 5と旧Stow link 18件の退避を含む2026-10-01切替手順とは別の復帰点である。generation 7への実rollbackは未実施であり、実切り戻しは対象と手順を再確認して別途明示承認を得てから行う。旧Stow linkの復元やAI/GUI切替の巻き戻しも自動では行わない。2026-10-19の記録とbackup metadataは[更新適用と検証記録](#2026-10-19-更新適用と検証記録)を参照。AI/GUI復旧記録は`/Users/iori/.local/state/dotfiles-backups/nix-ai-gui-20261001T154203/`（`cutover-manifest.json`に19 target・18 backup・旧新generation、`cutover-status.json`に結果）にある。WezTerm親ディレクトリは空の場合だけ除去可能で、新runtimeファイルがあれば作業を止める。世代を戻すだけではStow linkは戻らない。10/7に確認したdry-runコマンドと制約は[2026-10-07検証記録](#2026-10-07-検証と復旧記録)を参照。

generation 1〜4は以前の共通配置整理前の世代である。そこへ戻す場合は、AI・GUI切替の復旧とは分けて旧source配置の復元が必要となる。画像・ランタイムファイル・ローカル実設定は復元作業でも上書きしない。

配置整理前のHome Manager世代と保存済みStowリンクは、削除済みの旧ソースパスを参照する。世代やリンクを戻す前に、変更前のGitリビジョンまたは保持したローカルバックアップから対象の旧ソース配置を復元する必要がある。out-of-store symlinkのため、世代切替だけでは旧ソースは復元されない。この注意点は、配置整理前のWSL世代へ戻す場合にも当てはまる。画像・ランタイムファイル・ローカル実設定は復元作業でも上書きしない。

### Stowへの一時復帰

移行した設定に問題があり、Nixの復旧に時間がかかる場合は、旧ソース配置を上記の方法で復元してから、次の順序で一時的にStowへ戻す。

1. Home Managerの対象設定を無効にする
2. Home Managerが配置したリンクやファイルを確認する
3. 退避した元ファイルを必要に応じて戻す
4. Stowのsimulationで計画を確認する
5. Stowを適用する
6. シェルやアプリの動作を確認する

NixとStowを同時に適用して解決しようとしない。

## 受入条件

移行したホストごとに、今回の対象範囲について次を満たしたら対象を移行済みとする。全機能のネイティブ実環境検証と実際のrollback roundtripは必須ではなく、未検証の制限として明記する。

- [ ] 同じFlakeからmacOS用とWSL用の構成を評価できる
- [ ] 共通CLIが両方の環境で同じ宣言からインストールされる
- [ ] 共通設定が両方の環境で意図したパスに配置される
- [ ] macOS固有のPATHやLaunchAgentがWSLへ流れ込まない
- [ ] WSL固有の設定がmacOSへ流れ込まない
- [ ] Windows側の設定をWSLのHome Managerが誤って所有していない
- [ ] StowとHome Managerが同じパスを管理していない
- [ ] Neovim、Zsh、Git、lazygitなどの基本動作を確認できる
- [ ] Home Managerの世代と退避済みソースから復旧できる手順・制約を記録している（実際のrollback roundtripは今回の必須条件ではない）
- [ ] Gitに認証情報、履歴、キャッシュ、生成ファイルが入っていない
- [ ] `nix flake check`、対象構成のbuild/link確認、今回の範囲に含む限定テストの実績を記録している。追加の実環境検証は未検証の制限として区別し、受入要件にしない
- [ ] `git diff --check`が成功し、意図しない変更が残っていない

## 未決事項

次の事項は未決で、必要性に応じて別途判断する。

1. WSL内でsystemdを使用するか
2. 実験用PCでWezTermをWindowsとWSLのどちらから起動するか（設定の所有境界を決める）
3. HomebrewのFormulaをどこまでNixへ移すか（選択は未決・実装未承認）
4. macOSとWSLで同じZsh設定をどこまで共有するか
5. NixOS-WSLへの移行を将来行うか
6. macOSのGit設定はStow所有、Home Manager対象外とする。Git identity設定をWSLの`~/.config/git/local`方式とどう整合させるか

決定済み: macOSシステム設定はNix/nix-darwinで管理せず、導入予定もない。Neovimプラグイン管理はlazy.nvimを継続する。macOSユーザー環境はHome Manager、GUIアプリとBrewfileはHomebrewで管理する。

未決事項の判断を移行の一律の前提条件にはしない。WSL UbuntuへのNix導入、共通CLI、Git、Neovim、Bash、Zshの設定配置と、macOSのHome Manager適用（共通CLI・Neovim・Zsh・lazygit・zeno・nb・termrain・AI・GUI設定）は実施済みで、現在generation 8である。2026-10-07、10-08、10-19に限定したCLI/設定機能確認を行った。今回の受入では追加のネイティブ実環境検証および実rollback roundtripは不要で、未検証の制限として記録する。通常の対話シェル起動は未確認で、既存起動処理が読む`~/.local/bin/env`やKeychainにはアクセスしていない。Neovimは今回の設定なしバッファ確認に加え、過去に51宣言の読み込みと特定2 pluginを確認したが、その他のlazy pluginと全編集・GUI・描画・LSP・AI機能は未確認。zeno CLI、一時ノートブックでのnb操作は確認した一方、ZLE統合、実ノート、実`.nbrc`を使う操作は未確認。termrain実設定の構文・ネットワーク機能も未検証。macOSシステム設定のNix管理は予定せず、WSLの別途作業はmacOS側の完了条件にしない。その他のHomebrew Formula選択とmacOS Git identity整合は未決で、実装承認されていない。

## 2026-12-11 旧AIルート整理の現状

この追記は上記の移行・適用記録を過去の記録として保持し、旧AIルート整理の現在の状態を示す。過去の「旧ソースを保持」との記述は当時の状態であり、現在の移動後状態とは区別する。

- 旧4ルートから移した15ファイルのうち14件は `.config/legacy/stow/{claude,codex,hermes,opencode}/` に元の階層を保ち、Hermes YAML 1件は `.config/hermes/config.yaml` に置いた。15件すべて、Git元blobとの一致を確認している。ユーザー確認によりYAMLを含めGit・Nixに収録してよい。15件すべてがlegacy配下という意味ではない。
- macOS検証用の一時snapshotで `nix flake check --offline --no-write-lock-file` と `nix build --offline --no-link --no-write-lock-file path:SNAPSHOT#homeConfigurations."iori@macos".activationPackage` が成功した。checkでは未知の `homeManagerModules` 出力警告があった。これはsnapshotの検証であり、実リポジトリ全体のflake checkではない。
- `~/.hermes/config.yaml` は移動元とは別の通常ファイルであり、触れていない。内容も読んでいない。
- macOSのYAML配置宣言削除前に生成したgeneration内の `home-files/.hermes/config.yaml` のrealpathが `/Users/iori/.dotfiles/.config/hermes/config.yaml` と一致することを確認した。この結果はmacOSの宣言削除前に限る。現在のmacOSにはYAML宣言がない。macOSの実際の `~/.hermes/config.yaml` は移動元と別の通常ファイルであり、変更・置換していない。実適用時は既存ファイルとの衝突・置換に注意する。
- macOSのYAML宣言削除前は両ホストの宣言が新パスを参照していたが、これは削除前の履歴である。現在はWSLのみ新パスを参照し、macOSにはYAML宣言がない。パス変更はHome Manager未適用。Home Managerの `switch` / `activate` は実施しておらず、実適用には別途承認が必要。WSL実機は未検証。
- Git/Nixへの収録はユーザー確認で許可されている。未追跡という記載は作業時点の状態であり、コミット後も有効な現状説明ではないため、固定的な未追跡状態とは記録しない。
- Home Managerの実適用は未実施。WSL実機状態、旧パス参照の全件、移動後の旧世代互換性も未検証。世代を戻すだけでは移動したソースパスは復元されない。

旧世代へ戻すには、`.config/legacy/stow/{name}/` を各旧ルートの元の階層へ戻す必要がある。Hermes YAMLは `.config/hermes/config.yaml` から `hermes/.hermes/config.yaml` へ戻し、macOS/WSLの宣言も旧参照へ戻す。いずれも移動先に既存ファイルがあれば上書きせず保護して停止する。世代切替だけではソースパスは復元されない。

ただし、今回更新したmacOS宣言を旧世代復旧以外の目的で戻す必要はない。旧世代復旧手順を選ぶ場合に限り、旧ソース配置と宣言を復元する。

更新宣言を含むNix-only temporary snapshotで`nix flake check --offline --no-write-lock-file`とmacOS activationPackage build（`--offline --no-link --no-write-lock-file`）が成功し、checkには未知の`homeManagerModules`出力warningがあった。生成generationでは`home-files/.hermes/config.yaml`が存在せず、`SOUL.md`が存在する。macOS/WSL hostのNix parse成功とWSL宣言の新パスの静的確認も済んだ。これは実repo全体のflake checkではなく、WSL実機も未検証である。

通常ファイル`~/.hermes/config.yaml`はinode/size/modeが変わらず、そのまま維持されている。内容は読んでいない。生成activationのcleanup scriptを読み、管理リンクではない通常ファイルはskipされることを確認したが、実switchは行っておらず、cleanup以外を含む全副作用も未検証である。Home Manager適用は行っていない。この更新ではYAML/認証情報/`.env`の読取り、ファイル移動、Git操作、システム適用も行っていない。
