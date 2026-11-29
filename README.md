# Hunting-Query

Microsoft Defender for Endpoint (Advanced Hunting) 用の脅威ハンティングクエリ集。

| ID | ファイル | 概要 | 主なテーブル |
|---|---|---|---|
| Hunt-022 | [queries/Hunt-022.kql](queries/Hunt-022.kql) | ProcDump による LSASS メモリダンプ | DeviceProcessEvents |
| Hunt-029 | [queries/Hunt-029.kql](queries/Hunt-029.kql) | 5分以内に3種類以上の探索系コマンド実行 | DeviceProcessEvents |
| Hunt-052 | [queries/Hunt-052-1.kql](queries/Hunt-052-1.kql) | 横展開（クライアント側: PSRemoting / WMI） | DeviceProcessEvents |
| Hunt-052 | [queries/Hunt-052-2.kql](queries/Hunt-052-2.kql) | 横展開（サーバ側: wsmprovhost / WmiPrvSE の子プロセス） | DeviceProcessEvents |
| Hunt-056 | [queries/Hunt-056-1.kql](queries/Hunt-056-1.kql) | 分割圧縮コマンドの実行 | DeviceProcessEvents |
| Hunt-056 | [queries/Hunt-056-2.kql](queries/Hunt-056-2.kql) | 分割アーカイブファイルを3つ以上作成したプロセス | DeviceFileEvents |
