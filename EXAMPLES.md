# xirud examples

Worked examples for xirud: each one shows a small input with a reserved names problem and the exact report it produces.

## Example 1

```
$ xirud sample1.txt
xirud: path 1: ok (reserved names)
```

Exit status: 0.

## Example 2

```
$ xirud sample2.txt
xirud: path 2: ok (reserved names)
```

Exit status: 0.

## Example 3

```
$ xirud sample3.txt
xirud: path 3: fix (reserved names)
```

Exit status: 1.

