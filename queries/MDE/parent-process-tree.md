# 特定プロセスの親プロセス一覧（MDE）

指定したプロセスの親プロセスを再帰的に遡って取得する。特定ホストのみ対象。

- **Table**: DeviceProcessEvents

## 特定プロセスの親プロセスを遡って取得（特定ホスト・最大5階層）

- **指定する項目**: `{HostId}`, `{FileName}`, `{ProcessId}`

```kql
let Procs = DeviceProcessEvents
    | where DeviceId == "{HostId}"
    | project Timestamp, DeviceId, DeviceName,
              FileName = tolower(FileName), ProcessId, FolderPath, ProcessCommandLine,
              AccountDomain, AccountName,
              ParentFileName = tolower(InitiatingProcessFileName),
              ParentProcessId = InitiatingProcessId,
              ParentCommandLine = InitiatingProcessCommandLine;
let L0 = Procs
    | where FileName == tolower("{FileName}") and ProcessId == {ProcessId}
    | top 1 by Timestamp desc
    | extend Level = 0;
// 1つ上の親を取得（ファイル名+PIDで突合し、子より前に起動した直近のものを採用）
let L1 = L0
    | project ChildTime = Timestamp, JoinFileName = ParentFileName, JoinPid = ParentProcessId
    | join kind=inner Procs on $left.JoinFileName == $right.FileName, $left.JoinPid == $right.ProcessId
    | where Timestamp <= ChildTime
    | top 1 by Timestamp desc
    | project-away ChildTime, JoinFileName, JoinPid
    | extend Level = 1;
let L2 = L1
    | project ChildTime = Timestamp, JoinFileName = ParentFileName, JoinPid = ParentProcessId
    | join kind=inner Procs on $left.JoinFileName == $right.FileName, $left.JoinPid == $right.ProcessId
    | where Timestamp <= ChildTime
    | top 1 by Timestamp desc
    | project-away ChildTime, JoinFileName, JoinPid
    | extend Level = 2;
let L3 = L2
    | project ChildTime = Timestamp, JoinFileName = ParentFileName, JoinPid = ParentProcessId
    | join kind=inner Procs on $left.JoinFileName == $right.FileName, $left.JoinPid == $right.ProcessId
    | where Timestamp <= ChildTime
    | top 1 by Timestamp desc
    | project-away ChildTime, JoinFileName, JoinPid
    | extend Level = 3;
let L4 = L3
    | project ChildTime = Timestamp, JoinFileName = ParentFileName, JoinPid = ParentProcessId
    | join kind=inner Procs on $left.JoinFileName == $right.FileName, $left.JoinPid == $right.ProcessId
    | where Timestamp <= ChildTime
    | top 1 by Timestamp desc
    | project-away ChildTime, JoinFileName, JoinPid
    | extend Level = 4;
let L5 = L4
    | project ChildTime = Timestamp, JoinFileName = ParentFileName, JoinPid = ParentProcessId
    | join kind=inner Procs on $left.JoinFileName == $right.FileName, $left.JoinPid == $right.ProcessId
    | where Timestamp <= ChildTime
    | top 1 by Timestamp desc
    | project-away ChildTime, JoinFileName, JoinPid
    | extend Level = 5;
union L0, L1, L2, L3, L4, L5
| project Level, Timestamp, DeviceName, FileName, ProcessId, FolderPath, ProcessCommandLine,
          AccountDomain, AccountName, ParentFileName, ParentProcessId, ParentCommandLine
| sort by Level asc
```

## 補足

- KQL は再帰に対応していないため、5階層固定の連鎖で記述。段数を増やす場合は `let Ln` のブロックを追加し、`union` に加える。
- 親プロセスの起動イベントが検索期間外・保持期間外だと、その階層は空になる。
