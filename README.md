# ClockAndHWInfo (Rainmeter Skin)

東京標準時（24H表記）のデジタル時計、天気情報、および各種ハードウェア情報（CPU / GPU / RAM / VRAM / ネットワーク速度 / ドライブ使用状況）をコンパクトに表示する Rainmeter スキンです。

![Preview](preview.png)

---

## 📌 機能概要 (Feature Overview)

- 🕒 **東京標準時時計**: 24時間表記のデジタル時計、日付、曜日（日本語表記）を表示。ローカル環境のタイムゾーンに依存せず、常に日本時間（JST/UTC+9）を表示します。
- ⛅ **天気モニター**: 現在の天気アイコン・気温・最高/最低気温・湿度を表示（`wttr.in` 経由で30分ごとに更新）。
- 🌐 **ネットワーク速度**: リアルタイムのダウンロード/アップロード転送速度（`↓` `↑`）を表示（自動単位変換：KB/s, MB/s等）。
- 💻 **CPUモニター**: 全体CPU使用率（%）を表示。
- 🎮 **GPUモニター**: GPU使用率（%）およびGPU温度（°C）を表示。
  - NVIDIA製GPUに対応（`nvidia-smi` コマンドライン経由で取得）。
- 🐏 **RAMモニター**: 物理メモリの使用率（%）および「使用量 / 全体量」を表示。
- 📼 **VRAMモニター**: グラフィックボード上のビデオメモリ使用率（%）および「使用量 / 全体量」を表示（`nvidia-smi` 経由）。
- 💽 **ドライブモニター**: CドライブおよびDドライブの使用量、全体容量、使用率（%）をメーター（バー型）で表示。

---

## 🛠 導入手順 (Setup Instructions)

### 1. 前提条件の確認
- **Rainmeter**: インストール済みであること。
- **GPU**: NVIDIA製グラフィックボード（RTX / GTXシリーズ等）が搭載されており、最新のNVIDIAドライバーがインストールされていること（`nvidia-smi` コマンドが実行できること）。

### 2. スキンの配置
本フォルダ `ClockAndHWInfo` を Rainmeter の Skins フォルダに配置します。
- パス例： `C:\Users\<ユーザー名>\Documents\Rainmeter\Skins\ClockAndHWInfo`

### 3. スキンの有効化
1. Rainmeter の管理ツールを開き、**「すべて再読み込み」** をクリックします。
2. 左側リストから `ClockAndHWInfo\Main.ini` を選択し、**「ロード」** をクリックします。

---

## ⚙️ カスタマイズ (Customization)

`@Resources\Variables.inc` を編集することで、表示色や対象ドライブを変更可能です。

```ini
[Variables]
; --- 対象ドライブ ---
Drive1=C:
Drive2=D:

; --- UI配色 ---
BgColor=0,0,0,180                 ; 背景（ガラスモーフィズムダーク）
ColorAccentCPU=0,229,255,255      ; CPUバー色 (シアン)
ColorAccentGPU=57,255,20,255      ; GPUバー色 (黄緑)
ColorAccentRAM=224,64,251,255     ; RAMバー色 (紫)
ColorAccentVRAM=255,171,0,255     ; VRAMバー色 (オレンジ)
ColorAccentDrive1=255,110,64,255  ; Cドライブ色 (コーラル)
ColorAccentDrive2=0,181,173,255   ; Dドライブ色 (ティール)
```

編集完了後、Rainmeterでスキンを右クリックし**「スキンを再読み込み」**してください。
