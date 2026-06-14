# 檔案系統層級（File System Hierarchy）跨平台分析

> **適用讀者**: 人類開發者 & AI Agents
> **標籤**: `#filesystem` `#hierarchy` `#fhs` `#directory-structure` `#cross-platform`
> **最後更新**: 2026-06-14

---

## 核心概念

**目錄階層（Directory Hierarchy）** 是作業系統組織檔案與目錄的樹狀結構，定義了系統檔案、使用者檔案、設定檔、暫存檔等應放置的位置。

```
        ┌────┐
        │  / │       Root — 根目錄
        └─┬──┘
     ┌────┼────┬────┬────┬────┐
     ▼    ▼    ▼    ▼    ▼    ▼
   /bin /etc /home /tmp /usr /var ...
```

---

## Linux：Filesystem Hierarchy Standard (FHS)

FHS 是 Linux 目錄結構的標準規範（[FHS 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)）。

### 頂層目錄一覽

| 目錄 | 用途 | 重要程度 |
|------|------|----------|
| `/bin` | 使用者可執行的基本指令（cat, ls, cp） | ⭐ 必須 |
| `/boot` | 開機載入器與核心檔案（vmlinuz, initrd） | ⭐ 必須 |
| `/dev` | 裝置檔案（sda, tty, null） | ⭐ 必須 |
| `/etc` | 系統設定檔（純文字） | ⭐ 必須 |
| `/home` | 使用者家目錄 | ⭐ 必須 |
| `/lib` | 共用函式庫（for /bin 與 /sbin） | ⭐ 必須 |
| `/media` | 可移除媒體掛載點（USB, CD-ROM） | 推薦 |
| `/mnt` | 暫時掛載點 | 推薦 |
| `/opt` | 第三方套件安裝目錄 | 推薦 |
| `/proc` | 虛擬檔案系統—行程與核心資訊 | ⭐ 必須 |
| `/root` | root 使用者家目錄 | 推薦 |
| `/run` | 執行時期資料（PID 檔案、socket） | ⭐ 必須 |
| `/sbin` | 系統管理指令（fdisk, mount, init） | ⭐ 必須 |
| `/srv` | 服務資料（HTTP, FTP） | 選擇 |
| `/sys` | 虛擬檔案系統—核心裝置/驅動資訊 | ⭐ 必須 |
| `/tmp` | 全域暫存檔（重開機後不一定保留） | ⭐ 必須 |
| `/usr` | 使用者應用程式與資料（第二層級） | ⭐ 必須 |
| `/var` | 變動資料（log, spool, cache） | ⭐ 必須 |

### 目錄樹結構圖

```
/ (root)
├── bin/           → /usr/bin/ (現代發行版為 symlink)
├── boot/
│   ├── vmlinuz-*      # Linux 核心
│   ├── initrd.img-*   # 初始 Ramdisk
│   └── grub/          # GRUB bootloader 設定
├── dev/
│   ├── sda             # SCSI/SATA 硬碟
│   ├── tty*            # 終端機裝置
│   ├── null            # 空裝置 (丟棄一切)
│   ├── random          # 隨機數產生器
│   └── shm/            # Shared Memory (tmpfs)
├── etc/
│   ├── passwd          # 使用者帳號資料庫
│   ├── shadow          # 加密密碼 (root only)
│   ├── fstab           # 檔案系統掛載表
│   ├── hosts           # 主機名稱解析
│   ├── resolv.conf     # DNS 設定
│   ├── nginx/          # Nginx 設定
│   ├── ssh/            # SSH 伺服器設定
│   └── systemd/        # systemd 單元設定
├── home/
│   └── <username>/
│       ├── .config/
│       ├── .local/
│       └── Documents/
├── proc/               # 虛擬檔案系統
│   ├── <pid>/          # 行程資訊
│   ├── cpuinfo
│   ├── meminfo
│   └── uptime
├── sys/                # 虛擬檔案系統 (sysfs)
│   ├── class/net/      # 網路裝置
│   ├── block/          # 區塊裝置
│   ├── devices/        # 裝置拓撲
│   └── power/          # 電源管理
├── usr/                # Unix System Resources
│   ├── bin/            # 使用者指令
│   ├── lib/            # 函式庫
│   ├── include/        # C 標頭檔
│   ├── share/          # 架構無關資料 (man, icons, locale)
│   ├── local/          # 本機編譯安裝的軟體
│   │   ├── bin/
│   │   ├── lib/
│   │   └── share/
│   └── src/            # 核心原始碼 (可選)
├── var/
│   ├── log/
│   │   ├── syslog     # 系統日誌
│   │   └── auth.log   # 認證日誌
│   ├── spool/         # 列印/郵件佇列
│   ├── cache/         # 應用程式快取
│   ├── tmp/           # 重開機後保留的暫存
│   └── lib/           # 變動資料庫
└── tmp/               # 全域暫存 (777, sticky bit)
```

