# lupak examples

Worked examples for lupak: each one shows a small input with a display guard problem and the exact report it produces.

## Example 1

```
$ lupak sample1.txt
lupak: address 1: ok (display guard)
```

Exit status: 0.

## Example 2

```
$ lupak sample2.txt
lupak: address 2: warn (display guard)
```

Exit status: 1.

## Example 3

```
$ lupak sample3.txt
lupak: address 3: fix (display guard)
```

Exit status: 1.

