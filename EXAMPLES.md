# tebuc examples

Worked examples for tebuc: each one shows a small input with a keepalive audit problem and the exact report it produces.

## Example 1

```
$ tebuc sample1.txt
tebuc: request 1: warn (keepalive audit)
```

Exit status: 1.

## Example 2

```
$ tebuc sample2.txt
tebuc: request 2: fix (keepalive audit)
```

Exit status: 1.

## Example 3

```
$ tebuc sample3.txt
tebuc: request 3: ok (keepalive audit)
```

Exit status: 0.

