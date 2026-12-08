---
name: vscode-upgrade
description: 在 Windows 上排查 VS Code 的已知 bug（如窗口黑屏/整窗空白）在哪个版本修复，按 GitHub 议题和用户反馈挑选升级版本，从微软官方更新接口下载并校验安装包（SHA256 + 数字签名），升级前备份，处理用户版安装程序的"RegCreateKeyEx 失败；错误代码 5，拒绝访问"报错，升级后核对完整性，处理 1.140 起 Shift 拖文件进 Claude Code 等扩展面板失效的问题（含在 Mac 上降级 VS Code），并把新版默认开启的新界面（Modern UI：圆角活动栏、connected 标签页、首字母大写标题）恢复成旧样式。凡是用户说 VS Code 黑屏/白屏/空白、问某个 bug 新版有没有修、问该升到哪个版本、要下载 VS Code 安装包、升级时安装程序报注册表拒绝访问、升级后觉得界面变了不习惯、问"微软实验开关"，都应使用本技能——即使用户只说了"vscode 有时会黑屏"。
---

# VS Code 排查与升级（Windows）

## 先说结论

- **查 bug 有没有修，去 GitHub 查议题和 PR，看它的里程碑**，不要凭经验猜。黑屏这类问题先别急着关硬件加速。
- **挑版本看三样东西**：最新稳定版的补丁号、它的补丁里程碑修了什么（常有安全修复）、`regression` 标签的议题集中在哪个版本。
- **安装包只从官方更新接口给的地址下**，下完核对 SHA256 和 Microsoft 签名。
- **用户版安装程序不要以管理员身份运行**。注册表报"拒绝访问"时点"忽略错误并继续"。
- **1.145 起新界面（Modern UI）在代码里默认开启**，发布说明里还写着"实验性"。要恢复旧样式，在用户设置里写 `"workbench.experimental.modernUI": false`。

可直接用的命令见 [references/commands.md](references/commands.md)。

## 1. 排查 bug 在哪个版本修复

