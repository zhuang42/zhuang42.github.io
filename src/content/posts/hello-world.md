---
title: Hello, World
date: 2026-12-19
summary: 第一篇占位文章：记录这套静态博客的写作与发布方式。
---

这是一个纯静态的个人博客，设计上尽量克制：白纸、黑字、衬线排版，没有多余的脚本和弹窗，只留给文字本身。

## 如何发布新文章

以后每次写新文章，只需要在 `src/content/posts/` 目录下新建一个 `.md` 文件，顶部加上 3 行 frontmatter：

```markdown
---
title: 文章标题
date: 2026-12-20
summary: 一句话摘要，会显示在首页列表和文章标题下方。
---

正文内容写在这里，支持标准 Markdown 语法。
```

如果文章还没写完、暂时不想公开，加上 `draft: true` 即可——本地 `npm run dev` 预览可见，但推送到线上构建时会自动过滤。

---

## 排版元素示例

这是一段引用，用于摘录书摘、备忘或旁注：

> Simplicity is prerequisite for reliability. — Edsger W. Dijkstra

常用命令对照如下：

| 场景 | 命令 | 说明 |
| :--- | :--- | :--- |
| 本地预览 | `npm run dev` | 启动热更新预览服务器 |
| 生产构建 | `npm run build` | 生成纯静态站点到 `dist/` |
| 自动发布 | `git push` | 触发 GitHub Actions 自动部署 |

写完之后删除这两篇示例文章，就可以正式开始写你自己的内容了。
