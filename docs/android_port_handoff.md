# Bli Music Android 移植交接

Bli Music 的 Windows 首版是 `v0.5.0`。Android 移植从当前上游 `main` 开始，以 Windows 版的播放行为和测试为参考。第一个 PR 走通一首歌曲在 Android 上的播放流程。[Windows 首版](https://github.com/IniJyou/Bli_music/releases/tag/v0.5.0)

## 分工与提交

| 角色 | 负责事项 |
| --- | --- |
| Android 协作者及其 Agent | 维护 `android/` 下的独立工程，记录构建方式、系统版本和测试证据 |
| 仓库维护者 | 维护 Windows 版，确认共用的数据格式与产品边界，审查合并及决定版本发布 |

1. Fork [Bli_music](https://github.com/IniJyou/Bli_music)，以同步后的 `main` 创建自己的分支，例如 `android/first-playback`。把任务进度、问题和验证记录集中在同一个 PR。
2. 从自己的 fork 提 PR 到 `IniJyou/Bli_music:main`。PR 写明基线提交、改动、构建命令、已验证设备及待验证项。草稿 PR 可以提前对齐工程结构。[GitHub 从 fork 创建 PR](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork)
3. 维护者审查后合并。涉及 Windows 源码、打包流程、共用资料库格式或公共音源策略的修改，单独提 PR 说明用途和两端的兼容性。

## 第一个 PR 的验收

- `android/` 可独立构建并产出调试 APK。记录实际使用的 JDK、Gradle、SDK、`minSdk`、`targetSdk` 和构建命令。
- 粘贴 BV 号或标准 B 站视频链接，可识别多分 P 并播放所选音轨。支持播放、暂停和拖动进度，回到界面时显示当前曲目和位置。现有测试样例 `https://www.bilibili.com/video/BV1CGxAzwECr?p=2` 对应 `BV1CGxAzwECr:33406716081`。测试时记录实际可访问的双分 P 样例和所选 CID。[分 P 测试](../tests/track-label.test.ts)
- 切到后台或锁屏时继续播放，系统媒体控件可暂停和继续。断网、访问受限或缺少音轨时显示可理解的错误。用公开音源验证实际解码，并在 PR 记录手机型号和 Android 版本。模拟器结果与真机结果分别注明。

走通后可分 PR 加入关键词搜索、队列和默认暂停续播、本地音乐与歌单，再评估外部歌单导入和场景适配。账号登录、个人收藏夹同步及歌词按项目计划另议。

## 实现参考

建议用 Kotlin 和 Jetpack Compose 做界面、Media3 ExoPlayer 播放音频。由 `MediaSessionService` 持有播放器，界面通过 `MediaController` 控制。协作者可在首个 PR 说明选型和理由。[Android 后台播放指南](https://developer.android.com/media/media3/session/background-playback)

| 主题 | Windows 版参考 |
| --- | --- |
| 链接和 B 站音源 | [video-input.ts](../src/shared/video-input.ts)、[links.ts](../src/main/links.ts)、[bilibili.ts](../src/main/bilibili.ts)、[media.ts](../src/main/media.ts) |
| 分 P 身份、队列和展示名称 | [contracts.ts](../src/shared/contracts.ts)、[queue.ts](../src/shared/queue.ts)、[track-label.ts](../src/shared/track-label.ts) |
| 资料库和导入导出行为 | [library.ts](../src/shared/library.ts)、[library-validation.ts](../src/main/library-validation.ts)、[library.test.ts](../tests/library.test.ts) |
| 原创图标、配色和场景 | [README 页面展示](../README.md#页面展示)、[界面素材](../src/renderer/src/assets)、[MIT 许可](../LICENSE) |

- 复用行为和测试样例，Android 实现自己的网络、播放和存储层。保持 `bvid:cid` 作为在线曲目标识，CID 使用 64 位整数，按需解析并刷新临时音轨地址。资料库 JSON 的时长和续播位置单位为秒，Android 的毫秒值在导入导出时转换。
- 音源保持匿名访问。验证官方链接、音轨域名和重定向目标，对访问受限、需要登录、限流或没有独立音轨的内容给出对应提示。
- Windows 和 Android 各自使用本地存储。日后需要互导资料库时，以带版本的 `bli-music-library` JSON 为接口。本地音频通过 Android 系统文件选择器获得 `content://` URI，持久化获准的读取权限。跨设备导入后由用户重新选择原文件。[Android 文件选择与持久授权](https://developer.android.com/training/data-storage/shared/documents-files#persist-permissions)
- 允许提交构建配置、源码、自制资源和脱敏测试记录。SDK、Gradle 缓存、构建产物、签名密钥、个人资料库和音频样本保存在本地。复用源码和资源时保留许可与必要声明。

## 可直接发给协作者的 Agent

> 先读根目录 `AGENTS.md`、`project_plan.md` 和 `docs/android_port_handoff.md`。在我的 fork 上从上游 `main` 建 Android 分支，只做交接文档里的第一个 PR。先检查本机工具，列出新增下载及路径，按当前会话的授权执行。实现和验证完成后，给我实际构建命令、测试设备、公开样例与未验证项。共享接口和 Windows 相关改动另列提案，提交与推送按我的授权执行。
