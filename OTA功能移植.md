# 20260814_NL 四驱控制器 OTA 功能移植记录

> 日期：2026-08-18
> 适用范围：`D:\20260814_NL\app1`、`D:\20260814_NL\app2`（两工程原本无 OTA 功能）
> 移植参考：`D:\260706_NL\project\app1 / app2`（已成功移植 OTA 的工程）＋ `D:\260706_NL\project\OTA功能增加步骤.md`
> 编译工程：`MDK\template_copy.uvprojx`（Debug / Release 两个 Target 均已改）

---

## 一、结论

给 20260814_NL 的 app1 / app2 加入 OTA（UDS 刷写）功能，共改动 **13 个已有文件 + 新增 27 个文件**（每工程）：

| 类别 | 内容 |
|------|------|
| CAN HAL 增强 | TX 完成回调 + 发送忙查询 + 统一中断 `can_module_irq_handler` |
| CAN 三层拆分 | 从 `can_module.h` 拆出协议层 `can_protocol.h`，HAL 纯化 |
| UDS 协议栈 | 新增 `app/can/uds/` 整个目录（ISOTP / UDS 诊断 / Flash 下载 / Seed-Key / 适配层 / memory_map.h） |
| 业务串联 | `app_can.c` 三处 UDS 接线；`main.c` 轮询与 Phase 3 补发 ACK |
| 向量表偏移 | `system_hc32f460.c` 引用 `memory_map.h`，`VECT_TAB_OFFSET = APP1/APP2_START_ADDR` |
| Storage 扇区 | 参数存储 `0x7C000 → 0x6E000`（避开 boot 跳转槽） |
| 分区/链接 | 散列文件 `HC32F460xE.sct` 与 Keil IROM1：app1=`0x1A000/0x2A000`，app2=`0x44000/0x2A000` |

**编译验证通过**（命令行 ARMCC 5.06u7，两个工程各 116 个源文件 0 错误）：
- app1：链接基址 `0x1A000`，`template.bin` = 93,468B
- app2：链接基址 `0x44000`，`template.bin` = 93,468B

---

## 二、分区（先定分区，再动代码）

与 OTA 工程 boot 保持一致（HC32F460xE = 512KB Flash）：

| 区域 | 地址范围 | 大小 | 说明 |
|------|----------|------|------|
| Bootloader | `0x00000 ~ 0x0BFFF` | 48KB | OTA 工程 boot（20260814_NL 不编译） |
| （保留） | `0x0C000 ~ 0x0FFFF` | 16KB | 空隙 |
| UDS 共享状态 | `0x10000` | 8KB | Phase1/3 与 boot 通信 |
| **APP1（app1 链接区）** | `0x1A000 ~ 0x43FFF` | 168KB | 扇区 13~33 |
| **APP2（app2 链接区 / OTA 下载目标）** | `0x44000 ~ 0x6DFFF` | 168KB | 扇区 34~54 |
| 参数存储（storage） | `0x6E000` | 8KB | 扇区 55，`drv_mcu_flash.c` |
| Boot 跳转槽 | `0x7C000` | 8KB | 扇区 62，boot 使用，APP 勿写 |

---

## 三、修改的已有文件（每个工程 13 个）

### 1. `app\can\can_module.h` —— 换成拆分后的纯 HAL
- 删除 `<string.h>` / `<stdio.h>`，保留 `<stdint.h>`，新增 `<stdbool.h>`
- 协议/业务定义全部移出（进 `can_protocol.h`）：`can_cmd_t`、`gear_status_t`、`run_stat_t`、`fault_stat_t`、各 CAN ID 结构体、`can_rx_data_t/can_tx_data_t`、速度宏等
- 文件末尾新增 4 个声明：
```c
typedef void (*can_tx_callback_t)(void);      /* TX 完成回调类型 */
void can_register_tx_callback(can_tx_callback_t pfnCallback);  /* 中断上下文调用 */
bool can_is_tx_busy(void);                    /* 发送忙查询 */
void can_module_irq_handler(void);            /* CAN 中断统一入口 */
```

