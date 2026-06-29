# RandarrayUnique

## Description

Returns an array of unique random numbers from 1 to the number supplied.

## Formula

```excel
=LAMBDA(ct,
  SORTBY(SEQUENCE(ct),RANDARRAY(ct))
)
```

