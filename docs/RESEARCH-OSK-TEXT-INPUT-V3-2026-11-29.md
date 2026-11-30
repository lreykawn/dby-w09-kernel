# 屏幕键盘弹不出：应用被钉在 ibus 的 GTK 模块上，绕开了 text-input-v3

> **⚠️ 本文的修法不充分（同日晚上发现）**：清 `/etc/environment` 和 dconf 只是
> "不再往环境里加"，**挡不住会话启动时 `gdm-wayland-session` 重新注入
> `GTK_IM_MODULE=ibus`**，用户重启一次就复现。真正的闸门是 session 的 `Exec` 行，
> 见 [RESEARCH-OSK-EXEC-2026-11-29.md](RESEARCH-OSK-EXEC-2026-11-29.md)。
> 本文关于"哪条链路触发键盘"和"`GTK_IM_MODULE=ibus` 必然弹不出"的分析仍然成立。

2026-11-29 · DBY-W09 · GNOME 46 / Wayland · ibus 1.5.29 + libpinyin

## 一、现象与上一轮的错误结论

用户：「我在终端唤醒不了虚拟键盘」。上一轮的定位是 **fcitx5 抢了 `org.freedesktop.IBus` 的名字**，
这个判断本身没错 —— fcitx5 的 `libibusfrontend` 持有那个总线名，GNOME 的 `ibus-daemon` 起来看到
`current session already has an ibus-daemon` 就以 `status=0` 退出，于是所有应用窗口的输入法全灭。

但顺手做的第二件事是错的：为了「统一到 ibus」，把

```sh
GTK_IM_MODULE=ibus      # /etc/environment
QT_IM_MODULE=ibus
CLUTTER_IM_MODULE=ibus
gtk-im-module='ibus'    # /etc/dconf/db/local.d/00-dby-input-sources
```

一起写死了。**这一条恰恰是键盘永远不弹的原因**，所以清掉 fcitx5 之后症状一点没变。

## 二、真实链路（只有一条）

```
应用 get_text_input() + 焦点进入 → zwp_text_input_v3.enable()
   → mutter 把 seat 的 input-panel-state 置 ON
   → gnome-shell  js/ui/status/keyboard.js  _onKeyboardStateChanged()
   → Keyboard.open() → 键盘上滑
```

对应源码（GNOME 46，`gresource extract /usr/lib/gnome-shell/libshell-14.so <path>` 取出）：

| 位置 | 内容 |
|---|---|
| `keyboard.js:1669` | `_onKeyboardStateChanged(controller, state)`：`OFF`→close，`ON`→open，`TOGGLE`→取反 |
| `keyboard.js:1683` | `if (enabled) this.open(Main.layoutManager.focusIndex)` |
| `keyboard.js:1720` | `Keyboard.open()`：置 `_keyboardRequested = true` |
| `keyboard.js:1105` | `_syncEnabled()`：`a11y screen-keyboard-enabled` 或 `touch-mode + 触摸屏` 才创建 Keyboard |

关键点：**`misc/inputMethod.js`（libibus 客户端）不是键盘的触发器**。它只负责把按键送给引擎、
回传候选/预编辑（`vfunc_focus_in` → `context.focus_in()`）。上一轮把触发点记成「Main.inputMethod
focus-in 才弹」，方向就跑偏到输入法上了。

## 三、为什么 `GTK_IM_MODULE=ibus` 一定弹不出

ibus 的 GTK 模块（`ibus-gtk3` / `ibus-gtk4`）走的是 `org.freedesktop.IBus` 的 D-Bus 接口，
**客户端压根不创建 `zwp_text_input_v3` 对象**，`enable()` 一次都不发 → mutter 的 panel-state
永远是 OFF → shell 的 `Keyboard.open()` 永远不被调用。dconf 的 `gtk-im-module` 是同一件事的
第二条路（`gsd-xsettings` 把它读进 `GtkSettings`，GTK3/GTK4 一视同仁），所以两处必须都清。

## 四、判据（不需要肉眼，也不需要人手）

