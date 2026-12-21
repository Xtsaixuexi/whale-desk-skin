# 鲸伴 · 水彩小书桌

[English](README.md)

**开发与改造作者：Xtsaixuexi。**

Whale Desk 1.1.4 是 DSH 的非官方水彩小书桌皮肤，基于 Alphazerolan 的
[DIY Journal 1.14.1](https://github.com/Alphazerolan/diy-journal-skin) 改造。
奶油暖木、紫粉柔字和鲸鱼娘配图保留原生的侧栏、对话区与工作台布局。

## 安装与更新

将整个目录复制到 `$DSH_HOME/skins/whale-desk`；默认位置是
`~/.dsh/skins/whale-desk`。在 DSH 的“设置 → 皮肤”选择 Whale Desk。
使用皮肤不需要构建、Node.js 或 Python。更新前先备份个人修改。
覆盖正在使用的皮肤文件后，先恢复“官方默认”，再应用 Whale Desk，
再核验新样式。此操作不保证清除旧窗口的缓存，详见文末更新提示。

本包仅包含 CSS、字体和素材，不注册可执行钩子。桌宠由独立的 DSH
宠物插件管理，本包不含桌宠动画，也不是 DeepSeek 手机 App 主题。

## 同人作品与使用范围

鲸伴 · 水彩小书桌是非官方同人二创，仅供个人非商业使用，与 DSH 皮肤市场仓库及 DeepSeek 官方无关。角色权利归原权利人所有，鲸鱼娘原始设计归上善，女仆再设计归 ZipZipPipe。版权与合规责任由贡献者承担，本仓库仅作分发。贡献者及维护者为 Xtsaixuexi。

## 1.1.4 更新

修复新版 DSH 中的通知、权限确认框、文件图标与右侧标签样式。收起侧栏时一并隐藏装饰层。选中的会话使用金色纸飞机，其他运行中的会话使用蓝色纸飞机。系统启用减少动态效果时，纸飞机停止摆动。

## 预览与验证

![浅色桌面预览](preview/light.jpg)
![深色桌面预览](preview/dark.jpg)

预览取自 Windows 上的 DSH 0.3.0-rc.4 与皮肤中心 0.4.32。实机验证了明暗切换、收起和展开侧栏，以及权限确认框的禁用状态和取消操作。权限设置保持原值。

浏览器回归覆盖提示框、文件图标、消息操作栏、会话状态和设置插画。650 像素窄屏检查使用 dsh-web-all 0.4.28 的响应式样式和模拟页面。

两款字体均保留完整字符集，使用 WOFF2 格式。13 张沿用插画以原尺寸 WebP 嵌入 SVG。

## DIY 与许可

配套源码仓库（已公开）提供离线配置器、
JSON 应用工具、详细说明书与组件图册。维护者修改 `DESK-OVERRIDES.css`
后，需要同步到实际加载的 `patches.css`。

代码许可见 [LICENSE](LICENSE)，插画范围见 [LICENSE-ARTWORK](LICENSE-ARTWORK)。
角色、字体及上游署名见 [NOTICE](NOTICE)，逐图来源与哈希见 [ARTWORK.json](ARTWORK.json)。

更新提示：0.4.8 的现有桌面窗口可能仍保留原路径旧样式。恢复默认后重应用不保证清除；请在后台任务结束后正常重开 DSH，再核验新版本。正式目录冷启动已经实测通过。主题选择回退时可在任务结束后正常重启排查；这属于恢复步骤，不代表根因已修复。

## 素材来源

| 内容 | 作者与来源 |
| --- | --- |
| 上游样式与 13 张沿用插画 | [Alphazerolan · DIY Journal 1.14.1](https://github.com/Alphazerolan/diy-journal-skin) |
| 鲸鱼娘原始设计 | [上善](https://www.pixiv.net/users/62155430) |
| 女仆再设计 | [ZipZipPipe](https://www.pixiv.net/users/18604994) |
| 书桌适配、新首页与水彩花饰 | Xtsaixuexi，配图使用 OpenAI 图像生成工具 |
