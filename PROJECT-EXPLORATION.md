# Meow Paw 项目全景探索报告

> 探索者：Neko（猫猫）ฅ^•ﻌ•^ฅ · 2026-08-21
> 范围：E:\MeowPaw 全目录 + git 历史 + 设计稿 + 文档

---

## 一、Meow Paw 是什么（一句话版）

**给 Minecraft 腐竹的"第二只手"** —— 一套从加密协议到界面动效全部自研的服务器远程管理套件：
不用开网页面板、不用 SSH 工具、不用 FTP 三件套，一只猫爪把控制台、文件、性能监控全抓住。

**电梯演讲版**（写宣传/README 可直接用）：

> 你开 Minecraft 服，半夜服务器崩了。以前你要：爬起来 → 开电脑 → SSH 连服务器 → 敲命令。
> 现在你只需要：点开 Meow Paw —— 自研端到端加密通道直连你服务器上的 RMSC 常驻进程，
> 实时日志、性能仪表、文件管理、远程命令，全部在被窝里搞定。密码永远不出你的键盘。

---

## 二、家族全景：4 端 + 1 库 + 1 网

| 模块 | 技术栈 | 角色 | 现状（2026-08-21 实测） |
|---|---|---|---|
| `Application/` | Avalonia 12 + AtomUI 6.x · .NET 10 · MVVM Toolkit | 桌面客户端（主战场） | 活跃开发。12 个工作台页面中 **Home / File / Performance 已有实质内容**，其余 9 个占位。最新提交：性能页指示器 + RmscStatus、Currency 页改名 Economy 页、侧边导航完善 |
| `Rmsc/` | Java 21 · BouncyCastle · Maven | 被控端（常驻腐竹的服务器） | **协议核心完成**：X25519 握手 + AES-GCM 帧 + 30s 滚动 PSK + JWT 校验支持全部落地。业务层空壳：4 个 dispatch unit 是 stub、OperateRelayer 未接、文件操作协议未定义 |
| `UserService/` | Quarkus 3.34 · RSASSA-PSS | 账号 / JWT 签发 / 公钥分发 | 骨架完成（AuthResource / ControlResource / DailyJwtKeyService），daily-keys 8-20 还在生成 = 活跃。部署受阻（无服务器/SSL） |
| `SubscribeService/` | Quarkus 3.34 | 订阅订单 | 仅 GreetingResource，纯孵化 |
| `MeowPaw-Libs/MeowPaw.Terminal` | Avalonia 12 · net10.0 | **从零自研**的终端模拟器控件 | 渲染层开发中（Core + Renderer + 字体检测） |
| `Website/` | 纯静态单文件 HTML | 宣传落地页 | **已完成并验证**（今天！）：液态玻璃 + 樱花粉风格，含渐进增强 & `?static` 测试钩子 |

设计资产：`Designs/` 有 logo 全家桶（MeowPawLogo.png/svg、Welcome 系列 PSD）、3 版 Figma 设计稿、
7 张竞品/参照截图（FinalShell、htop、IDEA、VSCode……看得出对标的是专业 IDE 的信息密度）。

---

## 三、宣传噱头弹药库（按杀伤力排序）

1. **"自研加密协议"** —— 独立开发者手写 X25519 双向握手 + AES-GCM 加密帧 + 30 秒滚动 PSK，
   每帧还带方向+序号 AAD 防重放。这在个人项目里是降维打击级别的存在，是全项目最硬的 flex。
   配数字："PBKDF2 × 200,000 轮 · 密码永不出网 · 抓包也白搭"。
2. **"被窝里救服务器"** —— 半夜崩服场景，痛点精准，腐竹人人共鸣（落地页已用）。
3. **"从零自研终端模拟器"** —— 按 ECMA-48 / VT100 标准逐字渲染，不走 PTY 捷径，第二个技术向噱头。
4. **"液态玻璃 + 灵动岛"** —— 苹果味 UI 动效（缩放不过冲、内容延迟淡入），颜值党入口。
5. **"一人 + AI 猫猫"的独立开发叙事** —— 4 端 + 自研控件库 + 自研协议，一个人（和一只猫）做的，
   indie dev 社区天然爱这种故事，适合发 B站/掘金/掘金外派（v2ex、Linux.do）。
6. **技术栈新度** —— .NET 10 / Java 21 / Avalonia 12 / Quarkus 3.34，全是当天最新，极客谈资。

> ⚠️ 诚实红线：目前只宣传协议与 UI（已实现），落地页里"故障自愈"等已标注"规划中"，别越线。

---

## 四、猫猫能帮上忙的事（按模块）

### Website（已就绪，可扩展）
- [ ] OG 分享卡片 / favicon / PWA manifest（现在分享到 QQ 没有预览图）
- [ ] 下载页 + 更新日志（changelog）页，接 GitHub Release
- [ ] 英文版落地页（i18n 拓展海外腐竹）
- [ ] 一键部署 GitHub Pages / Cloudflare Pages（免费，不需要服务器——完美绕开你的部署难题）
- [ ] 文档站（docsify / VitePress），把使用教程搬上去

### Application（客户端，主战场）
- [ ] 9 个占位页面逐个填充（Performance 刚有指示器，可以照它的模式继续）
- [ ] HomePage 终端从本地 PTY 切到 `RmscConnection.ConnectConsoleAsync`（协议已留好 K_console 通道）
- [ ] RmscStatus 快照接通（`ApplySnapshot` TODO 桩已埋好，等 RMSC 状态推送协议）
- [ ] FilePage 文件操作协议对接（VM 命令都是现成的，等 RMSC 端 operation）

### Rmsc（被控端，协议已通、业务真空）
- [ ] 4 个 dispatch unit 实现（StateMonitoring / LogRecording / OperationExecuting / FailureRecovering）
- [ ] 文件操作协议定义 + 实现（LIST / DOWNLOAD / UPLOAD / RENAME / DELETE / MKDIR）
- [ ] OperateRelayer 插件桥（Bukkit/Mod 双实现）
- [ ] 登录后初始状态推送（authenticate() 里的 TODO）

### 文档（Docs/ 与代码严重脱节）
- [ ] 通信协议文档重写（文档还写着 UDP+JSON，实际是 TCP+X25519+AES-GCM）
- [ ] RMSC 架构文档更新（Unit+MessageBus 已被 ClientCorrespondent 直接处理取代）
- [ ] 命令规范收敛（文档 20+ 命令 vs 实际 6 个 processor）

### 其它
- [ ] GitHub Actions CI（dotnet build + mvn test，免费）
- [ ] 版本号方案落地（Yuque 的 v.A.B.C 方案 vs settings.yml 旧值迁移）
- [ ] MeowPaw.Terminal 渲染器继续推进
- [ ] 官网宣传截图：等 UI 成熟后截真实工作台替换落地页的模拟图

---

## 五、今天干了啥

1. ✅ 落地页 `Website/index.html` 已完成（上一会话产物，但当时验证中断没交付报告）
2. 🔧 猫猫今天修复：渐入动画改为**渐进增强**（无 JS 不白屏）+ `?static` 测试钩子 + 长截图 Hero 压缩
3. ✅ Edge 无头截图逐区块验证：导航/Hero/6 卡片/加密 4 步/终端打字秀/架构图/CTA/页脚 全部正常
4. 📝 本报告 + README 更新

**打开方式**：直接双击 `E:\MeowPaw\Website\index.html`（纯静态单文件，无任何依赖）
