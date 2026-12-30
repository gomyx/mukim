# bapef examples

Worked examples for bapef: each one shows a small input with a tzdb lint problem and the exact report it produces.

## Example 1

```
$ bapef sample1.txt
bapef: timestamp 1: warn (tzdb lint)
```

Exit status: 1.

## Example 2

```
$ bapef sample2.txt
bapef: timestamp 2: warn (tzdb lint)
```

Exit status: 1.

## Example 3

```
$ bapef sample3.txt
bapef: timestamp 3: fix (tzdb lint)
```

Exit status: 1.

