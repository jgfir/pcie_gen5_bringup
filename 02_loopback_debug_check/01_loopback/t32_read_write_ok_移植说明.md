# t32_read_write_ok.py 移植到新芯片：要改什么

本文件把「哪些参数是芯片相关的、换芯片时改哪里、怎么验证」列成一张清单。
按从上到下的顺序改，改完跑一遍文末的验证。

---

## 一、必改：地址空间分流

**位置**：`t32_read_write_ok.py` 文件开头，`import time` 之后，
带 `★ 换芯片时改这里 ★` 标记的区块。

```python
MD_WINDOW = (0x30000000, 0x30020000)   # (起, 止)：CRG / SDR
MD_SPACE = "MD"                        # 该窗口用的 T32 地址空间
DEFAULT_SPACE = "ESB"                  # 其余（CFG / DBI / ICP）
```

| 参数 | 作用 | 怎么定 |
|---|---|---|
| `MD_WINDOW` | 落在 `[起, 止)` 内的地址走 `MD_SPACE` | 新芯片 CRG/SDR 的地址范围 |
| `MD_SPACE` | 该窗口用的 T32 地址空间名 | 通常是 `"MD"`，也可能是 `"SD"` / `"A"` 等 |
| `DEFAULT_SPACE` | 窗口外的地址走这个空间 | 通常是 `"ESB"` |

**注意**：`MD_WINDOW` 是**左闭右开**。`(0x30000000, 0x30020000)` 表示
`0x30000000` 在内、`0x30020000` 不在内。

**为什么要划这个窗口**：`MD:` 空间在核运行时 T32 访问不了（报
`core running`），库会自动 `break` → 读写 → `go`。`ESB:` 要求核必须活着，
不会 halt。划错的后果是读一个正在跑着核的 MD 地址时可能反复 break/go，
或者对 ESB 地址做多余的 halt。

---

## 二、必改：T32 attach 命令序列

**位置**：`ATTACH_SEQ`（`T32Debugger` 类之前）。

```python
ATTACH_SEQ = [
    "SYStem.JtagClock 200KHz",
    "SYStem.Detect.DaisyChain",
    "SYStem.CPU at-ax45",              # ← CPU 核型号
    ...
    "SYStem.CONFIG RVDMIAP1.IRWIDTH 5.",   # ← JTAG 链参数
    "SYStem.CONFIG.COREDEBUG.Base DMI:0x0",
    "SYStem.Mode Attach",
]
```

需要按新芯片核对的行：

| 行 | 说明 |
|---|---|
| `SYStem.CPU at-ax45` | **必须换**。改成新芯片的 T32 CPU 型号，用 `SYStem.CPU.List` 查 |
| `SYStem.JtagClock 200KHz` | JTAG 时钟。线长/干扰大时降低 |
| `SYStem.Detect.DaisyChain` | 多器件菊花链时保留；单器件可删 |
| `SYStem.CONFIG RVDMIAP1.*` | RVDMIAP1 是 TRACE32 的调试 AP 名字，换 CPU 后**很可能要改名** |
| `IRWIDTH / IRPRE / IRPOST / DRPRE / DRPOST` | JTAG 链上各器件的 IR/DR 长度与前后偏移，必须按新板子的 JTAG 拓扑算 |
| `SYStem.Option.TRST OFF` | 板子上 nTRST 是否接了、要不要驱动 |
| `SYStem.CONFIG.COREDEBUG.Base DMI:0x0` | 调试访问口基址 |
| `SYStem.Mode Attach` | **不建议改**。`Attach` 不复位芯片；改成 `Up`/`Go` 会 Reset，把固件状态打掉 |

想按实例定制时不用改这行常量：

```python
dbg = T32Debugger()
dbg.attach(seq=[...])        # 或者 T32Debugger.ATTACH_SEQ = [...]
```

---

## 三、按需改：PHY / ICP 地址模型

**位置**：文件末尾，`PHY / ICP 地址模型与探针` 区块。

只有当你要用 `T32Phy` 的 lane 读写或 `probe_phy_id()` 时才需要改。
纯读写寄存器用 `T32Debugger` 的话，这一节整个可以跳过。

### 3.1 ICP 空间的寻址方式

```python
ICP_BASE = 0x60A00000          # ICP 空间基址
ICP_WORD_BYTES = 4             # 一个「寄存器号」占几个字节
JTAG_BASE = 0x0                # JTAG 直连模式的基址
JTAG_WORD_BYTES = 1
```

寻址公式是 `byte_addr = base_addr + reg_offset * word_bytes`。
新芯片若 ICP 基址变了、或寄存器号是按字节还是按字编号不同，改这四个。

### 3.2 广播地址 → 逐 lane 单播地址

