# フォルダー構成の整理案

> **計画と履歴記録。** 冒頭の分類・候補一覧は当時の計画記録。2026-12-11の実施状況は末尾の更新を参照する。

## 目的と前提

現行の共有設定、Home Manager宣言、旧Stowソース、実際に使うGit設定、ローカルデータ、文書を区別する。旧StowソースはWSLや他の利用者が使っている可能性があり、未使用とは確認できていない。Git管理状況だけでは利用実態を証明できない。

## 分類と方針

| 分類 | 現在のパス | 方針 |
|---|---|---|
| 共有設定 | `.config/`, `.nbrc` | 現行の共有設定として維持。移行済みの配置先はHome Managerが所有する。 |
| Home Manager宣言 | `hosts/`, `modules/home/`, `flake.nix`, `flake.lock` | macOS・WSLの宣言として維持。`homebrew/Brewfile`も現行管理として維持する。 |
| 実際のStow Git設定 | `git/.gitconfig` | `~/.gitconfig`からの相対リンク先。現行利用中のため維持し、旧ソース候補に含めない。 |
| 文書 | `docs/nix-migration.md`, `docs/nvim-plugins.md` | 既存記録を維持。本案は`docs/specs/`に置く。 |
| 旧Stowソース候補 | 下記一覧 | 移動候補にすぎない。利用者・参照元・秘密情報の確認と別途承認の後に扱う。 |
| ローカル／実行時データ | 下記保護対象 | 配置整理の対象外として維持する。 |

`.claude/skills`はプロジェクトスキルであり、旧Stowソースの`claude/.claude`とは別物。移動しない。

Neovimプラグイン管理はlazy.nvimを継続し、macOSシステム設定とnix-darwin導入は対象外。追加の普段環境検証と実切り戻しは計画の完了条件としない（未検証の制限は保持）。

## 旧Stowソース候補と仮の移動先

候補はすべてGit追跡対象のみで、調査時点では無視・未追跡ファイルはなかった。ただし、これは他環境での未使用を示さない。

| 現在のパス | 仮の移動先 |
|---|---|
| `claude/.claude/{CLAUDE.md,runcat-statusline.py,settings.json}` | `legacy/stow/claude/` |
| `codex/.codex/{AGENTS.md,config.toml,runcat-usage.py}`、`codex/Library/LaunchAgents/com.iori.codex-runcat-usage.plist` | `legacy/stow/codex/` |
| `ghostty/.config/ghostty/config` | `legacy/stow/ghostty/` |
| `herdr/.config/herdr/config.toml` | `legacy/stow/herdr/` |
| `opencode/.config/opencode/opencode.jsonc` | `legacy/stow/opencode/` |
| `wezterm/.config/wezterm/{wezterm.lua,keybinds.lua}` | `legacy/stow/wezterm/` |
| `zsh/.zshrc` | `legacy/stow/zsh/` |

`legacy/stow/`は提案上の配置先であり、現時点では存在しない。移動前に秘密情報の有無を値を表示・記録せず確認し、スクリプトや設定からの参照を調査する。旧ソースは復旧や他環境での利用のため保持し、削除しない。

## 保護対象と参照関係

- 整理前の記録では、両ホストが`~/.hermes/config.yaml`の配置を宣言し、ソースを`hermes/.hermes/config.yaml`としていた。現在はYAMLを`.config/hermes/config.yaml`へ移している。YAMLの内容は読まない。
- `nvim/`にはGit無視の画像フレーム45件がある。`.config/nvim/amadeus_frames`は`../../nvim/.config/nvim/amadeus_frames`を指すローカル相対リンクで、参照先も含めて維持する。
- `lazygit/`は追跡済み`.config/lazygit/.gitignore`と無視対象の実行時ファイル2件を含む。維持する。
- `termrain/`にはmacOSで使う無視対象の`config.toml`がある。維持する。
- `nb/`と`zeno/`はGitメタデータ上、追跡・無視・未追跡ファイルがないが、ディレクトリやリンクの不存在・削除可能性までは確認していない。維持する。
- `default.tar.gz`は無視対象で内容不明。開かず、移動・削除しない。
- `.config/codex/config.toml`には今回と無関係なステージ済み・未ステージ変更がある。触れない。
- `README.md`と`docs/nix-migration.md`には既存の未コミットの判断がある。変更しない。

## 提案する見取り図

