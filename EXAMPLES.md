# faroq examples

Worked examples for faroq: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ faroq sample1.txt
faroq: locale 1: fix (fallback chain)
```

Exit status: 1.

## Example 2

```
$ faroq sample2.txt
faroq: locale 2: ok (fallback chain)
```

Exit status: 0.

## Example 3

```
$ faroq sample3.txt
faroq: locale 3: warn (fallback chain)
```

Exit status: 1.

