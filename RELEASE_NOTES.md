# FRAME 0.1.9

[FRAME 官网](https://leolucks.github.io/frame-web/official/) · [网页版](https://leolucks.github.io/frame-web/) · [Android 下载](https://github.com/leoLucks/frame-web/releases/download/v0.1.9/FRAME-0.1.9-android.apk)

- 修复识别机身后提示“机身尚未公布所需操作 0x1004”、无法继续连接的问题
- 参照 NikonLink 直接尝试标准照片读取命令，以相机实际响应判断结果，不再用能力列表拦截
- 同步修正照片列表、文件信息和分段下载的同类拦截，读取失败时明确显示实际错误
- 新增能力列表缺项时的完整传图回归测试；真实机身拒绝访问时仍保留错误

现有 0.1.0 需先手动覆盖安装 0.1.9；之后可在 App 的「偏好与存储 → 版本更新」中检查、下载更新。安装最终由 Android 系统确认，下载校验失败会停止安装。

APK：FRAME-0.1.9-android.apk（25159547 字节），SHA-256：`27ea4c50be7d0abb21632dd1fe41e004a40c91a5162eba9830759cecf61308d6`

网页：FRAME-0.1.9-web.zip，SHA-256：`e3742e226911a9883c23eb6c8c820818480de7a54966bf7e2ea85bfd5df790f8`

安装包签名与 0.1.0 一致，当前仍沿用开发签名。Android 端的下载和系统安装交互尚待真机验收。iOS 尚无已签名安装包；相机传图、遥控与私人云创同步仍在完善和验证中。
