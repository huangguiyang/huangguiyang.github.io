# huangguiyang.github.io

博客使用 GitHub Pages 和 Jekyll 发布，访问地址为 [huangguiyang.github.io](https://huangguiyang.github.io/)。

## 写文章

1. 在 `_posts/` 新建 `YYYY-MM-DD-文章名.md`，例如 `_posts/2026-12-09-reading-notes.md`。
2. 第一行用 `# 文章标题`，空一行后写正文，后续小节用 `##`。
3. 把 Markdown 文件提交并推送到 `main`。GitHub Pages 构建后会自动生成文章页，并按日期从新到旧更新首页。

```markdown
# 读书笔记

这是正文的第一段，也会用作首页摘要。

## 摘录

- 第一条笔记
```

标题取自开头的 Markdown 标题，发布日期取自文件名，使用北京时间。未来日期的文章要到对应日期并再次构建时才会显示。同一天发表多篇时，请使用不同的文件名。

图片可以使用在线地址，也可以放到 `assets/images/` 并在 Markdown 中用 `![图片说明](/assets/images/example.png)` 引用。

## GitHub Pages 设置

首次配置时，在仓库的 **Settings → Pages** 下选择 **Deploy from a branch**，将分支和目录设为 **main / (root)**，保存后 GitHub 会自动部署。部署进度在仓库的 **Actions** 中查看。

## 本地预览

安装 Ruby 3.3 和 Bundler 后，运行下面两条命令。

```sh
bundle install
bundle exec jekyll serve
```

打开 <http://localhost:4000>。
