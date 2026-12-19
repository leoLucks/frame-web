# FRAME 0.1.13

[FRAME 官网](https://leolucks.github.io/frame-web/official/) · [网页版](https://leolucks.github.io/frame-web/) · [Android 下载](https://leolucks.github.io/frame-web/downloads/FRAME-0.1.13-android.apk)

- 更新下载新增官网直连和中断续传，暂停、网络错误后保留已下载进度
- 更新检查与下载选择可上网网络，避免相机热点导致联网失败
- 区分网络、空间、文件完整性、系统解析、版本与签名错误，失败时提供浏览器直连下载
- 安装前继续验证完整文件、包名、版本和签名；现有旧版本可通过官网安装包覆盖升级

旧版如遇 App 内更新失败，请从官网直连下载完整安装包，覆盖安装本版后使用新更新器，无需卸载原应用。新版支持官网直连、断线续传与 GitHub 备用下载。安装最终由 Android 系统确认，完整性、包名、版本或签名校验失败会停止安装。

APK：FRAME-0.1.13-android.apk（25336724 字节），SHA-256：`2468541c688ad4146ab464f3fdbb37618fe4f368f8fa3b8cc2186e9ffdaa7543`

网页：FRAME-0.1.13-web.zip，SHA-256：`98a45f250c61a0e116774e17d58751d696a870f0901a25ce3d2e9bd513aa89c7`

安装包签名与 0.1.0 一致，当前仍沿用开发签名。Android 端的下载和系统安装交互尚待真机验收。iOS 尚无已签名安装包；相机传图、遥控与私人云创同步仍在完善和验证中。

## 发布与更新服务

此公开仓库仅存放编译产物、安装包分片和 Pages 工作流，原 App 工程源码保持私有。

官网与 App 共用 [stable.json](https://leolucks.github.io/frame-web/updates/stable.json) 版本清单。工作流在发布完整安装包并校验公开云创 API 后上线网页和版本清单。已有版本附件只核对、不覆盖。

后续发布需递增 package.json 的 version 与 frameVersionCode，沿用同一 Android 签名，重新构建后运行 prepare-public-release。完整安装包由 Actions 从 8 MB 分片重建，用户下载 Release 中的完整 APK。
