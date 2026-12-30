# kedil examples

Worked examples for kedil: each one shows a small input with a dotenv scan problem and the exact report it produces.

## Example 1

```
$ kedil sample1.txt
kedil: variable 1: warn (dotenv scan)
```

Exit status: 1.

## Example 2

```
$ kedil sample2.txt
kedil: variable 2: warn (dotenv scan)
```

Exit status: 1.

## Example 3

```
$ kedil sample3.txt
kedil: variable 3: fix (dotenv scan)
```

Exit status: 1.

