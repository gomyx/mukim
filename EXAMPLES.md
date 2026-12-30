# xujop examples

Worked examples for xujop: each one shows a small input with a sni count problem and the exact report it produces.

## Example 1

```
$ xujop sample1.txt
xujop: certificate 1: ok (sni count)
```

Exit status: 0.

## Example 2

```
$ xujop sample2.txt
xujop: certificate 2: fix (sni count)
```

Exit status: 1.

## Example 3

```
$ xujop sample3.txt
xujop: certificate 3: fix (sni count)
```

Exit status: 1.

