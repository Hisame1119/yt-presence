# 基本計画: extension.zip の再生成（#13）

- 作成: 2026-12-23 22:53
- 対象 Issue: #13
- 基点: `origin/main`（`76be173`）
- 見込みの規模: 2 ファイル・約 2 行（`docs/plans`・`docs/reports`・`docs/INDEX.md` を除く。内訳: `README.md` 1 行変更・`extension.zip` バイナリ 1 ファイル更新）

## 目的

公開済みの `extension/` フォルダーと内容が一致するように `extension.zip` を再生成し、`README.md` から `extension.zip` の Amazon Prime Video 未対応の記述（回避策）を取り除く。

## 調査結果（Issue の前提との照合）

現在のコードおよび Git 履歴で確認した結果は次のとおり。

1. **`extension.zip` の最終更新日時**: 事実と一致。`extension.zip` の最終更新は `56275c8`（2026-06-20 23:27）。その後 `extension/` には 2026-06-21 に 6 コミット（`b218f97`〜`89041c8`: Amazon Prime Video 対応、マルチセッション優先制御、タイトルフィルター修正等）が入っている。
2. **差分ファイル**: 事実と一致（改行・ZIP 構造の補足あり）。Git blob（LF）基準で差分があるのは `extension/background.js`・`extension/content.js`・`extension/manifest.json` の 3 ファイル（`git diff 56275c8..HEAD -- extension/`）。他の 4 ファイル（`extension/content_loader.js`・`extension/icon.png`・`extension/popup.html`・`extension/popup.js`）は LF 基準で同一（Windows 作業ツリーは `core.autocrlf=true` のため CRLF）。既存 `extension.zip` は `./` ディレクトリエントリおよび `./` プレフィックス付きの 8 エントリ構成・LF 改行。
3. **`manifest.json` の URL 記載**: 事実と一致。既存 ZIP 内の `./manifest.json` には YouTube / YouTube Music のみ記載。現行 `extension/manifest.json:30-36` および `extension/manifest.json:51-53` には Amazon / Prime Video の URL が含まれている。
4. **`README.md` の記載**: 事実と一致。`README.md:28` に「拡張機能の ZIP。Amazon Prime Video には未対応のため、利用する場合は `extension/` を読み込む」とある。
5. **未公開機能の有無**: 混入なし。`origin/main` の `extension/` は 7 ファイルのみ（`git ls-files extension/`）で、Audible / SMTC に関する記述は 0 件。現行状態で `ai-verify`（5 項目）は全件 PASS。

## 決定事項

1. **ZIP の内部構造と改行コード**: `git archive --format=zip -o extension.zip origin/main:extension` により生成する。`./` プレフィックスなしのルート直下構成（7 ファイル）かつ Git 管理どおりの LF 改行とする。これにより未追跡ファイルの混入を防ぎ、Windows の「すべて展開」後にそのまま Chrome で読み込みやすい構造にする。
2. **`README.md` の文言と範囲**: `README.md:28` を「`extension/` と同内容の拡張機能 ZIP。展開したフォルダーを Chrome の「パッケージ化されていない拡張機能を読み込む」で指定」へ更新する。`開発・ビルド` 節への ZIP 作成手順の追記は行わない（スコープ外）。
3. **受け入れ条件 3（Chrome 手動読み込み確認）の扱い**: 実装側で自動検証（全ファイル SHA-256 一致、`ai-verify`、ローカル Chrome の一時プロファイルでの `--load-extension` 起動・エラー確認）まで実施して PR を作成し、Chrome UI での最終手動確認はマージ前にユーザーの確認を待つ（自動マージしない）。
4. **`extension/` 配下の変更**: `extension/manifest.json:4-5`（`version`・`description`）を含め、`extension/` 配下は一切変更しない。

## 変更内容

対象は `extension.zip`、`README.md`、および `docs/`（本計画・報告・`docs/INDEX.md`）のみ。`extension/`、`daemon/`、`yt-presence-installer.exe` は変更しない。

1. **`extension.zip` の再生成**
   - ワークツリーで `git archive --format=zip -o extension.zip origin/main:extension` を実行し、`origin/main` 上の `extension/`（7 ファイル）と完全一致する ZIP に置き換える。
