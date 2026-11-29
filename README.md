# Xuan Blog

> 访问地址：[https://blog.vibe-show.com](https://blog.vibe-show.com)（通过 vibe-show 边缘反代驱动，源站托管于 Cloudflare Pages）

围绕**后端架构、AI Agent 工程、服务器基建与主流 AI 订阅实测**构建的极简个人技术博客，支持通过 `content/posts/*.md` 编写 Markdown 文章并配合 Cloudflare Pages 自动构建发布。

## 本地开发

```bash
npm install
npm run dev
```

生产构建：

```bash
npm run build
```

## 写文章与发布流程（`git push` 自动部署）

无需修改 React 或 TypeScript 代码，平时写文章只需在 `content/posts/` 目录下新建 `.md` 文件：

```markdown
---
title: 文章标题
date: 2026-06-01
category: 后端
tags: 分布式, MySQL
summary: 一句话摘要说明
featured: true
shelfId: backend-arch
relatedIds: mysql-slow-query-and-cache-consistency
---

这里是正文段落……

## 小标题

- 列表项 1
- 列表项 2
```

写完后直接提交并推送：

```bash
git add content/posts/
git commit -m "post: 新增文章"
git push
```

Cloudflare Pages 监听到 GitHub 仓库的 `push` 事件后会自动执行 `npm run build`（输出目录 `dist`）并完成全网发布。

### 草稿：先上线审阅，确认后再公开

在 frontmatter 里加一行 `draft: true`，文章就是草稿：

- 不出现在首页、文章列表、专题、计数、上下篇和相关文章里；
- 直接打开 `/posts/<文件名>` 可以看到全文，页面顶部有「草稿」提示条，并带 `noindex`，不会被搜索引擎收录；
- 确认无误后删掉 `draft: true`（或改成 `false`）再推送，文章即正式发布、所有人可见。

注意：这是「不公开列出」而不是加密。草稿内容会打包进站点代码，知道链接的人都能打开，不要在草稿里放真正需要保密的信息。
