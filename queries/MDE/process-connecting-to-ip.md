# 特定IPに対して通信を行っているプロセスを調査するクエリ（MDE）

指定したIPアドレスに対して通信を発生させているプロセスを抽出する。

- **Table**: DeviceNetworkEvents

## 特定IPへ通信しているプロセスの調査（特定ホスト）

- **指定する項目**: `{HostId}`, `{IpAddress}`

```kql
DeviceNetworkEvents
| where DeviceId == "{HostId}"
| where RemoteIP == "{IpAddress}"
| summarize ConnectionCount = count(),
            FirstSeen = min(Timestamp),
            LastSeen = max(Timestamp),
            RemotePorts = make_set(RemotePort),
            ActionTypes = make_set(ActionType)
    by DeviceId, DeviceName,
       InitiatingProcessFileName, InitiatingProcessId,
       InitiatingProcessFolderPath, InitiatingProcessCommandLine,
       InitiatingProcessAccountDomain, InitiatingProcessAccountName,
       InitiatingProcessParentFileName, InitiatingProcessParentId,
       RemoteIP
| sort by FirstSeen asc
```

## 特定IPへ通信しているプロセスの調査（特定ホスト以外）

- **指定する項目**: `{HostId}`（除外するホスト）, `{IpAddress}`

```kql
DeviceNetworkEvents
| where DeviceId != "{HostId}"
| where RemoteIP == "{IpAddress}"
| summarize ConnectionCount = count(),
            FirstSeen = min(Timestamp),
            LastSeen = max(Timestamp),
            RemotePorts = make_set(RemotePort),
            ActionTypes = make_set(ActionType)
    by DeviceId, DeviceName,
       InitiatingProcessFileName, InitiatingProcessId,
       InitiatingProcessFolderPath, InitiatingProcessCommandLine,
       InitiatingProcessAccountDomain, InitiatingProcessAccountName,
       InitiatingProcessParentFileName, InitiatingProcessParentId,
       RemoteIP
| sort by DeviceName asc, FirstSeen asc
```
