# pokic examples

Worked examples for pokic: each one shows a small input with a level lint problem and the exact report it produces.

## Example 1

```
$ pokic sample1.txt
pokic: line 1: fix (level lint)
```

Exit status: 1.

## Example 2

```
$ pokic sample2.txt
pokic: line 2: ok (level lint)
```

Exit status: 0.

## Example 3

```
$ pokic sample3.txt
pokic: line 3: warn (level lint)
```

Exit status: 1.