```text
（現行） .config/  .nbrc  hosts/  modules/  homebrew/  git/
         flake.nix  flake.lock  docs/
（提案） legacy/stow/{claude,codex,ghostty,herdr,opencode,wezterm,zsh}/
（保護） hermes/  nvim/  lazygit/  termrain/  nb/  zeno/
（維持） claude/ codex/ ghostty/ herdr/ opencode/ wezterm/ zsh/ は
         方針決定と承認までは現位置。git/も現位置。
```

ツリーの`legacy/stow/`だけが仮の新設案。保護対象と現行パスは移動案ではない。

## 未決定：旧パスの互換性

実行時には、次のどちらかを別途選び、影響先を確認する必要がある。

**A. 旧ルート名をリンクとして残す** — 既存参照やバックアップの参照先を保ちやすい。一方、旧名はルートに残るため、ルート項目の整理効果は限定される。

**B. 旧ルート名を残さない** — 参照元とライブ／バックアップリンクの更新、および復旧用の対応表が必要。Home Manager管理対象への変更には、別途適用承認が必要。

どちらも未承認であり、本案では選択しない。確認済みのバックアップ参照は、`.config/wezterm.stow-backup-nix-20261001T154203` → `../.dotfiles/wezterm/.config/wezterm`、`.zshrc.stow-backup` → `.dotfiles/zsh/.zshrc`、`.config/nvim.stow-backup` → `../.dotfiles/nvim/.config/nvim`。これらを暗黙に変更しない。

現行世代は7、前世代6も保持されている。アウト・オブ・ストアのリンクがあるため、ソースのパス移動は過去世代からの参照を壊しうる。世代ロールバックだけでは移動したソースパスは復元されない。

## 承認後に検討する手順

1. 現状メタデータと厳密な対象許可リストを記録し、既存Git indexと無関係な変更を保護する。
2. 候補ごとに他環境の利用、参照元、秘密情報の不存在を確認する。秘密の値は表示・記録しない。
3. A/Bを決め、変更する参照、移動元・先、逆操作の方法を明記する。
4. 移動、リンク変更、ライブソース変更には個別の承認を得る。承認後の移動作業はOpenCodeで行い、Hermesにレビューを依頼する。
5. READMEや参照文書の更新は承認された場合のみ行う。参照変更があれば、必要最小限の非適用Flake check／`--no-link --no-write-lock-file`ビルドとリンクメタデータ確認を行う。移行済みパッケージにStowを再適用しない。

通常のStow再適用、Home Managerの適用、システム管理、Neovimプラグイン管理の変更はこの整理案に含めない。コミット・pushも自動では行わない。

## この計画の受け入れ条件

- 現行設定、Home Manager宣言、実Stow設定、旧候補、ローカルデータ、文書の分類が明確。
- 影響する参照と保護対象が明記され、未決定の移行方針が勝手に確定されていない。
- この計画段階では何も移動せず、保護データに触れていない。

## 今回の決定と準備状況（2026-12-11）

この節は移動前の方針・準備状況の履歴であり、実施後の状態を示すものではない。現在の状態は後続の「2026-12-11 実施状況の更新」を優先する。ユーザーは「旧パスを残さず参照と復旧手順を整える」という整理方針とSOUL反映を明示承認した。

### 方針

- 最終的に `.config/` を正本とし、旧ルート `claude/`、`codex/`、`hermes/`、`opencode/` は削除する。旧パス互換リンクは作らない。
- 今回の整理対象はこのAI 4系統だけ。Ghostty、Herdr、WezTerm、Zshなど、過去の候補一覧にある他のルートは今回の対象に含めない。
- 旧ソースを移す前に、対応する `.config` 側の既存ファイルと重複・差異を比較する。比較対象に認証情報等が含まれる可能性がある場合は値を表示・記録しない。秘密情報、`.env`、未追跡ファイルは読まず、移動・上書き・削除しない。
- `.config/codex/config.toml` と2つの既存スキルを含む、今回許可されていないファイルは変更しない。既存の未コミット変更も保護する。
- 変更する参照と旧世代・バックアップからの参照を調べ、復旧可能な対応表を作ってから実作業を検討する。確認済みのメタデータと、未確認の利用状況・退避先を区別する。

### 確認済みの実態

