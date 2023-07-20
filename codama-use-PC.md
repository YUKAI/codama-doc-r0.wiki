# codamaをPCのアプリケーションで使う

codamaはRaspberry Piで使用することを想定して開発されていますが、電源が供給できればcodama単体でUSBオーディオデバイスとして認識されます。
そのため、PCからはUSBオーディオとして利用することで、PCアプリケーションと組み合わせたシステムを作ることが可能です。
ここでは、そのために必要な準備を説明します。

**※本項目は事前にcodamaをUSBデバイスとして認識できるよう、codamaのファームウェアの設定を書き換える必要があります。
この設定が終わっていない場合は、先に下記設定の5番までを行なってください**

[PCとUSB接続した外部マイクとして使用して録音する場合](WakeUpWord-With-Codama-PC.md)

## PythonでUSBを動かすライブラリをインストールする
PCとcodamaをUSB接続して用いたい場合は、以下の設定をPC上で行っておきます。
```
$ mkdir codama
$ cd codama
$ git clone https://github.com/YUKAI/codama-doc-r0.git
$ pip install pyusb 
```