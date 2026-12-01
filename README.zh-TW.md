<div align="center">

<img src="docs/assets/logo-animated.svg" alt="Ghost-Pad Logo" width="120" height="120" />

# Ghost-Pad

**[English](README.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)**

**[互動式圖解操作手冊 →](https://huskyhsu.github.io/ghost-pad/?lang=zh-TW)**

高效能 PC 轉 Nintendo Switch 虛擬手把橋接器、即時視覺化儀表板與巨集自動化工作坊。

[![Tauri v2](https://img.shields.io/badge/Tauri-v2-24C8DB?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Rust 2024](https://img.shields.io/badge/Rust-2024-DEA584?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tests](https://img.shields.io/badge/Tests-109%20Passed-brightgreen?style=flat-square)](desktop/README.md)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)

<br />

<img src="docs/assets/screenshots/zh-TW/dashboard.png" alt="Ghost-Pad 視覺化儀表板與即時時序流" width="820" />

</div>

## 專案簡介

**Ghost-Pad** 將電腦轉變為 Nintendo Switch 的控制器核心。整合實體手把、鍵盤、螢幕操作與巨集腳本的輸入，透過 USB 序列埠以 60Hz 串流至 ESP32 開發板，並以 Bluetooth Classic 無線模擬原廠 **Nintendo Switch Pro Controller**。

```mermaid
flowchart LR
    subgraph Inputs["輸入來源"]
        G["實體手把"]
        K["鍵盤 / 螢幕觸控"]
        M["巨集工作坊"]
    end

    PC["Ghost-Pad 桌面端<br/>Tauri v2 · Rust · React 19"]
    ESP["ESP32 開發板<br/>Bluetooth Classic HID"]
    SW["Nintendo Switch<br/>Pro Controller"]

    Inputs --> PC
    PC -->|"USB 序列埠 · 60Hz<br/>19200 bps · CRC-8"| ESP
    ESP -->|"Bluetooth Classic<br/>0x057E / 0x2009"| SW
```

> [!NOTE]
> 需搭配支援 **Bluetooth Classic (BR/EDR)** 的 ESP32 開發板。專案已內建預編譯韌體（`firmware/PRO-UART0.bin`），可於應用程式中一鍵燒錄。

## 畫面預覽

<div align="center">

|                                 巨集工作坊與循環播放引擎                                  |                            ESP32 硬體設定與 Switch 配對                             |
| :---------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------: |
| <img src="docs/assets/screenshots/zh-TW/macro-studio.png" width="400" alt="巨集工作坊" /> | <img src="docs/assets/screenshots/zh-TW/hardware.png" width="400" alt="硬體設定" /> |

</div>

## 實戰示範影片

實際在 **Nintendo Switch** 執行的巨集自動化示範（自動刷金珠／隆隆石自爆循環）：上方為 Ghost-Pad 桌面端即時時序流，下方為 Nintendo Switch 實機內建錄影畫面。

<div align="center">

<a href="https://huskyhsu.github.io/ghost-pad/demos/Geodude_Self-Destruct_Nugget_16x18_4x.mp4">
  <img src="docs/assets/demos/geodude-demo-poster.png" width="520" alt="Ghost-Pad 實戰示範影片 — Nintendo Switch 自動刷金珠（4x 倍速）" />
</a>

**[▶ 觀看 4x 倍速版 (22s)](https://huskyhsu.github.io/ghost-pad/demos/Geodude_Self-Destruct_Nugget_16x18_4x.mp4)** · **[▶ 觀看 2x 倍速版 (44s)](https://huskyhsu.github.io/ghost-pad/demos/Geodude_Self-Destruct_Nugget_16x18_2x.mp4)** · **[互動式網站示範 →](https://huskyhsu.github.io/ghost-pad/?lang=zh-TW)**

</div>

## 核心特色

- **三路並行輸入橋接**：整合實體手把（`gilrs` < 1ms 輪詢，支援 8BitDo Micro、Pro Controller、Joy-Con）、WASD 鍵盤直控與 120Hz 螢幕觸控／滑鼠操作，具備按鍵聯集（OR）、搖桿動態覆蓋與一鍵靜音模式。
- **即時視覺化與迷你 HUD**：互動式幽靈造型 2D 手把，具動態表情與雙搖桿角度回饋；視窗縮小至 `720×460` 以下時自動切換為迷你懸浮 HUD。
- **即時輸入時序流**：5 軌五線譜架構（動作鍵、十字鍵、搖桿、肩鍵、系統鍵），即時繪製長按光帶、提供 `10s`–`60s` 捲動速度與操作計數。
- **巨集工作坊與循環引擎**：支援 3-2-1 倒數毫秒級錄製、5 軌多列視覺化編輯器（支援右鍵修改按住毫秒、換鍵與刪除、手動新增手把動作與空白等待 Wait、復原／重做）、多模式循環播放（單次／`2–999`／無限，全域 `Esc` 中斷）、內建範本與 JSON 匯出／匯入。
- **硬體與韌體管理**：自動偵測 ESP32 序列埠（CH340 / CP2102 / FTDI），具 60Hz 心跳與 200ms 斷線防卡鍵保護，內建 Switch 配對引導與一鍵韌體燒錄。
- **多語系介面**：支援繁體中文（`zh-TW`）、英文（`en`）與日文（`ja`）即時切換。

## 快速開始

### 下載安裝（macOS）

一般使用者無需配置開發環境或自行編譯：

1. 前往 **[GitHub Releases](https://github.com/HuskyHsu/ghost-pad/releases)** 頁面。
2. 下載最新的 **`Ghost-Pad_<version>_universal.dmg`**（通用版本，同時支援 Apple Silicon 與 Intel Mac）。
3. 開啟 `.dmg` 檔案，將 **Ghost-Pad** 拖入「應用程式 (Applications)」資料夾即可使用。

### ESP32 韌體燒錄

將 ESP32 透過 USB 連接至電腦後，可透過以下任一方式燒錄內建韌體：

- **應用程式內建燒錄（建議）**：開啟 Ghost-Pad 的「硬體設定」面板，點擊一鍵燒錄即可自動寫入 `firmware/PRO-UART0.bin`。
- **手動燒錄（`esptool`）**：
  ```bash
  python -m esptool --port <YOUR_PORT> --baud 460800 write-flash 0x0 firmware/PRO-UART0.bin
  ```

### 從原始碼建置

前置需求：**Node.js 18+**、**Rust 工具鏈**，以及 **Xcode Command Line Tools**（macOS）。

```bash
cd desktop
npm install
npm run tauri dev
```

> [!TIP]
> 若只想在瀏覽器中預覽或開發前端介面（不啟動 Tauri 與硬體連接），可在 `desktop/` 目錄執行 `npm run dev` 並開啟 `http://localhost:1420/`。

## 專案目錄結構

```text
ghost-pad/
├── desktop/                      # Tauri v2 + React 19 + TypeScript + Rust 桌面應用程式
│   ├── ARCHITECTURE.md           # 系統架構與元件設計規格
│   ├── README.md                 # 開發環境設定、鍵盤對照表、建置與測試指南
│   ├── src/                      # React 前端介面（視覺化、時序流、巨集工作坊、硬體設定）
│   │   ├── components/           # UI 元件與 Canvas 渲染模組
│   │   ├── hooks/                # 輸入橋接、搖桿物理、巨集錄製與播放 Hooks
│   │   └── i18n/                 # 多語系翻譯（en、zh-TW、ja）
│   └── src-tauri/                # Rust 後端（gilrs 輪詢、60Hz 序列埠傳輸、封包協定）
├── firmware/                     # 預先編譯的 ESP32 韌體
│   ├── PRO-UART0.bin             # Switch Pro Controller 藍牙模擬整合鏡像（燒錄位址 0x0）
│   └── README.md                 # 韌體燒錄說明
└── docs/                         # 通訊協定與實作規格文件
    ├── technical_spec.zh-TW.md   # 底層二進位協定（CRC-8 / XOR）與 ESP32 藍牙規格書
    ├── desktop_app_plan.zh-TW.md # 桌面系統實作規格與驗收清單
    └── assets/                   # Logo 與各語系軟體截圖
```

## 相關文件

| 文件                                                   | 說明                                                     |
| :----------------------------------------------------- | :------------------------------------------------------- |
| [桌面端開發與使用手冊](desktop/README.md)              | 環境需求、開發模式、預設鍵盤對照表與自動化測試（109 項） |
| [系統架構手冊](desktop/ARCHITECTURE.md)                | 三路輸入狀態合併演算法、元件設計與 UART 通訊流程         |
| [底層通訊與硬體協定規範](docs/technical_spec.zh-TW.md) | 9-Byte CRC-8 / 10-Byte XOR 封包格式與 ESP32 HID 實作細節 |
| [系統實作規格手冊](docs/desktop_app_plan.zh-TW.md)     | 模組規格、開發里程碑與驗收清單                           |
| [ESP32 韌體說明](firmware/README.md)                   | 預編譯韌體資訊與 `esptool` 手動燒錄指令                  |

## 授權條款

本專案採用 **[GNU General Public License v3.0 (GPL-3.0)](LICENSE)** 授權。

### 第三方韌體與商標聲明

- **預編譯 ESP32 韌體（`firmware/PRO-UART0.bin`）**：源自 **[UARTSwitchCon](https://github.com/nullstalgia/UARTSwitchCon)**（亦收錄於 [pynscontroller](https://github.com/shinyypig/pynscontroller)），同為 **GPL-3.0** 授權。
- **免責聲明**：_Nintendo Switch_ 與 _Pro Controller_ 為 Nintendo Co., Ltd. 之註冊商標。Ghost-Pad 為獨立開源專案，與任天堂（Nintendo）無任何關聯亦未獲其背書。
