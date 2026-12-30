# muwij examples

Worked examples for muwij: each one shows a small input with a indent guard problem and the exact report it produces.

## Example 1

```
$ muwij sample1.txt
muwij: document 1: ok (indent guard)
```

Exit status: 0.

## Example 2

```
$ muwij sample2.txt
muwij: document 2: ok (indent guard)
```

Exit status: 0.

## Example 3

```
$ muwij sample3.txt
muwij: document 3: fix (indent guard)
```

Exit status: 1.

