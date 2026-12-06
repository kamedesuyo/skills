# kamedesuyo / skills

![Agent Skills](https://img.shields.io/badge/Agent-Skills-111827)
![License](https://img.shields.io/badge/License-MIT-green)

コーディングエージェント（Codex / Claude Code / Antigravity など）向けの自作 **Agent Skills** コレクションです。  
開発サーバー管理や人間承認の安全削除キューなど、ローカル開発を安全に進めるためのツール連携スキルをまとめています。

---

## スキル一覧

| スキル | 概要 | 対応環境 | 入口・本体 |
| --- | --- | --- | --- |
| **[previewctl](skills/previewctl/)** | ローカル Web プレビュー・開発サーバー（Vite / Next.js / 静的サーバー等）の空きポート割り当て、URL・ログ管理、TTL 自動停止を安全に行う | Windows / macOS / Linux | [README](skills/previewctl/README.md) · [SKILL.md](skills/previewctl/SKILL.md) · [本体 repo](https://github.com/kamedesuyo/previewctl) |
| **[delwork](skills/delwork/)** | 大きめの不要物や削除拒否されたファイルを AI が「削除待ちキュー」へ積み、人間が対話 CLI や通知領域トレイから確認して削除する安全ワークフロー | Windows 10 / 11 | [README](skills/delwork/README.md) · [SKILL.md](skills/delwork/SKILL.md) · [本体 repo](https://github.com/kamedesuyo/delwork) |

---

## 導入方法

### `npx skills` を使う場合（Node.js 22.20+）

使いたいスキル名を指定して導入します。

```sh
# previewctl を導入
npx skills add kamedesuyo/skills --skill previewctl

# delwork を導入
npx skills add kamedesuyo/skills --skill delwork
```

- すべてのプロジェクトで使う場合は `-g`、対象エージェントを絞る場合は `-a codex` などを付けてください。
- 導入後はエージェントのスキルを再読み込みするか、エージェントを再起動してください。
- 削除する場合は `npx skills remove <skill-name>`（グローバル導入時は `-g` 付き）を使います。

### Node.js を使わずに手動導入する場合

このリポジトリを取得し、`skills/<skill-name>/` ディレクトリ一式をご利用のエージェントのスキル配置先へコピーしてください。各スキルの入口は `SKILL.md` です。

---

## リポジトリ構成

```text
skills/
├── README.md
└── skills/
    ├── previewctl/   # ローカル Web プレビュー・開発サーバー管理（v0.1.1 CLI 自動取得付き）
    └── delwork/      # 人間承認の Windows 削除待ちキュー（v0.1.0 CLI・トレイ自動取得付き）
```

---

## 各スキルのハイライト

### `previewctl`
開発サーバーの多重起動やポート番号決め打ちでの誤終了を防ぐためのスキル＆ポータブル CLI です。初回利用時に OS / CPU 別の実行バイナリを [kamedesuyo/previewctl](https://github.com/kamedesuyo/previewctl) の Releases から SHA-256 検証付きで自動取得・キャッシュします。

### `delwork`
AI エージェントが「大きめの旧構成」や「権限・承認レビューで削除拒否された対象」を勝手に消さず、確認根拠付きで削除待ちキューへ登録します。人間が後から対話 CLI または Rust 製 Windows 通知領域トレイ（[kamedesuyo/delwork](https://github.com/kamedesuyo/delwork)）で一覧を見て、残す項目を選びながら安全に削除できます。

---

## ライセンス

MIT License（詳細は各スキルディレクトリ内の `LICENSE` を参照してください）。
