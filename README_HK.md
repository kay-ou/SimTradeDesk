# SimTradeDesk

[English](./README.md) | [简体中文](./README_CN.md) | [Deutsch](./README_DE.md) | [繁體中文（台灣）](./README_TW.md) | **繁體中文（香港）**

SimTradeDesk 是 SimTradeLab 的專屬桌面版，提供快速、安全、完全在本地執行的策略開發、回測、模擬交易與券商端部署環境。它以開源的 SimTradeLab 核心為基礎，提供更精緻的商業級桌面體驗。

> **無需 Python，無需設定環境。下載安裝即可開始撰寫策略。**

## 功能

- **相容 PTrade API** — 已實作 46 個核心 API，策略在 PTrade 和本地表現完全一致
- **策略編輯器** — 支援 PTrade API 自動完成和語法醒目提示
- **回測** — A 股歷史數據，即時傳送日誌
- **參數優化器** — 超參數搜尋，支援滾動驗證（優化期間 + 保留期間）
- **結果視覺化** — 報酬曲線、回撤圖表、交易紀錄和關鍵指標
- **回測比較** — NAV 疊加曲線（時間軸對齊）+ 指標比較表格
- **版本歷史** — 自動儲存策略快照，支援差異比較和一鍵還原
- **CSV / PNG 匯出** — 匯出數據和圖表
- **內建終端** — 整合命令行面板，方便快速偵錯
- **多語言介面** — 簡體中文 / 英文 / 德文 / 繁體中文（台灣，`zh-TW`）/ 繁體中文（香港，`zh-HK`）
- **跨平台** — Windows、macOS、Linux

## 互動示範

[![工作區預覽](screenshot/workflows/zh-HK/strategy-flow.gif)](screenshot/workflows/zh-HK/strategy-flow.gif)

[體驗互動工作區 ↗](https://simtrade.cc.cd/#workflow) · [下載 SimTradeDesk](https://github.com/kay-ou/SimTradeDesk/releases/latest)

## 實際使用流程

### 從交易想法到回測結果

選擇當地市場範例 → 修改參數 → 儲存並執行 → 檢查收益、回撤與交易紀錄。

| 不用寫代碼也能建立策略 | 復盤一筆交易 |
| :---: | :---: |
| [![不用寫代碼也能建立策略](screenshot/workflows/zh-HK/lowcode-flow.gif)](screenshot/workflows/zh-HK/lowcode-flow.gif) | [![復盤一筆交易](screenshot/workflows/zh-HK/trade-replay.gif)](screenshot/workflows/zh-HK/trade-replay.gif) |
| 選擇股票池，設定篩選與排序，配置持倉與風控，檢查設定後執行回測。 | 開啟交易明細，點擊紀錄查看對應股票的 K 線、買賣標記與成交量。 |

低代碼與交易復盤示例使用 A 股；所有演示均使用示例數據。

持續改善策略：

- [優化期與樣本外留存期驗證](screenshot/zh-HK/optimizier.png)
- [儲存、比較並還原策略版本](screenshot/zh-HK/verion_diff.png)

## 畫面截圖

截圖來自目前的桌面介面，使用示例數據。點擊圖片可查看高清原圖。

[![策略工作區](screenshot/zh-HK/main.png)](screenshot/zh-HK/main.png)

| 低代碼策略 · A股 | 收益與風險 |
| :---: | :---: |
| [![低代碼策略 · A股](screenshot/zh-HK/lowcode.png)](screenshot/zh-HK/lowcode.png) | [![收益與風險](screenshot/zh-HK/results.png)](screenshot/zh-HK/results.png) |

| 深色工作區 | 參數優化 |
| :---: | :---: |
| [![深色工作區](screenshot/zh-HK/dark_mode.png)](screenshot/zh-HK/dark_mode.png) | [![參數優化](screenshot/zh-HK/optimizier.png)](screenshot/zh-HK/optimizier.png) |

<details>
<summary>更多工作區畫面</summary>

| 回測對比 | 交易明細 |
| :---: | :---: |
| [![回測對比](screenshot/zh-HK/NAV_overlay.png)](screenshot/zh-HK/NAV_overlay.png) | [![交易明細](screenshot/zh-HK/trade_details.png)](screenshot/zh-HK/trade_details.png) |

| 數據管理 | 版本對比 |
| :---: | :---: |
| [![數據管理](screenshot/zh-HK/data_management.png)](screenshot/zh-HK/data_management.png) | [![版本對比](screenshot/zh-HK/verion_diff.png)](screenshot/zh-HK/verion_diff.png) |

| 設定與市場 | 登入 |
| :---: | :---: |
| [![設定與市場](screenshot/zh-HK/user_settings.png)](screenshot/zh-HK/user_settings.png) | [![登入](screenshot/zh-HK/Login.png)](screenshot/zh-HK/Login.png) |

[![內置終端](screenshot/zh-HK/terminal.png)](screenshot/zh-HK/terminal.png)

</details>

## 下載

預先建置的安裝套件可在 [Releases](https://github.com/kay-ou/SimTradeDesk/releases) 頁面下載。

| 平台 | 檔案 |
| --- | --- |
| Windows | `SimTradeDesk-Setup-x.y.z.exe` |
| macOS | `SimTradeDesk-x.y.z.dmg` |
| Linux | `SimTradeDesk-x.y.z-linux.AppImage` / `.deb` |

## 產品版本

| 功能 | 基礎版 | 高級版 |
| --- | :---: | :---: |
| 策略編輯與回測 | ✓ | ✓ |
| 回測歷史與還原 | ✓ | ✓ |
| 版本歷史與比較 | ✓ | ✓ |
| 多語言與主題 | ✓ | ✓ |
| 參數優化器 | | ✓ |
| 回測比較 | | ✓ |
| 交易明細表 | | ✓ |
| 數據匯出（CSV / PNG） | | ✓ |
| 歷史搜尋 | | ✓ |
| 內建終端 | | ✓ |

新用戶註冊即享 **30 天高級版試用**。

## 更新日誌

請查看 [Releases](https://github.com/kay-ou/SimTradeDesk/releases) 中的版本說明。

## 意見回饋與問題

發現 Bug 或有功能建議？請提交 [Issue](https://github.com/kay-ou/SimTradeDesk/issues)。

## 授權

專有軟件，保留所有權利 — 聯絡 kayou@duck.com。
