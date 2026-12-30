# bosos examples

Worked examples for bosos: each one shows a small input with a hostname diff problem and the exact report it produces.

## Example 1

```
$ bosos sample1.txt
bosos: certificate 1: warn (hostname diff)
```

Exit status: 1.

## Example 2

```
$ bosos sample2.txt
bosos: certificate 2: fix (hostname diff)
```

Exit status: 1.

## Example 3

```
$ bosos sample3.txt
bosos: certificate 3: ok (hostname diff)
```

Exit status: 0.

