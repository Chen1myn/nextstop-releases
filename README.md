<p align="center"><img src="demo/app-icon.png" alt="下一站 App 图标" width="80" height="80"></p>
<h1 align="center">下一站</h1>
<p align="center"><strong>全流程 AI 自动化投简历，永远不收使用者一毛钱</strong></p>

Multi-Agent 帮你翻 BOSS 找岗位、对照简历挑匹配项。查公司时借鉴投行调研的路子，小公司也尽量把公开资料翻个底朝天。碰到值得投的岗位，就用「苏神式」话术，从你真做过的事里挑两句跟 HR 打招呼。

<p align="center">
  <a href="https://github.com/Chen1myn/nextstop-releases/releases/download/v2026.12.5-windows/NextStop-Setup-x64.exe">Windows 下载</a> ·
  <a href="https://github.com/Chen1myn/nextstop-releases/releases/download/v2026.12.5-macos-preview/NextStop-macOS-Installer.zip">macOS 下载</a> ·
  <a href="demo/README.md">使用说明</a>
</p>

**当前版本需要搭配 Codex 使用。** Claude、WorkBuddy 和独立 API 接入仍在开发中。

<p align="center">
  <img src="demo/agent-flow.gif" width="864" alt="自动投递流程依次点亮搜索、评分、匹配和发招呼语">
</p>

<p align="center">
  <a href="#blind-demo">闭眼投演示</a> ·
  <a href="#quick-demo">快匹配演示</a> ·
  <a href="#token-用量">Token 用量</a> ·
  <a href="#使用教程">使用教程</a>
</p>

<a name="blind-demo"></a>

## <img src="demo/home-blind.png" width="66" height="66" align="absmiddle" alt=""> 闭眼投 · 适合纯粹的懒逼

选好这轮投几家，剩下全交给 Agent。找岗位、查公司、核对招聘者、发招呼语，一条龙。每确认发出一条，画面里的 HR 就挨一坨像素屎。你只管已读不回，我这边还有一百斤库存。

<p align="center">
  <img src="demo/blind-apply.gif" width="864" alt="闭眼投演示，大号鼠标指针依次点击闭眼投和选择 1 家，然后展示后台翻页、核对发送和本轮统计">
</p>

<a name="quick-demo"></a>

## <img src="demo/home-match.png" width="66" height="66" align="absmiddle" alt=""> 快匹配 · 这是我最后的精力了，JoJo！

把找实习刷成 Tinder。左滑不合适，右滑直接打招呼。心动但还想看看，可以先翻 JD，核一下匹配理由和开场白。

已经有朋友催我加购物车了，考虑以后做成隐藏款。毕竟都来刷卡了，还是有人想先收藏、再货比三家。

<p align="center">
  <img src="demo/quick-match.gif" alt="快匹配演示，卡片弹出，左右拖动预览特效">
</p>

### <img src="demo/home-prefs.png" width="66" height="66" align="absmiddle" alt=""> 偏好会跟着你的使用被记下来

不用单独填一份偏好。你左滑跳过、右滑想投，Agent 会把这些选择记下来，收成你的偏好，用到后面的搜索和打分里。用得越多，它越知道该给你找什么。想改的话，顶部的「偏好」也能直接调。

<p align="center">
  <img src="demo/swipe-preferences.gif" alt="偏好面板，显示已经滑过的岗位和 Agent 记下的偏好，并在同一画面更新">
</p>

### <img src="demo/home-prompt.png" width="66" height="66" align="absmiddle" alt=""> 自定义 Prompt

想自己调教 Agent，可以在设置里点「编辑嵌套 Prompt」，修改简历分析和求职建议各步骤的提示词，还能导出复用。

<p align="center">
  <img src="demo/edit-prompt.gif" alt="在编辑嵌套 Prompt 页面直接修改提示词">
</p>

## <img src="demo/home-token.png" width="66" height="66" align="absmiddle" alt=""> Token 用量

点击顶部的「Token」，可以按时间看总量、按任务看平均用量，也可以展开调用明细，一条一条看。

