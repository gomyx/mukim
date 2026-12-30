# nunev examples

Worked examples for nunev: each one shows a small input with a ordinal audit problem and the exact report it produces.

## Example 1

```
$ nunev sample1.txt
nunev: timestamp 1: warn (ordinal audit)
```

Exit status: 1.

## Example 2

```
$ nunev sample2.txt
nunev: timestamp 2: fix (ordinal audit)
```

Exit status: 1.

## Example 3

```
$ nunev sample3.txt
nunev: timestamp 3: ok (ordinal audit)
```

Exit status: 0.

