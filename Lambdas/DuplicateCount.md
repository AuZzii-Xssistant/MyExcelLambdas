# DuplicateCount

## Description

Returns a count of the duplicate values in an range/array.

## Formula

```excel
=LAMBDA(data,
  LET(
    all_values, COUNT(data),
    unique_values, ROWS(UNIQUE(data)),
    all_values - unique_values
  )
)
```

