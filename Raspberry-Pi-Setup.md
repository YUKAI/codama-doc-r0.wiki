# Raspberry Piをセットアップする

ここでは、codamaを利用するためのRaspberry Piの設定方法を順を追って説明します。

## 必要なハードウェア
1. Raspberry Pi 2 Model B 以上
2. Micro USB 電源ケーブルとUSB ACアダプター または Raspberry Pi用ACアダプター（5V 3A以上を推奨）（推奨アダプターは[こちら](https://www.switch-science.com/catalog/2801/)）
3. Micro SD (必要最低用量16GB)
4. USBキーボードとUSBマウス
5. HDMIケーブルとモニター
6. インターネット環境
　 

## Raspberry Piのbootイメージの作成 

この操作は、パソコンで行います。
※[最新OSイメージ及びkernel対応状況について](https://github.com/YUKAI/codama-doc-r0/wiki/Information)


1. Micro SDカードをパソコンに接続します。
2. 最新の「Raspberry Pi OS with desktop and recommended software」のイメージを[こちら](https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-32-bit)からダウンロードします。
3. Etcherを利用して、SDカードにイメージを書き込みます。詳しい利用方法は[こちら](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)を参考にしてください。

## Raspberry Piの初期設定

1. Raspberry PiにEtcherで書き込んだSDカード・USBキーボード・マウス・モニターと接続したHDMIケーブルを差し込みます。
2. MicroUSBケーブルを電源に差し込み起動します。
3. Raspberry Piが起動したら、表示される案内に従って言語の設定やネットワークの設定を行います。

なお、有線LANを利用する場合は、Ethernetケーブルを差し込んでください。

Raspberry Piのセットアップが終了したら、一旦シャットダウンし、[codamaをRaspberry Piに取り付けて設定する](Codama-Setup.md)に進んで下さい。

