# Hunt-022: LSASS Memory Dump via ProcDump

- **概要**: lsassプロセスのメモリダンプを取得しているプロセスを発見する
- **条件**: procdump.exe / procdump64.exe が引数に lsass(.exe) を指定している
- **MITRE**: T1003.001 (OS Credential Dumping: LSASS Memory)
- **期間**: 2026/11/01 00:00:00 〜 2026/11/07 23:59:59 (UTC)
- **Table**: DeviceProcessEvents

### クエリ

```kql
let StartTime = datetime(2026-11-01 00:00:00);   // UTC
let EndTime   = datetime(2026-11-07 23:59:59.9999999);   // UTC (23:59:59台を含む)
DeviceProcessEvents
| where Timestamp between (StartTime .. EndTime)
// ファイル名の偽装(リネーム)にも対応するため OriginalFileName も確認
| where FileName in~ ("procdump.exe", "procdump64.exe", "procdump64a.exe")
     or ProcessVersionInfoOriginalFileName in~ ("procdump", "procdump.exe", "procdump64.exe")
     or ProcessVersionInfoProductName =~ "ProcDump"
| where ProcessCommandLine has "lsass"
| project Timestamp, DeviceName, DeviceId, AccountDomain, AccountName,
          FileName, FolderPath, ProcessCommandLine, SHA256,
          ProcessVersionInfoOriginalFileName,
          InitiatingProcessFileName, InitiatingProcessCommandLine,
          InitiatingProcessAccountName, ReportId
| order by Timestamp desc
```
