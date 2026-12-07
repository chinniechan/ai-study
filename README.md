# AI 学习地图

一个无需构建工具的中文 AI 入门学习平台，适合从模型原理学到 AI 应用工程。

## 本地查看

直接打开 `outputs/index.html` 即可学习。页面和课程不依赖外部资源；学习进度保存在当前浏览器中。

## 发布到 GitHub Pages

仓库中的 GitHub Actions 工作流会把 `outputs/` 发布为 Pages 网站。首次在联网状态打开网站后，Service Worker 会缓存页面，之后可离线查看。浏览器可能需要几秒钟完成首次缓存。

要启用 Pages：在仓库 Settings → Pages → Build and deployment 中选择 GitHub Actions。之后推送到 `main` 分支会自动发布。
