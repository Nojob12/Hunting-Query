# リモートログオンの接続元プロセスを抽出するクエリ（CrowdStrike）

指定したホスト・ユーザへのリモートログオンについて、ログオン元IPを `LocalAddressIP4` として持つ接続元ホストを特定し（ホストごとのヒット数付き）、
その接続元ホスト上で以下に該当するプロセスを接続元ホストごとにまとめて抽出する。

- コマンドラインにログオン先ホスト名を含む
- コマンドラインにログオン先ユーザ名を含む
- ログオン先ホストのIPに対して通信を行っている

## リモートログオンの接続元プロセス抽出

- **指定する項目**: `{HostId}`（ログオン先ホスト）, `{HostName}`（ログオン先ホスト名）, `{User}`（ログオン先ユーザ名）

```
// ① 対象ホスト・ユーザへのリモートログオン元IP
defineTable(name="logon_ips", query={
    #event_simpleName=UserLogon aid={HostId} UserName=/^{User}$/i RemoteAddressIP4=*
    | RemoteAddressIP4!="127.0.0.1"
    | groupBy([RemoteAddressIP4], function=count(as=LogonCount))
  }, include=[RemoteAddressIP4, LogonCount])
// ② ログオン元IPをLocalAddressIP4として持つ接続元ホスト（ヒット数付き）
| defineTable(name="src_hosts", query={
    #event_simpleName=NetworkConnectIP4 aid!={HostId}
    | match(table="logon_ips", field=LocalAddressIP4, column=RemoteAddressIP4, strict=true)
    | groupBy([aid, LocalAddressIP4], function=count(as=Hits), limit=max)
    | SrcIpHits := format("%s(%d)", field=[LocalAddressIP4, Hits])
    | groupBy([aid], function=collect([SrcIpHits]), limit=max)
  }, include=[aid, SrcIpHits])
// ログオン先ホストのIP
| defineTable(name="target_ips", query={
    #event_simpleName=NetworkConnectIP4 aid={HostId} LocalAddressIP4=*
    | LocalAddressIP4!="127.0.0.1"
    | groupBy([LocalAddressIP4])
  }, include=[LocalAddressIP4])
// 接続元ホスト上のプロセス情報（通信イベントにプロセス名を付与するため）
| defineTable(name="src_procs", query={
    #event_simpleName=ProcessRollup2
    | match(table="src_hosts", field=aid, column=aid, strict=true)
  }, include=[aid, TargetProcessId, ImageFileName, CommandLine, UserName])
// ③ 接続元ホスト上の該当プロセス
| #event_simpleName=ProcessRollup2 OR #event_simpleName=NetworkConnectIP4
| match(table="src_hosts", field=aid, column=aid, include=[SrcIpHits], strict=true)
| case {
    #event_simpleName=ProcessRollup2 CommandLine=/{HostName}/i CommandLine=/{User}/i
      | Reason := "CmdHasHostName+User" | falconPID := TargetProcessId ;
    #event_simpleName=ProcessRollup2 CommandLine=/{HostName}/i
      | Reason := "CmdHasHostName" | falconPID := TargetProcessId ;
    #event_simpleName=ProcessRollup2 CommandLine=/{User}/i
      | Reason := "CmdHasUser" | falconPID := TargetProcessId ;
    #event_simpleName=NetworkConnectIP4
      | match(table="target_ips", field=RemoteAddressIP4, column=LocalAddressIP4, strict=true)
      | Reason := "ConnectToTargetIP" | falconPID := ContextProcessId
      | ConnectedTo := format("%s:%s", field=[RemoteAddressIP4, RemotePort])
      | match(table="src_procs", field=[aid, falconPID], column=[aid, TargetProcessId], include=[ImageFileName, CommandLine, UserName], strict=false) ;
  }
| groupBy([aid, falconPID], function=[
    collect([SrcIpHits, ImageFileName, CommandLine, UserName, Reason, ConnectedTo]),
    min(@timestamp, as=FirstSeen), max(@timestamp, as=LastSeen), count(as=EventCount)
  ], limit=max)
| match(file="aid_master_main.csv", field=aid, include=[ComputerName], strict=false)
| FirstSeen := formatTime("%Y-%m-%d %H:%M:%S", field=FirstSeen, timezone="UTC")
| LastSeen  := formatTime("%Y-%m-%d %H:%M:%S", field=LastSeen,  timezone="UTC")
| sort(field=[ComputerName, FirstSeen], order=[asc, asc], limit=max)
| table([ComputerName, aid, SrcIpHits, falconPID, ImageFileName, CommandLine, UserName, Reason, ConnectedTo, EventCount, FirstSeen, LastSeen])
```

## 補足

- `SrcIpHits` は「ログオン元IP(ヒット数)」。ヒット数は検索期間中の `NetworkConnectIP4` で、そのIPを `LocalAddressIP4` として記録した件数。
- ログオン先ホストのIPは、対象ホストの `NetworkConnectIP4` の `LocalAddressIP4` から取得している。
- `{HostName}` / `{User}` は正規表現として部分一致させている。短い名前（例: `admin`）だと誤検知が増える。
- プロセスは検索期間全体で抽出しているため、ログオン時刻の前後に絞りたい場合は検索期間を調整する。
- 対象は IPv4 のみ。
