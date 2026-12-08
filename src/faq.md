# 常见问题

## Ubuntu 顶栏里看不到 Tachy

Tachy 的图标靠 GNOME 的 AppIndicator 扩展显示。运行下面这行，没有输出就是没启用：

```sh
gnome-extensions list --enabled | grep -i appindicator
```

Ubuntu 默认启用它。其他发行版先装 `gnome-shell-extension-appindicator`，在「扩展」应用里打开 AppIndicator，注销再登录。

扩展正常、图标仍然没有，说明 Tachy 没在运行：

```sh
setsid -f ~/.local/bin/tachy
```

## 单击图标弹出「打开 Tachy / 退出」菜单

单击打开面板的扩展要注销再登录才加载。登录前点菜单里的「打开 Tachy」，或者双击图标。

## 运行 tachy 报 `GLIBC_2.43' not found`

Linux 版需要 glibc 2.43 或更新，也就是 Ubuntu 26.04 及以后。更早的系统目前不能用。

## CPU 冲到 100% 了，为什么不变红

C 柱看的是最近 60 秒的平均，到 85% 才变红。几秒的满载是正常的，面板曲线上能看到，菜单栏不打扰你。规则见 [变红的规则](rules.md)。

## 内存用了 80%，为什么 M 柱不红

M 柱变红看的是系统报告的内存压力，不是用了多少。系统会主动拿空闲内存做缓存，用得多不等于不够用。面板里内存行的副标题写着当前的压力：正常、吃紧或严重不足。

## Windows 上看不到网速

通知区域的图标是正方形，只画四根柱。鼠标停在图标上，提示里有 CPU、内存、磁盘、显卡和上下行网速。

## Windows 上网络排行是空的

Windows 只向管理员提供按连接的流量统计，Tachy 在 Windows 上只显示网速总量，排行标题旁写着「这里只看总量」。

## Ubuntu 上浏览器的网速比实际少

Ubuntu 上按程序的网速只统计 TCP。浏览器看视频常走 QUIC（UDP），这部分不计入排行；网络行的总网速包含它。

## 面板收不起来

点面板外的任意窗口、再点一次图标，或按 <kbd>Esc</kbd>。在 Ubuntu 上点空白桌面不算点了别的窗口，面板会留着。

## Tachy 会上传我的数据吗

不会。Tachy 只在检查更新时访问 `github.com/godzff/tachy-releases` 下载 `SHA256SUMS` 和安装包，不发送任何电脑上的数据。
