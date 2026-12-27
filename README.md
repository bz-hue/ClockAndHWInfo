# ClockAndHWInfo (Rainmeter Skin)

東京標準時（24H表記）のデジタル時計、天気情報、および各種ハードウェア情報（CPU / GPU / RAM / VRAM / ネットワーク速度 / ドライブ使用状況）をコンパクトに表示する Rainmeter スキンです。

---

## 📌 機能概要 (Feature Overview)

- 🕒 **東京標準時時計**: 24時間表記のデジタル時計、日付、曜日（日本語表記）を表示。ローカル環境のタイムゾーンに依存せず、常に日本時間（JST / UTC+9）を表示します。
- ⛅ **天気モニター**: 現在の天気アイコン・気温・最高/最低気温・湿度を表示（`wttr.in` 経由・APIキー不要・初期設定では30分ごとに更新）。
- 🌐 **ネットワーク速度**: リアルタイムのダウンロード/アップロード転送速度（`↓` `↑`）を表示（自動単位変換：KB/s, MB/s 等）。
- 💻 **CPUモニター**: 全体CPU使用率（%）を表示。
- 🎮 **GPUモニター**: GPU使用率（%）およびGPU温度（°C）を表示。
  - GPU使用率は Windows のパフォーマンスカウンター（`UsageMonitor`）、GPU温度は NVIDIA 製GPU（`nvidia-smi`）から取得します。
- 🐏 **RAMモニター**: 物理メモリの使用率（%）および「使用量 / 全体量」を表示。
- 📼 **VRAMモニター**: グラフィックボード上のビデオメモリ使用率（%）および「使用量 / 全体量」を表示（`nvidia-smi` 経由）。
- 💽 **ドライブモニター**: CドライブおよびDドライブの使用量、全体容量、使用率（%）をバーで表示。

---

## 🛠 導入手順 (Setup Instructions)

### 1. 前提条件の確認
- **Rainmeter**: インストール済みであること。
- **インターネット接続**: 天気情報の取得（`wttr.in`）に必要です。
- **GPU（任意・推奨）**: GPU温度とVRAM表示には NVIDIA 製グラフィックボードとドライバー（`nvidia-smi` コマンドが実行できる環境）が必要です。

### 2. スキンのダウンロードと配置
1. GitHub の **Code → Download ZIP** からZIPをダウンロードし、解凍します（または `git clone` します）。
2. **`Main.ini` と `@Resources` フォルダが直下に入るフォルダ** を、Rainmeter の `Skins` フォルダへ配置します。

正しいフォルダ構成の例：
```text
C:\Users\<ユーザー名>\Documents\Rainmeter\Skins\ClockAndHWInfo\
├── Main.ini
└── @Resources\
    └── Variables.inc
```

> [!NOTE]
> ZIPを解凍した際に `ClockAndHWInfo-main\ClockAndHWInfo-main\Main.ini` のように二重フォルダになっている場合は、内側の `Main.ini` と `@Resources` が入っているフォルダを `Skins\ClockAndHWInfo` として配置すると管理しやすくなります。

### 3. スキンの有効化
1. Rainmeter の管理ツールを開き、**「すべて再読み込み」** をクリックします。
2. 左側リストから `ClockAndHWInfo\Main.ini` を選択し、**「ロード」** をクリックします。

---

## ⛅ 天気の設定 (Weather Configuration)

天気情報は [wttr.in](https://wttr.in/) から取得しており、**APIキーの登録は不要**です。  
地域や更新間隔は `@Resources\Variables.inc` の以下の項目で設定できます。

```ini
; --- Weather Configuration ---
; 空欄の場合はIPアドレスから自動判定されます。地域を指定する場合は都市名（英語）を記入します。
WeatherLocation=
; 更新間隔（秒）。初期値は 1800（30分）
WeatherUpdateRate=1800
```

- **自動判定（初期設定）**: `WeatherLocation=` のまま空欄にすると、接続元のIPアドレスから現在地の天気を取得します。
- **都市を指定する場合**: `WeatherLocation=Tokyo` / `Osaka` / `Sapporo` / `Nagoya` / `Fukuoka` のように英語の都市名を指定します（スペースを含む都市名は `New+York` のように `+` でつないでください）。
- **反映方法**: `@Resources\Variables.inc` を保存後、スキンを右クリックして **「スキンを再読み込み」** を実行すると即座に反映されます。
- **取得できない場合**: 起動直後や `wttr.in` の応答が遅い場合は数秒間空欄になることがあります。しばらく待つか、スキンを再読み込みしてください。

---

## ⚙️ その他のカスタマイズ (Customization)

`@Resources\Variables.inc` を編集することで、対象ドライブや表示色も変更可能です。  
（※Rainmeter の仕様上、値の後ろに `; コメント` を書くインラインコメントは使えないため、コメントは行頭に `;` を書いて別行にしてください。）

```ini
[Variables]
; --- Drive Configuration ---
Drive1=C:
Drive2=D:

; --- Weather Configuration ---
WeatherLocation=
WeatherUpdateRate=1800

; --- Typography ---
FontName=Segoe UI
FontColor=255,255,255,255
FontColorDim=170,170,180,255

; --- Accent Colors ---
ColorAccentCPU=0,229,255,255
ColorAccentGPU=57,255,20,255
ColorAccentRAM=224,64,251,255
ColorAccentVRAM=255,171,0,255
ColorAccentNet=0,191,255,255
ColorAccentDrive1=255,110,64,255
ColorAccentDrive2=0,181,173,255

; --- UI Colors ---
BgColor=0,0,0,180
ColorBarBg=255,255,255,30
```

- **タイムゾーンの変更**: 時計は初期設定で日本時間（`TimeZone=+9`）に固定されています。変更したい場合は `Main.ini` の `[MeasureTime]` / `[MeasureDate]` 内の `TimeZone` を編集してください。
- 編集完了後、Rainmeter でスキンを右クリックし **「スキンを再読み込み」** してください。
