# 行程管理（Process Management）跨平台分析

> **適用讀者**: 人類開發者 & AI Agents
> **標籤**: `#process` `#scheduling` `#ipc` `#thread` `#cross-platform`
> **最後更新**: 2026-06-14

---

## 核心概念

**行程（Process）** 是電腦程式的執行實體，包含程式碼、資料、堆疊、暫存器狀態與系統資源。

```
┌─────────────────────────────────────┐
│            Process                   │
│  ┌─────────┐  ┌──────────────────┐  │
│  │   Code   │  │      Data       │  │
│  │ (Text)   │  │ (Heap + Global) │  │
│  └─────────┘  └──────────────────┘  │
│  ┌─────────┐  ┌──────────────────┐  │
│  │  Stack  │  │ Registers / PCB  │  │
│  └─────────┘  └──────────────────┘  │
└─────────────────────────────────────┘
```

### Program vs Process vs Thread

| 概念 | 定義 | 特徵 |
|------|------|------|
| **Program** | 硬碟上的靜態指令集 | 被動、不佔用 CPU/記憶體 |
| **Process** | 程式的執行實體 | 有獨立位址空間、資源擁有者 |
| **Thread** | Process 內的最小執行單元 | 共用位址空間、輕量切換 |

---

## Process 狀態模型

### 五狀態模型（經典）

```
      ┌──────────┐
      │   New    │ ← 行程建立
      └────┬─────┘
           ▼
  ┌────────────────┐    Scheduler    ┌────────────┐
  │     Ready      │ ──────────────► │  Running   │
  │  (就緒佇列)     │                 │  (執行中)   │
  └───────┬────────┘ ←────Timer───── └──────┬─────┘
          │                           │     │
          │                    I/O    │     │  I/O done
          │                    Wait   │     │  (wakeup)
          │                           ▼     │
          │                    ┌──────────┐  │
          │                    │  Blocked │──┘
          │                    │  (等待)   │
          │                    └──────────┘
          ▼
  ┌──────────────┐
  │  Terminated  │
  │  (已終止)     │
  └──────────────┘
```

### Linux 額外狀態

| 狀態 | 代碼 | 說明 |
|------|------|------|
| Running | `R` | 執行中或就緒 |
| Sleeping (interruptible) | `S` | 可被訊號中斷的等待 |
| Sleeping (uninterruptible) | `D` | 不可中斷的等待（典型：I/O） |
| Stopped | `T` | 被訊號暫停（SIGSTOP / SIGTSTP） |
| Zombie | `Z` | 已終止但 parent 未 reaping |
| Dead | `X` | 已完全釋放（短暫過渡） |

### Windows Process 狀態

Windows 使用類似模型但命名不同：`Ready`, `Running`, `Waiting`, `Suspended`, `Terminated`。可透過 `GetProcessTimes()` 或 Process Explorer 檢視。

---

## Process Control Block (PCB)

OS 為每個 Process 維護的資料結構，存放核心中繼資料。

```c
// 概念性 PCB 結構（各 OS 實作不同）
struct pcb {
    pid_t pid;                    // Process ID
    pid_t ppid;                   // Parent PID
    uid_t uid;                    // 使用者 ID
    // 暫存器狀態
    struct cpu_context context;   // 切換時儲存
    // 記憶體管理
    struct mm_struct *mm;         // 位址空間
    // 檔案系統
    struct fs_struct *fs;         // 根目錄、工作目錄
    struct files_struct *files;   // 已開啟的檔案表
    // 排程
    int priority;
    unsigned long state;          // 當前狀態
    // 訊號
    struct signal_struct *signal;
    // 統計
    unsigned long start_time;
    unsigned long cpu_time;
};
```

### PCB 比較

| 項目 | Linux | Windows |
|------|-------|---------|
| 資料結構 | `task_struct`（kernel/sched.h） | `EPROCESS` + `KPROCESS` |
| PID 範圍 | 1～32768（可調整） | 4～（32-bit）/ 8～（64-bit） |
| 最大行程數 | `/proc/sys/kernel/pid_max` | 取決於記憶體 + `PagedPoolSize` |
| Parent 關係 | 樹狀（`/proc/<pid>/status` 可見） | 無嚴格父子樹（僅 Creator） |

---

## Context Switch（上下文切換）

當 CPU 從一個 Process 切換到另一個時，核心須：

