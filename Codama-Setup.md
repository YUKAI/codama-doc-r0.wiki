# codamaの取り付けおよび設定ガイド

ここでは、以下の手順に従って、codamaの設定を行います。全ての手順が終了すると、ウェイク・アップ・ワードでcodamaを起動することができる準備が完了します。

1. [codamaの取り付け](#put_codama)
2. [codamaの初期設定](#i2s_i2c)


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
codamaのスピーカー出力は**モノラル音声**ではありますが、スレテオで出力できるようになっています。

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
Ctrl + c でプログラムを終了させます。<br>

録音が終了したら、早速録音した音声を再生してみましょう。以下コマンドを実行し、スピーカーから録音した音声が再生されることを確認しましょう。

```
$ aplay -c1 -fS16_LE -r16000 /tmp/test.wav
Playing WAVE '/tmp/test.wav' : Signed 16 bit Little Endian, Rate 16000 Hz, Mono
```

先ほど録音した音声が再生されれば、codamaとの接続設定は完了です。

次に、ウェイクアップワードを録音し、codamaに登録しましょう。

* [ウェイク・アップ・ワードの作成、動作確認をする](regist-wake-up-word)