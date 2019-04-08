# codama パラメータ一覧[製作中]

※ このドキュメントは製作中です。製品と異なる場合があります。ご注意ください。

codamaで設定もしくは参照可能なパラメータは以下のとおりです。<br/>
設定方法については [codamaのパラメータ値を参照・変更する](Codama-How-to-Change-Parameters) を参照してください。

| パラメータ名            | 範囲 | 説明                                                                                                                                       |
| ----------------- | :--------------: | ---------------------------------------------------------------------------------------------------------------------------------------- |
| AECSILENCELEVEL   | [10^-9 .. 0.93] | エコーキャンセル(AEC)処理：信号検出閾値設定.<br/>(read-write) <br/>[-∞ .. 0] dBov を変換 <br/> (default: -80 dBov ≈ 10log10(1 · 10^−8))                                 |
| AECSILENCEMODE    | [0, 1]          | エコーキャンセル(AEC)処理：入力信号検出・サイレンス状態.<br/>(read-only) <br/>0 = false (入力信号検出)<br/>1 = true (サイレンス状態)                                  |
| AEC_REF_ATTEN     | [-100 .. 0]     | エコーキャンセル・リファレンス入力信号減衰量.<br/>(read-write)<br/>(default: 0 dB)                              |
| AGCDESIREDLEVEL   | [10^-8 .. 0.99] | AGC出力信号のターゲット・パワー・レベル.<br/>(read-write)<br/>[−∞ .. 0] dBov を変換<br/>(default: −30 dBov ≈ 10log10(0.001))                                 |
| AGCGAIN           | [1.0 .. 1000.0] | 現在のAGCゲイン・ファクター.<br/>(read-write)<br/>[0 .. 60] dB を変換<br/>(default: 23.5 dB ≈ 20log10(15.0))                                                       |
| AGCMAXGAIN        | [1.0 .. 1000.0] | 最大AGCゲイン・ファクター.<br/>(read-write)<br/>[0 .. 60] dB を変換<br/>(default 30 dB ≈ 20log10(31.6))                                                        |
| AGCONOFF          | [0,1]           | オートマチック・ゲイン・コントロール（AGC).<br/>(read-write)<br/> 0 = OFF(default)<br/> 1 = ON                                                                             |
| AGCTIME           | [0.1 .. 1.0]    | ゲイン調整：AGC出力信号の立ち上がり・立下り時間(秒).<br/>(read-write)<br/>(default: 0.98 s)                                                          |
| BEAMANGLE         | [−1.0 .. 1.0]   | ビームフォーミング：　音声検出中心角度.<br/>(read-write)<br/>[−90 .. 90]° を変換<br/>(default: 0 ° = (sin−1(0.0))*(360/2π))                                  |
| BEAMWIDTH         | [0.2 .. 1.0]    | ビームフォーミング：　音声検出範囲.<br/>(read-write)<br/>[23 .. 180]° を変換<br/>(default: 60 ° = (sin−1(0.5))*(360/π))                                   |
| DOAANGLE          | [0 .. 180]      | 音源方向推定確度(現在値)(度).<br/>(read-only)<br/>※注意：BEAMANGLE, BEAMWIDTH 設定範囲で方向を検出.                                                        |
| DOAANGLEKWD       | [0 .. 180]      |キーワード検出時の音源方向推定確度(度).<br/>(read-only)<br/>※注意：BEAMANGLE, BEAMWIDTH 設定範囲で方向を検出.                   |
| ECHOONOFF         | [0,1]           | エコー（残響）抑圧機能 ON/OFF.<br/>(read-write)<br/>0 = OFF<br/>1 = ON (default)                                                                                   |
| GAMMA_NN          | [0.0 .. 3.0]    | 非定常ノイズ　オーバー・サブトラクション・ファクター.<br/>(read-write)<br/>(ノイズ抑圧機能：　強 (3.0) ―― 弱(0.0))<br/>(default: 1.1)                                       |
| GAMMA_NS          | [0.0 .. 3.0]    | 定常ノイズ　オーバー・サブトラクション・ファクター.<br/>(read-write)<br/>(ノイズ抑圧機能：　強 (3.0) ―― 弱(0.0))<br/>(default: 1.0)                                           |
| HPFONOFF          | [0..3]          | マイク入力ハイ・パス・フィルター設定.<br/>(read-write)<br/>0 = OFF<br/>1 = ON --  70 Hz cut-off (default)<br/>2 = ON -- 125 Hz cut-off<br/>3 = ON -- 180 Hz cut-off |
| KEYWORDDETECT     | [0,1]           | キーワード検出状態.<br/>(read-only)<br/>0 = 未検出<br/>1 = 検出                                              |
| MIC_ATTEN         | [-100 .. 0]     | AEC Turningで使用:  MIC音量減衰.<br/>(read-write)<br/>(default: 0 dB)                                     |
| MIN_NN            | [0.0 .. 1.0]    | 非定常ノイズ抑圧機能ゲイン・フロア.<br/>(read-write)<br/>[−∞ .. 0] dB を変換<br/>(default: −10 dB ≈ 20log10(0.3))                              |
| MIN_NS            | [0.0 .. 1.0]    | 定常ノイズ抑圧機能ゲイン・フロア.<br/>(read-write)<br/>[−∞ .. 0] dB を変換<br/>(default: −16 dB ≈ 20log10(0.15))                                 |
| NONSTATNOISEONOFF | [0,1]           | 非定常ノイズ抑圧機能 ON/OFF.<br/>(read-write)<br/>0 = OFF<br/>1 = ON (default)                                                                    |
| SOFTRESET         | [0,1]           | ソフト・リセット実行.<br/>(write-only) <br/> （設定値に関係なくソフト・リセット実施）                                                   |
| SR_GAMMA_VAD      | [0.0 .. 1000.0] | 音声アクティビティ検出閾値.<br/>(read-write)<br/>[-∞ .. 60] dB を変換<br/>(default: 23.5dB ≈ 20log10(15.0)) |
| STATNOISEONOFF    | [0,1]           | 定常ノイズ抑圧機能 ON/OFF.<br/>(read-write)<br/>0 = OFF<br/>1 = ON (default)                                                                        |
| VERSION           | --              | VERSION番号の表示.<br/>(read-only)|
| VOICEACTIVITY     | [0,1]           | 音声アクティビティ検出（閾値を超えた際に "1" 出力）.<br/>(read-only)<br/>0 = false (未検出) <br/>1 = true (検出)                                  |

### BEAMWIDTH / BEAMANGLE パラメータ補足(イメージ図)

![BEAMWIDTH / BEAMANGLE パラメータ補足(イメージ図)](https://user-images.githubusercontent.com/1274659/53228550-e087d900-36c4-11e9-8d19-dc2f87328e35.png)

## 設定例
### ノイズ圧縮機能を強めに設定する
```
$ ./codama_i2c GAMMA_NS 2.5
$ ./codama_i2c GAMMA_NN 2.5
$ ./codama_i2c MIN_NS 0.1
$ ./codama_i2c MIN_NN 0.1
```
