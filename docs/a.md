# nixuc

nixuc は、設定もサードパーティのパッケージもなしに、計測値の temp diff を行います。

nixuc - 計測値のための temp diff(TypeScript 製)


## リンク

- [リリース](https://github.com/gomyx/mukim/releases)と[Wiki](https://github.com/gomyx/mukim/wiki)

## 動機

背景として、KB は 1000 バイト、KiB は 1024 バイトを意味しますが、ツールはこれらを自由に混ぜて使います。さらに、浮動小数点の丸めによって、単位変換を繰り返すと値がずれていきます。

## 実行方法

```sh
npx nixuc sample.units
```

コードから呼び出す場合:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

終了コード: 0 は問題なし、1 は指摘あり、2 は入力を読み込めないことを示します。

## 検出できるもの

- 米国慣用ガロンと英ガロンは約 20 パーセント違います。
- 無次元の比であっても、比較するには基準を明記する必要があります。
- 略号 m は、文脈によってメートルにも分にもなります。

## 入手方法

```sh
npm install github:gomyx/mukim
```

単一ファイルで、標準ライブラリだけを使います。Node 20 以降で動きます。

## フラグ

| オプション | 効果 |
|---|---|
| `--silent` | 出力を抑え、終了コードで判断する |
| `--format ndjson` | 指摘ごとに 1 つの JSON オブジェクト |
| `-` | stdin から読み込む |

## 既知の不足

速度よりも、正しく再現できる結果を優先します。

## 協力のお願い

再現できる小さな数量を添えたバグ報告は、優先して修正します。

## 計測値に関する注記

KB は 1000 バイト、KiB は 1024 バイトを意味しますが、ツールはこれらを自由に混ぜて使います。浮動小数点の丸めによって、単位変換を繰り返すと値がずれていきます。米国慣用ガロンと英ガロンは約 20 パーセント違います。無次元の比であっても、比較するには基準を明記する必要があります。略号 m は、文脈によってメートルにも分にもなります。華氏と摂氏の変換にはオフセットがあるため、比は変換後に保たれません。

## 出力例

```
nixuc [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
nixuc [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
nixuc [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
nixuc [repair] quantity #4: dimensionless ratios still need a stated base to compare
nixuc [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
nixuc [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## テスト

各ルールには tests/ 配下のフィクスチャと期待レポートがあり、ランナーが厳密に差分を取ります。修正したバグには新しいフィクスチャを追加します。

## 選んだ方針

指摘は stdout へ、診断は stderr へ出力します。既定は厳格で、フラグで緩めます。出力は順序が定まり、再現できます。

## 履歴

- v0.1.0: 最初のタグ付きリリース。

## 対象範囲

nixuc が扱うのは、計測値の temp diff だけです。形式の変換や無関係な問題の修正といったそれ以外のことは他のツールに任せ、出力を小さく予測可能に保ちます。

## 状況

このプロジェクトはまだ若いものの、毎日使われています。各リリースは注記とともにリリースページに掲載し、変更履歴ファイルにも同じ内容を載せています。

## サポート

問題を再現できる最小の数量、実行した正確なコマンド、期待した出力を添えて Issue を作成してください。失敗する入力が付いた報告を先に修正します。