| 单次调用 | 本机测试样本的典型用量 | 按应用内标准档折算 |
| --- | ---: | ---: |
| 岗位判断 | 约 1.73 万 Token | 约 $0.019 |
| 公司资料查找 | 约 11.06 万 Token | 约 $0.084 |
| 来源复核 | 约 1.81 万 Token | 约 $0.013 |

以上取自本机有用量记录的已完成调用，按各类 Token 排序取中间样本。一次调用可能处理多个岗位，实际用量随任务、网页内容和缓存变化。美元金额是应用内折算值，Plus 实际使用以账户用量和账单为准。

<p align="center">
  <img src="demo/token-usage.gif" alt="Token 用量面板，直接显示总量、分类平均值和单次岗位判断的费用">
</p>

## <img src="demo/home-download.png" width="66" height="66" align="absmiddle" alt=""> 下载

| 版本 | 下载 | 怎么打开 |
| --- | --- | --- |
| **Windows x64 安装版** | [下载 EXE](https://github.com/Chen1myn/nextstop-releases/releases/download/v2026.12.5-windows/NextStop-Setup-x64.exe) · [版本说明](https://github.com/Chen1myn/nextstop-releases/releases/tag/v2026.12.5-windows) | Windows 10 或 11 x64，双击打开安装向导 |
| **macOS 安装预览版** | [下载 ZIP](https://github.com/Chen1myn/nextstop-releases/releases/download/v2026.12.5-macos-preview/NextStop-macOS-Installer.zip) · [版本说明](https://github.com/Chen1myn/nextstop-releases/releases/tag/v2026.12.5-macos-preview) | Apple 芯片和 Intel 通用，解压后双击「安装下一站.command」 |

macOS 预览版首次安装需要联网，尚待 Mac 实机验证。各下载包内附项目许可和第三方声明，发布页提供 SHA-256 校验文件。

<details>
<summary>Windows 便携版与 Mac 构建包</summary>

| 版本 | 下载 | 适用场景 |
| --- | --- | --- |
| Windows x64 便携版 | [下载 ZIP](https://github.com/Chen1myn/nextstop-releases/releases/download/v2026.12.5-windows/NextStop-Windows-Portable-x64.zip) · [版本说明](https://github.com/Chen1myn/nextstop-releases/releases/tag/v2026.12.5-windows) | 早期快匹配分享版，解压后运行，需要 WebView2 |
| Mac 构建包 | [下载 ZIP](https://github.com/Chen1myn/nextstop-releases/releases/download/v2026.12.5-macos-preview/NextStop-macOS-Build-Kit.zip) · [版本说明](https://github.com/Chen1myn/nextstop-releases/releases/tag/v2026.12.5-macos-preview) | 在 Mac 上生成各架构安装预览版或公证发布版 |

</details>

## <img src="demo/home-guide.png" width="66" height="66" align="absmiddle" alt=""> 使用教程

1. 下载对应系统的安装包，安装后打开「下一站」。
2. 登录自己的 Codex 账号，回到应用点「连接 Codex」。
3. 上传简历或粘贴正文，选择求职方向和城市。
4. 第一次使用 BOSS 功能时，按提示登录自己的 BOSS 账号，再开始闭眼投或快匹配。

<p align="center">
  <img src="demo/first-run.gif" width="864" alt="首次使用演示，打开登录入口、连接 Codex，再进入简历导入页">
</p>

[查看各版本的安装细节与演示](demo/README.md)。动图使用模拟登录和虚构岗位。Token 演示使用匿名用量样例。

## 许可证

下一站的原创部分采用 [MIT 许可证](LICENSE)。第三方组件和素材遵循各自的许可，见 [第三方声明](THIRD_PARTY_NOTICES.md)。

Mac 构建包提供 Mac 版本的公开源码和构建说明。Windows 版本以可执行程序和安装包分发。

欢迎反馈问题或通过 Pull Request 改进仓库文档，详见 [贡献指南](CONTRIBUTING.md)。
