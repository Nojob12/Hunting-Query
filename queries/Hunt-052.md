# Hunt-052

## クエリ1: Lateral Movement - Client Side (PowerShell Remoting / WMI)

- **概要**: リモートホストへの横展開を発見する(実行元クライアント側)
- **条件**: コマンドラインに以下のいずれかを含む
  - `Enter-PSSession`
  - `New-PSSession`
  - `Invoke-Command`
  - `PSSession`
  - `-ComputerName`
  - `-Session`
  - `Invoke-CimMethod -Class Win32_Process -Name Create`
  - `Invoke-CimMethod -ClassName Win32_Process -MethodName Create`
  - `New-CimSession -ComputerName`
  - `wmic /node`
  - `process call create`
- **MITRE**: T1021.006 (Windows Remote Management), T1047 (WMI)
- **期間**: 2026/11/01 00:00:00 〜 2026/11/07 23:59:59 (UTC)
- **Table**: DeviceProcessEvents
- **備考**: "-ComputerName" / "-Session" 単体は正規の管理スクリプトでも多用されるため、ノイズが多い場合は除外条件(管理サーバ・運用アカウント等)を追加すること

### KQL

```kql
let StartTime = datetime(2026-11-01 00:00:00);   // UTC
let EndTime   = datetime(2026-11-07 23:59:59.9999999);   // UTC (23:59:59台を含む)
DeviceProcessEvents
| where Timestamp between (StartTime .. EndTime)
| where ProcessCommandLine has_any ("Enter-PSSession", "New-PSSession", "Invoke-Command",
                                    "PSSession", "-ComputerName", "-Session",
                                    "New-CimSession", "wmic", "call create", "Invoke-CimMethod")
| extend Cmd = tolower(ProcessCommandLine)
| extend MatchedIndicator = case(
    Cmd has "enter-pssession",                                                       "Enter-PSSession",
    Cmd has "new-pssession",                                                         "New-PSSession",
    Cmd has "invoke-command",                                                        "Invoke-Command",
    Cmd matches regex @"invoke-cimmethod\s.*-class\s+win32_process\s.*-name\s+create",            "Invoke-CimMethod -Class Win32_Process -Name Create",
    Cmd matches regex @"invoke-cimmethod\s.*-classname\s+win32_process\s.*-methodname\s+create",  "Invoke-CimMethod -ClassName Win32_Process -MethodName Create",
    Cmd matches regex @"new-cimsession\s.*-computername",                            "New-CimSession -ComputerName",
    Cmd matches regex @"wmic(\.exe)?\W.*/node\s*:",                                  "wmic /node",
    Cmd matches regex @"process\s+call\s+create",                                    "process call create",
    Cmd has "pssession",                                                             "PSSession",
    Cmd has "-computername",                                                         "-ComputerName",
    Cmd matches regex @"\s-session\b",                                               "-Session",
    "")
| where isnotempty(MatchedIndicator)
| project Timestamp, DeviceName, DeviceId, AccountDomain, AccountName,
          MatchedIndicator, FileName, ProcessCommandLine,
          InitiatingProcessFileName, InitiatingProcessCommandLine, ReportId
| order by Timestamp desc
```

## クエリ2: Lateral Movement - Remote Server Side (WinRM / WMI)

- **概要**: リモートホストへの横展開を発見する(実行先リモートサーバ側)
- **条件**:
  - 親プロセスが `wsmprovhost.exe` または `WmiPrvSE.exe`
  - かつ、子プロセスが以下のいずれか
    - `cmd.exe` / `powershell.exe` / `pwsh.exe` / `net.exe` / `whoami.exe`
    - `sc.exe` / `schtasks.exe` / `rundll32.exe` / `certutil.exe`
- **MITRE**: T1021.006 (Windows Remote Management), T1047 (WMI)
- **期間**: 2026/11/01 00:00:00 〜 2026/11/07 23:59:59 (UTC)
- **Table**: DeviceProcessEvents

### KQL

```kql
let StartTime = datetime(2026-11-01 00:00:00);   // UTC
let EndTime   = datetime(2026-11-07 23:59:59.9999999);   // UTC (23:59:59台を含む)
let ParentProcs = dynamic(["wsmprovhost.exe", "wmiprvse.exe"]);
let ChildProcs  = dynamic(["cmd.exe", "powershell.exe", "pwsh.exe", "net.exe", "whoami.exe",
                           "sc.exe", "schtasks.exe", "rundll32.exe", "certutil.exe"]);
DeviceProcessEvents
| where Timestamp between (StartTime .. EndTime)
| where InitiatingProcessFileName in~ (ParentProcs)
| where FileName in~ (ChildProcs)
| extend RemoteMethod = iff(InitiatingProcessFileName =~ "wsmprovhost.exe", "WinRM/PSRemoting", "WMI")
| project Timestamp, DeviceName, DeviceId, RemoteMethod,
          AccountDomain, AccountName, LogonId,
          InitiatingProcessFileName, InitiatingProcessCommandLine,
          FileName, ProcessCommandLine, SHA256, ReportId
| order by Timestamp desc
```
