# zuxod examples

Worked examples for zuxod: each one shows a small input with a slug watch problem and the exact report it produces.

## Example 1

```
$ zuxod sample1.txt
zuxod: string 1: ok (slug watch)
```

Exit status: 0.

## Example 2

```
$ zuxod sample2.txt
zuxod: string 2: fix (slug watch)
```

Exit status: 1.

## Example 3

```
$ zuxod sample3.txt
zuxod: string 3: warn (slug watch)
```

Exit status: 1.

