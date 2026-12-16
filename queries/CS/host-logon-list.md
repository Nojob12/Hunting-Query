# 特定ホスト上のログオン一覧（CrowdStrike）

特定ホスト上のログオン成功一覧を抽出する。
リモートIPがある場合、`LocalAddressIP4` = そのIP となっているホストをホストごとのヒット数付きで付与する。

## 特定ホスト上のログオン成功一覧（リモートIPのホスト情報付き）

- **指定する項目**: `{HostId}`

```
// リモートIP → そのIPをLocalAddressIP4として持つホストの一覧（ホストごとのヒット数付き）
defineTable(name="iphosts", query={
    #event_simpleName=NetworkConnectIP4 LocalAddressIP4=*
    | groupBy([LocalAddressIP4, aid], function=count(as=Hits), limit=max)
    | match(file="aid_master_main.csv", field=aid, include=[ComputerName], strict=false)
    | HostHits := format("%s (%s): %d", field=[ComputerName, aid, Hits])
    | groupBy([LocalAddressIP4], function=[count(aid, distinct=true, as=RemoteIpHostCount), collect([HostHits])], limit=max)
  }, include=[LocalAddressIP4, RemoteIpHostCount, HostHits])
| #event_simpleName=UserLogon aid={HostId}
| match(file="aid_master_main.csv", field=aid, include=[ComputerName], strict=false)
| case {
    LogonType=2  | LogonTypeName := "Interactive" ;
    LogonType=3  | LogonTypeName := "Network" ;
    LogonType=4  | LogonTypeName := "Batch" ;
    LogonType=5  | LogonTypeName := "Service" ;
    LogonType=7  | LogonTypeName := "Unlock" ;
    LogonType=8  | LogonTypeName := "NetworkCleartext" ;
    LogonType=9  | LogonTypeName := "NewCredentials" ;
    LogonType=10 | LogonTypeName := "RemoteInteractive" ;
    LogonType=11 | LogonTypeName := "CachedInteractive" ;
    * ;
  }
| match(table="iphosts", field=RemoteAddressIP4, column=LocalAddressIP4, include=[RemoteIpHostCount, HostHits], strict=false)
| Time := formatTime("%Y-%m-%d %H:%M:%S", field=@timestamp, timezone="UTC")
| sort(@timestamp, order=asc, limit=max)
| table([Time, ComputerName, aid, LogonDomain, UserName, UserSid, LogonType, LogonTypeName, AuthenticationPackage, LogonServer,
         RemoteAddressIP4, RemoteIpHostCount, HostHits])
```

## 補足

- `UserLogon` はログオン成功のイベント（失敗は `UserLogonFailed2`）。
- `HostHits` は「ホスト名 (aid): ヒット数」の一覧。ヒット数は検索期間中の `NetworkConnectIP4` で、そのIPを `LocalAddressIP4` として記録した件数。
- `defineTable` 内は全ホストの `NetworkConnectIP4` を集計するため、検索期間が長いと重くなる。