### 2. `app\can\can_module.c` —— 换成增强版 HAL
- 新增模块静态变量：
```c
static can_tx_callback_t m_pfnTxCallback = NULL;
static volatile bool     m_bTxBusy       = false;
static can_rx_cache_t   *m_pRxCache      = NULL;
```
- `can_module_init()`：保存 `m_pRxCache`、清零 `can_rx`
- `can_transmit_std/ext()`：`CAN_StartTx()` 后置 `m_bTxBusy = true`
- 新增 `can_module_irq_handler()`：原 `app_can_int_callback()` 逻辑搬入，并增加 **PTB TX 完成 → 清忙标志 + 回调**
- **滤波器改为全通**：`astcFilter[1] = {0UL, 0x18FFFFFFUL, CAN_ID_STD_EXT}` + `CAN_FILTER1`
  - ⚠️ 原 20260814 的 8 个精确 ID 滤波会**在硬件层丢弃 UDS 帧**（0x18DA03F1 / 0x18DAF103 / 0x18DBFFF0 / 0x18FF8118 / 0x18FF5858），必须改全通

### 3. `app\can\can_hw.c` —— 硬件配置
```c
.can_int_type = (CAN_INT_RX | CAN_INT_RX_OVERRUN | CAN_INT_RX_BUF_FULL |
                 CAN_INT_RX_BUF_WARN | CAN_INT_ERR_INT | CAN_INT_PTB_TX),  /* ★ 加 TX 完成中断 */
.can_int_callback  = can_module_irq_handler,   /* ★ 由 app_can_int_callback 改 */
```
（GPIO：PB14 RX / PB15 TX，250K，INT002_IRQn，不变）

### 4. `app\can\app_can.h` —— 应用层头
- `#include "can_module.h"` → `#include "can_protocol.h"`
- 新增 `extern can_handle_t can_handle;`（供 UDS 适配层引用）
- `motor_state_t` 定义移入本文件
- 删除 `app_can_int_callback` 声明

### 5. `app\can\app_can.c` —— 保留业务逻辑，只加 UDS 接线（3 处 + 1 删）
- **改动 1** 文件头（`#include "act_state.h"` 之后）：
```c
#if SYS_ENABLE_UDS
#include "uds/uds_rx_entry.h"
#include "uds/uds_ota.h"
#include "uds/adapter_can.h"
#endif
```
- **改动 2** `app_can_receive()` 的 `default:` 分支：
```c
default:
#if SYS_ENABLE_UDS
    uds_rx_entry(rx_mess.can_id, rx_mess.data.rx_data, rx_mess.len);
#endif
    return;  // 未知 ID，不发布
```
- **改动 3** `app_can_init()`：
```c
can_module_init(&can_handle, &CAN_HW);
#if SYS_ENABLE_UDS
    CanIf_Init(&can_handle);   /* 注册 TX 回调 + 初始化 TX 队列 */
    UdsOta_Init();             /* 初始化 ISOTP / UDS / FlashDownload */
#endif
```
- **删除** 文件末尾的 `app_can_int_callback()` 整个函数（已移入 `can_module_irq_handler`）

### 6. `startup\main.c` —— 4 处
- 文件头：`#if SYS_ENABLE_UDS #include "../app/can/uds/uds_ota.h" #endif`
- `__enable_irq()` 之后：`UdsOta_App_CheckPendingAck();`（Phase 3 补发 51 01）
- `while(1)` 开头：`if (g_swdt_feed_disable == 0U) SWDT_FeedDog();`
- `Sys_Schedule_Run()` 之后：`UdsOta_Poll();`（仅此一处调用，不要在 `app_can_task` 里重复加）

### 7. `config\sys_config.h`
```c
#define SYS_ENABLE_CAN    1     // can模块
#define SYS_ENABLE_UDS    1     // UDS 诊断协议栈   ← 新增
```

### 8. `startup\hc32f4xx_conf.h`
```c
#define LL_SWDT_ENABLE   (DDL_OFF) → (DDL_ON)     /* 配合 boot 坏块检测 */
#define LL_ICG_ENABLE    (DDL_ON)  → (DDL_OFF)    /* ★ 必须关，见注意事项 */
```

### 9. `drivers\cmsis\Device\HDSC\hc32f4xx\Source\system_hc32f460.c` —— 向量表偏移
```c
#include "system_hc32f460.h"
#include "memory_map.h"          /* ← 新增 */
```
- `SystemInit()` 内 `SCB->VTOR = VECT_TAB_OFFSET;` 自动取 `memory_map.h` 的值：
  - app1：`APP1_START_ADDR`（0x1A000）
  - app2：`APP2_START_ADDR`（0x44000）
- 无需在 main.c 里改 VTOR

