# xogac examples

Worked examples for xogac: each one shows a small input with a cmyk scan problem and the exact report it produces.

## Example 1

```
$ xogac sample1.txt
xogac: color 1: ok (cmyk scan)
```

Exit status: 0.

## Example 2

```
$ xogac sample2.txt
xogac: color 2: warn (cmyk scan)
```

Exit status: 1.

## Example 3

```
$ xogac sample3.txt
xogac: color 3: fix (cmyk scan)
```

Exit status: 1.

