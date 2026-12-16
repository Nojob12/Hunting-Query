# 圧縮ファイルの探索（MDE）

指定したホスト上で、圧縮ファイルの拡張子を持つファイルの操作、またはコマンドラインに圧縮ファイルを含むプロセスを抽出する。

- **対象拡張子**: zip, rar, 7z, tar, gz, tgz, bz2, xz, zst, cab, lzh
- **Table**: DeviceFileEvents, DeviceProcessEvents

## 圧縮ファイルの探索（特定ホスト）

- **指定する項目**: `{HostId}`

```kql
let TargetHostId = "{HostId}";
let ArchiveExts = dynamic(["zip", "rar", "7z", "tar", "gz", "tgz", "bz2", "xz", "zst", "cab", "lzh"]);
let ArchiveCmdRegex = @"(?i)\.(zip|rar|7z|tar|gz|tgz|bz2|xz|zst|cab|lzh)\b";
// 圧縮ファイルの拡張子を持つファイルの操作（作成・変更・リネーム・削除）
let FileOps = DeviceFileEvents
    | where DeviceId == TargetHostId
    | extend Ext = tolower(tostring(split(FileName, ".")[-1])),
             PrevExt = tolower(tostring(split(PreviousFileName, ".")[-1]))
    | where Ext in (ArchiveExts) or PrevExt in (ArchiveExts)
    | project Timestamp, DeviceName, LogType = "FileOperation", ActionType,
              TargetFile = FolderPath, PreviousFileName, SHA256,
              FileName = InitiatingProcessFileName, ProcessId = InitiatingProcessId,
              ProcessCommandLine = InitiatingProcessCommandLine,
              AccountName = InitiatingProcessAccountName,
              ParentFileName = InitiatingProcessParentFileName;
// コマンドラインに圧縮ファイルを含むプロセス
let CmdProcs = DeviceProcessEvents
    | where DeviceId == TargetHostId
    | where ProcessCommandLine matches regex ArchiveCmdRegex
    | project Timestamp, DeviceName, LogType = "CommandLine", ActionType,
              TargetFile = "", PreviousFileName = "", SHA256 = "",
              FileName, ProcessId, ProcessCommandLine, AccountName,
              ParentFileName = InitiatingProcessFileName;
union FileOps, CmdProcs
| sort by Timestamp asc
```

## 補足

- `TargetFile` は操作対象の圧縮ファイルのフルパス、`FileName` / `ProcessId` / `ProcessCommandLine` は操作したプロセス（コマンドラインの場合は該当プロセス自身）。
- リネームで圧縮ファイルになった／圧縮ファイルから別名になったものも対象にするため、`PreviousFileName` の拡張子も確認している。
- 分割圧縮（`.z01`, `.7z.001`, `.part1.rar` など）を対象にする場合は、拡張子リストと正規表現に追加する。
