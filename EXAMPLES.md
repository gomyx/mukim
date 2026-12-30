# zenic examples

Worked examples for zenic: each one shows a small input with a tzdb scan problem and the exact report it produces.

## Example 1

```
$ zenic sample1.txt
zenic: timestamp 1: ok (tzdb scan)
```

Exit status: 0.

## Example 2

```
$ zenic sample2.txt
zenic: timestamp 2: warn (tzdb scan)
```

Exit status: 1.

## Example 3

```
$ zenic sample3.txt
zenic: timestamp 3: fix (tzdb scan)
```

Exit status: 1.

