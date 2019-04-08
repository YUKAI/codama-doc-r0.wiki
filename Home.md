## codamaとは？

「codama（こだま）」とは、ユカイ工学株式会社（以下、ユカイ工学）と株式会社NTTドコモ（以下、ドコモ）が、XMOS Ltd（以下、XMOS)のボイス・プロセッサーを採用した音声対話開発キットです。

製品サイトはこちら [https://codama.ux-xu.com](https://codama.ux-xu.com)

音声対話開発キット「codama」は、NTTドコモのオープンパートナーイニシアティブ（2017年6月23日発表）のデバイスオープン機能（ドコモAIエージェントAPI、以下、本API）に対応しており、NTTドコモが提供する本APIのRaspberryPi用ソフトウェアを利用することで動作します。

本製品に搭載された技術と同APIの連携により、様々な電子機器やIoTデバイスを、音声で簡単に操作することを可能にしており、本製品が部屋の隅に配置された場合でも、予め設定出来る様々な呼びかけに反応（ウェイク・アップ・ワード）し、クリアに音声をキャプチャー（ビームフォーミング、およびノイズキャンセル）し、音声によるAPIサービスへのアクセスを可能にします。

本ドキュメントは「codama」のセットアップ方法、およびAPIを利用したサンプルプログラムの説明、「codama」をもっと活用するための各パラーメータの設定方法を説明します。

## codamaの設定方法

codamaを利用するためにはRaspberry Piが必要です。codamaはRaspberry Pi標準の40PINに接続し作動します。ここではRaspberry Piの設定方法および、codamaの設定方法を説明します。

初めてcodamaを使用される場合、以下のRaspberri Piの設定からページに沿って順に行ってください。

* [Raspberry Piの設定ガイド](Raspberry-Pi-Setup)
* [codamaの取り付けおよび設定ガイド](Codama-Setup)

## ウェイク・アップ・ワード作成ツール

codamaはウェイク・アップ・ワードを自由に設定できます。ウェイク・アップ・ワードとは、音声スピーカーに対して音声アシスタント機能を呼び出す音声コマンドです。ウェイク・アップ・ワードの作成にはYUKAIが提供する専用のツールを利用します。

ウェイク・アップ・ワードの作成は、最終的にcodamaをI2C接続で用いるか、USB接続で用いるかに応じて手順が変化します。([PCの内蔵マイクを使う方法](WakeUpWord-With-PC)もありますが、認識精度の都合上非推奨です。)


* codamaをI2C接続するマイクとして使用する場合
	* [Raspberry Piのブラウザを利用する](WakeUpWord-With-RaspberryPi)
	* [PCのブラウザを利用する](WakeUpWord-With-Codama-PC)

* codamaをUSB接続するマイクとして使用する場合 
	* [Raspberry Piのブラウザを利用する](WakeUpWord-With-RaspberryPi-via-USB)
	* [PCのブラウザを利用する](WakeUpWord-With-Codama-PC)

## codamaのパラメータ調整
codamaには多数のパラメータが存在し、自由に調整することができます。
* [codamaのパラメータ一覧](Codama-Parameters)
* [パラメータの調整方法](Codama-How-to-Change-Parameters)

## Sebastienを利用したサンプルプログラムの実行

codamaを取り付けたRaspberryPiはNTTドコモが提供する[/project:SEBASTIEN/](https://dev.smt.docomo.ne.jp/?p=common_page&p_name=sebastien_teaser)を利用して音声による対話を実装することが可能です。

* [Sebastienを利用したサンプルプログラムの実行](https://github.com/YUKAI/codama-doc/tree/master/sebastien)
