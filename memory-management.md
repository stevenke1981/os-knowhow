# 記憶體管理（Memory Management）跨平台分析

> **適用讀者**: 人類開發者 & AI Agents
> **標籤**: `#memory` `#virtual-memory` `#paging` `#mmu` `#cross-platform`
> **最後更新**: 2026-06-14

---

## 核心概念

**記憶體管理** 是作業系統的核心功能之一，負責：

- **分配**：為行程配置記憶體
- **映射**：虛擬位址 ↔ 實體位址轉換
- **保護**：行程間隔離，防止越界存取
- **共享**：行程間共用記憶體頁面
- **虛擬化**：讓每個行程擁有獨立、連續的位址空間

```
┌─────────────────────────────────────────────────────┐
│                    Process A                         │
│  Virtual Address Space                               │
│  ┌──────────────────┐                               │
│  │ 0x00000000       │                               │
│  │      ...         │  MMU                          │
│  │ 0x7fffffff       │ ───►  ┌──────────────────┐   │
│  └──────────────────┘       │  Physical Memory  │   │
│                             │  (RAM)            │   │
│  Process B                  │  ┌────┬────┬────┐ │   │
│  ┌──────────────────┐       │  │ A  │ B  │    │ │   │
│  │ 0x00000000       │       │  ├────┼────┼────┤ │   │
│  │      ...         │       │  │    │    │ B  │ │   │
│  │ 0x7fffffff       │       │  └────┴────┴────┘ │   │
│  └──────────────────┘       └──────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## 虛擬記憶體（Virtual Memory）

### 為什麼需要虛擬記憶體？

| 問題 | 無虛擬記憶體 | 有虛擬記憶體 |
|------|-------------|-------------|
| **位址空間隔離** | 行程可直接存取實體記憶體 → 互相干擾 | 每個行程有獨立虛擬位址空間 |
| **碎片化** | 實體記憶體分配產生外部碎片 | 虛擬位址連續，實體可不連續 |
| **超額分配** | 記憶體必須全載入實體 | 部分頁面可在磁碟（swap/pagefile） |
| **共享** | 難以安全共用 | 可映射相同實體頁面到多個虛擬空間 |

### 位址轉換流程

```
CPU ──► 虛擬位址 (VA)
            │
            ▼
    ┌───────────────┐
    │    MMU        │  Memory Management Unit
    │  ┌─────────┐  │
    │  │   TLB   │──┼── Cache 查詢
    │  └────┬────┘  │
    │       ▼       │
    │  ┌─────────┐  │
    │  │ Page    │  │
    │  │ Table   │  │  ← CR3 暫存器指向頁表 (x86)
    │  └────┬────┘  │
    └───────┼───────┘
            ▼
    ┌───────────────┐
    │ Physical Addr │
    └───────────────┘
            │
            ▼
         RAM
```

### 虛擬位址空間佈局 (x86-64 Linux)

```
0x0000000000000000 ┌─────────────────────┐
                   │  Text (code)        │  可執行、唯讀
                   ├─────────────────────┤
                   │  Data (initialized) │  讀寫
                   ├─────────────────────┤
                   │  BSS (uninitialized)│  讀寫、預設零
                   ├─────────────────────┤
                   │  Heap               │  動態成長 (brk/mmap)
                   │        ↓            │
                   ├─────────────────────┤
                   │  Memory Mappings    │  mmap 區域 (共享函式庫)
                   ├─────────────────────┤
                   │        ↑            │
                   │  Stack              │  動態成長
                   ├─────────────────────┤
                   │  Kernel Space       │  唯核心可存取
0xFFFFFFFFFFFFFFFF └─────────────────────┘
```

| 區段 | Linux x86-64 | Windows x64 |
|------|-------------|-------------|
| Userspace 範圍 | `0x0000000000000000` – `0x00007FFFFFFFFFFF` | `0x0000000000000000` – `0x000007FFFFFEFFFF` |
| Kernel 範圍 | `0xFFFF800000000000` – `0xFFFFFFFFFFFFFFFF` | `0xFFFF080000000000` – `0xFFFFFFFFFFFFFFFF` |
| Userspace 大小 | 128 TB | 約 8 TB |
| 分隔點 | `0x00007FFFFFFFFFFF` | `0x000007FFFFFEFFFF` |

### 頁表（Page Table）結構

```
虛擬位址分解 (x86-64 4-level paging):

  ┌─────────┬─────────┬─────────┬─────────┬─────────┐
  │  PML4   │  PDP    │   PD    │   PT    │ Offset  │
  │  (9 bit)│  (9 bit)│  (9 bit)│  (9 bit)│(12 bit) │
  └────┬────┴────┬────┴────┬────┴────┬────┴────┬────┘
       │         │         │         │         │
       ▼         ▼         ▼         ▼         ▼
    PML4      PDP        PD        PT      4KB Page
     (512)    (512)      (512)    (512)
