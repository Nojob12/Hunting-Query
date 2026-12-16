# リモートログオンの接続元プロセスを抽出するクエリ（MDE）

指定したホスト・ユーザへのリモートログオンについて、ログオン元IPを `LocalIP` として持つ接続元ホストを特定し（ホストごとのヒット数付き）、
その接続元ホスト上で以下に該当するプロセスを接続元ホストごとにまとめて抽出する。

- コマンドラインにログオン先ホスト名を含む
- コマンドラインにログオン先ユーザ名を含む
- ログオン先ホストのIPに対して通信を行っている

- **Table**: DeviceLogonEvents, DeviceNetworkEvents, DeviceProcessEvents

## リモートログオンの接続元プロセス抽出

- **指定する項目**: `{HostId}`（ログオン先ホスト）, `{HostName}`（ログオン先ホスト名）, `{User}`（ログオン先ユーザ名）

```kql
let TargetHostId   = "{HostId}";
let TargetHostName = "{HostName}";
let TargetUser     = "{User}";
// ① 対象ホスト・ユーザへのリモートログオン元IP
let LogonIPs = DeviceLogonEvents
    | where DeviceId == TargetHostId
    | where ActionType == "LogonSuccess"
    | where AccountName =~ TargetUser
    | where isnotempty(RemoteIP) and RemoteIP !in ("-", "127.0.0.1", "::1")
    | distinct RemoteIP;
// ② ログオン元IPをLocalIPとして持つ接続元ホスト（ヒット数付き）
let SourceHosts = DeviceNetworkEvents
    | where LocalIP in (LogonIPs)
    | where DeviceId != TargetHostId
    | summarize Hits = count() by DeviceId, LocalIP
    | sort by Hits desc
    | summarize SrcIpHits = strcat_array(make_list(strcat(LocalIP, "(", Hits, ")")), ", ") by SourceDeviceId = DeviceId;
let SourceHostIds = SourceHosts | distinct SourceDeviceId;
// ログオン先ホストのIP
let TargetIPs = DeviceNetworkEvents
    | where DeviceId == TargetHostId
    | where isnotempty(LocalIP) and LocalIP !in ("127.0.0.1", "::1", "0.0.0.0", "::")
    | distinct LocalIP;
// ③-a コマンドラインにログオン先ホスト名・ユーザ名を含むプロセス
let CmdProcs = DeviceProcessEvents
    | where DeviceId in (SourceHostIds)
    | where ProcessCommandLine has TargetHostName or ProcessCommandLine has TargetUser
    | extend Reason = case(
        ProcessCommandLine has TargetHostName and ProcessCommandLine has TargetUser, "CmdHasHostName+User",
        ProcessCommandLine has TargetHostName, "CmdHasHostName",
        "CmdHasUser")
    | project Timestamp, DeviceId, DeviceName, FileName, ProcessId, ProcessCommandLine, AccountName,
              Reason, ConnectedTo = "";
// ③-b ログオン先ホストのIPへ通信しているプロセス
let NetProcs = DeviceNetworkEvents
    | where DeviceId in (SourceHostIds)
    | where RemoteIP in (TargetIPs)
    | project Timestamp, DeviceId, DeviceName,
              FileName = InitiatingProcessFileName, ProcessId = InitiatingProcessId,
              ProcessCommandLine = InitiatingProcessCommandLine, AccountName = InitiatingProcessAccountName,
              Reason = "ConnectToTargetIP", ConnectedTo = strcat(RemoteIP, ":", RemotePort);
union CmdProcs, NetProcs
| summarize FirstSeen = min(Timestamp), LastSeen = max(Timestamp), EventCount = count(),
            Reasons = strcat_array(make_set(Reason), ", "),
            ConnectedTo = strcat_array(make_set_if(ConnectedTo, isnotempty(ConnectedTo)), ", ")
    by DeviceId, DeviceName, FileName, ProcessId, ProcessCommandLine, AccountName
| join kind=inner SourceHosts on $left.DeviceId == $right.SourceDeviceId
| project DeviceName, DeviceId, SrcIpHits, FileName, ProcessId, ProcessCommandLine, AccountName,
          Reasons, ConnectedTo, EventCount, FirstSeen, LastSeen
| sort by DeviceName asc, FirstSeen asc
```

## 補足

- `SrcIpHits` は「ログオン元IP(ヒット数)」。ヒット数は検索期間中の `DeviceNetworkEvents` で、そのIPを `LocalIP` として記録した件数。
- ログオン先ホストのIPは、対象ホストの `DeviceNetworkEvents` の `LocalIP` から取得している。
- `has` は単語単位の一致。`{HostName}` は FQDN ではなくコマンドラインで使われやすい短いホスト名を指定する。
- プロセスは検索期間全体で抽出しているため、ログオン時刻の前後に絞りたい場合は検索期間を調整する。
