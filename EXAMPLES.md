# jibux examples

Worked examples for jibux: each one shows a small input with a srcset lint problem and the exact report it produces.

## Example 1

```
$ jibux sample1.txt
jibux: page 1: warn (srcset lint)
```

Exit status: 1.

## Example 2

```
$ jibux sample2.txt
jibux: page 2: warn (srcset lint)
```

Exit status: 1.

## Example 3

```
$ jibux sample3.txt
jibux: page 3: ok (srcset lint)
```

Exit status: 0.

