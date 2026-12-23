# YT-Presence

YouTube などの再生状況を Discord Rich Presence に表示する Windows 向けツールです。

## 対応サービス

- YouTube
- YouTube Music
- Amazon Prime Video

## 構成とデータの流れ

1. `extension/` の Chromium 拡張機能が対応サイトの再生情報を読み取ります。
2. 拡張機能の Service Worker が、同じブラウザー内では先に再生したタブを優先し、`ws://127.0.0.1:3000` へ情報を送信します。
3. `daemon/` の Go 常駐プログラムが接続ごとの優先度を管理し、Discord IPC 経由で Rich Presence を更新します。
4. `daemon/installer/` のインストーラーはデーモンをユーザー領域に配置し、Windows のスタートアップに登録します。

拡張機能は `content.js` をページ側で動かすため、`content_loader.js` から注入します。設定ポップアップは `popup.html` と `popup.js` です。

## ディレクトリ

| パス | 内容 |
| --- | --- |
| `extension/` | Manifest V3 拡張機能。Chrome の「パッケージ化されていない拡張機能を読み込む」でフォルダーを指定 |
| `daemon/main.go` | WebSocket サーバー、セッション選択、Discord Rich Presence 更新 |
| `daemon/installer/main.go` | デーモンを埋め込み、インストールと自動起動登録を行う Windows インストーラー |
| `daemon/vendor/` | Go 依存ライブラリ。`rich-go` は Activity Type のローカル変更を含む |
| `extension.zip` | `extension/` と同内容の拡張機能 ZIP。展開したフォルダーを Chrome の「パッケージ化されていない拡張機能を読み込む」で指定 |
| `yt-presence-installer.exe` | ビルド済みのインストーラー |

## 開発・ビルド

Go のモジュール宣言は `daemon/go.mod` にあり、Go 1.26.4 を指定しています。ビルドは次の順で行います。

```powershell
# リポジトリのルートから
go build -C daemon -o installer/yt-presence.exe .
go build -C daemon/installer -o ../../yt-presence-installer.exe .
```

インストーラーのソースは `daemon/installer/yt-presence.exe` を `go:embed` で取り込みます。デーモンを変更した場合は、インストーラーを作る前に最初のコマンドで埋め込み対象を更新してください。

拡張機能を開発中に確認する場合は、ブラウザーの拡張機能管理画面から `extension/` を読み込みます。実動作の確認には Windows、Discord、対象サービス、ローカルデーモンが必要です。