```sh
WAYLAND_DEBUG=1 GTK_IM_MODULE=<mode> <在 Wayland 上有输入的 GTK 程序> 2>&1 \
  | grep 'text_input_v3@[0-9]*\.enable'
```

日志原文形如 `-> zwp_text_input_v3@49.enable()`，所以 grep 里那个 `@数字` 不能省 —— 少了它
会得到 0 次，看起来「两种模式都不行」，白绕一轮。

实测（同一客户端，窗口最大化后用 uinput 触摸点进输入框拿到焦点）：

| 条件 | 是否 bind `zwp_text_input_manager_v3` | 是否 `get_text_input` | `enable()` 次数 |
|---|---|---|---|
| `GTK_IM_MODULE=ibus` | 否（只在 registry 里看到 global） | 否 | **0** |
| 不设 / `=wayland` | 是 | 是 | **2** |

`focused=False` 不影响结论：`enable()` 由 `text_input.enter(surface)` 触发，日志里能看到
`zwp_text_input_v3@49.enter(wl_surface@37)` 紧跟 `enable()`。

## 五、修法（三处，都已落设备）

1. `/etc/environment`：删掉 `GTK_IM_MODULE` / `QT_IM_MODULE` / `CLUTTER_IM_MODULE`，
   **只留 `XMODIFIERS=@im=ibus`**（给 XWayland 应用走 XIM）。
2. `/etc/dconf/db/local.d/00-dby-input-sources`：删掉 `[org/gnome/desktop/interface]` 下的
   `gtk-im-module='ibus'`，`dconf update`。保留输入源与 `screen-keyboard-enabled=true`。
3. `dist/pkg/aux/dby-extras.sh`：GNOME 分支不再写这四个变量，只写 `XMODIFIERS`；
   dconf 模板里去掉 `gtk-im-module`。把「引擎选择」和「应用侧协议」拆成两条独立说明。

引擎侧不变：ibus + libpinyin，`~/.xinputrc` 仍 `run_im ibus`。

## 六、会话重启的两个坑

- **`gnome-terminal` 的服务进程是 D-Bus 激活的**（客户端只发请求给 `org.gnome.Terminal`），
  所以 `env -u GTK_IM_MODULE gnome-terminal` 完全无效 —— 它的环境来自 dbus-daemon 的激活环境。
  临时办法：`systemctl --user unset-environment GTK_IM_MODULE` +
  `dbus-update-activation-environment --systemd GTK_IM_MODULE=`（空串被 GTK 当未设置）再杀掉
  server 重开；彻底办法是重启会话。
- **`loginctl terminate-session` 之后 GDM 不会自动重登**。`AutomaticLoginEnable=true` 只在
  GDM 启动时生效，登出后会停在登录界面（本机没有实体键盘，很尴尬）。补一条
  `systemctl restart gdm` 才会重新 autologin 进 alice 的 Wayland 会话。

## 七、验证结果

- GTK4 测试窗：`enable()` 2 次，键盘上滑（截图确认）。
- GTK3 `gnome-terminal`（用户实际场景）：正常启动的终端，**焦点进入即自动弹键盘**，无需点击。
- 中文输入：切到 libpinyin 后 uinput 敲 `nihao`，终端预编辑显示「你好」，
  键盘上方候选行 `你好好 / 妮妮 / 你 / 尼 / 呢` 正常，`ibus engine` = `libpinyin`。

## 八、教训

1. **「统一到某个输入法」不等于「让应用去连它」。** 引擎归引擎（ibus-daemon 持有总线名），
   应用侧归协议（Wayland 下必须 text-input-v3）。把 `*_IM_MODULE` 钉死在 Wayland 会话里，
   等于把 GNOME 唯一的键盘触发链掐掉。
2. **改完环境变量先问「这个进程是谁起的」**：D-Bus 激活 / systemd user / shell 派生三条路
   继承的环境各不相同，`env -u` 只对当前这条生效。
3. **grep 日志要先看一行原文**。`zwp_text_input_v3@49.enable()` 与 `zwp_text_input_v3.enable`
   差一个 `@id`，我按后者统计得到「两种模式都是 0」，差点把正确结论推翻。