```

每個頁表層級指向下一層的實體頁框號碼（PFN）。

---

## 分頁（Paging）vs 分段（Segmentation）

| 特性 | 分頁 (Paging) | 分段 (Segmentation) |
|------|--------------|-------------------|
| **基本單位** | 固定大小頁框（通常 4 KB） | 可變大小區段 |
| **位址空間** | 線性、單一空間 | 多段（code, data, stack） |
| **外部碎片** | 無（固定大小） | 有 |
| **內部碎片** | 有（最後一頁可能浪費） | 無 |
| **保護粒度** | 頁層級（硬體支援） | 段層級 |
| **共享** | 以頁為單位 | 以段為單位 |
| **現代 OS** | ✅ 主流（Linux, Windows, macOS） | ❌ 多數已棄用或僅相容模式 |
| **硬體支援** | MMU 頁表遍歷 | 段暫存器（x86 歷史） |

> 現代 x86-64 系統使用**分頁**，分段僅保留在向後相容的相容模式。

---

## 頁面置換演算法（Page Replacement）

當記憶體不足時，OS 需將部分頁面搬出至磁碟（swap/pagefile）。

### 經典演算法

| 演算法 | 決策方式 | 優點 | 缺點 |
|--------|----------|------|------|
| **FIFO** | 最舊先換 | 簡單實作 | Belady's anomaly（更多頁框反而增加 page fault） |
| **Optimal (OPT/Min)** | 最久未來才用 | 理論最佳 | 無法實現（需預知未來） |
| **LRU** (Least Recently Used) | 最久未存取 | 近似 Optimal | 實作成本高（需硬體支援或連結串列） |
| **Clock** (Second Chance) | 環狀掃描 + reference bit | 近似 LRU 但高效 | 需 reference bit 硬體支援 |
| **NRU** (Not Recently Used) | 按 R/M bit 分類 | 極簡 | 粗略分級 |
| **Working Set** | 追蹤近期活躍頁面集合 | 預防 Thrashing | 實作複雜 |

### Linux 頁面回收（Page Reclaim）

Linux 使用**改良版 LRU + 兩個 LRU 串列**：

```
   Active List                    Inactive List
  ┌────┬────┬────┐              ┌────┬────┬────┐
  │  P │  Q │  R │  refault     │  A │  B │  C │ (頁面進出)
  └─┬──┴────┴──┬─┘              └─┬──┴────┴──┬─┘
    │          │                   │          │
    │ refault  │                   │          │
    └──────────┴───────────────────┘          │
                                              │
    Pageout Daemon (kswapd) ◄─────────────────┘
           │
           ▼
    Swap / zswap / OOM Killer
```

| 機制 | 說明 |
|------|------|
| **kswapd** | 核心執行緒，當 free memory < `watermark[low]` 時啟動回收 |
| **Refault Distance** | 測量頁面被換出後多久再次 fault → 決定主動/非活躍串列大小 |
| **zswap** | 壓縮 swap 頁面（減少 I/O） |
| **OOM Killer** | 最後手段 — 當記憶體極度不足時殺掉行程 |
| **Watermarks** | `min < low < high` 三個水位線控制回收機制 |

```bash
# 檢查記憶體水位
cat /proc/zoneinfo | grep -A20 "Node 0, zone"

# OOM 調整 (每個行程的 oom_score 介於 0~1000)
cat /proc/<pid>/oom_score
echo -500 > /proc/<pid>/oom_score_adj  # 降低被殺機率
```

### Windows 記憶體管理

```
Virtual Memory Manager (VMM)
   │
   ├── Working Set Manager — 每個行程的工作集合管理
   ├── Modified Page Writer — 將髒頁寫回 pagefile
   ├── Mapped Page Writer — 清理映射檔案頁面
   └── Swapper (執行緒層級) — 上下文切換時交換

