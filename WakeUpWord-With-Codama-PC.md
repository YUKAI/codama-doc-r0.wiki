# codamaのボードを利用して作成する方法（オプション）

> codamaのボードをUSBマイクとして利用するには、まず始めに、[USBマイクボードの設定](USB-Microphone-With-Raspberry-Pi)を行う必要があります。


Windows/Mac/Linuxのブラウザを利用してウェイク・アップ・ワードを作成できます。ここでは、codamaをPCにUSBで接続し、音声入力装置として動作させて、ウェイク・アップ・ワードを作成する方法について説明します。

1. codama を USB Audio として使用するためのファイルを書き込みます。書き込みには `codama_dfu_i2c` コマンドを利用します。書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）

```
$ cd codama/codama-doc/utils
$ ./codama_dfu_i2c write_upgrade ../firmware/update_usb.bin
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

2. Raspberry Piをシャットダウンします。
3. SDカードをRaspberry Piから取り外します。
4. ジャンパーを外し、Raspberry Pi の USBコネクターを電源に接続します。
5. codama の USB コネクターを、Windows/Mac/LinuxのUSB端子に接続します。
6. [https://tools.codama.me/](https://tools.codama.me/)にアクセスして、画面の指示に従いウェイク・アップ・ワードを登録してください。
7. 作成が完了すると`update.bin` がダウンロードできます。
8. Raspberry Piの電源を抜き、codamaからUSBケーブルを取り外します。
9. SDカードをRaspberry Piに取りつけ、ジャンパーを取り付け、電源を入れます。
10. ダウンロードした`update.bin`を`scp`等でRaspberry Piにコピーします。
11. コンソール画面を起動し、ダウンロードしたファイルを書き込みます。書き込みには `codama_dfu_i2c` コマンドを利用します。書き込みには数分かかります。（エラーと表示された場合は何度か試して下さい。）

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

12. ジャンパーを外し、以下のコマンドを実行し、更新したファームウェアで起動するように設定してください。

```
$ ./codama_dfu_i2c reboot
```

