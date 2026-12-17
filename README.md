# 页间 · Pages & Thoughts

[打开在线编辑器](https://nonervousbutter.github.io/pages-and-thoughts/)

用一行日记和一段书摘生成 1080 × 1350 PNG。可选远山或扉页主题，支持中英文、单图和双图轮播。输入内容只在浏览器内处理。下载的 HTML 副本包含已填的草稿，请勿提交到版本库。

## 本地开发

直接打开 dist/index.html 即可使用。无需构建或安装依赖。也可以从仓库根目录启动本地服务。

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory dist
```

访问 http://127.0.0.1:8000 。dist/index.html 是手写源码，包含样式、表单和 Canvas 绘制逻辑，请勿清理 dist 目录。

- drawCard 和 coverPage 分别绘制书摘与封面。
- background 和 coverBG 缓存背景。新增主题时同步更新主题选择、缓存键和默认配色。
- wrap 与 excerpt 处理断行及字号。修改字段时同步检查 drafts、fields 和副本恢复逻辑。

## 发布前检查

在手机和桌面宽度下切换两种语言和主题，测试左右滑动、页数与百分比、长文本提示。导出两张 PNG 核对尺寸，保存 HTML 副本并重新打开检查内容。

GitHub Pages 从 gh-pages 分支根目录发布。更新 main 分支后，将 dist/index.html 同步到 gh-pages 分支的 index.html，再检查线上导出功能。
