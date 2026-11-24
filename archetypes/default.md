---
title: "{{ replace .File.ContentBaseName `-` ` ` | title }}"
date: {{ .Date }}
draft: true
tags: []
categories: []
summary: ""
cover:
  image: ""
  alt: ""
  caption: ""
---

正文从这里开始写。

<!--more-->

## 小标题

写完把 front matter 里的 `draft: true` 改成 `false`；想先看看效果就用 `hugo server -D`。
