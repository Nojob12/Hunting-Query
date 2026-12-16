# 特定プロセスの親プロセス一覧（CrowdStrike）

指定したプロセスの親プロセスを再帰的に遡って取得する。特定ホストのみ対象。

## 特定プロセスの親プロセスを遡って取得（特定ホスト・最大5階層）

- **指定する項目**: `{HostId}`, `{ProcessId}`（TargetProcessId）

```
defineTable(name="proc", query={#event_simpleName=ProcessRollup2 aid={HostId}}, include=[TargetProcessId, ParentProcessId, ImageFileName, CommandLine, UserName])
| #event_simpleName=ProcessRollup2 aid={HostId} TargetProcessId={ProcessId}
| Lv0_Pid := TargetProcessId | Lv0_Image := ImageFileName | Lv0_Cmd := CommandLine | Lv0_User := UserName | Lv1_Pid := ParentProcessId
| drop([TargetProcessId, ParentProcessId, ImageFileName, CommandLine, UserName])
// Lv1
| match(table="proc", field=Lv1_Pid, column=TargetProcessId, include=[ParentProcessId, ImageFileName, CommandLine, UserName], strict=false)
| Lv1_Image := ImageFileName | Lv1_Cmd := CommandLine | Lv1_User := UserName | Lv2_Pid := ParentProcessId
| drop([ParentProcessId, ImageFileName, CommandLine, UserName])
// Lv2
| match(table="proc", field=Lv2_Pid, column=TargetProcessId, include=[ParentProcessId, ImageFileName, CommandLine, UserName], strict=false)
| Lv2_Image := ImageFileName | Lv2_Cmd := CommandLine | Lv2_User := UserName | Lv3_Pid := ParentProcessId
| drop([ParentProcessId, ImageFileName, CommandLine, UserName])
// Lv3
| match(table="proc", field=Lv3_Pid, column=TargetProcessId, include=[ParentProcessId, ImageFileName, CommandLine, UserName], strict=false)
| Lv3_Image := ImageFileName | Lv3_Cmd := CommandLine | Lv3_User := UserName | Lv4_Pid := ParentProcessId
| drop([ParentProcessId, ImageFileName, CommandLine, UserName])
// Lv4
| match(table="proc", field=Lv4_Pid, column=TargetProcessId, include=[ParentProcessId, ImageFileName, CommandLine, UserName], strict=false)
| Lv4_Image := ImageFileName | Lv4_Cmd := CommandLine | Lv4_User := UserName | Lv5_Pid := ParentProcessId
| drop([ParentProcessId, ImageFileName, CommandLine, UserName])
// Lv5
| match(table="proc", field=Lv5_Pid, column=TargetProcessId, include=[ImageFileName, CommandLine, UserName], strict=false)
| Lv5_Image := ImageFileName | Lv5_Cmd := CommandLine | Lv5_User := UserName
| table([aid, Lv0_Pid, Lv0_Image, Lv0_Cmd, Lv0_User,
         Lv1_Pid, Lv1_Image, Lv1_Cmd, Lv1_User,
         Lv2_Pid, Lv2_Image, Lv2_Cmd, Lv2_User,
         Lv3_Pid, Lv3_Image, Lv3_Cmd, Lv3_User,
         Lv4_Pid, Lv4_Image, Lv4_Cmd, Lv4_User,
         Lv5_Pid, Lv5_Image, Lv5_Cmd, Lv5_User])
```

## 補足

- CQL は再帰に対応していないため、5階層固定の連鎖で記述。段数を増やす場合はブロックを追加する。
- 親プロセスの起動イベントが検索期間外だと、その階層は空になる。必要に応じて検索期間を広げる。
