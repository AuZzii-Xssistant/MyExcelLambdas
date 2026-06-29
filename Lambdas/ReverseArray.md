# ReverseArray

## Description

Given a veritcal array of values, it will reverse the order.

## Formula

```excel
=LAMBDA(array,    LET(     length, ROWS(array),      INDEX(array, SEQUENCE(length, 1, length, -1))   ) )
```