- macOSとWSLのHome Manager宣言はいずれもHermesの `~/.hermes/config.yaml` を旧ソース `hermes/.hermes/config.yaml` から配置する。宣言内容は確認したが、適用はしていない。
- 今回得た実測では、`~/.hermes/config.yaml` は通常ファイルで、旧ソースとは別のファイルである。両者の内容は未確認で、同一・相違や利用状況は判断していない。
- したがって `hermes/.hermes/config.yaml` の移動は今回実施しない。移動が必要と判断された場合は、具体的な対象パス、退避先、参照への影響、復旧手順を提示し、ユーザーの明示的承認を得るまで保留する。承認なしに退避先を選ばない。
- 旧SOUL二つの内容は異なり、Codexの `AGENTS.md` 二つは一致することを確認した。旧SOULの新機能ブランチ運用の規則を意味を変えず `.config/hermes/SOUL.md` に反映した。
- `.config/hermes/SOUL.md` は現行の `~/.hermes/SOUL.md` からリンク経由で参照されていることをリンクのメタデータで確認した。したがって今回の編集はライブソースの変更だった。現在のセッションに即時反映されたかは未確認。

### 変更先と復旧対応

以下は対応候補の記録であり、実際の旧AI 4ルートのGit追跡ファイル一覧は今回メタデータで確認した。内容比較、参照元、秘密情報・未追跡データの保護は項目ごとに確認する。明示承認済みの整理方針を一律に未承認とは扱わず、YAMLの個別移動とHome Manager適用は別途確認・承認を要する。

| 旧ルート | 正本候補（`.config/`） | 元に戻す場合の対応 |
|---|---|---|
| `claude/` | `.config/claude/` | 承認後に記録する移動元・移動先対応表を逆向きに適用し、参照変更も元の参照先へ戻す。 |
| `codex/` | `.config/codex/` | 同上。既存 `.config/codex/config.toml` と2スキルの未コミット内容は維持し、上書きしない。 |
| `hermes/` | `.config/hermes/`（ただし `hermes/.hermes/config.yaml` は保留） | 同上。`~/.hermes/config.yaml` と旧ソースの内容を未確認のまま置換せず、承認された個別手順なしに動かさない。 |
| `opencode/` | `.config/opencode/` | 承認後に記録する移動元・移動先対応表を逆向きに適用し、参照変更も元の参照先へ戻す。 |

実作業を承認された場合は、移動前に各ファイルの旧パス・新パス・参照変更・復旧手順を確定して記録する。Git管理外のデータは独立した保護対象とし、表の一般的な逆操作だけで移動・削除を正当化しない。Home Managerの世代ロールバックだけではアウト・オブ・ストアの移動済みソースは復元されない。

### 実施済み／未実施

**実施済み:** 旧AI 4ルート（`claude/`、`codex/`、`hermes/`、`opencode/`）のGit追跡ファイル一覧、Git上の未追跡・ignoredファイルの有無、SOUL二つの一致・相違、Codex `AGENTS.md` 二つの一致、およびいくつかのライブリンクをメタデータで確認した。対象4ルートではGit上の未追跡・ignoredファイルの列挙はいずれも0件だったが、これはファイルの存在を完全に証明するものではない。秘密内容やYAMLは読んでいない。旧SOULの新機能ブランチ運用規則を `.config/hermes/SOUL.md` に反映した。このファイルは `~/.hermes/SOUL.md` からリンク経由で参照されており、編集はライブソースの変更だった。現在のセッションへの即時反映は未確認。

**未実施:** 個別ファイルの内容比較、秘密内容・YAMLの読取、未追跡・ignoredファイルが存在しないことの完全確認、他環境を含む利用状況の確認、退避先の決定、旧ルートの移動・削除、リンクの作成・変更、Home Manager/Stowの適用、Git操作、macOS/WSLでの非適用ビルド検証。YAMLの個別移動とHome Manager適用は別途確認・承認が必要であり、その他の未確認事項も確認済みとは扱わない。

### 次段階での検証・承認条件

次段階でファイル移動やHome Manager宣言の変更を提案する場合は、macOSとWSLそれぞれについて、ライブ環境を変更しないことを確認したうえで `nix flake check --no-write-lock-file` と対象構成のactivation packageを `--no-link --no-write-lock-file` 付きでビルドする。構成名・実行対象は実作業前に確定し、未実行の検証を完了扱いしない。Stowの実適用は行わない。

Home Managerの `switch` / `activate` はこの非適用検証とは別の操作であり、別途ユーザーから明示的な承認を得るまで実施しない。計画文書・アクティブSOULの更新だけでは、ライブ設定の変更や移行作業を承認したことにならない。

## 2026-12-11 実施状況の更新

この追記は上記の計画・当時の記録を置き換えず、現在確認できている状態を記す。以下の現状を優先し、未確認事項は確認済みと扱わない。

