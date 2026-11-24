---
title: "用 Hugo + GitHub Pages 搭一个免费博客"
date: 2026-11-24T21:00:00+08:00
draft: false
tags: ["Hugo", "GitHub Pages", "建站"]
categories: ["教程"]
summary: "从零到上线：装 Hugo、套 PaperMod 主题、写内容、配 GitHub Actions 自动部署，以及踩过的坑。"
---

这套方案的账很好算：**Hugo 生成静态页，GitHub Pages 免费托管，GitHub Actions 免费构建**。零服务器、零费用、HTTPS 自动配好，文章就是仓库里的 Markdown 文件——哪天想迁移，打包带走即可。

下面是完整的搭建过程与关键配置。

<!--more-->

## 一、安装 Hugo

Hugo 是单文件二进制，不需要运行时。

**Windows（本机采用的方式）**

从 [GitHub Releases](https://github.com/gohugoio/hugo/releases) 下载 `hugo_extended_*_windows-amd64.zip`，解压得到 `hugo.exe`，放进任意目录并加入 `PATH`。

```bash
hugo version
# hugo v0.170.1+extended windows/amd64
```

> 推荐装 **extended** 版。普通版不支持 SCSS/Sass 编译，将来换主题时容易报错。

**macOS / Linux**

```bash
brew install hugo          # macOS
sudo apt install hugo      # Debian / Ubuntu
```

## 二、创建站点

```bash
hugo new site blog --format toml
cd blog
git clone --depth=1 https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

主题这里**直接克隆进 `themes/` 并把 `.git` 删掉**（也就是 vendor 进仓库），而不是用 git submodule。好处是任何人 `git clone` 下来都能直接构建，CI 也不用加 `submodules: recursive`；代价是主题更新要手动重新拉一次。

## 三、配置 `hugo.toml`

最容易出问题的三个点，先记下来：

| 配置项 | 作用 | 踩坑点 |
| --- | --- | --- |
| `baseURL` | 站点根地址 | 项目仓库要带子路径 `/blog/`，写错会导致 CSS、图片全 404 |
| `[pagination] pagerSize` | 每页文章数 | 旧教程里的 `paginate` 在新版 Hugo 已废弃 |
| `markup.highlight.noClasses` | 代码高亮方式 | 必须是 `false`，否则主题的高亮配色不生效 |

最简可用版本：

```toml
baseURL = "https://yourname.github.io/"
title = "拾光札记"
theme = "PaperMod"

defaultContentLanguage = "zh"
hasCJKLanguage = true      # 中文按字算阅读时间

[outputs]
  home = ["HTML", "RSS", "JSON"]   # JSON 是站内搜索的数据源

[pagination]
  pagerSize = 8
```

## 四、写内容

```bash
hugo new content posts/my-first-post.md
hugo server -D
```

`content/posts/` 下每个 `.md` 就是一篇文章。front matter 里常用字段：

```yaml
---
title: "标题"
date: 2026-11-24T21:00:00+08:00
draft: false
tags: ["Hugo"]
categories: ["教程"]
summary: "显示在列表里的一句话简介"
---
```

## 五、配 GitHub Actions 自动部署

在仓库里新建 `.github/workflows/hugo.yaml`：

```yaml
name: Deploy Hugo site to Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

env:
  HUGO_VERSION: 0.170.1

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: ${{ env.HUGO_VERSION }}
          extended: true
      - uses: actions/configure-pages@v5
        id: pages
      - run: hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/deploy-pages@v4
        id: deployment
```

注意 `--baseURL "${{ steps.pages.outputs.base_url }}/"` 这一行：它让构建时的地址自动跟随仓库实际地址，所以即使 `hugo.toml` 里的 `baseURL` 一时写错，线上也不会白屏。

## 六、推上 GitHub

1. 在 GitHub 新建仓库，**仓库名必须是 `你的用户名.github.io`**，这样才能得到根路径站点 `https://你的用户名.github.io/`。
2. 推送代码：

```bash
git init -b main
git add -A
git commit -m "init: hugo blog"
git remote add origin https://github.com/yourname/yourname.github.io.git
git push -u origin main
```

3. 打开仓库 **Settings → Pages**，把 **Source** 设为 **GitHub Actions**（不是 Deploy from a branch）。
4. 等 Actions 里那条 workflow 变绿，访问 `https://你的用户名.github.io/`。

## 七、几个真实会遇到的坑

- **页面能打开但没样式**：几乎都是 `baseURL` 少了子路径，或者仓库名不是 `用户名.github.io` 却按根路径配置。
- **Actions 报 `Error: submodule` 或主题目录为空**：用了 submodule 却没加 `submodules: recursive`。本方案 vendor 主题，不会遇到。
- **改完配置线上没变**：Pages 有 CDN 缓存，等一两分钟，或用无痕窗口验证；也可以在 Actions 里点 `Re-run all jobs`。
- **中文乱码**：确认文件是 UTF-8 编码，且 `defaultContentLanguage` 与 `hasCJKLanguage` 都已设置。
- **搜索引擎搜不到**：`params.env` 必须是 `production`，否则主题会在页面里加 `noindex`。

## 日常写作流程

```bash
hugo new content posts/xxx.md   # 新建
hugo server -D                  # 预览
git add -A && git commit -m "post: xxx" && git push   # 发布
```

就这三行。剩下的时间，用来把想写的东西写清楚。
