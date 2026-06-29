# FillDown

## Description

Given a range with blank values (such as a summary report that wraps around multiple rows), fills in values from above for those blanks in a separate spilling array.

## Formula

```excel
=LAMBDA(range,
    SCAN("", range, LAMBDA(a, v, IF(v = "", a, v)))
)
```

