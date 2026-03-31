# My Settings

## VScode

[`.vscode/settings.json`](./.vscode/settings.json)</br>
[`.vscode/extensions.json`](./.vscode/extensions.json)</br>
[`.vscode/global.code-snippets`](./.vscode/global.code-snippets)</br>

```shell
# 导出全部拓展
code --list-extensions > extensions.txt
```

## Zsh

[`.zshrc`](./.zshrc)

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

[`.oxfmtrc.json`](.oxfmtrc.json)</br>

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

- [Homebrew](https://brew.sh/)
- [VisCode](https://code.visualstudio.com/)
- [Cursor](https://cursor.sh/)
- [iTerm2](https://iterm2.com/)
- [Alfred](https://www.alfredapp.com/)
- [Raycast](https://www.raycast.com/)
- [KeyCastr](https://github.com/keycastr/keycastr)
- [IRightMouse](https://www.irightmouse.com/)
- [Mos](https://github.com/Caldis/Mos)
- [SwitchHosts](https://switchhosts.vercel.app/zh)
- [Apifox](https://apifox.com/)
- [Notion](https://www.notion.com/)
- [Charles](https://www.charlesproxy.com/)
- [Proxyman](https://proxyman.io/)
- [Tikey](https://www.yingdev.com/projects/tickeys)
- [Mole](https://github.com/tw93/Mole)
- [Fliqlo](https://fliqlo.com/)
- [Bob](https://github.com/ripperhe/Bob)
- [Bartender](https://www.macbartender.com/)
- [Rectangle](https://rectangleapp.com/)
- [Fork](https://git-fork.com/)
- [SourceTree](https://www.sourcetreeapp.com/)
- [Tower](https://www.git-tower.com/)
- [Paste](https://pasteapp.io/)

## Chrome Extension

- [File Icons for GitHub and GitLab](https://chromewebstore.google.com/detail/file-icons-for-github-and/ficfmibkjjnpogdcfhfokmihanoldbfe)
- [I don't care about cookies](https://chromewebstore.google.com/detail/i-dont-care-about-cookies/fihnjjcciajhdojfnbdddfaoknhalnja)
- [JSON Viewer Pro](https://chromewebstore.google.com/detail/json-viewer-pro/eifflpmocdbdmepbjaopkkhbfmdgijcc)
- [Refined GitHub](https://chromewebstore.google.com/detail/refined-github/hlepfoohegkhhmjieoechaddaejaokhf)
- [Octotree](https://chromewebstore.google.com/detail/octotree-github-code-tree/bkhaagjahfmjljalopjnoealnfndnagc)
- [Vimium](https://chromewebstore.google.com/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb)
- [VisBug](https://chromewebstore.google.com/detail/visbug/cdockenadnadldjbbgcallicgledbeoc)
- [Wappalyzer](https://chromewebstore.google.com/detail/wappalyzer-technology-pro/gppongmhjkpfnbhagpmjfkannfbllamg)
- [Adblock Plus](https://chromewebstore.google.com/detail/adblock-plus-free-ad-bloc/cfhdojbkjhnklbpkdaibdccddilifddb)
- [uBlock Origin](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh)
- [YouTube™ 双字幕](https://chromewebstore.google.com/detail/youtube-dual-subtitles/hkbdddpiemdeibjoknnofflfgbgnebcm?hl=zh-CN)
- [图片助手(ImageAssistant)](https://chromewebstore.google.com/detail/imageassistant-batch-imag/dbjbempljhcmhlfpfacalomonjpalpko?hl=zh-CN)
- [沉浸式翻译](https://chromewebstore.google.com/detail/immersive-translate-trans/bpoadfkcbjbfhfodiogcnhhhpibjhbnh?hl=zh-CNs)
- [身份验证器](https://chromewebstore.google.com/detail/authenticator/bhghoamapcdpbohphigoooaddinpkbai?hl=zh-CN)
- [篡改猴](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=zh-TW)
- [扩展管理器](https://chromewebstore.google.com/detail/extension-manager/gjldcdngmdknpinoemndlidpcabkggco)

## LICENSE

[`MIT`](./LICENSE)
