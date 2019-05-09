# codamaを使ってウェイクアップワードを録音する
ここでは、設定が完了したcodamaを使ってウェイクアップワードを録音する手順を説明します。

## 録音方法を選ぶ
codamaを使った録音方法には大きく分けて3通りあります。
これはcodamaがRaspberry Pi以外の開発ボードやPCでも開発ができるように開発されている特徴によるものです。
お好きな方法で手順に沿ってウェイクアップワードの録音、登録を行いましょう。

**1. Raspberry PiとI2C接続するマイクとして使用する場合**

![IMG_0999](https://user-images.githubusercontent.com/14104069/57345692-bbb0e700-7186-11e9-9db1-a19789d3481f.jpeg)
<br>この使い方はRaspberryPiの40ピンを利用し電源給電と通信を行います。最終的にRaspberry Pi上でプログラミングをして、システムを作る場合にはこの方法がおすすめです。Raspberry Piのみで完結するため、コンパクトになります。
<br>
* [Raspberry PiとI2C接続したマイクとして使用して録音する場合](WakeUpWord-With-RaspberryPi)

**2. Raspberry PiとUSB接続するマイクとして使用する場合**

![2image](https://user-images.githubusercontent.com/14104069/57345673-a8058080-7186-11e9-9806-e966fec16f4c.jpeg) 
<br>この使い方はRaspberryPiの40ピンから給電し、通信をUSBケーブル経由で行う方法です。RaspberryPiの電源ケーブル以外にも、写真の白いUSBケーブルのように通信をするためのケーブルがベット必要になります。<br>
Raspberry Pi上でUSBオーディオとして見ることができるようになりますが、録音方法が冗長になるので、特に理由がない場合は推奨しません。
<br>
* [Raspberry PiとUSB接続したマイクとして使用して録音する場合](WakeUpWord-With-RaspberryPi-via-USB)


**3. PCとUSB接続するマイクとして使用する場合(オススメ)**

![3image](https://user-images.githubusercontent.com/14104069/57345706-c7041280-7186-11e9-929a-2a80ef499a52.JPG) 
<br>この使い方は、RaspberryPiの40ピンから給電し、PCとUSBケーブル経由で通信を行う方法です。2番の方法同様、codamaボードに実装されているUSBコネクタとPCを繋ぐUSBケーブルを別途用意する必要があります。<br>
codamaをRaspberry Piから電源をとるUSBのオーディオデバイスとして利用することになり、codamaとの通信は基本的にPC上で全て操作でき、開発もPC上で完結するため、PCでアプリケーションを開発する場合に使用します。<br>
Raspberry Piの処理能力の都合上、**PCを用いて録音する方が高い精度でウェイクアップワードを検知することが可能です。**
<br>([PCの内蔵マイクを使う方法](WakeUpWord-With-PC)もありますが、認識精度の都合上非推奨です。)<br>
* [PCとUSB接続した外部マイクとして使用して録音する](WakeUpWord-With-Codama-PC)

## 動作確認をする
