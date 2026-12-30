# sibis examples

Worked examples for sibis: each one shows a small input with a hostname guard problem and the exact report it produces.

## Example 1

```
$ sibis sample1.txt
sibis: certificate 1: ok (hostname guard)
```

Exit status: 0.

## Example 2

```
$ sibis sample2.txt
sibis: certificate 2: fix (hostname guard)
```

Exit status: 1.

## Example 3

```
$ sibis sample3.txt
sibis: certificate 3: fix (hostname guard)
```

Exit status: 1.

