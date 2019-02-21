# Raspberry Piのブラウザを利用してウェイク・アップ・ワードを作成する

> Raspberry Piのブラウザを利用するには、codamaをUSBマイクとしてRaspberry Piに接続する必要があります。
> [codamaをUSBマイクボードとして設定する方法](USB-Microphone-With-Raspberry-Pi)の手順でUSBマイクとして認識させてください。

ウェイク・アップ・ワードを作成するには、検出精度をあげるため、codamaのボードを利用して音声を録音する必要があります。ここでは、codamaを取り付けたRaspberry Piを利用する方法を説明します。

1. Raspberry PiのWebブラウザを起動します。(Chromium)
2. [https://tools.codama.me/](https://tools.codama.me/)にアクセスして、画面の指示に従いウェイク・アップ・ワードを登録してください。
3. 作成が完了すると`update.bin` がダウンロードできます。
4. Raspberry Piの電源を落とし、ジャンパーを取り付け、デフォルトのファームウェアで起動します。

	コンソール画面を起動し、ダウンロードしたファイルを書き込みます。書き込みには `codama_dfu_i2c` コマンドを利用します。書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）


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

5. ジャンパーを外し、以下のコマンドを実行し、更新したファームウェアで起動するように設定してください。

```
$ ./codama_dfu_i2c reboot
```
