# mufen examples

Worked examples for mufen: each one shows a small input with a apt trace problem and the exact report it produces.

## Example 1

```
$ mufen sample1.txt
mufen: instruction 1: ok (apt trace)
```

Exit status: 0.

## Example 2

```
$ mufen sample2.txt
mufen: instruction 2: warn (apt trace)
```

Exit status: 1.

## Example 3

```
$ mufen sample3.txt
mufen: instruction 3: fix (apt trace)
```

Exit status: 1.

