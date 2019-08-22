# Raspberry Piの設定ガイド

ここでは、codamaを利用するためのRaspberry Piの設定方法を順を追って説明します。
Raspberry Piのセットアップが終わっている方は、sshを使って、リモートでRaspberry Piにアクセスし、[初期設定](https://github.com/YUKAI/codama-doc-r0/wiki/Raspberry-Pi-Setup#raspberry-pi%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)を行っていただいても問題ありません。

## 必要なハードウェア
1. Raspberry Pi 2 Model B 以上
2. Micro USB 電源ケーブルとUSB ACアダプター または Raspberry Pi用ACアダプター(5V 3A以上を推奨)<br>
   [推奨アダプターはこちらです](https://www.switch-science.com/catalog/2801/)
3. Micro SD (必要最低用量16GB)
4. USBキーボードとUSBマウス
5. HDMIケーブルとモニター
6. インターネット環境 (有線 or 無線)
　 

## [前準備] Raspberry Piのbootイメージの作成 

この操作は、パソコンで行います。

1. Micro SDカードをパソコンに接続します。
2. 最新の「Raspbian ～ with desktop and recommended software」のイメージを[こちら](https://www.raspberrypi.org/downloads/raspbian/)からダウンロードします。
3. Etcherを利用して、SDカードにイメージを書き込みます。詳しい利用方法[こちら](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)を参考にしてください。

## Raspberry Piの初期設定

Etcherでの書き込みが終了したらSDカードをパソコンから抜き取り、RaspberryPiにSDカード、USBキーボードとマウス、およびモニターと接続したHDMIケーブルを差し込み、MicroUSBケーブルを電源に差し込み起動します。

なお、有線LANを利用する場合は、Ethernetケーブルを差し込んでください。

以下の操作は起動したRaspberry Pi上で行います。

1. OSの起動後、表示された案内に従って言語の設定やネットワークの設定をStep-by-Stepで行います。
2. モジュールを最新にするために、ターミナルを起動し、以下のコマンドを実行します。<br/>**本操作はcodamaのソフトウエアをインストールする前に必ず行ってください**

```
$ sudo apt-get install --reinstall raspberrypi-bootloader raspberrypi-kernel
$ sudo reboot
```
※また、2019-06-20-raspbian-busterr のイメージを使用する場合、必ず事前に `sudo apt-get update` コマンドを実行してください

Raspberry Piのセットアップが終了したら、一旦、OSをシャットダウンし、次は[codamaの取り付けおよび設定ガイド](https://github.com/YUKAI/codama-doc-r0/wiki/Codama-Setup)に進んで下さい。