### 現代 FHS 趨勢：合併 bin/lib 至 /usr

許多現代 Linux 發行版將 `/bin`, `/sbin`, `/lib` 符號連結至 `/usr` 下的對應目錄：

```
/bin  → /usr/bin
/sbin → /usr/bin
/lib  → /usr/lib
/lib64 → /usr/lib64
```

**原因**：簡化系統結構，減少 initramfs 與 rootfs 所需分區數量。

### FHS 目錄類型分類

#### 靜態 vs 變動

```
         靜態（不變）        變動（內容改變）
可分享   /usr, /opt          /var/mail, /var/spool
不可分享  /etc, /boot         /var/run, /var/lock
```

#### 允許在不同分割區 / 掛載點

```bash
# 常見的分割規劃
/dev/sda1  /         20 GB   # 根目錄
/dev/sda2  /home     100 GB  # 使用者資料獨立分割區
/dev/sda3  /var      10 GB   # 避免 log 填滿根目錄
/dev/sda4  swap      8 GB    # 交換分割區
```

---

## macOS：Apple 自訂層級

### 頂層目錄

| 目錄 | 用途 |
|------|------|
| `/` | 根目錄 |
| `/Applications` | 系統層級應用程式 |
| `/System` | Apple 系統軟體（唯讀，SIP 保護） |
| `/Library` | 系統層級資源、設定、快取 |
| `/Users` | 使用者家目錄 |
| `/Volumes` | 磁碟與可移除媒體掛載點 |
| `/Network` | 網路掛載點 |
| `/cores` | Core dump 檔案 |
| `/opt` | Unix 相容性（第三方套件） |
| `/private` | Unix 子系統內部（`/etc`, `/var`, `/tmp` 實際位置） |

### macOS 獨特結構

```
/ (root)
├── Applications/       # App Store 與手動安裝的 App
├── System/
│   └── Library/        # Apple 系統架構 (唯讀)
│       ├── CoreServices/   # 核心服務 (Finder, Dock)
│       ├── Frameworks/     # 系統 Framework
│       └── Extensions/     # Kernel extensions (kext)
├── Library/            # 系統層級共用
│   ├── Application Support/
│   ├── Caches/
│   ├── Preferences/
│   ├── Logs/
│   └── LaunchDaemons/  # 系統服務 plist
├── Users/
│   └── <username>/
│       ├── Desktop/
│       ├── Documents/
│       ├── Downloads/
│       ├── Library/         # 使用者層級設定
│       │   ├── Application Support/
│       │   ├── Preferences/
│       │   ├── Caches/
│       │   ├── Safari/
│       │   └── Keychains/
│       ├── Movies/
│       ├── Music/
│       └── Pictures/
├── Volumes/            # 掛載點
├── Network/            # 網路位置
├── cores/              # Core dump
├── private/            # Unix 子系統實際位置
│   ├── etc/            → /etc (symlink)
│   ├── tmp/            → /tmp (symlink)
│   └── var/            → /var (symlink)
└── opt/                # 第三方 Unix 套件 (Homebrew)
    └── homebrew/
```

### macOS 獨特機制

| 機制 | 說明 |
|------|------|
| **SIP (System Integrity Protection)** | 保護 `/System`, `/bin`, `/sbin`, `/usr` 不被修改（即使 root） |
| **Sealed System Volume (SSV)** | macOS 11+ 系統磁碟區為唯讀且加密簽章驗證 |
| **Firmlink** | macOS 11+ 的混合連結，允許 `/System` 唯讀但特定路徑可寫 |
| **Library 目錄分散** | `~/Library`（使用者層級）、`/Library`（系統層級）、`/System/Library`（唯讀核心） |
| **Dynamic Linker** | `dyld` 取代傳統 ld.so，使用 `DYLD_LIBRARY_PATH` |

### 對照：Linux FHS vs macOS

| Linux | macOS | 說明 |
|-------|-------|------|
| `/etc` | `/private/etc`（symlink） | 系統設定 |
| `/var/log` | `/private/var/log` | 系統日誌 |
| `/tmp` | `/private/tmp` | 全域暫存 |
| `/usr/bin` | `/usr/bin` | 共用指令 |
| `/lib` | `/usr/lib` | 函式庫 |

---

## Windows：磁碟機與 Known Folders

### 磁碟機架構

Windows 沒有單一根目錄（/），而是以**磁碟機代號（Drive Letter）** 為根：

```
C:\                    # 系統磁碟
D:\                    # 資料磁碟 / 光碟機
\\Server\Share         # 網路磁碟（UNC 路徑）
\\?\C:\                # 長路徑前綴（突破 MAX_PATH）
```

### Windows 系統目錄結構

