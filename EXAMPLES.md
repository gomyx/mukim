# hobuh examples

Worked examples for hobuh: each one shows a small input with a via audit problem and the exact report it produces.

## Example 1

```
$ hobuh sample1.txt
hobuh: request 1: ok (via audit)
```

Exit status: 0.

## Example 2

```
$ hobuh sample2.txt
hobuh: request 2: warn (via audit)
```

Exit status: 1.

## Example 3

```
$ hobuh sample3.txt
hobuh: request 3: fix (via audit)
```

Exit status: 1.

