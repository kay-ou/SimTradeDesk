# SimTradeDesk

[English](./README.md) | [简体中文](./README_CN.md) | [Deutsch](./README_DE.md) | **繁體中文（台灣）** | [繁體中文（香港）](./README_HK.md)

SimTradeDesk 是 SimTradeLab 的專屬桌面版，提供快速、安全、完全在本機執行的策略開發、回測、模擬交易與券商端部署環境。它以開源的 SimTradeLab 核心為基礎，提供更精緻的商業級桌面體驗。

> **無需 Python，無需設定環境。下載安裝即可開始撰寫策略。**

## 功能

- **相容 PTrade API** — 已實作 46 個核心 API，策略在 PTrade 和本機表現完全一致
- **策略編輯器** — 支援 PTrade API 自動完成和語法醒目提示
- **回測** — A 股歷史資料，即時傳送日誌
- **參數最佳化器** — 超參數搜尋，支援滾動驗證（最佳化期間 + 保留期間）
- **結果視覺化** — 報酬曲線、回撤圖表、交易紀錄和關鍵指標
- **回測比較** — NAV 疊加曲線（時間軸對齊）+ 指標比較表格
- **版本歷史** — 自動儲存策略快照，支援差異比較和一鍵還原
- **CSV / PNG 匯出** — 匯出資料和圖表
- **內建終端機** — 整合命令列面板，方便快速除錯
- **多語言介面** — 簡體中文 / 英文 / 德文 / 繁體中文（台灣，`zh-TW`）/ 繁體中文（香港，`zh-HK`）
- **跨平台** — Windows、macOS、Linux

## 螢幕截圖

| 截圖 | 說明 |
| --- | --- |
| ![登入介面](screenshot/登录界面.png) | 登入介面 |
| ![主介面](screenshot/主界面.png) | SimTradeDesk 主介面 |
| ![深色主題](screenshot/深色主题.png) | 深色主題模式 |
| ![淨值曲線比較](screenshot/净值曲线对比.png) | 回測結果淨值曲線比較 |
| ![交易明細](screenshot/交易明细.png) | 交易明細表 |
| ![最佳化器](screenshot/优化器.png) | 參數最佳化器介面 |
| ![資料管理](screenshot/数据管理.png) | 資料管理介面 |
| ![版本比較](screenshot/版本对比.png) | 策略版本比較 |
| ![使用者設定](screenshot/用户设置.png) | 使用者設定介面 |
| ![嵌入式終端機](screenshot/终端嵌入.png) | 內建終端機面板 |

## 下載

預先建置的安裝套件可在 [Releases](https://github.com/kay-ou/SimTradeDesk/releases) 頁面下載。

| 平台 | 檔案 |
| --- | --- |
| Windows | `SimTradeDesk-Setup-x.y.z.exe` |
| macOS | `SimTradeDesk-x.y.z.dmg` |
| Linux | `SimTradeDesk-x.y.z-linux.AppImage` / `.deb` |

## 產品版本

| 功能 | 基礎版 | 進階版 |
| --- | :---: | :---: |
| 策略編輯與回測 | ✓ | ✓ |
| 回測歷史與還原 | ✓ | ✓ |
| 版本歷史與比較 | ✓ | ✓ |
| 多語言與主題 | ✓ | ✓ |
| 參數最佳化器 | | ✓ |
| 回測比較 | | ✓ |
| 交易明細表 | | ✓ |
| 資料匯出（CSV / PNG） | | ✓ |
| 歷史搜尋 | | ✓ |
| 內建終端機 | | ✓ |

新使用者註冊即享 **30 天進階版試用**。

## 更新日誌

請查看 [Releases](https://github.com/kay-ou/SimTradeDesk/releases) 中的版本說明。

## 意見回饋與問題

發現 Bug 或有功能建議？請提交 [Issue](https://github.com/kay-ou/SimTradeDesk/issues)。

## 授權

專有軟體，保留所有權利 — 聯絡 kayou@duck.com。
