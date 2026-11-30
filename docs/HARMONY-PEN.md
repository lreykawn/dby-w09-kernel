# HarmonyOS stylus stack — what it is, and what we could actually use

State as of 2026-11-23. Written after taking the vendor image apart to answer one
question: *the M-Pencil works well on HarmonyOS and feels laggy on our kernel —
is there something over there we can port?*

Short answer: **not the algorithms.** One thing was worth having, and it was not
the part anyone expected.

---

## 1. Reading the vendor image without leaving Linux

`dist/dby-chroot.sh` is the wrong direction — it chroots *into* Linux from
HarmonyOS. Nothing needs to boot for this: `system`, `vendor`, `odm` and
`hw_product` live inside `super`, a 7.2 GiB dynamic partition, and every one of
them is **plain erofs, unencrypted**. Our kernel mounts erofs. So:

```sh
dd if=/dev/disk/by-partlabel/super bs=4096 skip=1 count=32 of=super_lp.bin
python3 tools/lp-dump.py super_lp.bin                # prints offsets
modprobe loop max_loop=16                            # /dev/loop* did not exist
losetup -f --show -r -o <offset> --sizelimit <size> /dev/disk/by-partlabel/super
mount -o ro /dev/loopN /mnt
```

Measured layout (bytes):

| partition | offset | size |
|:--|--:|--:|
| `system` | 2097152 | 3581935616 |
| `hw_product` | 3584032768 | 2407530496 |
| `cust` | 5991563264 | 92274688 |
| `vendor` | 6083837952 | 962592768 |
| `odm` | 7046430720 | 645922816 |

`preload` (1.4 G), `version` (576 M), `preas`, `patch` are erofs on their own
partitions — mount directly.

Two traps in the LP metadata parser, both cost time:

- `LpMetadataTableDescriptor.offset` is relative to the **end of the header**,
  not the start of it.
- `extent` entries are **24** bytes, not 20.

---

## 2. The stack itself

```
vendor/bin/aptouch_daemon            81 KiB, 2018 vintage — a *loader*
        │  reads thp_project_id_match_rules.xml, dlopen()s the real thing
        ├─ vendor/lib64/libthp_v3.so        1.8 MiB  THP v3, user-space touch host processing
        ├─ vendor/lib64/libthp.so           970 KiB  tp_filter_* family
        ├─ vendor/lib64/libthpinterface.so
        └─ odm/etc/firmware/ts/
             ├─ libtsa_v1.so              1.1 MiB  the actual signal algorithms
             ├─ libtsaprmt_v1.so           56 KiB  per-project parameter tables
             └─ W259*_caplimit_default.csv         panel capacitance limits

hw_product/app/
    HwBluetoothPencilManager.apk             pen manager (holds libthp_v3.so)
    HwStylusFeature/{PenKitRecg,base}..apk   pen kit recognition
    HiNote.apk / HiNoteHm                    Huawei Notes, 40 MiB
```

### The architectural difference that kills porting

| | HarmonyOS | us |
|:--|:--|:--|
| driver | `huawei_touch` — emits **raw capacitive frames** | `novatek-n9z` — emits **finished coordinates** |
| algorithms | user space: THP (`libthp_v3`) → TSA (`libtsa`) | in-kernel, `novatek-n9z-afe.c` |
| input device | `/dev/input_mt_wrapper` | evdev directly |

Everything valuable in `libtsa_v1.so` operates on raw frames: the whole
`StylusAFT` palm-rejection family (`EarlyPalmJudge`, `EdgePalmJudge1/2/3`,
`FanAreaJudge`, `CurrentDomainJudge1/2/3`, `withdrawFlag`, `suppressNum`,
`ellipseRate`), the IIR filter chain (`Alg/Filter/IIRFilter/AIIR_Filter.c`),
baseline state machine (`Alg/Baseline/BaselineStateMachine.c`), and both
pressure curves (`Using Note-Scenario PressCurve!` /
`Using Paint-Scenario PressCurve!`).

We cannot supply raw frames — our driver collapses them into coordinates before
anything in user space sees them. And we cannot rebuild the vendor driver
either: `huawei_touch`, `ts_aft` and `novatek` are **absent from the vendor
kernel source tree** (grep over the whole of `hw-sm8250-kernel` returns nothing).
They ship as prebuilt modules.

The parameter tables *are* readable — four project blocks, fixed 4840 bytes
each, at `.rodata` offsets `0x2b40`, `0x2d40`, `0x5b28`, `0x65f8`:

```
W2599Z1100  W2599Z1300  W2599Z2700  W259AX1100
```

Header is `char name[16]` + `"IK 2"` (IC family) + a run of u16 thresholds
(3000, 10000, 2000, 1000, 220, 300, 600 …). Full feature bitmap for our panel
is `0x78` in `thp_project_id_match_rules.xml`:

| bit | meaning |
|--:|:--|
| 3 | Bluetooth pen, hpp3.x |
| 4 | IC firmware upgrade |
| 5 | fingerprint anti-counterfeit |
| 6 | multi-frequency interference hopping |

But our driver reads **none** of these keys. Feeding them in would not improve
touch, it would break it. They are documented here so nobody digs them out
twice, not because they are usable.

### The one thing that *is* the same

