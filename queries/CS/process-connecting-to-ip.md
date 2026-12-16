# 特定IPに対して通信を行っているプロセスを調査するクエリ（CrowdStrike）

指定したIPアドレスに対して通信を発生させているプロセスを抽出する。

## 特定IPへ通信しているプロセスの調査（特定ホスト）

- **指定する項目**: `{HostId}`, `{IpAddress}`

```
aid={HostId}
| (#event_simpleName=ProcessRollup2) OR (#event_simpleName=NetworkConnectIP4 RemoteAddressIP4={IpAddress})
| case {
    #event_simpleName=ProcessRollup2 | falconPID := TargetProcessId ;
    * | falconPID := ContextProcessId ;
  }
| selfJoinFilter(field=[aid, falconPID], where=[{#event_simpleName=ProcessRollup2}, {#event_simpleName=NetworkConnectIP4}])
| groupBy([aid, falconPID], function=[
    collect([UserName, ImageFileName, CommandLine, ParentBaseFileName, RemoteAddressIP4, RemotePort]),
    min(@timestamp, as=FirstSeen), max(@timestamp, as=LastSeen)
  ])
| match(file="aid_master_main.csv", field=aid, include=[ComputerName], strict=false)
| FirstSeen := formatTime("%Y-%m-%d %H:%M:%S", field=FirstSeen, timezone="UTC")
| LastSeen  := formatTime("%Y-%m-%d %H:%M:%S", field=LastSeen,  timezone="UTC")
| table([ComputerName, aid, falconPID, UserName, ImageFileName, CommandLine, ParentBaseFileName, RemoteAddressIP4, RemotePort, FirstSeen, LastSeen])
```

## 特定IPへ通信しているプロセスの調査（特定ホスト以外）

- **指定する項目**: `{HostId}`（除外するホスト）, `{IpAddress}`

```
aid!={HostId}
| (#event_simpleName=ProcessRollup2) OR (#event_simpleName=NetworkConnectIP4 RemoteAddressIP4={IpAddress})
| case {
    #event_simpleName=ProcessRollup2 | falconPID := TargetProcessId ;
    * | falconPID := ContextProcessId ;
  }
| selfJoinFilter(field=[aid, falconPID], where=[{#event_simpleName=ProcessRollup2}, {#event_simpleName=NetworkConnectIP4}])
| groupBy([aid, falconPID], function=[
    collect([UserName, ImageFileName, CommandLine, ParentBaseFileName, RemoteAddressIP4, RemotePort]),
    min(@timestamp, as=FirstSeen), max(@timestamp, as=LastSeen)
  ])
| match(file="aid_master_main.csv", field=aid, include=[ComputerName], strict=false)
| FirstSeen := formatTime("%Y-%m-%d %H:%M:%S", field=FirstSeen, timezone="UTC")
| LastSeen  := formatTime("%Y-%m-%d %H:%M:%S", field=LastSeen,  timezone="UTC")
| table([ComputerName, aid, falconPID, UserName, ImageFileName, CommandLine, ParentBaseFileName, RemoteAddressIP4, RemotePort, FirstSeen, LastSeen])
```

## 補足

- `selfJoinFilter` を使い、全ホスト対象でも `join` の件数上限に掛からないようにしている。
- IPv4 のみ対象。IPv6 は `NetworkConnectIP6` / `RemoteAddressIP6` に置き換える。
- `ProcessRollup2` が検索期間外の場合、プロセス情報は取得できない。