1. **儲存** 當前 Process 的暫存器狀態到 PCB
2. **載入** 目標 Process 的 PCB 狀態到 CPU
3. **重新整理** TLB（可能）、Cache 可能失效
4. **更新** 記憶體管理單元（MMU）分頁表

```
Process A (Running)      Kernel                Process B (Running)
       │                   │                         │
       ├── System Call ──► │                         │
       │                   ├── Save A's state ────┐  │
       │                   │   to PCB_A            │  │
       │                   │◄──────────────────────┘  │
       │                   ├── Load B's state from┐ │ │
       │                   │   PCB_B               │ │ │
       │                   │◄──────────────────────┘ │ │
       │                   ├── Switch MMU tables ──┐ │ │
       │                   │◄──────────────────────┘ │ │
       │                   │── Restore B ──────────► │ │
       │                   │                         │ │
```

**成本**: 切換約需 1～100 μs（取決於硬體與 TLB 大小）。

**語言層面的 Context Switch（Goroutine / Fiber）**:

```go
// Go Goroutine — 使用者層級輕量切換
go func() {
    fmt.Println("輕量級併發")
}()
// Goroutine 切換成本約 10～100 ns，遠低於 OS thread 切換 (1～10 μs)
```

---

## Process Creation（行程建立）

### Unix (fork + exec)

```c
pid_t pid = fork();        // 複製當前行程
if (pid == 0) {
    // Child process
    execlp("/bin/ls", "ls", NULL);  // 載入新程式
} else if (pid > 0) {
    // Parent process
    wait(NULL);            // 等待 child 結束
}
```

```
    fork()           exec()
┌────────┐    ┌──────────────┐
│ Parent │───►│  Child (clone)│───►│ New Program │
└────────┘    │ PCB + fd +   │    └─────────────┘
              │  memory copy │
              └──────────────┘
```

- **Copy-on-Write (COW)**：`fork()` 後不立即複製記憶體，僅在寫入時才複製
- **`vfork()`**：不複製頁表，parent 暫停直到 child exec，用於有 immediate exec 的情境

### Windows (CreateProcess)

```cpp
STARTUPINFO si = { sizeof(si) };
PROCESS_INFORMATION pi;
CreateProcess(
    L"C:\\Windows\\System32\\notepad.exe",  // 可執行檔路徑
    NULL, NULL, NULL, FALSE, 0, NULL, NULL,
    &si, &pi
);
```

| 比較 | Unix `fork/exec` | Windows `CreateProcess` |
|------|------------------|------------------------|
| 建立方式 | 分裂（fork）→ 轉換（exec） | 直接建立新行程 |
| 繼承 | 自動複製 fd、環境變數 | 需明確指定繼承屬性 |
| Handle 繼承 | 全部 fd 預設繼承 | 需設定 `bInheritHandles=TRUE` |
| 速度 | fork 快（COW） | 較慢（載入完整執行檔） |
| 靈活性 | 高（可 fork 後修改子行程） | 低（固定參數） |

---

## Process Termination（行程終止）

| 方式 | Linux | Windows |
|------|-------|---------|
| 正常結束 | `exit()` / `return from main` | `ExitProcess()` |
| 結束碼傳遞 | `wait(&status)` → `WEXITSTATUS(status)` | `GetExitCodeProcess()` |
| 訊號中止 | `SIGKILL` (9) / `SIGTERM` (15) | `TerminateProcess()` |
| 自殺訊號 | `abort()` → SIGABRT | 無直接對應 |
| Zombie 防範 | `signal(SIGCHLD, SIG_IGN)` 或 `wait()` | 無 zombie 概念（自動清理） |

### Zombie Process

```
Parent ─── wait() ──► 清理 Zombie
  │                       ▲
  │  fork()               │  child 結束但
  ▼                       │  parent 未 wait
Child ── exit() ──► Zombie (PCB 保留)
```

- Zombie 不消耗記憶體（只保留 PCB 中的結束碼）
- 大量 zombie 會耗盡 PID 上限
- **Orphan Process**：parent 先結束 → child 被 `init` (PID 1) 接管

---

## CPU Scheduling（排程演算法）

### 經典演算法比較

