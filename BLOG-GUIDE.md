# 博客使用说明

## 项目目录

- `content/posts/` 存放文章
- `content/posts/_template/` 是可复制的文章模板，包含封面图
- `static/` 存放网站图标、字体和公共图片
- `hugo.yaml` 是站点配置
- `archetypes/default.md` 是新文章默认模板

## 本地预览

```powershell
cd E:\codexWrokPlace\zyblogs
hugo server -D
```

打开 http://localhost:1313/ 。保存 Markdown 后页面会自动刷新。

## 新建文章

推荐复制 `content/posts/_template/`，将复制出的目录改成文章英文路径，例如 `redis-cache`，再编辑目录里的 `index.md`。文章目录可以放 `cover.png` 作为封面，也可以在 `images/` 目录放配图。

也可以使用命令创建文章：

```powershell
hugo new content/posts/my-article/index.md
```

## 发布文章

把文章头部的 `draft: true` 改为 `draft: false`，检查本地预览后提交：

```powershell
git add .
git commit -m "新增文章：文章标题"
git push origin main
```

GitHub Actions 会自动构建和发布。

## 导航结构

当前导航与 starter 保持一致，包含文章、系列、归档、分类、搜索和关于。`Docs/Wiki` 没有加入导航。

## 分类和系列

文章头部使用以下字段：

```yaml
categories: ["后端开发"]
tags: ["Redis", "缓存"]
series: ["Redis 学习笔记"]
```

## 封面和配图

文章目录结构：

```text
content/posts/my-article/
├── index.md
├── cover.png
└── images/
    ├── architecture.png
    └── result.png
```

文章头部配置封面：

```yaml
cover:
  image: "cover.png"
  alt: "文章封面"
  caption: "封面说明"
  relative: true
```

正文中引用同目录图片：

```markdown
![架构图](images/architecture.png)
```

## 注意事项

- 草稿文章使用 `draft: true`，线上不会显示
- 日期使用 `YYYY-MM-DD` 格式
- 图片文件名建议使用英文、数字和短横线
- 文章目录名建议使用英文，文章标题写在 `title` 字段中

## 图片防破图规则

文章封面必须和 index.md 放在同一个文章目录中，并命名为 cover.png。正文图片放在同目录的 images 文件夹中。不要把相对路径图片放到 static 目录后再写成页面资源路径。文章目录名使用英文或数字，图片文件名也使用英文、数字和短横线。
