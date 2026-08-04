# My Settings

## VScode

`[.vscode/settings.json](./.vscode/settings.json)`

`[.vscode/extensions.json](./.vscode/extensions.json)`

`[.vscode/global.code-snippets](./.vscode/global.code-snippets)`

```shell
# 导出全部拓展
code --list-extensions > extensions.txt
```

## Zsh

`[.zshrc](./.zshrc)`

```shell
# https://brew.sh/
brew install zsh

# 查看配置文件
cat ~/.zshrc

# 编辑配置文件
code ~/.zshrc

# 启动新的zsh配置
source ~/.zshrc
```

## On-My-Zsh

```shell
# https://github.com/ohmyzsh/ohmyzsh

# curl
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# wget
sh -c "$(wget -O- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 查看内置主题
ls ~/.oh-my-zsh/themes/
```

## Oxc

`[.oxfmtrc.json](.oxfmtrc.json)`

```shell
# oxlint https://oxc.rs/docs/guide/usage/linter/quickstart.html

# pnpm
pnpm add -D oxlint

# .oxlintrc.json
oxlint --init

# package.json
{
  "scripts": {
    "lint": "oxlint",
    "lint:fix": "oxlint --fix"
  }
}

# oxfmt https://oxc.rs/docs/guide/usage/formatter/quickstart.html

# pnpm
pnpm add -D oxfmt

# .oxfmtrc.json
oxfmt --init

# package.json
{
  "scripts": {
    "fmt": "oxfmt",
    "fmt:check": "oxfmt --check"
  }
}
```

## Mac

### 编辑器 / 终端

