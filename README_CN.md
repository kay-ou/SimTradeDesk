# SimTradeDesk

[English](./README.md) | **简体中文** | [Deutsch](./README_DE.md) | [繁體中文（台灣）](./README_TW.md) | [繁體中文（香港）](./README_HK.md)

SimTradeDesk 是 SimTradeLab 的专属桌面版，提供快速、安全、完全本地化的策略开发、回测、模拟交易与券商端部署环境。它基于开源的 SimTradeLab 内核，同时提供更精致的商业级桌面体验。

> **无需 Python，无需配环境。下载安装即可开始写策略。**

## 功能

- **兼容 PTrade API** — 已实现 46 核心 API，策略在 PTrade 和本地表现完全一致
- **策略编辑器** — 支持 PTrade API 自动补全和语法高亮
- **回测** — A股历史数据，实时日志推送
- **参数优化器** — 超参数搜索，支持滚动验证（优化期 + 留存期）
- **结果可视化** — 收益曲线、回撤图表、交易记录和关键指标
- **回测对比** — NAV 叠加曲线（时间轴对齐）+ 指标对比表格
- **版本历史** — 自动保存策略快照，支持差异对比和一键恢复
- **CSV / PNG 导出** — 数据和图表导出
- **内置终端** — 集成命令行面板，方便快速调试
- **多语言界面** — 简体中文 / 英文 / 德文 / 繁体中文（台湾，`zh-TW`）/ 繁体中文（香港，`zh-HK`）
- **跨平台** — Windows、macOS、Linux

## 演示

![SimTradeDesk 演示](screenshot/demo.gif)

## 截图

| 截图 | 描述 |
| ---- | ---- |
| ![登录界面](screenshot/登录界面.png) | 登录界面 |
| ![主界面](screenshot/主界面.png) | SimTradeDesk 主界面 |
| ![深色主题](screenshot/深色主题.png) | 深色主题模式 |
| ![净值曲线对比](screenshot/净值曲线对比.png) | 回测结果净值曲线对比 |
| ![交易明细](screenshot/交易明细.png) | 交易明细表 |
| ![优化器](screenshot/优化器.png) | 参数优化器界面 |
| ![数据管理](screenshot/数据管理.png) | 数据管理界面 |
| ![版本对比](screenshot/版本对比.png) | 策略版本对比 |
| ![用户设置](screenshot/用户设置.png) | 用户设置界面 |
| ![终端嵌入](screenshot/终端嵌入.png) | 内置终端面板 |

## 下载

预构建安装包可在 [Releases](https://github.com/kay-ou/SimTradeDesk/releases) 页面下载。

| 平台    | 文件                                             |
| ------- | ------------------------------------------------ |
| Windows | `SimTradeDesk-Setup-x.y.z.exe`                 |
| macOS   | `SimTradeDesk-x.y.z.dmg`                       |
| Linux   | `SimTradeDesk-x.y.z-linux.AppImage` / `.deb` |

## 产品版本

| 功能                  | 基础版 | 高级版 |
| --------------------- | :----: | :----: |
| 策略编辑与回测        |   ✓   |   ✓   |
| 回测历史与还原        |   ✓   |   ✓   |
| 版本历史与对比        |   ✓   |   ✓   |
| 多语言与主题          |   ✓   |   ✓   |
| 参数优化器            |        |   ✓   |
| 回测对比              |        |   ✓   |
| 交易明细表            |        |   ✓   |
| 数据导出（CSV / PNG） |        |   ✓   |
| 历史搜索              |        |   ✓   |
| 内置终端              |        |   ✓   |

新用户注册即享 **30 天高级版试用**。

## 推荐返利

把你的推荐码分享给朋友，对方注册时填写并订阅后，**首月立减 ¥10**，你每次续费都能获得返利，自动存入账户余额，下次续费直接抵扣。

## 更新日志

详见 [CHANGELOG.md](./CHANGELOG.md)。

## 反馈与问题

发现 Bug 或有功能建议？请提交 [Issue](https://github.com/kay-ou/SimTradeDesk/issues)。


## 许可证

专有软件，保留所有权利 — 联系 kayou@duck.com。
