# 特定ホスト上のログオン一覧（VisionOne）

特定ホスト上のログオン成功一覧を抽出する。
リモートIPがある場合、そのIPを自ホストのIPとして持つホストをホストごとのヒット数付きで確認する。

- **データソース**: Search App / Endpoint Activity Data

VisionOne の検索は結合ができないため、①ログオン一覧 → ②リモートIPのホスト確認 の2段階で行う。

## ① 特定ホスト上のログオン成功一覧

- **指定する項目**: `{HostId}`

```
endpointGuid:"{HostId}" AND eventId:10 AND winEventId:4624
```

表示列の例: `eventTime, endpointHostName, logonUser, userDomain, logonType, src, authPackage`

## ② リモートIPに紐づくホストの確認

- **指定する項目**: `{IpAddress}`（①の結果に出たリモートIP）

```
endpointIp:"{IpAddress}"
```

表示列の例: `endpointHostName, endpointGuid, endpointIp`

ホストごとのヒット数は、検索結果画面左側のフィールド一覧で `endpointHostName`（または `endpointGuid`）を選び、値ごとの件数を確認する。

## 補足

- ログオン成功は Windows イベント 4624（`eventId:10` = Windows イベントログのテレメトリ）として取得している。
- ①の表示列名（`logonType`, `src`, `authPackage` など）はテナントのスキーマで要確認。
