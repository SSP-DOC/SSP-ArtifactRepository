# Changelog

所有重要变更均记录于此。业务版本按 Commit 自动细化，Beta 阶段持续到 2027-01-01。

## 当前最新版本：全域 PWA · 1.21.0-beta.50

当前渠道：**Beta**。正式版计划从 2027-01-01 开始发布；全域采用 PWA，业务内容随线上即时更新，不再分发 Android/TWA/Windows 安装包。历史框架字段 1.5.0-beta.50（code 8）仅用于版本树回溯。

### 业务版本 / 框架对应表

| 业务版本 | Windows | Android 框架 | Linux | 官方 Release | 说明 |
| --- | --- | --- | --- | --- | --- |
| 1.21.0-beta.50 | — | 1.5.0-beta.50 | — | 否 | 当前构建（全域 PWA · Beta） |

### 版本迭代日志

## [1.21.0-beta.50] · 当前最新 - 2026-12-30

- WebView 框架：1.5.0-beta.50（code 8）
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：b9757b0
- 变更：feat(pwa): 舍弃 TWA 收敛全域 PWA 并内置开屏动画

## [1.20.1-beta.49] - 2026-12-25

- WebView 框架：1.4.1-beta.42
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：4cd5126
- 变更：chore(test): 关停测试站并归档 SSE 试点

## [1.20.0-beta.48] - 2026-12-22

- WebView 框架：1.4.1-beta.42
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：1dd0c82
- 变更：feat(test): 搭建隔离测试站并落地 SSE 事件底座试点

## [1.19.1-beta.47] - 2026-12-22

- WebView 框架：1.4.1-beta.42
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：28bd413
- 变更：docs: 新增原生客户端三需求一体化技术方案

## [1.19.0-beta.46] - 2026-12-21

- WebView 框架：1.4.1-beta.42
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：b7357ec
- 变更：feat(admin): 补全权限开关、统一编号体系并重构标签与工单逻辑

## [1.18.0-beta.45] - 2026-12-21

- WebView 框架：1.4.1-beta.42
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：72607ad
- 变更：feat(ui): 收敛功能入口，低频功能统一归入其他服务页并优化双端可达

## [1.17.0-beta.44] - 2026-12-21

- WebView 框架：1.4.1-beta.42
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：e34e2a0
- 变更：feat(ui): 暖心树洞并入功能列表，帮助中心移入桌面端头像下拉

## [1.16.0-beta.43] - 2026-12-21

- WebView 框架：1.4.1-beta.42
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：4cbb362
- 变更：feat(ui): 版本界面新增各端利弊对比与推荐并下线归档版本

## [1.15.1-beta.42] - 2026-12-20

- WebView 框架：1.4.1-beta.42（code 7）
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：94397c1
- 变更：docs(release): 新增 WebView 1.0.0 停供的网站通知文案

## [1.15.0-beta.41] - 2026-12-20

- WebView 框架：1.4.0-beta.41（code 6）
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：c867492
- 变更：feat(ui): 启动页本地化并在页面首屏就绪后放行

## [1.14.0-beta.40] - 2026-12-19

- WebView 框架：1.3.0-beta.40（code 5）
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：fdbb9d2
- 变更：feat(pwa): PWA 可安装化与 TWA 客户端替代 WebView，新增开屏动画

## [1.13.0-beta.39] - 2026-12-19

- WebView 框架：1.2.0-beta.34
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：afd0b88
- 变更：feat: 新增帮助中心与客服工单并优化帖子列表响应

## [1.12.0-beta.38] - 2026-12-19

- WebView 框架：1.2.0-beta.34
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：8b7cb5c
- 变更：feat(ui): 放大品牌字号并将桌面端侧边栏改为加粗中文标识

## [1.11.0-beta.37] - 2026-12-19

- WebView 框架：1.2.0-beta.34
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：30580df
- 变更：feat: 未登录禁止查看帖子并优化移动端顶栏品牌展示

## [1.10.0-beta.36] - 2026-12-19

- WebView 框架：1.2.0-beta.34
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：3699f4d
- 变更：feat(release): 迁移分发至公开库并修复版本树 Release 标记

## [1.9.1-beta.35] - 2026-12-19

- WebView 框架：1.2.0-beta.34
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：2836d80
- 变更：fix(mobile): 用 Portal 修复发帖悬浮按钮随页面滚动

## [1.9.0-beta.34] - 2026-12-19

- WebView 框架：1.2.0-beta.34（code 4）
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：6493a23
- 变更：feat(mobile): 大规模优化移动端布局与交互并锁定竖屏

## [1.8.7-beta.33] - 2026-12-19

- WebView 框架：1.1.2-beta.32
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：e80ec6c
- 变更：fix(release): 排除版本迭代提交并重建自洽版本历史

## [1.8.6-beta.32] - 2026-12-19

- WebView 框架：1.1.2-beta.32（code 3）
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：a9b82d0
- 变更：fix(ui): 修复版本弹窗无效下载与移动端状态栏冲突

