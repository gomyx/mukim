# qamid examples

Worked examples for qamid: each one shows a small input with a san audit problem and the exact report it produces.

## Example 1

```
$ qamid sample1.txt
qamid: certificate 1: ok (san audit)
```

Exit status: 0.

## Example 2

```
$ qamid sample2.txt
qamid: certificate 2: fix (san audit)
```

Exit status: 1.

## Example 3

```
$ qamid sample3.txt
qamid: certificate 3: fix (san audit)
```

Exit status: 1.

