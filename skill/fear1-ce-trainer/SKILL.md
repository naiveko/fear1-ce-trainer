---
name: fear1-ce-trainer
description: F.E.A.R. 1（Platinum Collection：本体 v1.08、撤离点 FEARXP、珀尔修斯的指令 FEARXP2）的 Cheat Engine 7.6 修改器维护知识库：三款 exe 的固定静态基址、CPlayerStats / 慢动作 / 手电电量 / 弹药池 / 持有标志数组偏移、控制台命令、CE 内加载与验证模板、已知坑。当需要修改、扩展、排查 F.E.A.R. 1 三款游戏的 .CT 修改表，或新增修改项、重新定位地址时使用。
---

# F.E.A.R. 1 Cheat Engine 修改器（三款 exe）

本 skill 是 `fear1-ce-trainer` 仓库的附带文档，面向**二次开发 / 加新功能**（重找地址、改表、CE 内验证）。

仓库已有三张成品表：

| 文件 | 进程 | 说明 |
|---|---|---|
| `cheat-table/FEAR_v108_Trainer.CT` | `FEAR.exe`（本体 v1.08） | 29 条记录 |
| `cheat-table/FEARXP_Trainer.CT` | `FEARXP.exe`（撤离点） | 38 条记录 |
| `cheat-table/FEARXP2_Trainer.CT` | `FEARXP2.exe`（珀尔修斯的指令） | 41 条记录 |

配套说明：`cheat-table/使用说明.md`、`cheat-table/资料片修改器使用说明.md`；完整定位记录：`docs/资料片对比记录.md`。

## 0. 三款游戏的基本事实

| | 本体 | 撤离点 XP | 珀尔修斯 XP2 |
|---|---|---|---|
| exe（Platinum Collection 根目录下） | `FEAR.exe` | `FEARXP\FEARXP.exe` | `FEARXP2\FEARXP2.exe` |
| 窗口标题 | `F.E.A.R.` | `F.E.A.R. XP` | `F.E.A.R. Perseus Mandate` |
| 桌面分辨率 | 1920×1080（按用户配置） | 启动后被切到 640×480 | 启动后被切到 640×480 |

- 三款都是 **32 位**；主模块 `Gam*.tmp` 基址**恒为 0x10000000**，但文件名每次启动随机（实测过 GamA30D.tmp / GamB17C.tmp / Gam6FE2.tmp）。模块数据区（0x101xxxxx / 0x102xxxxx）跨重启是**固定绝对地址**，直接写进 `.CT` 的 `<Address>` 即可，不能用「模块名 + RVA」写法。
- 堆对象（弹药池、持有数组、CHUDSlowMo 对象等）每次启动地址都变 → 一律用「静态指针槽 + 偏移」。
- 三款**单实例互斥**：同一时刻只能跑一个。自动化前先 `Stop-Process -Name FEAR` / `FEARXP` / `FEARXP2`。
- XP2 进关卡后还会额外加载第二个随机基址的 `Gam*.tmp`（如 0x03D00000）——**不要**拿它当锚点，表里的地址都在第一个 `Gam*.tmp` 里。
- 资料片是 SecuROM 零售版（PE 有 `.securom` 节），本体是 GOG 无保护 v1.08。

## 1. 核心静态地址速查（完整表见 references/addresses.md）

