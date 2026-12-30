# tolew examples

Worked examples for tolew: each one shows a small input with a latency lint problem and the exact report it produces.

## Example 1

```
$ tolew sample1.txt
tolew: line 1: warn (latency lint)
```

Exit status: 1.

## Example 2

```
$ tolew sample2.txt
tolew: line 2: warn (latency lint)
```

Exit status: 1.

## Example 3

```
$ tolew sample3.txt
tolew: line 3: ok (latency lint)
```

Exit status: 0.

