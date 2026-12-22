# SSP · 安装包分发与迭代记录库

本仓库是 **SSP · Student Service Platform** 的**官方公开分发仓库**，用于存放：

- 各平台安装包（Release 资产）
- 版本清单（`version.json`）
- 发布索引（`release-index.json`）
- 更新迭代记录（`CHANGELOG.md`）

## 关于源代码

> **SSP 是闭源项目。**
>
> 本仓库**不包含任何源代码**，仅分发编译后的安装包与版本迭代记录。
> 源码仓库为私有仓库，不对外公开。请勿在本仓库提交源码、配置文件或任何可用于还原实现的材料。

## 下载

分发线已收敛为 **Android TWA 客户端** 与 **原生 App 测试版** 两条；Windows 业务版与 WebView 框架已停止供应，对应 Release 与 tag 已移除。

| 平台 | 说明 | 版本标识 | 状态 |
| --- | --- | --- | --- |
| Android | TWA 客户端（全屏、依赖设备 Chrome 与数字资产验证） | `v1.3.0-beta.41-android` | 当前可用 |
| Android | 原生 App 测试版（带原生推送层） | — | 待发布 |

- 业务内容全部由线上站点提供，客户端仅作外壳。
- 只想使用平台功能：直接访问线上站点，无需安装任何客户端。
- Linux 构建暂未提供。

## 版本信息

- 线上站点：<https://www.kmsdszx.cn>
- 当前渠道：Beta（业务版本以 `beta.N` 递增），正式版计划自 2027-01-01 起发布。
- 完整版本矩阵与迭代历史见 [`version.json`](version.json) 与 [`CHANGELOG.md`](CHANGELOG.md)。
- 发布索引（机器可读）见 [`release-index.json`](release-index.json)。

## 使用说明

- 只想使用平台功能：直接访问线上站点，无需安装任何客户端。
- Android 用户推荐安装 TWA 客户端；设备无 Chrome 时会退回默认浏览器打开，属预期行为。
- 更新提示：Web 页面内容即时更新，无需重装。

---

SSP · Student Service Platform — 让校园连接更简单。
