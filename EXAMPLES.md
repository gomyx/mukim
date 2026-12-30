# vihez examples

Worked examples for vihez: each one shows a small input with a env scan problem and the exact report it produces.

## Example 1

```
$ vihez sample1.txt
vihez: instruction 1: warn (env scan)
```

Exit status: 1.

## Example 2

```
$ vihez sample2.txt
vihez: instruction 2: ok (env scan)
```

Exit status: 0.

## Example 3

```
$ vihez sample3.txt
vihez: instruction 3: fix (env scan)
```

Exit status: 1.

