# Hunt-029: Consecutive Discovery / Administrative Commands

- **概要**: 管理系(探索系)コマンドを連続して実行しているホストを発見する
- **条件**: 以下のコマンド+オプションのうち、5分以内に3種類以上を実行している
  - `ipconfig /all`
  - `route print`
  - `nbtstat -n`
  - `netstat -ano`
  - `arp -a`
  - `ping HOST`
  - `tracert HOST`
  - `net view`
  - `net view \\HOST`
  - `nbtstat -a HOST`
  - `nbtstat -A IP`
  - `nslookup`
  - `Resolve-DnsName`
- **MITRE**: T1016, T1018, T1049, T1135
- **期間**: 2026/11/01 00:00:00 〜 2026/11/07 23:59:59 (UTC)
- **Table**: DeviceProcessEvents

### クエリ

```kql
let StartTime = datetime(2026-11-01 00:00:00);   // UTC
let EndTime   = datetime(2026-11-07 23:59:59.9999999);   // UTC (23:59:59台を含む)
let window     = 5m;   // 判定ウィンドウ
let threshold  = 3;    // 種類数のしきい値
let ReconCmds =
    DeviceProcessEvents
    | where Timestamp between (StartTime .. EndTime)
    | where FileName in~ ("ipconfig.exe", "route.exe", "nbtstat.exe", "netstat.exe",
                          "arp.exe", "ping.exe", "tracert.exe", "net.exe", "net1.exe",
                          "nslookup.exe", "powershell.exe", "pwsh.exe", "powershell_ise.exe")
    | extend Cmd = tolower(ProcessCommandLine)
    | extend CmdType = case(
        FileName =~ "ipconfig.exe" and Cmd matches regex @"[/\-]all\b",              "ipconfig /all",
        FileName =~ "route.exe"    and Cmd matches regex @"\bprint\b",               "route print",
        FileName =~ "netstat.exe"  and Cmd matches regex @"\s[-/](ano|aon|nao|noa|oan|ona)\b", "netstat -ano",
        FileName =~ "arp.exe"      and Cmd matches regex @"\s-a\b",                  "arp -a",
        FileName =~ "ping.exe",                                                      "ping HOST",
        FileName =~ "tracert.exe",                                                   "tracert HOST",
        FileName =~ "nbtstat.exe"  and ProcessCommandLine matches regex @"\s-n\b",   "nbtstat -n",
        FileName =~ "nbtstat.exe"  and ProcessCommandLine matches regex @"\s-a\b",   "nbtstat -a HOST",
        FileName =~ "nbtstat.exe"  and ProcessCommandLine matches regex @"\s-A\b",   "nbtstat -A IP",
        FileName in~ ("net.exe", "net1.exe") and Cmd matches regex @"\bview\s+\\\\", @"net view \\HOST",
        FileName in~ ("net.exe", "net1.exe") and Cmd matches regex @"\bview\b",      "net view",
        FileName =~ "nslookup.exe",                                                  "nslookup",
        FileName in~ ("powershell.exe", "pwsh.exe", "powershell_ise.exe")
            and Cmd has "resolve-dnsname",                                           "Resolve-DnsName",
        "")
    | where isnotempty(CmdType)
    | project Timestamp, DeviceId, DeviceName, AccountName, CmdType, ProcessCommandLine,
              InitiatingProcessFileName;
// 各イベントを起点に、その後5分以内に同一ホストで実行されたコマンドの種類数を算出(スライディングウィンドウ)
ReconCmds
| project DeviceId, WindowStart = Timestamp
| join kind=inner (ReconCmds) on DeviceId
| where Timestamp between (WindowStart .. (WindowStart + window))
| summarize CmdTypeCount = dcount(CmdType),
            CmdTypes     = make_set(CmdType),
            Commands     = make_set(ProcessCommandLine, 50),
            Accounts     = make_set(AccountName),
            ParentProcs  = make_set(InitiatingProcessFileName),
            WindowEnd    = max(Timestamp)
         by DeviceId, DeviceName, WindowStart
| where CmdTypeCount >= threshold
// 重複するウィンドウを1ホスト・1バースト単位にまとめる
| summarize arg_max(CmdTypeCount, *) by DeviceId, DeviceName, Burst = bin(WindowStart, window)
| project-away Burst
| order by CmdTypeCount desc, WindowStart desc
```
