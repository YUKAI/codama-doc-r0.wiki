# Raspberry PiとUSB接続にてウェイクアップワードを登録する方法

Raspberry Piのブラウザを利用してウェイク・アップ・ワードを作成できます。ここでは、codamaをRaspberry PiにUSBで接続し、音声入力装置として動作させて、ウェイク・アップ・ワードを作成する方法について説明します。

1.ジャンパーピンの有無を確認します。codamaの真ん中あたりにある白色のジャンパーピンが付いていなかったら、取り付けて、codamaを再起動してください。<br>
既に白色のジャンパーピンが付いていれば、再起動をする必要はないので、この手順を飛ばして3番に進んでください。
```
$ cd
$ cd codama/codama-doc-r0/utils
$ ./codama_dfu_i2c reboot
```
(ジャンパーピンは画像を参照)

![IMG_1006](https://user-images.githubusercontent.com/14104069/57435375-3148b000-7278-11e9-9750-83330b3c526d.jpeg)

**白色のジャンパーピンについて**<br>
このジャンパーピンはcodama起動時に取り付けているかいないかで、起動するファームウェアをどちらにするか切り替えるための重要なものです。
* 取り付けている -> ウェイクアップワードもなく、初期設定の状態を保持したファームウェアが起動します。もう一つのファームウェアを書き換える時もこのファームウェアを使います。
* 取り付けていない -> ユーザーの設定を保持したファームウェアが起動します。ウェイクアップワードを使用することができ、登録したウェイクアップワードに反応するようになります。また細かいパラメーターも保持されます。
　　　　　　　　　　
2. Raspberry Piを使って、codama を USB Audio として使用するためのファイルを書き込みます。<br>
書き込みには `codama_dfu_i2c` コマンドを利用します。引き続きRaspberry Pi上でターミナルを使い、下記コマンドを１行ずつ入力してください。<br>書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）

```
$ cd
$ cd codama/codama-doc-r0/utils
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

3. [Raspberry PiでcodamaをUSBマイクとして使用するための設定](USB-Microphone-With-Raspberry-Pi)を行ってください。
**この設定が終わったら必ずcodamaの白色ジャンパーピンを外してください。**

4. Raspberry PiのWebブラウザを起動します。(Chromium)

![chromium](https://user-images.githubusercontent.com/14104069/57433022-563a2480-7272-11e9-9d43-8becc70c8791.png)

5. [https://tools.codama.me/](https://tools.codama.me/)にアクセスして、画面の指示に従いウェイク・アップ・ワードを登録してください。
<br>途中にI2CかUSBを選ぶ項目があります。デフォルトではI2Cになっています。<br>
**この選択は最終的なcodamaの利用方法をI2CでRaspberry Piと組み合わせて使うのか、それともUSB機器として使うのかのどちらかで決めるものです。I2Cで録音をしているのでI2Cというわけではありません。**

![choose I2C](https://user-images.githubusercontent.com/14104069/57433079-7bc72e00-7272-11e9-851b-572ccacf01ec.png)

6. 同じウェイクワードをを４回録音し、ウェイクワードデータを作りましょう。作成が完了すると`update.bin` がダウンロードできます。
7. [codamaをI2S/I2Cで利用するための設定](Codama-Setup#i2s_i2c)をもう1度行ってください。
**この設定が終わったら、必ずcodamaにジャンパーピンを取り付けてください。**

8. 先ほどダウンロードした`update.bin`ファイルを書き込みます。書き込みには `codama_dfu_i2c` コマンドを利用します。書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）
``` 
$ cd codama/codama-doc-r0/utils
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
ファイルパスの例ですが、Raspberry Piの場合、特に設定していなければDownloadフォルダに`update.bin`ファイルはダウンロードされます。
特に設定していない場合は
```
$ cd codama/codama-doc-r0/utils
$ ./codama_dfu_i2c write_upgrade /home/pi/Downloads/update.bin
```
と入力することで実行できます。

`done` 表示されたら書き込みが完了しています。

9. codamaに取り付けられている白色のジャンパーピンを外したら以下のコマンドを実行し、更新したファームウェアで起動するように設定してください。

```
$ ./codama_dfu_i2c reboot
```
![IMG_1008](https://user-images.githubusercontent.com/14104069/57436042-dca63480-7279-11e9-8900-a9dc23e4619c.jpeg)

**(注意) ジャンパーピンを外さないで実行すると、デフォルトの設定のままとなり、登録したトリガーワードが呼ばれません。必ず外してcodamaを使用して下さい**

10. 接続方法を切り替える(必要がある場合のみ)
録音方法とは別の方法で動作させる時は以下で示す手順に沿って変更してください。
	* Raspberry PiとI2C接続 ---- 9番の手順で出来たシステムのままでOKです。
        * Raspberry PiとUSB接続 ---- [codamaをUSBマイクとして用いる設定](USB-Microphone-With-Raspberry-Pi)もう1度行ってください。
	* PCとUSB接続 ---- [PCのブラウザでウェイクアップワード作成](WakeUpWord-With-Codama-PC)の手順1から6を行ってください。

以上で設定は終了です。早速動作確認してみましょう。

* [ウェイクアップワードの動作確認](regist-wake-up-word#confirm)
