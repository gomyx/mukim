# tacop examples

Worked examples for tacop: each one shows a small input with a ocsp audit problem and the exact report it produces.

## Example 1

```
$ tacop sample1.txt
tacop: certificate 1: ok (ocsp audit)
```

Exit status: 0.

## Example 2

```
$ tacop sample2.txt
tacop: certificate 2: ok (ocsp audit)
```

Exit status: 0.

## Example 3

```
$ tacop sample3.txt
tacop: certificate 3: fix (ocsp audit)
```

Exit status: 1.

