# 家目錄 (Home Directory) 跨平台分析

> **適用讀者**: 人類開發者 & AI Agents
> **標籤**: `#filesystem` `#home-directory` `#cross-platform` `#posix` `#windows`
> **最後更新**: 2026-06-14

---

## 核心概念

**家目錄（Home Directory）** 是多使用者作業系統中，每個使用者專屬的個人檔案空間，用於存放：

- 個人文件與檔案
- 應用程式設定（dotfiles, config）
- 快取與暫存資料
- 套件管理員全域使用者安裝檔

核心設計目標：**隔離性**（使用者互不干擾）與**安全性**（權限管控）。

---

## Linux

| 項目 | 說明 |
|------|------|
| **標準路徑** | `/home/<username>`（root 為 `/root`） |
| **環境變數** | `$HOME`, `~`（Shell 縮寫） |
| **標準規範** | [FHS](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) + [XDG Base Directory](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) |
| **權限預設** | `700`（`drwx------`） — 僅擁有者可讀寫執行 |
| **查詢指令** | `echo $HOME` · `cd ~` · `getent passwd $(whoami) \| cut -d: -f6` |

### 常見子目錄

| 路徑 | 用途 | 對應規範 |
|------|------|----------|
| `~/Documents` | 文件 | XDG |
| `~/Downloads` | 下載 | XDG |
| `~/Desktop` | 桌面 | XDG |
| `~/.config` | 應用程式設定（dotfiles） | XDG_CONFIG_HOME |
| `~/.local/share` | 應用程式共用資料 | XDG_DATA_HOME |
| `~/.cache` | 應用程式快取（可清除） | XDG_CACHE_HOME |
| `~/.ssh` | SSH 金鑰與設定 | OpenSSH |
| `~/.gnupg` | GPG 金鑰 | GnuPG |

### 特殊情境

| 情境 | 說明 |
|------|------|
| **NFS 網路家目錄** | 企業環境透過 NFS 掛載遠端家目錄，便於集中管理與遷移 |
| **容器環境（Docker）** | 預設無家目錄或為 `/root`；多透過 volume mount 掛入 |
| **嵌入式系統** | 家目錄可能不存在或僅用 `/tmp` |
| **WSL** | Windows 上的 Linux 子系統，家目錄為 `/home/<user>`，可存取 Windows 檔案系統透過 `/mnt/c/Users/<user>` |

### XDG Base Directory 速查

```bash
# 預設值一覽
echo "${XDG_CONFIG_HOME:-$HOME/.config}"
echo "${XDG_DATA_HOME:-$HOME/.local/share}"
echo "${XDG_CACHE_HOME:-$HOME/.cache}"
echo "${XDG_STATE_HOME:-$HOME/.local/state}"
```

---

## macOS（Apple）

| 項目 | 說明 |
|------|------|
| **標準路徑** | `/Users/<username>`（root 為 `/var/root`） |
| **環境變數** | `$HOME`, `~` |
| **使用者介面** | Finder 高度整合，家目錄在側邊欄預設顯示 |
| **查詢指令** | `echo $HOME` · `cd ~` · `dscl . read /Users/$(whoami) NFSHomeDirectory` |

### 常見子目錄

| 路徑 | 用途 |
|------|------|
| `~/Desktop` | 桌面 |
| `~/Documents` | 文件 |
| `~/Downloads` | 下載 |
| `~/Movies` | 影片 |
| `~/Music` | 音樂（iTunes / Apple Music） |
| `~/Pictures` | 圖片（Photos 圖庫） |
| `~/Library` | 應用程式設定、快取、偏好設定（隱藏） |
| `~/Applications` | 使用者層級安裝的 App |

> **注意**：macOS 的 `/home` 目錄存在但通常不使用，保留給傳統 Unix 相容性。

### 特殊機制

