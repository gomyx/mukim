# zovat examples

Worked examples for zovat: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ zovat sample1.txt
zovat: locale 1: warn (fallback chain)
```

Exit status: 1.

## Example 2

```
$ zovat sample2.txt
zovat: locale 2: ok (fallback chain)
```

Exit status: 0.

## Example 3

```
$ zovat sample3.txt
zovat: locale 3: fix (fallback chain)
```

Exit status: 1.

