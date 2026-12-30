# gamef examples

Worked examples for gamef: each one shows a small input with a slash diff problem and the exact report it produces.

## Example 1

```
$ gamef sample1.txt
gamef: path 1: fix (slash diff)
```

Exit status: 1.

## Example 2

```
$ gamef sample2.txt
gamef: path 2: ok (slash diff)
```

Exit status: 0.

## Example 3

```
$ gamef sample3.txt
gamef: path 3: warn (slash diff)
```

Exit status: 1.

