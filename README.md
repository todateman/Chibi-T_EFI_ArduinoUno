# Chibi-T EFI RMC-RA4M1 Shield

エコマイレッジチャレンジ参戦車両用の自作 ECU シールド基板の KiCad プロジェクトです。  
ArduinoUnoR4 Minima ないし RMC-RA4M1(rev.2.0)に重ねて使い、クランク角・カム角・車速・スイッチの入力と、燃料噴射・点火・スタータの出力、センサのアナログ入力をまとめます。

- 現在の版: **Rev 2.06**(2026-11-30)
- 回路図: [Chibi-T_EFI_RMC-RA4M1_Shield_2.06.pdf](Chibi-T_EFI_RMC-RA4M1_Shield_2.06.pdf)
- 基板: 2 層、約 68.7 × 53.5 mm
- KiCad: 10.0 で編集(以前のバージョンでは開けません)

> **Rev 2.06 は 2026-12-20 に JLCPCB へ発注しました。実機では未確認です。** 電圧などの値は計算値です。  
> **Rev 2.05 以前の基板では、D4 を出力にしないでください。** 74HC14 の出力(U1-10)と衝突します。  
> リポジトリ名は ArduinoUno ですが、現在の基板は ArduinoUnoR4 Minima / RMC-RA4M1 両対応です。  
> Arduino Uno 用の最終版(Rev 2.00)はタグ [`ArduinoUno-Shield-2.00`](https://github.com/todateman/Chibi-T_EFI_ArduinoUno/tree/ArduinoUno-Shield-2.00) にあります。

## 関連リポジトリ

| リポジトリ | 内容 |
| --- | --- |
| [UNOR4_Chibi-T_EFI](https://github.com/todateman/UNOR4_Chibi-T_EFI) | ECU のファームウェア |
| [Chibi-T_MotorDriver_PCB](https://github.com/todateman/Chibi-T_MotorDriver_PCB) | インジェクタ・イグナイター・スタータの駆動基板 |
| [XIAO_PulseCreate](https://github.com/todateman/XIAO_PulseCreate) / [XIAO_PulseCreate_PCB](https://github.com/todateman/XIAO_PulseCreate_PCB) | 燃料ポンプ(ダイヤフラム)の加減圧制御バルブの駆動(ファームウェア / 基板) |
| [ArduinoNano_Chibi-T_EFI_Emulator](https://github.com/todateman/ArduinoNano_Chibi-T_EFI_Emulator) | MA735 エンコーダ(A / Z)・カム(G)・スイッチの信号を模擬する、ECU の動作確認用エミュレータ |
| [Chibi-T_Furoshiki_Logger](https://github.com/todateman/Chibi-T_Furoshiki_Logger) | ドライバー用メーター 兼 データロガー |

## 構成

```mermaid
flowchart LR
    SW["スイッチ・センサ<br>J12〜J15"] --> HC["RC フィルタ<br>U1 74HC14(反転)"] --> MCU["RMC-RA4M1"]
    ENC["エンコーダ J17<br>SPI J19(3.3V)"] <--> LS["U3 TXS0108E<br>3.3V ⇔ 5V"] <--> MCU
    AD["アナログ入力<br>J20 / J21"] --> RC["断線検出<br>RC フィルタ"] --> MCU
    MCU --> FET["Q3〜Q6<br>P-ch MOSFET"] --> OUT["INJ / IGN / STR / RESET<br>J4 / J1 / J5 / J2"]
    MCU --> INV["U1 74HC14(反転)<br>R32 470Ω"] --> REFILL["再充填要求 J16<br>(XIAO_PulseCreate_PCB)"]
    MCU <--> UART["Q7・Q8<br>レベル変換"] <--> LOG["シリアル J6"]
    PWR["J11 電源入力"] --> PS["F1 → D15 → U4<br>5V DC-DC"] --> MCU
```

## コネクタ

ピン番号は回路図の番号です(1 番が四角いパッド)。J20 と J21 のように形が同じコネクタがあるので、**挿し間違いに注意**してください。

### 電源・リセット

| コネクタ | 種類 | 1 | 2 | 内容 |
| --- | --- | --- | --- | --- |
| J11 | XT30UPB-M | GND | + | 電源入力 8〜28V(U4 の入力は 6.5V 以上。28V を超えるには 22µF/50V の入力コンデンサが必要で、この基板にはない。Rev 2.05 以前の基板の表示「7~36V」は誤り)。F1(JK250-600U、リセッタブルヒューズ)、D15(SS54、逆接続保護)、U4(M78AR05-1、5V DC-DC)の順に通る |
| J18 | JST EH 2P | GND | RESET | 外付けリセットスイッチ。基板上の SW1 と並列 |

5V は RMC-RA4M1 の **5V ピン(J7-5)へ直接供給**します。VIN ピンは使いません。

### 出力(JST EH 3P)

| コネクタ | 信号 | マイコンのピン | 1 | 2 | 3 |
| --- | --- | --- | --- | --- | --- |
| J4 | INJ(燃料噴射) | A0 | +5V | 出力 | GND |
| J1 | IGN(点火) | A1 | +5V | 出力 | GND |
| J5 | STR(スタータ) | A2 | +5V | 出力 | GND |
| J2 | RESET(リセットランプ) | A3 | +5V | 出力 | GND |

- P-ch MOSFET(DMP2165UW-7)によるハイサイド出力。**マイコンのピンが LOW のとき、出力が +5V(ON)** になり、緑の LED が点灯する
- 出力と GND の間に還流ダイオード(D1・D2・D5・D6)がある

### デジタル入力(JST EH 3P)

| コネクタ | 信号 | マイコンのピン | 1 | 2 | 3 |
| --- | --- | --- | --- | --- | --- |
| J12 | KILL-SW(キルスイッチ) | D7 | +5V | 入力 | GND |
| J13 | START(スタートスイッチ) | D6 | +5V | 入力 | GND |
| J14 | G(カム角) | D5 | +5V | 入力 | GND |
| J15 | WH(車速) | D3 | +5V | 入力 | GND |

- 入力は 10kΩ で GND にプルダウンし、1kΩ + 0.1µF の RC と 74HC14(シュミットトリガ)を通す
- **入力が 5V のとき、マイコンのピンは LOW**(反転)になり、赤の LED が点灯する

### 燃料ポンプの再充填要求(JST EH 3P)

| コネクタ | 信号 | マイコンのピン | 1 | 2 | 3 |
| --- | --- | --- | --- | --- | --- |
| J16 | REFILL(再充填要求) | D4 | +5V(つながない) | 出力 | GND |

- 接続先は [XIAO_PulseCreate_PCB](https://github.com/todateman/XIAO_PulseCreate_PCB) Rev 1.04 以降の J6。目的と動作は [UNOR4_Chibi-T_EFI#21](https://github.com/todateman/UNOR4_Chibi-T_EFI/issues/21) / [XIAO_PulseCreate#2](https://github.com/todateman/XIAO_PulseCreate/issues/2) を参照
- **マイコンのピンが LOW のとき、出力が 5V(再充填要求)** になり、緑の LED(D13)が点灯する
- D4 は R45(10kΩ)で +5V にプルアップしている。ECU のリセット中・電源 OFF・断線では要求が出ない
- `pinMode(4, OUTPUT)` は、直前の `digitalWrite` にかかわらず D4 を LOW(要求)にすることがある。`pinMode` の直後に `digitalWrite(4, HIGH)` を行う。この間の数 µs の LOW は、両基板の RC で XIAO の入力しきい値(HIGH 2.0V)に届かない
- 出力には 470Ω(R32)+ 0.1µF(C8)が入る。XIAO 側の分圧(2.2kΩ / 3.3kΩ)を通した D7 の電圧は約 2.7V
- **1 番(+5V)には何もつながない**
- **Rev 2.05 以前の J16 は予備入力**で、D4 は 74HC14 の出力につながっている。Rev 2.05 以前の基板で D4 を出力にしないこと

| シールド J16 | XIAO_PulseCreate_PCB J6(JST EH 2P) |
| --- | --- |
| 1(+5V) | つながない |
| 2(REFILL) | 1(REFILL_IN) |
| 3(GND) | 2(GND) |

### クランク角エンコーダ・SPI(JST EH 6P、3.3V [スイッチサイエンスMA735搭載デジタル磁気角度センサモジュール（ABZ/PWM出力付き）](https://www.switch-science.com/products/9826))

| コネクタ | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| J17 エンコーダ(NE) | NC | B(D8) | Z(D9) | A(D2) | +3.3V | GND |
| J19 SPI | CLK(D13) | SO(D12) | CS(D10) | SI(D11) | +3.3V | GND |

U3(TXS0108E)で 3.3V と 5V を変換します。**J17・J19 に 5V の信号をつながないでください。**

### シリアル(JST EH 4P [Chibi-T_Furoshiki_Logger](https://github.com/todateman/Chibi-T_Furoshiki_Logger)用)

| コネクタ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| J6 | TX(ECU から出力、D1) | RX(ECU へ入力、D0) | VBUS | GND |

BSS138 で 5V と VBUS の電圧を変換します。VBUS には**接続先の信号電圧を外から供給**します。

### アナログ入力(JST EH 3P)

| コネクタ | 信号 | マイコンのピン | 1 | 2 | 3 | 断線検出 |
| --- | --- | --- | --- | --- | --- | --- |
| J20 | A/F センサ(ADC2) | A5(P100) | +5V | 入力 | GND | R33 100kΩ プルダウン |
| J21 | V_MON(ADC1) | A4(P101) | +5V | 入力 | GND | R47 100kΩ プルアップ |

- どちらも 10kΩ + 4.7µF の RC フィルタを通す
- **1 番(+5V)には、センサ・MotorDriver のどちらの場合も何もつながない**
- 保護用のクランプダイオードはない。5V を超える電圧を入れないこと
- A4 は SDA、A5 は SCL と兼用のため、I2C(`Wire`)は使えない
- ファームウェアの対応状況は [#25(A/F センサ)](https://github.com/todateman/UNOR4_Chibi-T_EFI/issues/25) と [#28(V_MON)](https://github.com/todateman/UNOR4_Chibi-T_EFI/issues/28) を参照

#### J20: A/F センサ(AEM 30-0300 互換)

| AEM 側 | J20 |
| --- | --- |
| 白(Analog+) | 2 |
| 茶(Analog−) | 3 |

- λ = 0.1621 × V + 0.4990。有効範囲は 0.5〜4.5V で、0.5V 未満は範囲外または未接続、4.5V 超はセンサエラー
- フィルタの遮断周波数は約 3.4Hz

#### J21: V_MON(DC12V の電圧監視)

| MotorDriver | J21 |
| --- | --- |
| J3-4(V_MON) | 2 |
| J3-5(GND) | 3 |

- MotorDriver 側の分圧(33kΩ / 10kΩ)とプルアップを合わせた換算式: **V12 = 4.63 × V_ADC − 1.65**(ADC の基準は 5V)
- フィルタの遮断周波数は約 2Hz(分圧の出力抵抗を含む)
- 抵抗の公差 ±1% で、12V の読みは最大 約±0.2V ずれる。5V 電源の誤差も同じ割合で加わる

| 状態 | A4 の電圧 |
| --- | --- |
| 12V | 2.95V |
| 16.8V | 3.99V |
| DC12V OFF(配線は正常) | 0.36V |
| V_MON が GND に短絡 | 約 0V |
| 断線 | 約 5V(4.5V 超で断線と判定。12V の状態から約 0.7 秒) |

## MotorDriver 基板との接続

| シールド | MotorDriver |
| --- | --- |
| J4-2(INJ) | J3-1: INJ_TRG |
| J1-2(IGN) | J3-2: IGN_TRG |
| J5-2(STR) | J3-3: STR_TRG |
| J21-2(V_MON) | J3-4: V_MON |
| J21-3(GND) | J3-5: GND |
| J11-2(+) | J7-1: +12V(ECU への給電) |
| J11-1(GND) | J7-2: GND(ECU への給電) |

ECU への給電は J11 から行います(MotorDriver の J7 を J11 につなぎます)。  
INJ / IGN / STR の出力は、マイコンのピンが LOW のとき 5V になり、MotorDriver の対応するチャンネルが ON になります。

## マイコンのピン割り当て

| ピン | 用途 | コネクタ |
| --- | --- | --- |
| D0 / D1 | シリアル RX / TX | J6 |
| D2 / D8 / D9 | エンコーダ A / B / Z | J17 |
| D3 | WH(車速) | J15 |
| D4 | 燃料ポンプの再充填要求(出力、LOW で要求) | J16 |
| D5 | G(カム角) | J14 |
| D6 | START | J13 |
| D7 | KILL-SW | J12 |
| D10 / D11 / D12 / D13 | SPI CS / SI / SO / CLK | J19 |
| A0 / A1 / A2 / A3 | INJ / IGN / STR / RESET | J4 / J1 / J5 / J2 |
| A4 | V_MON(SDA 端子 J9-2 から接続) | J21 |
| A5 | A/F センサ(J8-6 から接続) | J20 |

## 製造

[production/](production/) に JLCPCB 用のデータがあります。[Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit) で出力しています。

| ファイル | 内容 |
| --- | --- |
| [Chibi-T_EFI_RMC-RA4M1_Shield_2.06.zip](production/Chibi-T_EFI_RMC-RA4M1_Shield_2.06.zip) | ガーバー・ドリル |
| [bom.csv](production/bom.csv) | 部品表(LCSC 品番) |
| [positions.csv](production/positions.csv) | 部品の位置 |
| [designators.csv](production/designators.csv) / [netlist.ipc](production/netlist.ipc) | リファレンス一覧 / IPC ネットリスト |

- **BOM に含まれない部品(別途用意して実装)**: U4(M78AR05-1、5V DC-DC)、J7〜J10(RMC-RA4M1 との接続用 2.54mm ピンソケット。1×8 / 1×6 / 1×10 / 1×8)
- 回路図の J22・J23・J24 はハーネス側の表記で、基板にはない
- 発注時は、JLCPCB のプレビューで部品の向きを確認すること

## 改版履歴

| Rev | 日付 | 内容 |
| --- | --- | --- |
| 2.06 | 2026-11-30 | J16(D4)を予備入力から燃料ポンプの再充填要求の出力に変更(R32 を 470Ω に変更、R45 を D4 のプルアップに変更、R43 を削除、D13 を緑に変更)。電源入力の表示を 7~36V から 8~28V に訂正し、銅箔と基板端の間隔を 0.3mm 以上に変更(2026-12-20)。Q3〜Q6 を在庫切れの DMP32D4SW-7 からピン互換の DMP2165UW-7(C388477)に変更し、シンボルとフットプリントは `DMP32D4SW-7/` を流用(2026-12-20)。2026-12-20 に JLCPCB へ発注([UNOR4_Chibi-T_EFI#21](https://github.com/todateman/UNOR4_Chibi-T_EFI/issues/21)) |
| 2.05 | 2026-11-30 | V_MON 監視回路(R47・R48・C17)を追加し、J21 を JST EH 3P に変更。シルクの A4 / A5 を訂正。未発注([#2](https://github.com/todateman/Chibi-T_EFI_ArduinoUno/issues/2)) |
| 2.04 | 2026-11-20 | A/F センサ用の回路(R33・R34・C16)を追加。未発注 |
| 2.03 | 2025-02-23 | DC-DC を U4 のモジュールに変更し、SPI・ADC 用コネクタを追加。ADC の端子を修正 |
| 2.00〜2.02 | 2024-12-31〜2025-01-13 | RMC-RA4M1 用に設計を変更。エンコーダ信号のレベル変換を追加し、VIN への 5V 供給を削除 |
| 2.00(Arduino Uno 用) | 2024-12-31 | Arduino Uno 用の最終版(タグ `ArduinoUno-Shield-2.00`) |

Rev 2.03・2.04 の J21(ピンヘッダ、実装対象外)は ADC1 に直結していて、フィルタも断線検出もありません。この 2 版のシルクの J21「A5」は A4、J20「A6」は A5 の誤記です(Rev 2.05 で訂正)。

## ファイル構成

```txt
Chibi-T_EFI_ArduinoUno/
├── Chibi-T_EFI_ArduinoUno.kicad_pro / .kicad_sch / .kicad_pcb   KiCad プロジェクト
├── Chibi-T_EFI_RMC-RA4M1_Shield_2.06.pdf                        回路図
├── production/                                                  製造データ
├── SS54/ , M78AR05-0.5/ , DMP32D4SW-7/ , logos.pretty/          使用中の部品・ロゴのライブラリ
├── BD9E301EFJ-LBE2/ , XAL4030-472MEC/ , WAFER-HY2.0-4PWZ/ ,
│   Connector_Card.pretty/ , Arduino_MountingHole.pretty/        現在の基板では未使用のライブラリ
└── Chibi-T_EFI_ArduinoUno.csv / .xml                            初期の版の部品表・ネットリスト(現在の基板とは異なる)
```
