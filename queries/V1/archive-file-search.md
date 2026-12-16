# 圧縮ファイルの探索（VisionOne）

指定したホスト上で、圧縮ファイルの拡張子を持つファイルの操作、またはコマンドラインに圧縮ファイルを含むプロセスを抽出する。

- **対象拡張子**: zip, rar, 7z, tar, gz, tgz, bz2, xz, zst, cab, lzh
- **データソース**: Search App / Endpoint Activity Data

## 圧縮ファイルの探索（特定ホスト）

- **指定する項目**: `{HostId}`

```
endpointGuid:"{HostId}" AND (
  (eventId:2 AND (objectFilePath:"*.zip" OR objectFilePath:"*.rar" OR objectFilePath:"*.7z" OR objectFilePath:"*.tar"
                  OR objectFilePath:"*.gz" OR objectFilePath:"*.tgz" OR objectFilePath:"*.bz2" OR objectFilePath:"*.xz"
                  OR objectFilePath:"*.zst" OR objectFilePath:"*.cab" OR objectFilePath:"*.lzh"))
  OR
  (eventId:1 AND (objectCmd:"*.zip*" OR objectCmd:"*.rar*" OR objectCmd:"*.7z*" OR objectCmd:"*.tar*"
                  OR objectCmd:"*.gz*" OR objectCmd:"*.tgz*" OR objectCmd:"*.bz2*" OR objectCmd:"*.xz*"
                  OR objectCmd:"*.zst*" OR objectCmd:"*.cab*" OR objectCmd:"*.lzh*"))
)
```

表示列の例: `eventTime, endpointHostName, eventId, eventSubId, objectFilePath, objectCmd, objectPid, processFilePath, processPid, processCmd, logonUser`

- `eventId:2`（ファイル操作）は `objectFilePath` が圧縮ファイル、`processFilePath` / `processPid` / `processCmd` が操作したプロセス。
- `eventId:1`（プロセス起動）は `objectFilePath` / `objectPid` / `objectCmd` がコマンドラインに圧縮ファイルを含むプロセス。

## 補足

- コマンドラインは前後ワイルドカードの部分一致のため、`.tar` が `.target`、`.cab` が `.cabinet` にも一致するなどの誤検知がある。
- 分割圧縮（`.z01`, `.7z.001`, `.part1.rar` など）を対象にする場合は条件を追加する。
