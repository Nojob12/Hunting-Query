# 圧縮ファイルの探索（CrowdStrike）

指定したホスト上で、圧縮ファイルの拡張子を持つファイルの操作、またはコマンドラインに圧縮ファイルを含むプロセスを抽出する。

- **対象拡張子**: zip, rar, 7z, tar, gz, tgz, bz2, xz, zst, cab, lzh

## 圧縮ファイルの探索（特定ホスト）

- **指定する項目**: `{HostId}`

```
// ファイル操作イベントにプロセス情報を付与するためのテーブル
defineTable(name="proc", query={#event_simpleName=ProcessRollup2 aid={HostId}}, include=[TargetProcessId, ImageFileName, CommandLine, UserName])
| aid={HostId}
| case {
    // コマンドラインに圧縮ファイルを含むプロセス
    #event_simpleName=ProcessRollup2 CommandLine=/\.(zip|rar|7z|tar|gz|tgz|bz2|xz|zst|cab|lzh)\b/i
      | LogType := "CommandLine" | falconPID := TargetProcessId | TargetFile := "-" ;
    // 圧縮ファイルの拡張子を持つファイルの操作（作成・リネーム・削除など）
    TargetFileName=/\.(zip|rar|7z|tar|gz|tgz|bz2|xz|zst|cab|lzh)$/i
      | LogType := "FileOperation" | falconPID := ContextProcessId | TargetFile := TargetFileName
      | match(table="proc", field=ContextProcessId, column=TargetProcessId, include=[ImageFileName, CommandLine, UserName], strict=false) ;
  }
| match(file="aid_master_main.csv", field=aid, include=[ComputerName], strict=false)
| Time := formatTime("%Y-%m-%d %H:%M:%S", field=@timestamp, timezone="UTC")
| sort(@timestamp, order=asc, limit=max)
| table([Time, ComputerName, LogType, #event_simpleName, TargetFile, falconPID, ImageFileName, CommandLine, UserName])
```

## 補足

- ファイル操作は `#event_simpleName` に依存せず、`TargetFileName` の拡張子で判定している（`ZipFileWritten` などの圧縮ファイル書き込みイベントやリネームも対象）。
- ファイル操作を行ったプロセスの起動（`ProcessRollup2`）が検索期間外の場合、`ImageFileName` / `CommandLine` は空になる。
- 分割圧縮（`.z01`, `.7z.001`, `.part1.rar` など）を対象にする場合は、正規表現に `z\d{2}|\d{3}` などを追加する。
