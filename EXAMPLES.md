# bizah examples

Worked examples for bizah: each one shows a small input with a pem watch problem and the exact report it produces.

## Example 1

```
$ bizah sample1.txt
bizah: certificate 1: warn (pem watch)
```

Exit status: 1.

## Example 2

```
$ bizah sample2.txt
bizah: certificate 2: fix (pem watch)
```

Exit status: 1.

## Example 3

```
$ bizah sample3.txt
bizah: certificate 3: ok (pem watch)
```

Exit status: 0.

