Voice Changer Trainer and Player Container
---

AIを使ったリアルタイムボイスチェンジャー[MMVC](https://github.com/isletennos/MMVC_Trainer)のトレーニングと実行を簡単にするためのヘルパーDockerコンテナです。
このコンテナを用いることで、以下のことを簡単に行うことができます。

- MMVCのモデルのトレーニング
- MMVCモデルを用いたリアルタイム声質変換（ボイスチェンジャ）
  - リアルタイム話者切り替え
  - CPU/GPU切り替え
  - リアルタイム/ニアリアルタイム声質変換


このコンテナのボイスチェンジャは、サーバ・クライアント構成で動きます。MMVCのサーバを別のPC上で動かすことで、ゲーム実況など他の負荷の高い処理への影響を抑えながら動かすことができます。（MacのChromeからも利用できます！！）
![image](https://user-images.githubusercontent.com/48346627/193464403-ca981f72-6186-4eda-b715-55abdf236b17.png)


# デモ動画
## リアルタイム性

GPUを使用すると100msec強の遅延で変換することが可能です。

https://user-images.githubusercontent.com/48346627/199807082-9d2ca75b-3a05-463d-b32e-14e663603626.mp4



### CPUとGPUの比較(古いバージョン)
https://user-images.githubusercontent.com/48346627/186905156-79eca29d-95e6-4001-9df7-3d75d303f0c4.mp4



## Google Colabでの実行
https://twitter.com/DannadoriYellow/status/1564897136999022592

# 文書の構成
本Wikiには次のページ構成となっています。
- 010_共通
  - 本コンテナ使用のための共通的な事項を記載
- 020_トレーニング
  - 学習時の操作に関する事項を記載
- 030_ボイスチェンジャ
  - ボイスチェンジャを使用する際の操作に関する事項を記載
- 100_アドバンストな内容
  - 技術的なチャレンジなどを記載
- 200_開発
  - コンテナのビルド方法などを記載
- 500_レコーダー
  - トレーニング用のレコーダーアプリについて記載
- 900_FAQ
  - よくある質問

# 簡易デモ
Colabを用いてデモ版を動かすことができます。
- [簡単バージョン](https://github.com/w-okada/voice-changer/blob/master/VoiceChangerDemo_Simple.ipynb): 事前設定なしでColabから実行できます。 
- [詳細バージョン](https://github.com/w-okada/voice-changer/blob/master/VoiceChangerDemo.ipynb): Google Driveと連携してモデルを読み込むことができます。

　
# 免責事項
本ソフトウェアの使用または使用不能により生じたいかなる直接損害・間接損害・波及的損害・結果的損害 または特別損害についても、一切責任を負いません。

