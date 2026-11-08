Welcome to the PUYA_orgel_FireDPT wiki!

> 💡 **Circuit Schematic Version Notice**
> 本ページは、オリジナル開発元（名張市つつじが丘おもちゃ病院様）の更新に基づき、**「SPIフラッシュのISP書き込み」対応する最新の 8ピンデバイスと共通のピン割り当て・回路図**を掲載しています。
> 
> ※2026年10月24日以前の初期回路（旧プロトタイプ基板など）の情報は、こちらの [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_FireDPT/wiki/v1.0.0_Proto) ページをご参照ください。
> 
> *Please refer to the [v1.0.0_Proto](https://github.com/ToyDr-W/PUYA_orgel_FireDPT/wiki/v1.0.0_Proto) page for early circuit designs and legacy prototype boards used prior to October 24, 2026.
>


# 🧸 PY32F002Aマイコン搭載 電子オルゴール基板 (PUYA_orgel_FireDPT)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **PY32F002A** を使用し、緊急車両のサイレン効果音の再現で「おもちゃ修理への応用を目指した」電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、技術研修や臨床現場で活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

---

## 🛠 プロジェクトの概要と特徴
手ころがしで遊ぶ消防車・救急車やパトカーなどの緊急車両のおもちゃ、基板上のCOB故障に備えてサイレン効果音の再現を目指し、外部メモリ不要なマイコン換装による治療選択肢を準備しています。

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」

---

## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **FireDPT_F002A_8** : 8ピン `PY32F002A`を採用、緊急車両のサイレン効果音を、電子オルゴールで再現する。
- **楽しく遊べる設計**：タクトSW、2個のLED点滅をサポート。加えて、CVDタッチセンスも簡単に選択実装が可能。
- **省エネ・省コスト**：電力消費効率に優れた `BTL=3`出力で電池２本での運用に好適、狭小なおもちゃケースに収まる省スペース設計。

---

> [!NOTE]
> ### 📥 最新データのダウンロードについて（v1.2.0正式リリースまで）
> 現在は評価版として位置付け、バグ修正等の最終調整中のため、正式な「Release」での公開は行っていません。2週間ほど様子を見て、安定後に **v1.2.0（安定版）** としてリリース予定です。
> 
> 最新の回路図やプログラム一式をお使いになりたい方は、お手数ですが一度リポジトリ（トップページ）の **[Code（コード）] タブ** に戻り、緑色の **[Code] ボタン ➔ [Download ZIP]** から最新データをダウンロードしてご利用ください。
>
> ---
>
> ### 📥 Downloading the Latest Data (Prior to v1.2.0 Official Release)
> This project is currently undergoing final adjustments. We plan to officially release **v1.2.0 (Stable version)** in about two weeks.
> 
> To use the latest circuits and source code now, please go back to the (Repository Top) **[Code] tab**, and click the green **[Code] button ➔ [Download ZIP]** to download the latest files directly.

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_261018** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意
| ├── **orgel_SW_F002A_16_FireDPT/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `txt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| └── **voice_xxxx/** | 音源データの作成元用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| **apl_xxxx.c** | プロジェクト共通のアプリ機能ソースコード | アプリ機能別の処理ロジック |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **dev_xxxx.c** | 共通化のためのデバイス設定ソースコード | デバイス別の処理ロジック |
| **effect_XXXX.asm** | 内蔵効果音のソースコード | `effect_BLINKER.asm`、`effect_KANE.asm` など |
| **enve_XXXX.asm** | オルゴール曲の減衰波形データ | `enve_EXP.asm`、`enve_TREMOLO.asm`、`enve_VIB.asm` など |
| **func_xxxx.c** | プロジェクト共通の操作処理ソースコード | 操作別の処理ロジック |
| **onpu_XXXX.asm** | オルゴール曲の音符データ群 | `onpu_ANPANMAN.asm` 〜 `onpu_FURUSATO.asm` など多数の楽曲データ |
| **orgel.?** | オルゴールエンジン部 | `orgel.h`、`orgel.inc`、`orgel.c` |
| **pitch_XXXX.asm** | ピッチ制御のソースコード | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **song_XXXX.asm** | オルゴール曲の設定ファイル群 | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |

---

## 📊 回路図・基板レイアウト・プロトタイプ

### ⚙ 回路図 (Circuit Schematic)
<p align="center">
<img width="60%" alt="orgel_FireDPT_F002A_8" src="https://github.com/user-attachments/assets/300119dc-ea66-4198-84b7-e169788ad8be" />
  <br>
  <em>▲ orgel_FireDPT_F002A_8_BTL 回路図</em>
  <br>
  <br>
</p>


### 🗺 基板レイアウト (PCB Layout)

<p align="center">
<!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
<img width="60%" alt="orgel_F002A_8_BTL (1)" src="https://github.com/user-attachments/assets/29daabcc-8c63-4b0f-9301-9767e27a8333" />
  <br>
  <em>▲ 基板レイアウト例（上 EasyEDA画面 / 下 3Dイメージ）</em>
  <br>
  <br>
<img width="60%" alt="orgel_F002A_8_BTL (2)" src="https://github.com/user-attachments/assets/76160341-ee72-4e91-8201-4d8adf0235f3" />
  <br>
  <em>▲ 基板レイアウト裏面（ メッシュGND仕様 ）</em>
  <br>
  <br>
</p>

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/10/25**: v1.0.4 新版の回路図・基板レイアウト例を追加更新 評価版として公開、作業中案内を削除
- **2026/10/24**: v1.0.3 `orgel1_4_261018/orgel_FireDPT_F002A_8/main.c及びcnf.bat`を改修 ピン割り当て変更
- **2026/10/24**: v1.0.2 `orgel1_4_261018/apl_SW_FireDPT`を新版用に改修 IMA-ADPCMに対応
- **2026/10/24**: v1.0.1 作業中告知、作業用フォルダ `orgel1_4_261018/`を追加、wiki/Homeのフォルダ構成を修正
- **2026/10/24**: v1.0.0 （GitHub開始時、安定版） 2026/10/11 ＰＵＹＡ電子オルゴールで鳴り物おもちゃ修理

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [ＰＵＹＡ電子オルゴールVer1_4（効果音発声） ↗](https://tutujith.blog.fc2.com/blog-entry-987.html)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / EasyEDA STD / JLCPCB
- **EasyEDA チュートリアル**: [ 日本語での導入チュートリアル ↗ ](https://youtu.be/f1jv_B2dU3c?si=TX5pJxuUM355UPdr)
