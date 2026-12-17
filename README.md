# Elyst · 个人博客
纯 HTML/CSS/JS，无需安装依赖。双击 index.html 即可预览。所有示例内容均可替换。

## 部署
1. GitHub 新建公开仓库，名称为 用户名.github.io（或任意项目名）。
2. 解压 ZIP，将所有文件上传至仓库根目录，提交到 main。
3. Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save。
4. 等待 Actions 部署完成，打开 Pages 提供的地址。

## 编辑
顶部「编辑」进入后台。修改文章、个人资料、背景等，保存本地草稿仅影响当前浏览器。要让所有访客看到，下载 data.js，替换仓库根目录同名文件并提交。也可在编辑页直接提交：创建 fine-grained personal access token，仅选择目标仓库并授予 Contents: Read and write，设置有效期。不要把 Token 写入代码或分享给他人。直接发布依赖 GitHub API 和仓库权限，失败时使用手动上传。编辑入口公开，但无权限的访客只能改自己的草稿。清除草稿可恢复服务器版本。

## 图片
上传 PNG/JPEG/WebP/GIF（单张不超过4MB），图片编码保存在 data.js 中。建议压缩到 500KB 以下。也可填写 HTTPS 图片地址或仓库相对路径（先上传图片）。遮罩与模糊实时预览。

## Markdown
支持标题、粗体、行内代码、段落和简单列表；不支持完整 CommonMark、HTML、表格或代码高亮。源代码可自由修改。不要在公开仓库放私人内容。

## 参考
- GitHub 官方视频 https://www.youtube.com/watch?v=b2r9Cdvssi0
- MyST 博客案例 https://gishub.org/blog/myst-blog-template/
- Jekyll 教程案例 https://data-umbrella.github.io/jekyll-blog-tutorial
本项目为独立实现，并非上述主题的复制。
