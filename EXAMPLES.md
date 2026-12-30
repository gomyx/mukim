# vabug examples

Worked examples for vabug: each one shows a small input with a apt guard problem and the exact report it produces.

## Example 1

```
$ vabug sample1.txt
vabug: instruction 1: ok (apt guard)
```

Exit status: 0.

## Example 2

```
$ vabug sample2.txt
vabug: instruction 2: warn (apt guard)
```

Exit status: 1.

## Example 3

```
$ vabug sample3.txt
vabug: instruction 3: fix (apt guard)
```

Exit status: 1.

