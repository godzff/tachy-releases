# Windows

适用于 Windows 10 和 11（x64）。

## 1. 解压到固定的文件夹

1. 右键下载的 `Tachy-<版本>-windows-x64.zip` →「全部解压缩」，里面只有一个 `tachy.exe`。
2. 按 <kbd>Win</kbd>+<kbd>R</kbd>，粘贴下面这行，回车，打开你自己的程序文件夹：

   ```text
   %LOCALAPPDATA%\Programs
   ```

3. 在里面新建文件夹 `Tachy`，把 `tachy.exe` 放进去。

不要放在 `C:\Program Files` 下面：普通权限写不了那里，Tachy 就没法自动更新。

## 2. 第一次运行时放行

双击 `tachy.exe`。Windows SmartScreen 弹出「Windows 已保护你的电脑」时，点「更多信息」→「仍要运行」。

<div class="todo-shot">【待补截图】SmartScreen 提示框，「更多信息」展开后的「仍要运行」按钮</div>

## 3. 在任务栏右下角找到它

图标在任务栏右下角的通知区域，第一次通常被收在 **^** 里。点开 **^**，把 Tachy 图标拖到任务栏上，它就一直显示。单击图标打开面板，面板和 [面板](../panel.md) 一章里的截图相同。

<div class="todo-shot">【待补截图】任务栏通知区域里的 Tachy 图标和打开的面板</div>

Windows 的通知区域图标是正方形，Tachy 在里面只画四根柱；网速和数字把鼠标停在图标上就能看到。

## 4. 设成登录后自动启动

1. 按 <kbd>Win</kbd>+<kbd>R</kbd>，粘贴下面这行，回车，打开「启动」文件夹：

   ```text
   shell:startup
   ```

2. 按住 <kbd>Alt</kbd>，把 `tachy.exe` 从 `Tachy` 文件夹拖进「启动」文件夹，放下后是一个快捷方式。

## Windows 上的差别

- 温度只能读到 NVIDIA 显卡的，CPU 温度一栏写「需管理员」：Windows 只向管理员提供这些传感器。
- 网络排行是空的，只有网速总量：Windows 只向管理员提供按连接的流量统计，面板里写明了原因。
