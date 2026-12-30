# REST API仕様

ESERAMair は REST API を実装しています。

WebUI で SRAM の内容を操作するために作ったものですのであまり充実はしていませんが、
面白い使いみちがあるかもしれないので公開します。

# 注意事項

- Raspberry Pi Picoで動かしていることもあり、認証や暗号化は行っていません。<br />
閉じられたネットワークで使うなど、セキュリティ対策はネットワーク環境側で行ってください。
- 一度に1つのリクエストしか受け付けられません
- パラメータのチェックなどは最低限しかしていないので、あまり無茶なリクエストを投げたりしないでください
- Pico がハングしたら、MSXの電源をOFF/ONしてください。MSXのリセットでは Pico はリセットされないため

# エンドポイント

https ではなく http で、ESERAMair の IPアドレスの ポート 8080 にアクセスします。

例:
```
$ curl http://192.168.1.100:8080/hello
{ "message": "Hello, world!!" }
```

操作系APIの成功レスポンスがJSONの場合、`result` は常に `"ok"` になります。
成功判定はHTTPステータスコード（2xx）を正とします。
ファイル一覧やファイル情報など、取得対象のデータを返すGET APIには `result` は付きません。
エラー時のJSONレスポンスには `result` を付けず、`error` を返します。

## GET /hello
- テスト用のエンドポイントです。固定メッセージを返します。
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body: `{ "message": "Hello, world!!" }`


## GET /ram
- 1MBのSRAMの内容をバイナリで取得します。
- Parameters:
  - start: 開始アドレス（省略時0）
  - size: サイズ (省略時は末尾まで)
  - filename: 省略可
- Response:
  - 200 OK
  - Content-Type: application/octet-stream
  - Body: SRAMデータ
- Error:
  - 400 Bad Request: `start` が範囲外など
  - 500 Internal Server Error: バス制御取得失敗など



## POST /ram
- SRAMにデータを書き込みます。
- 書き込み範囲がFAT領域（`0x20000`以降）と重なる場合は、ボディ全体を書き終えた後にメディア変更を通知します。
- Parameters:
  - start (optional): 書き込み開始アドレス（省略時0）
- Request:
  - Body: data to write
  - Headers:
    - Content-Length: 必須（書き込みサイズ）。`start + Content-Length <= TOTAL_RAM_SIZE` を満たす必要あり。
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body:
    ```json
    {
      "result": "ok",
      "start": 4096,
      "size": 256
    }
    ```
  - `start`: 実際の書き込み開始アドレス
  - `size`: 実際に書き込んだバイト数（`Content-Length` と一致）
- Error:
  - 400 Bad Request: `start` が範囲外など
  - 500 Internal Server Error: バス制御取得、SRAM書き込み、またはメディア変更通知の失敗



### POST /ram/fill
- SRAMを特定のデータで埋め尽くします。
- 書き込み範囲がFAT領域（`0x20000`以降）と重なる場合は、埋め終わった後に `POST /ram` と同じメディア変更通知を行います。
- Parameters:
  - start: 書き込み開始アドレス(省略したら0)
  - size: 書き込みサイズ(省略したら末尾まで)
  - data: 書き込む値(省略したら0)
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body:
    ```json
    {
      "result": "ok",
      "start": 4096,
      "size": 256
    }
    ```
  - `start`: 実際の書き込み開始アドレス
  - `size`: 実際に埋めたバイト数
- Error:
  - 400 Bad Request: start + size がSRAM範囲外
  - 500 Internal Server Error: SRAM書き込みまたはメディア変更通知の失敗


## POST /nextor/install
- ファームウェアに内蔵された Nextor ROM（128 KiB）を SRAM の先頭（アドレス `0x00000`）へ書き込みます。対象領域の SRAM 内容は上書きされます。
- Request:
  - Body: なし
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body: `{ "result": "ok" }`
- Error:
  - 500 Internal Server Error: Nextor ROM のサイズが不正、または SRAM への書き込みに失敗



## GET /fat/status
- FATドライバおよびマウント状態を返します（状態照会エンドポイント）。
- ポリシー: 状態判定が可能な限りは常に 200 を返し、詳細は Body で表現します。
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body（例）:
    - ドライバなし: `{"driver":false, "mountable":false, "reason":"no_driver"}`
    - ドライバあり・マウント不可: `{"driver":true, "mountable":false, "reason":"mount_failed"}`
    - マウント可能（容量取得成功）:
      ```json
      {
        "driver": true,
        "mountable": true,
        "total_size": 917504,
        "free_size": 10240,
        "fat_type": "FAT12"
      }
      ```
    - マウント可能（容量取得失敗）: `{"driver":true, "mountable":true, "reason":"getfree_failed"}`
- フィールド:
  - `driver` (bool): NEXTOR ドライバ検出可否
  - `mountable` (bool): FAT のマウント可否
  - `reason` (string, 任意): 追加情報。`no_driver` / `mount_failed` / `getfree_failed` など
  - `total_size`, `free_size`, `fat_type`: `mountable=true` かつ容量取得成功時のみ付与
- エラー（500）:
  - 500 Internal Server Error: 状態自体が判定不能な内部障害（例: `{"error":"bus_timeout"}`）



## GET /fat/files
- FATファイルシステムのファイル/ディレクトリ一覧をJSONで返します。
- Query Parameters:
  - `path` (optional): 取得するパス。未指定時はルート（`/`）。
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body:
    ```json
    [{
      "name":"DIR1",
      "size":0,
      "date":"2001/01/01 01:01:01",
      "type":"dir"
    },{
      "name":"FILE1.BIN",
      "size":123,
      "date":"2001/01/01 01:01:01",
      "type":"file"
    }, ...]
    ```
