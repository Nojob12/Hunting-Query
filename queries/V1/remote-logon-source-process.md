# リモートログオンの接続元プロセスを抽出するクエリ（VisionOne）

指定したホスト・ユーザへのリモートログオンについて、ログオン元IPを持つ接続元ホストを特定し（ホストごとのヒット数付き）、
その接続元ホスト上で以下に該当するプロセスを抽出する。

- コマンドラインにログオン先ホスト名を含む
- コマンドラインにログオン先ユーザ名を含む
- ログオン先ホストのIPに対して通信を行っている

- **データソース**: Search App / Endpoint Activity Data

VisionOne の検索は結合ができないため、①〜③の3段階で行う。

## ① 対象ホスト・ユーザへのリモートログオン一覧

- **指定する項目**: `{HostId}`（ログオン先ホスト）, `{User}`（ログオン先ユーザ名）

```
endpointGuid:"{HostId}" AND eventId:10 AND winEventId:4624 AND logonUser:"{User}"
```

表示列の例: `eventTime, endpointHostName, endpointIp, logonUser, userDomain, logonType, src`

結果の `src`（ログオン元IP）と `endpointIp`（ログオン先ホストのIP）を控える。

## ② ログオン元IPに紐づく接続元ホストの確認

- **指定する項目**: `{IpAddress}`（①のログオン元IP）

```
endpointIp:"{IpAddress}" AND NOT endpointGuid:"{HostId}"
```

表示列の例: `endpointHostName, endpointGuid, endpointIp`

ホストごとのヒット数は、検索結果画面左側のフィールド一覧で `endpointHostName` を選び、値ごとの件数を確認する。

## ③ 接続元ホスト上の該当プロセス

- **指定する項目**: `{HostId}`（②の接続元ホスト）, `{HostName}`（ログオン先ホスト名）, `{User}`（ログオン先ユーザ名）, `{IpAddress}`（①のログオン先ホストのIP）

```
endpointGuid:"{HostId}" AND (
  (eventId:1 AND (objectCmd:"*{HostName}*" OR objectCmd:"*{User}*"))
  OR (eventId:3 AND dst:"{IpAddress}")
)
```

表示列の例: `eventTime, endpointHostName, eventId, processFilePath, processPid, processCmd, objectFilePath, objectPid, objectCmd, dst, dpt`

- `eventId:1`（プロセス起動）は `objectCmd` が該当コマンドライン、`objectFilePath` / `objectPid` が該当プロセス。
- `eventId:3`（通信）は `processFilePath` / `processPid` / `processCmd` が通信しているプロセス。
- 接続元ホストが複数ある場合は、②で確認したホストごとに③を実行する。

## 補足

- ①・③の表示列名（`logonUser`, `src`, `objectCmd` など）はテナントのスキーマで要確認。
