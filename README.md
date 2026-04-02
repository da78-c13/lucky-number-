# 幸运数字小程序 — 部署指南

> 只需 5 分钟，即可将这个小程序永久部署到 GitHub Pages，让微信、浏览器都能访问。

---

## 第一步：在 GitHub 创建仓库

1. 打开 **https://github.com** 并登录（用户名：`DA78-C13`）
2. 点击右上角 **+ → New repository**
3. 填写：
   - **Repository name**（仓库名）：`lucky-number`
   - **Description**：`幸运数字小程序`
   - 选择 **Public**（公开，GitHub Pages 才有效）
   - ✅ **Add a README file**（打勾）
4. 点击 **Create repository**

---

## 第二步：上传文件

创建仓库后，你会进入仓库页面。按以下步骤上传文件：

**方法 A（网页拖拽，最简单）：**

1. 在仓库页面，找到 **uploading an existing file** 的区域
2. 直接把 `github-deploy` 文件夹里的 **4 个文件** 全部拖进去：
   - `index.html`
   - `manifest.json`
   - `icon-192.png`
   - `icon-512.png`
3. 点击 **Commit changes**

**方法 B（逐个上传）：**

1. 点击 **Add file → Upload files**
2. 把上面 4 个文件全部选中上传
3. 点击 **Commit changes**

---

## 第三步：开启 GitHub Pages

1. 进入仓库 → 点击 **Settings（设置）**
2. 左侧菜单找到 **Pages**
3. **Source** 下选择：
   - Branch: `main`
   - Folder: `/ (root)`
4. 点击 **Save**
5. 等待约 1 分钟，页面顶部会出现一行绿色文字：
   > `Your site is published at https://DA78-C13.github.io/lucky-number/`

**这就是你的小程序访问地址！** 🎉

---

## 第四步：微信访问

1. 打开微信 → 搜索并访问：**https://DA78-C13.github.io/lucky-number/**
2. 打开后，点右上角 **···** → **添加到桌面**
3. 之后就可以像 App 一样直接从手机桌面打开了

---

## 文件说明

| 文件 | 作用 |
|------|------|
| `index.html` | 小程序主页面 |
| `manifest.json` | PWA 配置（添加到桌面用） |
| `icon-192.png` | 图标 192×192 |
| `icon-512.png` | 图标 512×512 |

---

## 如何更新小程序？

修改 `index.html` 内容后，重新上传覆盖即可，新地址不变。

---

**最终访问地址：** `https://DA78-C13.github.io/lucky-number/`
