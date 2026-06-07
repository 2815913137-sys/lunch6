# 午饭搭子 Lunch Buddy 网页原型

这是一个可直接部署到 GitHub Pages / Vercel 的静态网页原型，采用单页多状态切换交互，不是整页滚动。

## 页面流程

首页偏好选择 → 匹配中 → 地图搜寻 → 搭子匹配 → 邀约确认 → 邀约成功 → 聊天 → 评价 → 完成

## 本地预览

直接双击 `index.html`，或使用 VS Code Live Server 打开。

## 部署到 GitHub Pages

1. 新建 GitHub 仓库。
2. 上传本文件夹里的全部文件。
3. 进入 Settings → Pages。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，文件夹选择 `/root`。
6. 保存后等待生成访问链接。

## 部署到 Vercel

1. 将本文件夹上传到 GitHub 仓库。
2. 在 Vercel 中 Import 该仓库。
3. Framework Preset 选择 `Other` 或保持默认。
4. Build Command 留空。
5. Output Directory 留空或填写 `.`。
6. 点击 Deploy。
