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

## 互動演示

[![工作區預覽](screenshot/workflows/zh-TW/strategy-flow.gif)](screenshot/workflows/zh-TW/strategy-flow.gif)

[體驗互動工作區 ↗](https://simtrade.cc.cd/#workflow) · [下載 SimTradeDesk](https://github.com/kay-ou/SimTradeDesk/releases/latest)

## 實際使用流程

### 從交易想法到回測結果

選擇當地市場範例 → 修改參數 → 儲存並執行 → 檢查收益、回撤與交易紀錄。

| 不寫程式也能建立策略 | 檢視一筆交易 |
| :---: | :---: |
| [![不寫程式也能建立策略](screenshot/workflows/zh-TW/lowcode-flow.gif)](screenshot/workflows/zh-TW/lowcode-flow.gif) | [![檢視一筆交易](screenshot/workflows/zh-TW/trade-replay.gif)](screenshot/workflows/zh-TW/trade-replay.gif) |
| 選擇股票池，設定篩選與排序，設定部位與風控，檢查設定後執行回測。 | 開啟交易明細，點選紀錄查看對應股票的 K 線、買賣標記與成交量。 |

低程式碼與交易檢視範例使用 A 股；所有演示皆使用範例資料。

持續改善策略：

- [最佳化期間與樣本外保留期間驗證](screenshot/zh-TW/optimizier.png)
- [儲存、比較並還原策略版本](screenshot/zh-TW/verion_diff.png)

## 螢幕截圖

截圖來自目前的桌面介面，使用範例資料。點選圖片可查看高解析度原圖。

[![策略工作區](screenshot/zh-TW/main.png)](screenshot/zh-TW/main.png)

| 低程式碼策略 · A股 | 收益與風險 |
| :---: | :---: |
| [![低程式碼策略 · A股](screenshot/zh-TW/lowcode.png)](screenshot/zh-TW/lowcode.png) | [![收益與風險](screenshot/zh-TW/results.png)](screenshot/zh-TW/results.png) |

| 深色工作區 | 參數最佳化 |
| :---: | :---: |
| [![深色工作區](screenshot/zh-TW/dark_mode.png)](screenshot/zh-TW/dark_mode.png) | [![參數最佳化](screenshot/zh-TW/optimizier.png)](screenshot/zh-TW/optimizier.png) |

<details>
<summary>更多工作區畫面</summary>

| 回測比較 | 交易明細 |
| :---: | :---: |
| [![回測比較](screenshot/zh-TW/NAV_overlay.png)](screenshot/zh-TW/NAV_overlay.png) | [![交易明細](screenshot/zh-TW/trade_details.png)](screenshot/zh-TW/trade_details.png) |

| 資料管理 | 版本比較 |
| :---: | :---: |
| [![資料管理](screenshot/zh-TW/data_management.png)](screenshot/zh-TW/data_management.png) | [![版本比較](screenshot/zh-TW/verion_diff.png)](screenshot/zh-TW/verion_diff.png) |

| 設定與市場 | 登入 |
| :---: | :---: |
| [![設定與市場](screenshot/zh-TW/user_settings.png)](screenshot/zh-TW/user_settings.png) | [![登入](screenshot/zh-TW/Login.png)](screenshot/zh-TW/Login.png) |

[![內建終端機](screenshot/zh-TW/terminal.png)](screenshot/zh-TW/terminal.png)

</details>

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
