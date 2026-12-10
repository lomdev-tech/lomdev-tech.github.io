# 个人主页

一个单文件静态个人主页（`index.html`），通过 GitHub Actions 自动发布到 GitHub Pages。

## 发布方式

1. 把本目录内容推送到 GitHub 仓库的 `main` 分支。
2. 在仓库 **Settings → Pages → Build and deployment** 中，Source 选择 **GitHub Actions**。
3. 推送后 `.github/workflows/deploy.yml` 会自动运行，部署完成后在 Actions 页面的
   `deploy` 任务里可以看到站点地址，形如 `https://<用户名>.github.io/<仓库名>/`。
   若仓库名是 `<用户名>.github.io`，地址就是 `https://<用户名>.github.io/`。

## 修改内容

直接编辑 `index.html`：名字、简介、技能、项目和联系方式都在里面，
改完推送到 `main` 分支即可自动重新发布。
