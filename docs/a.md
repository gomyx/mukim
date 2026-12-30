# jafeq

jafeq は、CSV ファイルの null score を扱うためにプロジェクト間で何度もコピーしていたスクリプトから生まれました。

jafeq: null score のための小型の csv ユーティリティ(Python)


## リンク

- [リリース](https://github.com/gomyx/mukim/releases)と[Wiki](https://github.com/gomyx/mukim/wiki)

## 理由

ほとんどのプロジェクトは、この問題に境界部分でしか出会わないため、間違えやすいものです。末尾の空の列は行ごとのフィールド数を変え、ファイルを連結すると改行コードが混在します。

## インストール

```sh
pip install git+https://github.com/gomyx/mukim
```

実行時の依存はありません。Python 3.10 以降で動作確認しています。

## 使い方

```sh
python -m jafeq input.csv
```

コードから呼び出す場合:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

終了ステータスは、すべてのレコードが通れば 0、確認が必要なものがあれば 1、入力が不正なら 2 です。

## オプション

| フラグ | 動作 |
|---|---|
| `--quiet` | 何も出力せず、終了コードだけを設定する |
| `--fix` | 修正済みのコピーを入力の隣に書き出す |
| `--strict` | すべてを集めず、最初の問題で失敗にする |
| `--max N` | N 行で停止する |

## 対応しているエッジケース

- Excel は BOM を付け加え、ロケールによってはセミコロンを区切りに使います。
- 数字に見える ID は、表計算ソフトで開くと先頭のゼロが失われます。
- RFC 4180 は緩くしか守られておらず、フィールド内の引用符付き改行はよくあります。
- ヘッダー名は、大文字小文字や空白、句読点だけが違うことがよくあります。

## FAQ

**非常に大きな入力はどうなりますか?**
形式が許す範囲でレコードをストリーム処理するので、メモリ使用量はほぼ一定に保たれます。

**出力は安定していますか?**
はい。指摘は並べ替えられるため、同じ入力を 2 回処理すれば同一の出力になります。

**もっと大きなライブラリを使わないのはなぜですか?**
すでに依存しているなら、それを使ってください。これは、単一ファイルのほうが監査しやすいスクリプトや CI ジョブ向けです。


## 制限事項

極端な入力に対しては、速度よりも予測できる動作を優先します。

## コントリビュート

おかしな挙動をする入力をそのまま添えてください。エッジケースこそがこのツールの存在意義です。

## 背景

末尾の空の列は行ごとのフィールド数を変えます。ファイルを連結すると改行コードが混在します。Excel は BOM を付け加え、ロケールによってはセミコロンを区切りに使います。数字に見える ID は、表計算ソフトで開くと先頭のゼロが失われます。RFC 4180 は緩くしか守られておらず、フィールド内の引用符付き改行はよくあります。ヘッダー名は、大文字小文字や空白、句読点だけが違うことがよくあります。

## レポート例

```
jafeq: row 1: ok - empty trailing columns change the field count per row
jafeq: row 2: ok - mixed line endings appear when files are concatenated
jafeq: row 3: ok - Excel adds a BOM and may use semicolons in some locales
jafeq: row 4: warn - numeric-looking IDs lose leading zeros when opened in spread
jafeq: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
jafeq: row 6: warn - header names often differ only in case, spaces or punctuatio
```

## テスト

テストスイートは、上に挙げた各エッジケースを main.py のエントリポイントに通し、レポートを保存済みの期待値とバイト単位で比較します。バグを修正するたびに、フィクスチャと期待レポートを追加してください。

## 設計方針

パーサーは黙って推測することはなく、曖昧さは報告します。出力が安定するように指摘を並べ替えます。設定ファイルはなく、フラグだけです。

## 変更履歴

- 0.1.0: 最初のリリース。
