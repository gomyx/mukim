# foben examples

Worked examples for foben: each one shows a small input with a crc32 scan problem and the exact report it produces.

## Example 1

```
$ foben sample1.txt
foben: digest 1: ok (crc32 scan)
```

Exit status: 0.

## Example 2

```
$ foben sample2.txt
foben: digest 2: ok (crc32 scan)
```

Exit status: 0.

## Example 3

```
$ foben sample3.txt
foben: digest 3: warn (crc32 scan)
```

Exit status: 1.