```python
BROADCAST_OFFSET_BASE = 0x4000   # 广播别名 = 单播 offset + 这个值
LANE_STRIDE = 0x200              # 相邻 lane 的 offset 间隔
LANE_COUNT = 4                   # lane 数量
```

这三个决定 `write_lane_bit()` / `write_lane_bits()` 怎么把一个广播地址
拆成各 lane 的单播地址。**换 PHY 厂商这几个值几乎一定要改**。

换算规则（`lane_addr()`）：

```
单播基址 = (广播地址 - base) / word_bytes - BROADCAST_OFFSET_BASE
lane N   = base + (单播基址 + LANE_STRIDE * N) * word_bytes
```

### 3.3 PHY ID 探针

```python
PMA_VERSION_OFFSET = 0x0         # PMA_VERSION 的寄存器号
SUP_NUM_OF_LANES_OFFSET = 0x1    # SUP_NUM_OF_LANES 的寄存器号
PMA_VERSION_EXPECTED = 0x100     # 表示「PHY 已初始化」的魔数
```

`probe_phy_id()` 返回 `(pma_version, lane_count)`，
`phy_ready()` 判断 `pma_version == PMA_VERSION_EXPECTED`。
新 PHY 的寄存器号或魔数不同就改这里。

---

## 四、不用改的

下面这些写在 `T32Debugger` 里，但**与芯片无关**，换芯片不用动：

- `connect()` 的默认参数：`node="127.0.0.1"`、`port=20000`、`protocol="UDP"`、
  `packlen=1024`、`timeout=10.0` —— 这是 TRACE32 软件的 RCL 服务地址，
  跟目标芯片无关。T32 跑在别的机器上时改 `node`。
- 所有读写方法（`read` / `write` / `write_bit` / `write_bits` / `poll` …）
- `halt()` / `go()` 的等待时间 `settle=0.12` / `0.15` —— 给核停下来的时间，
  芯片慢可以调大
- `_md_with_halt()` 里识别 `core running` 的逻辑
- dry-run 影子寄存器

---

## 五、验证清单

改完后按顺序跑：

```bash
# 1. 语法
.venv/Scripts/python.exe -m py_compile t32_read_write_ok.py

# 2. 地址分流是否符合预期（不需要硬件）
.venv/Scripts/python.exe -c "
import t32_read_write_ok as m
for a in (0x2FFFFFFF, 0x30000000, 0x3001FFFF, 0x30020000, 0x608002C8):
    print('0x%08X -> %s' % (a, m.T32Debugger.space_of(a)))
"

# 3. 连上 T32 并 attach（不 Reset，不写任何寄存器）
.venv/Scripts/python.exe -c "
from t32_read_write_ok import T32Debugger
d = T32Debugger()
print('connect:', bool(d.connect()))
print('attach :', d.attach())
d.close('disconnect')
"

# 4. 读 PHY ID（PHY 已初始化、核在跑的情况下）
.venv/Scripts/python.exe -c "
from t32_read_write_ok import t32
t32.connect(); t32.attach()
print('PHY ID:', t32.probe_phy_id())
print('ready :', t32.phy_ready())
t32.close('disconnect')
"

# 5. lane 换算（dry-run，不碰硬件）
.venv/Scripts/python.exe -c "
from t32_read_write_ok import T32Phy
t = T32Phy(); t.dry_run = True
print(t.lane_addrs(0x60A185D4))
"
```

### 判断标准

| 检查项 | 期望 |
|---|---|
| 第 2 步 | CRG/SDR 地址出 `MD`，其余出 `ESB` |
| 第 3 步 | `attach()` 返回 True，日志里 12 条命令全部 `Run:`，没有 `Command failed` |
| 第 4 步 | `PMA_VERSION` 读到 `0x100`、`SUP_NUM_OF_LANES` 读到 `0x4`（或新芯片的对应值） |
| 第 5 步 | 四个 lane 地址都落在基址之上、间隔 `LANE_STRIDE * word_bytes` |

### 常见失败

| 现象 | 多半是 |
|---|---|
| `attach()` 某条命令 failed | `SYStem.CPU` 型号不对，或 `RVDMIAP1` 名字不匹配 |
| 读 ESB 地址报 `bus error` | 核没跑起来，或该地址不是可访问的 APB/CFG 空间 |
| 读 MD 地址反复超时 | `MD_WINDOW` 划错，把 ESB 地址当成了 MD |
| `probe_phy_id()` 读到全 0 或全 F | PHY 没上电/没初始化，或 `ICP_BASE` / `word_bytes` 配错 |
| `write_lane_*` 报「不是广播地址」 | `BROADCAST_OFFSET_BASE` 配错，传进来的地址没落在广播区 |
