Voice Changer Trainer and Player Container
---

AIを使ったリアルタイムボイスチェンジャー[MMVC](https://github.com/isletennos/MMVC_Trainer)のトレーニングと実行を簡単にするためのヘルパーDockerコンテナです。
このコンテナを用いることで、以下のことを簡単に行うことができます。

- MMVCのモデルのトレーニング
- MMVCモデルを用いたリアルタイム声質変換（ボイスチェンジャ）
  - リアルタイム話者切り替え
  - CPU/GPU切り替え
  - リアルタイム/ニアリアルタイム声質変換


ボイスチェンジャは、サーバ・クライアント構成で動いています。MMVCのサーバを別のPC上で動かすことで、ゲーム実況など他の不可の高い処理への影響を抑えながら動かすことができます。（MacのChromeからも利用できます！！）
![image](https://user-images.githubusercontent.com/48346627/193464403-ca981f72-6186-4eda-b715-55abdf236b17.png)


# デモ動画
## リアルタイム性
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

# 関連
- [Corpus Voice Recorder](https://github.com/w-okada/voice-recorder)
  - MMVCに特化した学習用音声録音アプリを公開しています。音声データの作成の作成が一番手間のかかる作業ですが、この手間をかなり省くことができると思います。

# 簡易デモ
- [Colab](https://github.com/w-okada/voice-changer/blob/dev/VoiceChangerDemo.ipynb)を用いてデモ版を動かすことができます。
　
# 免責事項
本ソフトウェアの使用または使用不能により生じたいかなる直接損害・間接損害・波及的損害・結果的損害 または特別損害についても、一切責任を負いません。

