# previewctl

Windows、macOS、Linux 上でローカル Web プレビューや開発サーバー（Vite / Next.js / 静的 HTTP サーバー等）の起動・状態確認・ログ閲覧・停止を安全に管理するためのエージェントスキルです。

## 概要と特徴

- **クロスプラットフォーム対応の CLI 自動セットアップ**: 初回実行時に OS（Windows / macOS / Linux）と CPU アーキテクチャ（x64 / ARM64）を自動判定し、[kamedesuyo/previewctl](https://github.com/kamedesuyo/previewctl) のピン留めリリース（`v0.1.1`）を取得します。
- **SHA-256 検証とローカルキャッシュ**: 同梱の `scripts/checksums.txt` でアーカイブと実行バイナリのハッシュを検証し、スキル外のキャッシュディレクトリへ保存します。有効なキャッシュがあればオフラインで検証・再利用し、`PATH` 変更や管理者権限は不要です。
- **ポート自動割り当てと安全なプロセス管理**: 空きポート割り当て、TTL による自動停止、監督プロセス経由でのプロセスツリー単位の停止を提供します。ポート番号や PID だけを根拠に他プロセスを終了しません。
- **状態・ログの JSON 出力**: 稼働一覧や標準出力・標準エラーログの末尾を JSON で取得でき、環境診断には `doctor` を使えます。

## 必要条件

- **Windows（x64 / ARM64）**: PowerShell 5.1 以上
- **macOS / Linux（x64 / ARM64）**: `sh`、`curl`、`tar`、`sha256sum`（または `shasum`）
- **ネットワーク**: 初回またはキャッシュ再取得時に [GitHub Releases](https://github.com/kamedesuyo/previewctl/releases/tag/v0.1.1) への HTTPS アクセスが必要（スキル自体に Go / Python / Node.js ランタイムは不要）
- **プレビュー対象アプリ**: 起動する開発サーバー自体のランタイム・依存パッケージは別途必要

## 導入方法

### `npx skills` を使う場合（Node.js 22.20+）

```sh
npx skills add kamedesuyo/skills --skill previewctl
```

単体リポジトリから直接導入する場合は `npx skills add kamedesuyo/previewctl --skill previewctl` も利用できます。

### 手動配置する場合

[kamedesuyo/skills](https://github.com/kamedesuyo/skills) の `skills/previewctl/` ディレクトリ一式をご利用のエージェントのスキル格納先へコピーしてください。入口は [SKILL.md](SKILL.md) です。

### ディレクトリ構成

```text
skills/previewctl/
├── LICENSE
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── scripts/
    ├── VERSION         # 取得する previewctl バイナリのピン留めバージョン
    ├── checksums.txt   # 各 OS / CPU 向けアーカイブ・バイナリの SHA-256 チェックサム
    ├── setup.ps1       # Windows 用セットアップ・バイナリ解決スクリプト
    └── setup.sh        # macOS / Linux 用セットアップ・バイナリ解決スクリプト
```

## 使い方

### 1. CLI の準備

セッションごとに 1 回、ホスト OS 用のセットアップスクリプトを実行して `previewctl` 実行ファイルのパスを取得します。`<skill-directory>` は `SKILL.md` を含むディレクトリの絶対パスへ置き換えてください。以後も返された実行ファイルを使い、PATH 上の別版で代用しないでください。

**Windows（PowerShell）**

```powershell
$previewctl = & '<skill-directory>/scripts/setup.ps1'
& $previewctl version
& $previewctl list --json
```

**macOS / Linux（POSIX シェル）**

```sh
PREVIEWCTL="$(sh '<skill-directory>/scripts/setup.sh')"
"$PREVIEWCTL" version
"$PREVIEWCTL" list --json
```

※ 環境変数 `PREVIEWCTL_CACHE_DIR` でバイナリのキャッシュ保存先を変更できます。

### 2. プレビューの起動と確認

1. 事前に `list --json` を実行し、同じ作業ディレクトリ・コマンドで稼働中のプレビューがあれば再利用します。
2. フォアグラウンド起動コマンドを指定して `start` を実行します。アプリ側が `127.0.0.1` にバインドし、割り当てられた `{port}` または環境変数 `PORT` を使うように指定してください（`HOST=127.0.0.1`、`PREVIEW_URL` も渡されます）。

```sh
"$PREVIEWCTL" start --name <name> --cwd <absolute-project-directory> --run '<foreground-command>' --json
```

- Windows では `& $previewctl` を使用します。`--run` は Windows で `cmd.exe`、macOS / Linux で `/bin/sh` に渡されるため、そのシェルに合う引用符・変数記法を使ってください。
- `--run` 内で `&` や `nohup` などによるバックグラウンド化・デーモン化は行わないでください。
- `running` は TCP 接続成功を示します。HTTP レスポンスやページ表示の正常性は返却された URL で別途確認してください。

### 3. 主なサブコマンドとオプション

| コマンド | 用途 |
| --- | --- |
| `start --name <name> --cwd <dir> --run '<cmd>' --json` | プレビューをバックグラウンドで起動 |
| `list --json` | 稼働中のプレビュー一覧と状態を確認 |
| `list --all --json` | 停止済み履歴も含めて一覧表示 |
| `logs --id <id> --tail <lines> --json` | 標準出力・標準エラーログの末尾と保存先パスを取得 |
| `stop --id <id> --json` | 指定 ID のプレビューと子プロセスを停止 |
| `cleanup --json` | 期限切れプレビューの停止と停止済み登録の削除 |
| `open --id <id>` | 対象プレビューの URL をシステムブラウザで開く |
| `doctor` | OS・CPU・シェル・状態ディレクトリ・ポート利用状況を診断 |

**`start` の主なオプション**: `--ttl <duration>`（既定 `1h`）、`--wait <duration>`（既定 `10s`）、`--port <port>`、`--pinned`、`--force`。

**状態ディレクトリの変更**: `--state-dir <directory>` または環境変数 `PREVIEWCTL_STATE_DIR` で変更できます（全サブコマンドで同じ設定を維持してください）。状態ファイルには制御用認証情報が含まれるため、リポジトリや共有ディレクトリには配置しないでください。

CLI の詳細仕様・直接インストール手順は [kamedesuyo/previewctl](https://github.com/kamedesuyo/previewctl) を参照してください。

## ライセンス

MIT License（詳細は [LICENSE](LICENSE) を参照してください）。
