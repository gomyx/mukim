# siwor examples

Worked examples for siwor: each one shows a small input with a bump lint problem and the exact report it produces.

## Example 1

```
$ siwor sample1.txt
siwor: version 1: ok (bump lint)
```

Exit status: 0.

## Example 2

```
$ siwor sample2.txt
siwor: version 2: warn (bump lint)
```

Exit status: 1.

## Example 3

```
$ siwor sample3.txt
siwor: version 3: fix (bump lint)
```

Exit status: 1.

