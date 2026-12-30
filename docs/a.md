# xuniq

xuniq は CSV ファイルの width scan を行う小さな Python ツールで、入力を読み取り、見つけた内容を報告し、わかりやすいステータスコードで終了します。

xuniq: width scan 用のコンパクトな csv ユーティリティ(python)


## リンク

- [Releases 一覧](https://github.com/gomyx/mukim/releases)と [wiki 一覧](https://github.com/gomyx/mukim/wiki)

## 開発理由

ここでのバグは、たいてい二つの細部が原因です。第一に、Excel は BOM を付け加え、ロケールによってはセミコロンを区切りに使うことがあります。第二に、末尾の空の列があると、行ごとのフィールド数が変わります。

## 使い方

```sh
python -m xuniq input.csv
```

コードから呼び出すには:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

全行が合格なら終了ステータスは 0、注意点があれば 1、入力が不正であれば 2 です。

## 対応するエッジケース

- ヘッダー名は、大文字小文字、空白、句読点だけが違っていることがよくあります。
- RFC 4180 の遵守は緩く、フィールド内の引用符で囲まれた改行は珍しくありません。
- ファイルを連結すると、改行コードが混在します。
- 数字のように見える ID は、表計算ソフトで開くと先頭のゼロが消えます。

## インストール

```sh
pip install git+https://github.com/gomyx/mukim
```

実行時の依存はなく、Python 3.10 以降でテストしています。

## オプション

| フラグ | 動作 |
|---|---|
| `--fix` | 修正したコピーを入力の隣に作成します |
| `--quiet` | 何も表示せず、終了コードだけを返します |
| `--stdin` | ファイルに代えて標準入力から読み込みます |
| `--strict` | 全問題を集めるのではなく、最初の問題で失敗します |

## 制限事項

不正な行をすべて修復しようとはせず、処理できないものは報告します。

## コントリビュート

失敗を起こす最小の入力を付けた Issue が、特に有用な報告となります。

## 背景

Excel で保存した CSV には BOM が入り、地域設定次第で区切りがセミコロンになります。行末に空の列が残ると、フィールドの個数が行によって揺れます。見出し名の違いが、大小文字や空白、記号だけということもあります。現実のデータは RFC 4180 に厳密には従わず、引用フィールド内の改行もよく現れます。複数ファイルをつなげると、改行の種類が混ざります。表計算ソフトは、番号風の ID から頭のゼロを落とします。

## レポートの例

```
xuniq: row 1: warn - Excel adds a BOM and may use semicolons in some locales
xuniq: row 2: ok - empty trailing columns change the field count per row
xuniq: row 3: fix - header names often differ only in case, spaces or punctuatio
xuniq: row 4: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
xuniq: row 5: fix - mixed line endings appear when files are concatenated
xuniq: row 6: warn - numeric-looking IDs lose leading zeros when opened in spread
xuniq: row 7: warn - Excel adds a BOM and may use semicolons in some locales
```

## テスト

テストスイートは、上に挙げたエッジケースを main.py のエントリポイントへ順に入力し、レポートを保存済みの期待値とバイトごとに比べます。バグを直すときは、フィクスチャと期待レポートを必ず追加してください。

## 設計方針

標準の挙動は厳格で、フラグを使うと緩和されます。エラーは stderr に、指摘は stdout に書きます。設定ファイルは持たず、フラグのみです。

## 変更履歴

- 0.1.0: 初版。

## 対象範囲

xuniq が扱うのは CSV ファイルの width scan だけです。形式の変換や別の問題の修正など、範囲外の作業は他のツールに任せ、出力を小さく予測しやすいものにしています。

## xuniq の実行方法

この手引きでは、CSV ファイルに対して xuniq を使う方法を説明します。一回だけの width scan チェックから、CI ジョブの一工程まで利用できます。

Python コードから使う例は以下です。

終了値は、どの行も合格なら 0、対応が必要な箇所があれば 1、入力に問題があれば 2 になります。

## 利用できる指定

| 指定 | 内容 |
| --- | --- |
| `--fix` | 元ファイルの横に、直した複製を書き出します |
| `--quiet` | 画面には何も出さず、終了コードの設定にとどめます |
| `--stdin` | 読み込み先を標準入力に切り替えます |
| `--strict` | 一覧にまとめる前に、一件目の問題の時点で失敗します |
