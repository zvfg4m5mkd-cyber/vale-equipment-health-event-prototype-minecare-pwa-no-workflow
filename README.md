# XGSS 设备健康与事件管理 MineCare-style PWA 原型

这是一个可以直接部署到 GitHub Pages 的 PWA 原型包。本版本**不包含激活状态的 `.github/workflows/deploy.yml`**，用于规避 GitHub 提交 workflow 文件时常见的权限问题。

## 推荐部署方式：Deploy from a branch / docs

1. 新建 GitHub 仓库。
2. 将本 ZIP 解压后的全部文件上传到仓库根目录并 commit。
3. 进入仓库 `Settings → Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/docs`。
6. 保存后，GitHub Pages 会直接发布 `docs/` 里的静态 PWA 文件。

> 这种方式不需要 `.github/workflows/deploy.yml`，因此不会遇到 “workflow file cannot be committed / requires workflow permission” 的问题。

## 本地开发

```bash
npm install
npm run dev
```

## 本地构建

```bash
npm run build
```

构建结果会输出到 `dist/`。如果你想重新生成 GitHub Pages 静态目录，可以把 `dist/` 的内容复制到 `docs/`。

## 目录说明

```text
.
├── docs/                         # GitHub Pages 直接发布目录，已内置静态构建结果
│   ├── index.html
│   ├── 404.html
│   ├── manifest.webmanifest
│   ├── service-worker.js
│   ├── assets/
│   └── PWA 图标文件
├── src/                          # React 原型源码
├── public/                       # PWA 静态资源源目录
├── optional-workflow-not-active/ # 可选 workflow 模板，不会被 GitHub 当作 Actions 流程执行
├── package.json
├── vite.config.js
└── tailwind.config.js
```

## PWA 说明

`docs/` 中已包含：

- `manifest.webmanifest`
- `service-worker.js`
- `offline.html`
- PWA 图标
- `404.html` SPA fallback

部署到 HTTPS 的 GitHub Pages 后，浏览器会自动注册 Service Worker，并支持安装为 PWA。
