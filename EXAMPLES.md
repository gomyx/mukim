# jafeq examples

Worked examples for jafeq: each one shows a small input with a null score problem and the exact report it produces.

## Example 1

```
$ jafeq sample1.txt
jafeq: row 1: fix (null score)
```

Exit status: 1.

## Example 2

```
$ jafeq sample2.txt
jafeq: row 2: warn (null score)
```

Exit status: 1.

## Example 3

```
$ jafeq sample3.txt
jafeq: row 3: ok (null score)
```

Exit status: 0.