```
C:\
├── Windows\                   # 系統目錄
│   ├── System32\              # 64-bit 系統檔案、DLL、核心
│   │   ├── drivers\           # 驅動程式 (.sys)
│   │   ├── config\            # 系統設定 (SAM, SECURITY, SOFTWARE)
│   │   ├── winevt\Logs\       # Windows Event Log
│   │   └── Tasks\             # 排程工作
│   ├── SysWOW64\              # 32-bit 相容層 DLL
│   ├── Temp\                  # 系統暫存
│   ├── Minidump\              # 當機轉儲
│   └── Globalization\         # 國際化資源
├── Program Files\             # 64-bit 應用程式安裝目錄
│   └── <Application>\
├── Program Files (x86)\       # 32-bit 應用程式安裝目錄
├── ProgramData\               # 系統層級應用程式資料
│   ├── Microsoft\
│   └── <Application>\
├── Users\                     # 使用者家目錄
│   ├── Default\               # 預設使用者設定檔範本
│   ├── Public\                # 公用資料夾
│   └── <username>\
│       ├── Desktop\
│       ├── Documents\
│       ├── Downloads\
│       ├── AppData\           # 應用程式資料（隱藏）
│       │   ├── Local\         # 本機資料（不漫遊）
│       │   │   └── Temp\      # 使用者暫存
│       │   ├── LocalLow\      # 低權限應用程式資料
│       │   └── Roaming\       # 隨 Profile 同步的設定
│       ├── OneDrive\          # 雲端同步目錄
│       └── NTUSER.DAT         # 使用者 Registry（登錄檔）
├── Boot\                      # 開機設定
├── System Volume Information\ # 系統還原與 VSS 資訊（隱藏）
└── $Recycle.Bin\              # 資源回收筒
```

### Windows 核心路徑 vs 環境變數

| 語義路徑 | 環境變數 | 實際範例 |
|----------|---------|----------|
| 使用者目錄 | `%USERPROFILE%` | `C:\Users\steven` |
| 應用程式資料 | `%APPDATA%` | `C:\Users\steven\AppData\Roaming` |
| 本機資料 | `%LOCALAPPDATA%` | `C:\Users\steven\AppData\Local` |
| 系統目錄 | `%SystemRoot%` | `C:\Windows` |
| 系統 32-bit | `%SystemRoot%\System32` | `C:\Windows\System32` |
| 暫存 | `%TEMP%` | `C:\Users\steven\AppData\Local\Temp` |
| 程式檔案 | `%ProgramFiles%` | `C:\Program Files` |
| 公用文件 | `%PUBLIC%` | `C:\Users\Public` |
| 桌面 | `%OneDriveDesktop%` | 重導向後的桌面路徑 |

### Windows 特殊機制

| 機制 | 說明 |
|------|------|
| **Registry** | 取代大量 INI/config 檔案，集中於 `C:\Windows\System32\config\` |
| **Known Folder Redirection (KFR)** | 將 Desktop、Documents 等重新導向至其他路徑 |
| **NTFS Junction / Symbolic Link** | `mklink /J`（junction）、`mklink`（symlink，需開發者模式） |
| **Shortcut (.lnk)** | 指向檔案或目錄的指標（非 symlink，僅 shell 層） |
| **Volume Shadow Copy (VSS)** | 檔案層級的歷史快照，位於 `System Volume Information` |
| **ACL 權限** | NTFS 權限繼承，比 Unix rwx 精細 |
| **長路徑支援** | Windows 10 1607+ 可啟用 `\\?\` 繞過 260 字元限制 |

### Known Folder 對應程式語言

```python
# Python — Windows Known Folders
import ctypes
from ctypes import wintypes

# CSIDL / KNOWNFOLDERID 為 GUID
# 可透過 pywin32 或 ctypes 取得
# 例如 KnownFolders 中的 FOLDERID_RoamingAppData
```

```csharp
// C#
string appData = Environment.GetFolderPath(
    Environment.SpecialFolder.ApplicationData
);  // → C:\Users\steven\AppData\Roaming