| 数据 | 本体 FEAR.exe | 撤离点 FEARXP.exe | 珀尔修斯 FEARXP2.exe |
|---|---|---|---|
| CPlayerStats | 0x101AAB08（静态槽 0x101ACF28 → 它，用 `[0x101ACF28]+offset`） | 0x102110F0（静态对象本体，直接绝对地址） | 0x10232480 |
| +0x04 当前 HP（int） | 0x101AAB0C | 0x102110F4 | 0x10232484 |
| +0x08 当前护甲 | 0x101AAB10 | 0x102110F8 | 0x10232488 |
| +0x0C 最大 HP | 0x101AAB14 | 0x102110FC | 0x1023248C |
| +0x10 最大护甲 | 0x101AAB18 | 0x10211100 | 0x10232490 |
| +0x18 弹药池指针槽 | 0x101AAB20 | 0x10211108 | 0x10232498 |
| +0x1C 持有标志数组指针槽（长度） | 0x101AAB24（19 字节） | 0x1021110C（22 字节） | 0x1023249C（25 字节） |
| +0x24 已持有计数（只读参考） | 0x101AAB2C | 0x10211114 | 0x102324A4 |
| CHUDSlowMo 槽（`+0x4B0` 当前 MP float） | 0x101ABDB4 | 0x102123AC | 0x10233794 |
| 最大 MP 静态 float | 0x101AB074（默认 30） | 0x1021165C（默认 10） | 0x102329F4（默认 10） |
| CPlayer 静态对象（vtable） | 0x101AACF8（0x1017DC34） | 0x102112E0（0x101E0F44） | 0x10232678（0x101FFA4C） |
| CPlayer+0x388 手电电量 double（上限） | 0x101AB080（20.0） | 0x10211668（20.0） | 0x10232A00（**30.0**） |
| CPlayer+0x390 上限 float / +0x394 回充速率 float | 0x101AB088 / 0x101AB08C | 0x10211670 / 0x10211674 | 0x10232A08 / 0x10232A0C |

（慢动作对象内还有一份最大 MP 副本 `[槽]+0x4AC`；改最大 MP 以静态 float 为准——资料片新开局时该副本可能读到 0。）

## 2. 常见任务

### 改表 / 加新修改项
1. **定位**：Medium 权限的 Python 直接 `OpenProcess / ReadProcessMemory / WriteProcessMemory` 读写自己启动的游戏进程即可，不需要 UAC。写个小脚本在游戏里改一个值观察内存/画面变化，再找静态槽。
2. **跨重启确认**：杀掉进程重开，确认地址仍有效（堆地址每次变，所以对象字段要走指针槽）。
3. **写进 .CT**（XML 直接改，或 CE 里改完保存）：
   - 绝对地址：`<Address>102110F4</Address>`，不加 Offsets。
   - 指针槽 + 偏移：`<Address>101ACF28</Address><Offsets><Offset>4</Offset></Offsets>` 即 `[0x101ACF28]+4`（XML 里 Offset 是十六进制文本；CE Lua 的 `CurrentAddress` 会显示解析后的地址）。
   - 类型：int → `4 Bytes`；float → `Float`；double → `Double`；字节数组 → `Array of byte` + `<ByteLength>N</ByteLength>`；脚本 → `Auto Assembler Script`。
4. **在 CE 内验证**（见 §4 与 references/ce_lua_automation.md）。

### 类型与语义（已踩过的坑）
- **手电筒电量是 double**（游戏每帧 `fst qword [esi+0x388]` 写回），按 float 扫全落空。.CT 用 `Double`，Lua 用 `readDouble / writeDouble`。开灯 -1.0/秒、关灯 +5.0/秒回充、耗尽调 0x1004cc50 熄灯 → 填上限并冻结 = 不耗电。
- **武器/投掷物持有** = `CPlayerStats+0x1C` 指向的字节数组，每字节 1=持有，全写 01 = 解锁全部（双向验证：清零 → HUD 左上列表消失、滚轮失效）。弹药池里那 9 个置 1 的位**不是**持有标志。
- **弹药池**每项 = 弹夹 + 备弹总量（HUD 显示 clip/reserve）。写后 HUD 不立即刷新，切枪/开一枪才刷新；有容量钳制（写大值会被压回）。
- **`Array of byte` 记录**：`rec.Value` 是空格分隔十六进制串（如 `"1 1 0 0 ..."`，无前导 0）；`rec.Value = '0 0 ...'` 后 `rec.Active = true` 写入生效；但 **`Active=false` 不会回滚原字节**（CE 实测），恢复要自己 `writeBytes`。
- 本体存档里 `CPlayerStats+0x24` 计数 = 19；XP 新开局 = 1；XP2 新开局 = 3。

