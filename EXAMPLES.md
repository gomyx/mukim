# ruqup examples

Worked examples for ruqup: each one shows a small input with a software diff problem and the exact report it produces.

## Example 1

```
$ ruqup sample1.txt
ruqup: tag 1: fix (software diff)
```

Exit status: 1.

## Example 2

```
$ ruqup sample2.txt
ruqup: tag 2: ok (software diff)
```

Exit status: 0.

## Example 3

```
$ ruqup sample3.txt
ruqup: tag 3: warn (software diff)
```

Exit status: 1.

