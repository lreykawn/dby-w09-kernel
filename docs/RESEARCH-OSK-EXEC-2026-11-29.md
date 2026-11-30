# 屏幕键盘弹不出（续）：真正的闸门是会话 Exec，不是环境文件

2026-11-29 晚 · DBY-W09 · GNOME 46 / Wayland · gnome-session 46.0-1ubuntu4

> 前一篇 `RESEARCH-OSK-TEXT-INPUT-V3-2026-11-29.md` 的**结论方向是对的**：
> `GTK_IM_MODULE=ibus` 会让 GTK 客户端绕开 `zwp_text_input_v3`，键盘必不弹。
> 但那篇给的修法只是"不再往环境里加"，**挡不住会话启动时被重新注入**。
> 用户重启一次就复现，体感就是"修好了又掉了"。本文补上真正的闸门。

## 一、判据要落在进程环境，不是配置文件

配置文件全部干净，键盘照样不弹。真正该看的三个地方：

```sh
# 1. systemd user manager（GTK 应用的环境来源）
systemctl --user show-environment | grep IM_MODULE

# 2. 会话进程自己
sudo tr '\0' '\n' < /proc/$(pgrep -x gnome-shell)/environ | grep IM_MODULE

# 3. 行为（最终判据）
#    开终端 → 触摸点进输入区 → 键盘是否上滑
```

实测现场（修前）：`/etc/environment` 里没有、dconf 的 `gtk-im-module` 是 `''`、
但上面 1 和 2 都还在报 `GTK_IM_MODULE=ibus` / `QT_IM_MODULE=ibus` /
`CLUTTER_IM_MODULE=ibus`。

## 二、四个被证伪的假设

| 假设 | 实测结果 |
|---|---|
| `70im-config_launch` 在会话启动时跑，改 `~/.xinputrc` 就够 | **`/etc/X11/Xsession.d/` 在 Wayland 会话里完全不执行**。放一个写探针文件的 `99zz-...` 进去，`systemctl restart gdm` 后探针文件从未生成。那是 `/etc/gdm3/Xsession` 的 X11 路径 |
| 改 session 的 `Exec` 加 `env -u VAR` | **`gdm-wayland-session` 自己解析 `env` 前缀，不认 `-u`**（只处理 `NAME=VALUE`），变量原样留着 |
| 变量是 `gnome-session` 设的 | 源码树里 **grep 不到任何 `GTK_IM_MODULE` / `CLUTTER_IM_MODULE`**。它只在 `main.c:692-710` 设 `QT_IM_MODULE` 和 `XMODIFIERS`（条件是 `g_find_program_in_path("ibus-daemon")`），而且这是**上游行为**，Ubuntu 没改 |
| 变量来自 `/etc/environment` 或 PAM | `~/.pam_environment`、`/etc/security/pam_env.conf`、`/usr/lib/environment.d/`（`99-environment.conf` 只是 `/etc/environment` 的软链）全部干净 |

另有两条无效但值得记住的观察：

- `/proc/PID/environ` 只反映 **exec 时的环境**。`setenv()` 之后再读仍是旧内容 ——
  所以"某个进程环境里有这个变量"绝不能推出"这个变量是它设的"。
- `systemctl --user unset-environment GTK_IM_MODULE` **删不掉**从会话继承来的键
  （`set-environment GTK_IM_MODULE=` 空值可以覆盖，`unset` 不行）。这解释了为什么
  热修里"压空串"有效、"删除"无效。

## 三、真正的来源

`gdm-wayland-session`（ELF，GNOME 46 把会话脚本改成了 C）在 exec `gnome-session`
之前，会把它从 GDM fetch 到的环境 `setenv` 到子进程上（字符串里有
`could not fetch environment: %s` 和 `/org/gnome/DisplayManager/Manager`）。
那一份里就带着三个 `*_IM_MODULE=ibus`。它自己的 `/proc/PID/environ` 是干净的，
子进程 `gnome-session-binary` 是脏的 —— 这就是定位它的决定性对比。

## 四、修法：只改 Exec 一行

```ini
Exec=env GTK_IM_MODULE= QT_IM_MODULE= CLUTTER_IM_MODULE= GNOME_SHELL_SESSION_MODE=ubuntu /usr/bin/gnome-session --session=ubuntu
```

三处要点：

1. **必须是 `NAME=` 空值，不能是 `-u NAME`** —— 前者能被 `gdm-wayland-session` 的
   `env` 前缀解析成 `setenv(NAME, "")`，后者被直接忽略。
2. **空值不是"没设"但效果一样**：GTK 读到空串会回落到内建 Wayland IM
   （`zwp_text_input_v3`），键盘照弹；只有一条 `No IM module matching GTK_IM_MODULE=`
   的无害警告。
3. 三个文件都要改：`/usr/share/wayland-sessions/ubuntu.desktop`、
   `ubuntu-wayland.desktop`、`/usr/share/xsessions/ubuntu.desktop`（X11 分支同样走
   这个 `Exec`）。用 `dpkg-divert --no-rename --add` 挡住 `apt upgrade ubuntu-session`。

`QT_IM_MODULE` 会在稍后被 `gnome-session` 的 `main.c` 重新设成 `ibus`（上游给 Qt
应用的行为），不必管它；`XMODIFIERS=@im=ibus` 保留给 XWayland 走 XIM。

## 五、三层验证（缺一层就是假阳性）

修后实测（每次 `systemctl restart gdm` 重新登录后取，不是热修现场）：

| 层 | 命令 | 结果 |
|---|---|---|
| 环境 | `systemctl --user show-environment \| grep IM_MODULE` | `GTK_IM_MODULE=`（空）、`CLUTTER_IM_MODULE=`（空）、`QT_IM_MODULE=ibus` |
| 进程 | `gnome-shell` 的 `/proc/PID/environ` | 同上 |
| 行为 | 开 `gnome-terminal` → uinput 触摸点输入区 | **键盘上滑**（截图确认，全键盘可见） |

上一轮之所以"验过了"却掉了：当时测的是 `env -u` 手起的窗口，只覆盖了第三层。
**只在行为层验证，等于没验证持久化。**

## 六、落盘

- `dist/pkg/aux/dby-extras.sh`（`6de7bc5a`）：GNOME 分支新增"会话 Exec"一段
  （含 `dpkg-divert --no-rename`、幂等 sed）；`~/.xinputrc` / `/etc/skel/.xinputrc`
  写 `run_im none`（不再写 `run_im ibus`）
- 三个 session `.desktop` 就地改 + divert（设备已生效）
- 无效的 `/etc/X11/Xsession.d/99zz-dby-no-im-module` 已从设备和 `dist/pkg/layer/` 一起删除
  —— **不要留一个永远不会执行的机制在系统里**，下一个人会以为它是修法

## 七、遗留

- XWayland 应用（WPS 之类）的中文输入还没验。`XMODIFIERS` 在，但 ibus 的 XIM 服务
  是 `ibus-daemon --xim` 才提供，GNOME 的 unit 起的是 `--panel disable` 不带 `--xim`。
- `dby-selfcheck` 应该加一条：`grep -q '^Exec=env GTK_IM_MODULE= '` 三个 desktop 文件，
  缺了就报 —— 否则 `apt upgrade ubuntu-session` 之后（divert 被误删时）会静默退化。
