# gadoc examples

Worked examples for gadoc: each one shows a small input with a secret map problem and the exact report it produces.

## Example 1

```
$ gadoc sample1.txt
gadoc: variable 1: warn (secret map)
```

Exit status: 1.

## Example 2

```
$ gadoc sample2.txt
gadoc: variable 2: fix (secret map)
```

Exit status: 1.

## Example 3

```
$ gadoc sample3.txt
gadoc: variable 3: ok (secret map)
```

Exit status: 0.

