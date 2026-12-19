# zzhuang's Blog

极简静态个人博客，基于 [Astro](https://astro.build/) 构建，使用纯 Vanilla CSS 排版，自动通过 GitHub Actions 部署到 `https://zhuang42.github.io`。

## 日常写作流程

1. 在 `src/content/posts/` 下新建一个 `.md` 文件（如 `my-new-post.md`）：

   ```markdown
   ---
   title: 你的文章标题
   date: 2026-12-20
   summary: 一句话摘要
   draft: false
   ---

   正文内容……
   ```

2. 本地预览（可选）：

   ```bash
   npm install
   npm run dev
   ```

3. 推送到 `main` 分支即可自动发布：

   ```bash
   git add .
   git commit -m "post: add my new post"
   git push
   ```

## 自定义配置

- 站点名称、简介、GitHub 链接：`src/site.ts`
- 关于页面：`src/pages/about.astro`
- 全局排版与配色：`src/styles/main.css`
- 日后绑定独立域名（例如 `zzhuang.dev`）：
  1. 修改 `astro.config.mjs` 和 `src/site.ts` 中的站点 URL。
  2. 在 GitHub 仓库 **Settings → Pages → Custom domain** 中填入自定义域名，并在域名 DNS 处解析至 `zhuang42.github.io`。
