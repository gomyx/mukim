# cebem examples

Worked examples for cebem: each one shows a small input with a null count problem and the exact report it produces.

## Example 1

```
$ cebem sample1.txt
cebem: row 1: ok (null count)
```

Exit status: 0.

## Example 2

```
$ cebem sample2.txt
cebem: row 2: ok (null count)
```

Exit status: 0.

## Example 3

```
$ cebem sample3.txt
cebem: row 3: warn (null count)
```

Exit status: 1.

