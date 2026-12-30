# kozuk examples

Worked examples for kozuk: each one shows a small input with a excerpt score problem and the exact report it produces.

## Example 1

```
$ kozuk sample1.txt
kozuk: file 1: ok (excerpt score)
```

Exit status: 0.

## Example 2

```
$ kozuk sample2.txt
kozuk: file 2: fix (excerpt score)
```

Exit status: 1.

## Example 3

```
$ kozuk sample3.txt
kozuk: file 3: warn (excerpt score)
```

Exit status: 1.

