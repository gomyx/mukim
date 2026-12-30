# mesuh examples

Worked examples for mesuh: each one shows a small input with a workdir guard problem and the exact report it produces.

## Example 1

```
$ mesuh sample1.txt
mesuh: instruction 1: fix (workdir guard)
```

Exit status: 1.

## Example 2

```
$ mesuh sample2.txt
mesuh: instruction 2: ok (workdir guard)
```

Exit status: 0.

## Example 3

```
$ mesuh sample3.txt
mesuh: instruction 3: fix (workdir guard)
```

Exit status: 1.

