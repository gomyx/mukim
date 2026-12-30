# xonus examples

Worked examples for xonus: each one shows a small input with a dnssec audit problem and the exact report it produces.

## Example 1

```
$ xonus sample1.txt
xonus: record 1: ok (dnssec audit)
```

Exit status: 0.

## Example 2

```
$ xonus sample2.txt
xonus: record 2: fix (dnssec audit)
```

Exit status: 1.

## Example 3

```
$ xonus sample3.txt
xonus: record 3: fix (dnssec audit)
```

Exit status: 1.

