Welcome to the PUYA_orgel_FireDPT wiki!

> ⚙️ **Under Construction / 回路図・基板改訂中**
> 
> **本ページは現在、最新版へのアップデート作業中です。**
> 
> 初版リリース `v1.0.0-Proto` にてダウンロードzip(2.7MB)を公開しました。
> ただいま工事中。オリジナル開発元の機能追加に追従するため、ピン割り当ての整理および回路図の修正を行っています。当方での移行作業完了まで、今しばらくお待ちください。
> なおプロトタイプ基板で動作確認済の情報については、[コチラの（旧型）専用wikiページ](https://github.com/ToyDr-W/PUYA_orgel_FireDPT/wiki/v1.0.0_Proto) をご参照ください。
> 
> 


# 🧸 PY32F002Aマイコン搭載 電子オルゴール基板 (PUYA_orgel_FireDPT)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **PY32F002A** を使用し、緊急車両のサイレン効果音の再現で「おもちゃ修理への応用を目指した」電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、技術研修や臨床現場で活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

---

## 🛠 プロジェクトの概要と特徴
手ころがしで遊ぶ消防車・救急車やパトカーなどの緊急車両のおもちゃ、基板上のCOB故障に備えてサイレン効果音の再現を目指し、外部メモリ不要なマイコン換装による治療選択肢を準備しています。

---

## 🛠 仕様・動作パラメーター (技術情報)
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

- **SW_F002A_8_FireDPT** : 8ピン `PY32F002A`を採用、緊急車両のサイレン効果音を、電子オルゴールで再現する。
- **楽しく遊べる設計**：タクトSW、2個のLED点滅をサポート。加えて、CVDタッチセンスも簡単に選択実装選択が可能。
- **省エネ・省コスト**：電力消費効率に優れた `BTL=3`出力で電池２本での運用に好適、狭小なおもちゃケースに収まる省スペース設計。

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_261018** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意
|  |  |  |
| **orgel1_4_251230** | PUYA電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（旧）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意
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
<img width="45%" alt="oregl_F002A_8_FireDPT_BTL" src="https://github.com/user-attachments/assets/cf6de351-ebe0-486c-939a-0696136b1066" />
  <br>
  <em>▲ orgel_SW_F002A_16_FireDPT_BTL 回路図</em>
  <br>
  <br>
<img width="45%" alt="oregl_SW_F002A_8_FireDPT" src="https://github.com/user-attachments/assets/06bbf99d-2b9a-443f-89d2-743dbe4311c0" />
  <br>
  <em>▲ orgel_SW_F002A_16_FireDPT 回路図</em>
  <br>
  <br>
</p>


### 🗺 基板レイアウト (PCB Layout)

<p align="center">
<!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
<img width="45%" alt="orgel_F002A_8_FireDPT_BTL_pb" src="https://github.com/user-attachments/assets/436ab632-0079-46be-ae42-ef5d8e606776" />
  <br>
  <em>▲ 基板レイアウト例 BTL出力（ユニバーサル基板）</em>
  <br>
  <br>
<img width="45%" alt="oregl_F002A_8_FireDPT_pb" src="https://github.com/user-attachments/assets/0393de17-5409-4094-b46d-e6b96391250e" />
  <br>
  <em>▲ 基板レイアウト例 シングル出力（ユニバーサル基板）</em>
  <br>
  <br>
</p>

### 💡 プロトタイプでサイレン効果音の再現を試聴
<p align="center">
<a href="https://youtu.be/-GacraAl8ZE?si=DvYdTlL08Wlu0KR4">
<img width="45%" alt="251226_FireDPT" src="https://github.com/user-attachments/assets/17033138-ca19-4918-947d-abf9f2878fb0" />
  <br>
  <em>▲ ココをクリックして試聴、「糸魚川に春よ来い 2026」動作確認 ↗</em></a>
  <br>
  <br>
<img width="45%" alt="251230_FireDPT_cost" src="https://github.com/user-attachments/assets/7d62af55-f367-4e63-be07-3c55364e4636" />
  <br>
  <em>▲ 仮に、コスト計算してみた（2025年12月）</em></a>
  <br>
  <br>
</p>

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/10/24**: v1.0.3 `orgel1_4_261018/orgel_FireDPT_F002A_8/main.c及びcnf.bat`を改修 ピン割り当て変更
- **2026/10/24**: v1.0.2 `orgel1_4_261018/apl_SW_FireDPT`を新版用に改修 IMA-ADPCMに対応
- **2026/10/24**: v1.0.1 作業中告知、作業用フォルダ `orgel1_4_261018/`を追加、wiki/Homeのフォルダ構成を修正
- **2026/10/24**: v1.0.0 （GitHub開始時、安定版） 2026/3/15 「糸魚川に春よ来い 2026」プロジェクト

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [ＰＵＹＡ電子オルゴールVer1_4（効果音発声） ↗](https://tutujith.blog.fc2.com/blog-entry-987.html)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / Fritzing Version 0.9.4
