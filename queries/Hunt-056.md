# Hunt-056

## クエリ1: Data Staging via Split Archive (Command Line)

- **概要**: 圧縮ファイル作成による情報窃取を発見する
- **条件**: コマンドラインに以下のいずれかを含む
  - `7z.exe a -v`
  - `7za.exe a -v`
  - `7zz.exe a -v`
  - `rar.exe a -v`
  - `WinRAR.exe a -v`
  - `zip.exe -s`
  - `split.exe -b`
- **MITRE**: T1560.001 (Archive via Utility), T1030 (Data Transfer Size Limits)
- **期間**: 2026/11/01 00:00:00 〜 2026/11/07 23:59:59 (UTC)
- **Table**: DeviceProcessEvents
- **備考**: "-v" は分割ボリュームサイズ指定 (例: -v100m)。オプション順序の差異も考慮し正規表現で判定している

### KQL

```kql
let StartTime = datetime(2026-11-01 00:00:00);   // UTC
let EndTime   = datetime(2026-11-07 23:59:59.9999999);   // UTC (23:59:59台を含む)
DeviceProcessEvents
| where Timestamp between (StartTime .. EndTime)
| where FileName in~ ("7z.exe", "7za.exe", "7zz.exe", "rar.exe", "winrar.exe", "zip.exe", "split.exe")
     or ProcessCommandLine has_any ("7z", "rar", "zip", "split")
| extend Cmd = tolower(ProcessCommandLine)
| extend MatchedIndicator = case(
    Cmd matches regex @"\b7z(\.exe)?""?\s+a\s.*-v\d",    "7z.exe a -v",
    Cmd matches regex @"\b7za(\.exe)?""?\s+a\s.*-v\d",   "7za.exe a -v",
    Cmd matches regex @"\b7zz(\.exe)?""?\s+a\s.*-v\d",   "7zz.exe a -v",
    Cmd matches regex @"\bwinrar(\.exe)?""?\s+a\s.*-v",  "WinRAR.exe a -v",
    Cmd matches regex @"\brar(\.exe)?""?\s+a\s.*-v",     "rar.exe a -v",
    Cmd matches regex @"\bzip(\.exe)?""?\s.*-s\s*\d",    "zip.exe -s",
    Cmd matches regex @"\bsplit(\.exe)?""?\s.*-b",       "split.exe -b",
    "")
| where isnotempty(MatchedIndicator)
| project Timestamp, DeviceName, DeviceId, AccountDomain, AccountName,
          MatchedIndicator, FileName, FolderPath, ProcessCommandLine,
          InitiatingProcessFileName, InitiatingProcessCommandLine, ReportId
| order by Timestamp desc
```

## クエリ2: Data Staging via Split Archive (File Creation)

- **概要**: 分割して圧縮ファイルを作成し、情報窃取を発見する
- **条件**: 以下の分割アーカイブ形式のファイルを3つ以上作成しているプロセス
  - 7z: `.7z.001` / `.7z.002` / `.001` / `.002`
  - zip: `.zip.001` / `.zip.002` / `.z01` / `.z02`
  - rar: `.part1.rar` / `.part2.rar` / `.part01.rar` / `.part02.rar` / `.r00` / `.r01` / `.r02`
- **MITRE**: T1560.001 (Archive via Utility), T1030 (Data Transfer Size Limits)
- **期間**: 2026/11/01 00:00:00 〜 2026/11/07 23:59:59 (UTC)
- **Table**: DeviceFileEvents

### KQL

```kql
let StartTime = datetime(2026-11-01 00:00:00);   // UTC
let EndTime   = datetime(2026-11-07 23:59:59.9999999);   // UTC (23:59:59台を含む)
let threshold = 3;
DeviceFileEvents
| where Timestamp between (StartTime .. EndTime)
| where ActionType in ("FileCreated", "FileRenamed")
| extend FileNameLower = tolower(FileName)
| extend SplitType = case(
    FileNameLower matches regex @"\.7z\.\d{3}$",      "7z split (.7z.001)",
    FileNameLower matches regex @"\.zip\.\d{3}$",     "zip split (.zip.001)",
    FileNameLower matches regex @"\.z\d{2}$",         "zip split (.z01)",
    FileNameLower matches regex @"\.part\d+\.rar$",   "rar split (.partN.rar)",
    FileNameLower matches regex @"\.r\d{2}$",         "rar split (.r00)",
    FileNameLower matches regex @"\.\d{3}$",          "generic split (.001)",
    "")
| where isnotempty(SplitType)
| summarize SplitFileCount = dcount(FileName),
            FirstSeen      = min(Timestamp),
            LastSeen       = max(Timestamp),
            SplitTypes     = make_set(SplitType),
            SampleFiles    = make_set(FileName, 20),
            Folders        = make_set(FolderPath, 10)
         by DeviceId, DeviceName,
            InitiatingProcessAccountName, InitiatingProcessFileName,
            InitiatingProcessCommandLine, InitiatingProcessId,
            InitiatingProcessCreationTime
| where SplitFileCount >= threshold
| order by SplitFileCount desc, LastSeen desc
```
