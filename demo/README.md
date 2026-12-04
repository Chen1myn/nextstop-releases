# 下一站使用演示

下方图片来自安装包中的真实界面资源，由 Windows 上的浏览器渲染。Mac 的登录操作使用模拟接口和空白档案。演示没有连接真实 Codex 或 BOSS 账号，也没有投递岗位。

![首次使用动图，连接 Codex 后进入简历导入页](first-run.gif)

## Windows x64 安装版

1. 下载并打开 `NextStop-Setup-x64.exe`，跟随向导安装。缺少 WebView2 时，向导会尝试安装微软官方运行时。
2. 从开始菜单打开「下一站」，连接已在本机登录的 Codex。
3. 导入简历并选择方向和城市，在「快匹配」里先看 JD 和招呼语。右滑或点「投递」会在真实账号上尝试发送招呼语。

构建时将 Windows 桌面程序、使用说明和第三方声明打进 Inno Setup 安装器，生成 x64 EXE。此次发布核对了安装器版本、签名状态与文件校验值。下方便携版图片可参考连接页的交互。

## Windows x64 便携版

解压整个 ZIP，双击「启动下一站.cmd」，进入下方连接页。这个版本将原分享版的程序、启动脚本、使用说明和第三方声明一起归档。它需要本机已有 WebView2 和 Codex。

![Windows 便携版空白连接页](04-windows-portable.png)

## Mac 安装预览版

1. 解压 ZIP，双击「安装下一站.command」。同目录里有《使用说明》。
2. 安装脚本识别 Apple 芯片或 Intel，下载并核对 Electron 和 Codex CLI，将应用装到 `~/Applications` 并打开。如果 macOS 拦截可信来源的未公证安装程序，可在「系统设置 → 隐私与安全性」确认打开。
3. 点「登录 Codex」，回到应用再点「连接 Codex」。连接成功后就能导入简历。首次使用 BOSS 时再在应用提示的浏览器登录。

这版将原工作台界面移植到 Electron，接入 Mac 本机存储与隔离 BOSS 浏览器。安装脚本语法、ZIP 内容与可执行权限已检查，工作台入口在 Windows 上用模拟接口通过验证。Mac 设备上的安装和真实账号连接待测。

![Mac 预览版连接页，Windows 浏览器模拟](01-connect.png)

![模拟登录提示](02-login-mock.png)

![连接后上传简历](03-resume.png)

## 闭眼投完整流程

[点击试玩闭眼投](https://chen1myn.github.io/nextstop-releases/)

选好本轮家数后，AI 按方向和城市翻页找岗位，对照简历筛查，补齐入选公司的公开资料，再核对招聘者并尝试发出招呼语。适合想省下逐条搜索和写开场白的时间。可以随时查看计数、暂停或结束本轮。

![进入闭眼投、后台翻页找岗位、核对发送和本轮统计](blind-apply.gif)

## 快匹配岗位卡演示

适合想逐个比较岗位、自己决定发给谁。打开「快匹配」后，可以先看匹配理由、命中项和评分，点击「看 JD」展开岗位原文和招呼语，再决定跳过或投递。下面使用的是虚构岗位。

![快匹配动图，卡片和评分弹出，轻拖预览不要和投递的特效](quick-match.gif)

<details>
<summary>查看岗位卡与 JD 的静态截图</summary>

![快匹配示例岗位卡](05-demo-card.png)

![查看示例岗位的 JD 和招呼语](06-demo-jd.png)

</details>
## Mac 构建包

解压后，在 Mac 终端进入目录运行：

```bash
bash build-macos.sh arm64   # Apple 芯片
bash build-macos.sh x64     # Intel
```

脚本会下载固定版本的 Electron 和 Codex CLI，核对哈希，组装应用、执行临时签名，并在 `dist` 输出对应架构的 Preview ZIP。包内 README 也记录了使用 Developer ID 与 Apple 公证配置的构建方式。这是发给打包人员的版本。应用页面与上方 Mac 预览版一致，构建脚本尚待 Mac 实机运行验证。
