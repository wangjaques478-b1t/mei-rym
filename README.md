# Mei RYM

在专辑页显示 [Rate Your Music](https://rateyourmusic.com) 社区评分的 Android 第三方音乐播放器，基于 Mei v2.2.0（https://github.com/ljyh223/Mei ，Apache License 2.0）。

本仓库只用于分发 APK（Releases 页面），不包含源码。

## 下载

到 [Releases](../../releases) 下载：

- `MeiRYM-*-arm64-v8a-debug.apk`：绝大多数安卓手机安装这个
- `MeiRYM-*-x86_64-debug.apk`：模拟器 / x86 设备

- applicationId 为 `com.ljyh.mei.rym`，可与原版 Mei 同时安装
- debug 签名，仅用于个人测试

## 功能

- 专辑详情页在专辑头部与播放按钮之间显示一行「RYM ★ 4.33 · 111,895 人评分 · Art Rock」，点击可在内置 RYM 网页打开对应发行页
- 打开专辑时只查一次：搜索页只取第一个结果，读取发行页后只记住「专辑 ID → 发行页路径」，评分不落盘、不上传
- 记住的链接失效（404/410/解析失败）会自动重搜一次；专辑页菜单可「重新匹配 RYM 发行」「指定 RYM 发行链接」「登录或验证 RYM」
- 遇到人机验证或未登录时暂停自动查询；到内置 RYM 网页完成登录或验证后返回专辑页，点评分行上的「重试」即可
- 评分已显示时，行内的刷新图标可重新读取；RYM 网页退出后保持运行，不会冻结
- 设置 → 账号与内容来源 → RYM 评分：开关、登录/验证入口、清除发行链接记忆

## 说明

- 评分数据来自 Rate Your Music 公开页面，本项目与 Rate Your Music 无关，也未获其认可
- 上游 Mei 及第三方组件的许可：Apache License 2.0（见 LICENSE、THIRD_PARTY_NOTICES）；USB 原生传输部分保留 NeriPlayer 署名
- 仅用于学习与个人使用，请遵守 RYM 与网易云音乐的服务条款