- ユーザーは旧4ルート（`claude/`、`codex/`、`hermes/`、`opencode/`）の削除と互換リンクを残さない方針を承認した。旧SOULのfeatureブランチ運用規則を現行SOULへ反映することも承認され、反映済み。
- 旧4ルートから移した追跡ファイル15件のうち14件は `.config/legacy/stow/{claude,codex,hermes,opencode}/` に元の階層を保ち、Hermes YAML 1件は `.config/hermes/config.yaml` に置いた。15件すべてでGit元blobとの一致を確認した。ユーザーは `.config/hermes/config.yaml` について秘密情報がないことを確認し、Git・Nixへの収録を許可した。
- macOSのYAML宣言削除前に生成したgenerationの `home-files/.hermes/config.yaml` のrealpathは `/Users/iori/.dotfiles/.config/hermes/config.yaml` と一致した。この実測はmacOS宣言削除前の記録である。
- `~/.hermes/config.yaml` は移動元とは別の通常ファイルであり、触れていない。Home Managerは適用していない。
- macOS検証用の一時snapshotではoffline flake checkと `iori@macos` activation package buildが成功した（未知の `homeManagerModules` 出力警告あり）。実リポジトリ全体のflake checkではない。WSL実機も未検証。
- 今回のパス変更は両ホストでHome Manager未適用。macOSの実適用前には、別通常ファイルである `~/.hermes/config.yaml` との衝突・置換に注意し、別途承認を得る。switch/activateは未実施。
- Git/Nix収録は許可済み。未追跡は一時点のGit状態なので、コミット後も正しい現状としては記載しない。検証と適用の成否はそれぞれ区別する。

### 復旧上の注意

- 旧世代へ戻す場合は、`.config/legacy/stow/{name}/` を対応する旧ルートの元の階層へ戻す必要がある。既存の移動先は上書きせず、衝突があれば保護して停止する。
- Hermes YAMLを戻す場合は `.config/hermes/config.yaml` から `hermes/.hermes/config.yaml` へ復元し、macOS/WSL両方の宣言も旧参照へ戻す必要がある。両パスに既存ファイルがある場合は上書きせず保護して停止する。
- 旧世代のHome Manager設定は移動後の旧絶対パスを参照しており、世代ロールバックだけでは復旧できない可能性がある。旧ソース配置と宣言の復元を世代切替と分けて扱う。
- 非適用のparse確認、flake check/build、Home Managerの実適用、旧世代との互換性はそれぞれ別の検証段階である。macOS snapshotでのcheck/buildと15ファイルのblob一致は確認済みだが、実リポジトリ全体のcheckではない。適用、WSL実機状態、旧参照全件、旧世代互換性は未確認。
- Git操作、ファイル移動、YAML/認証情報/`.env`の読取り、Home Manager適用はこの記録の更新作業では行わない。既存の未コミット設定・スキルは保護対象。

### Hermes YAMLの現在の所有（2026-12-11）

- macOSの`~/.hermes/config.yaml`は通常ファイルとして手動管理し、Home ManagerからGitソースを配置しない。macOSの他のHermes宣言は維持する。
- WSLではHermes YAMLの宣言だけが移行済みだが、適用・実機状態は未検証。
- 先のmacOS snapshot buildで生成物リンクがあった結果は、macOS宣言削除前の履歴である。宣言削除後の最新build結果は、後続の「最新の検証補足」に記録する。
- Home Manager適用は別途明示承認が必要であり、行っていない。旧ソース、旧世代パスと復旧用配置は維持する。

### 最新の検証補足

更新したmacOS宣言を含むNix-only temporary snapshotで`nix flake check --offline --no-write-lock-file`とmacOS activationPackage build（`--offline --no-link --no-write-lock-file`）が成功した。checkには未知の`homeManagerModules`出力warningがあった。生成generationには`home-files/.hermes/config.yaml`がなく`SOUL.md`がある。macOS/WSL hostのNix parse成功と、WSL宣言の新パスの静的確認も済んだ。実repo全体のflake checkではなく、WSL実機は未検証である。

通常ファイル`~/.hermes/config.yaml`はinode/size/modeが変わらず、そのまま維持されている。内容は読んでいない。生成activationのcleanup scriptでは管理リンクではない通常ファイルがskipされることを確認したが、実switchは行わず、cleanup以外を含む全副作用も未検証。今回の変更はmacOS/WSLとも未適用である。これは過去のWSL適用履歴を否定せず、今回の変更のみ未適用であることを示す。

旧世代へ戻す場合に限り、旧ソースと宣言を復元する。今回のmacOS宣言を元に戻す必要があるのは、この旧世代復旧手順を行う場合だけである。旧世代の復旧手順自体は維持する。
