通行证 PWA · 公开部署版

本版本用于公开上传：默认资料和请假记录全部是虚构示例，不含真实个人资料。

推荐使用 GitHub Pages 免费发布（无需 Mac、银行卡或苹果开发者账号）：
1) 电脑登录 https://github.com/login ，然后打开 https://github.com/new 。
2) Repository name 填 passport-pwa，选择 Public，不要勾选 Add a README file，点 Create repository。
3) 在新仓库点 “uploading an existing file”，或 Add file → Upload files。
   打开本文件夹，按 Ctrl+A 全选里面的内容（含 icons 文件夹和 .nojekyll），拖进上传框，
   等上传完成后滚动到底部点 Commit changes。
   注意：只上传本文件夹内部的内容，不要把最外层文件夹本身拖进去；
   也绝对不要上传 APK、standalone.html、项目源码或截图。
4) 仓库 Settings → Pages：Source 选 Deploy from a branch，Branch 选 main，
   文件夹选 / (root)，点 Save。
5) 等 1～3 分钟，页面顶部会出现 https://<GitHub用户名>.github.io/passport-pwa/。
6) 在 iPhone 的 Safari 中打开网址，点分享按钮 → 「添加到主屏幕」→ 名称保持「通行证」→「添加」。

注意：
- 必须使用 HTTPS 才能启用离线缓存（localhost 调试除外）；
- 请保持 index.html、manifest.json、sw.js、icons 文件夹和 .nojekyll 在同一个目录层级；
- 网页中的资料只保存在当前手机本机，不会上传到 GitHub，也不能同步到安卓手机；
- 删除主屏幕应用或清除 Safari 网站数据会清空你修改的内容；
- 仓库为 Public 时，网页和仓库文件是公开的，但默认数据仅为虚构示例。
