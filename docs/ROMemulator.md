# ROMカートリッジとして使う方法

ESERAMair はメガロムカートリッジと、RAMディスクカートリッジとして使うことができます。<br />
このページでは、ESERAMair をメガロム/32kB以下のロムカートリッジとして使う方法を説明します。

RAMディスクとして使う方法は[こちら](ESERAMdisk.md)を参照ください。

事前に [Getting Started](GettingStarted.md) を読んで WiFi の設定まで済ませてください。

メガロムと非メガロムのカートリッジとして使うことができます。

## メガロムカートリッジとして使う方法

64kB(512kbit)以上のいわゆる「メガロム」のカートリッジとして使う場合です。

ESERAMair は ASCII 8k と ASCII 16k のメガロムマッパーに対応しています。
※KONAMIなど他のメガロムマッパーには対応していません

バッテリバックアップ SRAM には対応していませんので、カートリッジにデータを保存する系のゲームは動かない可能性があります。

### 1. DIPSW を確認

4 bit 分ある DIPSW 以下のように設定します。

1. Enable/Disable → Enable
2. 8k/16kバンク → **マッパータイプによって 8k / 16k を選択**
3. フラットROM ON/OFF → **OFF**
4. WriteProtect OFF/ON → OFF

<img width="400" src="image/dipsw.jpg">

上記写真の左から、WriteProtect, Flat, Bank, Enable の順です。

背面に設定値簡単な説明も書いてありますので参考にしてください。

<img width="400" src="image/dipsw-back.jpg">

### 2. ブラウザからESERAMairにアクセスする

お使いのブラウザで、`http://eseram.local/` もしくは `http://IPアドレス/` を開いてください。
ESERAMair は mDNS に対応しているので、同一のサブネット内であれば `eseram.local` でアクセスすることが可能です。

> [!NOTE]
> `eseram.local` は [USBCLI.mdの hostname コマンド](USBCLI.md#hostname)で変更することも可能です。複数のESERAMairを使い分ける時には別のホスト名を設定してください。

以下のような画面が表示されればOKです。<br />
表示されない場合はWiFiにつながっているか(LEDがチカッ・・チカッ・・という点滅になっているか)、IPアドレスが合っているかを確認してください。

<img width="600" src="image/page.png">


### 3. メガロムイメージのアップロード

「ROM Image Operation」の「Upload」からメガロムイメージをアップロードすることができます。

<img width="600" src="image/upload-rom-image.png">

クリックすると以下のダイアログが表示されます。メガロムイメージを選択したらそのまま「Upload」を押してください。

<img width="500" src="image/upload-rom-dialog.png">

> [!Warning]
> 似非RAMディスクの内容は破壊されますのでご注意ください。

起動させる際には 8k/16k のバンクサイズスイッチを適切に切り替えてください。一致していないと起動しませんのでご注意ください。


## 非メガロムカートリッジとして使う方法

### 1. DIPSW を確認

4 bit 分ある DIPSW 以下のように設定します。

1. Enable/Disable → Enable
2. 8k/16kバンク → どちらでもOKです。
3. フラットROM ON/OFF → **ON**
4. WriteProtect OFF/ON → OFF

<img width="400" src="image/dipsw-flat.jpg">

上記写真の左から、WriteProtect, Flat, Bank, Enable の順です。

背面に設定値簡単な説明も書いてありますので参考にしてください。

<img width="400" src="image/dipsw-back.jpg">

### 2. ブラウザからESERAMairにアクセスする

お使いのブラウザで、`http://eseram.local/` もしくは `http://IPアドレス/` を開いてください。
ESERAMair は mDNS に対応しているので、同一のサブネット内であれば `eseram.local` でアクセスすることが可能です。

> [!NOTE]
> `eseram.local` は [USBCLI.mdの hostname コマンド](USBCLI.md#hostname)で変更することも可能です。複数のESERAMairを使い分ける時には別のホスト名を設定してください。

以下のような画面が表示されればOKです。<br />
表示されない場合はWiFiにつながっているか(LEDがチカッ・・チカッ・・という点滅になっているか)、IPアドレスが合っているかを確認してください。

<img width="600" src="image/page.png">


### 3. ROMイメージのアップロード

「ROM Image Operation」の「Upload」からメガロムイメージをアップロードすることができます。

<img width="600" src="image/upload-rom-image.png">

クリックしたら以下のダイアログが開きます。

<img width="500" src="image/upload-rom-dialog.png">

非メガロムの場合は Offset に適切なオフセットを指定する必要があります。

少しややこしいのですが、Flat を ON にした場合は SRAM の先頭 64kB がそのままスロットの 0000h〜FFFFh に見えるようになります。
10000h 以降のSRAMは MSX からは見えなくなります。

元のROMが 4000h〜7FFFh の 16kB ROM だった場合、Offsetには 4000 を指定してください。<br />
同様に 8000h〜BFFFh の 16kB ROM だった場合は、Offsetに8000 を指定します。

> [!Warning]
> 似非RAMディスクの内容は破壊されますのでご注意ください。

書き込み後、MSXの電源を入れるとROMゲームが起動するはずです。
起動しない場合は Offset が合っているか確認して下さい。
