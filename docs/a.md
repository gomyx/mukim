# tiweb

tiweb は、設定もサードパーティのパッケージもなしに、計測値の dim trace を行います。

tiweb - 計測値のための dim trace(TypeScript 製)


## リンク

- [リリース](https://github.com/gomyx/mukim/releases)と[Wiki](https://github.com/gomyx/mukim/wiki)

## 動機

背景として、KB は 1000 バイト、KiB は 1024 バイトを意味しますが、ツールはこれらを自由に混ぜて使います。さらに、米国慣用ガロンと英ガロンは約 20 パーセント違います。

## 入手方法

```sh
npm install github:gomyx/mukim
```

単一ファイルで、標準ライブラリだけを使います。Node 20 以降で動きます。

## 実行方法

```sh
npx tiweb sample.units
```

コードから呼び出す場合:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

終了コード: 0 は問題なし、1 は指摘あり、2 は入力を読み込めないことを示します。

## フラグ

| オプション | 効果 |
|---|---|
| `-` | stdin から読み込む |
| `--write` | 修復したコピーを <input>.fixed として保存する |
| `--format ndjson` | 指摘ごとに 1 つの JSON オブジェクト |
| `--silent` | 出力を抑え、終了コードで判断する |
| `--limit N` | 調べる数量を最大 N 件にする |

## 検出できるもの

- 略号 m は、文脈によってメートルにも分にもなります。
- 華氏と摂氏の変換にはオフセットがあるため、比は変換後に保たれません。
- 無次元の比であっても、比較するには基準を明記する必要があります。
- 浮動小数点の丸めによって、単位変換を繰り返すと値がずれていきます。

## よくある質問

**パイプラインで使えますか?**
それが主な用途です。終了コードを確認するか、ndjson を解析してください。

**計測値のデータは書き換えられますか?**
いいえ。`--write` は別のファイルを作り、元のファイルには手を付けません。

**出力順は決定的ですか?**
指摘は位置の順、次にルール名の順に並びます。


## 既知の不足

形式の壊れた数量は指摘するだけで、修復はしません。

## 協力のお願い

フィクスチャ付きのパッチは簡単に取り込めます。

## 計測値に関する注記

KB は 1000 バイト、KiB は 1024 バイトを意味しますが、ツールはこれらを自由に混ぜて使います。米国慣用ガロンと英ガロンは約 20 パーセント違います。略号 m は、文脈によってメートルにも分にもなります。華氏と摂氏の変換にはオフセットがあるため、比は変換後に保たれません。無次元の比であっても、比較するには基準を明記する必要があります。浮動小数点の丸めによって、単位変換を繰り返すと値がずれていきます。

## 出力例

```
tiweb [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
tiweb [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
tiweb [note] quantity #3: the abbreviation m can mean metre or minute depending on con
tiweb [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
tiweb [repair] quantity #5: dimensionless ratios still need a stated base to compare
tiweb [note] quantity #6: floating-point rounding makes repeated unit conversion drift
```

## テスト

各ルールには tests/ 配下のフィクスチャと期待レポートがあり、ランナーが厳密に差分を取ります。修正したバグには新しいフィクスチャを追加します。

## 選んだ方針

指摘は stdout へ、診断は stderr へ出力します。フラグのみで、設定ファイルはありません。曖昧な点は推測せず、必ず報告します。

## 履歴

- v0.1.0: 最初のタグ付きリリース。
