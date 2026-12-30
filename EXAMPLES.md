# qezun examples

Worked examples for qezun: each one shows a small input with a line guard problem and the exact report it produces.

## Example 1

```
$ qezun sample1.txt
qezun: string 1: warn (line guard)
```

Exit status: 1.

## Example 2

```
$ qezun sample2.txt
qezun: string 2: ok (line guard)
```

Exit status: 0.

## Example 3

```
$ qezun sample3.txt
qezun: string 3: fix (line guard)
```

Exit status: 1.

