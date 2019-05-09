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

3. [codamaをUSBマイクとして使用するための設定](USB-Microphone-With-Raspberry-Pi)を行ってください。

4. Raspberry PiのWebブラウザを起動します。(Chromium)
5. [https://tools.codama.me/](https://tools.codama.me/)にアクセスして、画面の指示に従いウェイク・アップ・ワードを登録してください。

**(注意)この時ブラウザ上でI2C接続用とUSB接続用、どちらのファームウェアをダウンロードするかを最初に選んでください。デフォルトはI2C用となっています。**

6. 作成が完了すると`update.bin` がダウンロードできます。
7. [codamaをI2S/I2Cで利用するための設定](Codama-Setup#i2si2cの設定)をもう1度行ってください。
8. ダウンロードした`update.bin`を`scp`等でRaspberry Piにコピーします。
9. コンソール画面を起動し、ダウンロードしたファイルを書き込みます。書き込みには `codama_dfu_i2c` コマンドを利用します。書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）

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

`done` 表示されたら書き込みが完了しています。

10. codamaを**Raspberry PiにUSB接続したマイク**として使用したい場合は、[codamaをUSBマイクとして使用するための設定](USB-Microphone-With-Raspberry-Pi)をもう1度行ってください。この場合はこれで終了となります。

11. 希望する形態に応じて機器を接続してください。
	* Raspberry PiとI2C接続 ---- そのままでOKです。
	* PCとUSB接続 ---- [PCのブラウザでウェイクアップワード作成](WakeUpWord-With-Codama-PC)の手順3から6を行ってください。

以上で設定は終了です。早速動作確認してみましょう。
* [ウェイクアップワードの動作確認](Codama-Setup#5ウェイクアップワードの動作確認)