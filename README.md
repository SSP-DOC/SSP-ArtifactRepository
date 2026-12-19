# SSP · 安装包分发与迭代记录库

本仓库是 **SSP · Student Service Platform** 的**官方公开分发仓库**，用于存放：

- 各平台安装包（Release 资产：Windows 业务版、Android WebView 框架）
- 版本清单（`version.json`）
- 发布索引（`release-index.json`）
- 更新迭代记录（`CHANGELOG.md`）

## 关于源代码

> **SSP 是闭源项目。**
>
> 本仓库**不包含任何源代码**，仅分发编译后的安装包与版本迭代记录。
> 源码仓库为私有仓库，不对外公开。请勿在本仓库提交源码、配置文件或任何可用于还原实现的材料。

## 下载

请前往本仓库的 [Releases](../../releases) 页面下载对应平台的安装包：

| 平台 | 说明 | 版本标识 |
| --- | --- | --- |
| Windows | 业务正式版（含业务版本号） | `v1.0.0-desktop` |
| Android | WebView 框架（仅加载线上站点，不承载业务版本） | `v1.0.0-android`、`v1.2.0-beta.34-android` |

- **Android 安装包仅为 WebView 框架**，业务内容全部由线上站点提供，版本检测只针对框架版本。
- **Windows 是唯一带确定业务版本号的正式 Release。**
- Linux 构建暂未提供。

## 版本信息

- 线上站点：<https://www.kmsdszx.cn>
- 当前渠道：Beta（业务版本以 `beta.N` 递增），正式版计划自 2027-01-01 起发布。
- 完整版本矩阵与迭代历史见 [`version.json`](version.json) 与 [`CHANGELOG.md`](CHANGELOG.md)。
- 发布索引（机器可读）见 [`release-index.json`](release-index.json)。

## 使用说明

- 只想使用平台功能：直接访问线上站点，无需安装任何客户端。
- 需要离线外壳：下载对应平台安装包；Android 分为稳定版与 Beta 框架版。
- 更新提示：Android 客户端依据框架版本判断更新，Web / Windows 页面内容即时更新，不再单独提示。

---

SSP · Student Service Platform — 让校园连接更简单。
