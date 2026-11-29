# Hunting-Query

Microsoft Defender for Endpoint (Advanced Hunting) 用の脅威ハンティングクエリ集。

| ID | ファイル | 概要 | 主なテーブル |
|---|---|---|---|
| Hunt-022 | [queries/Hunt-022.md](queries/Hunt-022.md) | ProcDump による LSASS メモリダンプ | DeviceProcessEvents |
| Hunt-029 | [queries/Hunt-029.md](queries/Hunt-029.md) | 5分以内に3種類以上の探索系コマンド実行 | DeviceProcessEvents |
| Hunt-052 | [queries/Hunt-052.md](queries/Hunt-052.md) | 横展開（クエリ1: クライアント側 / クエリ2: サーバ側） | DeviceProcessEvents |
| Hunt-056 | [queries/Hunt-056.md](queries/Hunt-056.md) | 分割圧縮による情報窃取（クエリ1: コマンド / クエリ2: ファイル作成） | DeviceProcessEvents, DeviceFileEvents |
