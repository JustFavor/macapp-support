# App Support

右键大师、CleanApps 和飞檐（NotchFold）的应用官网与支持中心。使用静态 HTML 和共用 CSS，由 GitHub Pages 托管。

## 应用页面

| 应用 | 产品详情 | App Store 支持网址 | App Store 隐私网址 |
| --- | --- | --- | --- |
| 右键大师 | [详情](apps/rightclick-master.html) | [技术支持](apps/rightclick-master-support.html) | [隐私政策](apps/rightclick-master-privacy.html) |
| CleanApps | [详情](apps/cleanapps.html) | [技术支持](apps/cleanapps-support.html) | [隐私政策](apps/cleanapps-privacy.html) |
| 飞檐 | [详情](apps/notchfold-overview.html) | [中文支持](apps/notchfold.html) · [英文支持](apps/notchfold-en.html) | [中文隐私](apps/notchfold-privacy.html) · [英文隐私](apps/notchfold-privacy-en.html) |

上表的路径相对于 https://justfavor.github.io/macapp-support/ 。已对外发布的支持和隐私链接应继续指向可用页面。根目录的 [技术支持](support.html) 和 [隐私政策](privacy.html) 提供各应用的入口，后者也保留了右键大师与 CleanApps 的通用政策。

## 添加教程

1. 在 `guides/<应用目录>/` 中新增一个英文短文件名的 HTML 文件。可以从 [飞檐入门文章](guides/notchfold/first-steps.html) 复制页面结构，替换标题、描述、图标、应用导航和正文。
2. 在 [教程目录](guides/index.html) 中给该应用添加一个文章链接。应用详情和支持页的「使用指南」指向目录中的该应用分组，现有的常见问题也可以直接链接到对应文章。
3. 在浏览器中通过两个入口打开新文章，检查返回应用、支持、隐私的链接，以及窄屏上的正文和配图。

## 本地预览

在仓库目录运行 `python3 -m http.server 8000`，访问 [localhost:8000](http://localhost:8000/)。站内资源使用相对路径，可部署到 GitHub Pages 的项目子路径。

## 图片

右键大师与 CleanApps 的界面图片取自各自的 Mac App Store 产品页。飞檐的展示图使用现有的产品图标。
