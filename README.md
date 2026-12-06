# 尤湖沿科技影视

**尤湖沿科技提供技术与支持**

本项目基于 [ctowl2018/NewTV2](https://github.com/ctowl2018/NewTV2) 及其上游 [FongMi/TV](https://github.com/FongMi/TV) 进行二次开发，面向 Android 手机与 Android TV 设备，提供影视点播客户端。

## 版本

- **电视版（Leanback）**：适配电视大屏与遥控器操作。
- **手机版（Mobile）**：适配手机触屏与移动端布局。
- 两个版本由同一代码仓库维护，分别构建和发布 APK。
- 应用内更新从本仓库 GitHub Releases 获取对应设备版本。

## 核心功能

- 点播站点配置、站源切换与搜索
- 影片分类、详情、收藏和观看记录
- 多种播放能力、字幕与弹幕支持
- 电视遥控器交互及手机触屏交互

## 下载

前往本项目的 [Releases 发布页](https://github.com/huqingci1234/youhuyan-tv/releases) 下载对应设备的 APK。

## 构建

项目使用 Android Gradle 构建，GitHub Actions 在推送到 `main` 分支或手动触发时构建电视版与手机版，并将 APK 发布到 GitHub Releases。

## 上游与许可

本项目保留上游代码及其 GPL-3.0 许可证。衍生版本的修改与分发遵循 GPL-3.0；请同时查看仓库中的 [LICENSE.md](LICENSE.md)。

- 上游 NewTV2：[ctowl2018/NewTV2](https://github.com/ctowl2018/NewTV2)
- 基础项目：[FongMi/TV](https://github.com/FongMi/TV)

## 声明

本应用是播放器客户端，不内置、托管或分发影视内容。用户自行配置的第三方数据源及其内容由用户自行负责。请遵守所在地区适用法律法规。
