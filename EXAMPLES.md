# dodag examples

Worked examples for dodag: each one shows a small input with a minor units problem and the exact report it produces.

## Example 1

```
$ dodag sample1.txt
dodag: amount 1: warn (minor units)
```

Exit status: 1.

## Example 2

```
$ dodag sample2.txt
dodag: amount 2: ok (minor units)
```

Exit status: 0.

## Example 3

```
$ dodag sample3.txt
dodag: amount 3: fix (minor units)
```

Exit status: 1.

