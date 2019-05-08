# codamaの取り付けおよび設定ガイド

ここでは、以下の手順に従って、codamaの設定を行います。全ての手順が終了すると、ウェイク・アップ・ワードでcodamaを起動することができます。

1. [codamaの取り付け](#put_codama)
2. [初期設定](#i2s_i2c)
3. [マイクゲインの設定 (オプション)](#setup_gain)
4. [ウェイク・アップ・ワードの登録](#wake_up_word)
5. [ウェイク・アップ・ワードの動作確認](#execute)


<a name="put_codama"></a>
## 1.codamaの取り付け

codamaとマイク基板を付属のケーブルで接続します。
以下のように取り付けを行います。ピンヘッダ1番ピン(ケーブルの赤のライン)の場所に注意下さい。

![connecting1](https://user-images.githubusercontent.com/1875915/50277863-eb39ae00-0488-11e9-8bd9-33322a1c10a1.jpg)

電源を切ったRaspberry Piにcodamaを接続します。写真のようにRaspberry Piのピンヘッダーがcodamaのボードで完全に見えなくなるように、以下のように取り付けを行います。

![connecting2](https://user-images.githubusercontent.com/1875915/50277886-f987ca00-0488-11e9-9060-4dc2bf22de9f.jpg)

**(注意) Raspberry Piとcodamaを40ピンのコネクタでのみの接続でも問題はありませんが、グラグラします。Raspberry piとcodamaが接触すると、最悪の場合壊れる恐れがあるので、Raspberrypi用のスペーサーの取り付けをお勧めします。**

![IMG_1003](https://user-images.githubusercontent.com/14104069/57359617-0ea09380-71b3-11e9-9538-fdfdf87083e4.jpeg)

次にcodamaにスピーカーを取り付けます。
codamaのスピーカー出力はモノラル音声ではありますが、スレテオで出力できるようになっています。

スピーカー単体の場合は端子台に以下のように取り付けてください。(スピーカーは1つだけでも問題ありません)<br>
端子台の出力は手前にアンプがあるため、スピーカー単体でも大きな音が出せるようになっています<br>
![IMG_1004](https://user-images.githubusercontent.com/14104069/57362181-2f6be780-71b9-11e9-9970-daa3275fdadf.jpeg)
<br>
イヤホンや外部アンプといったアンプを介さずに出力する場合は、3.5mmのフォーンプラグに接続してください。
![IMG_1005](https://user-images.githubusercontent.com/14104069/57362872-af468180-71ba-11e9-8a3e-695eca4e4220.jpeg)

<a name="i2s_i2c"></a>
## 2.codamaの初期設定

Raspberry Piの初期設定同様、Raspberry piのターミナルを利用して設定を行います。
![terminal](https://user-images.githubusercontent.com/14104069/57363837-dd2cc580-71bc-11e9-8b13-5607b5d9fd8e.png)<br>
ターミナルがよくわからない方はそのまま "$"より後ろを１行ずつコピー&ペーストして実行してください。

### ツールダウンロードと動作確認の準備

* codamaのツールをダウンロードするためのフォルダの作成を行います。

```
$ mkdir ~/codama
$ cd codama
```

* XMOS社が提供する Raspberry Pi 設定スクリプトをcloneします。

```
$ git clone https://github.com/xmos/vocalfusion-rpi-setup/
```

* ユーティリティとサンプルを含む以下のファイルをcloneします。

```
$ git clone https://github.com/YUKAI/codama-doc.git
```

* 基本動作確認のためのツールをダウンロードします。

```
$ sudo apt-get -y install audacity
```

<a name="pc_setting"></a>
#### PC側の設定(必要な場合のみ)
* PCとcodamaをUSB接続して用いたい場合は、以下の設定をPC上で行っておきます。
```
$ mkdir codama
$ cd codama
$ git clone https://github.com/YUKAI/codama-doc.git
$ pip install pyusb # PythonでUSBを動かすライブラリをインストール
```

### Raspberry Piの I2S/I2Cの設定

codamaはRaspberry PiのI2S(音声データ通信)/I2C(コマンドデータ通信)を利用します。それらを使えるように設定を行います。

* XMOS社が提供する設定スクリプトを実行します。

```
$ cd vocalfusion-rpi-setup/
$ ./setup.sh vocalfusion
```

* 音声を録音する Sample Rate を 16KHzに変更する必要があるため、viエディタを使ってホームディレクトリ以下に存在する `.asoundrc` に変更を加えます。

```
$ chmod +w ~/.asoundrc
$ vi ~/.asoundrc
```
viエディタの使い方がわからない方は[こちらを参照](https://eng-entrance.com/linux-command-vi)してください<br>
viエディタを起動したら、`ppcm.i2s_48k` の `rate 48000` を `rate 16000` となるように記述します。以下参考。

```
pcm.i2s_48k {
    type hw
    card sndrpisimplecar
    device 0
    format S32_LE
    channels 2
    rate 16000
}
```

* 書き込み権限を戻し、Raspberry Piを再起動します。

```
$ chmod -w ~/.asoundrc
$ sudo reboot
```

* 再起動後、以下のコマンドを実行して、codamaが認識されていることを確認します。

```
$ arecord -l
**** ハードウェアデバイス CAPTURE のリスト ****
カード 0: sndrpisimplecar [snd_rpi_simple_card], デバイス 0: simple-card_codec_link snd-soc-dummy-dai-0 []
  サブデバイス: 1/1
  サブデバイス #0: subdevice #0
```
このようにデバイスが見つかればOKです。codamaの認識ができていることを表しています。

### 動作確認

実際にcodamaのマイクで録音してみましょう。以下のコマンドを実行し、適当に話しかけてください。

```
$ record -c1 -fS16_LE -r16000 /tmp/test.wav
Recording WAVE '/tmp/test.wav' : Signed 16 bit Little Endian, Rate 16000 Hz, Mono
```
上記のコマンドの場合、録音は自動的に終わらないので、
Ctrl + c を押して、プログラムを終了させます。<br>

録音した音声を再生してみましょう。以下コマンドを実行し、スピーカーから録音した音声が再生されることを確認しましょう。

```
$ aplay -c1 -fS16_LE -r16000 /tmp/test.wav
Playing WAVE '/tmp/test.wav' : Signed 16 bit Little Endian, Rate 16000 Hz, Mono
```

先ほど録音した音声が再生されれば、codamaとの接続は完了です。

<a name="setup_gain"></a>
## 3.マイクゲインの設定 (オプション)
次はマイクゲインの設定を行います。<br>
初期状態ではAutomatic Gain Control(AGC)はOFFになっています。またNTT ドコモ AIエージェントAPIと接続する際の推奨はOFFです。
サンプルプログラムを動かすために調整しているので、他のサービスと連携するとき等、このパラメーターを変更することをお勧めします。

* codamaの設定を行うツールが含まれるディレクトリに移動します。

```
$ cd codama/codama-doc/utils
```

* 以下のコマンドを実行し、AGCが20になるように設定します。
    * AGCGAIN : 1.0 〜 1000.0の範囲で設定

```
$ ./codama_i2c AGCGAIN 20
```
これでcodamaの設定は完了です。

<a name="wake_up_word"></a>
## 4.ウェイク・アップ・ワードの登録

初期状態ではcodamaにウェイク・アップ・ワードは設定されていません。ウェイク・アップ・ワードとは、音声スピーカーに対して音声アシスタント機能を呼び出す音声コマンドです。("オーケー、グーグル"等)<br>
codamaではこれを自由に設定することができます。

codamaはウェイク・アップ・ワードを自由に設定できます。ウェイク・アップ・ワードとは、音声スピーカーに対して音声アシスタント機能を呼び出す音声コマンドです。ウェイク・アップ・ワードの作成にはYUKAIが提供する専用のツールを利用します。

codamaには大きく分けて3通りの使用法が存在します。ウェイクアップワード作成終了後に希望の形式になるよう接続してください。

1. Raspberry PiとI2C接続するマイクとして使用する場合
	* 最終的にRaspberry Pi上で完結するためコンパクトになります。
<br>

2. Raspberry PiとUSB接続するマイクとして使用する場合
	* 録音手順が冗長になるので、特に理由がない場合はこの方法ではなく1を推奨します。
<br>

3. PCとUSB接続するマイクとして使用する場合
	* 操作が基本的にPC上で完結するためディスプレイが不要です。<br>
<br>

また、ウェイクアップワードの作成にも以下の3通りの録音方法があります。

しかしRaspberry Piの処理能力の都合上、**PCを用いて録音する方が高い精度でウェイクアップワードを検知することが可能です。**([PCの内蔵マイクを使う方法](WakeUpWord-With-PC)もありますが、認識精度の都合上非推奨です。)

* [Raspberry PiとI2C接続したマイクとして使用して録音する場合](WakeUpWord-With-RaspberryPi)

* [Raspberry PiとUSB接続したマイクとして使用して録音する場合](WakeUpWord-With-RaspberryPi-via-USB)
* [PCとUSB接続した外部マイクとして使用して録音する場合](WakeUpWord-With-Codama-PC)


<a name="execute"></a>
## 5.ウェイク・アップ・ワードの動作確認

再起動が出来たら登録したウェイク・アップ・ワードで話しかけてみましょう。以下のコマンドを実行し、ウェイク・アップ・ワードを話しかけて下さい。"1"が返ってくると検出に成功しています。

* Raspberry PiとI2C接続しているの場合
```
$ cd ~/codama/codama-doc/utils
$ while true; do `sleep 0.2s` ./codama_i2c KEYWORDDETECT ;done
...
KEYWORDDETECT:0
KEYWORDDETECT:0
KEYWORDDETECT:1
KEYWORDDETECT:1
KEYWORDDETECT:0
...
```

* Raspberry PiとUSB接続している場合
```
$ cd ~/codama/codama-doc/utils
$ while true; do `sleep 0.2s` sudo ./codama_usb KEYWORDDETECT ;done
...
KEYWORDDETECT:0
KEYWORDDETECT:0
KEYWORDDETECT:1
KEYWORDDETECT:1
KEYWORDDETECT:0
...
```

* PCとUSB接続している場合

[初期設定](#i2s_i2c)でPC側での設定を終えていない場合は以下を先に実行します。
```
$ mkdir codama
$ cd codama
$ git clone https://github.com/YUKAI/codama-doc.git
$ pip install pyusb # PythonでUSBを動かすライブラリをインストール
```

```
$ cd ~/codama/codama-doc/utils
$ while true; do `sleep 0.2s` python codama_usb.py KEYWORDDETECT ;done
...
KEYWORDDETECT:0
KEYWORDDETECT:0
KEYWORDDETECT:1
KEYWORDDETECT:1
KEYWORDDETECT:0
...
```

Ctrl-cを押して、プログラムを終了させます。

またRaspberry Piと接続している場合、codamaはウェイク・アップ・ワードの検出が行われると、GPIO27をHIGHに設定します。以下のコマンドを実行し、GPIO27にHIGHが設定されることを確認しましょう。

```
while true; do `sleep 0.2s` gpio -g read 27 ;done
...
0
0
1
1
1
...
```

Ctrl-cを押して、プログラムを終了させます。

以上で、codamaの設定は終わりです。次は[Sebastienを利用したプログラム](https://github.com/YUKAI/codama-doc/tree/master/sebastien)を試してみましょう。
