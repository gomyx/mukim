# vijuk examples

Worked examples for vijuk: each one shows a small input with a gamut sort problem and the exact report it produces.

## Example 1

```
$ vijuk sample1.txt
vijuk: color 1: ok (gamut sort)
```

Exit status: 0.

## Example 2

```
$ vijuk sample2.txt
vijuk: color 2: fix (gamut sort)
```

Exit status: 1.

## Example 3

```
$ vijuk sample3.txt
vijuk: color 3: warn (gamut sort)
```

Exit status: 1.

