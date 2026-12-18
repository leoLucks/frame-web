# FRAME 0.1.11

[FRAME 官网](https://leolucks.github.io/frame-web/official/) · [网页版](https://leolucks.github.io/frame-web/) · [Android 下载](https://github.com/leoLucks/frame-web/releases/download/v0.1.11/FRAME-0.1.11-android.apk)

- 水印工作室共 104 款模板，光影边框按手机版首页顺序收录 15 类、55 款独立绘制的版式
- 支持同图对比、收藏和自定义模板，可补录拍摄参数、设置头像与标识，单张导出 JPEG 或批量打包 ZIP
- 更新相机、照片库、RAW 调色和云创界面，照片库只显示自己导入的照片
- 本版暂未开放实时取景、遥控快门和曝光写入

现有 0.1.0 需先手动覆盖安装 0.1.11；之后可在 App 的「偏好与存储 → 版本更新」中检查、下载更新。安装最终由 Android 系统确认，下载校验失败会停止安装。

APK：FRAME-0.1.11-android.apk（25409495 字节），SHA-256：`e614fc5067e7f3f0fe287f43ef0c0a324a0e7cc32eac9aa8bdabf1600f7b59f3`

网页：FRAME-0.1.11-web.zip，SHA-256：`0fb4ed56554e76ff7dde47759d3a974ecf0a1e646caf1fa735335c4e3a19664d`

安装包签名与 0.1.0 一致，当前仍沿用开发签名。Android 端的下载和系统安装交互尚待真机验收。iOS 尚无已签名安装包；相机传图、遥控与私人云创同步仍在完善和验证中。

## 发布与更新服务

此公开仓库仅存放编译产物、安装包分片和 Pages 工作流，原 App 工程源码保持私有。

官网与 App 共用 [stable.json](https://leolucks.github.io/frame-web/updates/stable.json) 版本清单。工作流在发布完整安装包并校验公开云创 API 后上线网页和版本清单。已有版本附件只核对、不覆盖。

后续发布需递增 package.json 的 version 与 frameVersionCode，沿用同一 Android 签名，重新构建后运行 prepare-public-release。完整安装包由 Actions 从 8 MB 分片重建，用户下载 Release 中的完整 APK。
