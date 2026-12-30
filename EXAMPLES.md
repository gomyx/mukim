# gaken examples

Worked examples for gaken: each one shows a small input with a unused diff problem and the exact report it produces.

## Example 1

```
$ gaken sample1.txt
gaken: variable 1: ok (unused diff)
```

Exit status: 0.

## Example 2

```
$ gaken sample2.txt
gaken: variable 2: ok (unused diff)
```

Exit status: 0.

## Example 3

```
$ gaken sample3.txt
gaken: variable 3: fix (unused diff)
```

Exit status: 1.

