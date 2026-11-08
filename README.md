# Hold to Boost Speed

> 长按方向键临时加速，松开立刻回到原速 —— 专为 IINA 打造。

[![IINA](https://img.shields.io/badge/IINA-%E2%89%A51.4-blue)](https://iina.io)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![macOS](https://img.shields.io/badge/macOS-%E2%89%A511-lightgrey)](https://www.apple.com/macos/)
<p align="center">
    <a href="https://linux.do" alt="LINUX DO">
        <img
            src="https://img.shields.io/badge/LINUX-DO-FFB003.svg?logo=data:image/svg%2bxml;base64,DQo8c3ZnIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgd2lkdGg9IjEwMCIgaGVpZ2h0PSIxMDAiPjxwYXRoIGQ9Ik00Ni44Mi0uMDU1aDYuMjVxMjMuOTY5IDIuMDYyIDM4IDIxLjQyNmM1LjI1OCA3LjY3NiA4LjIxNSAxNi4xNTYgOC44NzUgMjUuNDV2Ni4yNXEtMi4wNjQgMjMuOTY4LTIxLjQzIDM4LTExLjUxMiA3Ljg4NS0yNS40NDUgOC44NzRoLTYuMjVxLTIzLjk3LTIuMDY0LTM4LjAwNC0yMS40M1EuOTcxIDY3LjA1Ni0uMDU0IDUzLjE4di02LjQ3M0MxLjM2MiAzMC43ODEgOC41MDMgMTguMTQ4IDIxLjM3IDguODE3IDI5LjA0NyAzLjU2MiAzNy41MjcuNjA0IDQ2LjgyMS0uMDU2IiBzdHlsZT0ic3Ryb2tlOm5vbmU7ZmlsbC1ydWxlOmV2ZW5vZGQ7ZmlsbDojZWNlY2VjO2ZpbGwtb3BhY2l0eToxIi8+PHBhdGggZD0iTTQ3LjI2NiAyLjk1N3EyMi41My0uNjUgMzcuNzc3IDE1LjczOGE0OS43IDQ5LjcgMCAwIDEgNi44NjcgMTAuMTU3cS00MS45NjQuMjIyLTgzLjkzIDAgOS43NS0xOC42MTYgMzAuMDI0LTI0LjM4N2E2MSA2MSAwIDAgMSA5LjI2Mi0xLjUwOCIgc3R5bGU9InN0cm9rZTpub25lO2ZpbGwtcnVsZTpldmVub2RkO2ZpbGw6IzE5MTkxOTtmaWxsLW9wYWNpdHk6MSIvPjxwYXRoIGQ9Ik03Ljk4IDcwLjkyNmMyNy45NzctLjAzNSA1NS45NTQgMCA4My45My4xMTNRODMuNDI2IDg3LjQ3MyA2Ni4xMyA5NC4wODZxLTE4LjgxIDYuNTQ0LTM2LjgzMi0xLjg5OC0xNC4yMDMtNy4wOS0yMS4zMTctMjEuMjYyIiBzdHlsZT0ic3Ryb2tlOm5vbmU7ZmlsbC1ydWxlOmV2ZW5vZGQ7ZmlsbDojZjlhZjAwO2ZpbGwtb3BhY2l0eToxIi8+PC9zdmc+" /></a>
</p>

---

## 这是什么

看网课、看讲座时最常见的两个需求：**跳过废话** 和 **听不懂的地方慢放**。
IINA 自带的方向键只能固定 ±5 秒跳转，倍速得用 `⌘]` 手动调、再手动调回来。

这个插件把它变成"像按住快进键一样自然"：

| 操作 | 效果 |
| --- | --- |
| **长按 `→`** | 以 **2×** 播放，**松开立刻恢复原速** |
| **长按 `←`** | 以 **3×** 播放，**松开立刻恢复原速** |
| **短按 `→`** | 快进 5 秒（和 IINA 原装完全一样） |
| **短按 `←`** | 快退 5 秒（和 IINA 原装完全一样） |

- 倍速、快进秒数、长按阈值全部可在设置里改，不用改代码。
- 松开时**回到按之前的那个速度**，而不是硬编码回 1×：你本来用 1.5× 看，长按加速后松开仍然是 1.5×。
- 加速期间如果你自己用 `⌘]` / `⌘\` 改了速度，插件**不会**覆盖你的选择。

## 安装

### 方式一：下载发布包（推荐）

1. 到 [Releases](../../releases) 下载最新的 `hold-to-boost-speed-x.y.z.iinaplgz`
2. 打开 IINA → 菜单栏 **插件 → 显示插件面板**
3. 点 **安装本地插件…**，选中刚下载的文件
4. 按下面的「**必做：安装配套输入配置**」→ 用**方式 A** 或**方式 B** 操作一次

### 方式二：从源码

```bash
git clone https://github.com/zhuiyi3141/iina-hold-to-boost-speed.git
cd iina-hold-to-boost-speed
/Applications/IINA.app/Contents/MacOS/iina-plugin link .
```

改完代码要**重启 IINA** 才生效（插件不热重载）。

## 必做：安装配套输入配置

> ⚠️ 不做这一步，插件**不会工作**，而且不会有任何报错。这是本插件唯一需要手动操作的地方。

选一种方式，复制粘贴执行，然后**重启 IINA** 即可。

### 方式 A：一条命令（从 Releases 安装的用户用这个）

不需要下载源码、不需要进任何目录：

```bash
mkdir -p "$HOME/Library/Application Support/com.colliderli.iina/input_conf" \
&& curl -fL \
     "https://raw.githubusercontent.com/zhuiyi3141/iina-hold-to-boost-speed/main/input.conf" \
     -o "$HOME/Library/Application Support/com.colliderli.iina/input_conf/holdspeed.conf" \
&& defaults write com.colliderli.iina currentInputConfigName -string "holdspeed"
```

> `mkdir -p` 不能省：全新安装的 IINA 可能还没有 `input_conf` 目录。

### 方式 B：离线，从刚下载的 `.iinaplgz` 里取（不需要网络）

`.iinaplgz` 本质是个 zip，`input.conf` 就在里面。把第一行的路径换成你实际下载的位置（通常在 `~/Downloads`），版本号不用改，`*` 会自己匹配：

```bash
PKG=$(ls -t "$HOME/Downloads"/hold-to-boost-speed-*.iinaplgz | head -1)
mkdir -p "$HOME/Library/Application Support/com.colliderli.iina/input_conf" \
&& unzip -p "$PKG" input.conf \
     > "$HOME/Library/Application Support/com.colliderli.iina/input_conf/holdspeed.conf" \
&& defaults write com.colliderli.iina currentInputConfigName -string "holdspeed"
```

### 方式 C：从源码安装的用户

在**仓库根目录**下执行（`git clone` 之后 `cd` 进去的那个目录），把 `input.conf` 拷过去：

```bash
mkdir -p "$HOME/Library/Application Support/com.colliderli.iina/input_conf"
cp input.conf "$HOME/Library/Application Support/com.colliderli.iina/input_conf/holdspeed.conf"
defaults write com.colliderli.iina currentInputConfigName -string "holdspeed"
```

> 这条命令只有在当前目录**就是仓库根目录**时才有效。在别处执行会报 `cp: input.conf: No such file or directory` —— 这也正是早期版本 README 的问题，现在不再把这种方式当作主要推荐。

### 怎么确认装好了

```bash
ls -l "$HOME/Library/Application Support/com.colliderli.iina/input_conf/holdspeed.conf"
defaults read com.colliderli.iina currentInputConfigName
```

第一条要看到一个 4～5 KB 的文件（大约 78 条绑定），第二条要输出 `holdspeed`。

也可以纯手动操作：IINA → 设置 → 快捷键 → 输入配置 → 选择 `holdspeed`。

### 为什么需要它

IINA 的键盘事件流程里，`MainWindow.keyDown` 的**第一件事**是：

```swift
if menu?.performKeyEquivalent(with: event) == true { return }
```

而菜单项的快捷键来自 `PlayerCore.keyBindings`。IINA 默认配置里有 `RIGHT seek 5`，它会被 `MenuController.updateKeyEquivalentsFrom()` 挂到「回放 → 渐进 5 秒」菜单项上（实测 `AXMenuItemCmdChar = 63235 = NSRightArrowFunctionKey`）。

结果就是：**按方向键时，事件在 `NSApplication` 派发阶段就被菜单抢走，播放窗口根本收不到 `keyDown`**。而 `keyUp` 不走菜单，所以能到窗口 —— 这会造成"只有松开事件、没有按下事件"的诡异现象，插件的 `onKeyDown` 永远是死的。

### 解决办法

配套的 `input.conf` 只把两行改动了：

```diff
- RIGHT seek  5
- LEFT  seek -5
+ RIGHT seek 5 keyframes
+ LEFT  seek -5 keyframes
```

`MenuController.sameKeyAction()` 在比对菜单项时会**剥掉 `relative` 和 `exact` 两个 flag**，但 `keyframes` 会被保留：

```swift
if let index = splitArray.firstIndex(of: "relative") {
  splitArray.remove(at: index)   // mpv 默认就是 relative，比对时忽略
}
```

于是 `seek 5 keyframes` 不再匹配「渐进 5 秒」菜单项 → 方向键落回窗口 → 插件拿到 `keyDown`。

> 顺带一提，如果你试过 `seek 5 relative`，它**不管用** —— 正因为 `relative` 会被剥掉，照样匹配上菜单项。

### 关掉插件会怎样？

**方向键会自动回到 IINA 原装的快进 / 快退，不需要改回任何配置。**

因为 `seek 5 keyframes` 本身就是一条**正常的 seek 绑定**，行为与 `seek 5` 完全等价（mpv 的 seek 默认就按关键帧跳转 —— IINA 源码注释里也这么写：*"the mpv seek command normally defaults to seeking by keyframes"*）。

插件只是"叠加"在原生行为之上，禁用后不留下任何副作用。你可以放心开关试。

## 设置项

IINA → 设置 → 插件 → Hold to Boost Speed → 简介（ⓘ 图标）

| 设置项 | 默认值 | 说明 |
| --- | --- | --- |
| 长按 `→` 时的倍速 | `2.0` | 范围 1–8 |
| 长按 `←` 时的倍速 | `3.0` | 范围 1–8 |
| 短按快进秒数 | `5` | 与 IINA 原生一致 |
| 长按判定阈值（毫秒） | `250` | 按下超过这个时间才算长按 |

`250ms` 是个比较舒服的值：低于它松手算短按（跳转），高于它算长按（加速）。嫌容易误触发就调大。

## 兼容性

- IINA **1.4 及以上**（用到了 `iina.input.onKeyDown` / `onKeyUp` API，1.3 没有）
- macOS 11+
- 几乎不耗资源：只有按键事件触发时才执行，没有轮询、没有定时器空转

已知情况：
- **全屏和普通窗口都可用**，不用切窗口。
- 如果方向键被其他插件/菜单抢占，插件会在换片时用 OSD 提醒你。

## 排查

插件会把诊断信息写到：

```
$TMPDIR/iina-com.zhuiyi3141.iina.hold-speed/debug.log
```

正常加载时应该长这样：

```
=== session start ===
input type=object PRIORITY_HIGH=200 PRIORITY_LOW=100
bindings=91 stolenByMenu=[] actions=["seek 5 keyframes","seek -5 keyframes"]
registered RIGHT
registered LEFT
effective: RIGHT=2x LEFT=3x seek=5s longMs=250
ready. speed=1
```

**关键看这两行：**

- `stolenByMenu=[]` —— 空数组才是对的。如果出现 `["RIGHT"]`，说明输入配置没切到 `holdspeed`，方向键又被菜单抢走了。
- `actions=["seek 5 keyframes", ...]` —— 必须带 `keyframes`。如果显示 `seek 5`，同上。

长按生效时会出现：

```
DOWN RIGHT isRepeat=false → boost RIGHT -> 2x (prev 1)
UP RIGHT → restore RIGHT -> 1x
```

## 我踩过的坑（留给未来的自己）

1. **绝对不要在插件加载期间调用 `iina.menu.forceUpdate()`。**
   它会在 `MenuController.updatePluginMenu()` 里重入 `libdispatch` 的 once 锁，IINA 直接 `SIGTRAP` 崩溃：
   ```
   BUG IN CLIENT OF LIBDISPATCH: trying to lock recursively
   ```
   我为此崩了十几次。

2. **`seek 5 relative` 不能用来绕开菜单**，因为 `sameKeyAction` 会剥掉 `relative`。
   能用的只有 `keyframes`（保留）或 `no-osd`（前缀不同，但不匹配菜单项）—— 后者会吞掉 seek 的时长 OSD，所以选了 `keyframes`。

3. **手写 `input.conf` 很容易丢绑定。**
   一开始我只抄了默认文件的一部分，`bindings` 从 89 掉到 50，丢了 40 条快捷键。
   正确做法是基于 `/Applications/IINA.app/Contents/Resources/config/iina-default-input.conf` 完整复制、只改需要的行。

4. **换片时要先恢复速度再清状态。**
   否则 mpv 的 `speed` 会跨文件延续，新视频一上来就是 2× 播放。

5. **别自己发「速度已改变」的 OSD。**
   IINA 的 `PlayerCore.speedChanged()` 已经会发 `sendOSD(.speed(speed))`，重复发会互相盖掉。

## 开发

```bash
# 打包成可发布的分发包
/Applications/IINA.app/Contents/MacOS/iina-plugin pack .

# 语法检查（macOS 自带，不需要 node）
/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/Helpers/jsc \
  -e "load('main.js')"
```

## 许可

[MIT](LICENSE)

最初基于 [TheSunset/iina-plugin-hold-speed](https://github.com/TheSunset/iina-plugin-hold-speed) 的思路（单键 + 单倍速）改造而成，现已重写为双键独立倍速 + 输入配置联动方案。

安装文档的改进来自 [@KennyXiang](https://github.com/KennyXiang) 在 [#1](https://github.com/zhuiyi3141/iina-hold-to-boost-speed/issues/1) 里的反馈——他指出了「按 README 拷 `input.conf` 会失败」这个问题，并给出了从 raw 地址直接拉取的解法。

---

## 友链

- [LINUX DO](https://linux.do/) —— 开放、友善的中文技术社区。