`libthp_v3.so` contains the literal string `the hidraw node detected.` and a
`BluetoothPen::ReadData(char*, int)` / `BluetoothPen::HandleData(char*, int)`
pair. **Huawei reads the pen's BLE reports from `/dev/hidraw` too.** The only
difference is device lookup: they match a VID/PID whitelist (16-byte entries,
two u16 each) in `GetBluetoothNode`; we match on `HID_NAME`.

That vindicates the approach in `pen/matepad-pen.py`: read the hidraw node, not
a hardcoded HCI handle.

### And the uncomfortable part

**HarmonyOS pen pressure also comes over BLE, and it is also ~5.4 Hz.**
Re-measured from a 371-row trace (median inter-packet interval 184.3 ms). There
is no hidden high-rate pressure source. Its advantage is coordinate handling,
not pressure.

---

## 3. The bug this trip actually found

Chasing the stack turned up something unrelated and much more important.

`matepad-pen.py`'s main loop was running at **6.2 Hz**. Instrumented:

```
[loop] 6.2 Hz  sel=8.23ms handle=0.01ms hid=0.00ms amp=0.08ms flush=0.03ms
```

Every measured segment summed to 8.35 ms, yet a loop took 161 ms. The cost was
*before* `select`: `--eraser` called `open_shortcuts()` every iteration, and
`find_device()` walks every `/dev/input/event*`, open + ioctl per node, looking
for `"M-Pencil shortcuts"` — a node that never appears. 110 ms per loop,
forever.

No amount of smoothing or threshold tuning could have fixed this. The loop
turned six times a second; a pen-down took up to 161 ms to be noticed.

Three fixes:

| change | before | after |
|:--|:--|:--|
| `open_shortcuts()` retry | every loop | 3 s backoff |
| `select` timeout | `0.02 if self.pen else 0.2` | fixed `0.008` |
| amp sampling guard | `if self.amp.ok and self.pen:` | dropped `and self.pen` |

The second and third matter most. A pen that comes down **without hovering
first** leaves `self.pen == False`, so the old code took the 0.2 s timeout *and*
never read the panel amplitude — it just waited for the next BLE packet. That is
the "half-beat late" feel.

Result: **6.2 Hz → 300 Hz**, `sel=3.04ms`, 8.66 % CPU while writing, 0 % idle.

`contact-hold` went 3 → 8 frames. At 6 Hz, 3 frames was 500 ms and hid the
problem; at 125 Hz it is 24 ms and lift-off jitter severs strokes.

---

## 4. Things that were measured and are now closed

- **Panel amplitude does not carry pressure.** `pen_amp0/1` vs BLE pressure over
  371 samples: **Pearson r = 0.047** (an earlier 0.097 was noise). Samples like
  `(pressure 1217, amp 1800)` next to `(904, 2295)` are fully out of order. The
  panel's stylus signal is threshold-style present/absent — it saturates the
  moment the tip touches glass. It can say *contact*, never *how hard*.

  It is still worth using, because it is 130 Hz and the BLE packet is 5.4 Hz.
  Contact is decided by amplitude; pressure only sets stroke weight.

- **The `fe42` service must not be subscribed.** Subscribing it (or writing
  `2d06010101` to `fe41`) flips the pen into Huawei's private protocol
  immediately: `0x1812` never appears, no hidraw node is ever created, dead end.
  Upstream's claim that the pen drops the link after 8 s without `fe42` does not
  hold for this pen.

- **BlueZ 5.72 has no removal blacklist.** An earlier note in this project
  claimed pairing failed because BlueZ keeps a list of removed devices. That was
  wrong — reading `adapter.c` shows `remove_temporary_devices()`: `StopDiscovery`
  deletes temp devices. So "scan off, then pair" always yields
  `Device not available`. The correct order inside one session is
  `InterfacesAdded` → stop scan → **wait 1.5 s** → `Pair()`.

- **HOG builds duplicate devices.** `M-Pencil Mouse` (libinput treats as pointer)
  and `M-Pencil Keyboard` compete with the synthetic tablet for the same reports:
  jumping cursor, ghost keys. `pen/79-matepad-pen-hog.rules` sets
  `LIBINPUT_IGNORE_DEVICE=1` on both.

---

## 5. Open, in priority order

1. **Fingertip position accuracy.** The driver never reads
   `novatek,x-calibration` / `novatek,y-calibration`, so `ncal_x == 0` and
   coordinates fall back to an even 32-node grid stretched over 1600 px. The
   sensor edge and the display edge do not coincide; the code has supported
   piecewise-linear calibration all along, nobody has supplied the table.
   Needs a measured point set (tap known targets, record raw node centroids).
2. **`resolution` is 0 on both touch devices** (`INPUT_PROP_DIRECT` is set,
   which is why libinput still accepts them). Palm detection that relies on touch
   diameter in millimetres is working blind.
3. **`pen_amp_min` and `threshold` are still hand-picked.** 400 and 1024.
   `threshold` in particular gates the centroid: only nodes above it contribute,
   so a light touch collapses the weighted window to one or two nodes and the
   coordinate snaps to the nearest node centre.
4. Stylus tap still feels less precise than fingertip. The panel device reports
   `BTN_TOOL_PEN` and coordinates only; contact comes from the synthetic device.
   Two devices describing one tool is inherently racy.
