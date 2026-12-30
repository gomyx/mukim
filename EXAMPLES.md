# pebut examples

Worked examples for pebut: each one shows a small input with a sha1 trace problem and the exact report it produces.

## Example 1

```
$ pebut sample1.txt
pebut: digest 1: warn (sha1 trace)
```

Exit status: 1.

## Example 2

```
$ pebut sample2.txt
pebut: digest 2: ok (sha1 trace)
```

Exit status: 0.

## Example 3

```
$ pebut sample3.txt
pebut: digest 3: fix (sha1 trace)
```

Exit status: 1.