### 10. `drivers\drv\drv_mcu_flash.c` —— Storage 扇区
```c
// 删除这三行本地宏：
// #define FLASH_SECTOR_SIZE   8192U
// #define STORAGE_SECTOR_ADDR 0x7C000UL   ← 与 boot 跳转槽冲突！
// #define STORAGE_MAGIC       0x5AA55AA5UL
#include "memory_map.h"          /* ← 新增，STORAGE_SECTOR_ADDR = 0x6E000 */
```
> ⚠️ 原 `0x7C000` 与 boot 的 `APP_RUN_SLOT_ADDR` 冲突：boot 每次启动写跳转槽会擦掉参数存储，导致 APP 反复擦写。加 OTA 后必须挪到 `0x6E000`。

### 11. 启动文件（两处，内容相同）
`drivers\cmsis\Device\HDSC\hc32f4xx\Source\ARM\startup_hc32f460.s`（**实际编译的**）与 `MDK\startup_hc32f460.s`（未编译，同步改）：
```asm
Stack_Size   EQU  0x00002000  →  0x00009000   ; 36KB
Heap_Size    EQU  0x00002000  →  0x00004000   ; 16KB
```

### 12. `MDK\config\linker\HC32F460xE.sct` —— 散列文件（链接地址）
```
app1:  LR_IROM1 / ER_IROM1   0x00000000 0x00080000  →  0x0001A000 0x0002A000
app2:  LR_IROM1 / ER_IROM1   0x00000000 0x00080000  →  0x00044000 0x0002A000
```
（RAM 区 RW_IRAM1/2/B 不变；工程 `umfTarg=0` 使用散列文件，所以这里必须改，IROM1 对话框只是同步）

### 13. `MDK\template_copy.uvprojx` —— 工程文件（两个 Target 都要改）
- **IROM1**：app1 `Start=0x1a000 Size=0x2a000`；app2 `Start=0x44000 Size=0x2a000`
- **IncludePath** 追加：`..\app\can\uds`
- **新增 uds 源文件组**（9 个 .c）：
  `adapter_can.c`、`bootloader_app.c`、`flash_download.c`、`isotp_transport.c`、`security_access.c`、`uds_diagnostic.c`、`uds_dl_bridge.c`、`uds_ota.c`、`uds_rx_entry.c`
- **After-build** 生成 bin：
  `fromelf.exe --bin --output ".\output\debug\@L.bin" ".\output\debug\@L.axf"`

---

## 四、新增文件（每个工程）

### `app\can\can_protocol.h`（1 个）
协议层：`can_cmd_t`/`gear_status_t`/`run_stat_t`/`fault_stat_t` 等枚举、`can_18FF9DF0_t`~`can_18FF0104_t` 结构体、`can_rx_data_t`/`can_tx_data_t`/`can_rx_message_t` 联合体、`GET_SPEED_*` 宏。

### `app\can\uds\`（26 个文件，取自 260706）
| 文件 | 作用 |
|------|------|
| `uds_rx_entry.c/h` | UDS RX 入口：CAN ID 过滤 → ISOTP；0x18FF5858 强制指令分支（裸帧） |
| `adapter_can.c/h` | CAN 适配层：32 帧 TX 队列 + Bus-Off 恢复 + RX 过滤器 |
| `can_adapter.h` | ISOTP→CanIf 薄兼容层（inline） |
| `isotp_transport.c/h` | ISO 15765-2 传输层 |
| `uds_diagnostic.c/h` | UDS 诊断服务（SID 调度 / 会话 / 安全 / 0x31 例程） |
| `uds_did_rid.h` | DID / RID 宏定义 |
| `uds_dl_if.h` | 下载接口抽象（函数指针表） |
| `uds_dl_bridge.c` | UDS→FlashDownload 桥接 |
| `flash_download.c/h` | Flash 下载（EFM_* 直写 + 越界检查） |
| `security_access.c/h` | Seed/Key 安全访问 |
| `uds_ota.c/h` | 应用封装：`UdsOta_Init/Poll/App_CheckPendingAck`、`g_force_ota_cmd` |
| `bootloader_app.c/h` | UDS 共享状态（0x10000）+ Phase 3 补发 ACK + 强制指令宏 |
| `common.h` / `hz_timer.h` | 兼容 shim |
| `memory_map.h` | **Flash 分区唯一宏定义源**（app1/app2 版本不同，见下） |
| `*.md` | 移植说明文档（随附） |

---

## 五、app1 与 app2 的唯一差异（其余文件完全一致）

| 文件 | app1 | app2 |
|------|------|------|
| `app\can\uds\memory_map.h` | `VECT_TAB_OFFSET = APP1_START_ADDR` | `VECT_TAB_OFFSET = APP2_START_ADDR` |
| `MDK\config\linker\HC32F460xE.sct` | `0x1A000 / 0x2A000` | `0x44000 / 0x2A000` |
| `MDK\template_copy.uvprojx` IROM1 | `0x1A000 / 0x2A000` | `0x44000 / 0x2A000` |

