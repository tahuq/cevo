# durag examples

Worked examples for durag: each one shows a small input with a fallback chain problem and the exact report it produces.

## Example 1

```
$ durag sample1.txt
durag: locale 1: warn (fallback chain)
```

Exit status: 1.

## Example 2

```
$ durag sample2.txt
durag: locale 2: fix (fallback chain)
```

Exit status: 1.

## Example 3

```
$ durag sample3.txt
durag: locale 3: warn (fallback chain)
```

Exit status: 1.

