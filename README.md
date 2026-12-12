# LiTime BMS Japan

**Home Assistant 向け日本語版 · v1.0.1（開発中）**  
Bluetooth Low Energy（BLE）で LiTime バッテリーの管理システム（BMS）に接続し、残量、電力、温度などを日本語で確認できる非公式のカスタム統合です。

> **動作確認の状況**  
> 日本語版は実機での検証前です。日本向け 12V 320Ah Mini（4,096 Wh）でのデータ取得と充放電の操作は未確認です。太陽光の余剰電力に合わせた自動充電は今後の開発項目です。

## 確認できる項目

機種や BMS の仕様により、取得できる項目は異なります。

| 項目 | 主な表示内容 |
| --- | --- |
| 残量と容量 | バッテリー残量（SOC）、残容量、満充電容量、健全度（SOH） |
| 充放電 | 総電圧、電流、電力、充電中・放電中の状態 |
| セル | 各セルの電圧（最大16セル）、最高・最低電圧、セル間電圧差、バランス調整の状態 |
| 温度と保護 | セル温度、MOSFET温度、保護機能の作動状況、故障状態 |
| 使用履歴 | 放電サイクル数、累積放電量 |

**「充電許可」と「充電中」の違い**  
「充電許可」は BMS が充電を受け入れる設定です。オンでも充電器から電力が供給されているとは限りません。実際の充電は「充電中」と電流・電力の値で確認してください。放電も同様です。

この統合には、外付けの AC 充電器やインバーターの電源を直接操作する機能はありません。

## インストール前の確認

- Home Assistant 2024.2.0 以降が設定上の最低要件です。
- Home Assistant で [Bluetooth 統合](https://www.home-assistant.io/integrations/bluetooth/)を有効にし、接続可能な Bluetooth アダプターまたはアクティブ接続に対応した [ESPHome Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/) を用意してください。
- 現在の自動検出条件は、Bluetooth 名が `LT-` で始まる接続可能な機器です。

> **元の LiTime BMS BLE を使用中の方へ**  
> 日本語版と元の統合は、内部識別子と保存先（`custom_components/litime_bms_ble`）が共通です。両方を同時にインストールするとファイルが競合します。切り替える場合は事前にバックアップを取り、元の統合を残したまま上書きしないでください。

## Marketplace からの新規導入

1. Marketplace の右上にある「⋮」から「カスタムリポジトリ」を開きます。
2. 下記の URL を入力し、種類を「統合（Integration）」にして追加します。

   ```text
   https://github.com/luvluvpucchin/litime-bms-japan
   ```

3. 「LiTime BMS Japan」を検索し、リポジトリの所有者が `luvluvpucchin` であることを確認してダウンロードします。
4. Home Assistant を再起動し、「設定」→「デバイスとサービス」を開きます。
5. 自動検出された機器を選択します。表示されない場合は「統合を追加」から「LiTime BMS Japan」を検索してください。設定画面の一部には元の名称「LiTime BMS BLE」が表示される場合があります。

## 接続後のチェック

まずはスイッチを操作せず、純正アプリで記録した残量・総電圧・温度と照合します。次に、電流や電力が実際の使用状況に応じて更新されることを確認します。

| 症状 | 確認すること |
| --- | --- |
| 機器が見つからない | Bluetooth 名と受信範囲を確認し、純正アプリとの接続を一度切ります。 |
| 機器は見つかるが値が出ない | Bluetooth 接続の状態と Home Assistant のログを確認します。プロキシ使用時はアクティブ接続の設定も確認します。 |
| 一部の項目だけ値が出ない | 機種のセル数と純正アプリで取得できる項目を確認します。取得できない値はゼロとして扱わないでください。 |

## 今後の開発予定

- 日本向け 12V 320Ah Mini での接続、データ更新、切断後の再接続を検証
- 充放電の許可設定と実際の動作を照合
- 余剰電力と残量を条件にした充電管理、通信異常時の通知、音声アナウンスの作例を追加

## 更新履歴

| バージョン | 変更内容 |
| --- | --- |
| 1.0.1 | 日本語翻訳を追加し、統合名と Marketplace の表示名を LiTime BMS Japan に変更 |
| 1.0.0 | ベースとなった LiTime BMS BLE のバージョン |

## 原作者とライセンス

本プロジェクトは [rubenmuehlhans 氏の LiTime BMS BLE](https://github.com/rubenmuehlhans/litime-ble-hacs) から派生しました。原作者による [BLE 通信仕様](https://github.com/rubenmuehlhans/litime-ble-hacs#ble-protocol) と [ライセンス表記（MIT）](https://github.com/rubenmuehlhans/litime-ble-hacs#license) は元のリポジトリで確認できます。

日本語化・管理担当は [@luvluvpucchin](https://github.com/luvluvpucchin) です。
