# 学术个人主页模板（参照西湖大学张岳教授主页）

本站点为纯静态 **HTML + CSS + 原生 JavaScript** 实现，无任何外部 CDN 或构建工具依赖，双击即可在本地预览，也可以直接部署到 GitHub Pages。

## 文件结构

```text
├── index.html                    # 个人主页（简介、快捷链接、置顶报告、招生、研究兴趣、著作与课程）
├── publication.html              # 论文列表（支持按主题筛选、按年份自动隐藏、可展开/复制 BibTeX）
├── teaching.html                 # 教学课程与讲义链接
├── 资料提交清单.md               # 上传材料与待填信息核对清单
├── assets/
│   ├── style.css                 # 统一样式表（经典学术白底卡片风格，适配手机端与打印）
│   ├── publications.js           # 论文页主题筛选与 BibTeX 展开/复制脚本
│   ├── avatar.svg                # 证件照占位图（建议替换为 avatar.jpg / avatar.png）
│   ├── research-overview.svg     # 研究框架配图占位图（可替换或删除）
│   └── book-cover.svg            # 著作封面占位图（可替换或删除）
├── pub/                          # 简历（cv.pdf）、学位论文（thesis.pdf）
│   ├── papers/                   # 论文 PDF（可选）
│   └── slides/                   # 学术报告 / Keynote 的 PPTX 或 PDF
└── teaching/                     # 课程讲义下载目录
    ├── undergrad_2026/           # 本科课程讲义（可按课程重命名）
    └── grad_2026/                # 研究生课程讲义（可按课程重命名）
```

## 快速定制指南

1. **替换个人头像与基本信息**
   - 将个人照片放到 `assets/avatar.jpg`（推荐竖版比例，如 300×360 以上）。
   - 在 `index.html`、`publication.html`、`teaching.html` 的 `<header>` 中修改姓名、职称、学校、电话、邮箱及 `src="assets/avatar.jpg"`。
2. **填写个人简介与链接**
   - 打开 `index.html`，替换所有 `[...]` 占位内容。
   - 可将简历 PDF 放入 `assets/cv.pdf`（或 `pub/cv.pdf`）并更新 `My CV` 的 `href`。
   - 若不需要 **Book / Monograph**、**Online Courses** 或置顶公告栏，直接注释或删除对应 HTML 块即可。
3. **添加论文与主题标签**
   - 打开 `publication.html`，修改顶部的 `<button class="topic-btn" data-topic="t1">...</button>` 标签名称。
   - 在 `<ul class="pub-list">` 中复制一个 `<li>` 条目，并在 `data-topics="t1 t2"` 中填入对应主题代号（多个用空格分隔）。
   - 主题筛选会自动隐藏没有匹配论文的年份和分类，无需手动维护年份列表。
4. **添加课程与讲义**
   - 打开 `teaching.html`，修改课程信息，并将讲义 PDF/PPTX 放入 `teaching/` 目录后更新链接。

## 部署到 GitHub Pages

1. 在 GitHub 上新建公开仓库，仓库名设为 `<你的用户名>.github.io`。
2. 将本目录内所有文件推送到仓库的 `main` 分支：
   ```bash
   git init
   git add .
   git commit -m "Initial academic homepage"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<你的用户名>.github.io.git
   git push -u origin main
   ```
3. 打开仓库 **Settings → Pages**，在 **Source** 中选择 `Deploy from a branch`，分支选择 `main` / `/ (root)`，保存后几分钟即可通过 `https://<你的用户名>.github.io/` 访问。