1. 先问清现象。如果窗口整块变黑或空白，但**拖一下窗口大小、或者最小化再还原就能恢复**，那就是 [microsoft/vscode#261660](https://github.com/microsoft/vscode/issues/261660)：
   - 原因：Electron 记错了窗口的可见状态。VS Code 在聊天请求进行中会临时关后台节流，窗口这时如果已被最小化或隐藏就会出问题。
   - 社区提交的 PR #326557 没被合并。官方改用 PR #332863 把 Electron 升级到 42.10.0 来修，从 **1.136.0** 开始带上。
   - 这个 bug 和显卡无关，在 `argv.json` 里关硬件加速（`disable-hardware-acceleration`）治不了它。
2. 其他 bug 用 `gh search prs` / `gh search issues --repo microsoft/vscode "<关键词>"` 搜，再用 `gh pr view` 看 `mergedAt` 和 `milestone`。PR 被关闭时，要看最后一条评论，里面常写着它被哪个 PR 取代了。
3. 用户说"我记得有个 PR 提到过"时，按标题关键词搜 PR（包括 closed 状态），比搜议题更快找到。

## 2. 查当前版本和最新版本

- 当前版本用 `code --version` 看，第二行是提交号。
- 最新版本问官方更新接口：`https://update.code.visualstudio.com/api/update/<平台>/stable/<当前提交号>`。返回的 JSON 里有 `productVersion`、`url`、`sha256hash`；已经是最新版时返回空。平台：用户版是 `win32-x64-user`，系统版是 `win32-x64`。
- 判断是用户版还是系统版：
  - **用户版**：装在 `%LOCALAPPDATA%\Programs\Microsoft VS Code`，卸载登记在 `HKCU\...\Uninstall\{771FD6B0-FA20-440A-A002-3B3BAC16DC50}_is1`。
  - **系统版**：装在 `Program Files`，卸载登记在 HKLM 的 `{EA457B21-F73E-494C-ACAB-524FDE069978}_is1`。
- 2026 年起 VS Code **每周发一个版本**（1.122 是 2026-05-28，1.145 是 2026-11-04），版本号涨得很快。版本号跳了 20 多个，不代表有 20 多次大改。

## 3. 按用户反馈挑版本

1. **发布说明**在 `microsoft/vscode-docs` 仓库的 `release-notes/v1_<次版本号>.md`。全部下载下来，用 `^#{2,3} ` 提取章节标题，再挑和编辑器界面、默认值有关的段落细读。发布说明里写"实验性"不等于默认关闭（见第 6 节）。
2. **补丁里程碑**：`gh api repos/microsoft/vscode/milestones?state=all` 里，`1.x.y` 形式的里程碑就是补丁版修的问题。例如 1.145.3 修了 17 个安全漏洞，其中有多个远程代码执行。旧版本都带着这些漏洞，这是"选最新补丁版"最硬的理由。
3. **回归议题**：`gh search issues --repo microsoft/vscode --label regression --created ">=<日期>"`，从正文里的版本号统计各版本有多少回归。反例：1.141.1 的 WSL 远程窗口里所有网页视图都是空白（资源请求返回 401），有十几个重复报告，Claude Code 扩展也受影响。
4. **正式版用户的议题**：搜最近一周的议题，筛出正文里有 `1.145.x`、又不含 "insider" 的，看有没有大量用户反映同一问题。
5. **局限要告诉用户**：GitHub 议题只代表愿意提交报告的人，`regression` 标签要等维护者分类后才有。Reddit 等社区通常搜不到成规模的讨论。
6. 建议：选**最新稳定版里已经出过补丁的版本**（如 `.2`、`.3`）。刚发布的 `.0` 等几天再说。

## 4. 下载和升级前准备

- 用户明确要求后才下载。下载前告诉用户文件名、来源和大概大小。用户版安装包约 245 MB，微软服务器可能很慢（实测超过 10 分钟），要用 `run_in_background`。
- 下载后必须核对两项：SHA256 和更新接口给的 `sha256hash` 一致；`Get-AuthenticodeSignature` 显示 `Valid`，签名方是 `CN=Microsoft Corporation`。任何一项对不上都不能装。
- 备份 `%APPDATA%\Code\User` 下的 `settings.json`、`keybindings.json`、`snippets`，以及 `code --list-extensions --show-versions` 的输出和 `code --version`。备份放在用户的下载目录里，起个带日期的文件夹名。
- 让用户先保存文件，再关掉**所有** VS Code 窗口。如果有 Claude Code 或 Codex 正在 VS Code 里跑任务，等它们跑完再关。Claude 桌面应用不受影响。

## 5. 安装时报"创建注册表项时出错……错误代码 5，拒绝访问"

报错的项是 `HKCU\Software\Classes\*\shell\VSCode`，也就是右键菜单里的"通过 Code 打开"。

- **原因**：这几项的所有者是 `BUILTIN\Administrators`，权限只有管理员完全控制、Everyone 只读。以前某次用管理员身份安装或运行工具时留下的。安装目录本身的所有者通常也是管理员组。
- **范围**：一共 4 项，每项下面还有一个 `command` 子项，所以弹窗可能出现 4 到 8 次：
  - `*\shell\VSCode`（文件右键）
  - `Directory\shell\VSCode`（文件夹右键）
  - `Directory\Background\shell\VSCode`（文件夹空白处右键）
  - `Drive\shell\VSCode`（磁盘右键）

  文件关联、`vscode://` 协议等其他项是可写的，会正常更新。
- **处理**：每次都点"**忽略错误并继续**"。这几项原本就指向同一个 `Code.exe`，安装路径不变，右键菜单照样能用。
- **不要做的事**：
  - 不要在弹出错误时"关闭安装程序"。这时文件多半已经复制完了，中途退出会留下半新半旧的状态。
  - 不要以管理员身份重装。用户版会弹 "This User Installer is not meant to be run as an Administrator"。新写入的文件会归管理员所有，以后以普通权限更新时会再次碰到"拒绝访问"，越弄越糟。
- **想根治**：把这几项注册表和安装目录的所有权改回用户账号。这属于修改安全设置，只写出步骤，由用户自己用管理员身份执行。用户说能用就不改，也可以。
- **PowerShell 5.1 的坑**：注册表路径里有 `*` 时，`Get-Acl -LiteralPath` 会报"找不到路径"。要改用 `[Microsoft.Win32.Registry]::CurrentUser.OpenSubKey($sub).GetAccessControl()`，用 `OpenSubKey($sub, $true)` 测试能否写入。

## 6. 升级后核对

1. `code --version` 的版本号和提交号要和安装包一致。
2. **1.145 起目录结构变了**：安装根目录下只有 `Code.exe`、`bin`、`unins000.*`，以及一个以提交号前 10 位命名的子目录，比如 `dcd3ad6e36`。`resources\app\product.json`、`ffmpeg.dll` 等都在这个子目录里，**不要在根目录找它们，然后误报"缺失"**。核对的内容：
   - `product.json` 里的 `commit`、`quality`、`target`；
   - 关键文件都在，没有 0 字节文件；
   - 抽查签名；
   - 旧版本的子目录已经清掉，没有以 `_` 或 `updating` 开头的残留。
3. 扩展清单和备份对比，数量一致、没有缺少；`settings.json` 的哈希和备份一致。
4. 4 个右键菜单的 `command` 值都指向正确的 `Code.exe`；用户 PATH 里有 `...\Microsoft VS Code\bin`。
5. 统计安装目录里文件的所有者。如果新文件归管理员所有，说明有人以管理员身份装过。只有 `unins000.dat`/`.msg` 归管理员，是早年留下的，覆盖写入时所有者不会变。
6. 看最新日志目录 `%APPDATA%\Code\logs\<时间戳>` 里有没有 `[error]` 或扩展激活失败。
7. 最后让用户打开 VS Code 看一眼界面；黑屏这类问题要用一段时间才能确认。

## 7. 升级后界面变了（Modern UI）

现象：
- 活动栏选中图标从左侧竖线变成了圆角方块底色；
- 编辑器标签页和编辑区连成一体（connected 样式）；
- 面板和视图标题从全大写加下划线，变成首字母大写加填充底色。

- **真相要看代码**：发布说明（1.129 起）和 `contrib/modernUI/README.md` 都写着"实验性、需手动开启"。但 1.145.3 的 `workbench.desktop.main.js` 里，`"workbench.experimental.modernUI":{type:"boolean",default:!0,...,experiment:{mode:"auto"}}` 写的是**默认开启**，而且微软可以通过实验改这个值。以后遇到"文档说默认关、实际却开了"，直接在安装目录的 `workbench.desktop.main.js` 里搜设置名，看 `default`。
- **恢复旧样式**：在用户 `settings.json` 里加 `"workbench.experimental.modernUI": false`，保存后立即生效；万一没变，就运行"重新加载窗口"。删掉这一行即可换回新样式。
- 相关设置（只在新界面开启时有效）：`workbench.experimental.modernUIEditorTabStyle`（`connected`/`pill`）、`workbench.experimental.modernUIUppercaseViewHeaders`、`window.density.layout`（`default`/`compact`）、`workbench.modernUIFrostedGlass`。
- **微软实验开关** `workbench.enableExperiments`：
  - 作用：关掉后，VS Code 不再向微软的实验服务领取分配，带实验标记的设置都按代码默认值走。
  - 防得住的：同一个版本里，默认值被服务器悄悄改掉。
  - 防不住的：新版本把代码默认值改成开启。Modern UI 就属于这种，关了实验开关照样会出现。
  - 不受它影响的：用户明确写进设置的项；遥测（`telemetry.telemetryLevel`）；扩展自己的实验，比如 `python.experiments.enabled`。
  - 风险很低，删掉这一行就能恢复。适合关了自动更新、追求稳定的用户。
- 另外几项默认行为的变化（1.122 之后），用户问"UI/UX 变了多少"时可以提：
  - 1.126 起打开新文件夹不再弹信任对话框，直接进受限模式（`security.workspace.trust.startupPrompt` 默认值改成了 `never`）；
  - 1.123 起扩展自动更新延后 2 小时；
  - 1.139 括号自动补全不再重复插入；
  - AI 和聊天这块变化最大（Agents 窗口、Copilot harness、Edit 模式弃用）。如果用户设了 `chat.disableAIFeatures: true`，这部分基本不受影响。

## 8. Shift 拖文件进扩展面板失效（1.140 起），以及 Mac 降级

- **现象**：从 VS Code 资源管理器按 Shift 把文件拖进 Claude Code 等扩展的聊天面板，没有任何反应。Windows 和 macOS 都有。
- **原因**：[microsoft/vscode#339036](https://github.com/microsoft/vscode/issues/339036)。1.140 把 Electron 升到 43.7，同一窗口内跨站 iframe 的拖放被拦掉，和扩展版本无关。最后一个正常的版本是 1.139.0；截至 2026-11-28（1.148.0）没修，修复 PR #344153 未合并。从访达/系统资源管理器拖进去不受影响。
- **处理**：降到 1.138.0（用户 Windows 和 Mac 都用这版）。代价是没有之后的安全补丁。
- **Mac 降级步骤**（2026-11-28 实测，`ssh mac`）：
  1. 确认 VS Code 已关；备份 `~/Library/Application Support/Code/User` 下的设置和 `code --list-extensions --show-versions`。
  2. 查下载信息：`https://update.code.visualstudio.com/api/versions/<版本>/darwin-arm64/stable`，返回 `url` 和 `sha256hash`。
  3. 下载 zip，`shasum -a 256` 核对；`ditto -x -k` 解压；`codesign --verify --deep --strict` 和 `spctl -a -vv` 要显示 Notarized Developer ID、Microsoft Corporation (UBF8T346G9)。
  4. 旧 app 用 `/usr/bin/trash` 移进废纸篓，新 app `mv` 进 `/Applications`。`/opt/homebrew/bin/code` 软链接和 `~/Start Menu` 替身按路径照常可用。
  5. 查扩展兼容：逐个看 `~/.vscode/extensions/*/package.json` 的 `engines.vscode`，要求高于当前版本的会被禁用，用 `code --install-extension <id>@<旧版本> --force` 换成 Windows 上同款版本。
- Mac 的 VS Code 是 brew cask 装的，手动换版本后 brew 记录仍是旧的；不要对它跑 `brew upgrade --greedy`。

## 用户常问

- **"我是不是一直手动更新？"** 先查 `settings.json` 里的 `update.mode`。`none` 表示连新版本都不检查，`manual` 表示只提示不自动装。`update.enableWindowsBackgroundUpdates: false` 表示 Windows 后台更新也关了。
- **"以前怎么没感觉到实验？"** 实验只能开关当前版本里已有的功能。版本长期不升级，加上 AI 功能关着，基本察觉不到。
- **"下载的安装包是哪来的？"** 给出官方更新接口的地址和下载域名 `vscode.download.prss.microsoft.com`，再现场核对一次 SHA256 和签名。用户挪动过安装包也没关系，按新路径核对。

## 收尾

- 安装包和备份是否清理由用户决定。需要删除的东西一律先移到 `_待删除\`，让用户自己删。
- 改过的设置要告诉用户是哪一行、怎么撤回。
