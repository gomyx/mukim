# sohah examples

Worked examples for sohah: each one shows a small input with a fold guard problem and the exact report it produces.

## Example 1

```
$ sohah sample1.txt
sohah: timestamp 1: fix (fold guard)
```

Exit status: 1.

## Example 2

```
$ sohah sample2.txt
sohah: timestamp 2: warn (fold guard)
```

Exit status: 1.

## Example 3

```
$ sohah sample3.txt
sohah: timestamp 3: ok (fold guard)
```

Exit status: 0.

