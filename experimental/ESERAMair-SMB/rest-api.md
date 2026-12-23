# REST API

Web UI が使用している HTTP API です。プログラムから ESERAMair-SMB を操作したい場合に使えます。

> [!WARNING]
> 実験版ファームウェアの API です。今後の更新で仕様が変わる可能性があります。
> 認証はありません。信頼できないネットワークに公開しないでください。

## 共通仕様

- ポート: 8080（例: `http://eseram.local:8080/hello`）
- 対応メソッド: GET、POST、DELETE、OPTIONS
- レスポンス: JSON またはバイナリ
- CORS 対応（`Access-Control-Allow-Origin: *`）

## エンドポイント一覧

### 状態・バージョン

| メソッド | パス | 概要 |
|---|---|---|
| GET | `/hello` | 疎通確認。`{ "message": "Hello, world!!" }` を返す |
| GET | `/version` | ファームウェアのバージョン文字列 |
| GET | `/msx/power` | MSX 電源状態（`off` / `on` / `unknown`） |
| GET | `/smb/status` | SMB 設定と接続状態 |
| GET | `/smb/mount` | 現在のモードと接続先 |

### SMB 設定

| メソッド | パス | 概要 |
|---|---|---|
| POST | `/smb/mount` | モードと接続先を設定 |
| POST | `/smb/directory` | directory モードの接続先を設定 |
| GET | `/smb/auth` | 認証情報の設定有無 |
| POST | `/smb/auth` | 認証情報を保存 |
| GET | `/smb/shares?server=<IPv4>` | サーバ上の共有名一覧 |
| GET | `/smb/entries?server=<IPv4>&share=<share>&path=<path>` | 共有ディレクトリの一覧 |
| POST | `/smb/directories` | 共有上にディレクトリを作成 |

モード切替の規則は Web UI / コンソールと同じです（MSX 電源 OFF 必須、directory モードを跨ぐ切替は Pico 再起動、前モードの接続先は削除）。
directory モードの読み取り専用設定は REST API ではできません（常に読み書き可）。読み取り専用にしたい場合はコンソールの `smb mount dir URL readonly` を使ってください。

### ディスクイメージ（image モード）

| メソッド | パス | 概要 |
|---|---|---|
| POST | `/smb/image` | イメージを選択 |
| DELETE | `/smb/image` | イメージの選択を解除 |
| POST | `/smb/image/create` | 空イメージの作成を開始 |
| GET | `/smb/image/create/status?id=<job_id>` | 作成ジョブの状態 |
| POST | `/smb/image/create/cancel?id=<job_id>` | 作成ジョブのキャンセル |

### イメージ内 FAT（image モード）

| メソッド | パス | 概要 |
|---|---|---|
| GET | `/fat/partitions` | パーティション一覧 |
| POST | `/fat/mount?partition=N` | パーティションをマウント |
| GET | `/fat/status` | FAT のマウント状態 |
| GET | `/fat/files` | ファイル一覧 |
| GET | `/fat/files/<filename>` | ファイルダウンロード |
| POST | `/fat/files/<filename>` | ファイルアップロード |
| POST | `/fat/uploads` | 分割アップロードの開始 |
| POST | `/fat/uploads/<upload_id>?offset=<offset>` | 分割アップロードの継続 |
| POST | `/fat/uploads/<upload_id>/complete` | 分割アップロードの完了 |
| DELETE | `/fat/uploads/<upload_id>` | 分割アップロードのキャンセル |
| POST | `/fat/directories/<dirname>` | ディレクトリ作成 |
| DELETE | `/fat/files/<filename>` | ファイル削除 |
| POST | `/fat/rename?src=<src>&dst=<dst>` | リネーム／移動 |

directory モードでは FAT のファイル操作はできません（`GET /fat/partitions`、`GET /fat/status` の照会は状態を返しますが、イメージが開かれていないため操作系はエラーになります）。

## 使用例

```bash
curl http://eseram.local:8080/hello
curl http://eseram.local:8080/smb/status
curl "http://eseram.local:8080/smb/shares?server=192.168.2.101"
```

<!-- TODO: リクエスト／レスポンスの詳細スキーマを載せるか要判断（現行は一覧のみ） -->
