## Raspberry PiのUSBコネクタにcodamaを接続して、USBマイクとして利用する

ここではcodamaをRaspberry PiのUSB接続し、USBマイクとして利用する方法を説明します。

**I2C接続に戻す場合はこれらの設定は消去(元の状態に戻す)してください**

### 設定ファイルの追加
Raspberry Pi上でUSBマイクとして利用するための設定ファイルを作成します。
Raspberry Piでターミナルを起動します。

起動したら、`etc/modprobe.d`ディレクトリに移動します
そして`/etc/modprobe.d/alsa-base.conf` を新規に作成し、以下の設定を記述します。

```
$ cd /etc/modprobe.d/
$ vi alsa-base.conf
```
すると`alsa-base.conf`という名前のファイルが生成され、viエディタが表示されます
<br>
続けて以下の内容を記述します。
viエディタの使い方がわからない方は[こちらを参照](https://eng-entrance.com/linux-command-vi)してください<br>

```
options snd slots=snd_usb_audio
options snd_usb_audio index=0
```
記述したら保存し、viエディタを終了してください。  

### 設定ファイルの編集
次にRaspbery Pi上のターミナルで`/usr/share/alsa/alsa.conf`の編集をします。<br>
以下のコマンドを入力してviエディタを表示します。

```
$ vi /usr/share/alsa/alsa.conf
```
表示できたら、`@hooks` に含まれる ` "~/.asoundrc"` をコメントアウトします。<br>
` "~/.asoundrc"`が記述されている行の一番前に`#`を記述ことでコメントアウトになります。
```
@hooks [
        {
                func load
                files [
                        {
                                @func concat
                                strings [
                                        { @func datadir }
                                        "/alsa.conf.d/"
                                ]
                        }
                        "/etc/asound.conf"
#                        "~/.asoundrc"   ← "#"をつけてコメントアウト
                ]
                errors false
        }
```

### xmosのスクリプトの実行を停止させる。
Raspberry Piとcodamaを接続していると、デフォルトではI2C接続されるように設定されています。<br>
これをRaspberry Pi起動時に起動しないようにします。
Raspberry pi上のターミナルで以下のコマンドを入力してください。
```
$ crontab -e
```
するとエディタが起動し、以下の２行が記述されたファイルが表示されます。
```
@reboot sh /home/pi/codama/vocalfusion-rpi-setup/resources/load_i2s_driver.sh
@reboot sh /home/pi/codama/vocalfusion-rpi-setup/resources/load_i2c_gpio_driver.sh

```
このI2Cに関する２行の記述を全て削除し、保存してください。

### codamaとRaspberry PiをUSB接続する。
Raspberry PiはcodamaとUSBで接続できるようになったので、実際にcodamaとRaspberry PiをUSBケーブルで接続しましょう。

1. 安全のため、RaspberryPiをシャットダウンし、電源ケーブルを抜きます。
2. codamaのUSBコネクタをRaspberry PiのUSBコネクタに接続します。
3. Raspberry Piに電源ケーブルを接続し、起動します。<br>
事前にUSB接続用のファームウェアを書き込んでいる場合、以下のコマンドでUSBマイクとして認識されていることが確認できます。
Raspberry Piでターミナルを起動し、以下のコマンドを入力してください。
```
$ arecord -l
```
