# 实测可用的命令（Windows PowerShell 5.1 / Git Bash）

都在 2026-11-11 升级 1.121.0 → 1.145.3 时实际跑过。注意：含中文的 `.ps1` 文件必须带 UTF-8 BOM，否则 5.1 会读乱码，脚本整行失效。

## 查最新版本

```powershell
$c = (code --version)[1]   # 当前提交号
foreach ($t in "win32-x64-user","win32-x64") {
  $r = Invoke-RestMethod "https://update.code.visualstudio.com/api/update/$t/stable/$c" -TimeoutSec 20
  if ($r) { "$t => $($r.productVersion) $($r.url) sha256=$($r.sha256hash)" } else { "$t 已是最新" }
}
```

## 下载并校验（放后台跑）

```powershell
$out = "D:\下载\VSCodeUserSetup-x64-<版本>.exe"
curl.exe -L --fail -sS -o $out "<更新接口给的 url>"
(Get-FileHash $out -Algorithm SHA256).Hash.ToLower() -eq "<sha256hash>"
$s = Get-AuthenticodeSignature $out; "$($s.Status) $($s.SignerCertificate.Subject)"
(Get-Item $out).VersionInfo.ProductVersion
```

## 判断安装类型

```powershell
Test-Path "$env:LOCALAPPDATA\Programs\Microsoft VS Code\Code.exe"   # 用户版
Test-Path "C:\Program Files\Microsoft VS Code\Code.exe"            # 系统版
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\{771FD6B0-FA20-440A-A002-3B3BAC16DC50}_is1' |
  Select-Object DisplayName, DisplayVersion, InstallLocation, InstallDate
```

## 升级前备份

```powershell
$u = "$env:APPDATA\Code\User"; $b = "D:\下载\VSCode升级备份_<日期>"
New-Item -ItemType Directory -Force $b | Out-Null
foreach ($n in "settings.json","keybindings.json","tasks.json","mcp.json") { if (Test-Path "$u\$n") { Copy-Item "$u\$n" $b } }
if (Test-Path "$u\snippets") { Copy-Item "$u\snippets" $b -Recurse }
code --list-extensions --show-versions | Out-File "$b\extensions.txt" -Encoding utf8
code --version | Out-File "$b\version_before.txt" -Encoding utf8
```

## 右键菜单注册表项的权限（路径含 `*`，不能用 Get-Acl）

```powershell
foreach ($s in '*\shell\VSCode','Directory\shell\VSCode','Directory\Background\shell\VSCode','Drive\shell\VSCode') {
  $sub = "Software\Classes\$s"
  $k = [Microsoft.Win32.Registry]::CurrentUser.OpenSubKey($sub)
  if (-not $k) { "$s (无)"; continue }
  $owner = $k.GetAccessControl().Owner
  $cmd = $k.OpenSubKey('command'); $val = if ($cmd) { $cmd.GetValue('') } else { '' }
  try { $w = [Microsoft.Win32.Registry]::CurrentUser.OpenSubKey($sub, $true); $w.Close(); $ok = '可写' } catch { $ok = '不可写' }
  "{0,-34} owner={1} {2} {3}" -f $s, $owner, $ok, $val
  $k.Close()
}
```

## 升级后核对

```powershell
$r = "$env:LOCALAPPDATA\Programs\Microsoft VS Code"
code --version
Get-ChildItem $r | Select-Object Mode, LastWriteTime, Name              # 1.145 起有 <提交号前10位> 子目录
$v = Get-ChildItem $r -Directory | Where-Object Name -match '^[0-9a-f]{10}$' | Select-Object -First 1
(Get-Content "$($v.FullName)\resources\app\product.json" -Raw | ConvertFrom-Json) | Select-Object commit, quality, target
$all = Get-ChildItem $r -Recurse -File; "文件数=$($all.Count) 0字节=" + ($all | Where-Object Length -eq 0).Count
Get-ChildItem $v.FullName -Recurse -Include *.exe,*.dll,*.node -File |
  ForEach-Object { (Get-AuthenticodeSignature $_.FullName).Status } | Group-Object | Select-Object Name, Count
Get-ChildItem $r -Recurse -Force | ForEach-Object { (Get-Acl -LiteralPath $_.FullName).Owner } | Group-Object | Select-Object Name, Count
```

扩展和设置对比：

```powershell
$b = "D:\下载\VSCode升级备份_<日期>"
$before = Get-Content "$b\extensions.txt" | Where-Object { $_ } | ForEach-Object { ($_ -split '@')[0].ToLower() }
$now = code --list-extensions | ForEach-Object { $_.ToLower() }
Compare-Object $before $now
(Get-FileHash "$env:APPDATA\Code\User\settings.json").Hash -eq (Get-FileHash "$b\settings.json").Hash
```

## 查设置的真实默认值（不信文档，信代码）

```bash
J="$LOCALAPPDATA/Programs/Microsoft VS Code/<提交号前10位>/resources/app/out/vs/workbench/workbench.desktop.main.js"
grep -o '"workbench\.experimental\.modernUI[A-Za-z]*":{[^}]\{0,600\}' "$J"
```

## 查 bug 修复和回归（gh CLI）

```bash
gh search prs --repo microsoft/vscode "blank window" --sort updated --limit 15 \
  --json number,title,state,createdAt --template '{{range .}}{{.number}} [{{.state}}] {{.title}}{{"\n"}}{{end}}'
gh pr view <号> --repo microsoft/vscode --json state,mergedAt,milestone,body,comments
gh issue list --repo microsoft/vscode --milestone 1.145.3 --state all --limit 30 --json number,title
gh search issues --repo microsoft/vscode --label regression --created ">=2026-09-01" --limit 300 --json number,title,state,body > reg.json
```

`gh --jq` 的正则里不能写 `\.`（会报 invalid escape），要按版本号筛正文，就把 JSON 存下来，用 Python 处理。
