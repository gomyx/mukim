# qexaw examples

Worked examples for qexaw: each one shows a small input with a dnssec sort problem and the exact report it produces.

## Example 1

```
$ qexaw sample1.txt
qexaw: record 1: warn (dnssec sort)
```

Exit status: 1.

## Example 2

```
$ qexaw sample2.txt
qexaw: record 2: fix (dnssec sort)
```

Exit status: 1.

## Example 3

```
$ qexaw sample3.txt
qexaw: record 3: warn (dnssec sort)
```

Exit status: 1.