| 演算法 | 決策依據 | 優點 | 缺點 | 適用情境 |
|--------|----------|------|------|----------|
| **FCFS** | 抵達順序 | 簡單、公平 | Convoy effect（短行程等長行程） | 批次系統 |
| **SJF** (Shortest Job First) | 預估 CPU 時間 | 最小平均等待時間 | 可能 Starvation、需預估時間 | 批次系統（已知執行時間） |
| **RR** (Round Robin) | 固定時間配額 | Responsive、公平 | 時間量過小→Context Switch 過多 | 分時系統 |
| **Priority** | 優先權 | 支援緊急任務 | Starvation（低優先權永不執行） | 即時系統 |
| **MLFQ** (Multi-Level Feedback Queue) | 動態調整 | 兼顧 I/O bound 與 CPU bound | 實作複雜 | 通用 OS（Linux/Windows） |
| **EDF** (Earliest Deadline First) | 截止時間 | 最優即時排程 | 需嚴格時限、負載過高會失控 | 即時系統 |

### 多層級回饋佇列（MLFQ）— 主流 OS 核心

```
        最高優先權 (Q0)  ─ Round Robin 8ms
            │ (用完配額 → 降級)
            ▼
        優先權次高 (Q1)  ─ Round Robin 16ms
            │ (用完配額 → 降級)
            ▼
        最低優先權 (Q2)  ─ FCFS
```

**特性**:
- I/O-bound process（短 CPU burst）→ 停留在高優先權
- CPU-bound process（長 CPU burst）→ 逐漸降級
- **優先權老化（Aging）**：低優先權太久未執行→調升避免 starvation

### Linux 排程器演進

| 版本 | 排程器 | 演算法 | 時間複雜度 |
|------|--------|--------|-----------|
| 2.4 | O(1) scheduler | 多級佇列 + 時間片 | O(1) |
| 2.6.23+ | **CFS** (Completely Fair Scheduler) | 紅黑樹 + 虛擬執行時間 | O(log n) |
| 6.6+ | **EEVDF** (Earliest Eligible Virtual Deadline First) | 時間感知公平排程 | O(log n) |

```
CFS 核心概念:
  vruntime = 實際執行時間 / nice 權重

  每次選擇 vruntime 最小的 process 執行
  → 所有人都獲得公平的 CPU 比例
```

### Windows 排程

- 基於優先權多層級佇列（32 個優先權層級：0～31）
- **優先權提升**：I/O 完成、GUI 視窗前臺、等待結束
- 使用 **quantum**（時間配額）控制執行片長
- **NUMA 感知**：優先在同一 NUMA node 排程

---

## Thread（執行緒）

### User Thread vs Kernel Thread

| 特性 | User Thread | Kernel Thread |
|------|-------------|---------------|
| 管理層 | 使用者層級函式庫 | 作業系統核心 |
| 切換成本 | 低（無需 system call） | 高（需進核心） |
| 阻塞影響 | 一個 thread 阻塞 → 全部阻塞 | 獨立阻塞 |
| 平行度 | 無法利用多核心（單一 thread 被 OS 排程） | 可分配至多核心 |
| 範例 | Green Threads, Go Goroutine, Python asyncio | POSIX pthreads (Linux), Windows Threads |
| 建立成本 | 輕量（數 KB stack） | 較重（需核心資源） |

### 多執行緒模型

```
Many-to-One          One-to-One            Many-to-Many
┌──────┐            ┌──────┐              ┌──────┐
│ T1 T2 │           │ T1│ T2│             │ T1 T2 │  User threads
└──┬────┘           └──┬┘──┬┘             └───┬───┘
   │                   │   │                  │
┌──▼────┐           ┌──▼┐┌─▼─┐            ┌──▼────┐
│  Kernel │          │ K1││ K2│           │ K1│ K2 │  Kernel threads
│ Thread  │          └───┘└───┘           └───┴────┘
└────────┘
  (舊系統)          (Linux/Windows)       (Solaris)
```

---

## Inter-Process Communication（IPC）

### IPC 機制總覽

