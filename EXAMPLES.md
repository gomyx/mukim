# kozik examples

Worked examples for kozik: each one shows a small input with a nan watch problem and the exact report it produces.

## Example 1

```
$ kozik sample1.txt
kozik: table 1: ok (nan watch)
```

Exit status: 0.

## Example 2

```
$ kozik sample2.txt
kozik: table 2: fix (nan watch)
```

Exit status: 1.

## Example 3

```
$ kozik sample3.txt
kozik: table 3: warn (nan watch)
```

Exit status: 1.

