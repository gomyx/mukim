# wubeg examples

Worked examples for wubeg: each one shows a small input with a glob audit problem and the exact report it produces.

## Example 1

```
$ wubeg sample1.txt
wubeg: path 1: ok (glob audit)
```

Exit status: 0.

## Example 2

```
$ wubeg sample2.txt
wubeg: path 2: fix (glob audit)
```

Exit status: 1.

## Example 3

```
$ wubeg sample3.txt
wubeg: path 3: ok (glob audit)
```

Exit status: 0.

