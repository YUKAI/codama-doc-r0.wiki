# codamaをPCのアプリケーションで使う

codamaはRaspberry Piで使用することを想定して開発されておりますが、電源が供給できればcodama単体でUSBオーディオデバイスとして認識されます。
そのため、PCからはUSBオーディオとして利用することで、PCアプリケーションと組み合わせたシステムを作ることが可能です。
ここでは、そのために必要な準備を説明します。

## PC側の設定
PCとcodamaをUSB接続して用いたい場合は、以下の設定をPC上で行っておきます。
```
$ mkdir codama
$ cd codama
$ git clone https://github.com/YUKAI/codama-doc.git
$ pip install pyusb # PythonでUSBを動かすライブラリをインストール
```
