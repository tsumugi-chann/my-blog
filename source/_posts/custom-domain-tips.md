---
title: 静态博客自定义域名与 Butterfly 个性化小贴士 ✨
date: 2027-01-01 00:30:00
categories:
  - 技术笔记
tags:
  - GitHub Pages
  - Cloudflare
  - 自定义域名
description: 零运维托管静态博客、绑定自定义域名，以及快速个性化 Butterfly 主题的方法。
---

把静态博客托管在 **GitHub Pages** 或 **Cloudflare Pages** 上之后，再绑定自己的专属域名，就彻底拥有了一个零运维、自动 HTTPS 的个人站点。

## 为什么推荐静态托管？

| 维度 | 传统服务器 + 面板 | 静态 Pages（Hexo） |
| :--- | :--- | :--- |
| 运维成本 | 需要维护系统、续签证书、防扫描 | **零运维**，自动构建 + 自动 HTTPS |
| 访问速度 | 受限于单台服务器带宽 | **全球 CDN 边缘加速** |
| 迁移难度 | 需要打包数据库与站点目录 | **全在 Git 仓库里**，永不丢失 |
| 费用 | 每年服务器续费 | **免费**（只需域名费） |

## 个性化你的 Butterfly 主题

打开项目根目录的 `_config.butterfly.yml`，你可以自由修改：

1. **头像与横幅图**：替换 `source/img/avatar.jpg` 和 `source/img/banner.jpg`
2. **个人名片与打字机语录**：修改 `subtitle.sub`、`aside.card_author`、`social`
3. **友链与作品展示**：编辑 `source/_data/link.yml`
4. **开启评论区**：配置免费的 [Giscus](https://giscus.app/zh-CN) 或 [Twikoo](https://twikoo.js.org/)，让来访的小伙伴留言互动
5. **额外样式微调**：所有自定义美化都可以写在 `source/css/custom.css`，不会影响主题升级

更多详细部署与绑定自定义域名步骤，请直接查看项目根目录的 `README.md`！
