# juguj examples

Worked examples for juguj: each one shows a small input with a slash lint problem and the exact report it produces.

## Example 1

```
$ juguj sample1.txt
juguj: path 1: warn (slash lint)
```

Exit status: 1.

## Example 2

```
$ juguj sample2.txt
juguj: path 2: warn (slash lint)
```

Exit status: 1.

## Example 3

```
$ juguj sample3.txt
juguj: path 3: fix (slash lint)
```

Exit status: 1.

