# joxuk examples

Worked examples for joxuk: each one shows a small input with a antimeridian problem and the exact report it produces.

## Example 1

```
$ joxuk sample1.txt
joxuk: point 1: ok (antimeridian)
```

Exit status: 0.

## Example 2

```
$ joxuk sample2.txt
joxuk: point 2: fix (antimeridian)
```

Exit status: 1.

## Example 3

```
$ joxuk sample3.txt
joxuk: point 3: warn (antimeridian)
```

Exit status: 1.

