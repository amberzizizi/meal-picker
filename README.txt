减脂随机搭配 PWA

文件：
- index.html：主页面
- manifest.webmanifest：PWA 配置
- sw.js：离线缓存
- icon-180.png / 192 / 512：主屏幕图标

部署要求：
需要放在 HTTPS 网站上（或 localhost）才能完整启用 PWA / Service Worker。
可部署到 GitHub Pages、Cloudflare Pages、Netlify、Vercel 等静态网站服务。

iPhone 安装：
1. 用 Safari 打开部署后的网址
2. 点击分享按钮
3. 选择“添加到主屏幕”
4. 点击“添加”
之后会像独立 App 一样从主屏幕打开。

数据：
你新增/删除的食材会保存在当前设备 Safari 的 localStorage。
页面中也支持“导出备份 / 导入备份”。
