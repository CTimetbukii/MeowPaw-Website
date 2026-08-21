# Meow Paw Website

Meow Paw 项目的前端宣传展示页面（早期宣传稿）。

## 内容

- `index.html` — 单文件落地页，无外部依赖，直接双击即可在浏览器打开
- `MeowPawLogo.png` — 项目 Logo（复制自 `../Designs/logoes/`）

## 页面结构

1. **Hero** — 标语「你的 Minecraft 服务器，一爪掌控」+ 安全特性统计条
2. **功能** — 六张功能卡片（性能环 / 远程控制台 / 文件管理 / 灵动岛浮动窗 / 设备指纹权限 / 双主题）
3. **加密协议** — 四步零信任握手时间线（PBKDF2 → 滚动 PSK → X25519 → AES-GCM）
4. **控制台** — 模拟终端打字动画 + 特性列表
5. **架构** — Client / RMSC / UserService / SubscribeService 四端协同图
6. **CTA** — 订阅发布通知（占位，待 UserService 部署后接入）

## 设计基调

液态玻璃（半透明卡片 + backdrop-filter 模糊）、樱花粉配色（对齐 Logo 的 #FEE2F4 系）、
樱花瓣飘落背景、灵动岛式弹出动画（缩放不过冲 ≤1，cubic-bezier(.22,1,.36,1)）。

## 部署

纯静态，丢任意静态托管（GitHub Pages / Cloudflare Pages / Nginx）即可。

## 开发小记

- 渐入动画为渐进增强：无 JS 环境下内容直接可见，不会白屏
- URL 加 `?static` 参数可跳过所有动画直接全显（供无头截图 / 自动化测试用）
