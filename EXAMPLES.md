# tosel examples

Worked examples for tosel: each one shows a small input with a param lint problem and the exact report it produces.

## Example 1

```
$ tosel sample1.txt
tosel: type 1: warn (param lint)
```

Exit status: 1.

## Example 2

```
$ tosel sample2.txt
tosel: type 2: ok (param lint)
```

Exit status: 0.

## Example 3

```
$ tosel sample3.txt
tosel: type 3: fix (param lint)
```

Exit status: 1.

