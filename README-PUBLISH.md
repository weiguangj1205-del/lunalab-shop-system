# 月野 LUNALAB 静态网页发布包

这个文件夹用于发布成一个可用 iPhone Safari 打开的网页地址。

## 文件说明

- `index.html`：单文件版本，已经内嵌全部样式和脚本。

## 最简单发布方式：Netlify Drop

1. 在电脑浏览器打开 `https://app.netlify.com/drop`。
2. 把整个 `lunalab-static-publish` 文件夹拖进去。
3. Netlify 会生成一个 `https://...netlify.app` 地址。
4. 用 iPhone Safari 打开这个地址。
5. 点击 Safari 分享按钮，选择“添加到主屏幕”。

## GitHub Pages 发布方式

1. 新建一个 GitHub 仓库。
2. 上传本文件夹里的 `index.html` 到仓库根目录。
3. 打开仓库 Settings → Pages。
4. Source 选择 `Deploy from a branch`，Branch 选择 `main` 和 `/root`。
5. 等待 GitHub 生成 `https://用户名.github.io/仓库名/` 地址。
6. 用 iPhone Safari 打开并添加到主屏幕。

## 隐私和数据说明

网页文件可以发布到静态网站，但店铺数据不会上传到服务器。

商品、销售、顾客、库存、生日水晶分析等数据保存在当前手机 Safari 的本地浏览器空间里。换手机、清理 Safari 网站数据、切换浏览器或更换网址，都可能看不到原来的本地数据。

请定期在系统的“数据备份”页面导出 JSON 备份。

## 测试清单

- 打开发布地址，确认首页正常显示。
- 新增一个商品，刷新页面后确认商品还在。
- 测试生日水晶推荐和“加入 SKU 货盘”。
- 导出 JSON，确认能下载备份文件。
- 添加到主屏幕后，从桌面图标打开确认正常。
