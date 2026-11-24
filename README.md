# 拾光札记

基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 的个人博客，托管在 GitHub Pages。
推送到 `main` 分支即自动构建发布，不需要服务器。

## 一、本地预览

Hugo 已安装在本机：`C:\Users\shangshang\bin\hugo\hugo.exe`（建议把这个目录加进系统 `PATH`，之后就能直接用 `hugo` 命令）。

```bash
cd blog
hugo server -D          # 打开 http://localhost:1313
```

`-D` 表示连草稿一起渲染。改文件浏览器会自动刷新。

## 二、写一篇新文章

```bash
hugo new content posts/文章标题.md
```

生成的文件在 `content/posts/`，front matter 说明：

```yaml
title: "标题"
date: 2026-11-24T21:00:00+08:00
draft: false            # true = 草稿，不会被发布
tags: ["标签1"]
categories: ["分类1"]
summary: "显示在列表里的一句话摘要"
```

写正文时：`## 二级标题` 会进入右侧目录，`<!--more-->` 之前的文字用于列表页摘要，图片放 `static/images/` 后用 `/images/xxx.png` 引用。

## 三、发布

```bash
git add -A
git commit -m "post: 文章标题"
git push
```

GitHub Actions 会自动构建，约 1 分钟后线上生效。进度可在仓库 **Actions** 标签页查看。

## 四、首次上线要做的三件事

1. 在 GitHub 新建仓库，名字必须是 **`你的用户名.github.io`**。
2. 关联并推送（把 `yourname` 换成你的用户名）：

```bash
git remote add origin https://github.com/yourname/yourname.github.io.git
git push -u origin main
```

3. 仓库 **Settings → Pages → Source** 选择 **GitHub Actions**。

## 五、把占位信息换成自己的

| 文件 | 需要改的地方 |
| --- | --- |
| `hugo.toml` | `baseURL`、`title`、`params.author`、`params.description`、`homeInfoParams`、`socialIcons`、`editPost.URL` |
| `content/about.md` | 自我介绍、邮箱、社交账号 |
| `static/favicon.svg` | 站点图标（替换成自己的，或删掉 `params.assets` 里的五行） |

批量替换最省事：

```bash
# 在 blog 目录下，把 yourname 全部替换成你的 GitHub 用户名
grep -rl yourname --exclude-dir=themes --exclude-dir=public . | xargs sed -i 's/yourname/你的用户名/g'
```

## 六、目录说明

```
blog/
├── hugo.toml                 # 站点主配置
├── content/
│   ├── posts/                # 文章（每个 .md 一篇）
│   ├── about.md              # 关于页
│   ├── archives.md           # 归档页（layout: archives）
│   └── search.md             # 搜索页（layout: search）
├── static/
│   ├── favicon.svg
│   └── images/               # 文章配图
├── assets/css/extended/      # 自定义样式，覆盖主题用
├── themes/PaperMod/          # 主题（已 vendor 进仓库，无需 submodule）
└── .github/workflows/hugo.yaml  # 自动部署流程
```

## 七、主题升级

主题是以代码形式放在 `themes/PaperMod/` 里的，升级时重新拉一次覆盖即可：

```bash
rm -rf themes/PaperMod
git clone --depth=1 https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
rm -rf themes/PaperMod/.git
hugo server      # 确认没问题再提交
```

## 八、备忘

- 改完 `hugo.toml` 一定要本地跑一次 `hugo server`，配置写错会直接构建失败。
- `baseURL` 写错会导致线上白屏 / 无样式；Action 里用 `--baseURL` 自动覆盖，所以推送部署一般不受影响。
- 想换主题：把新主题放进 `themes/`，改 `hugo.toml` 里的 `theme`，再按新主题文档调整参数。
