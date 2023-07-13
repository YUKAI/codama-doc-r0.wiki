# Whisper APIで音声をテキストに変換する

## OpenAI Platformのアカウントを作成
- まずはOpenAIのアカウントをOpenAI Platformの[公式Webサイト](https://platform.openai.com/signup)で新規作成します。

## OpenAIのAPIキーを取得
- [OpenAI Platform](https://platform.openai.com/)にログインできたら、自分のアイコンをクリックし、「View API keys」をクリックします。
- 「API keys」の画面で「+Create new secret key」のボタンをクリックし、表示されているAPIキーをコピーして取得します。
- `examples/.env`ファイルにAPIキーを記入しておきます。

```
OPEN_AI_API_KEY = "YOUR_OPEN_AI_API_KEY"
```