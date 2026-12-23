# 報告: extension.zip の再生成（#13）

- 作成: 2026-12-23 23:02
- 状態: 要確認（受け入れ条件 3 の Chrome UI 手動読み込み確認待ち・PR 監査結果待ち）
- 計画: `docs/plans/plan-基本計画-extension-zip再生成-20261223225338.md`

## 実施内容

- `git -c core.autocrlf=false archive --format=zip -o extension.zip origin/main:extension` により、`origin/main`（`76be173`）の `extension/`（7 ファイル）とバイト単位で一致する `extension.zip` を再生成した（`./` プレフィックスなしのルート直下構成・LF 改行）。
  - 補足: Windows 環境では `core.autocrlf=true` の影響で通常の `git archive` が CRLF 変換を行うため、`-c core.autocrlf=false` を明示して Git blob（LF）と一致させた。
- `README.md:28` の `extension.zip` 行から Amazon Prime Video 未対応の記述（回避策）を削除し、`extension/` と同内容である旨へ更新した。
- `extension/`、`daemon/`、`yt-presence-installer.exe` は変更していない。

## 検証証跡

| # | 受け入れ条件 | 手段 | 結果 | 証跡 |
| --- | --- | --- | --- | --- |
| 1 | `extension.zip` の全ファイルが既定ブランチの `extension/` と一致し、不足・余剰ファイルがない | 一時フォルダーへ展開し、エントリ一覧・ファイル数・各ファイルの SHA-256 を `git cat-file -p origin/main:extension/<file>` と照合 | PASS | 7 / 7 ファイル完全一致（余剰・`./` プレフィックスなし）。展開ファイルの `node --check` 4 件および `manifest.json` 解析（`manifest_version=3`, `version=2.0`, `cs_matches=9`, `war_matches=5`）もすべて成功 |
| 2 | ZIP に未公開コードが含まれない | `origin/main` コミットハッシュ（`76be1737da3d3bf08e121892d72dc8ca73b8251b`）・`git diff origin/main HEAD -- extension/` の空確認、および展開ファイル内の `audible` / `smtc` 検索 | PASS | `extension/` 差分 0 行、`audible` / `smtc` 0 件 |
| 3 | 展開した ZIP が Chrome の「パッケージ化されていない拡張機能を読み込む」でエラーなく読み込める | (a) ローカル Chrome（`159.0.8154.113`）の一時プロファイルで `--load-extension` を試行、(b) Chrome UI での手動確認 | 未検証 | (a) 製品版 Chrome では `--load-extension` が無効化されており（`Unpacked mean = 0.0`）、CLI からは非パッケージ拡張を読み込めなかった。(b) PR 作成後にマージ前でユーザーによる手動確認を依頼する |
| 4 | `README.md` の `extension.zip` 行から Prime Video 未対応の記述が削除されている | `git diff -- README.md` および `README.md` 内の「未対応」検索 | PASS | `README.md:28` を更新、「未対応」0 件 |
| 5 | 既存の自動検証およびスコープ外の無変更（回帰確認） | `ai-verify` 実行および `git diff --stat origin/main...HEAD` 確認 | PASS | `ai-verify` 5 / 5 PASS（`docs/verifications/verify-20261223230211.md`）。`extension/`・`daemon/`・`yt-presence-installer.exe` に変更なし |

## 監査

- 計画監査: 監査役による 2 ラウンド監査で `APPROVE`（R1 で 3 点修正、R2 指摘なし）。
- PR 差分監査: PR 作成後に監査役が実施し、結果は PR コメントに記録する。

## 未検証・残タスク

- 受け入れ条件 3（展開した `extension.zip` を Chrome の `chrome://extensions` から「パッケージ化されていない拡張機能を読み込む」で読み込み、エラーがないことの確認）は、マージ前にユーザー側での手動確認が必要。
- 手動確認手順:
  1. このブランチの `extension.zip` を任意の空フォルダーへ展開する。
  2. Chrome で `chrome://extensions` を開き、デベロッパーモードを ON にする。
  3. 「パッケージ化されていない拡張機能を読み込む」で展開先フォルダーを指定し、エラーが出ず YT-Presence 2.0 が読み込まれること（および詳細画面のサイトアクセスに Amazon / Prime Video が含まれること）を確認する。
