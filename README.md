# FRAME 0.1.12

[FRAME 官网](https://leolucks.github.io/frame-web/official/) · [网页版](https://leolucks.github.io/frame-web/) · [Android 下载](https://github.com/leoLucks/frame-web/releases/download/v0.1.12/FRAME-0.1.12-android.apk)

- 全站替换自绘下拉菜单，统一按钮、输入焦点与紧凑弹窗，调色分类支持单行横滑
- 首页集中展示机身信息、状态刷新与断开连接；补充电量档位解析和属性读取降级
- 相机照片自动读取完整目录，默认按拍摄时间最新优先，预览改为全屏大图
- 修正 Android 尼康登录安全区与键盘避让，移除首页装饰样片及 RAW 演示样片
- 水印保留 104 款模板；实时取景、遥控快门和曝光写入仍暂未开放

现有 0.1.0 需先手动覆盖安装 0.1.12；之后可在 App 的「偏好与存储 → 版本更新」中检查、下载更新。安装最终由 Android 系统确认，下载校验失败会停止安装。

APK：FRAME-0.1.12-android.apk（25239986 字节），SHA-256：`87d9d6fc8747398eb65d1311e3c119a64074072fda5c0328a557f813c1092b23`

网页：FRAME-0.1.12-web.zip，SHA-256：`2f5d7b3333ee9d430c5c83424f9a2e3bc9b186ca990401536e1c67b5238fbc25`

安装包签名与 0.1.0 一致，当前仍沿用开发签名。Android 端的下载和系统安装交互尚待真机验收。iOS 尚无已签名安装包；相机传图、遥控与私人云创同步仍在完善和验证中。

## 发布与更新服务

此公开仓库仅存放编译产物、安装包分片和 Pages 工作流，原 App 工程源码保持私有。

官网与 App 共用 [stable.json](https://leolucks.github.io/frame-web/updates/stable.json) 版本清单。工作流在发布完整安装包并校验公开云创 API 后上线网页和版本清单。已有版本附件只核对、不覆盖。

后续发布需递增 package.json 的 version 与 frameVersionCode，沿用同一 Android 签名，重新构建后运行 prepare-public-release。完整安装包由 Actions 从 8 MB 分片重建，用户下载 Release 中的完整 APK。
