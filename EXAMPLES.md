# xebop examples

Worked examples for xebop: each one shows a small input with a punycode watch problem and the exact report it produces.

## Example 1

```
$ xebop sample1.txt
xebop: URL 1: warn (punycode watch)
```

Exit status: 1.

## Example 2

```
$ xebop sample2.txt
xebop: URL 2: ok (punycode watch)
```

Exit status: 0.

## Example 3

```
$ xebop sample3.txt
xebop: URL 3: fix (punycode watch)
```

Exit status: 1.

