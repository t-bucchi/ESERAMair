# USB コンソールコマンド

Pico の USB CDC から利用するコンソール向けのコマンド一覧です。
ESERAMair を micro USB ケーブルで PC と接続し、シリアルターミナルで開いてください。

- `help` で利用可能コマンドを表示します。
- プロンプトは Wi-Fi 状態を表示します。接続中は IP アドレス（例 `192.168.2.100> `）、未接続時は `Scanning> `、`Not conn> `、`No net  > `、`No IP   > ` などです。

## よく使うコマンド

### wifi — Wi-Fi 設定

```text
wifi status                     現在の接続状態と接続先 SSID を表示
wifi ssid                       保存済みの SSID 一覧を表示（SSID のみ）
wifi ssid "SSID" "PASSWORD"     SSID1 を保存
wifi ssid2 "SSID" "PASSWORD"    SSID2 を保存（ssid1〜ssid5 まで最大5件）
wifi ssid2 del                  SSID2 を削除
```

- パスワード省略時はパスワードなし AP として保存します。
- SSID の保存・削除時は現在の接続を切断し、新しい設定で接続し直します。
- 登録済み SSID が1つだけの場合は削除できません。

### status — 状態表示

Wi-Fi の接続状態、SMB の動作モードと接続状態、CPLD の状態（DIPSW、MSX 電源など）を表示します。

SMB は次の2行で表示されます。

```text
SMB mode: directory
SMB status: Connected
```

- `SMB mode` は `image`、`directory`、`none` のいずれかです。設定を読み取れない場合は `unavailable` になります。
- `SMB status: Connected` は接続済みです。未接続の場合は、`Waiting for Wi-Fi`、`Connecting` などの状態や、接続できない理由が表示されます。
- image モードでは、直近の接続・通信エラーがあると `SMB error: ...` も表示されます。
- `SMB mode: none` と `SMB status: Not configured` は接続先が未設定であることを示します。

### smb — SMB 設定

```text
smb setauth USER DOMAIN PASSWORD    SMB 認証情報を保存
smb mount                           現在のモードと接続先を表示
smb mount image URL                 image モードで接続先を設定
smb mount dir URL [readonly]        directory モードで接続先を設定（readonly は読み取り専用）
smb unmount                         選択を解除（接続先設定も削除されます）
smb ls smb://server/                共有名の一覧
smb ls smb://server/share/path      共有ディレクトリの一覧
smb tzoffset                        タイムゾーンオフセット（分）を表示
smb tzoffset MINUTES                オフセットを保存（-720〜840、初期値 +540＝JST）
```

URL の形式は `smb://server/share/path` です。サーバは IP アドレスで指定してください。

モード切替の規則:

- 変更は MSX 電源 OFF の状態で行ってください。電源 ON、または電源状態を確認できない場合は受け付けません。
- directory モードへの変更と、directory モードからの変更（directory→image、directory の unmount 等）は Pico の再起動が必要です。`Restart Pico now? [y/N]` と確認されるので、`y`（または `Y`）を押すと再起動します。それ以外のキーを押すと変更は取り消されます。
- 同じモードで接続先だけ変更する場合と、未選択 ⇔ image の切替は再起動なしで切り替わります。
- モードを切り替えると前モードの接続先は削除されます。

注意:

- 認証情報は暗号化されずに保存されます。
- パスワードを含むコマンドを入力する際は、画面やログの扱いに注意してください（ファームウェア自体はパスワードを表示・ログ出力しません）。

### hostname — ホスト名

```text
hostname            現在のホスト名を表示（既定は eseram）
hostname <name>     ホスト名を保存（最大31文字）
```

Web UI は `http://<hostname>.local` で開けます。

### ip — ネットワーク設定

```text
ip show                                     現在の IP 設定を表示
ip dhcp                                     DHCP モードへ切替
ip static <address> <netmask> <gateway> <dns>   固定 IP に設定
```

### ping — 疎通確認

```text
ping <ip>           IPv4 アドレスへ最大6回 ping
```

### ver — バージョン表示

CPLD と Pico ファームウェアのバージョンを表示します。

## その他のコマンド

通常の使用では不要な、保守・診断用コマンドです。

| コマンド | 概要 |
|---|---|
| `fat ls [path]` など | SMB イメージ内 FAT の操作（一覧、作成、削除、リネーム等）。image モード用 |
| `log` / `log level <...>` | ログレベル（error/warn/info/debug）の表示・設定と診断情報 |
| `sram read/write/dump/fill` | SRAM の読み書き（破壊的テスト含む。MSX 電源 OFF で使用） |
| `smb read/write URL ADDR SIZE` | SMB ファイルと SRAM 間の転送 |
| `factory_reset confirm` | 設定を全消去して初期化 |

`factory_reset confirm` を実行すると、Wi-Fi 設定や SMB 認証情報を含む保存データがすべて消えます。
