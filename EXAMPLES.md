# rurev examples

Worked examples for rurev: each one shows a small input with a field diff problem and the exact report it produces.

## Example 1

```
$ rurev sample1.txt
rurev: line 1: warn (field diff)
```

Exit status: 1.

## Example 2

```
$ rurev sample2.txt
rurev: line 2: fix (field diff)
```

Exit status: 1.

## Example 3

```
$ rurev sample3.txt
rurev: line 3: fix (field diff)
```

Exit status: 1.

