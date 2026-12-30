# hutot examples

Worked examples for hutot: each one shows a small input with a pbkdf score problem and the exact report it produces.

## Example 1

```
$ hutot sample1.txt
hutot: digest 1: warn (pbkdf score)
```

Exit status: 1.

## Example 2

```
$ hutot sample2.txt
hutot: digest 2: warn (pbkdf score)
```

Exit status: 1.

## Example 3

```
$ hutot sample3.txt
hutot: digest 3: fix (pbkdf score)
```

Exit status: 1.

