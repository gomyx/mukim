# xoler examples

Worked examples for xoler: each one shows a small input with a blake guard problem and the exact report it produces.

## Example 1

```
$ xoler sample1.txt
xoler: digest 1: fix (blake guard)
```

Exit status: 1.

## Example 2

```
$ xoler sample2.txt
xoler: digest 2: ok (blake guard)
```

Exit status: 0.

## Example 3

```
$ xoler sample3.txt
xoler: digest 3: warn (blake guard)
```

Exit status: 1.

