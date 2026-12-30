# pobab examples

Worked examples for pobab: each one shows a small input with a window lint problem and the exact report it produces.

## Example 1

```
$ pobab sample1.txt
pobab: expression 1: ok (window lint)
```

Exit status: 0.

## Example 2

```
$ pobab sample2.txt
pobab: expression 2: warn (window lint)
```

Exit status: 1.

## Example 3

```
$ pobab sample3.txt
pobab: expression 3: warn (window lint)
```

Exit status: 1.

