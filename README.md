# 🌸 我的二次元个人主页 & Hexo Butterfly 博客

基于 **Hexo 7** 与 **Butterfly 5**（已调教为二次元可爱简洁风）构建的个人主页 + 博客项目，支持一键推送 GitHub 自动部署，并完美适配**自定义域名**（支持 GitHub Pages 或 Cloudflare Pages）。

---

## 一、快速本地预览

```bash
cd /home/tsumugi/my-blog

# 如果你使用 NixOS 且未全局安装 Node.js，直接用内置的 shell.nix 启动：
nix-shell --run "npm run dev"

# 如果已全局安装 Node.js：
# npm install && npm run dev
```

浏览器打开 `http://localhost:4000` 即可实时查看效果。

---

## 二、修改为你的个人主页信息

只需要改两个配置文件 + 两张图片：

1. **站点基本信息与域名**：编辑 `_config.yml`，把 `title`、`author`、以及 `url`（改成你的自定义域名，如 `https://yourdomain.com`）换成你的。
2. **Butterfly 主题与个人名片配置**：编辑 `_config.butterfly.yml`（头像、打字机语录、公告栏、社交链接、配色、评论区等，都有中文注释）。
3. **头像与横幅图**：直接替换以下两张图片（已内置默认二次元插画）：
   - `source/img/avatar.jpg`（头像）
   - `source/img/banner.jpg`（顶部横幅与默认文章封面）
4. **友链卡片**：编辑 `source/_data/link.yml`。
5. **关于我页面**：编辑 `source/about/index.md`。
6. **额外可爱样式微调**：编辑 `source/css/custom.css`。

---

## 三、推送到 GitHub 并自动部署 + 绑定自定义域名

### 方案 A：GitHub Pages（最简单，只用 GitHub 账号）

1. 在 GitHub 上新建一个仓库（如 `my-blog` 或 `你的用户名.github.io`，设为 Public）。
2. 在本地项目目录下初始化并推送代码：
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "feat: 初始化 Hexo Butterfly 个人主页与博客"
   git remote add origin https://github.com/你的用户名/你的仓库名.git
   git push -u origin main
   ```
3. 打开 GitHub 仓库 → **Settings → Pages**：
   - **Source** 选择 **GitHub Actions**（项目已内置 `.github/workflows/deploy.yml`，推送后自动构建上线）。
4. **绑定你自己的域名**：
   - **绑子域名（如 `blog.example.com` 或 `www.example.com`）**：
     在域名服务商后台添加一条 `CNAME` 记录，主机记录填 `blog`（或 `www`），记录值填 `你的用户名.github.io`。
   - **绑根域名（如 `example.com`）**：
     添加 4 条 `A` 记录（主机记录 `@`），记录值分别为：
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - 在项目 `source/` 目录下新建文件 `CNAME`（无后缀），里面只写一行你的域名（例如 `example.com`），再 `git push`。
   - 回到 GitHub 仓库 **Settings → Pages → Custom domain** 填入你的域名，等 DNS 生效后勾选 **Enforce HTTPS** 即可自动开启免费 SSL 证书！

### 方案 B：Cloudflare Pages（国内访问更稳、支持全球 CDN）

1. 把代码推送到 GitHub（仓库可以设为 Private 私有）。
2. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Workers 和 Pages → 创建 → Pages → 连接到 Git**，选中你的博客仓库。
3. 构建设置填：
   - **构建命令**：`npm run build`
   - **构建输出目录**：`public`
4. 点击部署，几十秒后上线。
5. 在项目页点 **自定义域** 输入你的域名，按提示配置 DNS 即可自动签发 HTTPS。

---

## 四、日常写新博客

```bash
# 创建新文章（会在 source/_posts/ 下生成对应 .md 文件）
nix-shell --run 'npm run new "文章标题"'

# 写完后推送，云端自动部署上线
git add .
git commit -m "post: 更新文章"
git push
```
