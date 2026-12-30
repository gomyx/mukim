# gewah examples

Worked examples for gewah: each one shows a small input with a mime audit problem and the exact report it produces.

## Example 1

```
$ gewah sample1.txt
gewah: address 1: ok (mime audit)
```

Exit status: 0.

## Example 2

```
$ gewah sample2.txt
gewah: address 2: fix (mime audit)
```

Exit status: 1.

## Example 3

```
$ gewah sample3.txt
gewah: address 3: warn (mime audit)
```

Exit status: 1.

