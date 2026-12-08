# Tachy

菜单栏里的系统监视器：CPU、内存、磁盘、显卡和网速常驻在菜单栏，只在持续高负载、内存吃紧、磁盘将满或过热时变红；点开面板能看到是哪个程序占用的。

这里只放安装包和使用说明。下载最新版：**[Releases → Latest](https://github.com/godzff/tachy-releases/releases/latest)**

| 系统 | 下载 |
|---|---|
| macOS（Apple 芯片，macOS 12 及以上） | `Tachy-<版本>-macos-arm64.dmg` |
| Windows 10 / 11（x64） | `Tachy-<版本>-windows-x64.zip` |
| Linux x64（GNOME） | `Tachy-<版本>-linux-x64.tar.gz` |

`Tachy-<版本>-macos-arm64.app.zip` 和 `SHA256SUMS` 是 Tachy 自动更新时下载的，不需要手动下载。

## 安装

### macOS
1. 打开 dmg，把 **Tachy** 拖进「应用程序」。
2. 在「应用程序」里双击 Tachy。Tachy 没有经过 Apple 公证，第一次会提示无法验证开发者：打开「系统设置 → 隐私与安全性」，在页面下方点「仍要打开」，再输入密码确认。
3. 菜单栏出现 Tachy 的图标，点一下打开面板。

要在 dmg 里直接运行也可以，但那样无法自动更新：macOS 会从只读位置运行它。

### Windows
1. 解压 zip，把 `tachy.exe` 放到一个固定的文件夹，例如 `%LOCALAPPDATA%\Programs\Tachy\`。
2. 双击 `tachy.exe`。SmartScreen 拦截时点「更多信息 → 仍要运行」。
3. 图标在任务栏右下角的托盘里，可能被收进 ^ 里，可以拖到外面常驻。

不要放在 `C:\Program Files` 下面：普通权限写不了那里，Tachy 就没法自动更新。

### Linux（GNOME）
```sh
tar -xzf Tachy-<版本>-linux-x64.tar.gz
install -Dm755 tachy-<版本>/tachy ~/.local/bin/tachy
tachy-<版本>/gnome/install.sh   # 单击图标就能打开面板；装完注销再登录一次
tachy &
```
需要启用 GNOME 的 AppIndicator 扩展（Ubuntu 默认已启用）。自动更新要用 `curl` 或 `wget`，Ubuntu 默认装了 `wget`。

## 更新

- **看版本**：点面板右上角 ⚙，第一行是版本号，例如 `Tachy 0.2.0 (53a3f0c)`。
- **自动下载**：Tachy 启动 1 分钟后检查一次，之后每 6 小时检查一次。有新版就在后台下载、核对校验和，完成后 ⚙ 上出现一个小圆点。
- **一键更新**：点 ⚙ →「重启更新到 x.y.z」。Tachy 换成新版并重新启动，几秒钟后菜单栏里就是新版。
- **手动检查**：⚙ →「检查更新」，右侧显示「已是最新」或开始下载。
- **新版起不来**：30 秒内没启动成功，Tachy 自动换回原来的版本继续运行，⚙ 里显示「x.y.z 启动失败」，之后不再自动下载这一版。
- **菜单里是「下载新版 x.y.z」**：Tachy 所在的文件夹当前用户写不了（例如 macOS 标准用户的「应用程序」、Windows 的 Program Files）。点它会打开下载页，按上面的安装步骤覆盖旧版。

0.1.0 还没有自动更新功能，请手动安装一次 0.2.0 或更新的版本，之后就会自动更新。

## 卸载

先在 ⚙ 里点「退出 Tachy」，然后：
- macOS：删除「应用程序」里的 Tachy，以及 `~/Library/Caches/Tachy`。
- Windows：删除 `tachy.exe` 所在的文件夹，以及 `%LOCALAPPDATA%\Tachy`。
- Linux：删除 `~/.local/bin/tachy`、`~/.cache/tachy` 和 `~/.local/share/gnome-shell/extensions/tachy-tray@tachy.app`。
