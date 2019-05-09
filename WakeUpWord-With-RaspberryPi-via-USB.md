# Raspberry PiとUSB接続にてウェイクアップワードを登録する方法

Raspberry Piのブラウザを利用してウェイク・アップ・ワードを作成できます。ここでは、codamaをRaspberry PiにUSBで接続し、音声入力装置として動作させて、ウェイク・アップ・ワードを作成する方法について説明します。

1. Raspberry Pi上でターミナルを起動し、`load_i2c_gpio_driver.sh`ファイルをviエディタ開きます。<br>
ターミナルで以下の内容を１行ずつ入力してください。
 
```
$ cd codama/vocalfusion-rpi-setup/resources/
$ vi load_i2c_gpio_driver.sh 
```
エディタで`load_i2c_gpio_driver.sh`ファイルを開いたら、下記コードで示すように`sudo insmod i2c-gpio-param.ko`の次の行にスリープコマンド`sleep 3`を追加します。<br>
viエディタの使い方がわからない方は[こちらを参照](https://eng-entrance.com/linux-command-vi)してください<br>

```
cd /home/pi/codama/vocalfusion-rpi-setup/i2c-gpio-param
# Load the i2c bit banged driver
sudo insmod i2c-gpio-param.ko

sleep 3 #<----------------add 3sec sleep 

# Instantiate a driver at bus id=1 on same pins as hw i2c with 1sec timeout
sudo sh -c 'echo 1 2 3 5 100 0 0 0 > /sys/class/i2c-gpio/add_bus'
# Remove the default i2c-gpio instance
sudo sh -c 'echo 7 > /sys/class/i2c-gpio/remove_bus'
# Run Alsa at startup so that alsamixer configures
arecord -d 1 > /dev/null 2>&1
aplay dummy > /dev/null 2>&1
```
追加したら保存し、エディタを終了してください。

2. Raspberry Piを使って、codama を USB Audio として使用するためのファイルを書き込みます。<br>
書き込みには `codama_dfu_i2c` コマンドを利用します。引き続きRaspberry Pi上でターミナルを使い、下記コマンドを１行ずつ入力してください。<br>書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）

```
$ cd
$ cd codama/codama-doc/utils
$ ./codama_dfu_i2c write_upgrade ../firmware/update_usb.bin
Attempting to connect via I2C: connected
Sending file size: 0x80000 padded to 0x80000
Info: (writing to i2c. -1 of 3 bytes sent)
Info: Detach flash
Info: (writing to i2c. -1 of 4 bytes sent)
Info: Attach flash
Info: ...DFU_CMD_SET_UPGRADE_SIZE...
Info: ...DFU_CMD_WRITE_UPGRADE...
Written bytes: 0x80000
done
```

`done` 表示されたら書き込みが完了しています。

3.ジャンパーピンの有無を確認します。codamaの真ん中あたりにある白色のジャンパーピンが付いていなかったら、取り付けて、codamaを再起動してください。<br>
既に白色のジャンパーピンが付いていれば、再起動をする必要はないので、この手順を飛ばして4番に進んでください。
```
$ ./codama_dfu_i2c reboot
```
(ジャンパーピンは画像を参照)

![IMG_1006](https://user-images.githubusercontent.com/14104069/57435375-3148b000-7278-11e9-9750-83330b3c526d.jpeg)

**白色のジャンパーピンについて**<br>
このジャンパーピンをcodamaに取り付けているかいないかで、ウェイクアップワードを使うのか、それとも使わないのかを判断しています。
* 取り付けている -> ウェイクアップワードを使わない(登録していたとしても、呼びかけても反応しない。)
* 取り付けていない -> ウェイクアップワードを使用する。登録したウェイクアップワードに反応するようになる。


4. [codamaをUSBマイクとして使用するための設定](USB-Microphone-With-Raspberry-Pi)を行ってください。

5. Raspberry PiのWebブラウザを起動します。(Chromium)

![chromium](https://user-images.githubusercontent.com/14104069/57433022-563a2480-7272-11e9-9d43-8becc70c8791.png)

6. [https://tools-stg.codama.me/](https://tools-stg.codama.me/)にアクセスして、画面の指示に従いウェイク・アップ・ワードを登録してください。この時、I2C接続をしているので、図のようにダウンロードするファームウェアはI2Cを選んでください。デフォルトはI2C用になっています。

![choose I2C](https://user-images.githubusercontent.com/14104069/57433079-7bc72e00-7272-11e9-851b-572ccacf01ec.png)

7. 同じウェイクワードをを４回録音し、ウェイクワードデータを作りましょう。作成が完了すると`update.bin` がダウンロードできます。
8. [codamaをI2S/I2Cで利用するための設定](Codama Setup#i2si2cの設定)をもう1度行ってください。
9. 先ほどダウンロードした`update.bin`ファイルを書き込みます。書き込みには `codama_dfu_i2c` コマンドを利用します。書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）
``` 
$ cd codama/codama-doc/utils
$ ./codama_dfu_i2c write_upgrade {update.binファイルパス} 
Attempting to connect via I2C: connected
Sending file size: 0x80000 padded to 0x80000
Info: (writing to i2c. -1 of 3 bytes sent)
Info: Could not execute 1st DFU_CMD_WRITE_UPGRADE command with 0 byte
Info: Detach flash 
Info: (writing to i2c. -1 of 4 bytes sent)
Info: The device could not detach from the flash
Info: Attach flash 
Info: ...DFU_CMD_SET_UPGRADE_SIZE... 
Info: ...DFU_CMD_WRITE_UPGRADE... 
Written bytes: 0x80000
done
```
ファイルパスの例ですが、Raspberry Piの場合、特に設定していなければdownloadフォルダに`update.bin`ファイルはダウンロードされます。
特に設定していない場合は
```
$ cd codama/codama-doc/utils
$ ./codama_dfu_i2c write_upgrade /home/pi/Downloads/update.bin
```
と入力することで実行できます。

`done` 表示されたら書き込みが完了しています。

10. codamaに取り付けられている白色のジャンパーピンを外したら以下のコマンドを実行し、更新したファームウェアで起動するように設定してください。

```
$ ./codama_dfu_i2c reboot
```
![IMG_1008](https://user-images.githubusercontent.com/14104069/57436042-dca63480-7279-11e9-8900-a9dc23e4619c.jpeg)

**(注意) ジャンパーピンを外さないで実行すると、デフォルトの設定のままとなり、登録したトリガーワードが呼ばれません。必ず外してcodamaを使用して下さい**

11. 接続方法を切り替える(必要がある場合のみ)
録音方法とは別の方法で動作させる時は以下で示す手順に沿って変更してください。
	* Raspberry PiとI2C接続 ---- 10番の手順で出来たシステムのままでOKです。
        * Raspberry PiとUSB接続 ---- [codamaをUSBマイクとして用いる設定](USB-Microphone-With-Raspberry-Pi)もう1度行ってください。
	* PCとUSB接続 ---- [PCのブラウザでウェイクアップワード作成](WakeUpWord-With-Codama-PC)の手順3から6を行ってください。

以上で設定は終了です。早速動作確認してみましょう。

* [ウェイクアップワードの動作確認](https://github.com/YUKAI/codama-doc-test/wiki/regist-wake-up-word#%E3%82%A6%E3%82%A7%E3%82%A4%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97%E3%83%AF%E3%83%BC%E3%83%89%E3%81%AE%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)