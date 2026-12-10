# Getting Started

## ボタン電池を入れる

バッテリバックアップ用に CR2032 が必要です。

裏側のネジを外し基板を取り出します。

> [!Warning]
> 前面と裏面のシェルはラベルで繋がっており分離しません。ラベルを切らないようにご注意ください。

<img width="600" src="image/battery.jpg">

電池ボックスにCR2032を装着し、シェルを閉じます。

> [!Warning]
> カートリッジシェルは3Dプリンタ品であるため、破損しやすいです。ネジは優しく締めるようにしてください。

## WiFiの設定

WiFi の SSID,パスワードを設定する方法です。
PCには teraterm, putty などのターミナルソフトが必要です。
Linux なら putty, minicom, screen などシリアル端末用のターミナルソフトが使えます。

以下は teraterm を使った手順を記載します。

### 1. micro USBでPCと接続します

ESERAMair を MSX から取り外した状態で、micro USB-B ケーブルで PC と接続します。
ESERAMair に電源が入り、LEDが素早い点滅になると思います。

<img width=300 src="image/led-fast-blink.gif">

接続すると、COMデバイスとして認識されます。

### 2. ターミナルソフトでUSBコンソールを開きます

teratermを開き、COMポートを選択します。

<img width="500" src="image/teraterm-connect.png">

開けたら数回Enterキーを押下してみてください。
プロンプトが表示されれば接続OKです。

<img width="500" src="image/teraterm-prompt.png">

### 3. wifi コマンドでSSIDとパスワードを設定します

プロンプトに以下のように入力してください。
`<SSID>` と `<PASSWORD>` は適宜置き換えてください。
SSID やパスワードに空白や `"`, `'` を含める場合は、`"Home AP"`, `'Home AP'` のようにクォートで囲んでください。
`"`, `'` を使いたい場合は `\` でエスケープが可能です。

```
wifi ssid <SSID> <PASSWORD>
```
**例:**
```
wifi ssid homeAP HirakeGOMA
wifi ssid "Home AP" 'aaa" 33dr\'dss'
```

SSID、パスワードは日本語は対応していません。半角英数記号で入力してください。

> [!NOTE]
> wifiコマンドの詳細は[USBCLI.mdのwifiコマンド](USBCLI.md#wifi)を参照してください。


設定がうまくいけば、緑LED高速に点滅し、その後 チカッ・・チカッ・・のように、たまに点灯する点滅に変わるはずです。

チカッ・・チカッ・・となったら AP に接続完了して IPアドレスが取れたことを意味します。

<img width="300" src="image/led-slow-blink.gif">

> [!Warning]
> 5GHz の AP には接続できません。最近の WiFi ルータは 5GHz 用と 2.4GHz 用の2つのSSIDが有ることが多いので、2.4GHzのSSIDを設定するようにしてください。

WiFiに接続した状態で USB コンソールで Enter を押すと、プロンプトにIPアドレスが表示されます。
mDNS が使えない環境(別のサブネットなど)ではこの IPアドレスを使用します。

> [!NOTE]
> 確実にIPアドレスを知ることができる方法はこの方法しかありません。IPが分からないときはUSBを繋げてEnterを!!

<img width="500" src="image/teraterm-setwifi.png">

デフォルトでDHCPでIPアドレスを取得しますが、固定IPでの設定も可能です。 ([USBCLI.mdのipコマンド](USBCLI.md#ip)を参照)

お疲れ様でした。USB経由の操作はここまでです。


## Nextor のインストール (RAMディスクとして使う場合)

ESERAMair はメガロムカートリッジと、RAMディスクカートリッジとして使うことができます。

ここでは、ESERAMair を 896kB のRAMディスクカートリッジとして使ってみましょう。

※ここからは USB 経由での電源供給だけでなく、MSXに装着して電源を入れることでも同様の操作が可能です。

> [!NOTE]
> もっと詳しいRAMディスクとしての使い方は [RAMディスクとして使う方法](ESERAMdisk.md) を参照ください。

### 1. DIPSW を確認

4 bit 分ある DIPSW を全て OFF (前面側に倒す) にしてください。<br />
Nextor を使うには、MegaROMモードで8kバンク設定である必要があります。

1. Enable/Disable → Enable
2. 8k/16kバンク → 8k
3. フラットROM ON/OFF → OFF
4. WriteProtect OFF/ON → OFF

<img width="500" src="image/dipsw.jpg">

### 2. ブラウザからESERAMairにアクセスする

お使いのブラウザで、`http://eseram.local/` もしくは `http://IPアドレス/` を開いてください。
ESERAMair は mDNS に対応しているので、同一のサブネット内であれば `eseram.local` でアクセスすることが可能です。

