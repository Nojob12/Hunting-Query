# 特定IPに対して通信を行っているプロセスを調査するクエリ（VisionOne）

指定したIPアドレスに対して通信を発生させているプロセスを抽出する。

- **データソース**: Search App / Endpoint Activity Data

## 特定IPへ通信しているプロセスの調査（特定ホスト）

- **指定する項目**: `{HostId}`, `{IpAddress}`

```
endpointGuid:"{HostId}" AND eventId:3 AND dst:"{IpAddress}"
```

表示列の例: `endpointHostName, processFilePath, processPid, processCmd, parentFilePath, parentPid, dst, dpt, logonUser`

## 特定IPへ通信しているプロセスの調査（特定ホスト以外）

- **指定する項目**: `{HostId}`（除外するホスト）, `{IpAddress}`

```
NOT endpointGuid:"{HostId}" AND eventId:3 AND dst:"{IpAddress}"
```

表示列の例: `endpointHostName, endpointGuid, processFilePath, processPid, processCmd, parentFilePath, parentPid, dst, dpt, logonUser`

## 補足

- 宛先（`dst`）で絞っているため、自ホストから外へ発生させた通信のみ対象。受信側も見る場合は `(dst:"{IpAddress}" OR src:"{IpAddress}")` に変更する。
