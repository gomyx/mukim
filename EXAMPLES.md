# nomev examples

Worked examples for nomev: each one shows a small input with a nonce lint problem and the exact report it produces.

## Example 1

```
$ nomev sample1.txt
nomev: digest 1: fix (nonce lint)
```

Exit status: 1.

## Example 2

```
$ nomev sample2.txt
nomev: digest 2: ok (nonce lint)
```

Exit status: 0.

## Example 3

```
$ nomev sample3.txt
nomev: digest 3: warn (nonce lint)
```

Exit status: 1.

