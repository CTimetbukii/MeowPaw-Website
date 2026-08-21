# Meow Paw Website

Meow Paw 的官方宣传页（早期宣传稿）。

## 内容

- `index.html` — 官网 v2（纸与莓），单文件零依赖零 JS，直接双击打开
- `palette-preview.html` — 配色方案提案页（三套并排，定稿为 A：纸与莓）
- `MeowPawLogo.png` — 项目 Logo（复制自 `../Designs/logoes/`）
- `PROJECT-EXPLORATION.md` — 项目全景探索报告（模块状态 / 卖点 / 待办）

## 设计语言（v2 定稿：纸与莓 Paper & Berry）

JetBrains 式专业工具站方向，参考现实中工具软件官网的克制版式：

- **6 色**：纸白 `#FAF8F6` / 卡面 `#FFFFFF` / 发丝线 `#E7E2DC` / 主墨 `#201D1A` / 次墨 `#6E675F` / 莓 `#A62E5C`
- 莓色为唯一强调色，只出现在按钮、链接、序号、徽章上（<5% 面积）
- 零渐变、零 emoji、零 JS；1px 发丝线分隔；等宽字体做小标签
- 猫元素只保留两处：品牌爪印 SVG 与页脚角落的"喵。"
- 产品名只用 Meow Paw，不使用中文名

## 页面结构

1. **Hero** — 「服务器管理，从浏览器里拿出来」+ 真实握手协议记录卡
2. **数字条** — 0 面板端口 / X25519+AES-GCM / PBKDF2 ×200,000 / 30s 滚动 PSK
3. **01 差异** — Web 面板路线 vs 桌面客户端直连路线双栏对照
4. **02 特性** — 六格特性网格，每项标注真实进度（已实现/开发中）
5. **03 安全** — 四步信任链 + 帧格式图
6. **控制台** — 终端窗口示意 + 独立控制台密钥等特性
7. **04 对比** — 与 Pterodactyl / Multicraft / Crafty 的正面对照表
8. **05 下载** — Early Access CTA
9. **页脚** — 品牌 + 版权 + 角落彩蛋

## 竞品调研摘要（2026-08，来源各官网）

同类工具均为 Web 面板形态：Pterodactyl（PHP+Go+Docker，MIT）、Multicraft（商业授权）、
Crafty Controller（Python 自托管）、AMP（商业）。Meow Paw 的差异化：原生桌面客户端、
自研端到端加密协议、口令永不上传、控制台独立密钥通道、设备指纹准入。

## 部署

纯静态，丢任意静态托管（GitHub Pages / Cloudflare Pages / Nginx）即可。

## 历史

- v1（git 70e0d34）：樱花粉落地页初版（渐变玻璃风，已被 v2 取代）
- v2（当前）：纸与莓专业版——竞品调研驱动的重写，零渐变零 emoji 零 JS