```
                         ┌─────────────────────────────────────┐
                         │        IPC 方法對照                  │
                         ├──────────────┬──────────┬───────────┤
                         │   方法       │ 本機/網路 │ Windows   │
                         ├──────────────┼──────────┼───────────┤
                         │ Pipe         │ 本機     │ Named Pipe│
                         │ FIFO (named) │ 本機     │ ✓         │
                         │ Signal       │ 本機     │ APC       │
                         │ Shared Mem   │ 本機     │ MMF       │
                         │ Message Queue│ 本機     │ ✗ (歷史)  │
                         │ Socket       │ 兩者     │ Winsock   │
                         │ D-Bus        │ 本機     │ ✗         │
                         │ COM/DCOM     │ 兩者     │ ✓ 原生    │
                         └──────────────┴──────────┴───────────┘
```

### Pipe（管道）

```bash
# 匿名 pipe — shell 中最常見
ps aux | grep nginx | wc -l
```

```c
// C — 匿名 pipe
int fd[2];
pipe(fd);
if (fork() == 0) {
    close(fd[0]);          // child 關閉讀端
    write(fd[1], "hello", 5);
} else {
    close(fd[1]);          // parent 關閉寫端
    read(fd[0], buf, 5);
}
```

| Pipe 類型 | Unix | Windows |
|-----------|------|---------|
| **匿名 Pipe** | `pipe()` + `fork()` | `CreatePipe()` |
| **命名 Pipe** | `mkfifo()` → 檔案系統路徑 | `CreateNamedPipe()`（跨網路！） |

### Shared Memory（共享記憶體）

最快速的 IPC（免複製資料），但需同步機制。

```c
// POSIX Shared Memory
int shm_fd = shm_open("/my_shm", O_CREAT | O_RDWR, 0666);
ftruncate(shm_fd, 4096);
void *ptr = mmap(0, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, shm_fd, 0);
sprintf(ptr, "Hello from process %d", getpid());
```

```cpp
// Windows Memory Mapped File (MMF)
HANDLE hMap = CreateFileMapping(
    INVALID_HANDLE_VALUE, NULL, PAGE_READWRITE,
    0, 4096, L"Local\\MySharedMemory"
);
void* ptr = MapViewOfFile(hMap, FILE_MAP_ALL_ACCESS, 0, 0, 4096);
```

### Signal（訊號）— Unix 特有

```bash
kill -SIGTERM 1234    # 優雅終止行程
kill -SIGKILL 1234    # 強制終止（無法捕捉）
kill -SIGSTOP 1234    # 暫停行程
```

```c
// 註冊訊號處理器
signal(SIGINT, handler);            // Ctrl+C
struct sigaction sa = { .sa_handler = handler };
sigaction(SIGTERM, &sa, NULL);
```

| 訊號 | 編號 | 預設行為 | 用途 |
|------|------|----------|------|
| SIGHUP | 1 | 終止 | 終端機斷線 / 重新載入設定 (daemon) |
| SIGINT | 2 | 終止 | Ctrl+C |
| SIGQUIT | 3 | Core dump | Ctrl+\ |
| SIGKILL | 9 | 終止（不能捕捉） | 強制殺行程 |
| SIGTERM | 15 | 終止 | 標準優雅終止請求 |
| SIGSTOP | 19 | 暫停 | Ctrl+Z |
| SIGCHLD | 17 | 忽略 | Child 結束通知 |

> **Windows 無 POSIX Signal**，類比機制為 **APC (Asynchronous Procedure Call)** 與 **Event Objects**。

### Socket（通訊端）

跨機器 IPC，也支援本機通訊。

```
┌────────┐                    ┌────────┐
│ Process │── Internet Socket──│ Process │  (TCP/UDP, any hosts)
│   A    │                    │   B    │
└────────┘                    └────────┘

┌────────┐                    ┌────────┐
│ Process │── Unix Domain ────│ Process │  (本機 only, 更快)
│   A    │     Socket        │   B    │
└────────┘                    └────────┘
```

```python
# Python — Unix Domain Socket (本機 IPC)
import socket
s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
s.bind("/tmp/myapp.sock")
s.listen(1)
```

### IPC 效能比較

| 方法 | 延遲（大約） | 吞吐量 | 適用情境 |
|------|-------------|--------|----------|
| Shared Memory | ~50 ns | 數 GB/s | 高頻率大量資料交換 |
| Unix Socket | ~1 μs | 數 GB/s | 本機 client-server |
| Pipe | ~2 μs | 數百 MB/s | 簡單單向資料流 |
| TCP Socket (loopback) | ~5 μs | 數百 MB/s | 跨機器相容 |
| Signal | ~1 μs | 極低 | 事件通知（少量資料） |
| D-Bus | ~100 μs | 數 MB/s | Linux 桌面服務 |
| Windows Named Pipe | ~5 μs | 數百 MB/s | Windows 本機/網路 |

