# 梅梅的小花园 🌷

送给梅梅的生日养成 App：养一只小猫 + 经营小花园，支持粉/紫/蓝三套主题，进度自动保存在手机本地。

## 想改送给梅梅的话？
只改一个文件：`app/src/main/assets/app.js` 最上面的 `CONFIG`（落款、信件内容、生日、悄悄话）。

## 用 GitHub 打包成 APK（纯手机即可）

1. 注册 / 登录 https://github.com （手机浏览器就行）。
2. 右上角 `+` → `New repository`，名字随便起（例如 `meimei-garden`），选 **Public**，点 `Create repository`。
3. 进入仓库 → `Add file` → `Upload files`，把本压缩包里的**所有文件和文件夹**传上去（保持目录结构：`app/`、`.github/` 等）。
4. 滑到底 `Commit changes`。
5. 点仓库顶部的 **Actions** 标签 → 会看到 `Build APK` 正在运行（黄点）。等变成绿色对勾（约 3-6 分钟）。
6. 点进这次运行记录，最下面 **Artifacts** 里有 `meimei-garden-apk`，下载解压就是 `app-debug.apk`。
7. 把 APK 发给梅梅，她在手机上点开安装（需允许“安装未知来源应用”）。

## 常见问题
- Actions 没自动跑？进 Actions 点 `Build APK` → 右边 `Run workflow` 手动触发。
- 构建失败？点进红色记录看日志，把报错发给我即可。
- 
## 啊啊啊为什么是公开
这个是我自用的，嗯对，很劣质，ai叫我公开我就公开了。原来这个大家都能看见呀
