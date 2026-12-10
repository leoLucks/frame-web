# FRAME 0.1.8

[FRAME 官网](https://leolucks.github.io/frame-web/official/) · [网页版](https://leolucks.github.io/frame-web/) · [Android 下载](https://github.com/leoLucks/frame-web/releases/download/v0.1.8/FRAME-0.1.8-android.apk)

- 参照 NikonLink 调整 Wi-Fi 握手时序，TCP 接通后等待 350 毫秒再发起协议握手
- 兼容相机保留旧会话，事件通道不可用时继续验证照片读取通道
- 连接成功仍要求实际机身身份与存储读取验证，不会自动启用遥控功能
- 协议回环测试与构建通过；Z50 II / 红米手机仍待真机复测

现有 0.1.0 需先手动覆盖安装 0.1.8；之后可在 App 的「偏好与存储 → 版本更新」中检查、下载更新。安装最终由 Android 系统确认，下载校验失败会停止安装。

APK：FRAME-0.1.8-android.apk（25159491 字节），SHA-256：`090625a8e3a30760ce27b7e154d26b842aed200da54cf2961647e81a972511ac`

网页：FRAME-0.1.8-web.zip，SHA-256：`60070f8077308407b8658df015294c4da413806001e9f5f3c6e7f84f150852ef`

安装包签名与 0.1.0 一致，当前仍沿用开发签名。Android 端的下载和系统安装交互尚待真机验收。iOS 尚无已签名安装包；相机传图、遥控与私人云创同步仍在完善和验证中。

## 发布与更新服务

此公开仓库仅存放编译产物、安装包分片和 Pages 工作流，原 App 工程源码保持私有。

官网与 App 共用 [stable.json](https://leolucks.github.io/frame-web/updates/stable.json) 版本清单。工作流在发布完整安装包并校验公开云创 API 后上线网页和版本清单。已有版本附件只核对、不覆盖。

后续发布需递增 package.json 的 version 与 frameVersionCode，沿用同一 Android 签名，重新构建后运行 prepare-public-release。完整安装包由 Actions 从 8 MB 分片重建，用户下载 Release 中的完整 APK。
