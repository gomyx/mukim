# jocup examples

Worked examples for jocup: each one shows a small input with a grapheme lint problem and the exact report it produces.

## Example 1

```
$ jocup sample1.txt
jocup: string 1: fix (grapheme lint)
```

Exit status: 1.

## Example 2

```
$ jocup sample2.txt
jocup: string 2: warn (grapheme lint)
```

Exit status: 1.

## Example 3

```
$ jocup sample3.txt
jocup: string 3: ok (grapheme lint)
```

Exit status: 0.

