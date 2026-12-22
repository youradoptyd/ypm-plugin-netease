# 网易云音乐 for YesPlayMusic

[English](./README.en.md) · 简体中文

YesPlayMusic 3.x（全面适配 3.2.0）的第三方**纯网易云官方接口**全功能融合版音源插件。零外部依赖，运行在内置 QuickJS 沙箱中，整合了社区各网易云官方源插件的全部核心能力。

非官方项目，与网易公司及 YesPlayMusic 作者无隶属关系。

## 功能

- **首页**：每日推荐（歌单页打开）、私人 FM、**心动模式**、排行榜、推荐歌单、新碟上架、新歌速递
- **发现**：歌单分类浏览、听歌记录（按日 / 本周最常听）、排行榜、新碟上架、我的云盘、**播客**（热门电台/分类/节目播放与翻页）
- **音乐库**：红心歌曲（按收藏月份分组）、收藏专辑、**关注歌手 (`followedArtists`)**、歌单（完整增删改、加/删歌、**拖拽排序 `movePlaylistTrack`**、心动入口，操作后精准刷缓存）
- **详情页**：专辑与歌手信息、热门歌曲、全部专辑、相似歌手与相似歌曲、场景多尺寸封面
- **播放与歌词**：**九档音质**（标准 → 超清母带逐级降级，拒播试听，`expiresAt` 到期续签）；**YRC 逐字歌词** + 译文/罗马音 + **云盘内嵌歌词回退** + 隐藏翻译开关
- **登录与上报**：扫码登录 + **官方网页登录 (`host.webSignIn`)** + 手动 `MUSIC_U` Cookie + **测试连接**；3.2.0 `nowPlaying` + `playEnded` 真实听歌时长上报（可开关）
- **交互**：右键「从这里开始心动模式」「歌曲信息」「**复制歌曲链接**」「**打开 MV**」「网页打开」；评论（支持发评/回复/点赞及开关隐藏）；私人 FM 不喜欢本地防重推
- **语言**：简体中文、繁体中文、英文

发现页顶部栏目可在插件设置中调整顺序、名称与显示项（支持 `pl` / `listens` / `charts` / `new` / `cloud` / `podcasts`）。

## 安装

1. 需要 YesPlayMusic 3.0.0 或更高版本（本插件 `id` 为 `youradoptyd.netease`，不与其他网易云插件冲突）。
2. 方式一（GitHub 安装，支持自动检查更新）：进入「设置 → 插件 → 安装插件」，填入 `github.com/youradoptyd/ypm-plugin-netease`
3. 方式二（本地安装）：在「设置 → 插件」点击「从本地文件夹安装」，选择本仓库目录
4. 在左下角头像上右键，将音乐来源切换为「网易云音乐」

## 登录

进入「设置 → 插件 → 网易云音乐」，在账号一栏点击登录，使用网易云音乐 App 扫码并在手机上确认。

若扫码被风控拦截：在浏览器登录 [music.163.com](https://music.163.com/)，于开发者工具的 Application → Cookies 中复制 `MUSIC_U` 的值，粘贴到插件设置的 Cookie 项后重新登录。已填写 Cookie 时优先使用。

登录状态仅保存在本机 `plugin-data/youradoptyd.netease/` 目录，除请求网易云接口外不外发。

## 已知限制

- **不解除版权与会员限制**：无版权、需单独购买或会员专享的曲目无法播放；仅提供试听片段的曲目标记为不可播放，不以试听替代完整音轨。
- **音乐库「艺人」栏目在曲目较多时会明显卡顿**：该栏目由应用生成，会将曲库中出现的歌手渲染为大量封面气泡并逐个加载图片。插件无法移除或改写此栏目，建议避免进入。
- 部分插件能力在应用 3.0.0 中没有对应入口（个人主页、歌单重命名与删除、搜索联想），界面上不可见。
- 歌手页的专辑接口响应较慢，专辑数量较多的歌手需等待数秒。
- 网易云接口非公开接口，可能随服务端调整而失效。

## 相关

- 版本变更记录：[CHANGELOG.md](./CHANGELOG.md)
- 开发与实现说明：[DEVELOPMENT.md](./DEVELOPMENT.md)
- 问题反馈：[Issues](https://github.com/youradoptyd/ypm-plugin-netease/issues)

## 声明

「网易云音乐」为网易公司商标。本项目不提供、不存储任何音乐内容，所有数据均来自使用者本人账号可访问的范围，请支持正版。

本项目基于 [lymzzyh/ypm-plugin-netease](https://github.com/lymzzyh/ypm-plugin-netease) 与 [limnea/ypm-plugin-netease](https://github.com/limnea/ypm-plugin-netease)（均为 MIT License）改编，详见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。以 [MIT](./LICENSE) 授权。
