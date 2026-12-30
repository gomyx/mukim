# wecut examples

Worked examples for wecut: each one shows a small input with a reserved names problem and the exact report it produces.

## Example 1

```
$ wecut sample1.txt
wecut: path 1: fix (reserved names)
```

Exit status: 1.

## Example 2

```
$ wecut sample2.txt
wecut: path 2: warn (reserved names)
```

Exit status: 1.

## Example 3

```
$ wecut sample3.txt
wecut: path 3: ok (reserved names)
```

Exit status: 0.

