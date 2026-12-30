# gapaw examples

Worked examples for gapaw: each one shows a small input with a copy diff problem and the exact report it produces.

## Example 1

```
$ gapaw sample1.txt
gapaw: instruction 1: ok (copy diff)
```

Exit status: 0.

## Example 2

```
$ gapaw sample2.txt
gapaw: instruction 2: fix (copy diff)
```

Exit status: 1.

## Example 3

```
$ gapaw sample3.txt
gapaw: instruction 3: warn (copy diff)
```

Exit status: 1.

