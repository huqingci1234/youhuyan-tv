# 影视仓（AVBox 迁移开发分支）

本分支用于将开源项目 **AVBox（AudioVideoBox）** 作为「影视仓」的新开发底座。

## 上游项目与许可证

- 上游项目：AVBox（AudioVideoBox）
- 上游仓库：https://github.com/XiaochangXu/AVBox
- 选定基准版本：v1.4.5
- 上游许可证：GNU Affero General Public License v3.0（AGPL-3.0）
- 许可证副本：[LICENSE-AVBOX](LICENSE-AVBOX)
- 第三方版权与迁移状态：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

AVBox 原作者及贡献者保留其原始代码和作品的权利。后续迁入源码时将保留原有版权、作者、许可证及出处声明，并对本项目修改注明日期。不得将上游作者或贡献者的工作标注为本项目原创。

## 当前迁移状态

**当前提交仅建立迁移分支及许可/版权说明。AVBox v1.4.5 完整源码尚未迁入，APK 构建与手机、电视设备验证尚未完成。**

后续代码迁入后，将依据 AGPL-3.0 维护对应源代码、许可证文本和适当的法律声明。分发二进制版本时，将同时提供许可证要求的对应源代码及获取方式。

## 目标

- 支持 Android 手机与 Android TV
- 首次启动保持空白，由用户自行导入 JSON、多仓配置及直播源
- 不预置影视内容、直播频道或第三方解析接口
- 保留上游许可和版权信息，清晰标记本项目修改

## 上游链接

- [AVBox 源码仓库](https://github.com/XiaochangXu/AVBox)
- [AVBox v1.4.5 发布页](https://github.com/XiaochangXu/AVBox/releases/tag/v1.4.5)
- [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)
