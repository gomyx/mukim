# camoh examples

Worked examples for camoh: each one shows a small input with a digest count problem and the exact report it produces.

## Example 1

```
$ camoh sample1.txt
camoh: digest 1: warn (digest count)
```

Exit status: 1.

## Example 2

```
$ camoh sample2.txt
camoh: digest 2: ok (digest count)
```

Exit status: 0.

## Example 3

```
$ camoh sample3.txt
camoh: digest 3: warn (digest count)
```

Exit status: 1.