> app2 是"OTA 下载目标槽"的同一套固件，链接在 0x44000；OTA 升级后 boot 跳转到哪个槽就跑哪个。

---

## 六、编译验证

> UV4.exe 批量模式因 MDK 5.30 单用户 Flex 许可证被另一 Keil 实例占用而返回 15，故用命令行工具链验证（结果与 Keil 一致）。

```
工具：F:\Keil5\ARM\ARMCC\bin  (ARMCC 5.06u7)
编译：armcc  -c --cpu=Cortex-M4.fp.sp --apcs=interwork --c99 -O1 -g -D__DEBUG -DHC32F460 -DUSE_DDL_DRIVER -I<include>...
汇编：armasm --cpu=Cortex-M4.fp.sp --apcs=interwork --pd "__MICROLIB SETA 1"   ← startup 必须带此宏
链接：armlink --cpu=Cortex-M4.fp.sp --library_type=microlib --scatter=.\config\linker\HC32F460xE.sct --keep=*Handler
```

| 项目 | app1 | app2 |
|------|------|------|
| 源文件 | 116（115 .c + 1 .s） | 116 |
| 编译 | 0 错误 | 0 错误 |
| 链接 | 0 错误 | 0 错误 |
| 链接基址 | `0x1A000` | `0x44000` |
| Reset_Handler | `0x203E5` | `0x4A3E5` |
| `template.bin` | 93,468B | 93,468B |
| 0x400 异常段 | 无（ICG 已关） | 无 |

验证产物保留在 `MDK\build_ota\`（template.bin / hex / axf）。

---

## 七、注意事项（移植时踩过的坑）

1. ⚠️ **硬件滤波器**：原 8 个精确 ID 滤波会把 UDS 帧在硬件层丢弃，必须改全通 `{0, 0x18FFFFFF, CAN_ID_STD_EXT}`。
2. ⚠️ **`LL_ICG_ENABLE` 必须 OFF**：`hc32_ll_icg.c` 的 `u32ICGValue[] __attribute__((at(0x400)))` 会把段放到 `0x400`（bootloader 区），导致 OTA bin 生成异常。260706 同样处理。
3. ⚠️ **storage 扇区**：`0x7C000` 与 boot 跳转槽冲突，已改 `0x6E000`（memory_map.h 定义）。
4. **SWDT**：使能 `LL_SWDT_ENABLE` 并在 main 循环喂狗（配合 boot 坏块检测）；若 boot 不启动 SWDT，喂狗无副作用。
5. **`UdsOta_Poll()` 只在 main 循环调用一次**，不要在 `app_can_task()` 里重复调用（历史版本因此出过问题）。
6. **Phase 1 里不要操作 PB6**（电机2 下管 PWM 引脚），避免过流故障卡住主循环、延迟复位失效。
7. 需要 OTA 工程 boot 烧在 `0x0`；四驱工程只做 Phase 1（0x31→共享区→延迟复位）和 Phase 3（启动补发 `51 01`），Phase 2 下载由 boot 完成。
8. `flash_download` 使用 EFM 直写（无 FlashAdvanced 层），`max_firmware_size = FW_APP_MAX_SIZE`（168KB），含 `m+size` 越界检查。

---

## 八、验证清单

- [ ] Keil 打开 `template_copy.uvprojx` 编译通过（Debug / Release）
- [ ] After-build 生成 `.\output\debug\template.bin`
- [ ] MAP 文件确认：app1 代码在 `0x1A000`，app2 在 `0x44000`，均 `0x2A000`（168KB）内
- [ ] 上电 RTT 打印 `===== main(): app1 ===` 或 `MAIN() starting...`（确认 VTOR 生效、程序在跑）
- [ ] 未匹配车身 ID 的帧能进 `uds_rx_entry()`（断点：`if (!is_uds_id(can_id)) return;`）
- [ ] `10 03 → 27 → 31` 触发 Phase 1（打印 `Delayed reset scheduled in 100 ms`）
- [ ] boot 补发 31 ACK → 0x34/0x36/0x37 全流程下载 168KB → CRC 通过
- [ ] 擦除范围不越过 `0x6E000`（不碰参数存储、跳转槽）
- [ ] 复位后按实际槽位跳转（APP1/APP2）
- [ ] `0x18FF5858 / 0xFF|0x01|0x02` 能强制复位进 boot（阶段 2/3）
