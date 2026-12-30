# pusot examples

Worked examples for pusot: each one shows a small input with a zip64 guard problem and the exact report it produces.

## Example 1

```
$ pusot sample1.txt
pusot: entry 1: fix (zip64 guard)
```

Exit status: 1.

## Example 2

```
$ pusot sample2.txt
pusot: entry 2: warn (zip64 guard)
```

Exit status: 1.

## Example 3

```
$ pusot sample3.txt
pusot: entry 3: warn (zip64 guard)
```

Exit status: 1.

