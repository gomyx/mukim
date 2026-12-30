# koxuk examples

Worked examples for koxuk: each one shows a small input with a var lint problem and the exact report it produces.

## Example 1

```
$ koxuk sample1.txt
koxuk: variable 1: fix (var lint)
```

Exit status: 1.

## Example 2

```
$ koxuk sample2.txt
koxuk: variable 2: ok (var lint)
```

Exit status: 0.

## Example 3

```
$ koxuk sample3.txt
koxuk: variable 3: warn (var lint)
```

Exit status: 1.