2. **`README.md` の更新**
   - `README.md:28` を次の行へ変更する。
     - 変更前:
       `| \`extension.zip\` | 拡張機能の ZIP。Amazon Prime Video には未対応のため、利用する場合は \`extension/\` を読み込む |`
     - 変更後:
       `| \`extension.zip\` | \`extension/\` と同内容の拡張機能 ZIP。展開したフォルダーを Chrome の「パッケージ化されていない拡張機能を読み込む」で指定 |`

## 受け入れ条件と検証方法

| # | 受け入れ条件 | 検証方法 |
| --- | --- | --- |
| 1 | `extension.zip` の全ファイルが既定ブランチの `extension/` と一致し、不足・余剰ファイルがない | 一時フォルダーへ `extension.zip` を展開し、エントリ一覧（ディレクトリ余剰や隠しファイルがないこと、7 ファイルであること）と各ファイルの SHA-256 を `git cat-file -p origin/main:extension/<file>` のバイト列と照合して全件一致を確認 |
| 2 | ZIP に未公開コードが含まれない | `git archive origin/main:extension` の入力元が `origin/main`（`76be173`、rebase 時は最新の `origin/main`）であることをコミットハッシュおよび `git diff origin/main HEAD -- extension/` が空であることで確認し、展開したファイル全体で `audible` / `smtc` が 0 件であることを確認 |
| 3 | 展開した ZIP が Chrome の「パッケージ化されていない拡張機能を読み込む」でエラーなく読み込める | (a) 一時プロファイルでローカル Chrome に `--load-extension=<展開先>` を渡して起動し、起動エラーや拡張読み込み失敗がないか補助確認する。(b) Chrome UI での最終手動確認は PR 作成後にユーザーへ依頼し、確認完了までマージを待つ（確認前は報告を「要確認」とする） |
| 4 | `README.md` の `extension.zip` 行から Prime Video 未対応の記述が削除されている | `README.md:28` の差分を確認し、`README.md` 内で「未対応」を検索して 0 件であることを確認 |
| 5 | 既存の自動検証およびスコープ外の無変更（回帰確認） | `pwsh ~/Developments/.ai/scripts/ai-verify.ps1` が 5/5 PASS すること、`git diff --stat origin/main...HEAD` に `extension/`・`daemon/`・`yt-presence-installer.exe` の変更が含まれないことを確認 |

## 進め方・展開・ロールバック

1. 本計画の監査が `APPROVE` になった後、計画をコミット・プッシュして承認待ちへ移行する。
2. 承認後、`extension.zip` の再生成・`README.md` の更新・自動検証（`ai-verify`、SHA-256 照合、Chrome 補助確認）・報告作成を行い、PR を作成する。
3. PR 差分の監査（規模条件に従い小規模なら自己確認、超過時は別担当の監査）および CI 通過後、受け入れ条件 3 の Chrome 手動確認をユーザーへ依頼する。
4. ユーザーの確認完了後に既定ブランチへマージし、ワークツリーを片付ける。GitHub Release の作成や拡張ストア公開は行わない。
5. **ロールバック**: 問題が見つかった場合はマージコミットを `git revert` するだけで、変更前の `extension.zip` と `README.md` へ戻せる。

## リスク

- **ZIP 構造変更（`./` プレフィックス除去）**: 既存 ZIP は `./background.js` のように `./` プレフィックスを含んでいたが、標準的なルート直下構成（`background.js` 等）へ変わる。Windows エクスプローラーの「すべて展開」および主要解凍ツールでは同じフォルダー構成に展開され、むしろ互換性が高い。展開テストで直接確認する。
- **改行コード（LF / CRLF）**: Windows 作業ツリーは `core.autocrlf=true` で CRLF チェックアウトされるため、作業ツリーから ZIP を作ると Git 管理内容（LF）とバイト不一致になる。`git archive origin/main:extension` を使うことで Git blob（LF）と完全一致させる。
- **手動確認待ちによるマージ保留**: 受け入れ条件 3 は Chrome UI での手動確認を必須としているため、PR 作成後すぐにはマージせずユーザー確認を待つ。確認漏れを防ぐため、報告書のステータスは確認完了まで「要確認」とする。
