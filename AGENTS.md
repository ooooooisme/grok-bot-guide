# grok-bot-guide

> 全局工程与协作规范见 ooooooisme/ai-workspace-state/governance/STANDARDS.md（本机路径：/home/xiaou/projects/ai-workspace-state/governance/STANDARDS.md）。本文件仅记录本仓库专属约束。

## 仓库分层与分支

- Tier 3 公开指南仓：Grok Bot 实操指南。默认分支 `main`。
- 线上站点对应 `ai.oooooo.hk`（Cloudflare Pages）。本仓库为 Public。

## 技术栈

- 根目录静态页：`index.html`。
- Astro 示例：`astro/`（`astro/package.json`，`site: https://ai.oooooo.hk`，`output: 'static'`）。
- Next.js 示例：`nextjs/`（`nextjs/package.json`）。
- 预览与构建产物：`preview/`、`built/`。根目录没有统一 `package.json`。

## 校验命令

```bash
# 根目录静态页：本地打开 index.html 核对
# Astro 示例
cd astro && npm install && npm run build
# Next.js 示例
cd nextjs && npm install && npm run build
```

各子目录使用各自的 `npm`；不要在仓库根目录假设存在统一 lockfile 或 `npm run check`。

## Always

- 改指南内容后核对应页面能打开，示例工程能按上面命令构建。
- 公开仓不写任何密钥、内部主机名口令或未脱敏运维细节。

## Ask First

- 改 Pages 部署、自定义域名或把示例工程提升为根目录应用。
- 新增大段第三方教程转载。

## Never

- 提交 `.env`、Token、Cookie 或内部基础设施凭据。
- 在根目录编造不存在的 lint / test 脚本。
- 把本仓库改回 Private 前先确认 Pages 与公开链接策略。
