# tolag examples

Worked examples for tolag: each one shows a small input with a healthcheck count problem and the exact report it produces.

## Example 1

```
$ tolag sample1.txt
tolag: instruction 1: warn (healthcheck count)
```

Exit status: 1.

## Example 2

```
$ tolag sample2.txt
tolag: instruction 2: fix (healthcheck count)
```

Exit status: 1.

## Example 3

```
$ tolag sample3.txt
tolag: instruction 3: ok (healthcheck count)
```

Exit status: 0.

