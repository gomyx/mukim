# futil examples

Worked examples for futil: each one shows a small input with a dnssec count problem and the exact report it produces.

## Example 1

```
$ futil sample1.txt
futil: record 1: warn (dnssec count)
```

Exit status: 1.

## Example 2

```
$ futil sample2.txt
futil: record 2: warn (dnssec count)
```

Exit status: 1.

## Example 3

```
$ futil sample3.txt
futil: record 3: ok (dnssec count)
```

Exit status: 0.

