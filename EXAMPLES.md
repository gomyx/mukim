# loror examples

Worked examples for loror: each one shows a small input with a issuer sort problem and the exact report it produces.

## Example 1

```
$ loror sample1.txt
loror: certificate 1: ok (issuer sort)
```

Exit status: 0.

## Example 2

```
$ loror sample2.txt
loror: certificate 2: warn (issuer sort)
```

Exit status: 1.

## Example 3

```
$ loror sample3.txt
loror: certificate 3: fix (issuer sort)
```

Exit status: 1.

