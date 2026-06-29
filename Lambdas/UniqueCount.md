# UniqueCount

## Description

Returns a count of the unique values in an range/array.

## Formula

```excel
=LAMBDA(data,
  LET(
    unique_data, UNIQUE(data),
    ROWS(unique_data)
  )
)
```

