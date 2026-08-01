# Site History Cleaner（网站历史清理）

一个适用于 Microsoft Edge 的本地隐私清理扩展。把网站加入清理列表后，当你关闭该网站的最后一个标签页、或标签页跳转到其他网站时，扩展会自动清除该网站相关的浏览历史、Cookie、登录状态和缓存。

An Edge extension that automatically removes browsing history, cookies, login state and cache for the websites you choose — right after you close the last tab or navigate away.

## 功能 Features

- 按网站清理，不会清空整个浏览器的数据 / Per-site cleanup only, never wipes everything
- 自动覆盖同一主域名的所有子域名 / Subdomains of a configured domain are covered automatically
- 网站仍在其他标签页打开时不会提前清理 / Waits until the last related tab is closed
- 中英文界面一键切换 / One-click Chinese / English UI switch
- 所有数据保存在本机，不上传服务器 / All data stays on your machine

## 安装 Installation

### 方法一：加载解压缩扩展（推荐 / Recommended）

1. 在 Edge 地址栏打开 `edge://extensions/`
2. 开启左侧“开发人员模式”
3. 点击“加载解压缩的扩展”，选择本仓库中的 `edge-site-history-cleaner` 文件夹

### 方法二：安装 CRX

将 Release 附件中的 `edge-site-history-cleaner.crx` 拖入 `edge://extensions/` 页面。由于扩展未发布到 Microsoft Edge Add-ons 商店，Edge 可能显示“来源未知”提示，这是本地签名扩展的正常现象。

## 使用 Usage

1. 用 Edge 打开需要自动清理的网站
2. 点击工具栏上的扩展图标
3. 点击“加入列表”

之后关闭该网站或跳转到其他网站时，扩展会自动清理。点击弹窗右上角的“EN / 中”按钮可以随时切换界面语言。

## 隐私 Privacy

- 扩展只在本机工作，不包含任何远程通信，不上传浏览数据
- 需要“浏览历史”“Cookie”“浏览数据”“标签页”“存储”等权限，仅用于定位并删除清理列表中网站的数据
- 不会删除收藏夹、密码或下载文件

## 更新 Updates

直接在 `edge://extensions/` 对已加载的扩展点击“重新加载”（不要先删除），清理列表会保留。CRX 版本用新包覆盖安装即可，扩展 ID 不变。

## 从源码打包 Build

本项目不包含私钥。如需自己打包成 CRX，请自行生成签名密钥（`--pack-extension` 时会生成 `.pem`），并把 `.pem` 妥善备份、**不要提交到仓库**。更换密钥会生成新的扩展 ID。

## License

MIT
