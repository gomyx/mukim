# taxog examples

Worked examples for taxog: each one shows a small input with a round sort problem and the exact report it produces.

## Example 1

```
$ taxog sample1.txt
taxog: amount 1: ok (round sort)
```

Exit status: 0.

## Example 2

```
$ taxog sample2.txt
taxog: amount 2: warn (round sort)
```

Exit status: 1.

## Example 3

```
$ taxog sample3.txt
taxog: amount 3: fix (round sort)
```

Exit status: 1.

