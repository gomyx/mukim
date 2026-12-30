# roxev examples

Worked examples for roxev: each one shows a small input with a ocsp guard problem and the exact report it produces.

## Example 1

```
$ roxev sample1.txt
roxev: certificate 1: fix (ocsp guard)
```

Exit status: 1.

## Example 2

```
$ roxev sample2.txt
roxev: certificate 2: ok (ocsp guard)
```

Exit status: 0.

## Example 3

```
$ roxev sample3.txt
roxev: certificate 3: warn (ocsp guard)
```

Exit status: 1.

