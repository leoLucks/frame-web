# FRAME 0.1.14

[FRAME 官网](https://leolucks.github.io/frame-web/official/) · [网页版](https://leolucks.github.io/frame-web/) · [Android 下载](https://leolucks.github.io/frame-web/downloads/FRAME-0.1.14-android.apk)

- 优化水印模板切换，复用预览底图并跳过过期渲染，减少连续切换时的等待
- 加速模糊背景计算，保持原有成图效果和原图导出尺寸
- 修复云创配方详情弹窗过窄的问题，窄屏改为上图下文，桌面双栏保持等高
- 配方长说明按需展开，修复优化校准参数标题换行，支持滚动查看完整内容

旧版如遇 App 内更新失败，请从官网直连下载完整安装包，覆盖安装本版后使用新更新器，无需卸载原应用。新版支持官网直连、断线续传与 GitHub 备用下载。安装最终由 Android 系统确认，完整性、包名、版本或签名校验失败会停止安装。

APK：FRAME-0.1.14-android.apk（25244942 字节），SHA-256：`25da484300f6eb99146670befd780af06d8b717ad827cf791f96c60350df3913`

网页：FRAME-0.1.14-web.zip，SHA-256：`07124596d215c408b3e22b3ea5b1422f25a54a1f2d1fadfed2f03462097b556d`

安装包签名与 0.1.0 一致，当前仍沿用开发签名。Android 端的下载和系统安装交互尚待真机验收。iOS 尚无已签名安装包；相机传图、遥控与私人云创同步仍在完善和验证中。

## 发布与更新服务

此公开仓库仅存放编译产物、安装包分片和 Pages 工作流，原 App 工程源码保持私有。

官网与 App 共用 [stable.json](https://leolucks.github.io/frame-web/updates/stable.json) 版本清单。工作流在发布完整安装包并校验公开云创 API 后上线网页和版本清单。已有版本附件只核对、不覆盖。

后续发布需递增 package.json 的 version 与 frameVersionCode，沿用同一 Android 签名，重新构建后运行 prepare-public-release。完整安装包由 Actions 从 8 MB 分片重建，用户下载 Release 中的完整 APK。