- Error:
  - 400 Bad Request: `path` に `.` や `..` が含まれてるなど、リクエストが不正
  - 404 Not Found: ファイルやディレクトリが存在しない
- 備考:
  - 日付フォーマットは `YYYY/MM/DD HH:MM:SS`（日付情報が無い場合は空文字列）。
  - 返却されるのは指定ディレクトリの直下のみ。`..` などの仮想エントリは含まれない。



## GET /fat/files/&lt;filename&gt;
- 指定ファイルをダウンロードします。`<filename>` にはサブディレクトリを含めることができます（例: `DIR1/FILE.BIN`）。
- Query Parameters:
  - `stat` (optional): `true` を指定すると、ファイル内容ではなくファイル情報をJSONで返します。省略時はファイル内容を返します。
- Response:
  - `stat` 省略時:
    - 200 OK
    - Content-Type: application/octet-stream
    - Body: ファイル内容
  - `stat=true` 指定時:
    - 200 OK
    - Content-Type: application/json
    - Body:
      ```json
      {
        "name":"FILE1.BIN",
        "size":123,
        "date":"2001/01/01 01:01:01",
        "type":"file"
      }
      ```
    - `GET /fat/files` の一覧に含まれる1要素と同じ形式で返します。
- 例:
  - GET /fat/files/DIR/FILE.BIN
    - ファイルのダウンロード
  - GET /fat/files/DIR/FILE.BIN?stat=true
    - ファイル情報の取得
- 備考:
  - `stat=true` の場合は、ファイルまたはディレクトリの情報を返します。
  - ディレクトリの場合は `size` が `0`、`type` が `"dir"` になります。
  - `stat` を指定せずにディレクトリを指定した場合は 400 Bad Request です。
  - 日付フォーマットは `YYYY/MM/DD HH:MM:SS`（日付情報が無い場合は空文字列）です。
- Error:
  - 404 Not Found: 指定パス未発見
  - 400 Bad Request: パスが不正、または `stat` を指定せずにディレクトリを指定した場合



## POST /fat/files/&lt;filename&gt;
- 指定ファイルにアップロードします。`<filename>` にはサブディレクトリを含めることができます。親ディレクトリは事前に存在している必要があります。
- Request:
  - Query (optional):
    - `mtime`: タイムスタンプ（ローカル時刻）。`YYYY/MM/DD HH:MM:SS` または `YYYY-MM-DDTHH:MM:SS`
  - Body: data to write
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body:
    ```json
    {
      "result": "ok",
      "name": "FILE.BIN",
      "size": 123,
      "date": "2001/01/01 01:01:01",
      "type": "file"
    }
    ```
  - `result`: 成功時は常に `"ok"`
  - `name`: 保存後のファイル名（パスを含まない）。FATの仕様により大文字・小文字などが正規化される場合があります。
  - `size`: 保存後の実ファイルサイズ（バイト）
  - `date`: 保存後のFAT上の日時
  - `type`: 常に `"file"`
  - `date` は `mtime` 指定時もFATに保存された実際の日時を返します。
- Error:
  - 400 Bad Request: パスが不正、またはディレクトリを指定した場合、`mtime` が不正
  - 404 Not Found: 親ディレクトリが存在しない
  - 500 Internal Server Error: ファイルの書き込み、タイムスタンプ更新、またはファイル情報取得に失敗した場合



## POST /fat/directories/&lt;dirname&gt;
- 指定パスにディレクトリを作成します。`<dirname>` にはサブディレクトリを含めることができます。親ディレクトリは事前に存在している必要があります。
- Request:
  - Body: なし
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body: `{ "result": "ok" }`
- Error:
  - 400 Bad Request: パスが不正
  - 404 Not Found: 親ディレクトリが存在しない
  - 409 Conflict: 同名のファイルまたはディレクトリが既に存在する
  - 500 Internal Server Error: FAT 操作に失敗した



## DELETE /fat/files/&lt;filename&gt;
- 指定ファイルまたはディレクトリを削除します。`<filename>` にはサブディレクトリを含めることができます。
- ディレクトリを指定した場合は配下のファイル・ディレクトリを含めて再帰的に削除されます。
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body: `{ "result": "ok" }`
- Error:
  - 400 Bad Request: パスが不正
  - 404 Not Found: 指定パスが存在しない
  - 500 Internal Server Error: FAT 操作で削除できなかった


## POST /fat/rename?src=&lt;src&gt;&dst=&lt;dst&gt;
- 指定ファイルまたはディレクトリの名前を変更します。
- `src` と `dst` にはサブディレクトリを含めることができます。
- 例:
  - `POST /fat/rename?src=OLD.BAS&dst=NEW.BAS`
  - `POST /fat/rename?src=GAMES/RPG&dst=GAMES/RPG2`
- Response:
  - 200 OK
  - Content-Type: application/json
  - Body: `{ "result": "ok" }`
- Error:
  - 400 Bad Request: パスが不正
  - 404 Not Found: 元のパスまたは移動先の親ディレクトリが存在しない
  - 409 Conflict: 同名のファイルまたはディレクトリが既に存在する
  - 500 Internal Server Error: FAT 操作で rename できなかった


## POST /fat/format
- FATファイルシステムをフォーマットします。
- フォーマットが完了した後にメディア変更を通知します。
- Request:
  - Body: なし
- Response:
  - 200 OK: フォーマット成功（Body: `{"result":"ok"}`）
  - 500 Internal Server Error: フォーマットまたはメディア変更通知の失敗