---

## /proc 檔案系統（Linux）

`/proc` 是虛擬檔案系統，以檔案形式呈現核心行程資料。

```bash
# 常用 /proc 查詢
cat /proc/cpuinfo           # CPU 資訊
cat /proc/meminfo           # 記憶體資訊
cat /proc/loadavg           # 系統負載
ls /proc/<pid>/             # 特定行程資訊
cat /proc/<pid>/status      # 行程狀態、記憶體用量
cat /proc/<pid>/maps        # 記憶體映射
ls /proc/<pid>/fd/          # 已開啟的檔案描述符
cat /proc/<pid>/cmdline     # 啟動命令
```

### `/proc/<pid>/status` 範例

```
Name:   nginx
Pid:    1234
PPid:   1
State:  S (sleeping)
VmRSS:  10240 kB           # 實際實體記憶體
VmSize: 256000 kB          # 虛擬記憶體
Threads: 1
FDSize: 64
```

> Windows 類比：工作管理員、`GetProcessMemoryInfo()`、`WMI Win32_Process`

---

## 跨平台比較表

| 項目 | Linux | Windows |
|------|-------|---------|
| **Process 結構** | `task_struct`（樹狀） | `EPROCESS`（無嚴格父子樹） |
| **建立方式** | `fork()` / `fork + exec` | `CreateProcess()` |
| **Thread** | `clone()` → 可選分享程度 | `CreateThread()` / `_beginthreadex()` |
| **輕量行程** | `fork()` 即輕量（COW） | `CreateProcess` 較重 |
| **IPC 偏好** | Unix Socket / Pipe / Signal | Named Pipe / COM / MMF |
| **行程資訊** | `/proc/<pid>/` | Task Manager / WMI / `Process Hacker` |
| **Zombie** | 有（需 parent wait） | 無（自動 cleanup） |
| **排程器** | CFS / EEVDF | Priority-based Multi-level Queue |
| **即時支援** | RT priority (0–99) + cgroups | 高優先權類別 (REALTIME_PRIORITY_CLASS) |
| **容器隔離** | cgroup + namespace | Job Object + Hyper-V Container |
| **Daemon / Service** | systemd unit | Windows Service (`sc.exe`) |

---

## 實用指令一覽

### Linux / macOS（Unix-like）

```bash
ps aux                     # 列出所有行程
ps -ef --forest            # 樹狀行程結構
top -o %CPU                # 即時行程監控（依 CPU）
htop                       # 增強版 top
pstree                     # 行程樹
kill -9 <PID>              # 強制終止
kill -15 <PID>             # 優雅終止
nice -n 10 ./program       # 調整優先權啟動
renice 10 <PID>            # 調整已執行行程優先權
strace -p <PID>            # 追蹤系統呼叫
lsof -p <PID>              # 列出行程開啟的檔案
cat /proc/<PID>/status     # Linux 行程詳細資訊
```

### Windows

```powershell
Get-Process                            # 列出所有行程
Get-Process -Name "notepad" | Stop-Process  # 終止行程
Start-Process notepad.exe -WindowStyle Hidden  # 啟動行程
tasklist /FO LIST                      # 行程列表
taskkill /F /PID 1234                  # 強制終止
wmic process where "name='notepad.exe'" call terminate
Get-Process | Sort-Object CPU -Descending | Select -First 5
# 使用 WMI 取得詳細資訊
Get-WmiObject Win32_Process | Select Name, ProcessId, WorkingSetSize
```

---

## 參考資料

- [Linux Kernel — `task_struct` definition](https://elixir.bootlin.com/linux/latest/source/include/linux/sched.h)
- [Linux CFS Scheduler Documentation](https://www.kernel.org/doc/html/latest/scheduler/sched-design-CFS.html)
- [Windows Internals, Part 1 (Processes, Threads)](https://docs.microsoft.com/en-us/sysinternals/learn/windows-internals)
- [POSIX.1 IPC](https://pubs.opengroup.org/onlinepubs/9699919799/)
- [IBM — Unix vs Windows Process Models](https://www.ibm.com/docs/en/zos/2.4.0?topic=management-process-model)
