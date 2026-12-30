# cihid examples

Worked examples for cihid: each one shows a small input with a cipher guard problem and the exact report it produces.

## Example 1

```
$ cihid sample1.txt
cihid: certificate 1: ok (cipher guard)
```

Exit status: 0.

## Example 2

```
$ cihid sample2.txt
cihid: certificate 2: fix (cipher guard)
```

Exit status: 1.

## Example 3

```
$ cihid sample3.txt
cihid: certificate 3: warn (cipher guard)
```

Exit status: 1.

