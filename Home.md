# codama
## codamaとは？
「codama（こだま）」とは、ユカイ工学株式会社と株式会社NTTドコモが、XMOS Ltd<span style="color: red; ">. </span>のボイス・プロセッサーを採用した音声対話開発キットです。

<span style="color: red; ">Homepage : </span>[https://codama.ux-xu.com](https://codama.ux-xu.com)

codamaの主な機能は以下の4つです。
> - **ノイズキャンセリング**：周りの<span style="color: red; ">環境音</span>ノイズを消~~す~~<span style="color: red; ">し、人の声を集音する</span>
> - **エコーキャンセリング**：<span style="color: red; ">録音した音から、</span>デバイス自身が再生している音を~~キャンセルして処理する~~<span style="color: red; "> 消す</span>
> - **ビームフォーミング**：特定の方向の音にフォーカスを当てて集音する
> - **DOA推定**：音源の方向（Direction of Arrival）を推定する

これらの機能により、<span style="color: red; ">ユーザーが特に設定せずとも、</span>多少うるさいところでも音声認識が実現できたり、音楽を再生しているときに中断して次の命令を出すことができるようになります。これは市販のマイクやスピーカーを組み合わせた構成では実現することができません。

例えば、codamaを使って次のようなシステムを構築できます。
- 工場や店舗の中のようなうるさい場所で、様々な電子機器やIoTデバイスを音声で操作する
- ユーザーが話しかけると、音源方向を推定してロボットが移動する

## codamaの役割

Raspberry PiやPCにcodamaを接続することで、音声対話システムの開発が可能になります。さらに、センサーと組み合わせたり、モーターやLEDなどの出力装置と組み合わせたりすることで、市販品とは違ったオリジナルのスマートスピーカーを作ることができます。

**Raspberry Piとの接続**

![image](https://user-images.githubusercontent.com/14104069/59239753-93148500-8c3d-11e9-8d90-2fad9909ea22.png)

**PCとの接続**

![image](https://user-images.githubusercontent.com/14104069/59240689-d2dc6c00-8c3f-11e9-8d4d-658b338e6290.png)

## codamaを使ってみよう
### チュートリアル
このチュートリアルではcodamaの基本的な使い方を紹介します。
まずは、Raspberry Piへ取り付けて、codamaを使った録音・再生ができることを確認しましょう。次に、市販のスマートスピーカーのように、特定のフレーズで話しかけると反応するウェイクアップ・ワードを作成します。最後は、音声で様々な操作ができるように、録音した音声をテキストに変換しましょう。

1. [codamaをRaspberry Piに取り付けて設定する](Codama-Setup.md)
2. [codamaを使って録音・再生を行う](RecordPlay.md)
3. [ウェイクアップ・ワードを作成する](Porcupine-WakeupWord.md)
4. [録音した音声をテキストに変換する](WhisperAPI.md)

### 応用例
codamaの基本的な使い方を学んだ後は、応用例としてオリジナルのスマートスピーカーを作ってみましょう。今回は、話しかけると英語で返答するスマートスピーカーを制作します。
具体的には、オリジナルのウェイクアップ・ワードを作成し、話しかけた内容をテキストに変換、ChatGPT APIを使って返答内容を生成、Google Cloudを使って音声合成し、スピーカーで再生します。

- [オリジナルのスマートスピーカーを作ってみよう](SmartSpeaker.md)

## codamaの設定をカスタマイズしてみよう
codamaのパラメータを調整することで設定をカスタマイズすることができます。例えば、音源方向を取得したり、特定の方向からのみ反応するように調整するといったことが可能です。<span style="color: red;">＜ー「codamaのパラメータを変更する」ページには音源推定とエコーキャンセリングの例しかないようです．合わせたほうが良い</span>

- [codamaのパラメータを変更する](Codama-How-to-Change-Parameters.md)
- [codamaのパラメータ一覧](Codama-Parameters.md)

## 作例
他にも様々な作例があるので参考にしてみてください。<span style="color: red;">※サービスの変更により，ウェイクワード検知時にGPIO27ピンが自動的にはHIGHにならなくなりました。</span>
- [codamaで遊んでみた](https://qiita.com/dolphin5430/items/3213dd91d26d29aa4c0a)

- [codamaを用いた対話できるロボットの作成](https://qiita.com/mozzz1100/items/2afdf01f89cdb8d99bcc)

- [音声認識デバイスを使って声に反応するラジコンを作ってみた](https://qiita.com/KousukeAraki/items/63347ece41a7999916ac)

- [codamaを使って俺専用 googleアシスタントデバイスを作ってみた](https://qiita.com/norippy_i/items/9fbcd254d3fba6081b1e)