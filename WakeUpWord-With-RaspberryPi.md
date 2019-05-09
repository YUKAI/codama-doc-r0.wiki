# Raspberry Piのブラウザを利用してウェイク・アップ・ワードを作成する(I2C接続の場合)

ウェイク・アップ・ワードを作成するには、検出精度をあげるため、codamaのボードを利用して音声を録音する必要があります。ここでは、codamaを取り付けたRaspberry Piを利用する方法を説明します。この時、codamaはRaspberry Piと**I2C接続したマイク**として使用しています。

1. Raspberry Pi上でWebブラウザを起動します。(Chromium)

![chromium](https://user-images.githubusercontent.com/14104069/57433022-563a2480-7272-11e9-9d43-8becc70c8791.png)

2. [https://tools-stg.codama.me/](https://tools-stg.codama.me/)にアクセスして、画面の指示に従いウェイク・アップ・ワードを登録してください。この時、I2C接続をしているので、図のようにダウンロードするファームウェアはI2Cを選んでください。デフォルトはI2C用になっています。

![choose I2C](https://user-images.githubusercontent.com/14104069/57433079-7bc72e00-7272-11e9-851b-572ccacf01ec.png)

3. 同じ音声を４回録音し、作成が完了すると`update.bin` がダウンロードできます。
4. Raspberry Piの電源を落としてください。<br>このときcodamaの真ん中あたりにある白色のジャンパーピンが付いていなかったら、取り付けてください。<br>
(ジャンパーピンは画像を参照)

![image](https://user-images.githubusercontent.com/14104069/54332361-3c5cd680-4661-11e9-9d0b-e3fedce37466.JPG)

**白色のジャンパーピンについて**
このジャンパーピンをcodamaに取り付けているかいないかで、ウェイクアップワードを使うのか、それとも使わないのかを判断しています。
* 取り付けている -> ウェイクアップワードを使わない(登録していたとしても、呼びかけても反応しない。)
* 取り付けていない -> ウェイクアップワードを使用する。登録したウェイクアップワードに反応するようになる。
　　　　　　　　　　

5. Raspberry Pi上でターミナルを起動し、`load_i2c_gpio_driver.sh`ファイルをエディタ開きます。<br>
ターミナルで以下の内容を１行ずつ入力してください。
```
$ cd codama/vocalfusion-rpi-setup/resources/
$ vi load_i2c_gpio_driver.sh 
```
エディタで`load_i2c_gpio_driver.sh`ファイルを開いたら、下記コードで示すように`sudo insmod i2c-gpio-param.ko`の次の行にスリープコマンドを追加します。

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
viエディタの使い方がわからない方は[こちらを参照](https://eng-entrance.com/linux-command-vi)してください<br>

6. 先ほどダウンロードした`update.bin`ファイルを書き込みます。書き込みには `codama_dfu_i2c` コマンドを利用します。書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）
ここでいう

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

7. 白色のジャンパーピンを外したら以下のコマンドを実行し、更新したファームウェアで起動するように設定してください。

**(注意) ジャンパーピンを外さないで実行すると、デフォルトの設定のままとなり、登録したトリガーワードが呼ばれません。必ず外してcodamaを使用して下さい**

```
$ ./codama_dfu_i2c reboot
```
8. 希望する形態に応じて機器を接続してください。
	* Raspberry PiとI2C接続 ---- そのままでOKです。
	* Raspberry PiとUSB接続 ---- [codamaをUSBマイクとして用いる設定](USB-Microphone-With-Raspberry-Pi)を行ってください。
	* PCとUSB接続 ---- [PCのブラウザでウェイクアップワード作成](WakeUpWord-With-Codama-PC)の手順3から6を行ってください。

以上で設定は終了です。早速動作確認をしてみましょう。
* [ウェイクアップワードの動作確認](https://github.com/YUKAI/codama-doc-test/wiki/regist-wake-up-word#%E3%82%A6%E3%82%A7%E3%82%A4%E3%82%AF%E3%82%A2%E3%83%83%E3%83%97%E3%83%AF%E3%83%BC%E3%83%89%E3%81%AE%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)