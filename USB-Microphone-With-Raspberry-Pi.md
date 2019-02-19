## USBマイクボードの設定

ここではcodamaをPCにUSB接続し、USBマイクとして利用する方法を説明します。

XMOS社が提供するRaspberry Pi設定スクリプトを実行した場合には、Raspbian のインストールから再実行する必要があります。

### 設定ファイルの追加

`/etc/modprobe.d/alsa-base.conf` を新規に作成し、以下の設定を記述します。

* `/etc/modprobe.d/alsa-base.conf` をエディタで作成する

```
$ /etc/modprobe.d/alsa-base.conf
```

* 以下の内容を記述する

```
options snd slots=snd_usb_audio
options snd_usb_audio index=0
```

### 設定ファイルの編集

* `/usr/share/alsa/alsa.conf` の `@hooks` に含まれる ` "~/.asoundrc"` をコメントアウトする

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
#                        "~/.asoundrc"   ← コメントアウト
                ]
                errors false
        }
```

* RaspberryPiを再起動する

```
$ sudo reboot
```

上記の設定でcodamaをPCに接続するとUSBマイクとして認識されます。