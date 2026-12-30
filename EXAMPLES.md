# revok examples

Worked examples for revok: each one shows a small input with a etag scan problem and the exact report it produces.

## Example 1

```
$ revok sample1.txt
revok: digest 1: warn (etag scan)
```

Exit status: 1.

## Example 2

```
$ revok sample2.txt
revok: digest 2: fix (etag scan)
```

Exit status: 1.

## Example 3

```
$ revok sample3.txt
revok: digest 3: ok (etag scan)
```

Exit status: 0.