| 機制 | 說明 |
|------|------|
| **iCloud 同步** | `~/Library/Mobile Documents` 與 iCloud Drive 同步桌面與文件 |
| **Network Home（企業）** | 透過 Directory Service（OD / AD）掛載遠端家目錄 |
| **FileVault 加密** | 家目錄全磁碟加密（XTS-AES-128） |
| **Library 隱藏** | `~/Library` 預設隱藏，透過 `chflags nohidden ~/Library` 可顯示 |

### macOS vs Linux 差異

```
macOS:
  ~/Library/Preferences          → 應用偏好設定 (plist)
  ~/Library/Application Support  → 應用資料
  ~/Library/Caches               → 快取
  ~/Library/Logs                 → 日誌

Linux (XDG):
  ~/.config                      → 設定
  ~/.local/share                 → 應用資料
  ~/.cache                       → 快取
```

---

## Windows

| 項目 | 說明 |
|------|------|
| **主要路徑** | `C:\Users\<username>`（即 `%USERPROFILE%`） |
| **環境變數** | `%USERPROFILE%` · `%HOMEDRIVE%` + `%HOMEPATH%` · `%HOMESHARE%`（網路） |
| **PowerShell 變數** | `$env:USERPROFILE` |
| **權限預設** | 僅擁有者 + Administrators 群組可完全控制 |
| **查詢指令** | `echo %USERPROFILE%` (CMD) · `$env:USERPROFILE` (PowerShell) |

> **注意**：Windows 預設**無 `$HOME`** 環境變數。PowerShell 中可透過 `$env:USERPROFILE` 取得。

### 常見子目錄

| 路徑 | 用途 | 可見性 |
|------|------|--------|
| `Desktop` | 桌面 | 顯示 |
| `Documents` | 文件 | 顯示 |
| `Downloads` | 下載 | 顯示 |
| `Pictures` | 圖片 | 顯示 |
| `Music` | 音樂 | 顯示 |
| `Videos` | 影片 | 顯示 |
| `AppData\Roaming` | 應用程式設定（隨 Profile 漫遊） | 隱藏 |
| `AppData\Local` | 應用程式本機資料（不漫遊） | 隱藏 |
| `AppData\LocalLow` | 低權限應用程式資料 | 隱藏 |
| `AppData\Local\Temp` | 暫存檔 | 隱藏 |

### 企業功能

| 功能 | 說明 |
|------|------|
| **Roaming Profile** | 使用者設定與檔案隨登入的電腦自動同步（透過 AD） |
| **Known Folder Redirection (KFR)** | 將 Desktop、Documents 等重新導向至網路磁碟機或 OneDrive |
| **OneDrive Known Folder Move** | 同步備份 Desktop、Documents、Pictures 至 OneDrive |
| **Folder Redirection GPO** | 群組原則集中管理資料夾路徑 |
| **AppData Roaming vs Local** | Roaming 隨 Profile 同步，Local 僅留在本機 |

### Windows 路徑對照

| 語義 | Windows | Linux 對應 |
|------|---------|-----------|
| 使用者設定 | `%APPDATA%`（= `AppData\Roaming`） | `~/.config` |
| 本機資料 | `%LOCALAPPDATA%`（= `AppData\Local`） | `~/.local/share` |
| 快取 | `%LOCALAPPDATA%\Temp` | `~/.cache` |
| 暫存 | `%TEMP%` | `/tmp` |

---

## 跨平台比較表

| 項目 | Linux | macOS | Windows |
|------|-------|-------|---------|
| **主要路徑** | `/home/<user>` | `/Users/<user>` | `C:\Users\<user>` (`%USERPROFILE%`) |
| **root / 系統管理員** | `/root` | `/var/root` | `C:\Windows\System32\config\systemprofile` |
| **環境變數** | `$HOME`, `~` | `$HOME`, `~` | `%USERPROFILE%`, `%HOMEDRIVE%%HOMEPATH%` |
| **POSIX 相容** | 原生 | 原生 | 無（WSL/Cygwin 除外） |
| **區分大小寫** | 是 | 否（預設 APFS 可選） | 否（可選啟用） |
| **標準化程度** | 高（FHS + XDG） | 中 | 中低 |
| **企業支援** | NFS, LDAP | Directory Service (OD/AD) | Active Directory + Roaming |
| **權限模型** | UNIX rwx + ACL | UNIX rwx + ACL | NTFS ACL |
| **雲端整合** | 無標準 | iCloud | OneDrive |