Pagefile: C:\pagefile.sys (預設)
Swapfile:  (Windows 8+) 用於 Metro App
```

| Windows 特性 | 說明 |
|-------------|------|
| **Dynamic Working Set** | 每個行程的實體頁面集合可動態調整 |
| **Aging / Trim** | 閒置頁面從 working set 移除到 standby list |
| **Standby List** | 快取最近釋放的頁面（類似 Linux Inactive List） |
| **Modified List** | 髒頁面等待寫回 pagefile |
| **Soft Fault / Hard Fault** | Soft = 在 standby 找到；Hard = 需讀取磁碟 |

---

## TLB（Translation Lookaside Buffer）

TLB 是 MMU 內部的硬體快取，儲存最近使用的虛擬↔實體位址映射。

```
TLB hit (快取命中) ─── 1 cycle ─── 極快
TLB miss ─── 頁表遍歷 (4 層) ─── 數百 cycles ─── 慢
```

### TLB 效能影響

| 因素 | 影響 |
|------|------|
| **頁面大小** | 大頁（2MB, 1GB）可覆蓋更多位址空間，減少 TLB miss |
| **多層級 TLB** | L1 TLB (instruction/data) + L2 TLB (unified) |
| **ASID** (Address Space Identifier) | 避免 context switch 時清空 TLB |
| **TLB Shootdown** | 多核心間同步 TLB 變更（成本極高） |

### 頁面大小比較

```
                 4KB page            2MB page
TLB entries      64                  64
Coverage         256 KB              128 MB
(Hugepage hit rate ↑, TLB miss ↓)
```

```bash
# Linux Transparent Hugepages
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never
```

---

## 多核心 NUMA 記憶體架構

**NUMA** (Non-Uniform Memory Access) — 記憶體存取時間取決於實體位置。

```
┌──────────────┐      ┌──────────────┐
│   Node 0     │      │   Node 1     │
│  ┌────────┐  │      │  ┌────────┐  │
│  │ CPU 0  │  │      │  │ CPU 1  │  │
│  │ CPU 1  │  │      │  │ CPU 2  │  │
│  └────────┘  │      │  └────────┘  │
│  ┌────────┐  │      │  ┌────────┐  │
│  │ RAM    │  │◄────►│  │ RAM    │  │
│  │ (local)│  │ 高速 │  │ (local)│  │
│  └────────┘  │ 匯流排│ └────────┘  │
└──────┬───────┘      └──────┬───────┘
       │                     │
       │  Remote Access      │
       │  (slower)           │
```

| 情境 | 延遲 |
|------|------|
| Local memory access | ~100 ns |
| Remote NUMA node | ~150–200 ns（1.5–2x slow） |

```bash
# Linux NUMA 資訊
numactl --hardware
# available: 2 nodes (0-1)
# node 0 cpus: 0 1 2 3
# node 0 size: 16384 MB
# node 1 cpus: 4 5 6 7
# node 1 size: 16384 MB

# 檢視行程所在的 NUMA node 與記憶體分配
numastat -p <pid>
```

---

## 交換（Swapping）與分頁檔案

### Linux Swap

```bash
# 檢查 swap 使用
swapon --show
free -h
cat /proc/swaps

# 建立 swap 檔案
dd if=/dev/zero of=/swapfile bs=1M count=4096
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# 調整 swappiness（0=少用swap, 100=積極使用）
cat /proc/sys/vm/swappiness    # 預設 60
sysctl vm.swappiness=10
```

| Swap 類型 | 說明 | 效能 |
|-----------|------|------|
| **Swap partition** | 獨立分割區 | 最佳 |
| **Swap file** | 一般檔案當 swap | 略低（但因檔案系統開銷） |
| **zswap** | 壓縮 RAM 中的 swap 快取 | 減少 I/O |
| **zram** | 壓縮 RAM 區塊裝置當 swap | 適合嵌入式/RAM 有限系統 |
| **ZSWAP (Windows)** | 壓縮分頁 | 類似 zswap |

### Windows Pagefile

```powershell
# 檢視 pagefile 設定
Get-WmiObject Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-WmiObject Win32_PageFileSetting

# pagefile 管理路徑
# 系統內容 → 進階 → 效能設定 → 進階 → 虛擬記憶體

