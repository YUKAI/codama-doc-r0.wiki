# codamaのパラメータ値を参照・変更する

codamaのパラメータ値を変更する、もしくは参照する場合、次のコマンドを用います。<br/>
もしツールのダウンロードを行っていない場合はインストールしてください。 [ツールダウンロードと動作確認の準備](Codama-Setup#ツールダウンロードと動作確認の準備)

まずは実行ファイルのあるディレクトリに移動
```
$ cd ~/codama/codama-doc-r0/utils
```

* codamaをI2C経由で接続した場合
```
$ ./codama_i2c
```

* codamaをUSB経由でRaspberry Piと接続した場合
```
$ sudo ./codama_usb
```

* codamaをUSB経由でPCと接続した場合
```
$ python codama_usb.py
```

PCとUSB経由で使用する場合、設定が必要になります。実行できない場合はまず[codamaをPCのアプリケーションで使う](codama-use-PC)を行なってください

## コマンドのヘルプを見る

`--help(もしくは-p)` でコマンドの簡単な使い方が出力されます。

#### 出力例
* codamaをI2C経由で接続した場合
```
$ ./codama_i2c -h 
<parameter>		Return the current value of <parameter>
<parameter> <value>	Assign <value> to <parameter>
--help (-h)		Display this information
--help (-h) <parameter>	Display information for <parameter>
parameters (-p)		Display the list of parameters
```
* codamaをUSB経由でRaspberry Piと接続した場合
```
$ sudo ./codama_usb -h 
<parameter>		Return the current value of <parameter>
<parameter> <value>	Assign <value> to <parameter>
--help (-h)		Display this information
--help (-h) <parameter>	Display information for <parameter>
parameters (-p)		Display the list of parameters
```
* codamaをUSB経由でPCと接続した場合
```
$ python codama_usb.py
Usage: python codama_usb.py -h
        -p      show all parameters
        NAME    get the parameter with the NAME
        NAME VALUE  set the parameter with the NAME and the VALUE
```

## パラメータ値を参照する

パラメータ値を参照する場合、コマンドに *<パラメータ名>* を与えます。次の例はDOAANGLE(音源定位)を指定した場合の例となります。

#### 出力例
* codamaをI2C経由で接続した場合
```
$ ./codama_i2c DOAANGLE
DOAANGLE:116
```
* codamaをUSB経由でRaspberry Piと接続した場合
```
$ sudo ./codama_usb DOAANGLE
DOAANGLE:116
```
* codamaをUSB経由でPCと接続した場合
```
$ python codama_usb.py DOAANGLE
DOAANGLE:116
```

## パラメータ値を変更する

パラメータ値を変更する場合、コマンドに *<パラメータ名>* *<値>* を与えます。次の例はECHOONOFF(エコーキャンセルの有無)を変更した場合の例となります。

#### 出力例
* codamaをI2C経由で接続した場合
```
$ ./codama_i2c ECHOONOFF 1
ECHOONOFF:1
```
* codamaをUSB経由でRaspberry Piと接続した場合
```
$ sudo ./codama_usb ECHOONOFF 1
ECHOONOFF:1
```
* codamaをUSB経由でPCと接続した場合
```
$ python codama_usb.py ECHOONOFF 1
ECHOONOFF:1
```

## 参照もしくは変更できるパラメータの一覧

パラメータ一覧については次のようなコマンドで表示するか、

* codamaをI2C経由で接続した場合
```
$ ./codama_i2c -p
```
* codamaをUSB経由でRaspberry Piと接続した場合
```
$ sudo ./codama_usb -p
```
* codamaをUSB経由でPCと接続した場合
```
$ python codama_usb.py -p
```
もしくは、次のドキュメントを参照してください。

[codamaパラメータ一覧](Codama-Parameters)

## 設定例
### ノイズ圧縮機能を強めに設定する
```
$ ./codama_i2c GAMMA_NS 2.5 # コマンドはcodamaの接続方法によって読み替えてください
$ ./codama_i2c GAMMA_NN 2.5
$ ./codama_i2c MIN_NS 0.1
$ ./codama_i2c MIN_NN 0.1
```

### マイクゲインの設定をする
初期状態ではAutomatic Gain Control(AGC)はOFFになっています。
またNTT ドコモ AIエージェントAPIと接続する際の推奨はOFFです。<br>
* codamaの設定を行うツールが含まれるディレクトリに移動します。
```
$ cd codama/codama-doc-r0/utils
```

* 以下のコマンドを実行し、AGCが20になるように設定します。
    * AGCGAIN : 1.0 〜 1000.0の範囲で設定

```
$ ./codama_i2c AGCGAIN 20
```