- [VisCode](https://code.visualstudio.com/) — 微软出品的代码编辑器
- [Cursor](https://cursor.sh/) — AI 驱动的代码编辑器
- [iTerm2](https://iterm2.com/) — 增强版终端模拟器

### 效率启动器

- [Alfred](https://www.alfredapp.com/) — 效率启动器，快速搜索/剪贴板/工作流
- [Raycast](https://www.raycast.com/) — 现代化效率启动器，扩展丰富

### 系统增强

- [Ice](https://github.com/jordanbaird/Ice) - 单栏图标管理
- [Bartender](https://www.macbartender.com/) — 管理菜单栏图标，保持整洁
- [Rectangle](https://rectangleapp.com/) — 窗口分屏/快捷键布局管理
- [iStat Menus](https://bjango.com/mac/istatmenus/) — 系统状态监控（CPU/内存/网络等）
- [Paste](https://pasteapp.io/) — 剪贴板历史管理工具
- [Mos](https://github.com/Caldis/Mos) — 平滑鼠标滚动，反转滚动方向
- [IRightMouse](https://www.irightmouse.com/) — 增强右键菜单
- [KeyCastr](https://github.com/keycastr/keycastr) — 实时显示按键操作（演示/录屏用）
- [Fliqlo](https://fliqlo.com/) — 翻页时钟屏保
- [Tikey](https://www.yingdev.com/projects/tickeys) — 机械键盘音效模拟
- [Shottr](https://shottr.cc/) — 截图标注/贴图/OCR 工具

### 网络调试

- [Charles](https://www.charlesproxy.com/) — HTTP 抓包代理调试工具
- [Proxyman](https://proxyman.io/) — 现代化 HTTP 抓包调试工具
- [SwitchHosts](https://switchhosts.vercel.app/zh) — 快速切换 hosts 文件
- [Apifox](https://apifox.com/) — API 调试/文档/Mock 一体化工具
- [Bruno](https://www.usebruno.com/) — 开源 API 调试客户端，离线优先
- [HTTPie](https://httpie.io/) — 命令行 HTTP 客户端，比 curl 更友好

### Git 客户端

- [Fork](https://git-fork.com/) — 美观的 Git 图形化客户端
- [SourceTree](https://www.sourcetreeapp.com/) — Atlassian 出品的 Git GUI
- [Tower](https://www.git-tower.com/) — 专业的 Git 图形化客户端

### 其他工具

- [Homebrew](https://brew.sh/) — macOS 包管理器，安装命令行工具
- [Bob](https://github.com/ripperhe/Bob) — 划词翻译/OCR 工具
- [Easydict](https://github.com/tisfeng/Easydict/) - 简洁易用的词典翻译 macOS App，能够轻松优雅地查找单词或翻译文本
- [Notion](https://www.notion.com/) — 笔记/文档/项目管理知识库
- [Obsidian](https://obsidian.md/) — 本地 Markdown 笔记/知识库管理
- [Mole](https://github.com/tw93/Mole) — 开发者常用工具集合
- [IINA](https://iina.io/) — 现代 macOS 视频播放器，开源简洁

## Chrome Extension

### GitHub 增强

- [File Icons for GitHub and GitLab](https://chromewebstore.google.com/detail/file-icons-for-github-and/ficfmibkjjnpogdcfhfokmihanoldbfe) — 在 GitHub/GitLab 中显示文件类型图标
- [Refined GitHub](https://chromewebstore.google.com/detail/refined-github/hlepfoohegkhhmjieoechaddaejaokhf) — 增强 GitHub 界面，增加实用功能
- [Octotree](https://chromewebstore.google.com/detail/octotree-github-code-tree/bkhaagjahfmjljalopjnoealnfndnagc) — 在 GitHub 左侧显示仓库文件树

### 开发工具

- [JSON Viewer Pro](https://chromewebstore.google.com/detail/json-viewer-pro/eifflpmocdbdmepbjaopkkhbfmdgijcc) — 格式化并高亮显示 JSON 数据
- [VisBug](https://chromewebstore.google.com/detail/visbug/cdockenadnadldjbbgcallicgledbeoc) — 浏览器内可视化调试 CSS/布局
- [Wappalyzer](https://chromewebstore.google.com/detail/wappalyzer-technology-pro/gppongmhjkpfnbhagpmjfkannfbllamg) — 识别网站使用的技术栈

### 广告拦截

- [Adblock Plus](https://chromewebstore.google.com/detail/adblock-plus-free-ad-bloc/cfhdojbkjhnklbpkdaibdccddilifddb) — 广告拦截
- [uBlock Origin](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh) — 高效广告/跟踪器拦截（轻量版）

### 翻译工具

- [沉浸式翻译](https://chromewebstore.google.com/detail/immersive-translate-trans/bpoadfkcbjbfhfodiogcnhhhpibjhbnh?hl=zh-CNs) — 双语对照翻译，支持多种语言
- [沙拉翻译](https://app.saladict.net/) — 划词翻译/词典查询工具
- [YouTube™ 双字幕](https://chromewebstore.google.com/detail/youtube-dual-subtitles/hkbdddpiemdeibjoknnofflfgbgnebcm?hl=zh-CN) — YouTube 双语字幕显示

### 效率工具

- [Vimium](https://chromewebstore.google.com/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb) — 用 Vim 快捷键操作浏览器
- [篡改猴](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=zh-TW) — 用户脚本管理器，运行自定义脚本
- [扩展管理器](https://chromewebstore.google.com/detail/extension-manager/gjldcdngmdknpinoemndlidpcabkggco) — 一键启用/禁用/分组管理扩展
- [身份验证器](https://chromewebstore.google.com/detail/authenticator/bhghoamapcdpbohphigoooaddinpkbai?hl=zh-CN) — 两步验证码（TOTP）生成器
- [图片助手(ImageAssistant)](https://chromewebstore.google.com/detail/imageassistant-batch-imag/dbjbempljhcmhlfpfacalomonjpalpko?hl=zh-CN) — 批量下载网页图片
- [I don't care about cookies](https://chromewebstore.google.com/detail/i-dont-care-about-cookies/fihnjjcciajhdojfnbdddfaoknhalnja) — 自动关闭 Cookie 弹窗

## LICENSE

`[MIT](./LICENSE)`
