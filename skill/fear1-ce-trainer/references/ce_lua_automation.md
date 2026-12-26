# CE 7.6 autorun Lua：加载 + 冻结 + 一键脚本验证模板

CE 自带 API 文档：`<CE目录>\celua.txt`（`MemoryRecord Class`、`Addresslist Class`、`createTimer`、`openProcess`、`loadTable/saveTable`、`readBytes`）。
以下写法均在 CE 7.6 实测可用（F.E.A.R. 三张表验证时用的就是这套）。

## 0. 流程

1. 把脚本放进 `<CE目录>\autorun\zz_<unique>.lua`（例如 `C:\Program Files (x86)\PORTABLE\Cheat Engine\autorun\zz_fearvalidate.lua`）。**autorun 只在 CE 启动时执行一次**。
2. 启动**全新** CE 进程：`Start-Process '<CE目录>\cheatengine-x86_64-SSE4-AVX2.exe' -Verb RunAs`（管理员；**不要加 `-Wait`**）。若已有 CE 在跑，先 `Start-Process cmd.exe -Verb RunAs -ArgumentList '/c taskkill /F /IM cheatengine-x86_64-SSE4-AVX2.exe' -WindowStyle Hidden`。
3. 脚本用 `createTimer` + 状态机 + `xpcall` 把日志写到文件；外层 PowerShell 轮询日志里的 `TEST_DONE`（`createTimer` 在后台会跑得比设定间隔慢，`500ms` 的 timer 实测常常要 60~100 秒才跑完几十个 tick）。
4. 结束：提权 taskkill 杀 CE；**删掉 autorun 脚本**；把验证中被改过的内存复原。

> 换表/换游戏验证时 CE 不必重启（`openProcess` + `loadTable` 即可），这里反复启停只是为了触发 autorun。

## 1. 完整示例（目标：FEARXP2.exe + FEARXP2_Trainer.CT）

```lua
-- 放到 <CE目录>\autorun\zz_fearvalidate.lua，用完删除
local LOG = [[C:\temp\ce_validate_xp2.log]]
local OUT = [[C:\repo\cheat-table\FEARXP2_Trainer.CT]]
local PROC = 'FEARXP2.exe'
local HPADDR = 0x10232484          -- XP: 0x102110F4; 本体: 0x101AAB0C（指针链解析后）

local function log(s)
  local f = io.open(LOG, 'a'); if f then f:write(tostring(s) .. '\n'); f:close() end
end

local state, tick, al = 0, 0, nil
local timer
timer = createTimer(500)
timer.OnTimer = function(t)
  tick = tick + 1
  if state == 0 and tick >= 10 then
    state, tick = 1, 0
    local ok, err = xpcall(function()
      log('openProcess=' .. tostring(openProcess(PROC)) .. ' pid=' .. tostring(getOpenedProcessID()))
      loadTable(OUT, false)                       -- 2 参数！第 3 个参数只给 stream 用
      al = getAddressList()
      log('COUNT ' .. tostring(al.Count))
      for i = 0, al.Count - 1 do
        local r = al.getMemoryRecord(i)
        local ca = tonumber(r.CurrentAddress) or 0
        log(string.format('%02d|%s|type=%s|addr=%s|ca=0x%X|val=%s',
            i, tostring(r.Description), tostring(r.Type), tostring(r.Address), ca, tostring(r.Value)))
      end
      log('mem HP=' .. tostring(readInteger(HPADDR)) .. ' battD=' .. tostring(readDouble(0x10232A00)))
    end, debug.traceback)
    log('ST0 ok=' .. tostring(ok) .. ' ' .. tostring(err))
  elseif state == 1 and tick >= 10 then
    state, tick = 2, 0
    local ok, err = xpcall(function()
      local rec = al.getMemoryRecordByDescription('当前 HP')
      rec.Active = true                            -- 激活 = 开始冻结写回
      log('hpRec.Active=' .. tostring(rec.Active) .. ' val=' .. tostring(rec.Value))
    end, debug.traceback)
    log('ST1 ok=' .. tostring(ok) .. ' ' .. tostring(err))
  elseif state == 2 and tick >= 12 then
    state, tick = 3, 0
    local ok, err = xpcall(function()
      writeInteger(HPADDR, 77)
      log('sabotage HP->77 read=' .. tostring(readInteger(HPADDR)))
    end, debug.traceback)
    log('ST2 ok=' .. tostring(ok) .. ' ' .. tostring(err))
  elseif state == 3 and tick >= 12 then
    state, tick = 4, 0
    local ok, err = xpcall(function()
      local rec = al.getMemoryRecordByDescription('当前 HP')
      log('after freeze wait: mem=' .. tostring(readInteger(HPADDR)) .. ' rec.Value=' .. tostring(rec.Value))
      rec.Active = false
      writeInteger(HPADDR, 77)
      log('unfrozen sabotage HR->77 read=' .. tostring(readInteger(HPADDR)))
    end, debug.traceback)
    log('ST3 ok=' .. tostring(ok) .. ' ' .. tostring(err))
  elseif state == 4 and tick >= 12 then
    state, tick = 5, 0
    local ok, err = xpcall(function()
      log('after unfreeze wait mem=' .. tostring(readInteger(HPADDR)))
      writeInteger(HPADDR, 100)                    -- 恢复原值
      local mainRec = al.getMemoryRecordByDescription('一键：解锁全部武器+投掷物，并把全部弹药/投掷物写满')
      mainRec.OnActivationFailure = function(rec, reason, text)
        log('FAIL ' .. tostring(reason) .. ' ' .. tostring(text)); return false
      end
      mainRec.Active = true
      log('oneclick Active=' .. tostring(mainRec.Active))
    end, debug.traceback)
    log('ST4 ok=' .. tostring(ok) .. ' ' .. tostring(err))
  elseif state == 5 and tick >= 14 then
    state, tick = 6, 0
    local ok, err = xpcall(function()
      local mainRec = al.getMemoryRecordByDescription('一键：解锁全部武器+投掷物，并把全部弹药/投掷物写满')
      log('oneclick after wait Active=' .. tostring(mainRec.Active))
      local owned = readInteger(0x10232480 + 0x1C)   -- 持有数组指针
      if owned and owned ~= 0 then
        local hx = {}
        for k = 0, 24 do hx[#hx + 1] = string.format('%02X', readByte(owned + k) or 0) end  -- 逐字节读
        log('owned25=' .. table.concat(hx, ' '))
      end
      mainRec.Active = false
    end, debug.traceback)
    log('ST5 ok=' .. tostring(ok) .. ' ' .. tostring(err))
  elseif state == 6 and tick >= 8 then
    state, tick = 7, 0
    log('TEST_DONE')
    t.Enabled = false
  end
end
```

