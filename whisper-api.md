# 録音した音声をテキストに変換する
録音した音声をテキストに変換するプログラムを説明します。

今回は、OpenAIのWhisperという音声認識モデルのAPIを使用します。このWhisper APIでは、音声ファイルを送信するとテキストデータが返ってきます。

日本語の文字起こしの精度は、「単語誤り率」の順位で6位の「5.3％」となっており、他の言語に比べても高い精度で文字起こしが可能と発表されています。（[Github](https://github.com/openai/whisper)）

#### 1. OpenAI Platformのアカウントを作成
まずはOpenAIのアカウントをOpenAI Platformの[公式Webサイト](https://platform.openai.com/signup)で新規作成します。

アカウントの作成方法については、[こちらのページ](https://programming-zero.net/openai-api-key/)で画像付きで詳しく書かれているので、参考にしてください。

#### 2. OpenAIのAPIキーを取得
[OpenAI Platform](https://platform.openai.com/)にログインできたら、自分のアイコンをクリックし、「View API keys」をクリックします。

「API keys」の画面で「+Create new secret key」のボタンをクリックし、表示されているAPIキーをコピーして取得します。

プログラムを実行するときにこのAPIキーが必要になるので、
`examples/.env`ファイルにAPIキーを記入しておきます。

```
OPEN_AI_API_KEY = "YOUR_OPEN_AI_API_KEY"
```

#### 3. プログラムの作成

#### 4. プログラムの実行