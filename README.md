# 影视仓

「影视仓」是基于 AVBox v1.4.5 开发的 Android 衍生应用。本分支为独立开发线，不影响仓库旧版 `main`。

## 当前工程基线

- 上游项目：[AVBox（AudioVideoBox）](https://github.com/XiaochangXu/AVBox)
- 上游基准：v1.4.5
- 上游许可证：GNU AGPL-3.0，见 [LICENSE-AVBOX](LICENSE-AVBOX)
- 第三方版权说明：见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- Android applicationId：`com.youhuyan.yingshicang`
- Android namespace：暂保留 `com.github.avbox.osc`，以兼容现有源码资源引用及动态加载组件的宿主契约；这不影响安装包使用独立 applicationId。
- 应用显示名称：影视仓

## 产品目标

- 面向 Android 手机与 Android TV，逐步完善遥控器焦点、电视启动入口和大屏布局。
- 首次启动不预置影视内容、直播频道、节目单或第三方订阅接口。
- 用户自行导入 JSON、多仓配置和直播源。
- 配置与播放记录优先保存在设备本地，不依赖本项目自建影视资源后台。
- 保留 AVBox 上游版权与许可声明；分发衍生版本时遵守 AGPL-3.0 对应源码提供等要求。

## 迁移状态

- [x] AVBox v1.4.5 完整源码已导入本分支。
- [x] 建立独立 Android applicationId：`com.youhuyan.yingshicang`。
- [x] 应用显示名称设为「影视仓」。
- [ ] 替换为用户指定的原版影视仓 LOGO（需核验原版图像来源，不能用 AVBox 图标冒充）。
- [ ] 完成 Android TV 遥控器与 Leanback 启动入口适配。
- [ ] 完成 Android Debug 构建与设备验证。
- [ ] 完成首次启动空白状态、JSON/多仓/直播源导入全流程验证。

## 构建

本项目使用 Gradle Wrapper。日常验证使用 Debug 构建；未经明确授权不执行 Release 构建。仓库已配置 Android Debug GitHub Actions 工作流，在本分支后续推送时自动尝试编译。

```bash
./gradlew :app:assembleDebug
```

## 上游链接

- [AVBox 源码仓库](https://github.com/XiaochangXu/AVBox)
- [AVBox v1.4.5 发布页](https://github.com/XiaochangXu/AVBox/releases/tag/v1.4.5)
- [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)