换游戏只改三处：`PROC`、`OUT`、`HPADDR`（XP `0x102110F4`，XP2 `0x10232484`，本体 `0x101AAB0C`）。

## 2. 各表验证要点

| 表 | 指针链记录（看 CurrentAddress 是否合理） | 可做的额外验证 |
|---|---|---|
| 本体 FEAR_v108_Trainer.CT | `101ACF28`+offset → 0x101AAB0C/14/10/18；`101ABDB4`+4B0 → 慢动作对象 | 手电 Double 冻结：`recB.Active=true` → `writeDouble(0x101AB080, 3.0)` → 回读应 20.0；Array of byte：`recA.Value='0 0 ... 0'` → `recA.Active=true` → 读回 19×00 → `recA.Active=false` → **仍 00（不会回滚）** → 手动 `writeBytes(owned, {...})` 写回 |
| 撤离点 FEARXP_Trainer.CT | `102123AC`+4B0 → 当前 MP=10 | 「一键」脚本 `Active=true` 后：持有数组 22 字节全 01；池抽查 `pool[0x04]=450`、`[0x14]=100`、`[0x9C]=500` |
| 珀尔修斯 FEARXP2_Trainer.CT | `10233794`+4B0 → 10 | 同上：25 字节全 01；`pool[0]=350`、`[8]=450`、`[0x30]=3` |

## 3. 常见坑

- `loadTable(OUT, false)` 用 2 参数；写 `loadTable(OUT)` 也可，但别传错第 3 个参数。
- `getMemoryRecordByDescription(name)` 的名字必须与 `.Description` 逐字符一致（全角标点、括号）。
- 激活脚本/记录要设 `OnActivationFailure`，否则错误弹窗会卡住自动化。
- **`Array of byte` 记录 `Active=false` 不回滚原字节**（实测），验证后必须手动 `writeBytes` 复原。
- `readBytes(addr, n)` 默认返回「多个字节」而非表（接单个变量会报错）；要表用 `readBytes(addr, n, true)`，或逐字节 `readByte(addr+i)` 循环。
- `writeBytes(address, table)` 可把整张字节表写入（FEAR 里用它写回 19 个 01）。
- 冻结验证按类型选函数：int→`writeInteger`、float→`writeFloat`、double→`writeDouble`（配套 `readXxx`）。
- 验证会真的改内存：结束前把改过的值写回原值（HP 写回、字节数组写回），再杀进程。
- 结束提权 CE：`Start-Process cmd.exe -Verb RunAs -ArgumentList '/c taskkill /F /IM cheatengine-x86_64-SSE4-AVX2.exe' -WindowStyle Hidden`（不要 `-Wait`）。
- autorun 目录里的临时脚本用完即删，避免下次启动 CE 再跑。