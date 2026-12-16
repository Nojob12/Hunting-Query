# 特定ホスト上のログオン一覧（MDE）

特定ホスト上のログオン成功一覧を抽出する。
リモートIPがある場合、`LocalIP` = そのIP となっているホストをホストごとのヒット数付きで付与する。

- **Table**: DeviceLogonEvents, DeviceNetworkEvents

## 特定ホスト上のログオン成功一覧（リモートIPのホスト情報付き）

- **指定する項目**: `{HostId}`

```kql
let Logons = DeviceLogonEvents
    | where DeviceId == "{HostId}"
    | where ActionType == "LogonSuccess";
// ログオン元のリモートIP（ループバック・空は除外）
let RemoteIPs = Logons
    | where isnotempty(RemoteIP) and RemoteIP !in ("-", "127.0.0.1", "::1")
    | distinct RemoteIP;
// リモートIP → そのIPをLocalIPとして持つホストの一覧（ホストごとのヒット数付き）
let IpHosts = DeviceNetworkEvents
    | where LocalIP in (RemoteIPs)
    | summarize Hits = count() by LocalIP, DeviceId, DeviceName
    | sort by Hits desc
    | summarize RemoteIpHostCount = dcount(DeviceId),
                RemoteIpHosts = make_list(bag_pack("DeviceName", DeviceName, "DeviceId", DeviceId, "Hits", Hits))
        by LocalIP;
Logons
| join kind=leftouter IpHosts on $left.RemoteIP == $right.LocalIP
| project Timestamp, DeviceName, DeviceId, AccountDomain, AccountName, AccountSid,
          LogonType, Protocol, IsLocalAdmin, LogonId,
          RemoteIP, RemoteDeviceName, RemoteIpHostCount, RemoteIpHosts,
          InitiatingProcessFileName, InitiatingProcessId
| sort by Timestamp asc
```

## 補足

- `RemoteIpHosts` は `{DeviceName, DeviceId, Hits}` の配列。ヒット数は検索期間中の `DeviceNetworkEvents` で、そのIPを `LocalIP` として記録した件数。
- `RemoteIP` が `::ffff:10.0.0.1` のような IPv4-mapped 形式で入る場合は一致しないため、必要に応じて `replace_string(RemoteIP, "::ffff:", "")` で正規化する。