# pagefile.sys 在 C:\ 根目錄
# swapfile.sys (Windows 8+) 用於 Metro App 交換
```

### 跨平台 Swap 比較

| 特性 | Linux | Windows | macOS |
|------|-------|---------|-------|
| **交換位置** | `/swap` 分割區或檔案 | `C:\pagefile.sys` | `/private/var/vm/swapfile*` |
| **動態大小** | 不擅長（swapfile 可擴大） | 可設定動態/固定 | 自動管理（受 SIP 保護） |
| **壓縮** | zswap / zram | 內建壓縮（ZSWAP） | Memory Compression |
| **休眠檔案** | 無標準（Ubuntu 用 swapfile） | `C:\hiberfil.sys` | `/private/var/vm/sleepimage` |
| **交換策略控制** | `vm.swappiness` | 有限（註冊表調整） | 有限 |
| **OOM 處理** | OOM Killer（可調 `oom_score_adj`） | 自動終止特定行程 | `kernel.jet` 壓力終止 |

---

## 跨平台比較表

| 項目 | Linux | Windows | macOS |
|------|-------|---------|-------|
| **核心機制** | 分頁（4-level page table） | 分頁（x86-64 4-level） | 分頁（ARM64 或 x86-64） |
| **頁面大小** | 4KB（透明 2MB/1GB hugepages） | 4KB（Large Pages 2MB） | 16KB (Apple Silicon) |
| **虛擬位址** | 48-bit (256TB userspace) | 44-bit (8TB userspace) | 48-bit |
| **頁面回收** | kswapd + LRU lists | Working Set Manager + Standby List | 記憶體壓縮 + swap |
| **OOM** | OOM Killer（可調） | Resource Exhaustion Detector | `kernel.jetd` 壓力終止 |
| **Huge Pages** | Transparent Hugepages (THP) | Large Pages / AWE | 無標準 |
| **NUMA 支援** | 內建（`numactl`） | 內建（NUMA-aware） | 有限（Apple Silicon 非 NUMA） |
| **Overcommit** | 可設定（`vm.overcommit_memory`） | 禁止（確認分配） | 接近禁止 |
| **使用者查詢** | `free`, `/proc/meminfo`, `vmstat` | Task Manager, `Get-Process` | Activity Monitor, `vm_stat` |

---

## 程式語言記憶體管理

### 堆積分配追蹤

```bash
# 檢視行程記憶體映射
cat /proc/<pid>/maps        # Linux 每個映射區域
cat /proc/<pid>/smaps       # 含詳細 RSS/PSS 資訊
```

```
/proc/<pid>/smaps 範例:
7f0c00000000-7f0c00400000 rw-p 00000000 00:00 0
Size:                256 kB
Rss:                  32 kB          # Resident Set Size
Pss:                  16 kB          # Proportional Set Size (共享分攤)
Shared_Clean:          0 kB
Shared_Dirty:         16 kB
Private_Clean:         0 kB
Private_Dirty:        16 kB
Swap:                  0 kB
```

### Python 記憶體分析

```python
import sys, psutil

# 物件大小
sys.getsizeof([])        # 56 bytes (empty list)
sys.getsizeof([1,2,3])   # 88 bytes

# 行程記憶體
process = psutil.Process()
print(process.memory_info().rss / 1024**2, "MB")
```

### Rust 記憶體管理

```rust
use std::alloc::{alloc, dealloc, Layout};

// 手動管理（不常見，通常用 safer alternatives）
let layout = Layout::new::<[u8; 1024]>();
let ptr = unsafe { alloc(layout) };
unsafe { dealloc(ptr, layout) };

// 或用 jemalloc 替代系統分配器
// [profile.release]
// allocator = "jemalloc"
```

---

## 實用指令一覽

### Linux / macOS

```bash
free -h                          # 記憶體總覽 (including swap)
cat /proc/meminfo                # 詳細記憶體統計
top -o %MEM                      # 依記憶體排序行程
htop                             # 互動式記憶體檢視
vmstat 2                         # 每2秒記憶體統計
pmap -x <pid>                    # 行程記憶體映射
slabtop                          # Kernel slab 分配器統計
numastat                         # NUMA node 記憶體統計
echo 3 > /proc/sys/vm/drop_caches  # 清除系統快取（除錯用）
```

```bash
# macOS (以 vm_stat 取代 /proc/meminfo)
vm_stat                          # 分頁統計
vm_stat -c 5 2                   # 每2秒5次
sysctl hw.memsize                # 總實體記憶體
memory_pressure                  # 記憶體壓力狀態
```

### Windows

```powershell
# 記憶體資訊
Get-Counter "\Memory\Available MBytes"
Get-Process | Sort-Object WorkingSet64 -Descending | Select -First 10

# 使用 WMI
Get-WmiObject Win32_OperatingSystem | Select-Object TotalVisibleMemorySize, FreePhysicalMemory
Get-WmiObject Win32_Process | Select Name, WorkingSetSize, PageFileUsage

# 系統記憶體狀態
[System.GC]::GetTotalMemory($false)

# Resource Monitor (GUI)
resmon
```

---

## 參考資料

- [Linux Kernel — Memory Management](https://www.kernel.org/doc/html/latest/admin-guide/mm/index.html)
- [Linux `/proc/meminfo` 解釋](https://www.kernel.org/doc/html/latest/filesystems/proc.html)
- [Windows Internals — Memory Manager](https://docs.microsoft.com/en-us/sysinternals/learn/windows-internals)
- [Intel 64 and IA-32 Architectures — Paging](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [NUMA 架構與 Linux](https://www.kernel.org/doc/html/latest/vm/numa.html)
- [macOS Memory Status (vm_stat)](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/ManagingMemory/Articles/AboutMemory.html)
- [OOM Killer 調整](https://www.kernel.org/doc/html/latest/admin-guide/sysrq.html)
