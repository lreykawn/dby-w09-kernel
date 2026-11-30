# 应用窗口弹不出屏幕键盘：fcitx5 抢了 IBus 的名字

> **⚠️ 本文结论不完整，已被 [RESEARCH-OSK-TEXT-INPUT-V3-2026-11-29.md](RESEARCH-OSK-TEXT-INPUT-V3-2026-11-29.md) 取代（同日 20:00）。**
> fcitx5 抢总线名这件事本身是事实，但清掉它之后键盘仍然不弹。真正的闸门是
> `GTK_IM_MODULE=ibus` / `gtk-im-module='ibus'` 把 GTK 客户端钉在 ibus 的 D-Bus 模块上，
> 客户端因此**从不创建 `zwp_text_input_v3` 对象**，`enable()` 一次都不发，
> mutter 的 `input-panel-state` 永远 OFF。本文写的「`Main.inputMethod` focus-in 才弹」
> 把触发点指错了对象。保留本文只为记录当时排查到的 fcitx5 那一半。

日期：2026-11-29
设备：Huawei MatePad 11 (DBY-W09)，Ubuntu 24.04 GNOME 46 / Wayland，无实体键盘

## 现象

- 终端、文件管理器、设置里点文本输入框，**屏幕键盘不出现**。
- 但 Overview 搜索框、Alt+F2 一敲字符，键盘**正常弹出**。
- 日志里刷 `No IM module matching GTK_IM_MODULE=fcitx found`。

## 两条完全不同的触发路径

| 场景 | 触发 | 依赖 |
|---|---|---|
| shell 自己的输入框（Overview 搜索、Alt+F2） | `Clutter.Text` 焦点 → `keyboard.js:_onKeyFocusChanged` 直接 `open()` | 不需要输入法 |
| **任何应用窗口** | `Main.inputMethod`（libibus 客户端，`js/misc/inputMethod.js`）在 focus-in 后发 `input-panel-state(ON)` | **必须有可用的 IBus** |

所以"搜索框能弹、应用里不弹"＝输入法通道断了，不是应用不配合。

## 断在哪

1. `dby-extras.sh` 装了 fcitx5（当初给 Plasma 那版备的），im-config 的发行版原样规则
   `IM_CONFIG_PREFERRED_RULE="zh_CN,fcitx5:…"` 于是把 `~/.xinputrc` 写成 `run_im fcitx5`。
2. 会话启动：`im-launch.desktop` 拉起 `fcitx5 -d`，它的 `libibusfrontend` 注册并持有
   `org.freedesktop.IBus`。
3. GNOME 的 `org.freedesktop.IBus.session.GNOME` 启动 `ibus-daemon --panel disable`，
   4.9 秒后 **status=0 退出**——前台复现原话：
   `current session already has an ibus-daemon.`
4. 名字在、接口不全：`GetAddress` → `UnknownMethod`（`CreateInputContext` 却能用），
   libibus 初始化失败 → 永远没有 focus-in → 应用窗口无键盘。

fcitx5 自己也没有能显示的键盘：`libvirtualkeyboard.so` 的 addon conf 写的是
`DBus 虚拟键盘后端 / Category=UI`（给外部 VK 用的后端），`libwaylandim.so` 走
`zwp_input_method_v2`，mutter 不实现。**整机唯一能弹的键盘是 gnome-shell 的，只走 IBus。**

额外浪费：只装了 gtk3/qt5 前端，没有 `fcitx5-frontend-gtk4`，GNOME 46 的 GTK4 应用
连中文都进不了 fcitx5。

## 修法（2026-11-29 已实施）

1. `apt-get purge 'fcitx5*'` + `autoremove`（不会带走 ibus / ubuntu-desktop，已 `-s` 验证）。
2. `im-config -n ibus` → `~/.xinputrc = run_im ibus`；镜像里同时写 `/etc/skel/.xinputrc`。
3. `/etc/environment` 补 `GTK_IM_MODULE/QT_IM_MODULE/CLUTTER_IM_MODULE=ibus`、`XMODIFIERS=@im=ibus`。
   注意：`XDG_CURRENT_DESKTOP=ubuntu:GNOME` 时 im-config 的 `21_ibus.rc` 会
   "hands off to desktop" 直接 return，**一个变量都不导出**，所以必须自己写。
4. dconf 系统库 `/etc/dconf/db/local.d/00-dby-input-sources`：
   - `sources=[('xkb','us'),('ibus','libpinyin')]`
   - `gtk-im-module='ibus'`（PAM 之外的 GTK 兜底）
   - `screen-keyboard-enabled=true`
5. 删掉 `~/.config/fcitx5` 残留，避免用户以为还在。

## 验证

必须重启会话（IM 环境变量在登录时注入，gnome-shell 的 `Main.inputMethod` 也在启动时建立）。
`reboot` 在这台机器上会黑屏，用 `poweroff` 再开机。

重启后应满足：

```sh
systemctl --user is-active org.freedesktop.IBus.session.GNOME   # active 且不再秒退
ibus engine                                                      # libpinyin / xkb:us::eng
gsettings get org.gnome.desktop.interface gtk-im-module          # 'ibus'
# 终端里点输入框 → 键盘弹出；OSK 打拼音 → 候选窗由 shell 画
```

## 回退

`/root/im-migration-20261129/` 存了改动前的 `~/.xinputrc`、input-sources、屏幕键盘开关、
fcitx5 包清单和 `~/.config/fcitx5`。回退＝重装 fcitx5 + `im-config -n fcitx5` + 恢复 dconf。
