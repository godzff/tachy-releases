# 下载

安装包都在 GitHub 的 Releases 页面，不需要登录：

**[github.com/godzff/tachy-releases/releases/latest](https://github.com/godzff/tachy-releases/releases/latest)**

![Releases 页面的 Assets 列表](images/download-releases.png)
*图 1-1 最新版本的 Releases 页面，安装包在 Assets 下面*

## 每个系统只下载一个文件

在 Assets 里点你的系统对应的那一行，浏览器会把它存到「下载」文件夹：

| 你的电脑 | 点这个文件 |
|---|---|
| Mac（M1、M2、M3、M4 等 Apple 芯片） | `Tachy-<版本>-macos-arm64.dmg` |
| Windows 10 / 11 | `Tachy-<版本>-windows-x64.zip` |
| Ubuntu 或其他 GNOME 桌面 | `Tachy-<版本>-linux-x64.tar.gz` |

另外三个文件不用下载：

- `Tachy-<版本>-macos-arm64.app.zip`：Mac 上的 Tachy 自动更新时下载它。
- `SHA256SUMS`：每个安装包的校验和，Tachy 自动更新时用它核对下载的文件。
- `Source code`：GitHub 自动生成的，里面没有程序。

> [!TIP]
> 不确定 Mac 是不是 Apple 芯片：点屏幕左上角的苹果菜单 →「关于本机」，「芯片」一行写着 Apple M 开头的就是。写「处理器 Intel」的 Mac 目前没有安装包。

## 想核对下载的文件（可选）

在 Ubuntu 或 Mac 的终端里，进入下载文件夹运行：

```sh
cd ~/Downloads
curl -fsSLO https://github.com/godzff/tachy-releases/releases/latest/download/SHA256SUMS
shasum -a 256 --ignore-missing -c SHA256SUMS
```

你下载的那个包显示 `OK` 就是完整的。Tachy 自动更新时每次都会自己做这一步。
