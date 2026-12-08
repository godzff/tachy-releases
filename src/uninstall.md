# 卸载

先点 ⚙ →「退出 Tachy」，再按你的系统删除下面的文件。

## Ubuntu（GNOME）

```sh
rm -f ~/.local/bin/tachy ~/.local/bin/tachy.old ~/.config/autostart/tachy.desktop
rm -rf ~/.cache/tachy ~/.local/share/gnome-shell/extensions/tachy-tray@tachy.app
```

注销再登录一次，单击扩展随之卸掉。

## macOS

1. 打开「系统设置」→「通用」→「登录项」，选中 Tachy，点 **−**。
2. 把「应用程序」里的 Tachy 拖到废纸篓。
3. 在「访达」里按 <kbd>⇧</kbd><kbd>⌘</kbd><kbd>G</kbd>，粘贴下面这行，回车，删掉打开的 `Tachy` 文件夹：

   ```text
   ~/Library/Caches/Tachy
   ```

## Windows

1. 按 <kbd>Win</kbd>+<kbd>R</kbd>，输入 `shell:startup` 回车，删掉 Tachy 的快捷方式。
2. 删掉 `tachy.exe` 所在的文件夹（按本手册安装的是 `%LOCALAPPDATA%\Programs\Tachy`）。
3. 按 <kbd>Win</kbd>+<kbd>R</kbd>，粘贴下面这行，回车，删掉打开的文件夹：

   ```text
   %LOCALAPPDATA%\Tachy
   ```
