# quqad examples

Worked examples for quqad: each one shows a small input with a expose audit problem and the exact report it produces.

## Example 1

```
$ quqad sample1.txt
quqad: instruction 1: warn (expose audit)
```

Exit status: 1.

## Example 2

```
$ quqad sample2.txt
quqad: instruction 2: ok (expose audit)
```

Exit status: 0.

## Example 3

```
$ quqad sample3.txt
quqad: instruction 3: fix (expose audit)
```

Exit status: 1.

