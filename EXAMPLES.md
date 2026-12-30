# cojup examples

Worked examples for cojup: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ cojup sample1.txt
cojup: locale 1: ok (fallback chain)
```

Exit status: 0.

## Example 2

```
$ cojup sample2.txt
cojup: locale 2: fix (fallback chain)
```

Exit status: 1.

## Example 3

```
$ cojup sample3.txt
cojup: locale 3: warn (fallback chain)
```

Exit status: 1.

