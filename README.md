# 夕日マリーナ / Sunset Marina

![夕日マリーナ](docs/hero.png)

南カリフォルニア風のマリーナを、テラス席から眺める 3D の夕景です（架空の場所）。
ブラウザで開くだけで動きます。インターネット接続は不要です。

A 3D evening scene of a Southern-California-style marina, seen from a terrace seat (a fictional place).
It runs in your browser — no internet connection required.

| | |
|---|---|
| ![浜とホテル](docs/hotel.png) | ![マリーナ](docs/boats.png) |
| ![夜](docs/night.png) | |

## デモ / Demo

ダウンロードせずに、ブラウザですぐ見られます：**https://hex2bkap.github.io/SunsetMarina/**

- 読み込みに少し時間がかかります。波音は ON にしたときに読み込みます
- スマホでも開けますが、PC での表示を想定しています（スマホでは画質「最軽量」から始まります）

Try it in your browser without downloading: https://hex2bkap.github.io/SunsetMarina/
(The wave sound loads only when you turn it ON. Designed for PCs, but it also opens on phones.)

## ダウンロード / Download

[**Releases**](../../releases/latest) から `SunsetMarina_v1.0.2.zip`（約 38MB）をダウンロードしてください。

1. zip を右クリック →「すべて展開」（zip の中から直接開くと動きません）
2. 展開したフォルダの `SunsetMarina.html` をダブルクリック（Edge / Chrome 推奨）

別ファイル `marina_ambience_wave_120min.mp3`（約 143MB）は、2 時間の波音です。プレーヤーでリピート再生して作業用 BGM などにお使いください。

Download `SunsetMarina_v1.0.2.zip` (about 38 MB) from [Releases](../../releases/latest), extract it, and double-click `SunsetMarina.html` (Edge / Chrome recommended).
`marina_ambience_wave_120min.mp3` (about 143 MB) is a separate 2-hour wave-sound file.

## 操作 / Controls

- 視点：4 つ（既定・夕日に寄る・右：浜とホテル・左：マリーナの近景）
- 時間：スライダーと「はじめ／夕焼け／日没／夜」ボタン（17:22〜19:22）。進む速さの切り替えと一時停止
- ドリンク：テーブルのグラスを なし／カクテル／IPA／アイスコーヒー から選べます（選んだものは次回も覚えます）
- 画質：標準・軽量・最軽量（重いときは軽量・最軽量に）
- 波音：ON/OFF（ブラウザの仕様で、最初のクリックかキー操作のあとに鳴り始めます）。音量はお使いの PC 側で調整してください
- 撮影：今の場面を 1920×1080 / 3840×2160 の PNG で保存（操作パネルは写りません）
- `H` キー：操作パネルを隠す／出す（録画のときに便利です。スマホでは「パネルを隠す」「操作」ボタン）

## 推奨環境 / Requirements

WebGL2 が動く GPU を積んだ PC。GTX 1660 Ti クラスで、標準画質・フル HD で滑らかに動きます。
Microsoft Edge / Google Chrome の最新版。Firefox など他のブラウザは動作未確認です。

スマホ：iPhone 11（Safari）で、デモが動くのを確かめています。長く見ると端末が少し熱くなります。
Phones: the demo has been tested on an iPhone 11 (Safari). It may get warm during long viewing.

## 利用条件 / License

- 夕日マリーナは MIT ライセンスです（v1.0.2 から）。改造・再配布・販売も含めて、自由にお使いください。
- 配布や販売をするときは、[LICENSE](LICENSE) の著作権表示とライセンス文を一緒に入れてください。
- 録画した動画・配信・スクリーンショットも自由に使えます（収益化も可）。こちらはクレジット任意です。
- 改造したら、教えてもらえると見に行きます。
- 現状のまま提供され、動作の保証はありません。
- 場面に登場する名称（看板・店名・船名など）はすべて架空です。
- three.js（MIT ライセンス）を同梱しています。[THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) をご覧ください。

- Sunset Marina is released under the MIT License (from v1.0.2). You are free to use, modify, redistribute and sell it.
- When you distribute or sell it, please include the copyright notice and license text in [LICENSE](LICENSE).
- Recordings, streams and screenshots are free to use as well (monetization allowed). Credit is optional for these.
- If you make your own version, let me know - I'd love to see it.
- Provided "as is", without warranty of any kind.
- All names in the scene (signs, shops, boats) are fictional.
- Includes three.js (MIT License). See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

---

Created by hex2bkap with Claude (Anthropic).
