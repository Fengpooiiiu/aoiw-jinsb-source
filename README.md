# Fengpooiiiu 的 jinsb 源

基于 [AoiwWSG/aoiw-jinsb-source](https://github.com/AoiwWSG/aoiw-jinsb-source) 的 jinsb 插件源。

在 jinsb → 源 → + 添加：

    https://raw.githubusercontent.com/Fengpooiiiu/aoiw-jinsb-source/main/repo.json

## 插件

- **Snowfall** — 主屏飘雪，雪片数量、下落速度可调。
- **Whale Pet（鲸鱼娘桌宠）** — 主屏右下角的桌宠，跟着桌面一起旋转、自动换表情、冒气泡；设置里有「点按/拖动（实验，卡就关）」开关，默认关闭。

### Whale Pet 素材包（必装）

jinsb 单个插件包上限 2MB，放不下 92 张表情原图（约 12MB），所以 Whale Pet 插件包只有脚本，第一次使用前要把素材放到 iPad 本地：

1. 下载素材包：[WhalePet-Assets-1.zip](https://github.com/Fengpooiiiu/aoiw-jinsb-source/releases/download/whalepet-assets-1/WhalePet-Assets-1.zip)（约 12MB，92 张 webp）
2. 解压出 `WhalePet` 文件夹，把它放到 `/var/mobile/Library/Caches/` 下（需要 Filza 之类的文件工具）
3. 确认 `/var/mobile/Library/Caches/WhalePet/` 里有 `dsh-whale-state-idle-cute.webp` 等文件
4. 到 jinsb 里打开 Whale Pet、注入；日志里会显示 `WhalePet: loaded ...`

插件也会依次查找 `/var/mobile/Media/WhalePet/`、`/var/mobile/Documents/WhalePet/`、`/var/mobile/Library/WhalePet/`。

## 版权与许可

Snowfall 的原作者是 Aoiw，原仓库：https://github.com/AoiwWSG/aoiw-jinsb-source
本仓库修改了源名称和图标、修正过期校验值，并新增/修改了 Snowfall、Whale Pet 的部分。

Whale Pet 的 92 张角色表情原图来自 dsh-whale-musume，分享时请保留出处；Whale Pet 插件脚本由本仓库作者编写。

Copyright (C) 2026 Aoiw

Licensed under the GNU Affero General Public License v3.0 (AGPL-3.0).
Keep the copyright and licence notices, and share the source of modified versions.
