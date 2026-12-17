# gevit examples

Worked examples for gevit: each one shows a small input with a lonlat guard problem and the exact report it produces.

## Example 1

```
$ gevit sample1.txt
gevit: point 1: ok (lonlat guard)
```

Exit status: 0.

## Example 2

```
$ gevit sample2.txt
gevit: point 2: fix (lonlat guard)
```

Exit status: 1.

## Example 3

```
$ gevit sample3.txt
gevit: point 3: warn (lonlat guard)
```

Exit status: 1.