## [1.8.5-beta.31] - 2026-12-18

- WebView 框架：1.1.1-beta.31（code 2）
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：f3aabad
- 变更：refactor(release): 改为业务版本与 WebView 框架版本

## [1.8.4-beta.30] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：dd0d85d
- 变更：fix(care): 移除希望24小时热线

## [1.8.3-beta.29] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：3151be0
- 变更：style(care): 对称化写信与电话回访卡片布局

## [1.8.2-beta.28] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：d08a438
- 变更：fix(ui): 补全按钮默认内边距与暖心树洞按钮高度

## [1.8.1-beta.27] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：376adcd
- 变更：style(care): 优化暖心树洞卡片布局

## [1.8.0-beta.26] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：91df074
- 变更：feat(care): 新增暖心树洞与搜索危机引导

## [1.7.2-beta.25] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：82dc772
- 变更：fix(repo): 修正 REST 推送脚本解析重命名路径

## [1.7.1-beta.24] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：00f188c
- 变更：refactor(repo): 整理仓库脚本并优化版本迭代方案

## [1.7.0-beta.23] - 2026-12-18

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：83c262e
- 变更：feat(release): 文档中心、登录弹窗、更名与桌面本地加载上线

## [1.6.3-beta.22] - 2026-12-17

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：aa613d9
- 变更：style(ui): 黑白基调下补充克制的强调色与状态色

## [1.6.2-beta.21] - 2026-12-17

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：d6b58b6
- 变更：fix(repo): 修正 Hook 可执行权限与变更日志链接

## [1.6.1-beta.20] - 2026-12-17

- WebView 框架：1.1.0-beta.19
- 官方 Release：否；平台：无
- 渠道：beta；类型：patch；Commit：b39caa2
- 变更：docs(repo): 统一 Commit 与 Issue 规范并补齐模板

## [1.6.0-beta.19] - 2026-12-17

- WebView 框架：1.1.0-beta.19（code 1）
- 官方 Release：否；平台：无
- 渠道：beta；类型：minor；Commit：c7d6e9c
- 变更：feat(release): 建立 Web/App 双轨版本系统并支持轻量 APK 构建

## [1.5.3-beta.18] - 2026-12-17

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：682993e
- 变更：build(desktop): 配置 Windows NSIS 桌面安装包

## [1.5.2-beta.17] - 2026-12-17

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：5aa2fed
- 变更：fix(ui): 首页容器恢复圆形并缩小 Logo 避免越界

## [1.5.1-beta.16] - 2026-12-17

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：088abc1
- 变更：fix(ui): 首页 Logo 容器改为方形并收紧悬浮标签

## [1.5.0-beta.15] - 2026-12-17

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：ef93180
- 变更：feat(ui): 图片改为折叠相册并支持计数切换

## [1.4.5-beta.14] - 2026-12-17

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：442338b
- 变更：fix(brand): 重绘硬朗线条黑白 Logo 并绕过缓存

## [1.4.4-beta.13] - 2026-12-17

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：d43a4d9
- 变更：style(ui): UI 改为黑白原生简约配色

## [1.4.3-beta.12] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：ff1f590
- 变更：fix(post): 帖子卡片预览不再展示图片缩略图

## [1.4.2-beta.11] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：f2e75a1
- 变更：fix(repo): 同步脚本支持删除远端文件

## [1.4.1-beta.10] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：53fc791
- 变更：refactor(music): 精简音乐栏目并修复桌面端图片预览

## [1.4.0-beta.9] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：1d5bfcc
- 变更：feat(music): 支持本地素材上传与拖拽排序并新增帖子权重

## [1.3.0-beta.8] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：ecb9e5a
- 变更：feat(user): 新增用户标签与稳定 UID 并加固自审防护

## [1.2.0-beta.7] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：ebcbdd8
- 变更：feat(auth): 支持双账号视角、模块权限与公开个人主页

## [1.1.4-beta.6] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：6e61e2e
- 变更：fix(admin): 修复管理后台信息被悬浮球与长文本覆盖

## [1.1.3-beta.5] - 2026-12-16

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：f3e9b4d
- 变更：fix(ui): 修复移动端窄屏溢出并适配安全区

## [1.1.2-beta.4] - 2026-12-15

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：f9198c1
- 变更：fix(upload): 长图改为原图上传并按原始比例完整预览

## [1.1.1-beta.3] - 2026-12-15

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：1803560
- 变更：chore(repo): 合并初始 README 与 LICENSE 到主干

## [1.1.0-beta.2] - 2026-12-15

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：minor；Commit：aa39738
- 变更：feat(repo): 导入 SSP 全量源码（Web / Electron / Cloudflare API）

## [1.0.1-beta.1] - 2026-12-15

- WebView 框架：1.0.0
- 官方 Release：是；平台：Android 框架
- 渠道：beta；类型：patch；Commit：eb727e3
- 变更：chore(repo): 初始化仓库并添加许可证与说明
