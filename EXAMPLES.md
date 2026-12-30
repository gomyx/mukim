# favik examples

Worked examples for favik: each one shows a small input with a colorblind lint problem and the exact report it produces.

## Example 1

```
$ favik sample1.txt
favik: color 1: warn (colorblind lint)
```

Exit status: 1.

## Example 2

```
$ favik sample2.txt
favik: color 2: fix (colorblind lint)
```

Exit status: 1.

## Example 3

```
$ favik sample3.txt
favik: color 3: ok (colorblind lint)
```

Exit status: 0.

