# 第三方代码与许可声明

本项目是在以下 MIT 许可的开源项目基础上改编、整合而来。根据 MIT 许可要求，此处保留原项目的版权声明与许可文本。

## 1. lymzzyh/ypm-plugin-netease

- 仓库：https://github.com/lymzzyh/ypm-plugin-netease
- 许可：MIT License
- 沿用部分：整体文件架构（client.js / models.js / i18n.js / index.js 拆分）、数据转换（models.js）、翻译封装（i18n.js）、会话与请求逻辑（client.js）、歌曲右键菜单（trackMenu / menuAction）、心动模式（`/api/playmode/intelligence/list`）

MIT License

Copyright (c) 2026 lymzzyh

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 2. limnea/ypm-plugin-netease

- 仓库：https://github.com/limnea/ypm-plugin-netease
- 许可：MIT License
- 沿用部分：插件钩子函数实现（index.js 的 account / home / search / playlist 等）、测试脚本（test/harness.mjs）

MIT License

Copyright (c) 2026 ypm-plugin-netease contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 3. aliuxq/ypm-plugin-netease

- 仓库：https://github.com/aliuxq/ypm-plugin-netease
- 许可：MIT License
- 沿用部分：融合版主干代码（歌单增删改查、评论、私人 FM、我的云盘、四档音质、手动 Cookie、听歌记录、右键歌曲信息与多语言）

MIT License

Copyright (c) 2026 aliuxq and contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 4. EricStoneChina/ypm-plugin-neteasecloudmusic

- 仓库：https://github.com/EricStoneChina/ypm-plugin-neteasecloudmusic
- 许可：MIT License
- 沿用与参考部分：播客模块（`podcasts.js`）、歌单曲目排序校验、右键打开 MV、官方网页登录流程与缓存失效模式

## 5. bin-bash-dev/ypm-netease-plugin、Yasin27878/ypm-netease-plugin 与 lucas-tk1/ypm-plugin-netease

- 仓库：
  - https://github.com/bin-bash-dev/ypm-netease-plugin (MIT License)
  - https://github.com/Yasin27878/ypm-netease-plugin (MIT License)
  - https://github.com/lucas-tk1/ypm-plugin-netease (MIT License)
- 参考部分：九档音质阶梯与 `expiresAt` 续签、`testConnection` 连接测试、私人 FM 本地不喜欢过滤、`op: "comments"` 评论开关与 `followedArtists` 分页实现
