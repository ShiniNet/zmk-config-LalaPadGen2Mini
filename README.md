# zmk-config-LalaPadGen2Mini

**LaLaPadGen2Mini** 向けの ZMK ファームウェア設定リポジトリです（DYA Studio / ZMK Studio 対応）。

## ハードウェア構成

* **MCU**: Seeed Studio XIAO nRF52840 Plus (`xiao_ble//zmk`)
* **キーマトリクス**: 左右分割 6 列 × 5 行（通常キー 44 キー + 5way スイッチ左右各 5 入力 + 仮想トラックパッドキー 16 入力 = 計 70 ポジション）
* **ロータリーエンコーダ**: 左右各 1 基（`PEC052-101F-N0012`、`D14=P0.09` / `D16=P0.31`）
* **トラックパッド**: Azoteq IQS9151（9 Rx × 13 Tx 独自マッピング、I2C `0x56`、`IRQ=D6`）
  * `ShiniNet/zmk-driver-iqs9151` の `feat/gen2mini-support` ブランチで DTS からの `total-rxs` / `total-txs` / `rx-tx-mapping` 指定に対応しています。
* **ステータス LED / 充電 LED**: ユーザー RGB LED（`D17=P1.03`, `D18=P1.05`, `D19=P1.07`）、充電 LED（`D15=P0.10`）

## バッテリー設定に関する注意（CR2450 / LiPo 3.7V）

* 本構成では **ロータリーエンコーダ（`ENC_B` = `D16` / `P0.31`）を優先** するため、XIAO 標準の分圧バッテリー計測ノード `&vbatt`（`P0.31` / `AIN7` 使用）を無効化し、`zmk-feature-non-lipo-battery-management` により外部ピン不要の内部 `VDD`（`&adc 8`）でバッテリー電圧を測定しています。
* **CR2450（公称 3.0V）標準設定**（`config/lalapadgen2mini.conf`）:
  * `CONFIG_ZMK_NON_LIPO_MIN_MV=2000`（0%）
  * `CONFIG_ZMK_NON_LIPO_MAX_MV=3000`（100%）
  * `CONFIG_ZMK_NON_LIPO_LOW_MV=1900`（低電圧シャットダウンしきい値）
* **LiPo 3.7V バッテリーへ換装する場合（パワーユーザー向け）**:
  * ハードウェア上で CR2450 ホルダーから LiPo コネクタへ換装した場合は、`config/lalapadgen2mini.conf` の電圧範囲設定を LiPo 向けに変更してください。
  * なお、エンコーダを使用せず XIAO 標準の分圧 ADC（`P0.31`）で LiPo 電圧（4.2V〜3.4V）を直接測定したい場合は、`lalapadgen2mini.dtsi` の `&vbatt` を有効化し、エンコーダ定義および `CONFIG_ZMK_NON_LIPO_BATTERY_MANAGEMENT` を無効化してください。

## ビルド対象（`build.yaml`）

デフォルトは **Right Central + Left Peripheral** です。

* `lalapadgen2mini_right_central` + `rgbled_adapter` (`studio-rpc-usb-uart`)
* `lalapadgen2mini_left_peripheral` + `rgbled_adapter` (`web-installer-usb-cdc`)
* `settings_reset`
