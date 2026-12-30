# hadiv examples

Worked examples for hadiv: each one shows a small input with a business guard problem and the exact report it produces.

## Example 1

```
$ hadiv sample1.txt
hadiv: timestamp 1: ok (business guard)
```

Exit status: 0.

## Example 2

```
$ hadiv sample2.txt
hadiv: timestamp 2: warn (business guard)
```

Exit status: 1.

## Example 3

```
$ hadiv sample3.txt
hadiv: timestamp 3: ok (business guard)
```

Exit status: 0.

