# CSG 城市企业家

手机竖屏中文企业竞争策略游戏，可直接部署至 GitHub Pages。纯 HTML、CSS、JavaScript，无需 npm 安装、构建、数据库、API Key 或后端服务器。

## 部署方式一：网页上传（最简单）

1. 在 GitHub 创建一个名为 `csg-game` 的公开仓库，默认分支使用 `main`。
2. 解压本部署包，进入 `csg-github-pages` 文件夹。
3. 在仓库选择 **Add file → Upload files**，上传文件夹内部的 `index.html`、`changes.html`、`style.css`、`game.js`，然后提交。`index.html` 必须直接位于仓库根目录，不能再套一层文件夹。不要只上传 ZIP 文件。
4. 打开仓库 **Settings → Pages**，在 **Build and deployment → Source** 选择 **Deploy from a branch**。
5. Branch 选择 `main`，目录选择 `/ (root)`，点击 Save。
6. 等待部署完成，使用 Pages 页面显示的地址访问。通常为 `https://你的用户名.github.io/csg-game/`。

这种方式不需要上传 `.github` 文件夹。若仓库已有自动部署工作流，请避免同时使用两种部署方式。

## 部署方式二：GitHub Actions 自动部署

适合使用 Git 上传全部项目文件的用户。

1. 将本文件夹的所有内容（包括隐藏目录 `.github` 和 `.nojekyll`）提交到仓库根目录，分支为 `main`。
2. 打开 **Settings → Pages**，将 Source 设为 **GitHub Actions**。
3. 在 **Actions → Deploy CSG to GitHub Pages → Run workflow** 手动触发首次部署；以后每次向 `main` 推送会自动部署。
4. 完成后在 Pages 页面或工作流部署结果中打开站点地址。

如果不使用 `main` 分支，请同时修改 `.github/workflows/pages.yml` 中的分支名称。

部署指南：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
工作流指南：https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## 本地运行

在本文件夹打开终端，执行：

```bash
python3 -m http.server 5173
```

然后访问 http://localhost:5173/ 。服务器窗口需保持运行。Mac / Linux 可以使用 `python3`，Windows 安装 Python 后可使用 `py -m http.server 5173`。

## 游戏内容

- 五个市场：耳机、衣服、香水、水果、汽油。
- 市场进入与退出、产能建设、定价、生产、库存、折旧及融资。
- 五家具有不同经营风格的 AI 企业，以及可展开的策略原因。
- 城市园区、生产、运输、购物和资金变动动画。
- 经营报告、净资产排名、行业与单位说明和重新开始。

## 存档与结果

进度保存在浏览器 localStorage 中，不会上传至 GitHub。每个浏览器、设备和站点域名分别保存；从 localhost 迁移到 GitHub Pages 不会自动迁移旧进度。清除浏览器站点数据会删除存档。

第10、11或12期随机结束，按清算后净资产排名。游戏参数为教学模拟，不代表真实市场参数。没有在线多人、云端存档或真实资金交易。

## 文件结构

- `index.html`：游戏首页与经营界面
- `game.js`：竞争模拟、AI、存档和动画逻辑
- `style.css`：手机竖屏样式
- `changes.html`：行业与计价单位说明
- `.github/workflows/pages.yml`：自动部署工作流
- `.nojekyll`：静态托管标记

页面资源使用相对路径，兼容 GitHub Pages 的仓库子路径。游戏核心运行无需外部服务；说明页中的外部参考链接在点击时访问第三方网站。压缩包不包含教材 PDF、Word 原件、个人存档或访问凭据。
