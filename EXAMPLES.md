# puseb examples

Worked examples for puseb: each one shows a small input with a blob audit problem and the exact report it produces.

## Example 1

```
$ puseb sample1.txt
puseb: statement 1: fix (blob audit)
```

Exit status: 1.

## Example 2

```
$ puseb sample2.txt
puseb: statement 2: warn (blob audit)
```

Exit status: 1.

## Example 3

```
$ puseb sample3.txt
puseb: statement 3: ok (blob audit)
```

Exit status: 0.

