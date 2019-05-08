# codamaとは？
"ジャービス、今日の天気を教えて"

こんなことができたら面白いですよね。
codamaを使えば"ジャービス"という言葉をウェイク・アップ・ワードにした音声対話開発ができるようになります。

「codama（こだま）」とは、ユカイ工学株式会社（以下、ユカイ工学）と株式会社NTTドコモ（以下、ドコモ）が、XMOS Ltd（以下、XMOS)のボイス・プロセッサーを採用した音声対話開発キットです。

製品サイトはこちら [https://codama.ux-xu.com](https://codama.ux-xu.com)

音声対話開発キット「codama」は、NTTドコモのオープンパートナーイニシアティブ（2017年6月23日発表）のデバイスオープン機能（ドコモAIエージェントAPI、以下、本API）に対応しており、NTTドコモが提供する本APIのRaspberryPi用ソフトウェアを利用することで動作します。

本製品に搭載された技術と同APIの連携により、様々な電子機器やIoTデバイスを、音声で簡単に操作することを可能にしており、本製品が部屋の隅に配置された場合でも、予め設定出来る様々な呼びかけに反応（ウェイク・アップ・ワード）し、クリアに音声をキャプチャー（ビームフォーミング、およびノイズキャンセル）し、音声によるAPIサービスへのアクセスを可能にします。

本ドキュメントは「codama」のセットアップ方法、およびAPIを利用したサンプルプログラムの説明、「codama」をもっと活用するための各パラーメータの設定方法を説明します。

# セットアップ方法
ここではRaspberry piの初期設定から、codamaを使ったウェイク・アップ・ワードの作成を行い、そのウェイク・アップ・ワードを使ってドコモAIエージェントAPIを動かす手順を説明します。
以下で示す順序通りに設定を進めてください。

## 1. codamaの設定方法
ここではRaspberry Piの設定方法および、codamaの設定方法を説明します。
1. [Raspberry Piを設定する](Raspberry-Pi-Setup)
2. [codamaをRaspberry Piに取り付け、設定する](Codama-Setup)

## ２. ウェイク・アップ・ワードを作成する
"ジャービス","アスラーダ"等あなたの好きな言葉でウェイク・アップ・ワードを作ってみましょう。

ウェイク・アップ・ワードとは、音声スピーカーに対して音声アシスタント機能を呼び出す音声コマンドです。
このウェイク・アップ・ワードの作成には、YUKAIが提供する専用のツールを利用します。

まず最初にcodamaの使い方(録音の方法)を決めます。<br>
codamaには大きく分けて3通りの使用法があり、これはcodamaの使い方に限らず、ウェイクアップワード作成の方法でもあります。
お好きな方法でウェイクアップワードの録音、登録を行いましょう。決まったら、手順に沿ってウェイクアップワードを作りましょう。

**1. Raspberry PiとI2C接続するマイクとして使用する場合**

![IMG_0999](https://user-images.githubusercontent.com/14104069/57345692-bbb0e700-7186-11e9-9db1-a19789d3481f.jpeg)
<br>この使い方はRaspberryPiの40ピンを利用し電源給電と通信を行います。最終的にRaspberry Pi上で完結するためコンパクトになります。
<br>
* [Raspberry PiとI2C接続したマイクとして使用して録音する場合](WakeUpWord-With-RaspberryPi)

**2. Raspberry PiとUSB接続するマイクとして使用する場合**

![2image](https://user-images.githubusercontent.com/14104069/57345673-a8058080-7186-11e9-9806-e966fec16f4c.jpeg) 
<br>この使い方はRaspberryPiの40ピンから給電し、通信をUSBケーブル経由で行う方法です。Raspberry Pi上でUSBオーディオとして見ることができるようになりますが、録音方法が冗長になるので、特に理由がない場合は推奨しません。
<br>
* [Raspberry PiとUSB接続したマイクとして使用して録音する場合](WakeUpWord-With-RaspberryPi-via-USB)


**3. PCとUSB接続するマイクとして使用する場合(オススメ)**

![3image](https://user-images.githubusercontent.com/14104069/57345706-c7041280-7186-11e9-929a-2a80ef499a52.JPG) 
<br>この使い方は、RaspberryPiの40ピンから給電し、PCとUSBケーブル経由で通信を行う方法です。codamaの操作が基本的にPC上で完結するためPCでアプリケーションを開発する場合に使用します。<br>
* [PCとUSB接続した外部マイクとして使用して録音する](WakeUpWord-With-Codama-PC)

<br>

Raspberry Piの処理能力の都合上、**PCを用いて録音する方が高い精度でウェイクアップワードを検知することが可能です。**
<br>([PCの内蔵マイクを使う方法](WakeUpWord-With-PC)もありますが、認識精度の都合上非推奨です。)

## 3. Sebastienを利用したサンプルプログラムの実行
codama設定が完了したらRaspberry pi用のSebastienを利用したサンプルプログラムが動かせるようになります。<br>
サンプルプログラムを動かすにはcodamaをRaspberry PiとI2Cで接続するように設定を行なってください。

またサンプルプログラムはNTTドコモが提供する[/project:SEBASTIEN/](https://dev.smt.docomo.ne.jp/?p=common_page&p_name=sebastien_teaser)を利用しており、サンプルをカスタマイズすることで音声による対話を実装することが可能です。

* [Sebastienを利用したサンプルプログラムの実行](https://github.com/YUKAI/codama-doc/tree/master/sebastien)

# codamaのパラメータ調整や他の機能
ウェイクアップワードの処理以外にも、codamaには多数のパラメータが存在し、自由に調整することができます。
例えば、DOA(音源方向)を取得したり、特定の方向からのみ反応するように調整するといったことが可能です。
調整の詳細に関しては下記ご確認ください。
* [codamaのパラメータ一覧](Codama-Parameters)
* [パラメータの調整方法](Codama-How-to-Change-Parameters)

またcodamaはRaspberry Piに留まらず、PCでの開発も可能です。
* [codamaをPCからUSBデバイスとして認識して開発を行う準備](codama-use-PC)

# codamaを使ってものづくりを楽しむ
このサンプルに留まらず、オリジナルのプロダクト開発を楽しんでください。
いくつか作例がありますので、開発の参考にしていただければと思います。

* [codamaで遊んでみた](https://qiita.com/dolphin5430/items/3213dd91d26d29aa4c0a)

* [Codamaを用いた対話できるロボットの作成](https://qiita.com/mozzz1100/items/2afdf01f89cdb8d99bcc)

* [音声認識デバイスを使って声に反応するラジコンを作ってみた](https://qiita.com/KousukeAraki/items/63347ece41a7999916ac)

