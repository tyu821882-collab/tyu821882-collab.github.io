# My Blog (Beginner-Friendly Static Site)

This is a no-build, no-dependency personal blog. You can open it by double-clicking `index.html`.

## 第一步：打开并预览

方式 A（最简单）：直接双击打开：
- `index.html`

方式 B（推荐，更接近真实部署）：用本地服务器预览（需要 Python）：
- PowerShell 里运行：
  - `cd C:\Users\86181\Documents\Playground\my-blog`
  - `py -m http.server 5173`
- 浏览器打开：`http://localhost:5173`

## 第二步：改成你的信息

1. 打开 `index.html` / `about.html` / `posts\2026-03-10-hello-world.html`
2. 搜索 “你的名字”，替换为你的名字或昵称
3. 把 `yourname@example.com` 和 GitHub 地址改成你的

## 第三步：发布一篇新文章

1. 复制 `posts\2026-03-10-hello-world.html`
2. 重命名为 `YYYY-MM-DD-your-title.html`
3. 修改标题和正文
4. 打开 `index.html`，在“最近文章”里复制一张卡片，改链接和文字

想要我带你部署到 GitHub Pages（免费域名、自动发布）的话，告诉我你是否有 GitHub 账号即可。