> [!NOTE]
> `eseram.local` は [USBCLI.mdの hostname コマンド](USBCLI.md#hostname)で変更することも可能です。複数のESERAMairを使い分ける時には別のホスト名を設定してください。

以下のような画面が表示されればOKです。<br />
表示されない場合はWiFiにつながっているか(LEDがチカッ・・チカッ・・という点滅になっているか)、IPアドレスが合っているかを確認してください。

<img width="600" src="image/page.png">

### 3. NextorをインストールしてFormatする

上部の「FAT Image Operation」に「Format」というボタンがあります。ここをクリックします。

<img width="600" src="image/format.png">

すると確認ダイアログが開きます。

<img width="400" src="image/format-dialog.png">

「Install Nextor」は初期状態でチェックされています。初めて設定するときはチェックしたままにしてください。ファームウェアに内蔵された Nextor ROM が ESERAMair にインストールされます。

「Skip formatting (install Nextor only)」は初期状態ではオフです。初回セットアップではオフのままにして、NextorのインストールとRAMディスクのフォーマットを行ってください。フォーマットするとRAMディスク内のファイルはすべて消去されます。

すでに保存されているファイルを残してNextorだけ更新したい場合は、「Install Nextor」をオンにしたまま「Skip formatting (install Nextor only)」をオンにしてください。Nextorだけをインストールし、RAMディスクはフォーマットしません。「Install Nextor」をオフにすると、Skip formatting は選択できず、Formatだけが実行されます。

フォーマットが完了してこの状態になればファイルを操作できます。

<img width="600" src="image/ready.png">

> [!NOTE]
> ディスクの容量は 896kB です。
> 2DD のフロッピーディスクよりも少し大きい容量となります。
>
> 1024kBのうち、Nextor kernel と ESERAMair ドライバで 128kB を消費します。

この状態でMSX本体にカートリッジを挿して電源を入れれば、RAMディスクとして使えるようになります。

## ファイルをアップロードする

画面下部の「Upload File」からファイル単体のアップロードをすることができます。

<img width="600" src="image/upload-file.png">

> [!NOTE]
> 上の画像の赤枠の領域にファイルをドラッグアンドドロップすることでもアップロードすることができます。

例えば以下のような内容でTEST.BASを作成します。

```TEST.BAS
10 PRINT "Hello, MSX!!"
```

このファイルを Upload File にドラッグアンドドロップします。File Name: には自動で `TEST.BAS` が入るはずです。MSX のファイル名は 8.3 形式である必要があります。ロングファイルネームは使えません。

MSX側のファイル名を「File name:」に入力した上で「Upload」ボタンを押すことでアップロードすることができます。

> [!Warning]
> 現時点では英数字のみに対応しており、カタカナ、ひらがなは未対応です。

アップロードが完了すると以下のようにファイル一覧に追加されます。

<img width="600" src="image/upload-file-2.png">

## MSX側からファイルの確認

ESERARMair から USB を抜き、MSX にカートリッジを挿して MSX の電源を入れます。<br />
NextorのRAMDISK機能を使うためにはメインメモリ 64kB 以上の MSX が必要です。
64kB 以上であれば MSX1/2/2+/TurboR いずれも使用可能です。

> [!NOTE]
> USBで電源を供給しながらMSXの電源を入れても大丈夫です

電源を入れると Disk BASIC が起動するので `FILES` を実行してみてください。
上の手順でアップロードしたファイルが見えれば OK です。

<img width="500" src="image/files.png">

`LOAD "TEST.BAS"; RUN` なども試してみてください。`Hello, MSX!!` を表示されましたか？

同様に、MSX側で作成したファイルもブラウザをリロードすればファイルリストに表示されるはずです。
これで自由に PC と MSX でファイルのやり取りができます。

**おめでとうございます！ ESERAMair が使えるようになりました！**

ここに書いた機能以外にも、ファイルのダウンロード、ディスクイメージのアップロードなど他にも色々な機能があります。
以下のリンク先も読んでみてください。

- [RAMディスクとして使う方法](ESERAMdisk.md)
- [ロム/メガロムカートリッジとして使う方法](ROMemulator.md)


# LEDの状態

LEDは以下の2パターンになります

- 早い点滅
- チカッ・・チカッ・・という点滅

## 早い点滅

WiFi接続中の状態です。
APに接続できていなかったり、DHCPでIPが取得できていない状態です。

<img width="300" src="image/led-fast-blink.gif">

## チカッ・・チカッ・・という点滅

APに接続できてIPアドレスも取得できており、通信可能な状態です。

<img width="300" src="image/led-slow-blink.gif">

# DIPSW

4つあるDIPスイッチはそれぞれ以下の機能を持ちます。

- SLOT Disable
- バンクサイズ切り替え
- ROMエミュレータON/OFF
- WriteProtect

基本的には全てOFF(手前側に倒れた状態)で使います。

<img width="400" src="image/dipsw.jpg">

背面に設定値簡単な説明も書いてありますので参考にしてください。

<img width="400" src="image/dipsw-back.jpg">

## SLOT Disable

カートリッジを抜かなくてもESERAMairを無効化する機能です。
FDDから起動してSRAMにイメージを書き込みたいときなどに使います。

- OFF(手前側)
   - ESERAMairは有効です
- ON(奥側)
   - ESERAMairはスロットに刺さっていないのとを同じ状態です

## バンクサイズ切り替え

メガロムコントローラのバンクサイズを8k/16kから選択します。<br />
※ROMエミュレータがOFFのときだけ有効です。

Nextorを使う場合は8kにする必要があります。<br />
Nextor本体は16kもサポートしますが、ESERAMair用Driverが8k専用になっています。

- OFF(手前側)
   - 8k
- ON(奥側)
   - 16k

## ROMエミュレータON/OFF

メガロムではなく、フラットなROMのエミュレーションをします。

SRAMの先頭64kBを、そのまま page0〜3 にマッピングします。<br />
例えば、page1 を使った 0x4000〜0x7FFF の16KBのゲームは、SRAMの先頭ではなくオフセット0x4000に書き込みます。

ROMなので、MSXからは書き換えられません。

- OFF(手前側)
   - ROMエミュレータOFF (メガロムが有効)
- ON(奥側)
   - ROMエミュレータON

## Write Protect

SRAMへの書き込みを禁止するスイッチです。

あまり使うことはないと思いますが、電源OFFやリセット時にどうしてもSRAMデータが壊れてしまうような機種の場合、電源を切る前にプロテクトをONにすると、データ破壊を防げる可能性があります。

また、どうしても電源を入れたままカートリッジを抜かなければならない(そんなケースある？)場合でも、データ破壊を防げる可能性があります。

- OFF(手前側)
  - 書き込み許可
- ON(奥側)
  - 書き込み禁止
