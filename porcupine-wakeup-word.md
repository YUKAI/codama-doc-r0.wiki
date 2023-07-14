# ウェイクアップ・ワードを作成する
ウェイクアップ・ワードとは「Alexa」や「Hey Siri」のように音声アシスタントを起動するためのフレーズです。
picovoiceのporcupineというエンジンを使用すると、オリジナルのウェイクアップ・ワードを検知できるようになります。日本語にも対応しているので、自由にフレーズを指定することができます。
今回は「こだま」をウェイクアップ・ワードに設定してみましょう。

#### 1. porcupineのアクセスキーを取得

まずは[porcupineの公式サイト](https://picovoice.ai/platform/porcupine/)でアカウントを新規作成しましょう。
アカウントを作成すると、アクセスキーを取得することができます。

examplesディレクトリ内に`.env`ファイルを新規作成し、以下のようにアクセスキーを記入しておきます。

```
ACCESS_KEY = "YOUR_ACCESS_KEY"
```

#### 2. porcupineでウェイクアップ・ワードを登録
[公式ガイド](https://picovoice.ai/docs/quick-start/porcupine-python/)に従ってウェイクアップ・ワードを登録します。

[Picovoice Console](https://console.picovoice.ai/)のページから、[ウェイクアップ・ワード作成](https://console.picovoice.ai/ppn)のページに移動します。
言語を日本語に設定し、好みのウェイクアップ・ワードを入力してブラウザ上で検知されることを確認します。
動作を確認できたら、プラットフォームをRaspberry Piに設定してダウンロードします。
ダウンロードした設定ファイル（.ppn）をexamplesディレクトリ内に移動させてください。

※日本語を使う場合は、日本語用のモデルファイル（.pv）が必要ですが、このリポジトリにはデフォルトで入れています。

#### 3. パッケージのインストール
```
pip install pvporcupine
```

プログラムを作成

AUDIO_DEVICE_NUMの設定
