# xixaz examples

Worked examples for xixaz: each one shows a small input with a minor diff problem and the exact report it produces.

## Example 1

```
$ xixaz sample1.txt
xixaz: amount 1: ok (minor diff)
```

Exit status: 0.

## Example 2

```
$ xixaz sample2.txt
xixaz: amount 2: ok (minor diff)
```

Exit status: 0.

## Example 3

```
$ xixaz sample3.txt
xixaz: amount 3: warn (minor diff)
```

Exit status: 1.

