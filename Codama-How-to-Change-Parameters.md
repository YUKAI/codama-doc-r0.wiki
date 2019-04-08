# codamaのパラメータ値を参照・変更する[製作中]

※ このドキュメントは製作中です。製品と異なる場合があります。ご注意ください。

codamaのパラメータ値を変更する、もしくは参照する場合、次のコマンドを用います。<br/>
もしツールのダウンロードを行っていない場合はインストールしてください。 [ツールダウンロードと動作確認の準備](Codama-Setup#ツールダウンロードと動作確認の準備)

```
$ ./codama_i2c # codamaをI2C経由で接続した場合
$ ./codama_usb # codamaをUSB経由で接続した場合
```

## コマンドのヘルプを見る

`--help(もしくは-p)` でコマンドの簡単な使い方が出力されます。

#### 出力例
```
$ ./codama_i2c -h
<parameter>		Return the current value of <parameter>
<parameter> <value>	Assign <value> to <parameter>
--help (-h)		Display this information
--help (-h) <parameter>	Display information for <parameter>
parameters (-p)		Display the list of parameters
```

## パラメータ値を参照する

パラメータ値を参照する場合、コマンドに *<パラメータ名>* を与えます。次の例はDOAANGLE(音源定位)を指定した場合の例となります。

#### 出力例

```
$ ./codama_i2c DOAANGLE
DOAANGLE:116
```

## パラメータ値を変更する

パラメータ値を変更する場合、コマンドに *<パラメータ名>* *<値>* を与えます。次の例はECHOONOFF(エコーキャンセルの有無)を変更した場合の例となります。

#### 出力例

```
$ ./codama_i2c ECHOONOFF 1
ECHOONOFF:1
```

## 参照もしくは変更できるパラメータの一覧

パラメータ一覧については次のようなコマンドで表示するか、

```
$ ./codama_i2c -p
```

もしくは、次のドキュメントを参照してください。

[codamaパラメータ一覧](Codama-Parameters)
