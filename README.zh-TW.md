# Zavira GUI

繁體中文 · [English](README.md) · [日本語](README.ja.md)

Zavira GUI 是以 LVGL 打造的嵌入式桌面，提供紫藍色旋轉風車與飄動風帶的開機動畫、Zavira Launcher，以及可獨立載入的 LVGL 應用程式。

## 原始碼結構

| 路徑 | 用途 |
| --- | --- |
| [`zapps/desktop.c`](zapps/desktop.c) | 開機動畫、桌面與應用程式啟動器 |
| [`zapps/lvgl_demo.c`](zapps/lvgl_demo.c) | 展示色塊與動態進度條的 Demo |
| [`zapps/lvgl_benchmark.c`](zapps/lvgl_benchmark.c) | 以 24 個移動三角形執行 10 秒效能測試 |
| [`include/rpiduino/zapp.h`](include/rpiduino/zapp.h) | ZAPP 模組與宿主共用的 C 介面 |

ZAPP 透過宿主提供的介面繪圖與切換畫面。宿主管理 LVGL、顯示驅動程式、GUI 執行緒、輸入管道及模組載入。Arduino 與 XDOS 轉接層目前仍在規劃中。

## Raspberry Pi 4B 實機結果

在 Zephyr 4.5.0 上，測試於 10.018 秒內完成 300 次 LVGL 重繪，平均為 **每秒 29.95 次重繪**。這是測試環境下繪製 24 個移動三角形的重繪頻率。HDMI 更新率是另一項指標。

[Pi 4B 整合分支](https://github.com/hypersolver/Zephry-for-Raspberry-Pi/tree/rpiduino/zavira-gui/docs/rpiduino/zavira-pi4)包含 Zephyr 宿主、COM3 鍵鼠輸入橋接、UART 控制指令及 TFTP 發布工具。[已通過實機驗證的 Benchmark 開機包](https://github.com/hypersolver/Zephry-for-Raspberry-Pi/releases/tag/rpiduino-v4.5.0-pi4-zavira-benchmark)包含上述三個 ZAPP 模組。
