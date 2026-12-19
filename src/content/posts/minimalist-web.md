---
title: Notes on Keeping a Plain Static Blog
date: 2026-12-12
summary: Why plain Markdown files, clean typography, and zero client-side bloat age well.
---

A personal blog has one job: hold your writing cleanly for years without demanding constant maintenance.

## Design principles

1. **Plain files first.** Every post is a standalone Markdown file in Git. Even if the generator changes ten years from now, the text remains untouched.
2. **Readable by default.** Wide margins, steady line height, clear contrast, and serif typography tuned for both English and Chinese prose.
3. **Zero client JavaScript.** Pages render as pure static HTML and CSS, loading instantly on any network.

```ts
// Build once, serve everywhere as static HTML.
export const philosophy = {
  format: 'markdown',
  javascript: 0,
  hostingCost: '$0/month',
};
```

Feel free to replace or delete this sample entry whenever you are ready.
