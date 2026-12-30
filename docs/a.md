# pufuh

pufuh は、cron スケジュールの sched report を行う小さな TypeScript ツールです。入力を読み、見つけた内容を報告し、明確なステータスコードで終了します。

pufuh: sched report のための小型の cron ユーティリティ(TypeScript)


## リンク

- [リリース](https://github.com/gomyx/mukim/releases)と[Wiki](https://github.com/gomyx/mukim/wiki)

## 理由

ここでのバグの大半は 2 つの細部が原因です。1 つ目に、タイムゾーンは明示しないと、ホストの時計任せになります。2 つ目に、深夜 0 時をまたぐ静止時間帯には、折り返しの処理が必要です。

## 使い方

```sh
npx pufuh input.cron
```

コードから呼び出す場合:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

終了ステータスは、すべての式が通れば 0、確認が必要なものがあれば 1、入力が不正なら 2 です。

## 対応しているエッジケース

- 秒を 6 番目のフィールドとして受け付ける実装もあれば、拒否する実装もあります。
- 夏時間の切り替えで、予定した時刻が飛ばされたり繰り返されたりします。
- @reboot などのマクロは、スケジューラー間で移植できません。
- 従来の cron では、日と曜日は AND ではなく OR で結合されます。

## インストール

```sh
npm install github:gomyx/mukim
```

実行時の依存はありません。Node 20 以降で動作確認しています。

## オプション

| フラグ | 動作 |
|---|---|
| `--fix` | 修正済みのコピーを入力の隣に書き出す |
| `--quiet` | 何も出力せず、終了コードだけを設定する |
| `--stdin` | ファイルではなく標準入力から読み込む |
| `--strict` | すべてを集めず、最初の問題で失敗にする |
| `--report json` | 指摘を 1 行に 1 つの JSON オブジェクトとして出力する |

## 制限事項

極端な入力に対しては、速度よりも予測できる動作を優先します。

## コントリビュート

テストケース付きの小さなプルリクエストを歓迎します。

## 背景

タイムゾーンは明示しないと、ホストの時計任せになります。深夜 0 時をまたぐ静止時間帯には、折り返しの処理が必要です。秒を 6 番目のフィールドとして受け付ける実装もあれば、拒否する実装もあります。夏時間の切り替えで、予定した時刻が飛ばされたり繰り返されたりします。@reboot などのマクロは、スケジューラー間で移植できません。従来の cron では、日と曜日は AND ではなく OR で結合されます。

## レポート例

```
pufuh: expression 1: ok - time zones must be explicit or the host clock decides
pufuh: expression 2: fix - quiet hours spanning midnight need wrap-around logic
pufuh: expression 3: fix - some implementations accept seconds as a sixth field and oth
pufuh: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
```

## テスト

テストスイートは、上に挙げた各エッジケースを index.ts のエントリポイントに通し、レポートを保存済みの期待値とバイト単位で比較します。バグを修正するたびに、フィクスチャと期待レポートを追加してください。

## 設計方針

設定ファイルはなく、フラグだけです。既定は厳格で、フラグで緩めます。パーサーは黙って推測することはなく、曖昧さは報告します。

## 変更履歴

- 0.1.0: 最初のリリース。

## 対象範囲

pufuh が扱うのは、cron スケジュールの sched report だけです。形式の変換や無関係な問題の修正といったそれ以外のことは他のツールに任せ、出力を小さく予測可能に保ちます。
