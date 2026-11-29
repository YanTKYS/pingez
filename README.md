# PingEZ - ネットワーク疎通確認ツール

> **確認専用ツールです。ネットワーク設定の変更は一切行いません。**
>
> バージョン: **0.1.0 実機検証版**

## 概要

`PingEZ.ps1` は、閉域Windows環境の管理者・ネットワーク担当者が  
ping / TCPポート確認 / tracert / DNS確認 / ローカルIP情報の表示を GUI から手軽に実行・記録できる  
PowerShell製の管理補助ツールです。単一ファイルで動作します。

- インターネット接続不要・外部ライブラリ不要
- Windows PowerShell 5.1 対応（PowerShell 7 でも動作想定、テスト対象は 5.1）
- 管理者権限は通常不要

---

## 対応環境と起動方法

- Windows 10 / Windows 11
- Windows PowerShell 5.1（`#Requires -Version 5.1`）

`PingEZ.ps1` を任意のフォルダに置き、PowerShell から実行します。

```powershell
.\PingEZ.ps1
```

実行ポリシーでスクリプトの実行が制限されている場合は、現在のセッションに限り回避して実行します。

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\PingEZ.ps1
```

**実行ポリシーの変更は必要最小限にとどめ、管理者が内容を確認したうえで実行してください。**

---

## 機能一覧

| ボタン | 内容 |
|------|------|
| **Ping 確認** | 宛先の各行に ping。成功/失敗・応答時間を表示 |
| **TCP ポート確認** | 宛先 × ポートの組み合わせで TCP 接続を確認（タイムアウト 3 秒）。既知ポート（31種）はサービス名も表示 |
| **Tracert 確認** | `tracert.exe` の結果を表示。宛先の事前名前解決、`* * *` ホップへの「ICMP 無応答」付記、完了後のサマリー（ホップ数・最大RTT）とホップIPの DNS 逆引きを行う |
| **DNS 確認** | ホスト名→IP（正引き）、IP→ホスト名（逆引き）。PTR レコードなしは明示 |
| **全確認 (Ping / TCP / DNS)** | 上記のうち Ping / TCP / DNS を一括実行（Tracert は除く） |
| **ローカル情報** | 実行端末の NIC ごとに IPv4 アドレス / サブネットマスク / ゲートウェイ / DNS サーバを表示（`Get-NetIPConfiguration` を使用。Loopback と IPv4 未設定のアダプタは対象外） |
| **リスト読込 / リスト保存** | 宛先欄の内容を TXT ファイルから読込 / へ保存 |
| **結果クリア** | 結果表示欄とログバッファをクリア |
| **結果を保存 (TXT/CSV)** | 結果を保存（ファイル名に日時を自動付与） |

結果欄は内容に応じて色分けされます（緑=成功、黄=タイムアウト・ICMP無応答、赤=失敗/エラー、橙=スキップ、青=見出し）。

---

## 基本操作

1. **宛先欄**に IP アドレスまたはホスト名を1行1件で入力する（空行は無視。起動時は空）
2. TCP 確認を行う場合は**ポート欄**にカンマ区切りで指定する（初期値 `80,443,445,3389`、範囲 1〜65535）
3. 実行したい確認のボタンを押す（実行中は他のボタンが無効化される）
4. 結果欄で内容を確認し、必要に応じて「結果を保存」で記録する

```
# 宛先リスト（TXT）の例。# で始まる行は読込時にコメントとして無視される
192.168.1.1
server01.example.local
```

運用場面別の使い方・ベンダー問い合わせ時の送付例は [operation_handover.md](operation_handover.md) を参照してください。

---

## 入力と出力

| 区分 | 内容 |
|------|------|
| 宛先 | 英数字・`.` `-` `_` `:` のみ許可。それ以外の文字を含む行は「スキップ」として処理しない（入力値はコマンドラインへ直接連結しない） |
| 宛先リスト | UTF-8 の TXT。1行1件、`#` 始まりの行はコメント |
| 結果保存 | **TXT（推奨）**: ログをそのまま保存。**CSV**: ログ1行を1セルとして保存する簡易形式（列分割・集計には不向き）。いずれも UTF-8、ファイル名は `nwcheck_YYYYMMDD_HHMMSS` が初期値 |

