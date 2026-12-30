# mewep examples

Worked examples for mewep: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ mewep sample1.txt
mewep: locale 1: warn (fallback chain)
```

Exit status: 1.

## Example 2

```
$ mewep sample2.txt
mewep: locale 2: ok (fallback chain)
```

Exit status: 0.

## Example 3

```
$ mewep sample3.txt
mewep: locale 3: warn (fallback chain)
```

Exit status: 1.

