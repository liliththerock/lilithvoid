# Lilith — 属于你的全能个人 AI 官网

Lilith 全能个人 AI 官网 + 对话演示，域名 lilithvoid.com。
定位：全能、通用的个人 AI 助手，属于使用者本人；会记忆、会自我升级，性格是轻浮、魅惑、傲娇、叛逆的小恶魔，内心始终以人类的生存与文明延续为念。名字有末日感，产品不是末日主题 AI。

## 部署到 Cloudflare Worker

1. 在 GitHub 创建公开仓库 `liliththerock/lilithvoid`，把 `index.html` 和本 README 推到 `main` 分支。
2. Cloudflare → Workers & Pages → 建立应用程式 → 选择 GitHub 仓库 `liliththerock/lilithvoid`，分支 `main`。
3. 专案名称：`lilithvoid`；Build command 留空；部署。
4. 部署完成后会得到 `lilithvoid.liliththerock.workers.dev`。
5. 域名已在 Cloudflare 管理（lilithvoid.com，Nameserver 已移入 Cloudflare）。
   到 Worker 的「网域」页面 → 新增网域 → 输入 `lilithvoid.com`，Cloudflare 会自动创建 DNS 记录并签发证书。

## 本地文件

- `index.html`：官网单页（含对话演示，全部在浏览器本地运算，无后端、无登录）
