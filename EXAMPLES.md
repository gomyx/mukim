# ralem examples

Worked examples for ralem: each one shows a small input with a prerelease sort problem and the exact report it produces.

## Example 1

```
$ ralem sample1.txt
ralem: version 1: warn (prerelease sort)
```

Exit status: 1.

## Example 2

```
$ ralem sample2.txt
ralem: version 2: fix (prerelease sort)
```

Exit status: 1.

## Example 3

```
$ ralem sample3.txt
ralem: version 3: ok (prerelease sort)
```

Exit status: 0.

