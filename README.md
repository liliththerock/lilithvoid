# Lilith — 通用 AI 助手官网

Lilith 通用 AI 助手官网 + 对话演示，域名 lilithvoid.com。
名字有末日感，产品是通用 AI 助手，不是末日主题 AI。

## 部署到 Cloudflare Worker

1. 在 GitHub 创建公开仓库 `liliththerock/lilithvoid`，把 `index.html` 和本 README 推到 `main` 分支。
2. Cloudflare → Workers & Pages → 建立应用程式 → 选择 GitHub 仓库 `liliththerock/lilithvoid`，分支 `main`。
3. 专案名称：`lilithvoid`；Build command 留空；部署。
4. 部署完成后会得到 `lilithvoid.liliththerock.workers.dev`。
5. 域名已在 Cloudflare 管理（lilithvoid.com，Nameserver 已移入 Cloudflare）。
   到 Worker 的「网域」页面 → 新增网域 → 输入 `lilithvoid.com`，Cloudflare 会自动创建 DNS 记录并签发证书。

## 本地文件

- `index.html`：官网单页（含对话演示，全部在浏览器本地运算，无后端、无登录）
