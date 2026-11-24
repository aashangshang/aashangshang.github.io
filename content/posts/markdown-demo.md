---
title: "Markdown 语法速查（含效果演示）"
date: 2026-11-24T20:30:00+08:00
draft: false
tags: ["Markdown", "写作"]
categories: ["备忘"]
summary: "一页看完常用 Markdown 写法，顺便验证主题的代码块、表格、引用、任务列表和脚注渲染是否正常。这篇看完可以删。"
---

这篇是给主题做"验收"用的：把常用的 Markdown 元素都摆一遍，看渲染效果，也当下笔时的速查表。不需要了直接删掉这个文件即可。

<!--more-->

## 文本样式

**加粗**、*斜体*、~~删除线~~、`行内代码`、[链接](https://gohugo.io)。

## 列表

- 无序列表
- 第二项
  - 嵌套一层
- 第三项

1. 有序列表
2. 第二步
3. 第三步

## 任务列表

- [x] 搭好 Hugo 站点
- [x] 套上主题
- [ ] 写满十篇文章
- [ ] 绑定自己的域名

## 引用

> 写作是把想清楚的事情写下来，而不是把写下来的事情想清楚。
>
> —— 某个深夜

## 代码块

带语言标记会自动高亮，右上角有复制按钮：

```go
package main

import "fmt"

func main() {
	topics := []string{"Hugo", "GitHub Pages"}
	for _, t := range topics {
		fmt.Println("learning:", t)
	}
}
```

```bash
hugo new content posts/hello.md
hugo server -D
```

## 表格

| 命令 | 作用 | 常用参数 |
| --- | --- | --- |
| `hugo new` | 新建内容 | `content posts/x.md` |
| `hugo server` | 本地预览 | `-D` 含草稿 |
| `hugo` | 构建静态文件 | `--minify` 压缩 |

## 分隔线与脚注

---

Hugo 支持脚注语法[^1]。

[^1]: 像这样写在文末，渲染时自动编号并回链。

## 图片

把图片放到 `static/images/` 下，正文里用绝对路径引用：

```markdown
![图片说明](/images/example.png)
```

需要图注就写 HTML：

```html
<figure>
  <img src="/images/example.png" alt="示例">
  <figcaption>图片下方的说明文字</figcaption>
</figure>
```

## 正文里的折叠摘要

在想要截断的位置单独一行写 `<!--more-->`，列表页就只显示它上面的内容。
