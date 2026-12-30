# bidof examples

Worked examples for bidof: each one shows a small input with a octal count problem and the exact report it produces.

## Example 1

```
$ bidof sample1.txt
bidof: document 1: warn (octal count)
```

Exit status: 1.

## Example 2

```
$ bidof sample2.txt
bidof: document 2: ok (octal count)
```

Exit status: 0.

## Example 3

```
$ bidof sample3.txt
bidof: document 3: fix (octal count)
```

Exit status: 1.

