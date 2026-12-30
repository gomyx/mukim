# gewah

gewah は、設定もサードパーティのパッケージもなしに、メールアドレスとヘッダーの mime audit を行います。

gewah - メールアドレスとヘッダーのための mime audit(Python 製)


## リンク

- [リリース](https://github.com/gomyx/mukim/releases)と[Wiki](https://github.com/gomyx/mukim/wiki)

## 動機

手短に言うと、ローカル部は仕様上は大文字と小文字を区別しますが、実際に区別されることはほぼありません。また、プラスアドレス(user+tag)は多くのプロバイダーが対応していますが、すべてではありません。

## 入手方法

```sh
pip install git+https://github.com/gomyx/mukim
```

単一ファイルで、標準ライブラリだけを使います。Python 3.10 以降で動きます。

## 実行方法

```sh
python -m gewah sample.email
```

コードから呼び出す場合:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

終了コード: 0 は問題なし、1 は指摘あり、2 は入力を読み込めないことを示します。

## フラグ

| オプション | 効果 |
|---|---|
| `--silent` | 出力を抑え、終了コードで判断する |
| `-` | stdin から読み込む |
| `--write` | 修復したコピーを <input>.fixed として保存する |

## 検出できるもの

- 構文が正しくても、そのメールボックスが存在するかは分かりません。
- 国際化アドレスには、経路全体での SMTPUTF8 対応が必要です。
- ヘッダー行は 998 文字未満に折り返す必要があります。
- カンマを含む表示名は引用符で囲む必要があります。

## よくある質問

**どのくらい大きな入力を扱えますか?**
アドレスを 1 件ずつ処理するため、上限はメモリではなくディスクで決まります。

**出力順は決定的ですか?**
指摘は位置の順、次にルール名の順に並びます。

**パイプラインで使えますか?**
それが主な用途です。終了コードを確認するか、ndjson を解析してください。


## 既知の不足

対応しているのは一般的な方言だけで、特殊なものは不明として報告します。

## 協力のお願い

再現できる小さなアドレスを添えたバグ報告は、優先して修正します。

## メールアドレスとヘッダーに関する注記

ローカル部は仕様上は大文字と小文字を区別しますが、実際に区別されることはほぼありません。プラスアドレス(user+tag)は多くのプロバイダーが対応していますが、すべてではありません。構文が正しくても、そのメールボックスが存在するかは分かりません。国際化アドレスには、経路全体での SMTPUTF8 対応が必要です。ヘッダー行は 998 文字未満に折り返す必要があります。カンマを含む表示名は引用符で囲む必要があります。

## 出力例

```
gewah [note] address #1: the local part is case-sensitive by spec but almost never in
gewah [repair] address #2: plus addressing (user+tag) is supported by many providers bu
gewah [note] address #3: a valid syntax says nothing about whether the mailbox exists
gewah [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
```

## テスト

各ルールには tests/ 配下のフィクスチャと期待レポートがあり、ランナーが厳密に差分を取ります。修正したバグには新しいフィクスチャを追加します。

## 選んだ方針

フラグのみで、設定ファイルはありません。指摘は stdout へ、診断は stderr へ出力します。曖昧な点は推測せず、必ず報告します。

## 履歴

- v0.1.0: 最初のタグ付きリリース。

## 対象範囲

gewah が扱うのは、メールアドレスとヘッダーの mime audit だけです。形式の変換や無関係な問題の修正といったそれ以外のことは他のツールに任せ、出力を小さく予測可能に保ちます。
