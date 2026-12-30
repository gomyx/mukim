# sevix examples

Worked examples for sevix: each one shows a small input with a ansi guard problem and the exact report it produces.

## Example 1

```
$ sevix sample1.txt
sevix: line 1: warn (ansi guard)
```

Exit status: 1.

## Example 2

```
$ sevix sample2.txt
sevix: line 2: ok (ansi guard)
```

Exit status: 0.

## Example 3

```
$ sevix sample3.txt
sevix: line 3: fix (ansi guard)
```

Exit status: 1.

