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

[![工作区预览](screenshot/workflows/zh/strategy-flow.gif)](screenshot/workflows/zh/strategy-flow.gif)

[体验互动工作区 ↗](https://simtrade.cc.cd/#workflow) · [下载 SimTradeDesk](https://github.com/kay-ou/SimTradeDesk/releases/latest)

## 实际使用流程

### 从交易想法到回测结果

选择当地市场范例 → 修改参数 → 保存并运行 → 检查收益、回撤和交易记录。

| 无需写代码构建策略 | 复盘一笔交易 |
| :---: | :---: |
| [![无需写代码构建策略](screenshot/workflows/zh/lowcode-flow.gif)](screenshot/workflows/zh/lowcode-flow.gif) | [![复盘一笔交易](screenshot/workflows/zh/trade-replay.gif)](screenshot/workflows/zh/trade-replay.gif) |
| 选择股票池，设置筛选与排序，配置仓位和风控，检查配置后运行回测。 | 打开交易明细，点击记录查看对应股票的 K 线、买卖标记和成交量。 |

低代码和交易复盘示例使用 A 股；所有演示均使用示例数据。

继续改进策略：

- [优化期与样本外留存期验证](screenshot/优化器.png)
- [保存、比较并还原策略版本](screenshot/版本对比.png)

## 截图

截图来自当前桌面界面，使用示例数据。点击图片可查看高清原图。

[![策略工作区](screenshot/主界面.png)](screenshot/主界面.png)

| 低代码策略 · A股 | 收益与风险 |
| :---: | :---: |
| [![低代码策略 · A股](screenshot/低代码策略.png)](screenshot/低代码策略.png) | [![收益与风险](screenshot/回测分析.png)](screenshot/回测分析.png) |

| 深色工作区 | 参数优化 |
| :---: | :---: |
| [![深色工作区](screenshot/深色主题.png)](screenshot/深色主题.png) | [![参数优化](screenshot/优化器.png)](screenshot/优化器.png) |

<details>
<summary>更多工作区画面</summary>

| 回测对比 | 交易明细 |
| :---: | :---: |
| [![回测对比](screenshot/净值曲线对比.png)](screenshot/净值曲线对比.png) | [![交易明细](screenshot/交易明细.png)](screenshot/交易明细.png) |

| 数据管理 | 版本对比 |
| :---: | :---: |
| [![数据管理](screenshot/数据管理.png)](screenshot/数据管理.png) | [![版本对比](screenshot/版本对比.png)](screenshot/版本对比.png) |

| 设置与市场 | 登录 |
| :---: | :---: |
| [![设置与市场](screenshot/用户设置.png)](screenshot/用户设置.png) | [![登录](screenshot/登录界面.png)](screenshot/登录界面.png) |

[![内置终端](screenshot/终端嵌入.png)](screenshot/终端嵌入.png)

</details>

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
