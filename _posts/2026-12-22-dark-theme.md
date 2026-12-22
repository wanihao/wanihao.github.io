---
layout: post
title: "暗色主题说明"
date: 2026-12-22
categories: blog
tags: [jekyll, dark-theme]
---

这个博客的页面使用暗色背景（`#141416`），搭配柔和的浅色文字（`#d8d8dc`），长时间阅读也不刺眼。

配色写在 `assets/css/main.scss` 的 CSS 变量里，例如：

```scss
:root {
  --bg: #141416;
  --text: #d8d8dc;
  --accent: #7aa2e3;
}
```

链接用蓝色（`#7aa2e3`），悬停时变亮，方便识别。