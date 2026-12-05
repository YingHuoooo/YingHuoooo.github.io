# YingHuoooo's Blog

https://yinghuoooo.github.io — Hexo 7 + NexT 8 (Muse). Pushing to `master` builds and publishes the site via GitHub Actions.

## 写文章

```bash
npm install                 # 第一次
npx hexo new "标题"          # 新建 source/_posts/标题.md
npm run server              # 本地预览 http://127.0.0.1:4000
git add . && git commit -m "标题" && git push   # 发布
```

图片放在 `source/images/<文章名>/`，用 `![](/images/<文章名>/01.jpg)` 引用。首页摘要截到 `<!-- more -->`。

2019 年的旧站（Hexo 3.8 + NexT 7.1 生成的 HTML）保存在标签 `archive-2019`。