### 定位技巧（详见 references/locating_notes.md）
- 目标对象在堆上、但某条指令用寄存器指向它：搜唯一 AoB → `VirtualAllocEx` 分配 cave 写 `mov [VAR], esi; 原 6 字节; jmp 回` → 游戏内触发该指令一次（按键/事件）→ 读回 VAR 得到对象指针 → 写回原字节并 `VirtualFreeEx`。抓到后拿对象里已知的相邻字段交叉验证（如 `ESI+0x37C` 必须等于已知最大 MP 静态地址）。
- 静态槽在菜单阶段可能为空：要在关卡里读。

### 资料片控制台（备用）
按 `T` 出 `SAY:` 框（游戏暂停）。**XP 按 T 会把字母 t 打进输入框**，发命令前先退格 6 次。
- `guns` 发全武器+弹药；`ammo` 只补已持有；`gear` +最大 HP 5 / +最大 MP 0.25；`tears` 置永久无限弹药标志（别和修改器混测，重启才清）；`gimmegun <名>` 替换手持武器。
- `health` / `armor` / `kfa` 无效。
- 两资料片的 `gimmegun` 映射与弹药池索引见 references/addresses.md。

## 3. 按键 / 自动化坑

- **中文输入法会劫持游戏的字母键**（按 X 开手电弹出候选框）：对游戏窗口 `PostMessage(hwnd, 0x50 WM_INPUTLANGCHANGEREQUEST, 0, LoadKeyboardLayoutW('00000409', 1))` 后按键正常。
- 老游戏进入后会把桌面分辨率切到 640×480，`ImageGrab` 抓图尺寸与点击坐标随之变化。
- 三款窗口标题不同（见 §0），`FindWindowW` 要分别传。
- 进关卡流程实测：XP：启动 → 等 ~15s → Enter → 主菜单 Single player → New game → Moderate → 等 ~25s → Enter → 等 ~15s 出 HUD。XP2 有 ~90s 过场动画不能跳。

## 4. CE 7.6 内验证

- 自动化用 autorun 脚本：放 `<CE目录>\autorun\zz_<unique>.lua` → 启动**全新** CE 进程（需管理员：`Start-Process <CE.exe> -Verb RunAs`，别加 `-Wait`）→ `createTimer` 状态机 + `xpcall` 写日志 → 轮询日志里的 `TEST_DONE` → 结束用提权 `taskkill` 杀 CE → 删 autorun 脚本。
- 已有旧 CE 进程时先结束（新进程可能只把命令转给旧实例，新 autorun 不执行）；换别的表/别的游戏验证不必重启 CE（`openProcess` 切换即可，`loadTable` 重新加载表），要重启只是为了触发 autorun。
- 模板与完整示例见 `references/ce_lua_automation.md`（按本仓库三张表的地址改好，直接改用）。
- 已验证结论（2026-12-20，CE 7.6 管理员）：
  - 三张表加载后记录全部解析正常；「当前 HP」冻结 → 外部写 77 被写回原值（135 / 100 / 100），解冻后写 77 保持。
  - 本体手电筒 Double 冻结：外部写 3.0 → 回读 20.0。
  - 两资料片「一键」AA 脚本启用成功：持有数组全 01（22 / 25 字节），弹药池按上限写满；取消勾选 Active=false。

## 5. 未解 / 待办

- **锁弹夹（不用换弹夹）**：clip 所在对象是堆地址（XP 的 vtable 0x101D05E4，+0xC=clip；HUD 读它），静态指针链未打通；三张表都没有这一项。
- 池内未归属索引：XP 35/40/42/43，XP2 46/51/53/54（值 5/500/500/1000，两资料片同形）。
- 本体 v1.08 两个 100 发槽（+0x10 / +0x60）哪个是 10/90、哪个是 50/50 未区分。

## 参考文件

- `references/addresses.md` —— 三款完整地址表、弹药池索引对照、各 .CT 记录结构
- `references/ce_lua_automation.md` —— CE 7.6 Lua 验证模板（含状态机、冻结测试、一键脚本验证）
- `references/locating_notes.md` —— 定位过程与实测记录（AoB / 代码洞抓寄存器 / 控制台 / gimmegun 映射）