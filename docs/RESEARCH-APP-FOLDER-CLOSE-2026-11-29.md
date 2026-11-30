# 应用文件夹弹窗「点框外关不掉」根因与修复（2026-11-29）

## 现象

应用网格里打开「工具」文件夹（3×3 图标，外面一圈深色遮罩），触摸或鼠标点大框外的
空白区域都不关闭；只有点 dock 图标启动应用（连带 overview 一起退）才行。
用户先澄清过：说的是**大框外面的空白**，不是框内图标之间的空隙。

## 排除过程

1. 注入真实触摸（`tools/touchdev.py`）和绝对坐标鼠标（`tools/absclick.py`）分别点框外，
   录屏确认弹窗都还在 —— 不是触摸路径独有，鼠标也一样。
2. 屏幕坐标换算：触摸脚本用面板 1600×2560，鼠标脚本用 10000×10000 归一化；
   两者都对准了框外左侧空白（截图 `f0/f1/n3.png`）。
3. 从 `libshell-14.so` 的 gresource 里提取设备实际运行的 `appDisplay.js`（3243 行），
   与 GNOME 46.0 上游对比：只有键盘焦点相关的 Ubuntu 补丁差异，**点击关闭那段代码一致**。
4. 上游 `AppFolderDialog` 本来就有点击关闭：`clickAction` 在 `clicked` 时取
   `global.stage.get_actor_at_pos()`，判断 `actor === this` 则 `popdown()`。
5. Yaru CSS 确认 `.app-folder-dialog` 是 720×720 居中，容器尺寸不受影响。

## 根因

这是 GNOME Shell 46 的**上游已知 bug**：GNOME #7541 / Ubuntu LP #2065161
「On the second opening, app folder will not close on click outside」。
上游 MR !3713 的说明：*the container of the dialog changes sizes after a refresh*，
导致点击落在 dialog 的 container 上而不是 dialog 本身，`actor === this` 失败。
修复直到 GNOME 49 才合入主线，Ubuntu 24.04 的 46.0 没有。

但在这台设备上实测，**上游描述的层次比实际更浅**：连 `ClickAction.clicked`
都没触发（埋在回调里的 `logError` 一行都不打），所以第一轮照抄上游的做法无效，
真正要换的是事件入口而不是判据。

## 第一轮（无效）：照抄上游一行补丁

上游 MR !3713（commit 5de29efb，GNOME 49 才合入）改的是这一行：

```diff
-            if (actor === this)
+            if (!this._viewBox.contains(actor))
                 this.popdown();
```

Ubuntu 上 JS 编译进 `/usr/lib/gnome-shell/libshell-14.so` 的
`.gresource.shell_js_resources` 段，不能直接编辑。当时做法：`gresource extract`
全部 157 个资源 → 改那一行 → `glib-compile-resources` 重打包 →
`objcopy --update-section` 写回。

**这条路有两个坑，都踩了：**

1. `objcopy` 让段变成 0x2791e8→0x2791f7（+15 B），PT_LOAD 覆盖被破坏，段尾资源
   （`ibusCandidatePopup.js` 等）运行时读不到，Shell 启动即崩、会话 failed、
   systemd 熔断到 restart counter 3。`glib-compile-resources` 也不可能做到
   bit-identical（实测差 1 字节），所以**重打包这条路整个放弃**。
2. 就算打上了，**问题没解决**。设备上实测：`_viewBox` 与它的 `child`
   容器在 refresh 之后 allocation 不一致，`_viewBox.contains(actor)` 对视觉上
   明明在框外的点依然返回「在框内」，弹窗照样关不掉。

结论：上游那行补丁解决的场景和这里不是同一个。这个 46.0 build 上，
`Clutter.ClickAction` 的 `clicked` 本身就在某些情况下压根不触发 —— 用
`logError` 埋在 `clicked` 回调里，点框外时一行日志都没有，而换成
`captured-event` 立刻有。所以问题不在判据，在**事件根本没到 ClickAction**。

## 最终修复：捕获阶段 + 屏幕几何

丢掉 `Clutter.ClickAction`，直接在弹窗自己身上挂 `captured-event`，
拿 `_viewBox` 的**变换后矩形**（真实屏幕几何，不是 actor 树）判内外：

```diff
-        const clickAction = new Clutter.ClickAction();
-        clickAction.connect('clicked', () => {
-            const [x, y] = clickAction.get_coords();
-            const actor =
-                global.stage.get_actor_at_pos(Clutter.PickMode.ALL, x, y);
+        this.connect('captured-event', (actor, event) => {
+            const type = event.type();
+            if (type !== Clutter.EventType.BUTTON_PRESS &&
+                type !== Clutter.EventType.TOUCH_BEGIN)
+                return Clutter.EVENT_PROPAGATE;
 
-            if (actor === this)
+            const [x, y] = event.get_coords();
+            const extents = this._viewBox.get_transformed_extents();
+            if (!extents.contains_point(new Graphene.Point({x, y})))
                 this.popdown();
+
+            return Clutter.EVENT_PROPAGATE;
         });
-        this.add_action(clickAction);
```

三个要点：

- **捕获阶段先于图标按钮拿到事件** —— 不管 pick 命中了谁，框外的点一定经过这里，
  不依赖 `get_actor_at_pos` 的返回值。
- **永远返回 EVENT_PROPAGATE** —— 框内的点原样往下传，3×3 里的应用照常启动
  （触摸也正常，实测点「日志」能起来）。
- **`get_transformed_extents()` 不受容器尺寸漂移影响** —— 拿的是屏幕坐标矩形。

## 部署方式：段内等长替换

不能 `objcopy`，不能重打包。做法是把段整段 `dd` 出来，在段里找到那段 JS，
用新代码 + 空格填充覆盖成**完全相同的字节数**（旧块 370 B，新代码 338 B，
补 32 个空格），再 `dd conv=notrunc` 写回原偏移。

- 文件大小、段偏移/大小、其余 156 个资源全部逐字节不变；
- 脚本自校验：写完只在锚点区间内允许有字节差异，越界即拒绝写入；
- 幂等：已打过（任何变量命名）就报 `RESULT=patched` 直接退出。

可复现脚本：`userspace/gnome-shell-folder-close/apply.sh`
（`--check` / `--restart` / `--revert`）。源码级补丁在
`appDisplay-captured-event.patch`（给以后从源码重编 shell 用）。

## 状态

- 设备补丁库 md5 `72bc0ebe…`（由原库 `597c7b82…` 一次替换得到，可复现），
  原库备份 `/opt/shellpatch/backup/libshell-14.so.orig`。
- **需要重启 Shell 会话才加载新 `.so`**（`apply.sh --restart` 会 stop/start gdm）。
- 验收（已用 uinput 鼠标做过一轮）：开「工具」文件夹 → 点大框外空白 → 弹窗关闭、
  回到应用网格 → 再开文件夹、点框内「日志」→ 应用正常启动。触摸由用户确认。
- `apt upgrade gnome-shell` 会覆盖这个 `.so`，重跑 `apply.sh --restart` 即可。

