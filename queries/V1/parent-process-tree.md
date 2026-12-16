# 特定プロセスの親プロセス一覧（VisionOne）

指定したプロセスの親プロセスを再帰的に遡って取得する。特定ホストのみ対象。

- **データソース**: Search App / Endpoint Activity Data

## 特定プロセスの親プロセスを遡って取得（特定ホスト・繰り返し実行）

- **指定する項目**: `{HostId}`, `{FileName}`, `{ProcessId}`

```
endpointGuid:"{HostId}" AND eventId:1 AND objectFilePath:"*{FileName}" AND objectPid:{ProcessId}
```

表示列の例: `eventTime, objectFilePath, objectPid, objectCmd, processFilePath, processPid, processCmd, parentFilePath, parentPid, parentCmd`

## 遡り方

1回の実行で2階層取得できる（`process*` が親、`parent*` が祖父）。
結果の `parentFilePath` のファイル名を `{FileName}` に、`parentPid` を `{ProcessId}` に入れて同じクエリを再実行し、
`processFilePath` が空になるか `smss.exe` / `services.exe` などのシステムプロセスに到達するまで繰り返す。

## 補足

- VisionOne の検索構文は結合・再帰に対応していないため、手動での繰り返し実行とする。