string localAppData = Environment.GetFolderPath(
    Environment.SpecialFolder.LocalApplicationData
);  // → C:\Users\steven\AppData\Local
```

```powershell
# PowerShell
[Environment]::GetFolderPath('ApplicationData')
[Environment]::GetFolderPath('LocalApplicationData')
[Environment]::GetFolderPath('MyDocuments')
[Environment]::GetFolderPath('Desktop')
```

---

## 跨平台比較表

### 語義對照

| 語義 | Linux (FHS) | macOS | Windows |
|------|-------------|-------|---------|
| **根目錄** | `/` | `/` | `C:\`（無單一根） |
| **使用者家目錄** | `/home/<user>` | `/Users/<user>` | `C:\Users\<user>` |
| **系統指令** | `/usr/bin`, `/bin` | `/usr/bin` | `C:\Windows\System32` |
| **系統設定** | `/etc` | `/etc`（→`/private/etc`） | Registry + `%SystemRoot%\System32\config` |
| **暫存** | `/tmp` | `/tmp`（→`/private/tmp`） | `%TEMP%` |
| **應用設定** | `~/.config` | `~/Library/Preferences` | `%APPDATA%` |
| **應用資料** | `~/.local/share` | `~/Library/Application Support` | `%APPDATA%` |
| **快取** | `~/.cache` | `~/Library/Caches` | `%LOCALAPPDATA%` |
| **日誌** | `/var/log` | `/Library/Logs` | `C:\Windows\System32\winevt\Logs` |
| **可移除媒體** | `/media` 或 `/mnt` | `/Volumes` | 磁碟機代號 (`D:`, `E:`) |
| **套件管理** | `/usr/lib/<pkg>` | 依套件管理員不同 | `%ProgramFiles%` |
| **全域共用設定** | `/etc` | `/Library/Preferences`, `/Library/Application Support` | `%ProgramData%` |

### 結構特性對照

| 特性 | Linux | macOS | Windows |
|------|-------|-------|---------|
| **根結構** | 單一目錄樹 (/) | 單一目錄樹 (/) | 多磁碟機 (C:, D:, …) |
| **路徑分隔** | `/` | `/` | `\` |
| **大小寫敏感** | 是（預設 ext4） | 否（APFS 可選） | 否（NTFS 可選目錄級） |
| **設定檔格式** | 純文字 (INI, TOML, YAML) | plist (二進位/XML) | Registry + 純文字 |
| **隱藏檔標記** | 檔名以 `.` 開頭 | 檔名以 `.` 開頭 | `FILE_ATTRIBUTE_HIDDEN` |
| **符號連結** | symlink (ln -s) | symlink (ln -s), alias | `mklink` (需開發者模式) |
| **標準化程度** | 高（FHS 規範） | 中高（Apple 維護） | 中低（各版本差異大） |

---

## 開發者指南

### 跨平台檔案路徑最佳實踐

```python
# ✅ 正確 — 使用 pathlib
from pathlib import Path

# 家目錄
home = Path.home()

# 組合路徑
config_dir = home / ".config" / "myapp"
log_dir = home / ".local" / "share" / "myapp" / "logs"

# 套件資源 (for Python packages)
from importlib.resources import files
```

```rust
// Rust — 使用 dirs crate 或 std
use std::path::PathBuf;

fn config_dir() -> PathBuf {
    // Linux: $XDG_CONFIG_HOME/myapp 或 ~/.config/myapp
    // macOS: ~/Library/Preferences/myapp
    // Windows: %APPDATA%/myapp
    dirs::config_dir()
        .unwrap_or_else(|| PathBuf::from("."))
        .join("myapp")
}
```

### 在套裝軟體生命週期中的位置

```
                    Linux / macOS          Windows
使用者設定         ~/.config/myapp/       %APPDATA%\myapp\
使用者資料         ~/.local/share/myapp/  %APPDATA%\myapp\
系統設定           /etc/myapp/            %ProgramData%\myapp\
系統層級應用       /usr/local/bin/        %ProgramFiles%\myapp\
暫存               /tmp/                  %TEMP%\
```

### 路徑處理常見陷阱

| 陷阱 | 說明 | 解法 |
|------|------|------|
| **硬編碼斜線** | `"~/.config"` 在 Windows 無效 | 使用 `os.path.join()` 或 `Path()` |
| **假設 `/` 為根** | Windows 無單一目錄樹 | 多磁碟機設計需特別注意 |
| **硬編碼 `C:\Users\`** | 使用者在非 C 槽或路徑非標準 | 使用 `%USERPROFILE%` 環境變數 |
| **遺漏 `Program Files (x86)`** | 32-bit vs 64-bit 安裝目錄不同 | 使用 `%ProgramFiles%` / `%ProgramFiles(x86)%` |
| **混淆隱藏檔機制** | Linux `.` vs Windows Hidden flag | 跨平台忽略檔使用 `.gitignore` 風格 |
| **大小寫問題** | Linux 區分大小寫，其他不區分 | 永不依賴大小寫區別檔案 |

---

## 參考資料

- [Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Linux kernel documentation — sysfs](https://www.kernel.org/doc/html/latest/filesystems/sysfs.html)
- [Apple File System Programming Guide](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html)
- [macOS Sealed System Volume](https://support.apple.com/guide/security/sealed-system-volume-sec6e0c17a5f/web)
- [Microsoft — Known Folders](https://docs.microsoft.com/en-us/windows/win32/shell/known-folders)
- [Microsoft — NTFS Overview](https://docs.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)
