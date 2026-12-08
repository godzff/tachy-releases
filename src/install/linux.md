# Ubuntu（GNOME）

适用于 Ubuntu 26.04 及以后等用 GNOME 45–50 桌面的 x64 电脑。程序需要 glibc 2.43 或更新，不确定时在终端运行 `ldd --version`，第一行末尾的数字不小于 2.43 就能用。

下面每个代码块右上角都有复制按钮，点一下复制，粘到终端（<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd> 打开）里回车。

## 1. 下载

按 [下载](../download.md) 一章，把 `Tachy-<版本>-linux-x64.tar.gz` 存到「下载」文件夹（`~/Downloads`）。文件夹里只留一个版本的包，下面的命令用 `*` 代替版本号。

## 2. 解压并安装

```sh
cd ~/Downloads
tar -xzf Tachy-*-linux-x64.tar.gz
install -Dm755 tachy-*/tachy ~/.local/bin/tachy
sh tachy-*/gnome/install.sh
```

这 4 行做了三件事：

| 命令 | 作用 |
|---|---|
| `tar -xzf …` | 解压出 `tachy-<版本>` 文件夹 |
| `install -Dm755 …` | 把程序放到 `~/.local/bin/tachy`，那里不需要管理员权限，Tachy 以后能自己更新 |
| `sh …/gnome/install.sh` | 装一个 GNOME 小扩展，让你**单击**图标就打开面板 |

## 3. 设成登录后自动启动

```sh
mkdir -p ~/.config/autostart && printf "[Desktop Entry]\nType=Application\nName=Tachy\nExec=%s\n" "$HOME/.local/bin/tachy" > ~/.config/autostart/tachy.desktop
```

## 4. 现在就启动

```sh
setsid -f ~/.local/bin/tachy
```

终端里的样子：

![终端里依次执行安装命令](../images/linux-install-terminal.png)
*图 2-1 在 Ubuntu 26.04 的终端里执行以上命令。最后一行 `tachy --version` 只是确认装好了，可以不运行*

顶栏右侧出现一个蜂鸟图标、四根小柱和上下行网速，就是 Tachy：

![顶栏里的 Tachy 图标](../images/menubar-calm.png)
*图 2-2 顶栏里的 Tachy：蜂鸟、C M D G 四根柱、上行和下行网速*

## 5. 注销再登录一次

点顶栏最右边的电源图标 →「注销」，再登录。登录后：

- 第 2 步装的扩展生效，单击 Tachy 图标直接打开面板；
- 第 3 步的设置生效，Tachy 自动启动。

注销之前，单击图标会先弹出一个小菜单，点「打开 Tachy」一样能打开面板；双击图标也行。

![单击图标弹出的打开 Tachy 和退出菜单](../images/linux-tray-menu.png)
*图 2-3 扩展生效前，单击图标弹出这个菜单*

## 需要什么

- GNOME 的 AppIndicator 扩展。Ubuntu 默认装好并启用了；其他发行版装 `gnome-shell-extension-appindicator` 并在「扩展」应用里打开它。
- `curl` 或 `wget`，自动更新用。Ubuntu 默认有 `wget`。

装好了，下一步看 [菜单栏图标](../menubar.md)。