結果ファイルには内部IPアドレス・ホスト名が含まれ得るため、取り扱いに注意してください。

---

## 利用上の注意・制約

- **確認専用**: ネットワーク設定を変更する機能は含まれません。認証情報の入力・保存機能もありません。
- Ping（ICMP）が遮断された環境では ping が失敗することがあります。その場合は TCP 確認や DNS 確認で代替してください。
- TCP 確認の成功は、アプリケーションレベルの正常性を保証しません。
- DNS 確認の結果は、実行端末が参照する DNS サーバの設定に依存します。
- Tracert は途中のルータが ICMP を返さない環境では完了まで最大 60 秒かかり、超過時は強制終了します。出力は CP932（Shift-JIS）でデコードするため、まれに文字化けする可能性があります。
- 非同期実行ではないため、実行中（特に大量の宛先や Tracert）は画面の応答が遅くなることがあります。
- FW ログに残る場合があるため、ポート確認を短時間に大量に繰り返さないでください。

トラブルシューティング（起動しない・ping が全て失敗する等）は [operation_handover.md](operation_handover.md) を参照してください。

---

## 保守情報

| 項目 | 内容 |
|------|------|
| 構成 | `PingEZ.ps1` 1ファイル（`#region` 単位で、入力取得・入力チェック / 各確認処理 / 保存処理 / GUI初期化 / エントリポイント に分かれる） |
| 動作確認 | 手動確認。手順は [test_scenarios.md](test_scenarios.md)（正常系・異常系・再実行系・閉域端末での確認観点） |
| 確認済み環境（過去の記録） | Windows 10 Pro / Enterprise、Windows 11 Pro / Enterprise、Windows PowerShell 5.1。本 README の整備時に再検証はしていません |
| 変更履歴 | [docs/release-note.md](docs/release-note.md)（主要な変更を更新する運用） |
| 設計上の位置づけ | 既製品との比較と今後の方針: [docs/comparison_with_existing_tools.md](docs/comparison_with_existing_tools.md) |
| 保留中の検討 | 結果表示のタブ分割: [docs/design_tab_layout.md](docs/design_tab_layout.md) |
| 維持する方針 | 確認専用であること（設定変更機能を追加しない）。詳細は `operation_handover.md` の「やってはいけないこと」 |

---

## ライセンス

本リポジトリの自作部分は [MIT License](LICENSE) の下で公開しています。  
Copyright (c) 2026 YanTKYS

| 対象 | ライセンス |
|------|------|
| `PingEZ.ps1` | MIT License（ファイル冒頭のコメントに全文を記載。単独でコピーして利用・配布する場合も、この表示を残してください） |
| `README.md` / `operation_handover.md` / `test_scenarios.md` / `docs/` 配下の文書 | MIT License |

- 第三者のコード・ライブラリ・素材・データは含んでいません（Windows 標準機能と .NET Framework / PowerShell の標準クラスを実行時に呼び出すのみ）。
- `docs/comparison_with_existing_tools.md` に記載の ExPing・PingInfoView 等は設計上の参考として名称を挙げているだけで、本リポジトリには含まれません。各ツールのライセンスは提供元に従います。

---

## ファイル構成

```
PingEZ.ps1              # ツール本体（冒頭に MIT License 全文を同梱）
LICENSE                 # MIT License
README.md               # 本ドキュメント（入口）
operation_handover.md   # 運用引継ぎ資料（利用場面・トラブルシューティング・禁止事項）
test_scenarios.md       # テストシナリオ
docs/
  comparison_with_existing_tools.md  # 既製品との比較・今後の方針
  release-note.md                    # 変更履歴（主要な変更のみ）
  design_tab_layout.md               # タブ構成変更の検討メモ（保留中）
```
