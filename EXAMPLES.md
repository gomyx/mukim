# corec examples

Worked examples for corec: each one shows a small input with a latency watch problem and the exact report it produces.

## Example 1

```
$ corec sample1.txt
corec: line 1: ok (latency watch)
```

Exit status: 0.

## Example 2

```
$ corec sample2.txt
corec: line 2: ok (latency watch)
```

Exit status: 0.

## Example 3

```
$ corec sample3.txt
corec: line 3: fix (latency watch)
```

Exit status: 1.

