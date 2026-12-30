# kused examples

Worked examples for kused: each one shows a small input with a chain watch problem and the exact report it produces.

## Example 1

```
$ kused sample1.txt
kused: certificate 1: warn (chain watch)
```

Exit status: 1.

## Example 2

```
$ kused sample2.txt
kused: certificate 2: fix (chain watch)
```

Exit status: 1.

## Example 3

```
$ kused sample3.txt
kused: certificate 3: ok (chain watch)
```

Exit status: 0.

