# Zavira GUI

[繁體中文](README.zh-TW.md) · [English](README.md) · 日本語

Zavira GUI は、組み込みシステム向けの LVGL ベースのデスクトップです。青紫の風車と風の帯が動く起動画面、Zavira Launcher、独立した LVGL アプリケーションを提供します。

## ソース構成

| パス | 内容 |
| --- | --- |
| [`zapps/desktop.c`](zapps/desktop.c) | 起動アニメーション、デスクトップ、アプリランチャー |
| [`zapps/lvgl_demo.c`](zapps/lvgl_demo.c) | カラーパレットとアニメーション付きプログレスバーのデモ |
| [`zapps/lvgl_benchmark.c`](zapps/lvgl_benchmark.c) | 24 個の三角形を動かす 10 秒間のベンチマーク |
| [`include/rpiduino/zapp.h`](include/rpiduino/zapp.h) | ZAPP とホストが共有する C インターフェース |

各 ZAPP は、描画や画面遷移にホストが提供するインターフェースを使います。ホストは LVGL、ディスプレイドライバー、GUI スレッド、入力経路、モジュールの読み込みを管理します。Arduino と XDOS 用のアダプターは計画段階です。

## Raspberry Pi 4B での実機測定

Zephyr 4.5.0 で実行したベンチマークでは、10.018 秒間に LVGL の再描画が 300 回完了しました。測定値は **29.95 回/秒**です。この数値は、テスト時の GUI スケジューリングとディスプレイ構成で 24 個の三角形を描画したときの再描画頻度です。HDMI のリフレッシュレートとは別の指標です。

Zephyr ホスト、UART 経由のマウス・キーボード入力、UART コマンド、TFTP 配信用ツールは [Pi 4B 統合ブランチ](https://github.com/hypersolver/Zephry-for-Raspberry-Pi/tree/rpiduino/zavira-gui/docs/rpiduino/zavira-pi4)にあります。実機で検証済みの[ベンチマーク起動パッケージ](https://github.com/hypersolver/Zephry-for-Raspberry-Pi/releases/tag/rpiduino-v4.5.0-pi4-zavira-benchmark)には 3 つの ZAPP が含まれています。