---

## 開發者指南

### 跨平台取得家目錄

```python
# Python — 推薦
from pathlib import Path
home = Path.home()                     # 跨平台
print(home)                            # e.g. /home/user 或 C:\Users\user
```

```javascript
// Node.js
const os = require('os');
console.log(os.homedir());             // 跨平台

// 或
console.log(process.env.HOME || process.env.USERPROFILE);
```

```rust
// Rust
println!("{}", std::env::var("HOME").unwrap_or_else(|_| {
    std::env::var("USERPROFILE").unwrap()
}));
```

```powershell
# PowerShell
$home = [Environment]::GetFolderPath('UserProfile')
# 或直接使用 $HOME (PowerShell 自動變數)
```

```go
// Go
import "os"
home, _ := os.UserHomeDir()
```

### 路徑組裝最佳實踐

```python
# ✅ 正確 — 跨平台
from pathlib import Path
config_dir = Path.home() / ".config" / "myapp"

# ❌ 錯誤 — 假設 Linux
config_dir = f"/home/{username}/.config/myapp"

# ❌ 錯誤 — 假設 Windows
config_dir = f"C:\\Users\\{username}\\AppData\\Roaming\\myapp"
```

### 常見陷阱

| 陷阱 | 說明 | 解法 |
|------|------|------|
| **硬編碼路徑** | 寫死 `/home/user` 或 `C:\Users\xxx` | 使用 `Path.home()` 或 `os.path.expanduser("~")` |
| **Windows 無 `$HOME`** | 許多 Unix 工具在 Windows 失效 | 使用 `%USERPROFILE%` 或程式語言標準 API |
| **路徑長度限制** | Windows 傳統 MAX_PATH=260 | 使用 `\\?\` 前綴或啟用長路徑支援 |
| **大小寫敏感** | Linux 區分大小寫，macOS/Windows 不區分 | 假設不區分，永不依賴大小寫區別路徑 |
| **Windows 反斜線** | 字串中 `\u` 等被視為跳脫 | 使用 raw string (`r"C:\Users"`) 或 `Path()` 物件 |
| **同步衝突** | iCloud/OneDrive 同步中檔案可能鎖定 | 加入重試邏輯，避免頻繁寫入同步資料夾 |
| **備份策略** | 家目錄包含大量 cache/temp 不應備份 | 區分持久 vs 可再生資料，排除 `AppData\Local\Temp`, `.cache` |

### 跨平台配置路徑建議

| 用途 | Linux (XDG) | macOS | Windows |
|------|-------------|-------|---------|
| 使用者設定 | `$XDG_CONFIG_HOME/myapp/` | `~/Library/Preferences/myapp/` | `%APPDATA%\myapp\` |
| 使用者資料 | `$XDG_DATA_HOME/myapp/` | `~/Library/Application Support/myapp/` | `%APPDATA%\myapp\` |
| 快取 | `$XDG_CACHE_HOME/myapp/` | `~/Library/Caches/myapp/` | `%LOCALAPPDATA%\myapp\cache\` |
| 暫存 | `/tmp/myapp/` | `/tmp/myapp/` | `%TEMP%\myapp\` |

---

## 參考資料

- [Linux FHS 3.0 — Home Directories](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s08.html)
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html)
- [Apple File System Programming Guide](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html)
- [Microsoft — Known Folders](https://docs.microsoft.com/en-us/windows/win32/shell/known-folders)
- [Microsoft — Manage Roaming Profiles](https://docs.microsoft.com/en-us/windows-server/storage/folder-redirection/deploy-folder-redirection)
