# qajiz examples

Worked examples for qajiz: each one shows a small input with a canonical lint problem and the exact report it produces.

## Example 1

```
$ qajiz sample1.txt
qajiz: page 1: ok (canonical lint)
```

Exit status: 0.

## Example 2

```
$ qajiz sample2.txt
qajiz: page 2: ok (canonical lint)
```

Exit status: 0.

## Example 3

```
$ qajiz sample3.txt
qajiz: page 3: warn (canonical lint)
```

Exit status: 1.

